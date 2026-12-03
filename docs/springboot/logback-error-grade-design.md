# Logback 에러 등급(E1·E2·E3) 세분화 설계 가이드

> [Logback 강제 레벨 컨버터 구현 (log.level.force)](springboot/logback-custom-level-converter-impl.md)의 **후속 기능**입니다.
> 기존 5단계(TRACE~ERROR) 중 **ERROR를 E1·E2·E3로 세분화**한 자체 로그 레벨을 출력하고,
> 이 기능도 `ForceLevelConverter`에서 **시스템 프로퍼티로 켜고 끌 수 있게** 설계합니다.

---

## 0. 결론 먼저

| 질문 | 답 |
|---|---|
| Logback에 `E1` 같은 **새 레벨을 추가**할 수 있나? | **안 됩니다.** `ch.qos.logback.classic.Level`은 생성자가 private인 고정 클래스이고, SLF4J API도 `trace/debug/info/warn/error` 5개 메서드뿐입니다. |
| 그럼 어떻게? | **레벨은 ERROR로 그대로 두고, "등급"을 이벤트의 부가정보(메타데이터)로 붙인 뒤 컨버터가 출력할 때 `E1`로 바꿔 보여줍니다.** |
| 등급을 어디에 붙이나? | **SLF4J `Marker`를 권장합니다.** (`log.error(ErrorGrade.E1, "...", ex)`) 타입이 안전하고, 비용이 낮으며, Logback 필터·JSON 인코더와 바로 연동됩니다. |
| 등급을 안 붙인 ERROR는? | 설정으로 정합니다: 그대로 `ERROR` 출력(기본) 또는 기본 등급(예: `E3`) 부여. 예외 타입으로 자동 분류하는 방법도 단계적으로 추가할 수 있습니다. |
| 기존 기능과의 관계 | `log.level.force`와 **독립된 플래그**(`log.level.error-grade`)를 추가합니다. 둘 다 끄면 지금과 100% 같은 출력입니다. |

### 전체 구조

```
 애플리케이션 코드
   log.error(ErrorGrade.E1, "DB 연결 실패", ex)        ← Marker 로 등급 지정
   log.error("일반 에러", ex)                          ← 등급 없음
              │
              ▼  ILoggingEvent (level = ERROR, markers = [E1])
 ┌──────────────────────── ForceLevelConverter (확장) ────────────────────────┐
 │ static final Settings SETTINGS  ← 시스템 프로퍼티 (클래스 초기화 시 1회)      │
 │     force        : log.level.force               (기존)                    │
 │     gradeEnabled : log.level.error-grade         (신규)                    │
 │     defaultGrade : log.level.error-grade.default (신규, NONE | E1~E3)      │
 │                                                                           │
 │ convert(event)                                                            │
 │   ├ ERROR 아님 또는 gradeEnabled=false → 기존 로직 그대로                     │
 │   └ ERROR 이고 gradeEnabled=true                                           │
 │        grade = ErrorGradeResolver.resolve(event)                          │
 │                 ① Marker → ② KeyValue → ③ 예외 매핑 → ④ 기본 등급            │
 │        → 미리 계산한 문자열 반환 ("E1   " / "INFO SYS_E1")                   │
 └───────────────────────────────────────────────────────────────────────────┘
              │
              ▼
   Console (pattern)  : "E1    ..."  또는 "INFO SYS_E1 ..."
   JSON (OpenSearch)  : "log.level":"ERROR", "error.grade":"E1"   ← 레벨 필드는 유지
   Filter / Appender  : E1 만 별도 알림 Appender 로 라우팅 가능
```

---

## 1. 먼저 합의할 것: 등급 정의

**코드보다 먼저 등급의 의미와 운영 대응을 정해야 합니다.** 기준이 모호하면 개발자마다 등급을 다르게 붙여 쓸모가 없어집니다.

### 1-1. 등급 정의 (예시: 숫자가 작을수록 심각)

