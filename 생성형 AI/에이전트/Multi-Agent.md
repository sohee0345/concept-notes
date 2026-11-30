---
source:
  - "[[02 정리노트/week13/day54_10.27]]"
---

# Multi-Agent

## 1. 개념

Multi-Agent 시스템은 특정 역할을 맡은 여러 전문 Agent가 작업을 나누고 결과를 주고받으며 하나의 요청을 해결하는 구조이다. 각 Agent에는 담당 업무와 관련된 Tool만 제공하고, Agent 사이의 전달 경로와 공유할 데이터를 명확하게 설계한다.

> **핵심:** Multi-Agent는 Agent 수가 아니라 역할 분리, 작업 전달, 결과 공유로 정의된다.

---

## 2. 쉽게 이해하기

한 사람이 조사, 작성, 검토를 모두 맡는 대신 각 분야의 담당자가 협업하는 팀과 비슷하다.

```text
사용자 요청
  ↓
Coordinator
  ├─ 계산 업무 → Calculator Agent
  └─ 텍스트 업무 → Text Agent
           ↓
      결과를 Coordinator에게 반환
```

Coordinator는 요청을 분석하고, 전문 Agent는 자신의 Tool로 작업을 처리한다. 한 요청에 여러 종류의 작업이 있으면 결과를 이어 받아 다른 Agent가 다음 작업을 수행할 수 있다.

---

## 3. 사용 방법

```python
from langgraph_swarm import create_handoff_tool

handoff_to_calculator = create_handoff_tool(
    agent_name="calculator_agent",
    name="handoff_to_calculator",
    description="계산이 필요할 때 계산 에이전트로 작업을 전달합니다.",
)
```

- `전문 Agent` → 관련 Tool과 명확한 역할만 담당한다.
- `Handoff` → 다른 Agent에게 작업과 실행 흐름을 전달한다.
- `Coordinator` → 요청을 분석하고 적절한 전문 Agent를 선택한다.

Handoff Tool의 대상 이름은 실제 Agent 이름과 일치해야 한다. Tool 설명에는 전달할 수 있는 업무 범위를 구체적으로 작성해야 한다.

---

## 4. 예제

```python
from langgraph_swarm import create_swarm

swarm = create_swarm(
    agents=[coordinator_agent, calculator_agent, text_agent],
    default_active_agent="coordinator_agent",
)

swarm_graph = swarm.compile()

result = swarm_graph.invoke({
    "messages": [{
        "role": "user",
        "content": "123과 543을 더해줘",
    }]
})

print(result["messages"][-1].content)
```

실행 결과:

```text
123과 543의 합은 666입니다. 더 계산 도와드릴까요?
```

Coordinator가 요청을 계산 업무로 판단해 Calculator Agent로 전달하고, 계산 결과를 바탕으로 최종 응답을 생성한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Single Agent | Multi-Agent |
| --- | --- | --- |
| 역할 | 한 Agent가 여러 업무 담당 | 전문 Agent가 역할별 업무 담당 |
| Tool 구성 | 여러 종류의 Tool을 함께 등록 | 역할과 관련된 Tool을 분리 |
| 작업 전달 | Agent 내부에서 Tool 선택 | Handoff로 다른 Agent에게 전달 |
| 적합한 작업 | 비교적 단순한 요청 | 전문 역할과 다단계 협업이 필요한 요청 |

Agent를 지나치게 세분화하면 호출 비용, 지연, 공유 상태 관리가 늘어난다. 독립적인 전문성이나 별도의 품질 검증이 필요한 단위를 중심으로 분리해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- 전문 Agent는 하나의 명확한 역할과 관련 Tool을 가진다.
- Handoff는 Agent 사이에서 작업과 제어권을 전달한다.
- Coordinator는 요청을 분석하여 적절한 전문 Agent를 선택한다.
- Agent 이름, Tool 설명, 시스템 프롬프트가 서로 일치해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `create_handoff_tool()` | Agent 사이의 전달 Tool 생성 |
| `create_agent()` | 역할과 Tool을 가진 Agent 생성 |
| `create_swarm()` | 여러 Agent를 하나의 시스템으로 구성 |
| `default_active_agent` | 요청을 처음 처리할 Agent 지정 |

### ⭐ 한 줄 정리

> **Multi-Agent는 명확한 역할을 가진 전문 Agent들이 Handoff와 공유 결과를 통해 협업하는 시스템이다.**

### 🔖 복습할 내용

- [ ] Agent를 분리할 기준 설명하기
- [ ] Handoff와 Coordinator의 역할 구분하기
- [ ] Multi-Agent가 불필요한 상황 설명하기
