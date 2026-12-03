# Java 컴파일 과정과 런타임 실행 과정

> `.java` 소스가 `javac`를 거쳐 `.class`가 되고, `java -jar`로 실행될 때
> JVM 안에서 무슨 일이 일어나는지 그림으로 정리합니다.
> 마지막에 [Logback 커스텀 레벨 컨버터](java/logback-custom-level-converter.md)의
> `static final` 시스템 프로퍼티 사례를 이 흐름 위에 대입해 봅니다.

---

## 전체 그림 한눈에 보기

```
 ┌──────────────────────── 컴파일 타임 (개발자 PC / CI) ────────────────────────┐
 │                                                                              │
 │   Hello.java ──▶ [ javac ] ──▶ Hello.class ──▶ [ jar / Gradle / Maven ] ──▶ app.jar
 │   (소스 코드)     컴파일러      (바이트코드)       패키징                   (MANIFEST 포함)
 │                                                                              │
 └──────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         │  배포
                                         ▼
 ┌──────────────────────── 런타임 (서버 / 컨테이너) ────────────────────────────┐
 │                                                                              │
 │   java -Dsys.deb=true -jar app.jar                                           │
 │        │                                                                     │
 │        ▼                                                                     │
 │   ① JVM 기동 ─▶ ② 클래스 로딩 ─▶ ③ 링킹 ─▶ ④ 초기화 ─▶ ⑤ 실행(인터프리터+JIT) │
 │                                                          │                   │
 │                                                          ▼                   │
 │                                                  ⑥ GC / ⑦ 종료               │
 └──────────────────────────────────────────────────────────────────────────────┘
```

| 구분 | 누가 | 입력 → 출력 | 핵심 |
|---|---|---|---|
| 컴파일 타임 | `javac` | `.java` → `.class` | 문법·타입 검사, 바이트코드 생성. **프로그램은 실행되지 않음** |
| 런타임 | JVM (`java`) | `.class` → 실제 동작 | 클래스 로딩, 초기화, 해석/JIT 컴파일, 메모리 관리 |

---

# Part 1. 컴파일 과정 (javac)

## 1-1. javac 내부 단계

```
  Hello.java
      │
      ▼
 ┌─────────────────┐   문자 → 토큰
 │ 1. Parse        │   "public" "class" "Hello" "{" ...
 │  (Lexer+Parser) │   토큰 → 추상 구문 트리(AST)
 └────────┬────────┘
          ▼
 ┌─────────────────┐   클래스/메서드/필드 이름을
 │ 2. Enter        │   심볼 테이블에 등록
 └────────┬────────┘
          ▼
 ┌─────────────────┐   @어노테이션 프로세서 실행 (Lombok, MapStruct 등)
 │ 3. Annotation   │   새 소스가 생성되면 ──┐
 │    Processing   │                         │ 1단계부터 다시
 └────────┬────────┘ ◀───────────────────────┘
          ▼
 ┌─────────────────┐   이름·타입 확인, 오버로딩 결정
 │ 4. Attribute    │   ★ 상수 폴딩: "a" + "b" → "ab", 1 + 2 → 3
 │   (타입 검사)    │   ★ 컴파일 타임 상수 판정 (static final + 리터럴)
 └────────┬────────┘
          ▼
 ┌─────────────────┐   변수 초기화 여부(definite assignment),
 │ 5. Flow         │   도달 불가 코드, final 재할당, 예외 처리 누락 검사
 └────────┬────────┘
          ▼
 ┌─────────────────┐   고수준 문법 → 단순한 형태로 변환
 │ 6. Desugar      │   제네릭 타입 소거, 오토박싱, 향상된 for,
 │  (문법 설탕 제거) │   내부 클래스, enum, switch on String,
 │                 │   람다/문자열 연결 → invokedynamic
 └────────┬────────┘
          ▼
 ┌─────────────────┐   스택 기반 바이트코드 생성
 │ 7. Generate     │   상수 풀, 메서드, <init>(생성자), <clinit>(static 초기화)
 └────────┬────────┘
          ▼
   Hello.class
```

### 오류가 나는 단계 예시

