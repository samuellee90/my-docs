# Spring Boot + Logback 강제 레벨 컨버터 구현 가이드 (`log.level.force`)

> 시스템 프로퍼티 `-Dlog.level.force=true` 여부에 따라
> - **미지정/false** → 기존 레벨을 `%-5p`처럼 패딩만 해서 출력 (`INFO `, `ERROR`)
> - **true** → 표시 레벨을 `INFO`로 고정하고 실제 레벨은 `SYS_xxx`로 출력 (`INFO SYS_ERR`)
>
> 분기는 **컨버터 클래스 안에서** 시스템 프로퍼티를 읽어 판단하고,
> Console Appender의 encoder 패턴은 변환어 하나(`%forceLevel`)만 사용합니다.
>
> 후속 설계: [Logback 에러 등급(E1·E2·E3) 세분화 설계](springboot/logback-error-grade-design.md)
>
> 함께 보면 좋은 문서
> - [Logback 커스텀 레벨 컨버터 + 시스템 프로퍼티 검토](java/logback-custom-level-converter.md)
> - [Java 컴파일 과정 & 런타임 실행 과정](java/java-compile-runtime.md)

---

## 0. 요구사항 (변경 반영)

### 출력 규칙

| 실제 레벨 | `log.level.force` 미지정 / `false` | `log.level.force=true` |
|---|---|---|
| TRACE | `TRACE` | `INFO SYS_TRC` |
| DEBUG | `DEBUG` | `INFO SYS_DEB` |
| INFO  | `INFO ` (공백 패딩) | `INFO SYS_INF` |
| WARN  | `WARN ` (공백 패딩) | `INFO SYS_WRN` |
| ERROR | `ERROR` | `INFO SYS_ERR` |

- `INFO SYS_` 부분은 **고정 prefix**, 뒤 3글자는 **실제 레벨의 약어**입니다.
- false 쪽 출력은 `%-5p`와 같은 결과(왼쪽 정렬, 최소 5칸)를 **컨버터가 직접** 만듭니다.
- true 쪽 출력은 항상 12글자라서 자연스럽게 열이 맞습니다.

### 구조

```
  java -Dlog.level.force=true -jar app.jar
              │
              ▼  (JVM 기동 시 System Properties 등록)
 ┌────────────────────────── ForceLevelConverter ──────────────────────────┐
 │ static final boolean FORCE = 시스템 프로퍼티 안전 조회 (기본 false)         │
 │                │                                                        │
 │ start()  ──▶ FORCE 값으로 레벨별 출력 문자열 5개를 미리 계산               │
 │                │                                                        │
 │ convert(event) ──▶ 미리 계산한 문자열 반환  (분기·조회·문자열 결합 없음)    │
 └──────────────────────────────┬──────────────────────────────────────────┘
                                ▼
  logback-spring.xml  <conversionRule conversionWord="forceLevel" .../>
  Console Appender <encoder> <pattern> ... %forceLevel ... </pattern>
```

---

## 1. 검토 의견 (적용 전 확인할 점)

| # | 항목 | 검토 내용 | 이 문서의 처리 |
|---|---|---|---|
| 1 | TRACE 약어 | 요구사항에는 DEB/INF/ERR/WRN 4개만 있음 | `TRC`로 정의 (변경 가능) |
| 2 | 패딩 위치 | 패턴에 `%-5forceLevel`을 쓰면 true일 때도 패딩 규칙이 섞임 | **패딩은 컨버터가 처리**, 패턴에는 수식어 없이 `%forceLevel`만 사용 |
| 3 | 값 판정 | `-Dlog.level.force`(값 없음), `-Dlog.level.force=yes`는? | `true`(대소문자·앞뒤 공백 무시)일 때만 활성. 나머지는 모두 false |
| 4 | 색상 `%clr` | Spring `%clr`은 **실제 레벨**로 색을 정함 | true일 때 `INFO SYS_ERR`가 빨간색으로 출력됨 (실제 심각도가 보이므로 오히려 유용) |
| 5 | ⚠️ JSON/수집 시스템 | `level` 필드가 모두 INFO가 되면 OpenSearch·Grafana의 ERROR 필터와 알림이 동작하지 않음 | JSON에서는 원래 레벨 필드를 유지하고 별도 필드로 추가 (4장) |
| 6 | 값 결정 시점 | `static final`이라 JVM 기동 후 변경 불가 | `-D`는 `-jar` 앞에. `--인자`·`application.yml`·`System.setProperty()`는 반영 안 됨 (5장) |
| 7 | 코드 없는 대안 | `%replace`로 같은 출력이 가능 | 6장에 비교 수록 |