| 등급 | 의미 | 판단 기준 예시 | 운영 대응 |
|---|---|---|---|
| **E1** | 치명 (Critical) | 서비스 전체 장애, 데이터 유실·정합성 훼손, 결제·정산 실패 | **즉시 호출**(전화/PagerDuty), 5분 내 대응 |
| **E2** | 주요 (Major) | 일부 기능 장애, 외부 연동 실패(재시도 소진), 배치 실패 | Slack 알림, 업무시간 내 대응 |
| **E3** | 경미 (Minor) | 사용자 단건 오류, 재시도로 복구됨, 영향 범위가 작음 | 일간 리포트, 추이만 관찰 |
| (없음) | 미분류 ERROR | 등급을 아직 붙이지 않은 기존 코드 | 기본 등급 정책(3-3)에 따름 |

> 숫자 방향(E1이 가장 심각)은 장애 등급(P1, Sev1)의 관례와 같게 맞추는 것을 권장합니다.
> 반대로 쓰기로 했다면 문서와 코드 주석에 반드시 명시하세요.

### 1-2. 결정 체크리스트

| # | 결정할 항목 | 권장안 |
|---|---|---|
| 1 | 등급 개수 | E1~E3로 시작하고 나중에 확장 (enum에 추가만 하면 됨) |
| 2 | 숫자 방향 | E1 = 가장 심각 |
| 3 | 등급 없는 ERROR 출력 | 초기엔 `ERROR` 그대로(구분 가능), 정착 후 기본 등급 `E3` |
| 4 | WARN도 세분화? | 이번 범위에서 제외. 설계는 확장 가능하게 (8장) |
| 5 | 콘솔 표기 | 아래 2장 표 |
| 6 | JSON `log.level` 값 | **`ERROR` 유지**, 등급은 별도 필드 `error.grade` |
| 7 | 강제 규칙 | 신규 코드의 `log.error`는 등급 필수 (코드 리뷰나 ArchUnit으로 검사) |

---

## 2. 출력 형식 설계 (기존 기능과 조합)

### 2-1. 플래그 조합표

| `log.level.force` | `log.level.error-grade` | 일반 레벨 (INFO 예) | ERROR + Marker E1 | ERROR (등급 없음) |
|---|---|---|---|---|
| false | false | `INFO ` | `ERROR` | `ERROR` |
| true | false | `INFO SYS_INF` | `INFO SYS_ERR` | `INFO SYS_ERR` |
| false | **true** | `INFO ` | **`E1   `** | `ERROR` *(기본 등급 NONE일 때)* |
| true | **true** | `INFO SYS_INF` | **`INFO SYS_E1`** | `INFO SYS_ERR` *(NONE일 때)* |

- **하위 호환:** 새 플래그를 끄면 출력은 지금과 바이트 단위로 같습니다.
- **force 모드:** 기존 `SYS_ERR`의 약어 자리에 등급이 들어가 `SYS_E1`이 됩니다. 접두어 `INFO SYS_` 규칙은 유지됩니다.
- **일반 모드:** 기존 `%-5p` 규칙대로 5칸 패딩을 유지해서 열 정렬이 깨지지 않습니다.
- `log.level.error-grade.default=E3`으로 두면, 등급 없는 ERROR도 `E3   ` / `INFO SYS_E3`으로 출력됩니다.

### 2-2. 콘솔 출력 예시

```
# java -Dlog.level.error-grade=true -jar app.jar
2026-12-04 10:00:00.000 INFO  12345 --- [main]  c.e.OrderService : 주문 접수 id=42
2026-12-04 10:00:01.000 E1    12345 --- [main]  c.e.PayService   : 결제 승인 실패 - PG 응답 없음
2026-12-04 10:00:02.000 E3    12345 --- [main]  c.e.UserService  : 프로필 이미지 로드 실패 (재시도 성공)
2026-12-04 10:00:03.000 ERROR 12345 --- [main]  c.e.LegacyJob    : 등급 미지정 에러

# java -Dlog.level.force=true -Dlog.level.error-grade=true -jar app.jar
2026-12-04 10:00:01.000 INFO SYS_E1 12345 --- [main] c.e.PayService : 결제 승인 실패 - PG 응답 없음
```

---

## 3. 등급을 이벤트에 싣는 방법 비교

### 3-1. 후보

