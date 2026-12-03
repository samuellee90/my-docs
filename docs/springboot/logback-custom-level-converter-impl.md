# Spring Boot + Logback 커스텀 레벨 컨버터 구현 가이드

> 시스템 프로퍼티(`-D...`) 플래그에 따라 콘솔 로그 레벨을 **그대로 둘지(`INFO`)**,
> **커스텀 문자열을 주입할지(`INFO [SYS_DEB]` / `SYS_DEB`)** 결정하는 컨버터를 구현합니다.
>
> 함께 보면 좋은 문서
> - [Logback 커스텀 레벨 컨버터 + 시스템 프로퍼티 검토](java/logback-custom-level-converter.md)
> - [Java 컴파일 과정 & 런타임 실행 과정](java/java-compile-runtime.md)

---

## 0. 요구사항 정리

| 항목 | 내용 |
|---|---|
| 컨버터 | `ClassicConverter` 상속, `convert(ILoggingEvent)`에서 분기 |
| 설정 원천 | 시스템 프로퍼티 → `static final` 필드에 보관 (안전한 기본값/폴백 포함) |
| 분기 | 플래그 OFF → 원래 레벨 유지 / 플래그 ON → 커스텀 문자열 주입 |
| 등록 | `<conversionRule conversionWord="customLevel" converterClass="..."/>` |
| 적용 | Console Appender `PatternLayoutEncoder` (+ JSON 인코더 예시) |
| 검증 | ON / OFF / 미지정 각각 출력 확인 (단위 테스트 + 실행 예시) |

### 사용할 시스템 프로퍼티

| 프로퍼티 | 환경변수 폴백 | 기본값 | 의미 |
|---|---|---|---|
| `log.custom-level.enabled` | `LOG_CUSTOM_LEVEL_ENABLED` | `false` | 커스텀 레벨 주입 여부 |
| `log.custom-level.label` | `LOG_CUSTOM_LEVEL_LABEL` | `SYS_DEB` | 주입할 문자열 |
| `log.custom-level.mode` | `LOG_CUSTOM_LEVEL_MODE` | `APPEND` | `APPEND` → `INFO [SYS_DEB]`, `REPLACE` → `SYS_DEB` |

---

## 1. 커스텀 컨버터 Java 코드 (전체)

### 설계 포인트

```
 ┌─────────────────────────── CustomLevelConverter ───────────────────────────┐
 │                                                                            │
 │  static final Settings DEFAULTS                                            │
 │     = 클래스 초기화(<clinit>) 시 시스템 프로퍼티 → 환경변수 → 기본값 순으로 1회 조회 │
 │     = 어떤 경우에도 예외를 던지지 않음 (폴백: 비활성)                          │
 │                          │                                                 │
 │                          ▼                                                 │
 │  start()  ── 패턴 옵션 %customLevel{...} 이 있으면 덮어쓰기, 없으면 DEFAULTS 사용 │
 │           ── 레벨별 출력 문자열을 미리 계산(캐시)                              │
 │                          │                                                 │
 │                          ▼                                                 │
 │  convert(event) ── 캐시에서 꺼내 반환만 (로그마다 프로퍼티 조회·문자열 결합 없음) │
 └────────────────────────────────────────────────────────────────────────────┘
```

- **`static final`은 "기본값 공급원"** 역할만 합니다. 실제로 쓰는 값은 인스턴스 필드에 담습니다.
  덕분에 요구사항(static final로 받기)을 지키면서도 테스트와 재설정이 가능합니다.
- `<clinit>`에서 예외가 나면 `ExceptionInInitializerError`가 발생하고, 그 뒤로는 계속 `NoClassDefFoundError`가 납니다.
  이렇게 되면 Logback이 컨버터를 만들지 못해 패턴에 `%PARSER_ERROR`가 찍히므로, **초기화 코드는 절대 예외를 던지지 않게** 작성합니다.
- 라벨 값은 외부 입력이므로 줄바꿈·제어문자를 제거합니다(로그 위조 방지).

### `CustomLevelConverter.java`

