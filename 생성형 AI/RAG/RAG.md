---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# RAG

## 1. 개념

RAG(Retrieval-Augmented Generation)는 사용자 질문과 관련된 자료를 검색하고 그 자료를 모델 입력에 추가하여 답변을 생성하는 방식이다.

> **핵심:** RAG는 모델 자체를 다시 학습시키는 것이 아니라 검색한 근거를 현재 요청의 문맥으로 제공한다.

---

## 2. 쉽게 이해하기

기억만으로 답하는 대신 질문과 관련된 자료를 먼저 찾아 책상 위에 펼쳐 놓고 답하는 과정과 같다.

```text
질문
  ↓
관련 문서 검색
  ↓
문서를 답변 문맥에 포함
  ↓
근거를 참고한 답변 생성
```

---

## 3. 사용 방법

```python
documents = retriever.invoke(question)
context = "\n\n".join(doc.page_content for doc in documents)

response = model.invoke(
    f"다음 자료만 참고하여 답하세요.\n{context}\n\n질문: {question}"
)
```

- 구축 파이프라인 → 문서를 로드·분할·임베딩하여 저장한다.
- 질의 파이프라인 → 질문을 임베딩하고 문서를 검색해 답변을 만든다.
- 근거 부족 → 답변 보류, 추가 질문 또는 다른 검색 경로를 선택한다.

---

## 4. 예제

```python
from langchain_chroma import Chroma

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    collection_name="service_docs",
    persist_directory="./service_docs_db",
)

retriever = vectorstore.as_retriever(search_kwargs={"k": 3})
documents = retriever.invoke("환불 정책은 무엇인가요?")
```

검색된 문서의 출처와 관련성을 확인한 후 모델에 전달한다. 문서가 검색됐다는 사실만으로 답변 근거로 충분하다고 단정하지 않는다.

---

## 5. 헷갈리는 개념 비교

| 구분 | RAG | 파인튜닝 |
| --- | --- | --- |
| 지식 제공 | 검색 자료를 현재 입력에 추가 | 학습으로 모델 가중치 조정 |
| 자료 변경 대응 | 문서 저장소 갱신 | 다시 학습할 수 있음 |
| 주요 목적 | 최신·내부 근거 활용 | 행동 양식·도메인 패턴 조정 |

Graph RAG는 개체와 관계의 그래프를 검색에 활용하는 방식이고, LangGraph는 작업 실행 흐름을 그래프로 구성하는 프레임워크다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 방식 | 특징 |
| --- | --- |
| Naive RAG | 검색 결과를 바로 답변에 활용 |
| Advanced RAG | 질문 재작성·다중 검색·재정렬 적용 |
| Modular RAG | 검색·판단·분기·반복 조합 |
| Graph RAG | 관계 그래프를 검색에 활용 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `vectorstore.as_retriever()` | 벡터 저장소를 검색기로 사용 |
| `retriever.invoke(question)` | 질문과 관련된 문서 검색 |
| `doc.page_content` | 검색 문서 본문 사용 |
| `doc.metadata` | 출처와 필터 정보 확인 |

### ⭐ 한 줄 정리

> **RAG는 관련 자료를 검색해 현재 문맥에 추가함으로써 근거를 참고한 답변을 생성한다.**

### 🔖 복습할 내용

- [ ] 문서 구축과 질의 처리 파이프라인 구분하기
- [ ] RAG와 파인튜닝 비교하기
- [ ] 근거가 부족한 질문의 처리 정책 정하기