---

## 2. 컨버터 Java 코드 (전체)

```java
package com.example.logging;

import ch.qos.logback.classic.Level;
import ch.qos.logback.classic.pattern.ClassicConverter;
import ch.qos.logback.classic.spi.ILoggingEvent;

import java.util.Locale;

/**
 * 시스템 프로퍼티 log.level.force 에 따라 레벨 출력 형식을 결정하는 컨버터.
 *
 * <pre>
 *  미지정/false : %-5p 와 동일      → "INFO ", "WARN ", "ERROR"
 *  true        : INFO SYS_{약어}   → "INFO SYS_INF", "INFO SYS_ERR"
 * </pre>
 *
 * logback-spring.xml
 * <pre>
 *  &lt;conversionRule conversionWord="forceLevel"
 *                  converterClass="com.example.logging.ForceLevelConverter"/&gt;
 *  &lt;pattern&gt;%d %forceLevel [%t] %logger : %m%n&lt;/pattern&gt;   ← 패딩 수식어 붙이지 않음
 * </pre>
 */
public class ForceLevelConverter extends ClassicConverter {

    public static final String PROP_FORCE = "log.level.force";

    /** true 일 때 고정 prefix */
    static final String FORCED_PREFIX = "INFO SYS_";

    /**
     * ★ 클래스 초기화(<clinit>) 시점에 1회 결정.
     *   - 컴파일 타임 상수가 아님 → javac는 값을 계산하지 않음
     *   - -D 값은 JVM 기동 시 이미 등록되어 있으므로 여기서 정상 조회됨
     *   - 이 메서드는 어떤 경우에도 예외를 던지지 않음 (예외 시 false)
     */
    static final boolean FORCE = readForceFlag();

    /** 이 인스턴스가 사용할 값. 운영에서는 항상 FORCE, 테스트에서만 생성자로 주입 */
    private final boolean force;

    /** Level.toInt() 순서별 출력 캐시: TRACE, DEBUG, INFO, WARN, ERROR */
    private final String[] rendered = new String[5];

    /** Logback이 리플렉션으로 호출하는 기본 생성자 */
    public ForceLevelConverter() {
        this(FORCE);
    }

    /** 테스트용: 시스템 프로퍼티와 무관하게 분기 검증 */
    ForceLevelConverter(boolean force) {
        this.force = force;
    }

    @Override
    public void start() {
        rendered[0] = render(Level.TRACE);
        rendered[1] = render(Level.DEBUG);
        rendered[2] = render(Level.INFO);
        rendered[3] = render(Level.WARN);
        rendered[4] = render(Level.ERROR);
        addInfo(PROP_FORCE + "=" + force);     // <configuration debug="true"> 로 확인 가능
        super.start();
    }

    @Override
    public String convert(ILoggingEvent event) {
        Level level = event.getLevel();
        int idx = indexOf(level);
        return idx >= 0 ? rendered[idx] : render(level);
    }

    /** ★ 분기 로직 */
    String render(Level level) {
        if (!force) {
            return padRight(level.toString(), 5);          // ① %-5p 와 동일
        }
        return FORCED_PREFIX + abbreviate(level);           // ② INFO SYS_XXX
    }

    static String abbreviate(Level level) {
        return switch (level.toInt()) {
            case Level.TRACE_INT -> "TRC";
            case Level.DEBUG_INT -> "DEB";
            case Level.INFO_INT  -> "INF";
            case Level.WARN_INT  -> "WRN";
            case Level.ERROR_INT -> "ERR";
            default -> level.toString();
        };
    }

    boolean isForce() {
        return force;
    }

    // ── 내부 유틸 ───────────────────────────────────────────────────

    static boolean readForceFlag() {
        try {
            return parseFlag(System.getProperty(PROP_FORCE));
        } catch (RuntimeException e) {          // SecurityException 등 → 클래스 초기화 실패 방지
            return false;
        }
    }

    /** "true"(대소문자·공백 무시)만 true. null, "", "yes", "1" 등은 false */
    static boolean parseFlag(String raw) {
        return raw != null && "true".equals(raw.trim().toLowerCase(Locale.ROOT));
    }

    private static String padRight(String s, int width) {
        if (s.length() >= width) return s;
        StringBuilder sb = new StringBuilder(width).append(s);
        while (sb.length() < width) sb.append(' ');
        return sb.toString();
    }

    private static int indexOf(Level level) {
        return switch (level.toInt()) {
            case Level.TRACE_INT -> 0;
            case Level.DEBUG_INT -> 1;
            case Level.INFO_INT  -> 2;
            case Level.WARN_INT  -> 3;
            case Level.ERROR_INT -> 4;
            default -> -1;
        };
    }
}
```