```java
package com.example.logging;

import ch.qos.logback.classic.Level;
import ch.qos.logback.classic.pattern.ClassicConverter;
import ch.qos.logback.classic.spi.ILoggingEvent;

import java.util.List;
import java.util.Locale;
import java.util.function.Function;

/**
 * 시스템 프로퍼티 플래그에 따라 로그 레벨 문자열을 그대로 출력하거나
 * 커스텀 라벨을 주입하는 Logback 컨버터.
 *
 * <pre>
 * logback.xml
 *   &lt;conversionRule conversionWord="customLevel"
 *                   converterClass="com.example.logging.CustomLevelConverter"/&gt;
 *   %-5customLevel                    → 시스템 프로퍼티 기준
 *   %-5customLevel{true,SYS_DEB,APPEND} → 패턴 옵션으로 덮어쓰기 (enabled,label,mode)
 * </pre>
 */
public class CustomLevelConverter extends ClassicConverter {

    // ── 프로퍼티 키 ────────────────────────────────────────────────
    public static final String PROP_ENABLED = "log.custom-level.enabled";
    public static final String PROP_LABEL   = "log.custom-level.label";
    public static final String PROP_MODE    = "log.custom-level.mode";

    static final String DEFAULT_LABEL = "SYS_DEB";
    static final int    MAX_LABEL_LENGTH = 32;

    public enum Mode {
        /** INFO [SYS_DEB] */
        APPEND,
        /** SYS_DEB */
        REPLACE
    }

    /** 최종 설정값 (불변) */
    public record Settings(boolean enabled, String label, Mode mode) {
        static final Settings DISABLED = new Settings(false, DEFAULT_LABEL, Mode.APPEND);

        /**
         * lookup 함수로 값을 읽어 Settings 생성. 절대 예외를 던지지 않는다.
         * (테스트에서는 Map::get 을 넘겨 시스템 프로퍼티 없이 검증 가능)
         */
        static Settings from(Function<String, String> lookup) {
            try {
                boolean enabled = Boolean.parseBoolean(trimToNull(lookup.apply(PROP_ENABLED)));
                String label    = sanitizeLabel(lookup.apply(PROP_LABEL));
                Mode mode       = parseMode(lookup.apply(PROP_MODE));
                return new Settings(enabled, label, mode);
            } catch (RuntimeException e) {
                // <clinit> 안에서 예외가 터지면 클래스 자체를 못 쓰게 되므로 무조건 폴백
                return DISABLED;
            }
        }
    }

    /**
     * ★ 클래스 초기화(<clinit>) 시점에 1회 결정되는 기본 설정.
     *   - 컴파일 타임 상수가 아니므로 javac는 값을 계산하지 않는다.
     *   - java -D... 로 준 값은 JVM 기동 시 이미 등록되어 있으므로 여기서 정상 조회된다.
     *   - 이후 System.setProperty() 로 바꿔도 반영되지 않는다(final).
     */
    static final Settings DEFAULTS = Settings.from(CustomLevelConverter::readSystemOrEnv);

    // ── 인스턴스 상태 (start()에서 확정) ─────────────────────────────
    private Settings settings = DEFAULTS;
    /** Level.toInt() 기준 출력 문자열 캐시: TRACE, DEBUG, INFO, WARN, ERROR */
    private final String[] rendered = new String[5];

    @Override
    public void start() {
        settings = resolveSettings(getOptionList(), DEFAULTS);

        rendered[0] = render(Level.TRACE);
        rendered[1] = render(Level.DEBUG);
        rendered[2] = render(Level.INFO);
        rendered[3] = render(Level.WARN);
        rendered[4] = render(Level.ERROR);

        addInfo("CustomLevelConverter settings = " + settings);   // <configuration debug="true"> 에서 확인
        super.start();
    }

    @Override
    public String convert(ILoggingEvent event) {
        Level level = event.getLevel();
        int idx = indexOf(level);
        return idx >= 0 ? rendered[idx] : render(level);   // 이론상 없는 레벨이면 즉시 계산
    }

    /** 분기 로직: 비활성 → 기존 레벨 / 활성 → APPEND 또는 REPLACE */
    String render(Level level) {
        String original = level.toString();
        if (!settings.enabled()) {
            return original;                                   // ① 기존 레벨 유지
        }
        return switch (settings.mode()) {
            case APPEND  -> original + " [" + settings.label() + "]";  // ② INFO [SYS_DEB]
            case REPLACE -> settings.label();                          // ③ SYS_DEB
        };
    }

    Settings settings() {
        return settings;
    }

    // ── 내부 유틸 ───────────────────────────────────────────────────

    /** 패턴 옵션 %customLevel{enabled,label,mode} 가 있으면 해당 항목만 덮어쓴다. */
    static Settings resolveSettings(List<String> options, Settings base) {
        if (options == null || options.isEmpty()) {
            return base;
        }
        boolean enabled = option(options, 0) != null
                ? Boolean.parseBoolean(option(options, 0)) : base.enabled();
        String label = option(options, 1) != null
                ? sanitizeLabel(option(options, 1)) : base.label();
        Mode mode = option(options, 2) != null
                ? parseMode(option(options, 2)) : base.mode();
        return new Settings(enabled, label, mode);
    }

    private static String option(List<String> options, int i) {
        return i < options.size() ? trimToNull(options.get(i)) : null;
    }

    /** 시스템 프로퍼티 → 환경변수(대문자_언더스코어) 순으로 조회. 보안 예외도 흡수. */
    static String readSystemOrEnv(String key) {
        try {
            String v = System.getProperty(key);
            if (v != null) return v;
        } catch (SecurityException ignored) { }
        try {
            String envKey = key.toUpperCase(Locale.ROOT).replace('.', '_').replace('-', '_');
            return System.getenv(envKey);
        } catch (SecurityException ignored) {
            return null;
        }
    }

    static String sanitizeLabel(String raw) {
        String v = trimToNull(raw);
        if (v == null) return DEFAULT_LABEL;
        v = v.replaceAll("[\\p{Cntrl}]", "");                // 줄바꿈·제어문자 제거 (로그 위조 방지)
        if (v.isEmpty()) return DEFAULT_LABEL;
        return v.length() > MAX_LABEL_LENGTH ? v.substring(0, MAX_LABEL_LENGTH) : v;
    }

    static Mode parseMode(String raw) {
        String v = trimToNull(raw);
        if (v == null) return Mode.APPEND;
        try {
            return Mode.valueOf(v.toUpperCase(Locale.ROOT));
        } catch (IllegalArgumentException e) {
            return Mode.APPEND;                                // 잘못된 값 → 기본값
        }
    }

    private static String trimToNull(String s) {
        if (s == null) return null;
        String t = s.trim();
        return t.isEmpty() ? null : t;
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

> Java 17+ (Spring Boot 3.x 기준) 문법(`record`, switch 식)을 사용했습니다.
> Java 11 이하라면 `record`를 일반 final 클래스로, switch 식을 if/else로 바꾸면 됩니다.

---

## 2. `logback.xml` / `logback-spring.xml` 설정

### 2-1. 파일 이름: Spring Boot에서는 `logback-spring.xml` 권장

```
 logback.xml 인 경우
   ① Spring 시작 전, Logback이 스스로 logback.xml 로드  ← 컨버터 <clinit> 여기서 실행
   ② Spring Boot가 LoggingSystem으로 같은 파일을 다시 로드
      (컨버터 인스턴스는 새로 생성 → start() 다시 실행, static DEFAULTS는 그대로)
   → <springProperty>, <springProfile> 사용 불가

 logback-spring.xml 인 경우
   ① Spring Boot가 Environment 준비 후 직접 로드
   → <springProperty>, <springProfile> 사용 가능, application.yml 값 연동 가능
