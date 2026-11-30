---
source:
  - "[[02 정리노트/week11/day47_10.16]]"
---

# LangGraph

## 1. 개념

LangGraph는 작업을 Node로 나누고 Edge로 연결하며, State를 공유·갱신하면서 실행 흐름을 구성하는 프레임워크다. 고정된 순서, 조건 분기와 반복 실행을 표현할 수 있다.

> **핵심:** Node는 작업을 수행하고, Edge는 다음 실행 위치를 정하며, State는 노드 사이에서 필요한 데이터를 전달한다.

---

## 2. 쉽게 이해하기

State를 공용 작업 기록지, Node를 각 담당자, Edge를 다음 담당자에게 이동하는 길이라고 생각할 수 있다.

```text
START
  ↓
질문 분석 Node
  ↓ Conditional Edge
기초 설명 / 실습 / 심화 Node
  ↓
END
```

---

## 3. 사용 방법

```python
from typing import Annotated
from typing_extensions import TypedDict
from langgraph.graph.message import add_messages

class State(TypedDict):
    messages: Annotated[list, add_messages]
    keywords: list
```

- `State` → 노드가 읽고 갱신하는 데이터 구조다.
- `add_messages` → 기존 메시지와 새 메시지를 합치는 reducer다.
- `Node` → 상태를 입력받아 변경할 상태 항목을 반환하는 함수다.

---

## 4. 예제

```python
from langgraph.graph import StateGraph, START, END

def create_graph():
    graph = StateGraph(State)

    graph.add_node("create_keywords", create_keywords_node)
    graph.add_node("create_answer", create_answer_node)

    graph.add_edge(START, "create_keywords")
    graph.add_edge("create_keywords", "create_answer")
    graph.add_edge("create_answer", END)

    return graph.compile()

app = create_graph()
result = app.invoke(initial_state)
```

전체 흐름을 설계하고 State와 Node를 정의한 다음 Edge를 연결한다. `compile()` 후 초기 상태를 `invoke()`에 전달하여 실행한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | LCEL | LangGraph |
| --- | --- | --- |
| 중심 구조 | 구성 요소의 데이터 전달 | 상태 기반 그래프 |
| 흐름 | 순차·병렬·분기 체인 | 분기·반복·순환 그래프 |
| 상태 | 입력과 출력 연결 중심 | 명시적 State 공유·갱신 |
| 적합한 작업 | 비교적 정해진 처리 흐름 | 동적 판단과 반복이 있는 흐름 |

LangGraph를 사용했다고 모두 멀티 에이전트인 것은 아니다. 하나의 모델과 여러 도구를 연결한 단일 에이전트 흐름도 구현할 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| State | 그래프에서 공유·갱신하는 데이터 |
| Node | 하나의 작업을 수행하는 함수 |
| Edge | 노드 사이의 실행 연결 |
| Conditional Edge | 상태에 따라 다음 노드를 선택하는 연결 |
| Reducer | 기존 값과 새 값을 합치는 규칙 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `StateGraph(State)` | 상태 기반 그래프 생성 |
| `add_node()` | 노드 등록 |
| `add_edge()` | 실행 경로 연결 |
| `add_conditional_edges()` | 조건 분기 연결 |
| `compile()` | 실행 가능한 그래프로 변환 |

### ⭐ 한 줄 정리

> **LangGraph는 State를 중심으로 Node와 Edge를 연결하여 분기와 반복이 있는 실행 흐름을 만든다.**

### 🔖 복습할 내용

- [ ] State·Node·Edge의 역할 구분하기
- [ ] 일반 Edge와 Conditional Edge 비교하기
- [ ] 상태별 누적·덮어쓰기 규칙 정하기