| 오류 메시지 | 발생 단계 |
|---|---|
| `';' expected` | 1. Parse |
| `cannot find symbol` | 4. Attribute |
| `incompatible types` | 4. Attribute |
| `variable x might not have been initialized` | 5. Flow |
| `unreachable statement` | 5. Flow |
| `unreported exception IOException` | 5. Flow |

## 1-2. Desugar 예시: 컴파일러가 코드를 이렇게 바꿉니다

```java
// 작성한 코드
List<Integer> list = List.of(1, 2, 3);
for (int n : list) { sum += n; }
```

```java
// javac가 만든 바이트코드를 자바로 풀어쓴 모습 (개념)
List list = List.of(Integer.valueOf(1), Integer.valueOf(2), Integer.valueOf(3)); // 오토박싱, 제네릭 소거
Iterator it = list.iterator();                                                    // 향상된 for
while (it.hasNext()) {
    int n = ((Integer) it.next()).intValue();                                    // 캐스트 + 언박싱
    sum += n;
}
```

→ 런타임의 JVM은 **제네릭도 향상된 for도 모릅니다.** 모두 컴파일 시점에 사라집니다.

## 1-3. .class 파일 구조

```
 Hello.class
 ┌────────────────────────────────────────┐
 │ magic: 0xCAFEBABE                      │  ← 자바 클래스 파일 표식
 │ version: 65 (Java 21)                  │  ← 실행할 JVM이 이보다 낮으면
 │                                        │    UnsupportedClassVersionError
 ├────────────────────────────────────────┤
 │ Constant Pool                          │  ← 문자열, 클래스명, 메서드 참조,
 │   #1 = Class  com/example/Hello        │    숫자 상수 등의 테이블
 │   #2 = String "sys.deb"                │
 │   #3 = Methodref Boolean.getBoolean    │
 ├────────────────────────────────────────┤
 │ access flags / this / super / interfaces│
 ├────────────────────────────────────────┤
 │ Fields                                 │
 │   static final boolean A               │
 │     └ ConstantValue = 0 (false)  ◀── 컴파일 타임 상수만 이 속성을 가짐
 │   static final boolean B               │
 │     └ (ConstantValue 없음)             │
 ├────────────────────────────────────────┤
 │ Methods                                │
 │   <init>()     ← 생성자                │
 │   <clinit>()   ← static 초기화 코드    │
 │   main(String[])                       │
 └────────────────────────────────────────┘
```

`javap -v -p Hello.class` 명령으로 직접 확인할 수 있습니다.

## 1-4. ★ static final: 컴파일 타임 상수 vs 런타임 값

```java
public class Flags {
    static final boolean A = false;                          // 컴파일 타임 상수
    static final boolean B = Boolean.getBoolean("sys.deb");  // 런타임에 결정
}
```

```
              javac가 하는 일
 ┌─────────────────────────────────────────────────────────────────┐
 │ A = false                                                       │
 │   → 필드에 ConstantValue 속성 기록                               │
 │   → Flags.A를 쓰는 "다른 클래스" 바이트코드에 false를 직접 박아넣음 │
 │     (인라인: 나중에 Flags만 다시 컴파일하면 다른 클래스는 옛 값 유지!) │
 │                                                                 │
 │ B = Boolean.getBoolean("sys.deb")                               │
 │   → 값 계산하지 않음                                            │
 │   → <clinit> 안에 아래 바이트코드만 생성                         │
 │        ldc           "sys.deb"                                  │
 │        invokestatic  Boolean.getBoolean                         │
 │        putstatic     Flags.B                                    │
 └─────────────────────────────────────────────────────────────────┘
```

**컴파일 타임 상수가 되는 조건 (JLS §4.12.4, §15.29)**
- `final`로 선언되고
- 타입이 기본형(primitive) 또는 `String`이며
- 초기값이 **상수 표현식**(리터럴, 다른 상수, 그들의 연산)인 경우

메서드 호출(`getBoolean`, `getProperty`, `new`, …)이 하나라도 들어가면 상수가 아닙니다.

## 1-5. 패키징 (jar)

```
 app.jar  (zip 파일)
 ├── META-INF/MANIFEST.MF     ← Main-Class: com.example.App
 ├── com/example/App.class
 ├── com/example/log/SysDebLevelConverter.class
 └── logback.xml              ← 리소스는 컴파일하지 않고 그대로 복사
```