```

### 2-2. 기본 예시: PatternLayoutEncoder

```xml
<!-- src/main/resources/logback-spring.xml -->
<configuration>

  <!-- Spring Boot 기본 변환어(%clr, %wEx 등)와 기본 패턴 변수 -->
  <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

  <!-- ① 커스텀 컨버터 등록 -->
  <conversionRule conversionWord="customLevel"
                  converterClass="com.example.logging.CustomLevelConverter"/>

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
      <!--
        %-5level       : 기존 방식 (항상 원래 레벨)
        %-5customLevel : 플래그 OFF → INFO / ON → INFO [SYS_DEB] 또는 SYS_DEB
      -->
      <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %clr(%-5customLevel) %clr(${PID:- }){magenta} --- [%15.15t] %clr(%-40.40logger{39}){cyan} : %m%n${LOG_EXCEPTION_CONVERSION_WORD:-%wEx}</pattern>
      <charset>UTF-8</charset>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE"/>
  </root>
</configuration>
```

- `%clr(...)`는 이벤트의 **원래 레벨**로 색을 정하므로, 라벨을 바꿔도 INFO는 초록색, WARN은 노란색처럼 그대로 칠해집니다.
- 패딩(`%-5`)은 최소 폭이므로 `INFO [SYS_DEB]`처럼 길어져도 잘리지 않습니다. 열을 맞추고 싶다면 `%-15customLevel`처럼 폭을 늘리세요.

### 2-3. 분기 방식별 패턴 정리

| 목적 | 패턴 | 플래그 OFF | 플래그 ON |
|---|---|---|---|
| 기존 유지 (컨버터 미사용) | `%-5level` | `INFO` | `INFO` |
| 시스템 프로퍼티 따름 | `%-5customLevel` | `INFO` | `INFO [SYS_DEB]` (APPEND) |
| 옵션으로 강제 ON | `%-5customLevel{true}` | `INFO [SYS_DEB]` | `INFO [SYS_DEB]` |
| 옵션으로 REPLACE 강제 | `%-5customLevel{true,SYS_DEB,REPLACE}` | `SYS_DEB` | `SYS_DEB` |
| Logback 변수로 주입 | `%-5customLevel{${log.custom-level.enabled:-false}}` | `INFO` | `INFO [SYS_DEB]` |

### 2-4. (권장) Spring 설정값과 연결: `<springProperty>`

```xml
<configuration>
  <include resource="org/springframework/boot/logging/logback/defaults.xml"/>

  <!-- application.yml / 환경변수 / -D / --인자 모두 Spring Environment로 모임 -->
  <springProperty scope="context" name="CL_ENABLED" source="log.custom-level.enabled" defaultValue="false"/>
  <springProperty scope="context" name="CL_LABEL"   source="log.custom-level.label"   defaultValue="SYS_DEB"/>
  <springProperty scope="context" name="CL_MODE"    source="log.custom-level.mode"    defaultValue="APPEND"/>

  <conversionRule conversionWord="customLevel"
                  converterClass="com.example.logging.CustomLevelConverter"/>

  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
      <pattern>%d{HH:mm:ss.SSS} %clr(%-5customLevel{${CL_ENABLED},${CL_LABEL},${CL_MODE}}) [%t] %logger{36} : %m%n</pattern>
    </encoder>
  </appender>

  <root level="INFO"><appender-ref ref="CONSOLE"/></root>
