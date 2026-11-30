---
source:
  - "[[02 정리노트/week13/day56_10.29]]"
---

# Deep Agent

## 1. 개념

Deep Agent는 복잡한 요청을 계획하고 Tool, 전문 Sub-Agent와 파일 시스템을 사용해 여러 단계에 걸쳐 처리하는 Agent 구조이다. Sub-Agent로 역할을 분담하고 Backend로 작업 상태, 장기 기억과 결과 파일을 보존할 수 있다.

> **핵심:** Deep Agent는 한 번의 모델 응답이 아니라 전문 Agent와 저장소를 활용해 장기적인 작업을 수행한다.

---

## 2. 쉽게 이해하기

Deep Agent는 여러 전문가와 작업 공간을 가진 프로젝트 책임자와 비슷하다.

```text
사용자 요청
  ↓
Deep Agent
  ├─ Code Reviewer Sub-Agent
  ├─ Blog Writer Sub-Agent
  ├─ Backend에서 기억과 파일 조회
  └─ Tool로 실제 작업 수행
```

메인 Agent는 요청을 분석해 적합한 Sub-Agent를 호출하고, 만들어진 결과를 파일로 저장하거나 장기 기억에 남길 수 있다.

---

## 3. 사용 방법

```python
from deepagents import create_deep_agent

deep_agent = create_deep_agent(
    model=llm,
    store=postgre_store,
    backend=make_backend,
    subagents=[code_reviewer, blog_writer],
    middleware=middleware,
    system_prompt="""전문 Sub-Agent를 활용하여 요청을 처리하세요.
코드 분석은 code_reviewer에게, 블로그 작성은 blog_writer에게 맡기세요.""",
)
```

- `subagents` → 전문 업무를 담당할 Agent 목록
- `backend` → 상태, 기억과 파일을 저장할 방식
- `store` → 장기 기억을 저장할 Store
- `middleware` → 호출 제한과 중복 방지 같은 실행 제어

Sub-Agent의 이름과 설명, 메인 Agent의 호출 규칙이 명확해야 적절한 Agent를 선택할 수 있다.

---

## 4. 예제

```python
from langchain.agents.middleware import ToolCallLimitMiddleware

deep_agent = create_deep_agent(
    model=llm,
    store=postgre_store,
    backend=make_backend,
    subagents=[code_reviewer, blog_writer],
    middleware=[
        ToolCallLimitMiddleware(
            tool_name="task",
            run_limit=3,
            exit_behavior="continue",
        )
    ],
    system_prompt="""요청에 맞는 Sub-Agent를 선택하세요.
파일 생성 요청은 결과를 만든 뒤 /files/ 경로에 저장하세요.
장기 기억 요청은 /memories/ 경로를 사용하세요.""",
)
```

이 구성은 전문 Sub-Agent를 사용하면서 Backend 경로로 저장소를 선택하고, `task` Tool의 반복 호출을 제한한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 일반 LLM | RAG | Deep Agent |
| --- | --- | --- | --- |
| 주요 목적 | 단순 질문 응답 | 문서 근거 검색과 답변 | 복합 작업 수행 |
| 외부 정보 | 현재 입력 중심 | 준비된 문서 검색 | Tool·파일·Store 활용 |
| 작업 흐름 | 비교적 단순 | 검색 후 생성 | 계획·분기·반복·Sub-Agent |
| 적합한 예 | 일반 설명 | 내부 문서 질의 | 코드 리뷰, 파일 생성, 복합 조사 |

모든 질문을 Deep Agent로 처리하면 호출 비용과 지연이 불필요하게 커질 수 있다. 질문의 목적과 복잡도에 따라 처리 방식을 선택한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Sub-Agent는 전문 역할을 분담한다.
- Backend는 작업 상태, 장기 기억과 파일 결과물을 관리한다.
- System Prompt에는 Sub-Agent의 역할과 저장 경로 규칙을 명확히 적는다.
- Middleware와 HITL로 반복 호출과 위험한 작업을 제어한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `create_deep_agent()` | Deep Agent 생성 |
| `subagents=[...]` | 전문 Sub-Agent 등록 |
| `backend=...` | 파일 인터페이스의 저장 방식 연결 |
| `middleware=[...]` | 실행 제어 기능 등록 |

### ⭐ 한 줄 정리

> **Deep Agent는 전문 Sub-Agent, Tool과 Backend를 결합해 여러 단계의 복잡한 작업을 수행한다.**

### 🔖 복습할 내용

- [ ] 일반 LLM·RAG·Deep Agent 비교하기
- [ ] Sub-Agent를 분리할 기준 설명하기
- [ ] 저장 경로와 실행 제한 규칙 설계하기
