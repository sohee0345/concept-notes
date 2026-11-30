---
source:
  - "[[02 정리노트/week13/day57_10.30]]"
---

# FastMCP

## 1. 개념

FastMCP는 Python 함수와 Decorator를 이용해 Resource, Tool과 Prompt를 등록하고 MCP Server를 구현할 수 있게 하는 도구이다.

> **핵심:** 일반 Python 함수를 MCP 구성 요소로 등록해 AI Client가 호출할 수 있는 Server로 공개한다.

---

## 2. 쉽게 이해하기

Python 함수에 MCP용 이름표를 붙여 AI Client가 찾고 사용할 수 있게 만드는 방식이다.

```text
Python 함수
  ↓ @mcp.resource / @mcp.tool / @mcp.prompt
MCP 구성 요소로 등록
  ↓ mcp.run()
AI Client에서 발견·호출
```

---

## 3. 사용 방법

```python
from fastmcp import FastMCP

mcp = FastMCP(name="Course Server")

@mcp.resource("course://database/{topic}")
def get_topic(topic: str) -> str:
    return topic

@mcp.tool()
def add_integers(num1: int, num2: int) -> int:
    return num1 + num2

@mcp.prompt
def teacher_prompt() -> str:
    return "초보자가 이해할 수 있도록 설명하세요."
```

- `FastMCP(...)` → Server 이름과 설명 설정
- `@mcp.resource(...)` → URI와 함수를 Resource로 연결
- `@mcp.tool()` → 함수를 Tool로 등록
- `@mcp.prompt` → Prompt Template 등록

함수의 이름, Docstring과 Type Hint는 Client가 기능과 입력 Schema를 이해하는 데 도움을 준다.

---

## 4. 예제

```python
from fastmcp.server.dependencies import get_context

@mcp.resource("course://database/{topic}")
def get_topic(topic: str) -> str:
    database = {
        "resources": "read-only data by URI",
        "tools": "functions the LLM can invoke",
    }
    return database.get(topic.strip().lower(), "항목이 없습니다.")

@mcp.tool()
async def read_topic(topic: str) -> str:
    ctx = get_context()
    response = await ctx.read_resource(
        f"course://database/{topic}"
    )
    content = response.contents[0].content
    return content if isinstance(content, str) else content.decode("utf-8")
```

Tool은 Context를 통해 같은 Server의 Resource를 비동기로 읽고 결과를 반환한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 동기 함수 | 비동기 함수 |
| --- | --- | --- |
| 정의 | `def` | `async def` |
| 호출 | 일반 함수 호출 | 결과를 받을 때 `await` 사용 |
| 적합한 작업 | 짧은 계산과 변환 | API·DB·Resource 같은 I/O 대기 |

비동기는 한 작업의 계산 시간을 자동으로 줄이는 기능이 아니다. I/O 대기 중 다른 작업을 처리할 수 있게 해 Server의 동시 처리 효율을 높이는 방식이다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- FastMCP 객체가 하나의 MCP Server를 나타낸다.
- Decorator로 Python 함수를 MCP 구성 요소로 등록한다.
- URI Variable과 함수 Parameter의 이름을 일치시킨다.
- 외부 I/O 작업은 `async`와 `await`로 처리할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `FastMCP(name=...)` | Server 객체 생성 |
| `@mcp.resource(uri)` | Resource 등록 |
| `@mcp.tool()` | Tool 등록 |
| `@mcp.prompt` | Prompt 등록 |
| `get_context()` | 현재 MCP 실행 Context 접근 |
| `mcp.run()` | Server 실행 |

### ⭐ 한 줄 정리

> **FastMCP는 Python 함수를 Resource·Tool·Prompt로 등록해 MCP Server를 빠르게 구현하도록 돕는다.**

### 🔖 복습할 내용

- [ ] FastMCP Server의 생성 순서 설명하기
- [ ] Parameterized Resource 구현하기
- [ ] 동기와 비동기 Tool의 사용 상황 구분하기