</configuration>
```

```yaml
# application.yml (또는 application-dev.yml 처럼 프로파일별로)
log:
  custom-level:
    enabled: true
    label: SYS_DEB
    mode: APPEND
```

이렇게 하면 `-D`뿐 아니라 `--log.custom-level.enabled=true`(Spring 인자), `application.yml`, 환경변수
`LOG_CUSTOM_LEVEL_ENABLED=true`(relaxed binding)까지 모두 동작합니다.
`static final` 경로만 쓸 때는 **`-D`와 환경변수만** 동작합니다.

### 2-5. JSON 인코더 사용 시 (logstash-logback-encoder)

`LoggingEventCompositeJsonEncoder`의 `<pattern>` provider는 내부적으로 PatternLayout을 쓰므로,
`conversionRule`로 등록한 변환어를 그대로 쓸 수 있습니다.

```xml
<appender name="CONSOLE_JSON" class="ch.qos.logback.core.ConsoleAppender">
  <encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
    <providers>
      <timestamp><fieldName>@timestamp</fieldName></timestamp>
      <pattern>
        <pattern>
          {
            "log.level": "%level",
            "log.level_tag": "%customLevel",
            "log.logger": "%logger",
            "message": "%message"
          }
        </pattern>
      </pattern>
      <stackTrace/>
    </providers>
  </encoder>
