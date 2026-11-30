---
source:
  - "[[02 정리노트/week12/day51_10.22]]"
---

# Self-RAG

## 1. 개념

Self-RAG는 검색 여부, 검색 문서의 관련성과 생성 답변의 품질을 검토하는 단계를 RAG 흐름에 포함하는 접근 방식이다.

> **핵심:** 검색 결과를 그대로 답변에 사용하지 않고 후보 문서와 생성 답변을 단계별로 평가한다.

---

## 2. 쉽게 이해하기

자료를 찾은 뒤 바로 답하지 않고 자료가 질문에 맞는지 확인하고, 답변을 작성한 뒤에도 질문에 적절한지 다시 검토하는 방식이다.

```text
검색 필요성 판단
  ↓
후보 문서 검색
  ↓ 문서 평가
관련 문서 선택
  ↓
답변 생성
  ↓ 답변 평가
최종 응답
```

---

## 3. 사용 방법

```python
class State(TypedDict):
    question: str
    need_vectordb: bool
    searched_docs: list[Document]
    relevant_docs: list[Document]
    answer: str
    final_answer: str
```

- 검색 판단 → 문서 검색이 필요한 질문인지 결정한다.
- 문서 평가 → 후보 문서 중 답변 근거로 사용할 문서를 선택한다.
- 답변 평가 → 생성 답변의 관련성·유용성·안전성을 확인한다.

---

## 4. 예제

```python
from langgraph.graph import StateGraph, START, END

graph = StateGraph(State)
graph.add_node("decide", decide_question_node)
graph.add_node("search", search_docs_node)
graph.add_node("evaluate_docs", evaluate_docs_node)
graph.add_node("generate", generate_answer_node)
graph.add_node("evaluate_answer", evaluate_answer_node)
graph.add_node("finalize", generate_final_answer_node)

graph.add_edge(START, "decide")
graph.add_conditional_edges(
    "decide",
    route_by_search_need,
    {"search": "search", "general": "generate_general"},
)
graph.add_edge("search", "evaluate_docs")
graph.add_edge("evaluate_docs", "generate")
graph.add_edge("generate", "evaluate_answer")
graph.add_edge("evaluate_answer", "finalize")
graph.add_edge("finalize", END)
```

기능을 노드로 나누면 검색·평가·생성 중 어느 단계에서 문제가 생겼는지 확인하기 쉽다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Adaptive RAG | Self-RAG |
| --- | --- | --- |
| 판단 대상 | 사용자 질문 | 검색 결과와 생성 답변 |
| 핵심 목적 | 처리 경로 선택 | 근거와 답변 검토 |
| 대표 기능 | Simple·Normal·Complex 분기 | 문서 필터링·답변 평가 |

이번 실습은 일반 LLM과 LangGraph로 평가 단계를 구현했으며 Self-RAG 논문의 전용 학습 모델을 그대로 재현한 것은 아니다.

---

## 🟦 핵심 정리

### 💡 주요 개념

검색 필요성, 문서 관련성과 답변 품질은 서로 다른 판단이다. 각 결과를 State에 분리해 저장하면 조건 분기와 최종 응답 정책에 활용할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `StateGraph(State)` | 평가 단계 그래프 구성 |
| `add_conditional_edges()` | 검색 여부에 따른 분기 |
| `retriever.invoke(...)` | 후보 문서 검색 |
| `evaluate_docs_node(...)` | 관련 문서 선택 |
| `evaluate_answer_node(...)` | 생성 답변 평가 |

### ⭐ 한 줄 정리

> **Self-RAG는 검색 필요성부터 문서와 답변 품질까지 검토하여 최종 응답을 구성한다.**

### 🔖 복습할 내용

- [ ] Adaptive RAG와 Self-RAG 비교하기
- [ ] 검색 후보와 최종 근거 구분하기
- [ ] 각 노드의 입력·출력 State 정의하기

