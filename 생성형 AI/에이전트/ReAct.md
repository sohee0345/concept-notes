---
source:
  - "[[02 정리노트/week11/day47_10.16]]"
---

# ReAct

## 1. 개념

ReAct는 Reasoning과 Acting을 결합해 모델의 판단, 도구 실행과 결과 관찰을 반복하는 에이전트 접근 방식이다. 도구를 한 번 호출하고 끝내지 않고 결과를 바탕으로 다음 행동을 다시 결정한다.

> **핵심:** 도구 실행 결과를 상태에 저장하고 다시 판단 노드로 돌아가는 순환 구조가 ReAct 반복을 만든다.

---

## 2. 쉽게 이해하기

문제를 해결하면서 필요한 자료를 하나씩 조사하고, 새로 얻은 정보를 보고 다음 조사 여부를 정하는 과정과 같다.

```text
판단
  ↓ 도구 필요
행동: 도구 실행
  ↓
관찰: 결과 확인
  ↓
다시 판단
  ↓ 도구 불필요
최종 답변
```

---

## 3. 사용 방법

```python
def should_continue(state: AgentState):
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "continue"
    return "end"
```

- 판단 노드 → 모델을 호출하여 답변이나 Tool Calling을 만든다.
- 도구 노드 → 요청된 도구를 실행하고 `ToolMessage`를 반환한다.
- 종료 조건 → 마지막 모델 응답에 추가 도구 호출이 없으면 끝낸다.

---

## 4. 예제

```python
from langgraph.graph import StateGraph, END

workflow = StateGraph(AgentState)
workflow.add_node("agent", call_model)
workflow.add_node("tools", tool_node)
workflow.set_entry_point("agent")

workflow.add_conditional_edges(
    "agent",
    should_continue,
    {
        "continue": "tools",
        "end": END,
    },
)
workflow.add_edge("tools", "agent")

graph = workflow.compile()
```

`agent → tools → agent` 연결이 도구 결과를 확인하고 다음 행동을 판단하게 한다. 도구가 더 필요하지 않으면 `END`로 이동한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 단일 Tool Calling | ReAct |
| --- | --- | --- |
| 도구 실행 | 한 번의 호출 중심 | 필요에 따라 여러 번 반복 |
| 결과 사용 | 최종 답변에 바로 활용 가능 | 결과를 관찰해 다음 행동 결정 |
| 흐름 | 비교적 단순 | 순환과 종료 조건 필요 |
| 관리 | 도구 실행 오류 | 반복 횟수·시간·비용까지 관리 |

---

## 🟦 핵심 정리

### 💡 주요 개념

ReAct는 복잡한 작업을 작은 판단과 행동으로 나눌 수 있지만, 항상 가장 효율적인 경로를 선택하지는 않는다. 허용 도구, 최대 반복 횟수, 실행 시간과 비용을 제한해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `bind_tools(tools)` | 모델에 도구 정보 연결 |
| `last_message.tool_calls` | 추가 도구 호출 여부 확인 |
| `ToolMessage(...)` | 도구 결과를 모델에 전달 |
| `add_conditional_edges()` | 계속 실행 또는 종료 선택 |
| `add_edge("tools", "agent")` | 관찰 후 판단 노드로 복귀 |

### ⭐ 한 줄 정리

> **ReAct는 판단·행동·관찰을 반복하며 필요한 도구를 단계적으로 사용하는 에이전트 방식이다.**

### 🔖 복습할 내용

- [ ] 판단·행동·관찰 단계 설명하기
- [ ] 도구 결과를 ToolMessage로 연결하기
- [ ] 반복 종료 조건과 실행 제한 설정하기