</appender>
```

> ⚠️ **JSON에서는 `level` 필드 자체를 바꾸지 않는 것을 권장합니다.**
> OpenSearch, Grafana, Kibana의 대시보드와 알림은 보통 `log.level: ERROR` 같은 값으로 필터링합니다.
> `level`에 `INFO [SYS_DEB]`를 넣으면 이런 쿼리가 모두 깨지므로, **원래 레벨은 그대로 두고 별도 필드**(`log.level_tag` 등)에 넣으세요.

`co.elastic.logging.logback.EcsEncoder`는 `log.level`을 고정 형식으로 출력하므로 패턴 변환어를 끼울 수 없습니다.
ECS에서 표시가 필요하면 `<additionalField>`에 `${...}` 변수 치환(설정 로드 시 1회)을 쓰거나,
위의 CompositeJsonEncoder로 ECS 필드명을 맞춰 구성하는 편이 낫습니다.

---

## 3. 검증 및 테스트

### 3-1. 단위 테스트 (JUnit 5): 시스템 프로퍼티 없이 분기 로직 검증

`static final DEFAULTS`는 JVM당 한 번만 정해지므로, **분기 로직은 옵션(`setOptionList`)과 `Settings.from(Map::get)`으로 검증**합니다.

```java
package com.example.logging;

import ch.qos.logback.classic.Level;
import ch.qos.logback.classic.LoggerContext;
import ch.qos.logback.classic.spi.LoggingEvent;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.util.List;
import java.util.Map;

import static com.example.logging.CustomLevelConverter.*;
import static org.assertj.core.api.Assertions.assertThat;

class CustomLevelConverterTest {

    private String convert(List<String> options, Level level) {
        CustomLevelConverter c = new CustomLevelConverter();
        c.setContext(new LoggerContext());
        if (options != null) c.setOptionList(options);
        c.start();

        LoggingEvent e = new LoggingEvent();
        e.setLevel(level);
        return c.convert(e);
    }

    @ParameterizedTest(name = "[{index}] options={0}, level={1} → {2}")
    @CsvSource(delimiter = '|', value = {
        "false                  | INFO  | INFO",
        "true                   | INFO  | INFO [SYS_DEB]",
        "true                   | ERROR | ERROR [SYS_DEB]",
        "true;CUSTOM            | WARN  | WARN [CUSTOM]",
        "true;SYS_DEB;REPLACE   | INFO  | SYS_DEB",
        "true;SYS_DEB;replace   | DEBUG | SYS_DEB",
        "true;SYS_DEB;WRONG     | INFO  | INFO [SYS_DEB]",   // 잘못된 mode → APPEND 폴백
        "yes                    | INFO  | INFO",             // true 외 값은 false
    })
    void 옵션별_분기(String opts, String level, String expected) {
        assertThat(convert(List.of(opts.split(";")), Level.toLevel(level)))
                .isEqualTo(expected);
    }

    @Test
    void 프로퍼티_미지정이면_비활성_기본값() {
        Settings s = Settings.from(Map.<String, String>of()::get);
        assertThat(s).isEqualTo(new Settings(false, "SYS_DEB", Mode.APPEND));
    }

    @Test
    void 프로퍼티_지정시_반영() {
        Settings s = Settings.from(Map.of(
                PROP_ENABLED, " TRUE ",
                PROP_LABEL, "MY_TAG",
                PROP_MODE, "replace")::get);
        assertThat(s).isEqualTo(new Settings(true, "MY_TAG", Mode.REPLACE));
    }

    @Test
    void 라벨의_제어문자는_제거되고_빈값은_기본값() {
        assertThat(sanitizeLabel("A\nB\r\tC")).isEqualTo("ABC");
        assertThat(sanitizeLabel("   ")).isEqualTo("SYS_DEB");
        assertThat(sanitizeLabel("\n")).isEqualTo("SYS_DEB");
    }

    @Test
    void lookup이_예외를_던져도_초기화는_실패하지_않는다() {
        Settings s = Settings.from(k -> { throw new IllegalStateException("boom"); });
        assertThat(s.enabled()).isFalse();
    }
}
```

### 3-2. 통합 테스트: 실제 `-D` → `static final` 경로 검증 (별도 JVM)

`static final`은 테스트 JVM이 뜰 때 이미 결정되므로 **`@BeforeAll`에서 `System.setProperty()`를 호출하면 늦습니다**
(JUnit/Spring이 먼저 Logback을 초기화함). 빌드 도구에서 **JVM 시작 옵션으로 주입**해야 합니다.

```java
// src/test/java/com/example/logging/CustomLevelConsoleIT.java
@SpringBootTest
@ExtendWith(OutputCaptureExtension.class)
@Tag("custom-level-on")
class CustomLevelConsoleIT {

    private static final Logger log = LoggerFactory.getLogger(CustomLevelConsoleIT.class);

