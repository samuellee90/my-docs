# DBeaver처럼 SQL을 조회해 웹에 표로 출력하기 (Spring Boot + JDBC 샘플)

DBeaver에서 SQL을 실행하고 결과 그리드를 보는 작업을 Java 웹 앱으로 옮긴 최소 샘플이다.
브라우저에 SQL을 입력하면 서버가 JDBC로 실행하고, 컬럼과 행을 HTML 표로 돌려준다.

- 구성: Spring Boot 3 + `JdbcTemplate` + Thymeleaf, Java 17
- 파일: Java 3개, HTML 템플릿 1개, 설정 2개
- 예시 DB: Oracle (MySQL·PostgreSQL은 드라이버와 URL만 바꾸면 된다)

## 동작 흐름

1. 브라우저에서 `http://localhost:8080`에 접속해 SQL을 입력한다.
2. `QueryController`가 SQL을 받아 `QueryService`로 넘긴다.
3. `QueryService`가 `SELECT`/`WITH` 문인지 확인하고 `JdbcTemplate`으로 실행한다.
4. `ResultSetMetaData`에서 컬럼명을, `ResultSet`에서 행을 읽어 `QueryResult`로 묶는다.
5. `query.html`이 결과를 표로 그린다.

## 프로젝트 구조

```text
query-viewer/
├── pom.xml
└── src/main/
    ├── java/com/example/queryviewer/
    │   ├── QueryViewerApplication.java
    │   ├── QueryService.java
    │   └── QueryController.java
    └── resources/
        ├── application.yml
        └── templates/query.html
```

## DBeaver 접속 정보를 application.yml로 옮기기

DBeaver의 연결 편집(Edit Connection) → Main 탭 값을 그대로 옮기면 된다.
같은 화면의 **URL** 칸에 보이는 JDBC URL을 복사해 `spring.datasource.url`에 넣어도 된다.

| DBeaver 항목 | application.yml 키 | 예시 |
| --- | --- | --- |
| Host / Port / Database(Service name) | `spring.datasource.url` | `jdbc:oracle:thin:@//localhost:1521/XEPDB1` |
| Username | `spring.datasource.username` | `scott` |
| Password | `spring.datasource.password` | 환경변수 `DB_PASSWORD`로 주입 |
| Driver | `pom.xml` 의존성 | `com.oracle.database.jdbc:ojdbc11` |

DB별 드라이버와 URL 형식은 다음과 같다.

| DB | Maven 의존성 | JDBC URL 예시 |
| --- | --- | --- |
| Oracle | `com.oracle.database.jdbc:ojdbc11` | `jdbc:oracle:thin:@//localhost:1521/XEPDB1` |
| MySQL | `com.mysql:mysql-connector-j` | `jdbc:mysql://localhost:3306/testdb` |
| PostgreSQL | `org.postgresql:postgresql` | `jdbc:postgresql://localhost:5432/testdb` |

## pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>query-viewer</artifactId>
    <version>0.0.1</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-thymeleaf</artifactId>
        </dependency>

        <!-- 사용하는 DB 드라이버 하나만 남긴다 (버전은 Spring Boot가 관리) -->
        <dependency>
            <groupId>com.oracle.database.jdbc</groupId>
            <artifactId>ojdbc11</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## application.yml

```yaml
spring:
  datasource:
    url: jdbc:oracle:thin:@//localhost:1521/XEPDB1
    username: scott
    password: ${DB_PASSWORD}   # 비밀번호는 파일에 쓰지 않고 환경변수로 받는다

server:
  port: 8080
```

## QueryViewerApplication.java

```java
package com.example.queryviewer;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class QueryViewerApplication {
    public static void main(String[] args) {
        SpringApplication.run(QueryViewerApplication.class, args);
    }
}
```

## QueryService.java

SQL을 실행하고 컬럼명 목록과 행 목록을 돌려준다.
어떤 테이블이든 같은 코드로 표시할 수 있도록 `ResultSetMetaData`로 컬럼을 읽는다. DBeaver 결과 그리드와 같은 방식이다.