### 코드 포인트

| 포인트 | 이유 |
|---|---|
| `static final boolean FORCE` | 요구사항대로 컨버터 내부에서 시스템 프로퍼티를 읽어 보관. JIT가 상수처럼 최적화할 수 있음 |
| `readForceFlag()`의 try/catch | `<clinit>`에서 예외가 나면 `ExceptionInInitializerError` → 이후 `NoClassDefFoundError`가 나고 패턴에 `%PARSER_ERROR`가 찍힘. 반드시 폴백 |
| 인스턴스 필드 `force` + 패키지 생성자 | `static final`은 JVM당 1회 고정이라 true/false 테스트를 같은 JVM에서 할 수 없음 → 분기 로직만 따로 검증 |
| `start()`에서 미리 계산 | `convert()`는 로그마다 호출되므로 조회·분기·문자열 결합을 하지 않음 |
| 패딩을 컨버터가 처리 | 패턴 수식어(`%-5`)는 두 분기에 똑같이 적용되므로, 분기별 형식은 컨버터가 결정 |

> Java 17+ (Spring Boot 3.x) 문법(switch 식)을 사용했습니다. Java 11 이하라면 if/else로 바꾸세요.

---

## 3. `logback-spring.xml` 설정 (Console Appender)

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>

  <!-- Spring Boot 기본 변환어(%clr, %wEx)와 변수 -->
  <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

  <!-- ① 커스텀 컨버터 등록 -->
  <conversionRule conversionWord="forceLevel"
                  converterClass="com.example.logging.ForceLevelConverter"/>

  <!-- ② Console Appender encoder 에서 사용 -->
  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
      <!-- %-5p 대신 %forceLevel (수식어 없이) -->
      <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %clr(%forceLevel) %clr(${PID:- }){magenta} --- [%15.15t] %clr(%-40.40logger{39}){cyan} : %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}</pattern>
      <charset>UTF-8</charset>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE"/>
  </root>
</configuration>
```

색상이 필요 없으면 더 단순하게 쓸 수 있습니다.

```xml
<pattern>%d{HH:mm:ss.SSS} %forceLevel [%thread] %logger{36} - %msg%n</pattern>
```

### `logback.xml` vs `logback-spring.xml`

```
 logback.xml        : Spring 시작 전에 Logback이 먼저 로드 → Spring Boot가 다시 로드 (2회)
                      컨버터 <clinit>은 첫 로드 때 1회만 실행 (FORCE 값은 동일)
 logback-spring.xml : Spring Boot가 Environment 준비 후 로드 (권장)
                      <springProperty>, <springProfile> 사용 가능
