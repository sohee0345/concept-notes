---
source:
  - "[[02 정리노트/week12/day49_10.20]]"
---

# RAG 검색 개선

## 1. 개념

RAG 검색 개선은 기본 유사도 검색의 중복과 누락을 줄이기 위해 MMR, Multi-Query와 Reranker 같은 단계를 적용하는 방법이다.

> **핵심:** 검색 전에는 질문을 확장하고, 검색 중에는 관련성과 다양성을 조절하며, 검색 후에는 후보 순위를 다시 평가한다.

---

## 2. 쉽게 이해하기

한 문장으로만 자료를 찾지 않고 여러 관점으로 검색한 뒤, 비슷한 결과는 줄이고 가장 관련 있는 자료를 다시 앞에 배치하는 과정이다.

```text
Multi-Query: 질문 확장
  ↓
기본 검색·MMR: 후보 수집과 다양성 조절
  ↓
Reranker: 후보 재정렬
```

---

## 3. 사용 방법

```python
results = vectorstore.max_marginal_relevance_search(
    query="머신러닝 학습",
    k=3,
    fetch_k=10,
    lambda_mult=0.5,
)
```

- MMR → 관련성과 문서 간 다양성을 함께 고려한다.
- Multi-Query → 원래 질문을 여러 검색 질문으로 확장한다.
- Reranker → 검색 후보를 질문 관련성으로 재평가한다.

---

## 4. 예제

```python
queries = [
    "TF-IDF의 정의와 계산 방식",
    "단어 빈도와 문서 빈도의 역할",
    "TF-IDF의 한계와 활용 사례",
]

candidates = []
for query in queries:
    candidates.extend(retriever.invoke(query))

unique_documents = {
    document.page_content: document
    for document in candidates
}
```

질문별 결과를 합친 뒤 같은 문서를 제거한다. 질문 확장이 원래 사용자의 의도를 벗어나지 않았는지 확인한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Multi-Query | MMR | Reranker |
| --- | --- | --- | --- |
| 시점 | 검색 전 | 검색 단계 | 검색 후 |
| 목적 | 검색 관점 확대 | 관련성·다양성 균형 | 후보 순위 재평가 |
| 한계 | 의도에서 벗어날 수 있음 | 정확한 사실 검색에 다양성이 불필요할 수 있음 | 처음 검색되지 않은 문서는 복구 못 함 |

Bi-Encoder는 질문과 문서를 각각 벡터화해 빠르게 비교하고, Cross-Encoder는 질문과 후보 문서를 함께 입력해 관계를 직접 평가한다. Reranker에는 Cross-Encoder가 자주 사용되지만 추가 추론 비용이 든다.

---

## 🟦 핵심 정리

### 💡 주요 개념

문서 분할과 기본 검색 품질이 낮다면 복잡한 후처리만 추가해도 근본 문제가 해결되지 않는다. 검색 개선 기법은 적용 전후의 정답 검색률, 지연 시간과 자원 사용량으로 평가한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `max_marginal_relevance_search(...)` | MMR 검색 실행 |
| `fetch_k` | MMR 후보 문서 수 |
| `k` | 최종 반환 문서 수 |
| `lambda_mult` | 관련성과 다양성 균형 조절 |
| `retriever.invoke(query)` | 확장 질문별 문서 검색 |

### ⭐ 한 줄 정리

> **RAG 검색 개선은 질문 확장, 결과 다양화와 후보 재정렬을 단계별로 적용해 더 적절한 근거를 선택한다.**

### 🔖 복습할 내용

- [ ] Multi-Query·MMR·Reranker 적용 시점 비교하기
- [ ] Bi-Encoder와 Cross-Encoder 구분하기
- [ ] 품질 향상과 추가 비용 함께 측정하기