```java
package com.example.queryviewer;

import java.sql.ResultSetMetaData;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.ResultSetExtractor;
import org.springframework.stereotype.Service;

@Service
public class QueryService {

    /** 조회 결과: 컬럼명 목록 + 행 목록 */
    public record QueryResult(List<String> columns, List<List<Object>> rows) {}

    private static final int MAX_ROWS = 500;        // DBeaver의 "Result set fetch size"와 같은 역할
    private static final int TIMEOUT_SECONDS = 10;

    private final JdbcTemplate jdbc;

    public QueryService(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
        this.jdbc.setMaxRows(MAX_ROWS);
        this.jdbc.setQueryTimeout(TIMEOUT_SECONDS);
    }

    public QueryResult run(String sql) {
        String query = sql.strip();
        if (query.endsWith(";")) {                   // JDBC는 끝의 세미콜론을 허용하지 않는 DB가 많다 (예: Oracle)
            query = query.substring(0, query.length() - 1);
        }

        String lower = query.toLowerCase(Locale.ROOT);
        if (!lower.startsWith("select") && !lower.startsWith("with")) {
            throw new IllegalArgumentException("SELECT 또는 WITH로 시작하는 조회문만 실행할 수 있습니다.");
        }

        return jdbc.query(query, (ResultSetExtractor<QueryResult>) rs -> {
            ResultSetMetaData meta = rs.getMetaData();
            int columnCount = meta.getColumnCount();

            List<String> columns = new ArrayList<>();
            for (int i = 1; i <= columnCount; i++) {
                columns.add(meta.getColumnLabel(i));  // 별칭(AS)이 있으면 별칭을 쓴다
            }

            List<List<Object>> rows = new ArrayList<>();
            while (rs.next()) {
                List<Object> row = new ArrayList<>(columnCount);
                for (int i = 1; i <= columnCount; i++) {
                    row.add(rs.getObject(i));
                }
                rows.add(row);
            }
            return new QueryResult(columns, rows);
        });
    }
}
```

## QueryController.java

```java
package com.example.queryviewer;

import org.springframework.dao.DataAccessException;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class QueryController {

    private static final String DEFAULT_SQL = "SELECT * FROM emp";

    private final QueryService queryService;

    public QueryController(QueryService queryService) {
        this.queryService = queryService;
    }

    @GetMapping("/")
    public String form(Model model) {
        model.addAttribute("sql", DEFAULT_SQL);
        return "query";
    }

    @PostMapping("/")
    public String run(@RequestParam String sql, Model model) {
        model.addAttribute("sql", sql);
        long start = System.currentTimeMillis();
        try {
            model.addAttribute("result", queryService.run(sql));
            model.addAttribute("elapsedMs", System.currentTimeMillis() - start);
        } catch (IllegalArgumentException e) {
            model.addAttribute("error", e.getMessage());
        } catch (DataAccessException e) {
            // ORA-00942 같은 DB 원본 메시지를 보여준다
            model.addAttribute("error", e.getMostSpecificCause().getMessage());
        }
        return "query";
    }
}
```

## templates/query.html

`th:text`는 값을 HTML 이스케이프해서 출력하므로, 조회된 데이터에 태그가 들어 있어도 그대로 문자로 보인다.

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" lang="ko">
<head>
    <meta charset="UTF-8">
    <title>Query Viewer</title>
    <style>
        body  { font-family: sans-serif; margin: 24px; }
        textarea { width: 100%; height: 120px; font-family: monospace; }
        table { border-collapse: collapse; margin-top: 12px; font-size: 14px; }
        th, td { border: 1px solid #ccc; padding: 4px 8px; text-align: left; }
        th { background: #f2f2f2; }
        .null  { color: #999; font-style: italic; }
        .error { color: #c00; white-space: pre-wrap; }
    </style>
</head>
<body>
<h2>Query Viewer</h2>

<form method="post" action="/">
    <textarea name="sql" th:text="${sql}"></textarea>
    <button type="submit">실행</button>
</form>

<p class="error" th:if="${error}" th:text="${error}"></p>

<div th:if="${result}">
    <p th:text="|${result.rows().size()}행 · ${elapsedMs} ms|"></p>
    <table>
        <thead>
        <tr>
            <th th:each="col : ${result.columns()}" th:text="${col}"></th>
        </tr>
        </thead>
        <tbody>
        <tr th:each="row : ${result.rows()}">
            <td th:each="cell : ${row}">
                <span th:if="${cell == null}" class="null">NULL</span>
                <span th:unless="${cell == null}" th:text="${cell}"></span>
            </td>
        </tr>
        </tbody>
    </table>
</div>
</body>
</html>
```

## 실행

```bash
export DB_PASSWORD='비밀번호'
mvn spring-boot:run
# 브라우저에서 http://localhost:8080 접속 → SQL 입력 → 실행
```

## 주의사항

- **로컬·개발용 샘플이다.** 입력한 SQL을 그대로 실행하므로 외부에 공개하면 안 된다.
- **조회 전용 계정을 쓴다.** `SELECT`/`WITH`만 허용하는 검사는 실수 방지용일 뿐이다. 실제 보호는 `SELECT` 권한만 준 DB 계정으로 한다.
- **결과는 최대 500행, 10초까지만 받는다.** 큰 테이블을 실수로 전체 조회해도 서버가 멈추지 않게 하는 설정이다. `MAX_ROWS`, `TIMEOUT_SECONDS`로 조정한다.
- **고정된 쿼리만 보여줄 거라면** 입력 폼을 없애고, 컨트롤러에서 정해진 SQL을 `?` 바인딩 파라미터와 함께 `jdbc.queryForList(sql, param)`으로 실행하는 편이 안전하다.