```

`static final`로 `-D`를 읽는 구조에서는 두 파일 모두 결과가 같습니다.
다만 Spring Boot 프로젝트라면 `logback-spring.xml`을 권장합니다.

---

## 4. JSON 인코더를 쓰는 경우

`LoggingEventCompositeJsonEncoder`의 `<pattern>` provider는 PatternLayout 기반이므로 `%forceLevel`을 쓸 수 있습니다.

```xml
<encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
  <providers>
    <timestamp><fieldName>@timestamp</fieldName></timestamp>
    <pattern>
      <pattern>
        {
          "log.level": "%level",
          "log.level_display": "%forceLevel",
          "log.logger": "%logger",
          "message": "%message"
        }
      </pattern>
    </pattern>
    <stackTrace/>
  </providers>
</encoder>
```

> ⚠️ **`log.level`에 `%forceLevel`을 넣지 마세요.** 모든 로그가 `INFO SYS_xxx`가 되어
> OpenSearch 인덱스 매핑, ERROR 알림, 레벨별 대시보드가 모두 깨집니다. 원래 레벨은 유지하고 별도 필드에 추가하세요.
> 또 false일 때는 패딩 공백(`"INFO "`)이 값에 포함되므로, JSON 쪽은 `%level`을 기본으로 쓰는 것이 깔끔합니다.

---

## 5. 검증 및 테스트

### 5-1. 단위 테스트 (JUnit 5): 분기 로직

```java
package com.example.logging;

import ch.qos.logback.classic.Level;
import ch.qos.logback.classic.LoggerContext;
import ch.qos.logback.classic.spi.LoggingEvent;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.NullSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.assertj.core.api.Assertions.assertThat;

class ForceLevelConverterTest {

    private String convert(boolean force, Level level) {
        ForceLevelConverter c = new ForceLevelConverter(force);
        c.setContext(new LoggerContext());
        c.start();
        LoggingEvent e = new LoggingEvent();
        e.setLevel(level);
        return c.convert(e);
    }

    @ParameterizedTest(name = "force=false, {0} → ''{1}''")
    @CsvSource(delimiter = '|', quoteCharacter = '\'', value = {
        "TRACE | 'TRACE'",
        "DEBUG | 'DEBUG'",
        "INFO  | 'INFO '",      // %-5p 처럼 오른쪽 공백 패딩
        "WARN  | 'WARN '",
        "ERROR | 'ERROR'",
    })
    void force_false면_기존레벨_5칸_패딩(String level, String expected) {
        assertThat(convert(false, Level.toLevel(level))).isEqualTo(expected);
    }

    @ParameterizedTest(name = "force=true, {0} → {1}")
    @CsvSource(delimiter = '|', value = {
        "TRACE | INFO SYS_TRC",
        "DEBUG | INFO SYS_DEB",
        "INFO  | INFO SYS_INF",
        "WARN  | INFO SYS_WRN",
        "ERROR | INFO SYS_ERR",
    })
    void force_true면_INFO_고정_SYS_약어(String level, String expected) {
        assertThat(convert(true, Level.toLevel(level))).isEqualTo(expected);
    }

    @ParameterizedTest
    @ValueSource(strings = {"true", "TRUE", " True "})
    void true_판정(String raw) {
        assertThat(ForceLevelConverter.parseFlag(raw)).isTrue();
    }

    @ParameterizedTest
    @NullSource
    @ValueSource(strings = {"", "false", "yes", "1", "on"})
    void false_판정(String raw) {
        assertThat(ForceLevelConverter.parseFlag(raw)).isFalse();
    }