| 방법 | 사용 코드 | 장점 | 단점 | 판단 |
|---|---|---|---|---|
| **① SLF4J Marker** | `log.error(E1, "msg", ex)` | 타입 안전(상수), 비용 낮음, Logback 필터(`MarkerFilter`)·logstash `tags`와 바로 연동 | 호출부 수정 필요 | **기본 방식 (권장)** |
| ② KeyValue (SLF4J 2.x) | `log.atError().addKeyValue("grade","E1").log("msg")` | JSON에 구조화 필드로 출력 | 문자열 키라 오타 위험, 장황함 | 보조 (fluent API 사용 팀) |
| ③ 예외 타입 매핑 | `SQLException → E1` 설정 | 호출부 수정 없이 자동 분류 | 암묵적이라 같은 예외도 상황마다 심각도가 다른 경우 부정확 | **기본 등급 보완용** |
| ④ MDC | `MDC.put("grade","E1")` | 블록 단위 일괄 지정 | 스레드 단위라 누수·오염 위험, 비동기에서 누락 | ❌ 비권장 |
| ⑤ 로거 이름 매핑 | `com.example.pay.* → E1` | 코드 수정 없음 | 같은 클래스의 모든 에러가 같은 등급 | ❌ 너무 거침 |
| ⑥ 메시지 접두어 | `log.error("[E1] msg")` | 가장 쉬움 | 파싱 필요, 실수 많음, 검색 품질 저하 | ❌ 비권장 |

### 3-2. 해석 우선순위 (Resolver 체인)

```
 ERROR 이벤트
    │
    ├─① Marker 에 E1/E2/E3 이 있나?         ── 있으면 그 등급 (가장 명시적)
    │
    ├─② KeyValue "error.grade" 가 있나?     ── 있으면 그 등급
    │
    ├─③ 예외 클래스 매핑에 걸리나?            ── 원인(cause) 체인까지 확인
    │
    └─④ 기본 등급 (NONE → "ERROR" 그대로 / E3 등)
```

**명시적인 지정이 항상 자동 추론보다 우선합니다.** 여러 등급 Marker가 함께 붙어 있으면 **가장 심각한 등급**을 선택합니다.

### 3-3. 기본 등급 정책

| 값 | 등급 없는 ERROR 출력 | 언제 |
|---|---|---|
| `NONE` (기본) | `ERROR` | 도입 초기. 등급을 안 붙인 곳을 찾기 쉬움 |
| `E3` | `E3` | 등급 적용이 대부분 끝난 뒤 |
| `E2` | `E2` | 보수적으로 운영하고 싶을 때 (미분류도 놓치지 않음) |

---

## 4. 구현 설계

### 4-1. 클래스 구성

```
 com.example.logging
 ├── ErrorGrade                 enum E1, E2, E3  + 각 Marker 상수
 ├── ErrorGradeResolver         ILoggingEvent → Optional<ErrorGrade>  (순수 로직, 테스트 용이)
 ├── LevelFormatSettings        record (force, gradeEnabled, defaultGrade) + 시스템 프로퍼티 파싱
 ├── ForceLevelConverter        (기존 확장) 출력 문자열 캐시 + 분기
 └── ErrorGradeFilter           (선택) 특정 등급만 Appender 로 통과
```

### 4-2. `ErrorGrade`: 등급과 Marker

```java
package com.example.logging;

import org.slf4j.Marker;
import org.slf4j.MarkerFactory;

public enum ErrorGrade {
    E1(1), E2(2), E3(3);

    /** 작을수록 심각 */
    private final int severity;
    private final Marker marker;

    ErrorGrade(int severity) {
        this.severity = severity;
        this.marker = MarkerFactory.getMarker("ERROR_GRADE_" + name());   // 이름 충돌 방지용 접두어
    }

    public Marker marker() { return marker; }
    public int severity()  { return severity; }

    /** 사용 편의: log.error(ErrorGrade.E1.marker(), ...) 대신 static import 로 E1 사용 */
    public static final class Markers {
        public static final Marker E1 = ErrorGrade.E1.marker();
        public static final Marker E2 = ErrorGrade.E2.marker();
        public static final Marker E3 = ErrorGrade.E3.marker();
        private Markers() {}
    }

    public static ErrorGrade parse(String s) {
        if (s == null) return null;
        try { return valueOf(s.trim().toUpperCase(java.util.Locale.ROOT)); }
        catch (IllegalArgumentException e) { return null; }
    }
}
```