    @Test
    void 플래그_ON이면_콘솔에_라벨이_찍힌다(CapturedOutput output) {
        assertThat(CustomLevelConverter.DEFAULTS.enabled()).isTrue();   // -D 가 static final 에 반영됐는지
        log.info("hello");
        assertThat(output.getOut()).contains("INFO [SYS_DEB]").contains("hello");
    }
}
```

**Gradle**: 플래그 ON 전용 테스트 태스크(별도 JVM)

```groovy
tasks.named('test') {
    useJUnitPlatform { excludeTags 'custom-level-on' }   // 기본 테스트는 플래그 OFF
}

tasks.register('testCustomLevelOn', Test) {
    useJUnitPlatform { includeTags 'custom-level-on' }
    systemProperty 'log.custom-level.enabled', 'true'    // ★ JVM 시작 시 -D 로 주입
    testClassesDirs = sourceSets.test.output.classesDirs
    classpath = sourceSets.test.runtimeClasspath
}
tasks.named('check') { dependsOn 'testCustomLevelOn' }
```

**Maven**: surefire 실행을 두 번 구성

```xml
<plugin>
  <artifactId>maven-surefire-plugin</artifactId>
  <executions>
    <execution>
      <id>default-test</id>
      <configuration><excludedGroups>custom-level-on</excludedGroups></configuration>
    </execution>
    <execution>
      <id>custom-level-on</id>
      <goals><goal>test</goal></goals>
      <configuration>
        <groups>custom-level-on</groups>
        <systemPropertyVariables>
          <log.custom-level.enabled>true</log.custom-level.enabled>
        </systemPropertyVariables>
      </configuration>
    </execution>
  </executions>
</plugin>
```

> `systemPropertyVariables`는 surefire가 포크한 JVM에서 테스트 클래스보다 먼저 설정됩니다.
> Logback 초기화가 그보다 앞서는 특수한 구성이라면 `<argLine>-Dlog.custom-level.enabled=true</argLine>`을 쓰세요.

### 3-3. 실행 예시

```bash
# ① 미지정 → 기존 레벨
java -jar app.jar
# 2026-12-03 10:00:00.000 INFO  12345 --- [main] com.example.App : Started App

# ② false 명시 → 기존 레벨
java -Dlog.custom-level.enabled=false -jar app.jar
# 2026-12-03 10:00:00.000 INFO  12345 --- [main] com.example.App : Started App

# ③ true → APPEND (기본)
java -Dlog.custom-level.enabled=true -jar app.jar
# 2026-12-03 10:00:00.000 INFO [SYS_DEB] 12345 --- [main] com.example.App : Started App

# ④ true + REPLACE + 라벨 변경
java -Dlog.custom-level.enabled=true -Dlog.custom-level.mode=REPLACE -Dlog.custom-level.label=SYSDBG -jar app.jar
# 2026-12-03 10:00:00.000 SYSDBG 12345 --- [main] com.example.App : Started App

# ⑤ 환경변수 (Docker / K8s)
LOG_CUSTOM_LEVEL_ENABLED=true java -jar app.jar

# ❌ 동작 안 함: -jar 뒤의 값은 main(args) 인자
java -jar app.jar -Dlog.custom-level.enabled=true
# ❌ static final 경로에서는 동작 안 함 (2-4 springProperty 방식에서는 동작)
java -jar app.jar --log.custom-level.enabled=true
```

**설정이 어떻게 적용됐는지 확인하기**: `<configuration debug="true">`로 두면 시작할 때 아래처럼 출력됩니다.

```
|-INFO in com.example.logging.CustomLevelConverter@... - CustomLevelConverter settings = Settings[enabled=true, label=SYS_DEB, mode=APPEND]
```

---

## 4. `static final` 사용 시 주의할 점

### 4-1. 값이 정해지는 시점

```
 javac                   → 값 없음 (Boolean.parseBoolean(...)은 컴파일 타임 상수가 아님)
 JVM 기동                → -D 값을 System Properties에 등록       ← 가장 먼저
 Logback 설정 로드        → <conversionRule> 처리 중 컨버터 클래스 로딩
   └ 링킹(준비)           → DEFAULTS = null (임시 기본값)
   └ 초기화 <clinit>      → DEFAULTS = Settings.from(...)        ← ★ 여기서 1회 확정
 Spring Boot 재설정       → 새 컨버터 인스턴스 + start() 재실행 (DEFAULTS는 그대로)
 main() 이후 setProperty → 반영 안 됨
