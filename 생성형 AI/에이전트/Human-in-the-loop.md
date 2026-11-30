---
source:
  - "[[02 정리노트/week13/day56_10.29]]"
---

# Human-in-the-loop

## 1. 개념

Human-in-the-loop(HITL)는 Agent가 삭제, 수정, 외부 전송처럼 영향이 큰 작업을 실행하기 전에 사람의 승인이나 수정을 받는 제어 방식이다.

> **핵심:** 자율 Agent의 모든 작업을 막는 것이 아니라 위험한 Tool만 선택적으로 중단해 사람이 최종 결정한다.

---

## 2. 쉽게 이해하기

은행 앱에서 잔액 조회는 바로 허용하지만 송금 전에는 최종 확인을 요구하는 것과 비슷하다.

```text
Agent가 Tool 호출 결정
  ↓
안전한 읽기 → 즉시 실행
위험한 변경 → 실행 중단
                 ↓
          승인 / 수정 / 거부
```

---

## 3. 사용 방법

```python
safe_agent = create_deep_agent(
    model=llm,
    tools=tools,
    interrupt_on={
        "read_stock_data": False,
        "delete_stock_data": True,
        "update_stock_price": {
            "allowed_decisions": ["approve", "edit", "reject"]
        },
        "send_stock_report": {
            "allowed_decisions": ["approve", "reject"]
        },
    },
    checkpointer=checkpointer,
)
```

- `False` → 중단 없이 Tool 실행
- `approve` → 요청된 인자로 실행 승인
- `edit` → 인자를 수정한 뒤 실행
- `reject` → Tool 실행 거부

중단한 실행을 같은 흐름에서 재개하기 위해 Checkpointer와 동일한 `thread_id`가 필요하다.

---

## 4. 예제

```python
config = {
    "configurable": {
        "thread_id": "stock-delete-request"
    }
}

result = safe_agent.invoke(
    {
        "messages": [{
            "role": "user",
            "content": "2025-01-02 날짜의 주식 데이터를 삭제해줘",
        }]
    },
    config=config,
)
```

`delete_stock_data`에는 승인이 필요하도록 설정되어 있으므로 이 요청은 Tool 실행 전에 중단 대상이 된다. 승인 후 재개할 때도 같은 `thread_id`를 사용해야 Checkpointer가 중단된 실행 상태를 찾을 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 자동 실행 | Human-in-the-loop |
| --- | --- | --- |
| 결정 주체 | Agent | 위험 작업은 사람이 최종 결정 |
| 속도 | 빠름 | 승인 대기 시간이 발생 |
| 적합한 작업 | 읽기, 비파괴 조회 | 삭제, 수정, 결제, 외부 전송 |
| 위험 | 잘못된 호출이 즉시 실행 | 승인 절차로 영향 완화 |

모든 Tool에 승인을 요구하면 사용성이 크게 떨어진다. 변경 가능성, 복구 가능성, 외부 영향과 민감도를 기준으로 승인 대상을 정한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- `interrupt_on`으로 Tool별 승인 정책을 설정한다.
- 수정 가능한 Tool에는 `edit`를, 단순 전송에는 승인과 거부만 허용할 수 있다.
- Checkpointer는 중단 지점의 State를 저장한다.
- 동일한 `thread_id`로 승인 후 실행을 이어 간다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `interrupt_on={...}` | Tool별 중단 정책 설정 |
| `approve` | 원래 인자로 실행 승인 |
| `edit` | Tool 인자 수정 후 승인 |
| `reject` | 실행 거부 |

### ⭐ 한 줄 정리

> **Human-in-the-loop는 위험한 Tool 호출을 실행 직전에 중단해 사람이 승인·수정·거부하도록 한다.**

### 🔖 복습할 내용

- [ ] 승인이 필요한 Tool의 기준 정하기
- [ ] approve·edit·reject 구분하기
- [ ] Checkpointer와 thread ID가 필요한 이유 설명하기