사용 예:

```java
import static com.example.logging.ErrorGrade.Markers.*;

log.error(E1, "결제 승인 실패 orderId={}", orderId, ex);
log.error(E3, "썸네일 생성 실패, 원본으로 대체 fileId={}", fileId);

// SLF4J 2.x fluent API
log.atError().addMarker(E2).setCause(ex).log("정산 배치 실패 jobId={}", jobId);
```

### 4-3. `ErrorGradeResolver`: 등급 판정 (순수 로직)

```java
package com.example.logging;

import ch.qos.logback.classic.spi.ILoggingEvent;
import ch.qos.logback.classic.spi.IThrowableProxy;
import org.slf4j.Marker;
import org.slf4j.event.KeyValuePair;

import java.util.List;
import java.util.Map;

public final class ErrorGradeResolver {

    public static final String KV_KEY = "error.grade";

    /** ③ 예외 클래스명 → 등급 (FQCN). 비어 있으면 매핑 단계 생략 */
    private final Map<String, ErrorGrade> exceptionMapping;

    public ErrorGradeResolver(Map<String, ErrorGrade> exceptionMapping) {
        this.exceptionMapping = Map.copyOf(exceptionMapping);
    }

    /** @return 판정된 등급, 없으면 null (→ 기본 등급 정책 적용) */
    public ErrorGrade resolve(ILoggingEvent event) {
        ErrorGrade g = fromMarkers(event.getMarkerList());
        if (g != null) return g;

        g = fromKeyValues(event.getKeyValuePairs());
        if (g != null) return g;

        return fromThrowable(event.getThrowableProxy());
    }

    // ① Marker: 여러 개면 가장 심각한 등급. 자식 Marker 참조(contains)까지 확인
    static ErrorGrade fromMarkers(List<Marker> markers) {
        if (markers == null || markers.isEmpty()) return null;
        ErrorGrade best = null;
        for (Marker m : markers) {
            for (ErrorGrade grade : ErrorGrade.values()) {
                if (m.contains(grade.marker()) && (best == null || grade.severity() < best.severity())) {
                    best = grade;
                }
            }
        }
        return best;
    }

    // ② KeyValue (SLF4J 2.x fluent API)
    static ErrorGrade fromKeyValues(List<KeyValuePair> kvs) {
        if (kvs == null) return null;
        for (KeyValuePair kv : kvs) {
            if (KV_KEY.equals(kv.key) && kv.value != null) {
                return ErrorGrade.parse(String.valueOf(kv.value));
            }
        }
        return null;
    }

    // ③ 예외 매핑: 바깥 예외 → cause 순서로 탐색 (최대 깊이 제한)
    ErrorGrade fromThrowable(IThrowableProxy tp) {
        if (exceptionMapping.isEmpty()) return null;
        for (int depth = 0; tp != null && depth < 10; depth++, tp = tp.getCause()) {
            ErrorGrade g = exceptionMapping.get(tp.getClassName());
            if (g != null) return g;
        }
        return null;
    }
}
```

> - `getMarkerList()`와 `getKeyValuePairs()`는 Logback 1.3+ API입니다. Spring Boot 3.x(Logback 1.4/1.5)에서 사용할 수 있습니다.
> - 예외 매핑은 **정확한 클래스명 일치**만 봅니다. 상속 관계까지 보려면 클래스 로딩이 필요해서 비용과 클래스로더 문제가 생기므로, 초기 버전에서는 제외를 권장합니다.

### 4-4. 설정값: 시스템 프로퍼티 (static final)