    @Test
    void 기본_생성자는_static_FORCE_값을_따른다() {
        assertThat(new ForceLevelConverter().isForce()).isEqualTo(ForceLevelConverter.FORCE);
    }
}
```

### 5-2. 통합 테스트: 실제 `-D` → `static final` → 콘솔 출력

`static final`은 테스트 JVM이 뜰 때 결정되므로, **빌드 도구에서 JVM 옵션으로** 넣어야 합니다.
`@BeforeAll`에서 `System.setProperty()`를 호출하면 이미 늦습니다.

```java
@SpringBootTest
@ExtendWith(OutputCaptureExtension.class)
@Tag("force-level-on")
class ForceLevelConsoleIT {

    private static final Logger log = LoggerFactory.getLogger(ForceLevelConsoleIT.class);

    @Test
    void force_true면_콘솔에_INFO_SYS_약어로_출력(CapturedOutput output) {
        assertThat(ForceLevelConverter.FORCE).isTrue();       // -D 가 static final 에 반영됐는지
        log.warn("warn-msg");
        log.error("error-msg");
        assertThat(output.getOut())
            .contains("INFO SYS_WRN").contains("warn-msg")
            .contains("INFO SYS_ERR").contains("error-msg");
    }
}
```

**Gradle**

```groovy
tasks.named('test') {
    useJUnitPlatform { excludeTags 'force-level-on' }      // 기본 테스트는 미지정(false)
}

tasks.register('testForceLevelOn', Test) {
    useJUnitPlatform { includeTags 'force-level-on' }
    jvmArgs '-Dlog.level.force=true'                      // ★ JVM 기동 옵션으로 주입
    testClassesDirs = sourceSets.test.output.classesDirs
    classpath = sourceSets.test.runtimeClasspath
}
tasks.named('check') { dependsOn 'testForceLevelOn' }
```

**Maven (surefire)**

```xml
<plugin>
  <artifactId>maven-surefire-plugin</artifactId>
  <executions>
    <execution>
      <id>default-test</id>
      <configuration><excludedGroups>force-level-on</excludedGroups></configuration>
    </execution>
    <execution>
      <id>force-level-on</id>
      <goals><goal>test</goal></goals>
      <configuration>
        <groups>force-level-on</groups>
        <argLine>-Dlog.level.force=true</argLine>
      </configuration>
    </execution>
  </executions>
</plugin>
```

### 5-3. 실행 예시

```bash
# ① 미지정 → %-5p 와 동일
java -jar app.jar
# 2026-12-03 10:00:00.000 INFO  12345 --- [main] com.example.App : Started App
# 2026-12-03 10:00:01.000 WARN  12345 --- [main] com.example.App : disk 80%
# 2026-12-03 10:00:02.000 ERROR 12345 --- [main] com.example.App : connection failed

# ② true → INFO 고정 + SYS_약어
java -Dlog.level.force=true -jar app.jar
# 2026-12-03 10:00:00.000 INFO SYS_INF 12345 --- [main] com.example.App : Started App
# 2026-12-03 10:00:01.000 INFO SYS_WRN 12345 --- [main] com.example.App : disk 80%
# 2026-12-03 10:00:02.000 INFO SYS_ERR 12345 --- [main] com.example.App : connection failed

# ③ false 또는 true 외의 값 → ①과 동일
java -Dlog.level.force=false -jar app.jar
java -Dlog.level.force=yes   -jar app.jar

