# Logback 커스텀 레벨 컨버터 + 시스템 프로퍼티 토글 검토

## 질문 요약

- Logback Console Appender 패턴에 **커스텀 컨버터 클래스**를 붙여서
  시스템 프로퍼티(boolean)가 `true`일 때 `INFO [SYS_DEB]` 처럼 레벨 표기를 바꾸고 싶다.
- 컨버터 클래스 안에서 `static final` 변수로 시스템 프로퍼티를 읽고, 기본값은 `false`.
- `java -jar` 실행 시 인자로 `true`를 넘겨 사용 중.
- "컴파일 시점에는 아직 인자가 없어서 `false`이고, 실행 시점에 `true`로 바뀐다"고 이해하고 있는데,
  이게 최선인지, 다른 방법은 없는지?

---

## 결론 먼저

| 항목 | 판단 |
|---|---|
| 현재 방식이 동작하는가? | **동작합니다.** 단, `-D` 옵션 위치와 Logback 초기화 순서만 지키면 됩니다. |
| "컴파일 시점엔 false"라는 이해 | **정확하지 않습니다.** 컴파일 시점에는 프로퍼티를 읽지 않습니다. 값은 **실행 중 클래스 초기화 시점**에 딱 한 번 결정됩니다. |
| 최선인가? | 단순 on/off 용도로는 충분합니다. 다만 **Logback 설정 변수(`${...}`)로 컨버터 옵션을 넘기는 방식**이 더 Logback답고, 테스트와 재설정(scan)에도 유리해서 권장합니다. |

---

## 1. "컴파일 시점에 false"는 오해입니다

```java
private static final boolean SYS_DEB = Boolean.getBoolean("sys.deb");
```

### 컴파일 타임 상수(constant)가 아니다

Java에서 `static final` 필드가 **컴파일 타임 상수**가 되려면, 초기값이 *상수 표현식*
(리터럴, 다른 상수끼리의 연산 등)이어야 합니다. (JLS §15.29)

| 선언 | 컴파일 타임 상수? | 값이 정해지는 시점 |
|---|---|---|
| `static final boolean A = false;` | ✅ 예 | **컴파일 시점** (다른 클래스에 값이 인라인됨) |
| `static final boolean B = Boolean.getBoolean("sys.deb");` | ❌ 아니오 (메서드 호출) | **런타임 클래스 초기화 시점** (`<clinit>`) |

`Boolean.getBoolean(...)`은 메서드 호출이므로 상수 표현식이 아닙니다.
따라서 javac는 이 값을 계산하지 않고, 바이트코드의 static 초기화 블록(`<clinit>`)에
"실행될 때 프로퍼티를 읽어라"라는 코드만 남깁니다.

### 실제 흐름

```
[컴파일]  javac → 프로퍼티를 읽지 않음 (값 없음, 코드만 생성)
   ↓
[실행]    java -Dsys.deb=true -jar app.jar
   ↓      JVM이 -D 값을 System Properties에 등록  ← main()보다 먼저
   ↓
[Logback 초기화] logback.xml 파싱 → 컨버터 클래스 로드
   ↓      이 클래스가 처음 초기화될 때 <clinit> 실행
   ↓      → Boolean.getBoolean("sys.deb") = true   ← 여기서 1회 결정
   ↓
[이후]    JVM 종료 시까지 true로 고정 (변경 불가)
```

> 📘 컴파일·클래스 로딩·초기화 단계를 그림으로 자세히 보려면 → [Java 컴파일 과정 & 런타임 실행 과정](java/java-compile-runtime.md)

즉 "false였다가 true로 바뀌는 것"이 아니라, **처음부터 한 번만 읽고, 그때 이미 true**인 것입니다.
`-D`로 넘긴 값은 JVM 시작 시점에 등록되므로, 어떤 클래스 초기화보다도 먼저 존재합니다.

> 참고로 `Boolean.getBoolean(key)`는 `"true"`(대소문자 무시)일 때만 `true`이고,
> 프로퍼티가 없거나 다른 값이면 `false`입니다. 즉 **기본값 false가 내장**되어 있습니다.

---

## 2. 현재 방식에서 실제로 조심해야 할 함정

### 함정 1: `-D`는 반드시 `-jar` **앞**에