| 프로퍼티 | 기본값 | 설명 |
|---|---|---|
| `log.level.force` | `false` | (기존) `INFO SYS_xxx` 강제 표기 |
| `log.level.error-grade` | `false` | (신규) ERROR 등급 표기 사용 |
| `log.level.error-grade.default` | `NONE` | (신규) 등급 없는 ERROR 처리: `NONE` / `E1` / `E2` / `E3` |
| `log.level.error-grade.mapping` | (없음) | (신규, 선택) `java.sql.SQLException=E1,java.net.SocketTimeoutException=E2` |

```java
package com.example.logging;

import java.util.*;

/** 시스템 프로퍼티에서 1회 읽는 불변 설정. 어떤 입력에도 예외를 던지지 않는다. */
public record LevelFormatSettings(
        boolean force,
        boolean gradeEnabled,
        ErrorGrade defaultGrade,                 // null = NONE
        Map<String, ErrorGrade> exceptionMapping) {

    static final LevelFormatSettings DISABLED = new LevelFormatSettings(false, false, null, Map.of());

    public static LevelFormatSettings fromSystemProperties() {
        return from(LevelFormatSettings::safeGet);
    }

    static LevelFormatSettings from(java.util.function.Function<String, String> lookup) {
        try {
            return new LevelFormatSettings(
                    isTrue(lookup.apply("log.level.force")),
                    isTrue(lookup.apply("log.level.error-grade")),
                    ErrorGrade.parse(lookup.apply("log.level.error-grade.default")),   // NONE/오타 → null
                    parseMapping(lookup.apply("log.level.error-grade.mapping")));
        } catch (RuntimeException e) {
            return DISABLED;                     // <clinit> 실패 방지
        }
    }

    static Map<String, ErrorGrade> parseMapping(String raw) {
        if (raw == null || raw.isBlank()) return Map.of();
        Map<String, ErrorGrade> m = new HashMap<>();
        for (String pair : raw.split(",")) {
            String[] kv = pair.split("=", 2);
            if (kv.length != 2) continue;                       // 잘못된 항목은 건너뜀
            ErrorGrade g = ErrorGrade.parse(kv[1]);
            if (g != null && !kv[0].isBlank()) m.put(kv[0].trim(), g);
        }
        return Map.copyOf(m);
    }

    private static boolean isTrue(String s) {
        return s != null && "true".equalsIgnoreCase(s.trim());
    }

    private static String safeGet(String key) {
        try { return System.getProperty(key); } catch (SecurityException e) { return null; }
    }
}
```

### 4-5. `ForceLevelConverter` 확장

기존 구조(static final 설정 → `start()`에서 미리 계산 → `convert()`는 조회만)를 그대로 유지하고 **ERROR 분기만 추가**합니다.

```java
public class ForceLevelConverter extends ClassicConverter {

    static final String FORCED_PREFIX = "INFO SYS_";

    /** ★ 클래스 초기화 시 1회 (기존 FORCE 를 Settings 로 확장) */
    static final LevelFormatSettings SETTINGS = LevelFormatSettings.fromSystemProperties();

    private final LevelFormatSettings settings;
    private ErrorGradeResolver resolver;

    private final String[] rendered = new String[5];                      // TRACE..ERROR (기존)
    private final EnumMap<ErrorGrade, String> gradeRendered = new EnumMap<>(ErrorGrade.class);

    public ForceLevelConverter() { this(SETTINGS); }
    ForceLevelConverter(LevelFormatSettings settings) { this.settings = settings; }   // 테스트용

    @Override
    public void start() {
        rendered[0] = render(Level.TRACE);
        rendered[1] = render(Level.DEBUG);
        rendered[2] = render(Level.INFO);
        rendered[3] = render(Level.WARN);
        rendered[4] = render(Level.ERROR);                                // 등급 없는 ERROR 용
        for (ErrorGrade g : ErrorGrade.values()) {
            gradeRendered.put(g, renderGrade(g));                         // "E1   " 또는 "INFO SYS_E1"
        }
        resolver = new ErrorGradeResolver(settings.exceptionMapping());
        addInfo("level format settings = " + settings);
        super.start();
    }

    @Override
    public String convert(ILoggingEvent event) {
        Level level = event.getLevel();

        // ★ 신규 분기: ERROR + 등급 기능 ON 일 때만 Resolver 실행 (그 외 레벨은 비용 0)
        if (settings.gradeEnabled() && level.toInt() == Level.ERROR_INT) {
            ErrorGrade g = resolver.resolve(event);
            if (g == null) g = settings.defaultGrade();                   // NONE 이면 null 유지
            if (g != null) return gradeRendered.get(g);
        }

        int idx = indexOf(level);                                         // 기존 로직
        return idx >= 0 ? rendered[idx] : render(level);
    }

    String renderGrade(ErrorGrade g) {
        return settings.force() ? FORCED_PREFIX + g.name()               // INFO SYS_E1
                                : padRight(g.name(), 5);                 // "E1   "
    }

    String render(Level level) {                                          // 기존 그대로
        return settings.force() ? FORCED_PREFIX + abbreviate(level)
                                : padRight(level.toString(), 5);
    }

    // abbreviate(), padRight(), indexOf() 는 기존 구현 그대로
}
```