Spring Boot fat jar는 구조가 다릅니다. `BOOT-INF/classes`, `BOOT-INF/lib/*.jar` 형태이고,
`Main-Class`는 Spring의 런처(`JarLauncher`)이며 실제 메인은 `Start-Class`에 들어갑니다.

---

# Part 2. 런타임 실행 과정 (JVM)

## 2-1. 전체 흐름

```
 $ java -Xmx512m -Dsys.deb=true -jar app.jar arg1 arg2
         └──┬──┘ └──────┬─────┘ └────┬─────┘ └───┬───┘
          JVM 옵션   시스템 프로퍼티   실행 대상   main(args)
         └───────── JVM이 소비 ────────┘          ↑ 이 부분만 애플리케이션 인자

 ① 런처 & JVM 생성
    ├─ 옵션 파싱, JVM 생성 (힙/GC/스레드 준비)
    ├─ ★ System Properties 등록 (-D 값 포함)  ← 어떤 사용자 클래스보다 먼저
    └─ MANIFEST에서 Main-Class 확인
         │
         ▼
 ② 클래스 로딩   (필요할 때마다, 지연 로딩)
         │
         ▼
 ③ 링킹 (검증 → 준비 → 해석)
         │
         ▼
 ④ 초기화 (<clinit> 실행, 클래스당 1회)
         │
         ▼
 ⑤ main(String[] args) 실행
    ├─ 인터프리터로 바이트코드 실행
    ├─ 자주 실행되는 코드는 JIT 컴파일 → 기계어
    └─ 새 클래스를 처음 쓸 때마다 ②~④ 반복
         │
         ▼
 ⑥ GC (실행 중 계속)
         │
         ▼
 ⑦ 종료 (main 종료 + 비데몬 스레드 종료 / System.exit → Shutdown Hook 실행)
```

## 2-2. 클래스 로딩: 부모 위임 모델

```
            ┌──────────────────────────────┐
            │  Bootstrap ClassLoader       │  java.lang.*, java.util.* 등
            │  (JVM 내장, C++)             │  (java.base 모듈)
            └──────────────▲───────────────┘
                           │ 부모에게 먼저 위임
            ┌──────────────┴───────────────┐
            │  Platform ClassLoader        │  java.sql, java.xml 등
            └──────────────▲───────────────┘
                           │
            ┌──────────────┴───────────────┐
            │  Application ClassLoader     │  -cp / -jar 의 클래스
            │  (System ClassLoader)        │  (내 코드, logback 등 라이브러리)
            └──────────────▲───────────────┘
                           │
            ┌──────────────┴───────────────┐
            │  (커스텀) 예: Spring Boot      │  BOOT-INF/lib/*.jar
            │  LaunchedClassLoader          │
            └──────────────────────────────┘

  loadClass("com.example.App")
    1) 이미 로드했나? → 있으면 반환
    2) 부모에게 위임 → 부모가 찾으면 반환
    3) 부모가 못 찾으면 → 내가 직접 찾아서 로드
    4) 아무도 못 찾으면 → ClassNotFoundException / NoClassDefFoundError
```

로딩 결과로 클래스 메타데이터는 **Metaspace**에, `Class` 객체는 **Heap**에 생깁니다.
클래스는 **처음 필요할 때 로드됩니다(lazy).** 따라서 jar 안의 모든 클래스가 시작할 때 올라오는 것은 아닙니다.

## 2-3. 링킹: 검증 → 준비 → 해석

```
 ┌───────────────┐   바이트코드가 안전한지 검사
 │ Verification  │   (스택 오버플로, 잘못된 타입 사용, 잘못된 점프 등)
 │   (검증)       │   실패 시 VerifyError
 └───────┬───────┘
         ▼
 ┌───────────────┐   static 필드 메모리 할당 + "기본값"으로 채움
 │ Preparation   │     boolean → false, int → 0, 객체 → null
 │   (준비)       │   ★ ConstantValue 속성이 있는 상수(A)는 여기서 값 설정
 └───────┬───────┘   ★ 일반 static final(B)은 아직 false (기본값일 뿐)
         ▼
 ┌───────────────┐   상수 풀의 심볼릭 참조("java/lang/Boolean.getBoolean")를
 │ Resolution    │   실제 메모리 주소/메서드 참조로 변환
 │   (해석)       │   보통 처음 사용할 때 수행 (lazy)
 └───────────────┘
```

