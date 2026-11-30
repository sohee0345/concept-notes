---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# Chroma 벡터 저장소

## 1. 개념

Chroma는 임베딩 벡터와 원문, 메타데이터와 문서 ID를 저장하고 유사한 항목을 검색할 수 있는 벡터 저장소다. RAG의 문서 검색 단계에 활용할 수 있다.

> **핵심:** 벡터 저장소는 벡터만 보관하는 것이 아니라 답변 근거가 될 원문과 출처 메타데이터도 함께 관리한다.

---

## 2. 쉽게 이해하기

문서의 의미 좌표와 원문을 함께 저장해 두고, 질문 좌표와 가까운 문서를 찾아주는 의미 기반 색인과 같다.

```text
Document Chunk
  ↓ 임베딩
벡터 + 원문 + 메타데이터
  ↓ Chroma 저장
질문 벡터와 가까운 문서 검색
```

---

## 3. 사용 방법

```python
from langchain_chroma import Chroma

vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    collection_name="rag_keywords",
    persist_directory="./chroma_rag_keywords",
)
```

- `collection_name` → 관련 벡터 데이터를 묶는 논리적 이름이다.
- `persist_directory` → 디스크에 저장할 위치다.
- `embedding` → 문서와 질문을 변환할 임베딩 객체다.

---

## 4. 예제

```python
results = vectorstore.similarity_search_with_relevance_scores(
    "벡터 저장소의 역할은 무엇인가요?",
    k=3,
)

for document, score in results:
    print(score)
    print(document.page_content)
    print(document.metadata)
```

실습에서는 관련성 점수와 함께 문서 본문을 확인했다. 점수 값의 범위와 의미는 검색 함수와 거리 설정에 따라 다르므로 사용 중인 API 기준으로 해석한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 거리 점수 | 유사도·관련성 점수 |
| --- | --- | --- |
| 일반적 방향 | 작을수록 가까움 | 클수록 관련성이 높게 정의되는 경우가 많음 |
| 해석 | 사용한 거리 함수 확인 | 변환 방식과 범위 확인 |
| 주의 | 정확도나 백분율이 아님 | 절대 기준으로 단정하지 않음 |

실습의 임계값은 예시다. 실제 질문과 정답 문서로 적절한 기준을 정하고 관련성이 부족하면 답변 보류나 다른 검색 경로를 선택한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

Chroma는 메모리 기반 클라이언트와 영구 저장 클라이언트를 제공한다. 메타데이터 필터를 사용하면 출처, 문서 유형과 날짜 같은 조건을 먼저 제한한 뒤 의미 검색을 수행할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `Chroma.from_documents(...)` | Document를 임베딩해 저장소 생성 |
| `similarity_search(...)` | 유사 문서 검색 |
| `similarity_search_with_score(...)` | 거리 점수와 문서 반환 |
| `similarity_search_with_relevance_scores(...)` | 관련성 점수와 문서 반환 |
| `filter={...}` | 메타데이터 조건으로 검색 범위 제한 |

### ⭐ 한 줄 정리

> **Chroma는 문서 벡터와 원문·메타데이터를 함께 저장하고 질문과 의미가 가까운 자료를 검색한다.**

### 🔖 복습할 내용

- [ ] 컬렉션과 영구 저장 경로 설명하기
- [ ] 거리 점수와 관련성 점수 구분하기
- [ ] 메타데이터 필터와 임계값 적용하기