# ❌ 반영 안 됨
java -jar app.jar -Dlog.level.force=true        # -jar 뒤 = main(args)
java -jar app.jar --log.level.force=true        # Spring 인자 ≠ 시스템 프로퍼티
```

**적용 여부 확인**: `<configuration debug="true">`로 두면 시작할 때 다음 줄이 출력됩니다.

```
|-INFO in com.example.logging.ForceLevelConverter@... - log.level.force=true
```

---

## 6. `static final` 사용 시 주의할 점과 조회 타이밍 비교

### 6-1. 값이 결정되는 흐름

```
 javac                    값 없음 (메서드 호출이므로 컴파일 타임 상수 아님)
 JVM 기동                  -Dlog.level.force=true 를 System Properties 에 등록   ← 가장 먼저
 Logback 설정 로드          <conversionRule> 처리 → ForceLevelConverter 클래스 로딩
   ├ 링킹(준비)             FORCE = false   (기본값, 임시 상태)
   └ 초기화 <clinit>        FORCE = readForceFlag() = true   ← ★ 1회 확정
 Spring Boot 재설정         컨버터 인스턴스 재생성 → start() 재실행 (FORCE 는 그대로)
 main() 이후 setProperty   반영 안 됨 (final)
```

### 6-2. 체크리스트

| # | 주의점 | 증상 | 대응 |
|---|---|---|---|
| 1 | `-D`를 `-jar` 뒤에 씀 | 항상 false | `java -Dlog.level.force=true -jar app.jar` |
| 2 | `--log.level.force=true` / `application.yml` | 반영 안 됨 | 시스템 프로퍼티가 아님. 필요하면 7장 대안 |
| 3 | `main()`·`@PostConstruct`에서 `System.setProperty()` | 반영 안 됨 | 컨버터가 이미 초기화됨 |
| 4 | Docker/K8s에서 설정 | `-D`를 넣을 곳이 애매함 | `JAVA_TOOL_OPTIONS=-Dlog.level.force=true` 환경변수 (JVM이 자동 인식) |
| 5 | `<clinit>` 예외 | `%PARSER_ERROR`, `NoClassDefFoundError` | try/catch 폴백 (적용됨) |
| 6 | 같은 JVM에서 true/false 테스트 | 한쪽만 통과 | 생성자 주입 단위 테스트 + 별도 JVM 통합 테스트 |
| 7 | DevTools 재시작, WAR 공유 라이브러리 | 값 안 바뀜 / 앱 간 공유 | `static`은 클래스로더당 1개. JVM 재시작 필요 |
| 8 | JSON 수집 | 레벨 필터·알림 깨짐 | `log.level`은 원래 값 유지 (4장) |

### 6-3. 조회 타이밍 비교

| 방식 | 언제 읽나 | 실행 중 변경 | 성능 | 테스트 |
|---|---|---|---|---|
| **`static final` (이 문서)** | 클래스 초기화 1회 | ❌ 재시작 필요 | ⭐⭐⭐ | 생성자 분리 시 쉬움 |
| `start()`에서 `System.getProperty` | 설정 로드마다 | 설정 재로드 시 ✅ | ⭐⭐⭐ | 쉬움 |
| `convert()`에서 매번 조회 | 로그마다 | 즉시 ✅ | ⭐ (매 이벤트 조회) | 쉬움 |
| 패턴 옵션 `%forceLevel{${log.level.force:-false}}` | 설정 로드마다 | 설정 재로드 시 ✅ | ⭐⭐⭐ | 쉬움 |

`-D`로 기동할 때 한 번 정하고 운영 중에 바꾸지 않는다면 **`static final`로 충분하고 가장 단순**합니다.

---

## 7. 고민: 컨버터 안에서 시스템 프로퍼티를 읽는 게 최선일까?

### 결론

> **요구사항(기동 시 `-D`로 고정 / 형식이 정해짐)에는 현재 구조가 적절합니다.**
> 분기 규칙이 한 클래스에 모여 있고, 패턴은 `%forceLevel` 하나로 끝나며, 성능 부담도 없습니다.
> 다만 아래 상황이 생기면 대안을 검토하세요.

| 상황 | 추천 |
|---|---|
| `application.yml`/프로파일/`--인자`로도 제어하고 싶다 | 대안 A (springProperty + 옵션) |
| 커스텀 클래스를 유지보수하기 싫다 | 대안 B (`%replace`, 코드 0줄) |
| 환경별로 패턴 자체를 바꾸고 싶다 | 대안 C (`<springProfile>`) |

### 대안 A. Spring 설정과 연결: 컨버터는 유지하고 값만 옵션으로

```xml
<springProperty scope="context" name="LOG_LEVEL_FORCE" source="log.level.force" defaultValue="false"/>
<pattern>%d %clr(%forceLevel{${LOG_LEVEL_FORCE}}) [%t] %logger : %m%n</pattern>
```
```java
@Override
public void start() {
    String opt = getFirstOption();
    boolean effective = (opt != null) ? parseFlag(opt) : FORCE;   // 옵션 우선, 없으면 static final
    // ... effective 로 rendered[] 계산
}
```
→ `-D`, 환경변수(`LOG_LEVEL_FORCE`), `application.yml`, `--log.level.force=true`, 프로파일이 모두 동작합니다.

### 대안 B. 코드 없이: `%replace` + Spring `logging.pattern.level`

Logback 기본 변환어만으로도 같은 출력을 만들 수 있습니다.

```bash
java "-Dlogging.pattern.level=INFO SYS_%replace(%replace(%replace(%replace(%replace(%p){'TRACE','TRC'}){'DEBUG','DEB'}){'INFO','INF'}){'WARN','WRN'}){'ERROR','ERR'}" -jar app.jar
```

- Spring Boot 기본 패턴과, 직접 작성한 패턴의 `${LOG_LEVEL_PATTERN:-%5p}` 위치에 적용됩니다.
- 미지정 시 기본값은 `%5p`(오른쪽 정렬)이므로, `%-5p`가 필요하면 직접 작성한 패턴에서 `${LOG_LEVEL_PATTERN:-%-5p}`로 지정하세요.
- **단점:** 중첩 `%replace`는 읽기 어렵고 셸 따옴표 처리가 까다로우며, 로그마다 정규식 치환이 5번 일어납니다.

> `%.-3p`처럼 앞 3글자만 자르는 방법은 WARN이 `WAR`가 되어 `WRN` 요구사항과 맞지 않습니다.

### 대안 C. 프로파일로 패턴 분기

```xml
<springProfile name="force-level">
  <property name="LEVEL_PART" value="INFO SYS_%replace(...)"/>