```

### 4-2. 체크리스트

| # | 주의점 | 증상 | 대응 |
|---|---|---|---|
| 1 | `-D`를 `-jar` 뒤에 씀 | 항상 비활성 | `java -D... -jar app.jar` 순서 |
| 2 | `main()`이나 `@PostConstruct`에서 `System.setProperty()` | 반영 안 됨 | `-D`/환경변수 사용, 또는 springProperty 방식 |
| 3 | `application.yml`/`--인자`로 설정 | 반영 안 됨 | 시스템 프로퍼티가 아님 → springProperty 방식 |
| 4 | `<clinit>`에서 예외 발생 | `%PARSER_ERROR`, 이후 `NoClassDefFoundError` | 전체 try/catch + 폴백 (위 코드처럼) |
| 5 | 테스트에서 ON/OFF 전환 | 한쪽만 통과 | 로직은 옵션으로 테스트, `-D` 경로는 별도 JVM |
| 6 | DevTools 재시작 | 값이 안 바뀜 | Logback이 기동 초기에 base 클래스로더로 컨버터를 로드하면 재시작 시 `<clinit>`이 다시 돌지 않을 수 있음. **JVM 재시작 필요** |
| 7 | WAR + 공용 톰캣에 logback을 공유 라이브러리로 둠 | 앱마다 값 분리 안 됨 | `static`은 클래스로더당 1개. 앱별 클래스로더에 두거나 인스턴스 설정 사용 |
| 8 | `convert()`에서 매번 `System.getProperty()` | 로그량 많을 때 부담 | `start()`에서 1회 계산 + 캐시 |
| 9 | 외부 라벨 값 그대로 출력 | 줄바꿈으로 가짜 로그 줄 생성 가능 | 제어문자 제거, 길이 제한 |

### 4-3. 조회 타이밍 비교

| 방식 | 언제 읽나 | 실행 중 변경 반영 | 성능 | 테스트 | 비고 |
|---|---|---|---|---|---|
| `static final` 직접 | 클래스 초기화 1회 | ❌ JVM 재시작 | ⭐⭐⭐ (JIT 상수화) | 어려움 | 가장 단순 |
| `static final` + Holder 클래스 | 첫 `start()`/`convert()` 때 1회 | ❌ | ⭐⭐⭐ | 어려움 | 클래스가 일찍 로드돼도 조회를 늦출 수 있음 |
| `start()`에서 조회 (옵션/변수) | 설정 로드마다 | ✅ 설정 재로드(scan, Spring 재초기화) 시 | ⭐⭐⭐ | 쉬움 | **권장** |
| `convert()`마다 `System.getProperty` | 로그 이벤트마다 | ✅ 즉시 | ⭐ | 쉬움 | 런타임 토글이 꼭 필요할 때만 |
| `<springProperty>` | Spring Environment 준비 후 | ✅ (재초기화 시) | ⭐⭐⭐ | 쉬움 | yml, 프로파일, 환경변수 통합 |

이 문서의 구현은 **`static final`(기본값) + `start()`(덮어쓰기와 캐시)** 를 합친 형태로,
요구사항을 지키면서 위 표의 장점을 함께 가져갑니다.

---

## 5. 고민: 커스텀 클래스 안에서 시스템 프로퍼티를 읽는 게 최선일까?

### 결론

> **"레벨 옆에 고정 문자열을 붙이거나 바꾸는 것"이 목적이라면, 커스텀 클래스 없이 Spring Boot 설정만으로 충분합니다.**
> 레벨별로 다른 라벨을 붙이는 등 **로직이 필요할 때만** 커스텀 컨버터를 쓰고,
> 그때도 프로퍼티는 클래스 안에서 직접 읽기보다 **Logback/Spring 설정에서 옵션으로 주입**하는 방식이 낫습니다.

### 대안 A. 코드 없이: `logging.pattern.level` (Spring Boot 기본 기능)

Spring Boot 기본 콘솔 패턴은 레벨 부분을 `${LOG_LEVEL_PATTERN:-%5p}`로 정의하고 있고,
이 값은 `logging.pattern.level` 설정으로 바꿀 수 있습니다.

```bash
# 컨버터 클래스도, logback.xml 도 필요 없음
java -Dlogging.pattern.level="%5p [SYS_DEB]" -jar app.jar
# 또는 application-sysdeb.yml 에 logging.pattern.level: "%5p [SYS_DEB]" 넣고 --spring.profiles.active=sysdeb
```

직접 만든 `logback-spring.xml`에서도 같은 변수를 쓰면 똑같이 동작합니다.

```xml
<pattern>%d %clr(${LOG_LEVEL_PATTERN:-%5p}) [%t] %logger : %m%n</pattern>
```

### 대안 B. 순수 Logback: 변수로 접미사 주입

```xml
<pattern>%d %-5level${LEVEL_SUFFIX:-} [%t] %logger : %m%n</pattern>
```
```bash
java "-DLEVEL_SUFFIX= [SYS_DEB]" -jar app.jar
```

### 대안 C. 프로파일로 패턴 자체 분기: `<springProfile>`

```xml
<springProfile name="sysdeb">
  <property name="LEVEL_PART" value="%-5level [SYS_DEB]"/>
