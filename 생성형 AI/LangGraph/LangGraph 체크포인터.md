---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# LangGraph 체크포인터

## 1. 개념

LangGraph 체크포인터는 그래프 실행 중의 State를 저장하고 이후 실행에서 복원하는 구성 요소다. `thread_id`를 사용해 서로 다른 대화 흐름의 상태를 구분한다.

> **핵심:** 메시지를 상태에 합치는 reducer와 여러 실행 사이에 상태를 보관하는 체크포인터는 역할이 다르다.

---

## 2. 쉽게 이해하기

State가 현재 작성 중인 작업 기록이라면 체크포인터는 특정 시점의 기록을 보관하는 저장 기능이다. 같은 `thread_id`로 다시 실행하면 해당 대화의 상태를 이어갈 수 있다.

```text
그래프 실행
  ↓ checkpoint 저장
thread_id로 대화 구분
  ↓ 다음 실행
저장된 State 복원
```

---

## 3. 사용 방법

```python
from langgraph.checkpoint.memory import MemorySaver

memory = MemorySaver()
app = graph.compile(checkpointer=memory)

config = {
    "configurable": {
        "thread_id": "conversation-1"
    }
}
```

- `checkpointer` → 실행 State의 저장과 복원을 담당한다.
- `thread_id` → 하나의 대화 흐름을 식별한다.
- checkpoint ID → 특정 시점에 저장된 State를 식별한다.

---

## 4. 예제

```python
import uuid
from langchain_core.messages import HumanMessage

thread_id = str(uuid.uuid4())
config = {"configurable": {"thread_id": thread_id}}

app.invoke(
    {"messages": [HumanMessage(content="내 이름은 김철수야")]},
    config=config,
)

result = app.invoke(
    {"messages": [HumanMessage(content="내 이름이 뭐였지?")]},
    config=config,
)
```

두 호출에 같은 `thread_id`를 사용하므로 두 번째 실행에서 첫 번째 대화 상태를 불러올 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 메모리 기반 체크포인터 | DB 기반 체크포인터 |
| --- | --- | --- |
| 저장 위치 | 실행 프로세스 메모리 | SQLite·PostgreSQL 등 |
| 종료 후 유지 | 일반적으로 안 됨 | 설정에 따라 유지 |
| 용도 | 실습·임시 상태 | 지속적인 서비스 상태 |

암호화 serializer를 연결하면 저장되는 상태를 암호화할 수 있다. 암호화만으로 모든 접근이 차단되는 것은 아니므로 키 관리와 DB 권한도 함께 통제한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

체크포인터를 사용하면 대화 상태 복원뿐 아니라 `interrupt()`로 중단한 실행을 승인 후 재개할 수 있다. 직접 테이블을 설계하면 저장 구조를 자유롭게 구성할 수 있지만 직렬화, 복원과 중복 방지를 직접 구현해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `MemorySaver()` | 메모리 기반 체크포인터 생성 |
| `compile(checkpointer=...)` | 그래프에 체크포인터 연결 |
| `thread_id` | 대화 흐름 구분 |
| `SqliteSaver(...)` | SQLite에 상태 저장 |
| `PostgresSaver(...)` | PostgreSQL에 상태 저장 |

### ⭐ 한 줄 정리

> **LangGraph 체크포인터는 thread_id별로 그래프 State를 저장하고 다음 실행에서 복원한다.**

### 🔖 복습할 내용

- [ ] reducer와 체크포인터의 역할 구분하기
- [ ] thread ID와 checkpoint ID 설명하기
- [ ] 메모리·SQLite·PostgreSQL 저장 방식 비교하기

