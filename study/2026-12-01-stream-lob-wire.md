# 스트림·LOB 통신 해부도: 드라이버와 CAS가 주고받는 바이트

- 분류: study
- 날짜: 2026-12-01
- 관련: 스트림 프로토콜 [CBRD-26961](https://jira.cubrid.org/browse/CBRD-26961) (엔진 [CUBRID/cubrid#8019](https://github.com/CUBRID/cubrid/pull/8019)), [APIS-1144](https://jira.cubrid.org/browse/APIS-1144) (JDBC [CUBRID/cubrid-jdbc#76](https://github.com/CUBRID/cubrid-jdbc/pull/76), CCI [CUBRID/cubrid-cci#105](https://github.com/CUBRID/cubrid-cci/pull/105)), internal LOB [CBRD-26780](https://jira.cubrid.org/browse/CBRD-26780) (엔진 [CUBRID/cubrid#7928](https://github.com/CUBRID/cubrid/pull/7928), JDBC [CUBRID/cubrid-jdbc#95](https://github.com/CUBRID/cubrid-jdbc/pull/95), CCI [CUBRID/cubrid-cci#111](https://github.com/CUBRID/cubrid-cci/pull/111))

## 요약
드라이버와 CAS 사이의 스트림 통신은 새 함수 코드 9개(45~53)와 기존 메시지 세 곳(EXECUTE 바인드 타입 37·38, 결과의 BLOB/CLOB 열 값 앞 1바이트, CAS 정보의 0x08)으로 이루어지며, 실서버 캡처로 메시지마다 바이트를 확인했다.

## 목적
internal LOB이 스트림 API 위에서 값을 올리고 읽을 때, 드라이버와 CAS가 실제로 어떤 바이트를 주고받는지 필드마다 정리한다. 드라이버 코드를 읽거나 새 드라이버를 만들 때 옆에 펴 두고 보는 지도가 목표다.

## 배경
스트림 API(엔진 #8019, JDBC #76, CCI #105)는 develop에 들어갔고, internal LOB(엔진 #7928, JDBC #95, CCI #111)은 그 위에 다시 올리는 중이다. 두 층이 같은 함수 코드 대역을 나눠 쓰기 때문에, 어느 칸이 어느 층의 것인지 구분해 둔다.

## 범위 / 방법
- 대상은 드라이버와 CAS 사이의 메시지다. CAS와 cub_server 사이는 어떤 요청으로 넘어가는지만 적는다.
- 엔진은 #7928의 `453ca2750`(디버그 빌드)이다. JDBC와 CCI는 develop(스트림 PR 머지 뒤)에 #95·#111을 옮긴 빌드다.
- 드라이버와 CAS 사이에 메시지 단위로 기록하는 중계 프로그램을 두었다. 메시지를 다 받은 뒤 기록하고 넘겨서, 기록에서는 요청이 늘 응답보다 앞에 온다.
- 시나리오는 셋이다.
  - JDBC 본 캡처 16단계: 업로드, EXECUTE, 작은 값과 2.5MiB 값 읽기, 버리기, 실패, 수동 커밋, 업로드 도중 다른 SQL
  - JDBC 보충 캡처 3단계: 같은 `createBlob()` 값 두 번 바인드, 읽다가 닫기, 수동 커밋 읽기
  - CCI 캡처 1개: 한 토큰을 두 문장에 바인드(HOLD)
- 그림의 `#n`은 JDBC 본 캡처, `보충 #n`은 JDBC 보충 캡처, `CCI #n`은 CCI 캡처의 메시지 번호다.
- 캡처하지 못한 것(FINAL 플래그, COPY, HOLD가 없을 때의 실패)은 그 자리에 코드로 확인했다고 적었다.

## 발견 / 관찰

### 1. 두 층, 두 구간

```mermaid
flowchart LR
  A["응용 프로그램"] --> D["드라이버<br/>JDBC UStream<br/>CCI qe_stream"]
  D -->|"구간 1<br/>CAS_FC_STREAM<br/>45~53"| C["CAS<br/>허용 목록<br/>커밋 미룸<br/>토큰 기록"]
  C -->|"구간 2<br/>NET_SERVER_STREAM"| S["cub_server<br/>스트림 세션"]
  S --> K1["kind 1<br/>업로드 보관소<br/>스풀, 토큰"]
  S --> K4["kind 4<br/>읽기 소스<br/>IS 락, 스냅샷"]
  K1 --> L[("LOB 파일<br/>체인")]
  K4 --> L
```

![스트림 API와 internal LOB이 각각 더한 것](img/stream-lob-wire-layers.svg)

- 드라이버는 cub_server와 직접 통신하지 않는다. 요청은 모두 CAS가 받고, CAS가 클라이언트 라이브러리 함수(`stream_from_init`, [`stream_from_send_data`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/communication/network_interface_cl.c#L13431) 등)로 서버에 같은 일을 요청한다.
- CAS는 조각을 모아 두지 않는다. 받은 조각마다 서버 요청을 하나씩 보낸다.
- 스트림 PR이 만든 것은 바이트 통로(45~51)와 CAS 정보의 0x08이다.
- 52·53, kind 1·4, 바인드 타입 37·38, BLOB/CLOB 열 값 앞 1바이트는 internal LOB이 더한다.
- 서버의 스트림 세션은 kind 번호로 처리기를 고른다. kind 1은 업로드 보관소, kind 4는 저장된 값을 읽는 소스다.

### 2. 모든 메시지의 공통 틀

![요청과 응답의 공통 틀](img/stream-lob-wire-frame.svg)

- 머리 8바이트는 본문 길이(CAS 정보 뒤 바이트 수)와 CAS 정보다.
- 요청 본문은 함수 코드 1바이트와 인자들이다. 인자마다 4바이트 크기가 붙는다.
- 응답 본문은 결과 코드 4바이트로 시작한다. 그 뒤 필드에는 크기가 붙지 않고, 함수마다 정해진 순서로 놓인다.
- 결과 코드가 음수면 오류 응답이다. −1은 CAS가 직접 낸 오류, −2는 엔진 오류이고, 뒤에 오류 코드와 NUL로 끝나는 메시지가 온다.
- 스트림 요청은 인자 개수와 크기, 플래그 비트를 엄격히 검사한다. 정해진 것과 다르면 [`CAS_ER_ARGS`로 거부](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_function.c#L2560-L2607)한다. 나중 판이 더한 비트를 옛 CAS가 모르는 채 넘기지 않게 하려는 것이다.

### 3. CAS 정보 4바이트

![CAS 정보 4바이트와 플래그 비트](img/stream-lob-wire-casinfo.svg)

![응답마다의 상태와 STREAM_OPEN](img/stream-lob-wire-casinfo-timeline.svg)

- 모든 응답 머리의 뒤 4바이트다. 드라이버는 다음 요청 머리에 마지막으로 받은 값을 되돌려 보낸다.
- 첫 바이트가 상태다. 01이면 트랜잭션 안(ACTIVE), 00이면 밖(INACTIVE)이다.
- [0x08 STREAM_OPEN](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_protocol.h#L116-L127)은 업로드가 열려 있는 동안만 켜진다. 다운로드 중에는 켜지지 않는다.
- 0x01은 [브로커의 기본 auto-commit](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas.c#L1366-L1380)이라 연결 모드를 알려 주지 못한다. 그래서 스트림 요청은 플래그 0x02로 모드를 따로 보낸다(11절).
- 0x02는 shard 브로커가 아니면 늘 1이었고, 0x04는 연결 응답에서만 1이었다.

### 4. 쓰기: 올리고, 토큰으로 넣기

```mermaid
sequenceDiagram
  participant A as 응용
  participant D as JDBC
  participant C as CAS
  participant S as cub_server
  A->>D: setBlob(2, in, 10)
  rect rgba(46, 160, 67, 0.15)
    D->>C: STREAM_INIT 47 (kind 1, BLOB, 길이 -1, 플래그 0x02)
    C->>S: NET_SERVER_STREAM_INIT
    Note right of S: 토큰 1을 정하고 스풀을 만듦
    C-->>D: 결과 0, CAS 정보 01 ff ff 0b
    D->>C: STREAM_SEND_DATA 45 (BLOB-DATA! 10바이트)
    C->>S: NET_SERVER_STREAM_SEND_DATA
    C-->>D: 결과 0
    D->>C: STREAM_END 46
    C->>S: NET_SERVER_STREAM_END
    C-->>D: 결과 0, 토큰 1, CAS 정보 01 ff ff 03
  end
  Note over D,C: setClob도 같은 세 요청, 토큰 2
  A->>D: executeUpdate()
  D->>C: EXECUTE 3 (바인드 타입 37·38과 업로드 마커)
  C->>S: 실행
  Note right of S: 토큰의 스풀을 체인으로 옮겨 씀
  C-->>D: 1행, CAS 정보 00 ff ff 03
```

- 토큰은 INIT 때 서버가 정하지만, 드라이버는 END 응답에서 처음 받는다.
- END는 커밋하지 않는다. 토큰을 쓴 EXECUTE가 auto-commit까지 끝낸다.
- 토큰은 서버 세션마다 1부터 커졌다.

| 토큰 | 캡처에서 쓰인 곳 |
|---|---|
| 1, 2 | 10바이트 BLOB, CLOB `'hello, 세계'` (#12~#24) |
| 3, 4 | 2.5MiB BLOB, CLOB `'x'` (#31~#46) |
| 5 | `clearParameters()`로 버린 값 (#52~#58) |
| 6 | 스트림이 실패해 ABORT한 값. 드라이버는 받지 못함 (#141~#146) |
| 7 | 수동 커밋 연결의 값 (#152~#157) |
| 8 | 업로드 도중 거부를 겪은 값 (#166~#176) |

### 5. 업로드 메시지: INIT, SEND_DATA, END

![STREAM_INIT 47 요청 바이트](img/stream-lob-wire-init.svg)

![kind 1 설정 24바이트: JDBC와 CCI](img/stream-lob-wire-upload-config.svg)

![SEND_DATA 45, END 46과 END 응답](img/stream-lob-wire-send-end.svg)

- INIT의 인자는 kind, 설정, 플래그, 데이터 넷이다([`fn_stream_init`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_function.c#L2658-L2689)).
- kind 1 설정은 판 4 + 종류 4 + 바이트 길이 8 + 논리 길이 8, 모두 24바이트다([`internal_lob_stream_kind.h`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/loaddb/internal_lob_stream_kind.h#L40-L47)).
- JDBC는 길이를 알 때도 −1을 보낸다([#95](https://github.com/CUBRID/cubrid-jdbc/blob/62fb4241e69a81d25fc388afb6a85a1eba03f90f/src/jdbc/cubrid/jdbc/driver/CUBRIDInternalLobUpload.java#L371-L378)). CCI는 응용이 준 길이를 보낸다.
- 플래그 0x01 FINAL을 쓰면 INIT이나 SEND_DATA 하나로 값을 끝낼 수 있다. 캡처한 JDBC·CCI는 쓰지 않았다.
- 조각 크기는 드라이버가 정한다. JDBC는 1MiB씩 채워 보냈다.

| 2.5MiB 값의 SEND_DATA | 본문 | 구성 |
|---|---|---|
| 첫째, 둘째 (#33, #35) | 1,048,581바이트 | 함수 코드 1 + 크기 4 + 1,048,576 |
| 셋째 (#37) | 524,293바이트 | 함수 코드 1 + 크기 4 + 524,288 |

### 6. EXECUTE에 실리는 업로드 마커

![EXECUTE 3 요청의 업로드 마커](img/stream-lob-wire-execute.svg)

![업로드 마커의 칸](img/stream-lob-wire-upload-marker.svg)

- 마커는 EXECUTE의 바인드 값 자리에 타입 37(INTERNAL_BLOB_UPLOAD)이나 38(INTERNAL_CLOB_UPLOAD)로 온다. EXECUTE의 나머지 인자는 지금과 같다.
- 마커 형식은 `@internal_lob_upload:<B|C>:<토큰>:<바이트 길이>:<논리 길이>`이고 NUL이 없다([접두어](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/compat/internal_lob_marker.h#L50-L59)).
- CAS는 마커의 토큰을 이 문장 핸들이 쓰는 토큰으로 적어 둔다([`note_internal_lob_upload_tokens`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_execute.c#L3484-L3510)).
- 서버는 행을 저장할 때 토큰의 스풀을 LOB 파일의 체인으로 옮긴다.
- 스풀은 실행 뒤에도 바로 지우지 않는다. 같은 문장이 여러 행이나 두 컬럼에 같은 토큰을 쓸 수 있기 때문이다([`consume`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/storage/internal_lob_upload.cpp#L210-L214)).

### 7. 읽기: 로케이터로 받기

```mermaid
sequenceDiagram
  participant A as 응용
  participant D as JDBC
  participant C as CAS
  participant S as cub_server
  A->>D: executeQuery(select id, b, c ...)
  D->>C: PREPARE 2, EXECUTE 3
  C-->>D: 결과 행, b와 c는 REF와 로케이터
  A->>D: getBlob(2).getBytes(1, 10)
  rect rgba(46, 160, 67, 0.15)
    D->>C: STREAM_READ_OPEN 49 (kind 4, 로케이터, first_max 10, 0x03)
    C->>S: NET_SERVER_STREAM_READ_OPEN
    Note right of S: 클래스 확인, IS 락, 체인에서 읽음
    C-->>D: 핸들 0, 10바이트, EOF와 RELEASED, 00 ff ff 03
  end
  A->>D: 2.5MiB 값을 getBinaryStream()으로 읽음
  D->>C: STREAM_READ_OPEN 49 (first_max 131072)
  C-->>D: 핸들, 128KiB, 플래그 0, 01 ff ff 03
  loop 19번
    D->>C: STREAM_READ 50 (핸들, 131072, 0x03)
    C-->>D: 128KiB
  end
  Note over D,C: 마지막 응답은 EOF와 RELEASED, 00 ff ff 03
```

![결과 행의 BLOB/CLOB 열 값: REF와 INLINE](img/stream-lob-wire-column-value.svg)

![로케이터의 칸](img/stream-lob-wire-locator.svg)

- 결과 행의 BLOB/CLOB 열 값은 크기 다음 1바이트로 REF(1)와 INLINE(0)을 나눈다([`add_res_data_internal_lob`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_execute.c#L4832-L4870)).
- REF 다음에는 바이트 길이 8바이트와 로케이터가 오고, 내용은 READ_OPEN으로 받는다.
- INLINE은 저장소가 없는 LOB 값(`char_to_clob('xyz')` 같은 식의 결과)이라 내용을 그대로 싣는다.
- 로케이터는 `@internal_lob:[A:]OID:길이:도장:확인값[:클래스 OID]`이다([형식](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/compat/internal_lob_marker.h#L188-L207)).

### 8. 다운로드 메시지: READ_OPEN, READ, RELEASE

![STREAM_READ_OPEN 49 요청 바이트](img/stream-lob-wire-read-open.svg)

![READ_OPEN 49와 READ 50의 응답](img/stream-lob-wire-read-replies.svg)

![READ 50과 RELEASE 51 요청](img/stream-lob-wire-read-release.svg)

- READ_OPEN의 인자는 kind, 설정, first_max, 플래그다([`fn_stream_read_open`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_function.c#L2703-L2731)).
- kind 4 설정은 판 4 + 예약 4 + 시작 위치 8 + 로케이터다([`internal_lob_stream_kind.h`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/loaddb/internal_lob_stream_kind.h#L68-L73)).
- 작은 값은 READ_OPEN 한 번에 끝났다. 응답의 핸들이 0이고 플래그가 EOF + RELEASED다.
- 큰 값은 READ_OPEN이 핸들을 돌려주고, 나머지를 READ로 받는다. JDBC는 128KiB씩 요청했고, CAS는 한 번에 1MiB까지만 준다.
- 핸들이 남은 동안 상태는 ACTIVE다. 마지막 조각(RELEASE_AT_EOF)이나 RELEASE로 핸들이 풀리면 auto-commit이 끝나 INACTIVE가 된다.
- RELEASE는 끝까지 읽지 않고 스트림을 닫을 때 나간다(보충 #41).

| 경우 | 메시지 | 캡처 |
|---|---|---|
| 10바이트 값을 `getBytes` | READ_OPEN 1번 | #69~#70 |
| 2.5MiB 값을 끝까지 | READ_OPEN 1번 + READ 19번 | #89~#128 |
| 300KiB 값의 첫 조각만 읽고 `close()` | READ_OPEN 1번 + RELEASE 1번 | 보충 #38~#42 |

- JDBC의 CLOB `length()`는 글자 수를 세려고 값을 한 번 읽는다. 바이트 길이만으로는 여러 바이트 글자의 수를 모르기 때문이다. 그래서 `getSubString(1, (int) length())`에서 READ_OPEN이 두 번 나갔다(#74, #78).

### 9. 정리와 실패

```mermaid
flowchart TB
  N(("업로드 없음")) -->|"INIT 47"| O["열림<br/>0x08 켜짐"]
  O -->|"SEND_DATA 45"| O
  O -->|"END 46, 토큰"| T["맡겨짐<br/>토큰과 스풀"]
  O -->|"ABORT 48<br/>실패한 조각"| G(("지워짐"))
  T -->|"EXECUTE<br/>스풀은 남음"| T
  T -->|"쓰는 문장이<br/>모두 닫힘"| G
  T -->|"UPLOAD_RELEASE 52"| G
  T -->|"연결 종료"| G
```

![UPLOAD_RELEASE 52와 ABORT 48](img/stream-lob-wire-cleanup.svg)

![업로드가 열린 동안 CAS가 받는 요청](img/stream-lob-wire-admitted.svg)

- 버린 업로드(다시 바인드, `clearParameters()`, 실행 없는 `close()`)는 드라이버가 UPLOAD_RELEASE로 지우게 한다. 다른 열린 문장이 같은 토큰을 바인드하면 CAS가 남긴다([`fn_stream_upload_release`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_function.c#L2439-L2471)).
- 스트림이 실패하면 드라이버가 ABORT를 보낸다. 서버는 그 업로드를 지우고, 응답에서 0x08이 꺼진다.
- 업로드가 열린 동안 CAS는 업로드 자신, 다운로드, 업로드 정리, 트랜잭션·연결 요청만 받는다. 나머지는 −1220으로 거부한다([`ux_stream_admits_request`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_execute.c#L11523-L11557)).
- 거부돼도 업로드는 계속된다. 캡처에서 거부된 PREPARE 뒤의 SEND_DATA와 END가 성공했다(#170~#175).
- 업로드 도중 COMMIT은 롤백한 뒤 −1220을 돌려준다([`ux_end_tran`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_execute.c#L979-L996)).
- 그래서 드라이버는 업로드가 열린 동안 문장 닫기를 보내지 않는다. INSERT의 닫기는 다음 PREPARE 끝에 핸들 번호로 붙여 보낸다(JDBC [`UConnection`](https://github.com/CUBRID/cubrid-jdbc/blob/f747cda06e0cce01a8b645333965b955fc31409b/src/jdbc/cubrid/jdbc/jci/UConnection.java#L1337-L1342), CCI [`qe_close_req_handle_internal`](https://github.com/CUBRID/cubrid-cci/blob/87e839bf5cc668056a7b8733e8612419fde6d1d1/src/cci/cci_query_execute.c#L1330-L1335)).

### 10. UPLOAD_HOLD: 한 토큰을 두 문장이 쓸 때 (CCI)

```mermaid
sequenceDiagram
  participant A as 응용
  participant L as CCI
  participant C as CAS
  L->>C: STREAM_INIT, SEND_DATA HELLO, STREAM_END
  C-->>L: 토큰 1
  L->>C: PREPARE A, PREPARE B
  C-->>L: 핸들 1, 핸들 2
  A->>L: cci_bind_internal_lob_upload(A, 토큰 1)
  Note over L: 다른 문장이 쓰지 않아 보낼 것 없음
  A->>L: cci_bind_internal_lob_upload(B, 토큰 1)
  rect rgba(46, 160, 67, 0.15)
    L->>C: UPLOAD_HOLD 53 (핸들 1, 토큰 1)
    L->>C: UPLOAD_HOLD 53 (핸들 2, 토큰 1)
  end
  L->>C: EXECUTE 핸들 1 (마커 B:1:5:40)
  C-->>L: 1행
  A->>L: cci_close_req_handle(A)
  Note over L: INSERT의 닫기는 다음 PREPARE로 미룸
  L->>C: PREPARE select 1, 닫을 핸들 1
  Note right of C: 핸들 1을 닫아도 핸들 2가 토큰 1을 쥐고 있어 남김
  L->>C: EXECUTE 핸들 2 (같은 마커)
  C-->>L: 1행
```

![CAS의 문장 핸들 표: HOLD가 있을 때와 없을 때](img/stream-lob-wire-hold-table.svg)

![UPLOAD_HOLD 53 요청과 미룬 닫기를 실은 PREPARE](img/stream-lob-wire-hold-bytes.svg)

- CAS는 문장 핸들마다 쓰는 토큰을 적어 두고, 그 토큰을 쓰는 마지막 핸들이 닫힐 때 서버에 지우라고 요청한다([`cas_handle.c`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_handle.c#L315-L454)).
- 그런데 CAS는 어느 문장이 어느 토큰을 쓰는지 그 문장의 EXECUTE가 와야 안다.
- HOLD는 실행 전에 미리 적게 하는 요청이다. CCI는 한 토큰이 두 문장에 바인드되면, 아직 실행하지 않은 문장마다 HOLD를 보낸다([`qe_hold_shared_upload`](https://github.com/CUBRID/cubrid-cci/blob/20037101f384e3e12f1261e233e40b3964be5bac/src/cci/cci_query_execute.c#L8030-L8076)).
- 캡처에서 A가 닫힌 뒤에도 B의 INSERT가 성공해, 두 행 모두 5바이트가 들어갔다.
- HOLD는 CCI만 보낸다. JDBC는 `setBlob`·`setClob`마다 새로 올리기 때문에, 같은 값을 두 문장에 바인드해도 토큰이 따로 생긴다([#95](https://github.com/CUBRID/cubrid-jdbc/blob/62fb4241e69a81d25fc388afb6a85a1eba03f90f/src/jdbc/cubrid/jdbc/driver/CUBRIDInternalLobUpload.java#L135-L152)).

```mermaid
sequenceDiagram
  participant A as 응용
  participant D as JDBC
  participant C as CAS
  A->>D: createBlob(), setBytes(HELD)
  Note over D: 값은 드라이버가 들고 있고 아직 올리지 않음
  A->>D: 문장 A의 setBlob(2, 그 값)
  D->>C: STREAM_INIT, SEND_DATA HELD, STREAM_END
  C-->>D: 토큰 1
  A->>D: 문장 B의 setBlob(2, 같은 값)
  D->>C: STREAM_INIT, SEND_DATA HELD, STREAM_END
  C-->>D: 토큰 2
  A->>D: A와 B의 executeUpdate()
  D->>C: EXECUTE (마커 B:1:4:32), EXECUTE (마커 B:2:4:32)
```

- 위 그림은 JDBC 보충 캡처(보충 #13~#30)다. 업로드가 두 번 나가 토큰 1과 2가 따로 생겼고, HOLD는 나가지 않았다.

### 11. auto-commit을 알리는 곳

![auto-commit을 알리는 곳](img/stream-lob-wire-autocommit.svg)

- INIT·READ_OPEN·READ는 연결 모드를 플래그 0x02로 직접 싣는다. CAS 정보의 0x01은 브로커 기본값이라 쓸 수 없기 때문이다.
- CAS는 이 플래그로, 다운로드 핸들이 마지막으로 풀릴 때 미뤄 둔 auto-commit을 할지 정한다.
- kind 1 업로드의 END는 커밋하지 않는다. 토큰을 쓴 EXECUTE가 커밋한다.

### 12. kind 번호와 COPY

![kind 번호: 누가 여나](img/stream-lob-wire-kinds.svg)

```mermaid
sequenceDiagram
  participant A as 응용
  participant D as 드라이버
  participant C as CAS
  A->>D: COPY ... FROM STDIN 실행
  D->>C: EXECUTE 3 (실행 플래그 0x80)
  Note right of C: 문장이 kind 0 스트림을 엶, INIT 없음
  C-->>D: EXECUTE 응답, 0x08 켜짐
  loop 데이터가 끝날 때까지
    D->>C: STREAM_SEND_DATA 45
    C-->>D: 결과 0
  end
  D->>C: STREAM_END 46
  C-->>D: 결과 0, 넣은 행 수
```

- 드라이버가 직접 여는 kind는 1과 4뿐이다([등록](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/communication/network_interface_cl.c#L13240-L13260)). 다른 번호로 열면 거부된다.
- COPY(kind 0)는 INIT 없이 문장이 연다. EXECUTE의 실행 플래그 0x80(`CCI_EXEC_STREAM`)으로 실행하고, 그 뒤 SEND_DATA와 END는 같은 형식이다. END 값은 넣은 행 수다.
- 엔진 COPY(#7343)가 아직 들어오지 않아 이 엔진에는 kind 0이 없다. 위 COPY 그림은 캡처가 아니라 CAS 코드와 CCI #105의 API 설명으로 그렸다.

### 13. 함수 코드 표

| 코드 | 이름 | 요청 인자 | 성공 응답 본문 | 더한 곳 | 보내는 쪽 |
|---|---|---|---|---|---|
| 45 · 0x2d | SEND_DATA | 데이터, [플래그 1B: 0x01 FINAL] | 결과 0. FINAL이면 END 응답과 같음 | 스트림 | JDBC·CCI |
| 46 · 0x2e | END | 없음 | 결과 0, 값 long (kind 1은 토큰, COPY는 행 수) | 스트림 | JDBC·CCI |
| 47 · 0x2f | INIT | kind int, 설정, 플래그 1B (0x01 FINAL, 0x02 AUTO_COMMIT), 데이터 | 결과 0. FINAL이면 + 값 long | 스트림 | JDBC·CCI |
| 48 · 0x30 | ABORT | 없음 | 결과 0 | 스트림 | JDBC·CCI |
| 49 · 0x31 | READ_OPEN | kind int, 설정, first_max int, 플래그 1B (0x01 RELEASE_AT_EOF, 0x02 AUTO_COMMIT) | 결과 0, 핸들 long, nread int, 플래그 int (0x01 EOF, 0x02 RELEASED), 데이터 | 스트림 | JDBC·CCI |
| 50 · 0x32 | READ | 핸들 long, max int, 플래그 1B | 결과 0, nread int, 플래그 int, 데이터 | 스트림 | JDBC·CCI |
| 51 · 0x33 | RELEASE | 핸들 long, auto-commit 1B | 결과 0 | 스트림 | JDBC·CCI |
| 52 · 0x34 | UPLOAD_RELEASE | 토큰 long × 1~1,024 | 결과 0 | internal LOB | JDBC·CCI |
| 53 · 0x35 | UPLOAD_HOLD | 문장 핸들 int, 토큰 long × 1~1,024 | 결과 0 | internal LOB | CCI만 |

- 정의는 [`cas_protocol.h`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_protocol.h#L257-L281)와 [`cas_function.c`](https://github.com/CUBRID/cubrid/blob/453ca275027f0b2eb6317f596995f499c0cfcef8/src/broker/cas_function.c#L2439-L2781)에 있다.
- 모르는 함수 코드도 64 미만이면 `CAS_ER_NOT_IMPLEMENTED`로 답하고 연결을 유지한다. 드라이버가 새 번호를 시험해 볼 수 있게 하려는 것이다. 64 이상이면 연결을 닫는다.

## 결론
스트림 통신은 머리 8바이트 위에 함수 코드 45~53을 얹은 단순한 틀이다. 요청 인자에는 크기가 붙고 응답 필드는 정해진 순서다. internal LOB이 기존 메시지에 손대는 곳은 EXECUTE 바인드(업로드 마커), 결과 열 값(REF·INLINE), CAS 정보(0x08) 세 곳뿐이고, 상태 바이트와 0x08만 보면 업로드가 열렸는지와 트랜잭션이 남았는지를 알 수 있다.

## 다음 단계
- 엔진 COPY(#7343)가 들어오면 같은 방법으로 kind 0을 캡처해 12절의 그림을 실제 바이트로 바꾼다.
- 따로 이슈로 만들 것은 없다.

## 참고
- 이슈: [CBRD-26961](https://jira.cubrid.org/browse/CBRD-26961), [APIS-1144](https://jira.cubrid.org/browse/APIS-1144), [CBRD-26780](https://jira.cubrid.org/browse/CBRD-26780)
- PR
  - 스트림: 엔진 [CUBRID/cubrid#8019](https://github.com/CUBRID/cubrid/pull/8019), JDBC [CUBRID/cubrid-jdbc#76](https://github.com/CUBRID/cubrid-jdbc/pull/76), CCI [CUBRID/cubrid-cci#105](https://github.com/CUBRID/cubrid-cci/pull/105)
  - internal LOB: 엔진 [CUBRID/cubrid#7928](https://github.com/CUBRID/cubrid/pull/7928), JDBC [CUBRID/cubrid-jdbc#95](https://github.com/CUBRID/cubrid-jdbc/pull/95), CCI [CUBRID/cubrid-cci#111](https://github.com/CUBRID/cubrid-cci/pull/111)
  - COPY(초안): 엔진 [CUBRID/cubrid#7343](https://github.com/CUBRID/cubrid/pull/7343), JDBC [CUBRID/cubrid-jdbc#113](https://github.com/CUBRID/cubrid-jdbc/pull/113)
- 코드(커밋 고정 링크): 엔진 `453ca2750`, JDBC #76 머지 `f747cda`, JDBC #95 `62fb424`, CCI #105 머지 `87e839b`, CCI #111 `2003710`
- 캡처: 엔진 #7928 `453ca2750` 디버그 빌드, JDBC·CCI는 develop에 #95·#111을 옮긴 빌드. 중계 프로그램으로 2026-12-01에 기록했고, 캡처 파일은 올리지 않았다.
