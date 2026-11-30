---
source:
  - "[[02 정리노트/week12/day49_10.20]]"
---

# Vector Store와 Retriever

## 1. 개념

Vector Store는 벡터 데이터베이스를 프로그램에서 공통 방식으로 다루는 인터페이스이고, Retriever는 질문을 받아 관련된 `Document` 목록을 반환하는 검색 구성 요소다.

> **핵심:** Retriever의 결과는 검색 문서이며, 본문을 답변 문맥으로 구성해 모델에 전달해야 RAG 답변이 생성된다.

---

## 2. 쉽게 이해하기

벡터 DB가 창고라면 Vector Store는 창고 관리 창구이고 Retriever는 질문에 맞는 자료를 요청하는 사서와 같다.

```text
질문
  ↓ Retriever
Vector Store
  ↓
Document 목록
  ↓ 문맥 구성
LLM 답변
```

---

## 3. 사용 방법

```python
retriever = vectorstore.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 3},
)

documents = retriever.invoke("딥러닝이란 무엇인가요?")
```

- Vector Store → 저장·검색 제품별 차이를 공통 메서드로 감싼다.
- Retriever → 질문을 입력받아 `Document` 목록을 반환한다.
- `k` → 반환할 검색 결과 수다.

---

## 4. 예제

```python
from langchain_core.runnables import RunnablePassthrough
from langchain_core.output_parsers import StrOutputParser

def format_docs(documents):
    return "\n\n".join(
        document.page_content for document in documents
    )

qa_chain = (
    {
        "context": retriever | format_docs,
        "question": RunnablePassthrough(),
    }
    | prompt
    | llm
    | StrOutputParser()
)
```

질문은 그대로 유지하고, 같은 질문으로 검색한 문서 본문을 `context`에 넣어 모델에 전달한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 벡터 DB | Vector Store | Retriever |
| --- | --- | --- | --- |
| 역할 | 실제 저장·검색 | 코드 인터페이스 | 질문 기반 문서 검색 |
| 결과 | 제품별 응답 | Document 변환 가능 | Document 목록 |
| 예시 | Qdrant·PostgreSQL | QdrantVectorStore·PGVector | `as_retriever()` 결과 |

---

## 🟦 핵심 정리

### 💡 주요 개념

제품별 응답 구조를 `Document`로 통일하면 RAG 체인의 다음 단계가 저장소 구현에 덜 의존한다. 검색 단계와 문맥 포맷팅 단계를 분리하면 출처와 길이를 관리하기 쉽다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `as_retriever(...)` | Vector Store를 Retriever로 변환 |
| `retriever.invoke(query)` | 관련 Document 검색 |
| `format_docs(...)` | Document 본문을 LLM 문맥으로 구성 |
| `RunnablePassthrough()` | 원래 질문 유지 |

### ⭐ 한 줄 정리

> **Vector Store는 벡터 DB 인터페이스이고 Retriever는 질문에 맞는 Document를 검색해 RAG 체인에 제공한다.**

### 🔖 복습할 내용

- [ ] 세 계층의 역할 구분하기
- [ ] Retriever 결과가 최종 답변이 아닌 이유 설명하기
- [ ] 검색 문서의 본문과 출처를 문맥으로 구성하기