```bash
# ✅ 시스템 프로퍼티로 전달됨
java -Dsys.deb=true -jar app.jar

# ❌ main(String[] args)의 인자로 전달될 뿐, 시스템 프로퍼티가 아님 → false
java -jar app.jar -Dsys.deb=true
java -jar app.jar true
```

`-jar app.jar` 뒤에 오는 것은 전부 애플리케이션 인자(`args`)입니다.
"인자값에 true 설정"이 `args`로 넘기는 방식이라면, `static final` 필드는 **항상 false**입니다.

### 함정 2: `System.setProperty()`로 코드에서 설정하는 경우

```java
public class App {
    private static final Logger log = LoggerFactory.getLogger(App.class); // ← 여기서 Logback 초기화!

    public static void main(String[] args) {
        System.setProperty("sys.deb", "true"); // 이미 늦음
        log.info("hello");                     // SYS_DEB는 이미 false로 고정
    }
}
```

`static Logger` 필드 때문에 `main()`보다 **먼저** Logback이 초기화되고, 컨버터의 `static final`도
그때 false로 확정됩니다. `static final`은 한 번 정해지면 바꿀 수 없습니다.

### 함정 3: Spring Boot `application.yml` 값은 시스템 프로퍼티가 아님

`application.yml`의 `sys.deb: true`는 Spring `Environment` 값일 뿐이고
`System.getProperty()`로는 보이지 않습니다. 또 Logback은 Spring보다 먼저 초기화됩니다.
Spring 값을 쓰려면 `logback-spring.xml`의 `<springProperty>`를 사용해야 합니다(아래 4번 참고).

### 함정 4: 테스트하기 어렵다

`static final`은 JVM당 1회 고정이므로 같은 테스트 JVM 안에서
"true일 때 / false일 때"를 모두 검증할 수 없습니다.
Logback 재설정(`scan="true"`, `JoranConfigurator` 재실행) 시에도 값이 바뀌지 않습니다.

---

## 3. 현재 방식 (그대로 써도 되는 형태)

```java
package com.example.log;

import ch.qos.logback.classic.pattern.ClassicConverter;
import ch.qos.logback.classic.spi.ILoggingEvent;

public class SysDebLevelConverter extends ClassicConverter {

    // 런타임 클래스 초기화 시점에 1회 읽음 (프로퍼티 없으면 false)
    private static final boolean SYS_DEB = Boolean.getBoolean("sys.deb");

    @Override
    public String convert(ILoggingEvent event) {
        String level = event.getLevel().toString();
        return SYS_DEB ? level + " [SYS_DEB]" : level;
    }
}
```

```xml
<configuration>
  <conversionRule conversionWord="sysLevel"
                  converterClass="com.example.log.SysDebLevelConverter" />

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} %-5sysLevel %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE" />
  </root>
</configuration>
```

```bash
java -Dsys.deb=true -jar app.jar
# 12:00:00.000 INFO [SYS_DEB] com.example.App - hello
```

**장점:** 단순하고, 로그 이벤트마다 프로퍼티를 다시 읽지 않아 성능 부담이 없습니다
(`static final`은 JIT가 상수처럼 최적화할 수 있습니다).

> ⚠️ `convert()` 안에서 매번 `System.getProperty()`를 호출하는 것은 피하세요.
> 로그 한 줄마다 프로퍼티 조회가 발생합니다.

---

## 4. 권장 대안: Logback 변수로 컨버터 옵션 전달

Logback 설정 파일은 `${이름:-기본값}` 문법으로 변수를 치환하며, 조회 순서는
**설정 파일 로컬 프로퍼티 → 컨텍스트 프로퍼티 → 시스템 프로퍼티(-D) → OS 환경변수**입니다.
이 값을 컨버터 **옵션**(`%sysLevel{...}`)으로 넘기면, 컨버터는 프로퍼티를 직접 읽을 필요가 없습니다.

```java
public class SysDebLevelConverter extends ClassicConverter {

    private boolean sysDeb; // static 아님 → 설정이 다시 로드되면 새 값 반영

    @Override
    public void start() {
        // %sysLevel{true} 의 첫 번째 옵션
        sysDeb = Boolean.parseBoolean(getFirstOption());
        super.start();
    }

    @Override
    public String convert(ILoggingEvent event) {
        String level = event.getLevel().toString();
        return sysDeb ? level + " [SYS_DEB]" : level;
    }
}
```

