---
source:
  - "[[02 정리노트/week11/day47_10.16]]"
---

# SQL 에이전트

## 1. 개념

SQL 에이전트는 자연어 질문을 해석하고 데이터베이스의 테이블과 스키마를 확인한 뒤, 필요한 SQL을 생성·검토·실행하여 조회 결과를 자연어로 설명하는 에이전트다.

> **핵심:** SQL을 바로 생성하기보다 실제 데이터베이스 구조를 먼저 확인하고, 실행할 쿼리와 조회 결과를 모두 검증해야 한다.

---

## 2. 쉽게 이해하기

사용자의 질문을 받은 분석가가 데이터베이스 목록과 표 구조를 조사하고, 알맞은 조회문을 작성하여 결과를 설명하는 과정과 같다.

```text
자연어 질문
  ↓
테이블·스키마 확인
  ↓
SQL 생성·검토
  ↓
SQL 실행
  ↓
결과 설명
```

---

## 3. 사용 방법

```python
from sqlalchemy import create_engine
from langchain_community.utilities.sql_database import SQLDatabase
from langchain_community.agent_toolkits.sql.toolkit import SQLDatabaseToolkit

engine = create_engine("sqlite:///titanic.db")
db = SQLDatabase(engine=engine)
toolkit = SQLDatabaseToolkit(db=db, llm=llm)
tools = toolkit.get_tools()
```

- `SQLDatabase` → DB 정보 확인과 SQL 실행 인터페이스다.
- `SQLDatabaseToolkit` → 테이블·스키마 조회, SQL 검토·실행 도구를 제공한다.
- `db.dialect` → SQLite·MySQL처럼 연결된 DB 종류를 확인한다.

---

## 4. 예제

```python
from langchain.agents import create_agent

system_prompt = f"""
당신은 SQL 데이터베이스 조회 에이전트입니다.
먼저 테이블 목록과 관련 스키마를 확인하세요.
실행 전 SQL을 검토하고 최대 5행만 조회하세요.
INSERT, UPDATE, DELETE, DROP은 실행하지 마세요.
데이터베이스 종류는 {db.dialect}입니다.
"""

agent = create_agent(
    model=llm,
    tools=tools,
    system_prompt=system_prompt,
)
```

조회 전 테이블과 컬럼을 확인하게 하고 변경 SQL을 금지하면 읽기 전용 질의의 위험을 줄일 수 있다. 실제 권한도 읽기 전용 계정으로 제한하는 편이 안전하다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 고정 SQL 도구 | SQL 에이전트 |
| --- | --- | --- |
| SQL 작성자 | 개발자 | LLM |
| 질문 범위 | 미리 정한 기능 | 다양한 자연어 질문 |
| 예측 가능성 | 비교적 높음 | 생성 결과에 따라 달라짐 |
| 검증 대상 | 입력값과 실행 결과 | 스키마·SQL·결과·반복 경로 |

SQL 검토 도구는 문법 오류 가능성을 줄이지만 질문의 의미에 맞는 조회인지, 결과가 사실을 올바르게 설명하는지까지 보장하지 않는다.

---

## 🟦 핵심 정리

### 💡 주요 개념

SQL 에이전트는 테이블 목록 조회, 스키마 확인, SQL 검토와 실행 도구를 단계적으로 사용할 수 있다. 데이터베이스 종류에 따라 SQL 문법이 다를 수 있으므로 실제 dialect를 프롬프트에 반영한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `SQLDatabase(engine=...)` | DB 연결을 LangChain 인터페이스로 구성 |
| `db.get_usable_table_names()` | 사용 가능한 테이블 확인 |
| `SQLDatabaseToolkit(...)` | SQL 관련 도구 묶음 생성 |
| `toolkit.get_tools()` | 에이전트에 제공할 도구 목록 반환 |
| `create_agent(...)` | SQL 도구를 사용하는 에이전트 구성 |

### ⭐ 한 줄 정리

> **SQL 에이전트는 데이터베이스 구조를 확인하고 SQL을 생성·검토·실행해 자연어 질문에 답한다.**

### 🔖 복습할 내용

- [ ] 테이블 목록과 스키마를 먼저 확인하기
- [ ] SQLDatabaseToolkit의 네 가지 기본 도구 설명하기
- [ ] 변경 SQL과 조회 범위를 제한하기