**성능 영향**
- ERROR가 아닌 이벤트: 정수 비교 1회가 추가될 뿐입니다.
- ERROR 이벤트: Marker 목록(보통 0~1개) 확인 + (매핑을 켠 경우) cause 체인의 Map 조회 몇 번. ERROR는 빈도가 낮아 영향이 무시할 수준입니다.
- 출력 문자열은 모두 `start()`에서 미리 만들어 둡니다.

---

## 5. 출력 채널별 설계

### 5-1. Console (pattern): 변경 없음

```xml
<conversionRule conversionWord="forceLevel" converterClass="com.example.logging.ForceLevelConverter"/>
<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} %clr(%forceLevel) ... : %m%n</pattern>
```

기존 `%forceLevel` 하나로 등급까지 출력되므로 **logback 설정 파일은 바꿀 필요가 없습니다.**

### 5-2. JSON (OpenSearch): 레벨 유지 + 등급 필드 추가

등급만 출력하는 변환어를 하나 더 두면, JSON에서 깔끔한 별도 필드로 쓸 수 있습니다.

```java
/** %errorGrade → "E1" / "" (ERROR 가 아니거나 등급 없음) */
public class ErrorGradeConverter extends ClassicConverter {
    private final ErrorGradeResolver resolver =
            new ErrorGradeResolver(ForceLevelConverter.SETTINGS.exceptionMapping());

    @Override
    public String convert(ILoggingEvent e) {
        if (e.getLevel().toInt() != Level.ERROR_INT) return "";
        ErrorGrade g = resolver.resolve(e);
        if (g == null) g = ForceLevelConverter.SETTINGS.defaultGrade();
        return g == null ? "" : g.name();
    }
}
```

```xml
<conversionRule conversionWord="errorGrade" converterClass="com.example.logging.ErrorGradeConverter"/>

<encoder class="net.logstash.logback.encoder.LoggingEventCompositeJsonEncoder">
  <providers>
    <timestamp/>
    <pattern>
      <omitEmptyFields>true</omitEmptyFields>          <!-- 등급 없으면 필드 생략 -->
      <pattern>
        {
          "log.level":   "%level",
          "error.grade": "%errorGrade",
          "message":     "%message"
        }
      </pattern>
    </pattern>
    <tags/>                                            <!-- Marker 이름도 tags 배열로 출력 -->
    <stackTrace/>
  </providers>
</encoder>
```

> ⚠️ **`log.level`은 반드시 `ERROR`로 유지하세요.** 레벨 필드를 `E1`으로 바꾸면 기존 ERROR 대시보드·알림·인덱스 매핑이 모두 영향을 받습니다.
> 등급은 `error.grade`(keyword)로 추가해, 기존 쿼리는 그대로 두고 `error.grade:E1` 조건만 더하면 되게 합니다.

### 5-3. 등급별 라우팅: E1만 별도 Appender로

Logback의 레벨 임계값 필터로는 E1을 구분할 수 없으므로, Marker 기반 필터를 사용합니다.

