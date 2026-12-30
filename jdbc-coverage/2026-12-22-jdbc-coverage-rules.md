# JDBC Coverage는 구현율을 어떻게 세나: 찾는 규칙과 판정 기준

- 분류: jdbc-coverage
- 날짜: 2026-12-22
- 관련: [JDBC Coverage](https://github.com/Srltas/jdbc-coverage), [대시보드](https://srltas.github.io/jdbc-coverage/), [분석 규칙 전문](https://github.com/Srltas/jdbc-coverage/blob/main/docs/ANALYSIS_RULES.md)

## 요약
JDBC 표준이 정한 메서드 816개를 드라이버 소스에서 하나씩 찾아 본문을 읽고, 실제로 일하는 코드가 들어 있는 비율을 낸다. 드라이버를 실행하거나 DB에 접속하지는 않는다.

## 목적
이 도구를 처음 보는 사람이 숫자가 어떻게 나오는지, 어디까지 믿어도 되는지 알 수 있게 정리한다.

## 배경
JDBC는 자바 프로그램이 DB를 쓰는 표준 방법이다. 표준은 대부분 메서드의 이름과 인자만 정하고, 안의 코드는 DB마다 있는 드라이버가 채운다. 메서드가 있어도 안에서 "지원하지 않음" 예외만 던지는 경우가 많아서, 이름만 세어서는 얼마나 구현했는지 알 수 없다.

## 범위 / 방법
- 대상은 CUBRID, PostgreSQL, MySQL, MariaDB, MSSQL 드라이버의 공개 소스다.
- 규칙은 도구의 코드와 규칙 문서(규칙 버전 spec-4)를 읽고 정리했다.
- 숫자와 예시 코드는 2026-12-22에 받은 각 드라이버의 최신 소스를 도구 2.2.0으로 분석한 결과다. 커밋은 참고에 적었다.
- 처음에는 spec-3으로 썼고, 2026-12-31에 spec-4로 다시 계산해 고쳤다.

## 발견 / 관찰

### 1. 한 장으로 보는 흐름

```mermaid
flowchart TB
  L["① 표준 목록<br/>메서드 816개"] --> C["② 담당 클래스<br/>정하기"]
  C --> M{"③ 이름과 인자가<br/>같은 메서드가<br/>있나"}
  M -->|"못 찾음"| N["없음"]
  M -->|"찾음"| B{"④ 본문에<br/>일하는 코드가<br/>있나"}
  B -->|"아니오"| S["스텁"]
  B -->|"예"| I["구현"]
  I --> R["구현율<br/>구현 ÷ 816"]
  classDef on fill:#ddf4ff,stroke:#0969da,color:#0a3069
  classDef st fill:#ffebe9,stroke:#cf222e,color:#82071e
  class I,R on
  class S st
```

- **구현**: 실제로 일하는 코드가 있다. 구현율은 이것만 센다.
- **스텁**: 메서드는 있지만 껍데기다. 빈 값만 돌려주거나 예외만 던진다.
- **없음**: 소스에 담당 클래스나 메서드가 없다.

### 2. 무엇을 찾나: 표준이 정한 816개

- 기준은 JDK 26의 `java.sql`과 `javax.sql`이다. 여기서 드라이버가 구현할 몫인 인터페이스만 고른다.
- 이름이 같아도 인자가 다르면 따로 센다. `getString(int)`와 `getString(String)`은 두 개다.

| 묶음 | 메서드 | 예 | 구현율에 |
|---|---:|---|---|
| 주력 JDBC | 816 | `Connection`, `Statement`, `ResultSet`, `DatabaseMetaData` | 넣음 |
| 주변부 | 60 | `SQLInput`, `SQLOutput` | 따로 집계 |
| 분산 트랜잭션(XA) | 13 | `XAResource`, `Xid` | 따로 집계 |
| 제외 | | `SQLData`, `ConnectionEventListener`, `RowSet` 계열 | 세지 않음 |

- 주변부는 대부분의 드라이버가 지원하지 않는 인터페이스라 따로 집계한다.
- `SQLData`는 애플리케이션이, `ConnectionEventListener`는 커넥션 풀이 구현하는 것이라 드라이버의 몫이 아니다.

### 3. 어디서 찾나: 담당 클래스, 부모 클래스, JDK 기본 구현 순서

![담당 클래스, 부모 클래스, JDK 기본 구현 순서로 찾은 실제 사례 네 가지](img/jdbc-coverage-rules-path.svg)

- ① 인터페이스마다 그 드라이버를 대표하는 **담당 클래스**를 하나 정하고, 거기서 먼저 찾는다.
- ② 담당 클래스에 없으면 부모 클래스로 올라간다.
- ③ 그래도 없으면 JDK가 제공하는 기본 구현을 본다. 실제로 부르면 그 코드가 실행되기 때문이다.
- 담당 클래스는 드라이버에 따라 인터페이스 5개에서 20개를 미리 정해 두었다. 나머지는 추상 클래스나 래퍼보다 본체 클래스를 먼저 고르는 규칙으로 정한다.
- 미리 정한 클래스가 소스에서 사라지면 분석이 실패한다. 다른 클래스로 조용히 바뀌어 숫자가 달라지는 일을 막는다.

담당 클래스의 예:

| 드라이버 | `Connection` | `ResultSet` |
|---|---|---|
| CUBRID | `CUBRIDConnection` | `CUBRIDResultSet` |
| PostgreSQL | `PgConnection` | `PgResultSet` |
| MySQL | `ConnectionImpl` | `UpdatableResultSet` |
| MariaDB | `Connection` | `UpdatableResult` |
| MSSQL | `SQLServerConnection43` | `SQLServerResultSet` |

### 4. 무엇을 구현으로 보나

판정은 셋이지만 결과에는 이유까지 여덟 가지 상태로 남는다.

| 판정과 상태 | 본문의 모양 | 실제 예 | CUBRID 개수 |
|---|---|---|---:|
| **구현**<br>`FULLY_IMPLEMENTED` | 값을 계산하거나 상태를 바꾸거나 서버와 통신한다 | `setMaxRows(int)` (아래 코드) | 389 |
| **구현**<br>`DELEGATES` | 다른 메서드를 불러 결과를 그대로 돌려준다 | `return getString(findColumn(columnName));` | 63 |
| **구현**<br>`CONSTANT_ANSWER` | 상수가 곧 답인 메서드가 상수를 돌려준다 | `return "CUBRID";` | 123 |
| **구현**<br>`PARTIAL` | 일부 경우만 처리하고 나머지는 "지원하지 않음" 예외다 | PostgreSQL `executeUpdate(String, int[])` | 0 |
| **스텁**<br>`RETURNS_DEFAULT` | 아무 일도 하지 않거나 정해진 값만 돌려준다 | `return null;` | 26 |
| **스텁**<br>`THROWS_UNSUPPORTED` | 어떻게 불러도 "지원하지 않음" 예외다 | `throw CUBRIDException.notSupported();` | 156 |
| **스텁**<br>`THROWS_SQL_EXCEPTION` | 위와 같고 예외가 `SQLException` 계열이다 | MSSQL `setArray(int, Array)` | 0 |
| **없음**<br>`NOT_FOUND` | 클래스나 메서드가 없다 | CUBRID에는 `java.sql.Array`를 구현한 클래스가 없다 | 59 |

본문을 볼 때는 위에서부터 차례로 묻고, 처음 "예"가 나온 것으로 정한다.

![본문을 판정하는 순서. 질문 여섯 개를 차례로 묻고 처음 예가 나온 것으로 정한다](img/jdbc-coverage-rules-order.svg)

### 5. 헷갈리기 쉬운 판정

**같은 `return false`인데 판정이 다르다.** 아래 두 메서드의 본문은 `checkIsOpen(); return false;`로 똑같다.

| CUBRID 메서드 | 묻는 것 | 판정 |
|---|---|---|
| `DatabaseMetaData.supportsStoredProcedures()` | 제품의 정해진 특성 | 구현. 상수가 답이 된다 |
| `DatabaseMetaData.isReadOnly()` | 지금의 상태 | 스텁. 확인하지 않고 늘 같은 값을 준다 |

- 상수가 답인 메서드는 147개를 미리 정해 두었다. 제품 이름, 최대 길이, 기능 지원 여부를 묻는 것들이다.

**예외를 던진다고 모두 스텁은 아니다.** 잘못된 인자를 거르는 예외는 정상 코드다. CUBRID `Statement.setMaxRows(int)`는 구현이다.

```java
checkIsOpen();
if (max < 0) {
    throw con.createCUBRIDException(CUBRIDJDBCErrorCode.invalid_value, null);
}
max_rows = max;
```

**드라이버에 메서드가 없어도 "없음"이 아닐 수 있다.** JDK가 기본 구현을 둔 메서드가 50개 있고, 그때는 JDK 코드를 읽고 판정한다.

| CUBRID에 없는 메서드 | JDK 기본 구현 | 판정 |
|---|---|---|
| `Statement.getLargeUpdateCount()` | 예외만 던진다 | 스텁 |
| `DatabaseMetaData.supportsRefCursors()` | `return false;` | 구현. 상수가 답이 된다 |

**받은 인자를 쓰지 않으면 구현으로 세되 표시를 남긴다.** CUBRID `Statement.executeUpdate(String, int[])`는 두 번째 인자를 쓰지 않아서, 결과의 `unusedParams`에 `columnIndexes`가 적힌다.

### 6. 결과: 2026-12-22

![CUBRID의 표준 메서드 816개를 판정별로 칠한 그림. 구현 575, 스텁 182, 없음 59](img/jdbc-coverage-rules-grid.svg)

| 드라이버 | 구현 | 스텁 | 없음 | 구현율 | JDBC 4.2까지 |
|---|---:|---:|---:|---:|---:|
| CUBRID | 575 | 182 | 59 | **70.5%** | 72.7% |
| PostgreSQL | 592 | 196 | 28 | 72.5% | 74.6% |
| MySQL | 725 | 45 | 46 | 88.8% | 91.9% |
| MariaDB | 731 | 57 | 28 | 89.6% | 92.5% |
| MSSQL | 721 | 55 | 40 | 88.4% | 91.1% |

- "JDBC 4.2까지"는 자바 8까지 나온 메서드 776개만 센 값이다.

### 7. 어디까지 믿어도 되나

| 질문 | 답할 수 있나 | 이유 |
|---|---|---|
| 어떤 메서드가 아직 비어 있나 | 예 | 메서드마다 판정이 남는다 |
| 한 드라이버가 얼마나 늘었나 | 예 | 같은 규칙 버전 안에서 견줄 때만 그렇다 |
| 그 기능이 맞게 동작하나 | 아니오 | 버그가 있어도 코드가 있으면 구현이다 |
| 상수로 준 답이 사실인가 | 아니오 | 지원 여부를 잘못 답해도 구현이다 |
| 어느 드라이버가 더 완성됐나 | 참고만 | 오차를 전수 검토로 잰 드라이버는 CUBRID뿐이다 |

- **정확도**: CUBRID의 816개를 AI 에이전트가 소스로 따로 검토했을 때, 구현 여부가 도구와 같은 것은 97.1%(792개)였다. 검토로 잰 구현율은 69.5%로 도구의 70.5%보다 1.0%p 낮다. 다른 드라이버는 이렇게 검토하지 않았다.
- **spec-4에서 바로잡은 것**: 2026-12-30에 다섯 드라이버의 구현 판정을 모두 다시 훑어, 실제로는 스텁인 메서드 45개를 찾았다. 예외를 도우미 메서드에 맡기거나, 잠금 구문 안에서 예외만 던지거나, 로그나 상태 검사만 하고 빈 값을 돌려주는 코드였다. spec-4는 이런 코드를 어느 드라이버에서나 스텁으로 센다.

| 드라이버 | 스텁으로 바뀐 메서드 | spec-3 | spec-4 |
|---|---:|---:|---:|
| CUBRID | 2 | 70.7% | 70.5% |
| PostgreSQL | 7 | 73.4% | 72.5% |
| MySQL | 1 | 89.0% | 88.8% |
| MariaDB | 0 | 89.6% | 89.6% |
| MSSQL | 35 | 92.6% | 88.4% |

- **규칙 버전**: 판정 규칙을 바꾸면 규칙 버전(지금은 spec-4)을 올린다. 버전이 다른 숫자끼리는 견주지 않는다. 대시보드의 지난 기록(2026-07-05부터)도 모두 spec-4로 다시 쟀다.
- **담당 클래스 밖**: 담당 클래스가 아닌 다른 구현 클래스는 보지 않는다.

## 결론
이 숫자는 "표준 메서드 가운데 실제 코드가 들어 있는 비율"이다. 비어 있는 메서드를 찾고 한 드라이버의 변화를 보는 데 쓰고, 기능의 완료 여부는 이슈, PR, 테스트로 판단한다.

## 다음 단계
- 정해 둔 후속 작업은 없다. Jira 이슈로 만들 것도 없다.

## 참고
- 분석 규칙 전문: [docs/ANALYSIS_RULES.md](https://github.com/Srltas/jdbc-coverage/blob/main/docs/ANALYSIS_RULES.md)
- CUBRID 889개 전수 검토 자료(주변부와 XA 포함): [docs/audit](https://github.com/Srltas/jdbc-coverage/tree/main/docs/audit)
- 분석한 소스:

| 드라이버 | 저장소 | 커밋 |
|---|---|---|
| CUBRID | [CUBRID/cubrid-jdbc](https://github.com/CUBRID/cubrid-jdbc) | `8c7c64932c` |
| PostgreSQL | [pgjdbc/pgjdbc](https://github.com/pgjdbc/pgjdbc) | `de3f7bb7f3` |
| MySQL | [mysql/mysql-connector-j](https://github.com/mysql/mysql-connector-j) | `fac9201148` |
| MariaDB | [mariadb-corporation/mariadb-connector-j](https://github.com/mariadb-corporation/mariadb-connector-j) | `8e08d7cf19` |
| MSSQL | [microsoft/mssql-jdbc](https://github.com/microsoft/mssql-jdbc) | `430a0512db` |