## 2-4. 초기화: `<clinit>` 실행

```
 클래스가 "처음 능동적으로 사용"될 때 딱 1번:

   static 블록 + static 필드 초기화식이
   소스에 적힌 순서대로 <clinit>()에서 실행됨

   예) B = Boolean.getBoolean("sys.deb")
       → 이 순간 System Properties를 조회
       → -Dsys.deb=true 였다면 true 저장
       → 이후 JVM 종료까지 변경 불가 (final)
```

| 초기화를 일으키는 경우 (능동적 사용) | 초기화를 일으키지 않는 경우 |
|---|---|
| `new Foo()` | `Foo[] arr = new Foo[10]` (배열 생성) |
| `Foo.staticMethod()` 호출 | `Foo.CONST` (컴파일 타임 상수 참조, 이미 인라인됨) |
| `Foo.nonConstStatic` 읽기/쓰기 | `Foo.class` 리터럴 참조 |
| `Class.forName("Foo")` (기본) | `ClassLoader.loadClass("Foo")` (로딩만 함) |
| 하위 클래스 초기화 (부모 먼저) | |
| `main` 메서드가 있는 시작 클래스 | |

- JVM이 **스레드 안전**을 보장합니다. 여러 스레드가 동시에 접근해도 `<clinit>`은 한 번만 실행됩니다. 지연 초기화 싱글턴(Holder 패턴)이 이 성질을 이용합니다.
- `<clinit>`에서 예외가 나면 `ExceptionInInitializerError`가 발생하고,
  이후 그 클래스를 쓰려 할 때마다 `NoClassDefFoundError`가 납니다.

## 2-5. 실행 엔진: 인터프리터 + JIT

```
  바이트코드
      │
      ▼
 ┌───────────────┐  호출 횟수·루프 횟수 프로파일링
 │  Interpreter  │─────────────────────┐
 │  (한 줄씩 해석) │                     │ "자주 실행되네?" (hot)
 └───────────────┘                     ▼
                              ┌──────────────────┐
                              │ C1 컴파일러       │ 빠르게 컴파일, 기본 최적화
                              │ (Tier 1~3)       │ + 프로파일 수집 계속
                              └────────┬─────────┘
                                       │ 더 hot
                                       ▼
                              ┌──────────────────┐
                              │ C2 컴파일러       │ 공격적 최적화
                              │ (Tier 4)         │ 인라이닝, 루프 최적화,
                              └────────┬─────────┘ 탈출 분석, 상수 전파
                                       ▼
                               Code Cache (기계어)
                                       │
                 가정이 깨지면 ◀────────┘
                 (예: 새 하위 클래스 로드)
                 → Deoptimization → 다시 인터프리터로
```

- 이 구조 때문에 Java 앱은 시작 직후엔 느리고 시간이 지나면 빨라집니다(**워밍업**).
- 이미 초기화된 클래스의 `static final` 값은 C2가 **상수처럼 취급**해서
  `if (SYS_DEB)` 분기 자체를 없앨 수 있습니다. 그래서 `static final` 플래그는 성능상 유리합니다.

## 2-6. 런타임 메모리 구조

```
 ┌─────────────────────────── JVM 프로세스 ────────────────────────────┐
 │                                                                     │
 │  ┌──────────── 모든 스레드 공유 ─────────────┐                       │
 │  │ Heap         객체, 배열, Class 객체        │ ← GC 대상, -Xmx      │
 │  │              (Young: Eden/Survivor, Old)  │                       │
 │  │ Metaspace    클래스 메타데이터, 메서드 코드 │ ← 네이티브 메모리     │
 │  │ Code Cache   JIT 컴파일된 기계어           │                       │
 │  └───────────────────────────────────────────┘                       │
 │                                                                     │
 │  ┌──── 스레드마다 ────┐  ┌──── 스레드마다 ────┐                       │
 │  │ JVM Stack          │  │ JVM Stack          │ ← 메서드 호출마다      │
 │  │  └ Frame(지역변수,  │  │  └ Frame ...       │   Frame 추가 (-Xss)   │
 │  │     피연산자 스택)  │  │                    │   너무 깊으면          │
 │  │ PC Register        │  │ PC Register        │   StackOverflowError   │
 │  │ Native Stack       │  │ Native Stack       │                        │
 │  └────────────────────┘  └────────────────────┘                       │
 └─────────────────────────────────────────────────────────────────────┘
```

