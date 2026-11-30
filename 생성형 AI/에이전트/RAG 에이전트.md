---
source:
  - "[[02 정리노트/week12/day49_10.20]]"
---

# RAG 에이전트

## 1. 개념

RAG 에이전트는 사용자 요청을 분석해 문서 검색 도구가 필요한지 판단하고, 검색 결과를 관찰한 뒤 추가 검색이나 최종 답변을 선택하는 에이전트다.

> **핵심:** 모든 질문에 무조건 검색하지 않고 필요할 때 검색하며, 근거가 부족하면 답변을 만들지 않도록 검색 결과를 검증한다.

---

## 2. 쉽게 이해하기

질문을 바로 답할지 자료실에서 근거를 찾을지 판단하고, 찾은 자료가 부족하면 다시 검색하는 조사 담당자와 같다.

```text
LLM 판단
  ↓ 검색 필요
Retriever Tool 실행
  ↓ ToolMessage
LLM이 근거 확인
  ↓
추가 검색 또는 최종 답변
```

---

## 3. 사용 방법

```python
from langchain_core.tools import tool

@tool
def search_paper(query: str) -> str:
    """논문에서 질문과 관련된 근거를 검색합니다."""
    results = vectorstore.similarity_search_with_score(query, k=3)
    return "\n\n".join(
        f"{document.page_content}\n출처: {document.metadata}"
        for document, score in results
        if score <= threshold
    )
```

- 도구 설명 → 어떤 자료와 질문을 검색하는지 명시한다.
- 검색 개수 `k` → 후보 근거 수를 조절한다.
- 임계값 → 관련성이 부족한 후보를 제외한다.

---

## 4. 예제

```python
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import MemorySaver

graph = StateGraph(State)
graph.add_node("llm_node", llm_node)
graph.add_node("tool_node", tool_node)
graph.add_edge(START, "llm_node")
graph.add_conditional_edges(
    "llm_node",
    is_tools,
    {
        "tool_node": "tool_node",
        "end": END,
    },
)
graph.add_edge("tool_node", "llm_node")

app = graph.compile(checkpointer=MemorySaver())
```

`llm_node → tool_node → llm_node` 순환은 검색 결과를 관찰하고 다음 행동을 판단하는 ReAct 구조다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 고정 RAG 체인 | RAG 에이전트 |
| --- | --- | --- |
| 검색 | 모든 질문에 정해진 검색 | 모델이 필요 여부 판단 |
| 반복 | 일반적으로 고정 흐름 | 추가 검색 가능 |
| 제어 | 구현이 단순 | 종료 조건·도구 권한 관리 필요 |
| 비용 | 비교적 예측 가능 | 모델·검색 반복에 따라 증가 |

대화 기억과 문서 검색은 별도 기능이다. 이전 대화를 기억해도 질문에 필요한 근거는 문서 저장소에서 다시 검색할 수 있어야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

검색 도구는 본문뿐 아니라 원본 파일과 섹션 메타데이터를 반환한다. 최종 답변의 출처가 실제 검색 문서와 일치하는지 확인한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `@tool` | Retriever 검색을 Tool로 정의 |
| `tool_calls` | 검색 도구 호출 요청 확인 |
| `ToolMessage(...)` | 검색 결과를 모델에 전달 |
| `add_conditional_edges()` | 검색 또는 종료 경로 선택 |
| `MemorySaver()` | 대화별 그래프 상태 유지 |

### ⭐ 한 줄 정리

> **RAG 에이전트는 검색 필요 여부와 반복을 판단하며 검증된 문서 근거로 답변을 생성한다.**

### 🔖 복습할 내용

- [ ] 고정 RAG 체인과 에이전트 비교하기
- [ ] 검색 결과 여러 개를 ToolMessage로 연결하기
- [ ] 근거 부족과 출처 검증 처리하기