</springProfile>
<springProfile name="!sysdeb">
  <property name="LEVEL_PART" value="%-5level"/>
</springProfile>
<!-- 패턴에서 ${LEVEL_PART} 사용 -->
```

### 대안 D. 그 밖의 방법

| 방법 | 적합한 경우 | 단점 |
|---|---|---|
| Janino `<if condition='property("...").equals("true")'>` | Spring 없이 XML 안에서 분기 | Janino 의존성 추가 필요 |
| MDC (`MDC.put("tag","[SYS_DEB]")` + `%X{tag}`) | **요청/스레드 단위**로 표시할 때 | 전역 토글 용도로는 과함 |
| Actuator `/actuator/loggers` | 레벨 자체를 런타임에 바꿀 때 | 라벨 주입과는 다른 목적 |
| `logback.configurationFile` / `logging.config`로 설정 파일 교체 | 환경별로 설정이 크게 다를 때 | 설정 파일 중복 |

### 선택 가이드

```
 레벨 문자열에 고정 라벨만 붙이면 되나?
   ├─ 예 ── Spring Boot 사용? ── 예 ──▶ 대안 A: logging.pattern.level  (코드 0줄)
   │                          └ 아니오 ▶ 대안 B: ${LEVEL_SUFFIX:-}
   │
   └─ 아니오 (레벨별 다른 라벨, 조건부 치환, 계산 필요)
         ▼
      커스텀 컨버터 사용
         ├─ Spring Boot ──▶ logback-spring.xml + <springProperty> → %customLevel{...} 옵션 주입  (2-4)
         └─ 순수 Logback ─▶ %customLevel{${prop:-false}} 옵션 주입
         (클래스 안 static final 시스템 프로퍼티 조회는 "옵션이 없을 때의 기본값"으로만 사용)

 JSON 로그(OpenSearch 등)로 수집?
   └─ level 필드는 원래대로 두고, 별도 필드로 라벨 추가  (2-5)
```

### 비교 요약

| 기준 | 클래스 안 static final 직접 조회 | 옵션 주입 컨버터 | `logging.pattern.level` |
|---|---|---|---|
| 코드량 | 컨버터 1개 | 컨버터 1개 | **없음** |
| 설정 원천 | `-D`, (구현 시) 환경변수 | `-D`, 환경변수, yml, 프로파일 | `-D`, 환경변수, yml, 프로파일 |
| 실행 중 변경 | ❌ | 재초기화 시 ✅ | 재초기화 시 ✅ |
| 테스트 용이성 | 낮음 | 높음 | 높음 (설정만 바꿈) |
| 복잡한 로직 | ✅ | ✅ | ❌ (패턴 문자열만) |
| 프로퍼티 이름 결합도 | 코드에 하드코딩 | XML에서 관리 | Spring 표준 |

> 이 문서의 코드는 Logback 1.4/1.5, Spring Boot 3.x, Java 17 기준으로 작성했으며, 이 환경에서 직접 컴파일하거나 실행하지는 않았습니다.
> `conversionRule`의 `converterClass` 속성, `logging.pattern.level`, logstash-logback-encoder의 `<pattern>` provider 동작은
> 사용 중인 버전 문서에서 한 번 확인 후 적용하세요.
