---
title: AI에게 사내 DB를 맡기기 불안해서, SELECT만 되는 Oracle MCP 서버를 만들었습니다
date: 2026-08-17
categories: [AI, DevOps]
tags: [mcp, ai, database, oracle, kiro]
author: DAN
---

> AI가 DB를 직접 보면 테스트 짜기가 훨씬 편해집니다. 그런데 `UPDATE` 한 번이면
> 사고입니다. 그래서 **조회만 되는 작은 MCP 서버**를 Kiro에게 시켜 만들었습니다.
> 붙이면서 밟은 Oracle 함정까지 함께 정리했습니다.

AI가 `UPDATE`를 보내면 서버는 DB에 가기 전에 거절합니다.

```text
run_query("UPDATE member SET grade_code = NULL")
→ Error: Only SELECT / WITH queries are allowed.
```

| 테스트 시나리오를 만들 때 | 기존 방식 | MCP를 붙인 뒤 |
|---|---|---|
| 컬럼 타입, NULL 여부 | DB 콘솔에서 직접 조회 | AI가 조회 |
| 실제 값 분포 | 쿼리를 짜고 결과를 복사 | AI가 조회 |
| 테스트 코드 | 결과를 보며 손으로 옮김 | AI가 초안 작성 |
| 내가 하는 일 | 전부 | **요청, 쿼리 승인, 결과 검토** |