```java
/** 지정한 등급 이상(더 심각)만 통과시키는 필터 */
public class ErrorGradeFilter extends ch.qos.logback.core.filter.Filter<ILoggingEvent> {
    private ErrorGrade minGrade = ErrorGrade.E1;
    private final ErrorGradeResolver resolver = new ErrorGradeResolver(Map.of());

    public void setMinGrade(String g) { this.minGrade = ErrorGrade.parse(g); }

    @Override
    public FilterReply decide(ILoggingEvent e) {
        if (e.getLevel().toInt() != Level.ERROR_INT) return FilterReply.DENY;
        ErrorGrade g = resolver.resolve(e);
        return (g != null && g.severity() <= minGrade.severity()) ? FilterReply.NEUTRAL : FilterReply.DENY;
    }
}
```

```xml
<!-- E1 만 별도 알림용 Appender (예: Slack/Webhook, 별도 파일) -->
<appender name="CRITICAL" class="...">
  <filter class="com.example.logging.ErrorGradeFilter">
    <minGrade>E1</minGrade>
  </filter>
</appender>
```

### 5-4. Prometheus 메트릭 (선택)

로그 기반 알림 대신 메트릭으로 받고 싶다면, Micrometer 카운터를 올리는 Appender를 붙여 등급별 발생 수를 노출합니다.

```promql
# 5분간 E1 발생 시 알림
sum(increase(app_log_errors_total{grade="E1"}[5m])) > 0
```

---

## 6. 테스트 설계

```java
class ForceLevelConverterGradeTest {

    private String convert(LevelFormatSettings s, Level level, Marker marker) {
        ForceLevelConverter c = new ForceLevelConverter(s);
        c.setContext(new LoggerContext());
        c.start();
        LoggingEvent e = new LoggingEvent();
        e.setLevel(level);
        if (marker != null) e.addMarker(marker);
        return c.convert(e);
    }

    static LevelFormatSettings s(boolean force, boolean grade, ErrorGrade def) {
        return new LevelFormatSettings(force, grade, def, Map.of());
    }

    @Test void 등급OFF면_기존과_동일() {
        assertThat(convert(s(false, false, null), Level.ERROR, Markers.E1)).isEqualTo("ERROR");
        assertThat(convert(s(true,  false, null), Level.ERROR, Markers.E1)).isEqualTo("INFO SYS_ERR");
    }

    @Test void 등급ON_일반모드() {
        assertThat(convert(s(false, true, null), Level.ERROR, Markers.E1)).isEqualTo("E1   ");
        assertThat(convert(s(false, true, null), Level.ERROR, null)).isEqualTo("ERROR");      // NONE
        assertThat(convert(s(false, true, ErrorGrade.E3), Level.ERROR, null)).isEqualTo("E3   ");
    }

    @Test void 등급ON_force모드() {
        assertThat(convert(s(true, true, null), Level.ERROR, Markers.E2)).isEqualTo("INFO SYS_E2");
        assertThat(convert(s(true, true, null), Level.WARN,  Markers.E1)).isEqualTo("INFO SYS_WRN"); // WARN 은 무시
    }

    @Test void 여러_등급_Marker면_가장_심각한_등급() {
        Marker both = MarkerFactory.getDetachedMarker("both");
        both.add(Markers.E3);
        both.add(Markers.E1);
        assertThat(convert(s(false, true, null), Level.ERROR, both)).isEqualTo("E1   ");
    }

    @Test void 매핑_파싱은_잘못된_항목을_건너뛴다() {
        assertThat(LevelFormatSettings.parseMapping("a.B=E1, bad, c.D=E9 ,e.F = e2"))
            .isEqualTo(Map.of("a.B", ErrorGrade.E1, "e.F", ErrorGrade.E2));
    }
}
```

| 테스트 종류 | 검증 내용 |
|---|---|
| 단위 (위) | 플래그 4가지 조합 × 등급 있음/없음/기본 등급, 여러 Marker, 매핑 파싱 |
| Resolver 단위 | Marker > KeyValue > 예외 매핑 우선순위, cause 체인 깊이 제한 |
| 통합 (별도 JVM) | `-Dlog.level.error-grade=true`로 기동 → 콘솔 출력에 `E1` 확인 (이전 문서의 Gradle/Maven 설정 재사용) |
| 회귀 | 새 플래그 OFF일 때 기존 테스트가 전부 통과하는지 |