</springProfile>
<springProfile name="!force-level">
  <property name="LEVEL_PART" value="%-5p"/>
</springProfile>
<pattern>%d ${LEVEL_PART} [%t] %logger : %m%n</pattern>
```

### 비교 요약

| 기준 | **컨버터 + static final (현재)** | 대안 A: 컨버터 + 옵션 | 대안 B: `%replace` |
|---|---|---|---|
| 코드 | 클래스 1개 | 클래스 1개 + XML 변수 | 없음 |
| 제어 수단 | `-D`, `JAVA_TOOL_OPTIONS` | `-D`, 환경변수, yml, `--인자`, 프로파일 | Spring 설정 전체 |
| 가독성 | 패턴이 간결 (`%forceLevel`) | 간결 | 패턴이 복잡 |
| 성능 | 최상 (미리 계산) | 최상 | 이벤트마다 정규식 치환 |
| 테스트 | 단위 테스트 쉬움 | 쉬움 | 통합 테스트만 가능 |
| 규칙 변경 (예: 약어 추가) | 코드 수정 | 코드 수정 | 패턴 수정 |

> 이 문서의 코드는 Logback 1.4/1.5, Spring Boot 3.x, Java 17 기준으로 작성했으며, 이 환경에서 직접 컴파일하거나 실행하지는 않았습니다.
> `conversionRule`의 `converterClass` 속성, `%replace` 문법, logstash-logback-encoder `<pattern>` provider 동작은
> 사용 중인 버전 문서에서 확인 후 적용하세요.
