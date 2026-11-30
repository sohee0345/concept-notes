---
source:
  - "[[02 정리노트/week12/day49_10.20]]"
---

# pgvector

## 1. 개념

pgvector는 PostgreSQL에 벡터 자료형과 거리 연산을 추가하는 확장이다. 관계형 데이터, JSONB 메타데이터와 임베딩을 같은 데이터베이스에서 관리할 수 있다.

> **핵심:** PostgreSQL을 사용한다고 pgvector가 자동 활성화되는 것은 아니며 확장을 설치하고 데이터베이스에서 활성화해야 한다.

---

## 2. 쉽게 이해하기

기존 PostgreSQL 테이블에 의미 좌표를 저장하는 벡터 컬럼과 가까운 벡터를 찾는 연산 기능을 추가하는 방식이다.

```text
PostgreSQL
  ├─ 일반 컬럼
  ├─ JSONB 메타데이터
  └─ vector 임베딩
```

---

## 3. 사용 방법

```python
import psycopg2
from pgvector.psycopg2 import register_vector

connection = psycopg2.connect(connection_string)
connection.autocommit = True

with connection.cursor() as cursor:
    cursor.execute("CREATE EXTENSION IF NOT EXISTS vector;")

register_vector(connection)
```

- `CREATE EXTENSION` → 해당 DB에서 vector 기능을 활성화한다.
- `register_vector()` → psycopg2 연결에 벡터 타입을 등록한다.
- JSONB → 메타데이터 필터에 활용할 수 있다.

---

## 4. 예제

```python
from langchain_postgres import PGVector

vectorstore = PGVector.from_documents(
    documents=splits,
    embedding=embeddings,
    connection=connection_string,
    collection_name="rag_keywords",
    distance_strategy="cosine",
    use_jsonb=True,
)

documents = vectorstore.similarity_search(
    "딥러닝이란 무엇인가요?",
    k=3,
)
```

실습에서는 원본 문서 하나를 41개 Chunk로 분할하여 저장했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | LangChain PGVector | 사용자 정의 테이블 |
| --- | --- | --- |
| 구조 | 제공 인터페이스 활용 | 컬럼·SQL 직접 설계 |
| 검색 | 공통 Vector Store 메서드 | 거리 연산 SQL 작성 |
| 유연성 | 빠른 구성 | 저장·검색 방식 세부 제어 |
| 책임 | 라이브러리 설정 | 필터·변환·중복·오류 직접 관리 |

---

## 🟦 핵심 정리

### 💡 주요 개념

사용자 정의 실습의 `<->`는 L2 거리 연산으로 값이 작을수록 가까웠다. 사용하는 거리 연산자와 인덱스 전략의 정의를 확인한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `CREATE EXTENSION ... vector` | pgvector 활성화 |
| `PGVector.from_documents(...)` | 문서 벡터 저장 |
| `embedding <-> query_vector` | L2 거리 계산 |
| `metadata @> ...::jsonb` | JSONB 포함 조건 필터 |

### ⭐ 한 줄 정리

> **pgvector는 PostgreSQL의 SQL·관계형 데이터 관리에 벡터 저장과 거리 검색을 결합한다.**

### 🔖 복습할 내용

- [ ] pgvector 확장 활성화하기
- [ ] 제공 연동과 직접 구현 비교하기
- [ ] 거리 연산자와 JSONB 필터 확인하기