---

## 7. 도입 로드맵

| 단계 | 작업 | 플래그 | 효과 |
|---|---|---|---|
| **1. 기반** | `ErrorGrade`, Resolver, 컨버터 확장 배포 | `error-grade=false` | 출력 변화 없음 (안전 배포) |
| **2. 핵심 경로 표시** | 결제·정산·인증 등 핵심 경로에 `E1`/`E2` Marker 적용 | 개발·스테이징에서 `true` | 등급 표기 확인 |
| **3. 운영 적용** | 운영 `true`, 기본 등급 `NONE` | `true` | 미분류는 `ERROR`로 남아 남은 작업량이 보임 |
| **4. 관측 연동** | JSON `error.grade` 필드, Grafana 패널, E1 알림 | - | 등급별 대응 체계 가동 |
| **5. 정착** | 남은 ERROR 분류, 기본 등급 `E3`, (선택) 예외 매핑, 신규 코드 등급 강제 | `default=E3` | 모든 ERROR가 등급을 가짐 |

**신규 코드 등급 강제 (선택):** Marker 없는 `log.error(...)` 호출을 ArchUnit이나 정적 분석(PMD/Checkstyle 커스텀 룰)으로 경고하면 미분류 에러가 다시 늘어나지 않습니다.

---

## 8. 확장 포인트와 주의사항

| 항목 | 내용 |
|---|---|
| WARN 세분화 (W1, W2…) | 같은 방식으로 `WarnGrade` enum + Resolver 분기를 추가하면 됩니다. Level 자체는 그대로 둡니다. |
| 등급 추가 (E4) | enum에 값만 추가하면 됩니다. 출력 캐시는 `values()`로 자동 생성됩니다. |
| 외부 라이브러리 로그 | Spring, Hibernate 등 라이브러리의 ERROR에는 Marker가 없습니다 → 기본 등급이나 예외 매핑으로 분류됩니다. |
| `static final` 한계 | 기존과 같습니다. 기동 후에는 변경할 수 없고, `-D`는 `-jar` 앞에 둬야 합니다. 운영 중에 바꾸려면 이전 문서의 `<springProperty>` + 옵션 방식으로 전환하세요. |
| Marker 이름 충돌 | 다른 라이브러리도 `"E1"` 같은 짧은 이름을 쓸 수 있어 `ERROR_GRADE_` 접두어를 붙였습니다. |
| 등급 남용 | 모든 에러가 E1이면 알림 피로가 생깁니다. **E1 발생 건수를 주간 리뷰**해서 기준을 보정하세요. |
| AsyncAppender | Marker와 KeyValue는 이벤트에 함께 보관되므로 비동기 Appender에서도 유지됩니다(MDC 방식보다 안전). |

---

## 요약

1. Logback/SLF4J에는 **새 레벨을 추가할 수 없으므로**, 레벨은 ERROR로 두고 **등급을 Marker로 붙여 컨버터에서 표기만 바꿉니다.**
2. 등급 판정은 **Marker → KeyValue → 예외 매핑 → 기본 등급** 순서이고, 명시적인 지정이 항상 우선합니다.
3. 기존 `ForceLevelConverter`의 구조(static final 설정, 미리 계산, `%forceLevel` 하나로 출력)를 그대로 유지하고,
   **새 플래그 `log.level.error-grade`** 를 독립적으로 추가해 하위 호환을 보장합니다.
4. JSON에서는 `log.level=ERROR`를 유지하고 `error.grade` 필드를 추가해, **기존 대시보드는 그대로 두고 등급별 알림만 더합니다.**
5. 기술보다 **등급 정의와 운영 대응 합의**가 먼저입니다(1장).

> 이 문서는 Logback 1.4/1.5(SLF4J 2.x), Spring Boot 3.x, Java 17 기준의 설계 가이드이며, 코드는 직접 컴파일하거나 실행하지 않았습니다.
> `getMarkerList()`, `getKeyValuePairs()`, logstash-logback-encoder `<tags>`·`omitEmptyFields` 동작은 사용 중인 버전 문서에서 확인 후 적용하세요.