| 오류 | 원인 영역 |
|---|---|
| `OutOfMemoryError: Java heap space` | Heap |
| `OutOfMemoryError: Metaspace` | Metaspace (클래스 과다 로딩, 클래스로더 누수) |
| `StackOverflowError` | JVM Stack (깊은 재귀) |

## 2-7. 종료

```
 main() 종료 ─┐
              ├─▶ 비데몬 스레드가 모두 끝났나? ─▶ 예 ─┐
 System.exit()┘                                      ▼
 SIGTERM (kill, K8s 종료) ───────────────────▶ Shutdown Hook 실행
                                              (Spring 컨텍스트 close,
                                               Logback AsyncAppender flush 등)
                                                      ▼
                                                  JVM 종료
 SIGKILL (kill -9) ─────────────────────────▶ 즉시 종료 (Hook 실행 안 됨)
```

---

# Part 3. 사례 대입: Logback 컨버터의 static final 플래그

```java
public class SysDebLevelConverter extends ClassicConverter {
    private static final boolean SYS_DEB = Boolean.getBoolean("sys.deb");
    ...
}
```

```
 [컴파일 타임]
   javac
   ├─ Attribute: getBoolean(...)은 메서드 호출 → 컴파일 타임 상수 아님
   └─ Generate : <clinit>에 "sys.deb 조회 → SYS_DEB에 저장" 바이트코드만 생성
                 (이 시점엔 값이 존재하지 않음. false도 true도 아님)

 [런타임]  java -Dsys.deb=true -jar app.jar
   ① JVM 생성 ─ System Properties에 sys.deb=true 등록
   ② App 클래스 로딩·초기화
        └ static Logger log = LoggerFactory.getLogger(...)
             └ Logback 초기화 시작 → logback.xml 파싱
                  └ <conversionRule> → SysDebLevelConverter 로딩
                       ├ ③ 링킹/준비: SYS_DEB = false  (기본값일 뿐)
                       └ ④ 초기화(<clinit>): SYS_DEB = getBoolean("sys.deb")
                                             = true  ★ 여기서 확정
   ⑤ main() 실행 → log.info(...) → "INFO [SYS_DEB] ..."
      └ JIT가 SYS_DEB를 상수로 보고 분기 제거 가능
```

**정리**
- "컴파일 시점엔 false"가 아니라, 컴파일 시점에는 **값 자체가 없습니다.**
- 링킹 단계(준비)에서 잠깐 기본값 `false`가 들어가지만, 이는 `<clinit>` 실행 전의 임시 상태입니다.
- `<clinit>`이 실행되는 순간 이미 `-D` 값이 등록되어 있으므로 바로 `true`가 됩니다.
- 따라서 `-D`를 `-jar` 뒤에 쓰거나(`args`로 들어감),
  `<clinit>` 이후에 `System.setProperty()`를 호출하면 반영되지 않습니다.

---

## 직접 확인해 보기

```bash
# 1. 컴파일 후 바이트코드 확인
javac Flags.java
javap -v -p Flags.class      # A에는 ConstantValue, B는 static {} 안에 getBoolean 호출이 보임

# 2. 클래스 로딩 순서 보기
java -Xlog:class+load=info -Dsys.deb=true -jar app.jar | grep -i -E "SysDeb|logback"

# 3. 클래스 초기화 시점 보기 (Java 17+)
java -Xlog:class+init=info -jar app.jar

# 4. JIT 컴파일 로그
java -XX:+PrintCompilation -jar app.jar

# 5. 시스템 프로퍼티 전체 확인
java -XshowSettings:properties -Dsys.deb=true -version
```

> 이 문서는 JLS(§4.12.4, §12.4, §15.29)와 JVM 명세(§5 Loading, Linking, and Initializing)를 근거로 작성했습니다.
> javap 출력 모양과 JVM 로그 옵션은 JDK 버전에 따라 조금씩 다를 수 있습니다.
