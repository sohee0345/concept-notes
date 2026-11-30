---
source:
  - "[[02 정리노트/week13/day54_10.27]]"
---

# Supervisor 패턴

## 1. 개념

Supervisor 패턴은 상위 관리 Agent 또는 Node가 여러 전문 Agent의 실행 순서, 진행 상태, 결과 품질과 재시도를 관리하는 Multi-Agent 구조이다.

> **핵심:** Supervisor는 Agent를 호출하는 데서 끝나지 않고 결과를 평가해 다음 단계, 재시도 또는 종료를 결정한다.

---

## 2. 쉽게 이해하기

회사에서 팀장이 팀원에게 업무를 맡기고 결과를 검토하는 과정과 비슷하다.

```text
Supervisor
  ↓ 업무 배정
Research Agent
  ↓ 결과 제출
Supervisor
  ├─ 통과 → Writer Agent
  └─ 실패 → Research Agent 재실행
```

각 Agent는 전문 업무를 수행하고, Supervisor는 State에 기록된 결과와 진행 단계를 보고 다음 경로를 선택한다.

---

## 3. 사용 방법

```python
from typing import TypedDict

class State(TypedDict, total=False):
    current_step: str
    retry_counts: dict
    research_data: str
    draft_content: str
    final_blog_post: str
```

- `current_step` → 현재까지 완료한 단계
- `retry_counts` → Agent별 재시도 횟수
- `Agent 결과 필드` → 다음 Agent와 Supervisor가 사용할 산출물

먼저 Agent별 입력과 출력, 성공 기준을 정한다. 이후 전문 Agent가 결과를 State에 기록하고 Supervisor로 돌아오게 연결한다. Supervisor는 결과를 평가하여 다음 Agent 또는 재실행할 Agent를 선택한다.

---

## 4. 예제

```python
from langgraph.graph import END, START, StateGraph

graph = StateGraph(State)
graph.add_node("supervisor", supervisor_agent_node)
graph.add_node("research", research_agent_node)
graph.add_node("writer", writer_agent_node)
graph.add_node("final", final_answer_node)

graph.add_edge(START, "supervisor")
graph.add_conditional_edges(
    "supervisor",
    lambda state: state.get("current_step", "start"),
    {
        "start": "research",
        "research_completed": "writer",
        "draft_completed": "final",
    },
)

graph.add_edge("research", "supervisor")
graph.add_edge("writer", "supervisor")
graph.add_edge("final", END)

app = graph.compile()
```

전문 Agent 실행 후 Supervisor로 돌아오도록 Edge를 연결한다. Supervisor가 `current_step`과 결과 평가를 바탕으로 다음 Node를 선택하므로 검증과 재시도 흐름을 한곳에서 관리할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Coordinator | Supervisor |
| --- | --- | --- |
| 중심 역할 | 요청을 적합한 Agent에게 전달 | 전체 Workflow와 결과 품질 관리 |
| 판단 기준 | 요청의 업무 종류 | 현재 단계, 산출물, 성공 기준 |
| 재시도 | 필수 기능은 아님 | 실패 결과의 재실행을 관리 |
| 상태 관리 | 전달에 필요한 문맥 중심 | 진행 단계, 결과, 횟수, 완료 상태 중심 |

두 역할은 시스템에 따라 하나의 Agent가 함께 맡을 수도 있다. 중요한 것은 이름보다 실제 책임과 종료 조건을 명확히 정의하는 것이다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Supervisor는 전문 Agent의 실행 순서와 결과 품질을 관리한다.
- State는 입력, 산출물, 진행 단계와 재시도 횟수를 공유한다.
- 실패 시 되돌아갈 단계와 최대 재시도 횟수가 필요하다.
- 완료 조건과 최대 횟수 도달 후 처리 방법을 함께 설계해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `StateGraph(State)` | 공유 상태를 사용하는 Workflow 생성 |
| `add_node()` | Supervisor와 전문 Agent 등록 |
| `add_conditional_edges()` | 상태에 따른 다음 Agent 선택 |
| `retry_counts` | Agent별 재시도 횟수 관리 |

### ⭐ 한 줄 정리

> **Supervisor 패턴은 전문 Agent의 결과를 평가하며 다음 실행, 제한된 재시도와 종료를 통제한다.**

### 🔖 복습할 내용

- [ ] Coordinator와 Supervisor 비교하기
- [ ] State에 저장할 필드 설계하기
- [ ] 재시도 상한과 종료 조건 정하기
