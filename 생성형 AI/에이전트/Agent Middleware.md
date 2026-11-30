---
source:
  - "[[02 정리노트/week13/day56_10.29]]"
---

# Agent Middleware

## 1. 개념

Agent Middleware는 Agent 실행 과정의 특정 지점에 개입해 요청, 모델 호출, Tool 호출과 결과를 검사하거나 변경하고 실행을 제한하는 구성 요소이다.

> **핵심:** Middleware는 Agent의 핵심 코드를 바꾸지 않고도 호출 제한, 중복 방지와 정책 검사를 추가한다.

---

## 2. 쉽게 이해하기

Agent와 Tool 사이에서 요청을 확인하는 관리 장치와 비슷하다.

```text
Agent의 Tool 요청
  ↓
Middleware 검사
  ├─ 허용 → 실제 Tool 실행
  ├─ 중복 → 기존 결과 반환
  └─ 제한 초과 → 호출 중단 또는 대체 처리
```

---

## 3. 사용 방법

```python
from langchain.agents.middleware import ToolCallLimitMiddleware

middleware = [
    ToolCallLimitMiddleware(
        tool_name="task",
        run_limit=3,
        exit_behavior="continue",
    )
]
```

- `tool_name` → 제한할 Tool 이름
- `run_limit` → 한 실행에서 허용할 호출 횟수
- `exit_behavior` → 한도에 도달했을 때의 처리 방식

호출 횟수의 기준이 모델 호출, Tool 호출 또는 전체 실행 중 무엇인지 확인해야 한다.

---

## 4. 예제

```python
deep_agent = create_deep_agent(
    model=llm,
    subagents=[code_reviewer, blog_writer],
    middleware=[
        SubagentDedupMiddleware(),
        ToolCallLimitMiddleware(
            tool_name="task",
            run_limit=3,
            exit_behavior="continue",
        ),
    ],
)
```

`SubagentDedupMiddleware`는 Sub-Agent 종류와 작업 설명이 같은 요청의 결과를 캐시해 중복 실행을 줄이고, `ToolCallLimitMiddleware`는 `task` Tool 호출을 최대 세 번으로 제한한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Middleware | Callback Handler |
| --- | --- | --- |
| 목적 | 실행 흐름 통제 | 실행 관찰과 측정 |
| 동작 | 호출 차단·변경·결과 대체 가능 | 이벤트와 메트릭 기록 중심 |
| 대표 예 | 횟수 제한, 중복 제거 | 시간, 토큰, 비용, 오류 기록 |
| 실행 영향 | 직접적인 영향을 줄 수 있음 | 일반적으로 흐름을 바꾸지 않음 |

Middleware가 많은 상태를 내부에 보관하면 동시 실행과 사용자 간 데이터 혼합 문제가 생길 수 있다. 캐시 범위, thread 안전성과 사용자 격리를 함께 설계해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Middleware는 Agent 실행 중 요청과 결과에 개입한다.
- 호출 제한은 무한 반복과 예상 밖의 비용을 줄인다.
- 중복 제거는 같은 Sub-Agent 작업의 재실행을 방지한다.
- Callback Handler는 통제보다 관찰에 초점을 둔다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `AgentMiddleware` | 사용자 정의 Middleware 기반 클래스 |
| `wrap_tool_call()` | Tool 호출 전후 처리 정의 |
| `ToolCallLimitMiddleware()` | Tool 호출 횟수 제한 |
| `middleware=[...]` | Agent에 Middleware 등록 |

### ⭐ 한 줄 정리

> **Agent Middleware는 실행 흐름에 정책과 제한을 삽입해 Agent의 반복 호출과 위험을 통제한다.**

### 🔖 복습할 내용

- [ ] Middleware와 Callback Handler 비교하기
- [ ] Tool 호출 제한 기준 정하기
- [ ] 중복 캐시의 범위와 동시성 고려하기