```xml
<configuration>
  <conversionRule conversionWord="sysLevel"
                  converterClass="com.example.log.SysDebLevelConverter" />

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <!-- sys.deb 시스템 프로퍼티 → 없으면 SYS_DEB 환경변수 → 없으면 false -->
      <pattern>%d{HH:mm:ss.SSS} %-5sysLevel{${sys.deb:-${SYS_DEB:-false}}} %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE" />
  </root>
</configuration>
```

```bash
java -Dsys.deb=true -jar app.jar        # 시스템 프로퍼티
SYS_DEB=true java -jar app.jar          # 환경변수 (Docker/K8s에서 편리)
```

**이 방식이 나은 이유**

| 항목 | static final 방식 | 컨버터 옵션 방식 |
|---|---|---|
| 기본값 관리 | Java 코드 | logback.xml (`:-false`) |
| 환경변수 지원 | 직접 구현 필요 | `${SYS_DEB}` 로 바로 가능 |
| Logback 재설정(scan) 반영 | ❌ JVM 재시작 필요 | ✅ 설정 재로드 시 반영 |
| 단위 테스트 | 어려움 (JVM당 고정) | 쉬움 (옵션만 바꿔서 start()) |
| 컨버터 재사용 | 프로퍼티 이름이 코드에 고정 | 다른 패턴/앱에서 옵션만 바꿔 재사용 |
| 성능 | 최상 | 동일 (start() 시 1회만 파싱) |

### Spring Boot라면

`logback-spring.xml`에서 Spring 설정값을 Logback 변수로 가져올 수 있습니다.

```xml
<springProperty scope="context" name="sysDeb" source="sys.deb" defaultValue="false"/>
...
<pattern>%d %-5sysLevel{${sysDeb}} %logger - %msg%n</pattern>
```

이렇게 하면 `application.yml`, `--sys.deb=true`(Spring 인자), `-Dsys.deb=true`가 모두 동작합니다.

---

## 5. 기타 대안

| 방법 | 설명 | 비고 |
|---|---|---|
| **조건부 설정 `<if>`** | `<if condition='property("sys.deb").equals("true")'>`로 패턴 자체를 분기 | Janino 의존성 필요. 커스텀 클래스 없이도 `%-5level [SYS_DEB]` 패턴 분기 가능. 버전별 지원 방식은 Logback 문서 확인 |
| **패턴 자체를 변수로** | `<pattern>${LOG_PATTERN:-기본패턴}</pattern>` | 패턴 전체를 외부에서 바꿀 수 있지만 `-D` 값 escape가 번거로움 |
| **설정 파일 분리** | `-Dlogback.configurationFile=logback-debug.xml` | 단순하지만 설정 파일 중복 |
| **MDC** | `MDC.put("sysDeb", "[SYS_DEB]")` + `%X{sysDeb}` | 요청/스레드 단위 토글이 필요할 때 적합 (전역 토글엔 과함) |

---

## 정리

1. `static final ... = Boolean.getBoolean(...)`은 **컴파일 타임 상수가 아니므로**,
   컴파일 시점이 아닌 **실행 중 클래스 초기화 시점에 1회** 값이 정해집니다.
   `-D`는 JVM 시작 시 등록되므로 처음부터 `true`로 읽힙니다.
2. 반드시 `java -Dsys.deb=true -jar app.jar` 순서로 넘기세요. `-jar` 뒤는 `args`입니다.
3. 코드 안에서 `System.setProperty()`로 바꾸는 경우, Spring 설정값을 쓰는 경우에는 동작하지 않습니다.
4. 현재 방식도 전역 on/off에는 충분하지만, **`%sysLevel{${sys.deb:-false}}` + `start()`에서 옵션 읽기**
   방식이 환경변수, 재설정, 테스트, 재사용 측면에서 더 유연하므로 권장합니다.

> 이 문서는 JLS(§15.29 상수 표현식, §12.4 클래스 초기화)와 Logback 설정 문서를 근거로 작성했으며,
> 예제 코드는 별도 실행 검증 없이 작성되었습니다. 사용 중인 Logback 버전에 맞춰 확인 후 적용하세요.