코드는 [awesome-kiro의 oracle-readonly 예제](https://github.com/Danithub/awesome-kiro/tree/main/.kiro/mcp/oracle-readonly)에
일반화해서 올려 뒀습니다.

> 이 글의 테이블·컬럼명과 데이터는 모두 **가상의 예시**입니다.
{: .prompt-info }

## 무엇이 편해졌나

단위테스트를 짤 때 가장 귀찮은 건 로직이 아니라 **"이 필드에 실제로 어떤 값이
들어오는가"** 를 알아내는 일이었습니다. 지금은 이렇게 요청합니다.

```text
member 테이블 스키마를 확인하고, grade 산정에 쓰이는 컬럼들의
실제 값 분포를 조회해서 단위테스트 시나리오를 만들어줘.
```

그러면 AI가 스키마를 확인한 뒤 값 분포를 조회합니다.

```sql
SELECT grade_code, COUNT(*) FROM member GROUP BY grade_code;
```

| grade_code | count |
|:----------:|------:|
| `NORMAL`   | 12040 |
| `VIP`      |   860 |
| `DORMANT`  |   315 |
| `null`     |    12 |

코드만 봐서는 놓치기 쉬운 `null` 12건이 보입니다. AI는 이걸 근거로 방어 테스트를
제안합니다.

```java
@Test
void 등급코드_null_방어() {
    // 실 DB에 grade_code = null 12건 존재 → 반드시 방어 필요
    Member m = memberOf(null, 0, 0);
    assertThrows(InvalidGradeException.class, () -> service.calculate(m));
}
```

레거시 프로시저를 Java로 옮기거나, 테이블 명세를 만들거나, 특정 고객만 정산이 틀리는
원인을 좁힐 때도 같은 방식으로 씁니다. AI가 추측하는 대신 **실제 데이터를 근거로**
답한다는 점이 핵심입니다.

## 불안을 줄인 방법: 겹겹이 막기

MCP는 AI와 외부 시스템을 잇는 표준 프로토콜입니다. AI에게 DB 계정을 직접 주는 대신,
가운데 서버를 두고 정해진 도구만 쓰게 할 수 있습니다.

```text
[ AI 에이전트 ] ──MCP──▶ [ 조회 전용 서버 ] ──read-only 계정──▶ [ 운영이 아닌 DB ]
```

도구는 세 개만 열었습니다.

| 도구 | 하는 일 | 승인 |
|---|---|---|
| `list_tables` | 테이블 목록 조회 | 자동 |
| `describe_table` | 컬럼, 타입, NULL 여부 조회 | 자동 |
| `run_query` | SELECT / WITH 한 문장 실행 | **매번 직접 승인** |

`run_query`는 실행 전에 SQL을 한 번 더 검사합니다.

| 들어온 SQL | 결과 |
|---|---|
| `SELECT ...`, `WITH ...` | 허용 |
| `/* x */ DELETE FROM t` | 차단 (주석을 지운 뒤 검사) |
| `SELECT 1 FROM dual; DROP TABLE t` | 차단 (여러 문장) |
| `SELECT * FROM t FOR UPDATE` | 차단 (행 잠금) |
| `BEGIN ... END;` | 차단 (PL/SQL) |

결과는 최대 100행까지만 돌려주고, 30초가 넘는 호출은 끊습니다. SQL 검사와
접속 URL 변환에는 DB 없이 돌릴 수 있는 테스트 24개를 붙였습니다.

> **SQL 검사만 믿으면 안 됩니다.** `SELECT my_pkg.fn_save(1) FROM dual`처럼 함수를
> 부르는 SELECT는 검사를 통과하고, 그 함수가 안에서 데이터를 바꿀 수도 있습니다.
> 실제 방어선은 **권한을 최소로 줄인 read-only 계정**이고, 서버 검사는 그 위에 덧댄
> 안전장치입니다.
{: .prompt-danger }

그 밖에 지킨 원칙은 세 가지입니다.

- 운영 DB에 바로 붙이지 않고, 전용 DB나 복제본을 씁니다.
- 개인정보는 마스킹된 뷰로만 보여 줍니다. 조회 결과는 AI에게 전달되기 때문입니다.
- 접속 정보는 환경변수로 넘기고, 채팅창에 붙여 넣지 않습니다.

## 직접 써 보기

Node.js와 조회 전용 DB 계정이 필요합니다.

1. 예제를 받아 DB 없이 검사 로직부터 돌려 봅니다.

   ```bash
   git clone https://github.com/Danithub/awesome-kiro.git
   cd awesome-kiro/.kiro/mcp/oracle-readonly
   npm install
   node test-validation.mjs
   ```

2. 환경변수 `ORACLE_USER`, `ORACLE_PASSWORD`, `ORACLE_DSN`을 설정하고 접속을 확인합니다.

   ```bash
   node server.js --test-connection
   ```

3. `oracle-readonly` 폴더를 내 프로젝트의 `.kiro/mcp/`에 복사하고, `mcp.json.example`을
   참고해 **`.kiro/settings/mcp.json`** 에 등록합니다.

Kiro는 루트의 `.mcp.json`을 읽지 않습니다. 저는 이걸 몰라서 서버를 다 만들고도 등록에서
한 번 더 막혔습니다.

## 접속이 안 될 때

가장 크게 막힌 곳은 서버 코드가 아니라 DB 접속이었습니다. 같은 오류로 찾아오신 분은 여기부터 보세요.

| 증상 | 원인 | 해결 |
|---|---|---|
| `NJS-116: password verifier type ... is not supported` | 계정의 비밀번호 verifier가 구형이라 thin 모드로 로그인 불가 | thick 모드로 전환하거나, DBA에게 비밀번호 재설정 요청 |
| `DPI-1047: Cannot locate a 64-bit Oracle Client library` | thick 모드에 필요한 Instant Client를 찾지 못함 | 아래 순서로 설치하고 경로 지정 |
| 접속 정보는 맞는데 연결 안 됨 | SID와 service name을 혼동 | JDBC URL 끝이 `:이름`이면 SID, `/이름`이면 service name |
| 서버는 떴는데 MCP 통신이 깨짐 | 로그를 stdout에 출력 | 로그는 모두 stderr로 출력 |

`node-oracledb`는 6.x부터 thin 모드가 기본이라 Oracle 클라이언트가 필요 없을 줄
알았습니다. 하지만 구형 verifier를 쓰는 계정은 thick 모드가 필요했습니다. Windows에서는
이렇게 준비했습니다.

1. [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client/winx64-64-downloads.html)
   Windows x64 Basic 패키지를 받아 압축을 풉니다.
2. 그 경로를 환경변수 `ORACLE_CLIENT_LIB_DIR`에 지정합니다.
3. Microsoft Visual C++ 재배포 패키지를 설치합니다. 없으면 DLL을 불러오지 못합니다.

저도 처음에는 오류의 뜻을 몰라 메시지만 Kiro에게 그대로 던졌습니다.

```text
mcp 붙였는데 이 에러가 나. DPI-1047: Cannot locate a 64-bit Oracle Client library
```

## 아직 부족한 것

키워드로 검사하는 단순한 방식이라 한계가 있습니다.

- **정상 조회도 막힐 때가 있습니다.** `WHERE status = 'DELETE'`처럼 문자열에 금지어가
  들어가면 차단됩니다.
- **힌트가 사라집니다.** 주석을 지우면서 `/*+ INDEX(...) */`도 함께 지워집니다.
- **실행계획은 볼 수 없습니다.** `EXPLAIN PLAN`은 SELECT가 아니라서 막힙니다.

SQL 파서를 붙이면 앞의 두 가지는 나아지겠지만, 의존성 두 개로 끝나는 단순함을 잃습니다.
실행계획 전용 도구를 따로 여는 방법도 있습니다. 여러분이라면 **무엇을 먼저** 고치시겠어요?
AI에게 DB를 열어 주면서 다르게 막은 방법이 있다면 댓글이나
[이슈](https://github.com/Danithub/awesome-kiro/issues)로 알려 주세요.

*(개인 도입 경험을 정리한 글입니다. 도구의 구성 방식과 옵션은 버전에 따라 달라질 수 있습니다.)*
