---
source:
  - "[[02 정리노트/week12/day50_10.21]]"
---

# Adaptive RAG

## 1. 개념

Adaptive RAG는 사용자 질문을 먼저 분석하고 질문의 특성과 검색 필요성에 따라 검색 없는 답변, 기본 RAG 또는 복합 처리 경로를 선택하는 설계 방식이다.

> **핵심:** 모든 질문에 같은 검색을 적용하지 않고 필요한 근거와 작업 수에 맞춰 처리 전략을 선택한다.

---

## 2. 쉽게 이해하기

안내 데스크가 간단한 질문은 바로 답하고, 자료가 필요한 질문은 문서를 찾으며, 여러 요청이 섞인 질문은 담당 작업으로 나누는 것과 같다.

```text
질문 분석
  ├─ Simple  → 직접 답변
  ├─ Normal  → 문서 검색 후 답변
  └─ Complex → 질문 분해·개별 검색·통합
```

---

## 3. 사용 방법

```python
from langchain_core.runnables import RunnableBranch

conditional_chain = RunnableBranch(
    (lambda data: data["type"] == "normal", normal_chain),
    (lambda data: data["type"] == "complex", complex_chain),
    simple_chain,
)
```

- 분류 체인 → `simple`, `normal`, `complex` 중 하나를 반환한다.
- `RunnableBranch` → 분류 결과와 일치하는 체인을 선택한다.
- 기본 경로 → 예상하지 못한 분류값을 처리한다.

---

## 4. 예제

```python
from langchain_core.runnables import RunnablePassthrough

adaptive_rag = (
    {
        "type": analyze_chain,
        "user_msg": RunnablePassthrough(),
    }
    | conditional_chain
)

result = adaptive_rag.invoke(
    "온라인 해커톤의 일정을 설명해줘."
)
```

분류 체인의 출력과 조건식의 문자열을 같은 형식으로 정규화해야 한다. 질문의 길이보다 외부 근거 필요성과 독립적인 검색 작업 수를 기준으로 분류한다.

---

## 5. 헷갈리는 개념 비교

| 유형 | 검색 | 적합한 요청 |
| --- | --- | --- |
| Simple | 없음 | 인사·간단한 대화 |
| Normal | 한 번의 검색 | 하나의 문서 정보 요구 |
| Complex | 여러 검색과 통합 | 독립적인 정보 요구가 여러 개 |

이 세 유형은 강의 실습의 설계이며 Adaptive RAG의 고정 표준은 아니다. 서비스 목적과 실패 비용에 맞게 경로를 다르게 구성할 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

분류 오류는 잘못된 경로로 이어진다. 사실 질문이 Simple로 분류되면 근거 없는 답변이 나올 수 있고, 간단한 대화를 Normal로 분류하면 불필요한 검색 비용이 든다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `RunnableBranch(...)` | 조건에 맞는 처리 경로 선택 |
| `RunnablePassthrough()` | 원래 질문 유지 |
| `analyze_chain` | 질문 유형 분류 |
| `normal_chain` | 기본 RAG 처리 |
| `complex_chain` | 분해·검색·통합 처리 |

### ⭐ 한 줄 정리

> **Adaptive RAG는 질문을 먼저 분석하여 필요한 검색 횟수와 처리 복잡도에 맞는 경로를 선택한다.**

### 🔖 복습할 내용

- [ ] Simple·Normal·Complex 기준 구분하기
- [ ] 분류 출력과 분기 조건 맞추기
- [ ] 실제 질문 데이터로 분류 오류 평가하기

