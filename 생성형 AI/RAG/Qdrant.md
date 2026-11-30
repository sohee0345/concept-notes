---
source:
  - "[[02 정리노트/week12/day49_10.20]]"
---

# Qdrant

## 1. 개념

Qdrant는 벡터 저장과 유사도 검색을 중심으로 설계된 데이터베이스다. 벡터와 함께 Payload에 본문·출처·분류 같은 정보를 저장한다.

> **핵심:** Collection 안의 Point는 Vector와 Payload를 함께 가지며 Payload 조건으로 검색 범위를 제한할 수 있다.

---

## 2. 쉽게 이해하기

Collection은 관련 자료를 모은 서랍이고 Point는 각 문서 카드다. 카드에는 의미 좌표인 Vector와 원문 정보인 Payload가 함께 들어 있다.

```text
Collection
  └─ Point
      ├─ Vector
      └─ Payload
```

---

## 3. 사용 방법

```python
from qdrant_client import QdrantClient
from langchain_qdrant import QdrantVectorStore

client = QdrantClient(host="localhost", port=6333)

vectorstore = QdrantVectorStore.from_documents(
    documents=splits,
    embedding=embeddings,
    location="http://localhost:6333",
    collection_name="rag_keywords",
)
```

- Collection → 관련 벡터 데이터 묶음이다.
- Point → 개별 문서 항목이다.
- Payload → 필터와 출처 표시에 사용하는 부가정보다.

---

## 4. 예제

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

filter_condition = Filter(
    must=[
        FieldCondition(
            key="metadata.category",
            match=MatchValue(value="AI"),
        )
    ]
)

results = vectorstore.similarity_search(
    "인공지능 기술",
    k=3,
    filter=filter_condition,
)
```

LangChain 저장 구조에서는 메타데이터 키가 Payload의 `metadata` 아래에 들어갈 수 있으므로 실제 키 경로를 확인한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Qdrant | pgvector |
| --- | --- | --- |
| 중심 | 벡터 검색 전용 시스템 | PostgreSQL 확장 |
| 부가정보 | Payload | 일반 컬럼·JSONB |
| 질의 방식 | 전용 클라이언트·API | SQL과 LangChain 연동 |
| 선택 기준 | 벡터 중심 운영 | 기존 PostgreSQL 활용 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Qdrant에서는 유사도 검색, 점수 포함 검색, Payload 필터와 MMR 검색을 사용할 수 있다. 결과 수를 늘리는 것만으로 다양한 근거가 확보되는 것은 아니다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `QdrantClient(...)` | Qdrant 서버 연결 |
| `QdrantVectorStore.from_documents(...)` | Document 저장 |
| `Filter(...)` | Payload 필터 정의 |
| `similarity_search(...)` | 유사 문서 검색 |
| `max_marginal_relevance_search(...)` | MMR 검색 |

### ⭐ 한 줄 정리

> **Qdrant는 Vector와 Payload를 Point로 관리하며 유사도와 조건을 함께 사용해 문서를 검색한다.**

### 🔖 복습할 내용

- [ ] Collection·Point·Vector·Payload 설명하기
- [ ] 메타데이터 필터 키 확인하기
- [ ] 유사도 검색과 MMR 비교하기

