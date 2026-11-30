---
source:
  - "[[02 정리노트/week13/day57_10.30]]"
---

# MCP

## 1. 개념

MCP(Model Context Protocol)는 AI Client가 외부 데이터와 기능을 발견하고 호출할 수 있도록 Client와 Server 사이의 통신 방식을 정의하는 Protocol이다.

> **핵심:** MCP Server가 데이터와 기능을 표준화된 형태로 제공하면 여러 AI Client가 이를 일관된 방식으로 사용할 수 있다.

---

## 2. 쉽게 이해하기

서로 다른 AI Client와 외부 서비스를 연결하는 공용 Adapter와 비슷하다.

```text
사용자
  ↓
AI Client
  ↓ MCP
MCP Server
  ├─ Resource
  ├─ Tool
  └─ Prompt
       ↓
API / DB / RAG / Agent
```

사용자는 AI Client에 자연어로 요청하고, Client는 MCP Server가 제공하는 항목 중 적절한 것을 선택해 호출한다.

---

## 3. 사용 방법

```python
from fastmcp import FastMCP

mcp = FastMCP(name="Course Server")

@mcp.resource("course://info")
def get_info() -> str:
    return "MCP 수업 정보"

@mcp.tool()
def add_integers(num1: int, num2: int) -> int:
    return num1 + num2

if __name__ == "__main__":
    mcp.run()
```

- `Resource` → URI로 식별하는 읽기 중심 데이터
- `Tool` → 입력을 받아 실행하는 기능
- `Prompt` → 재사용할 역할과 메시지 Template

Server를 구현한 뒤 Client 설정에 실행 명령과 Server 파일을 등록한다.

---

## 4. 예제

```json
{
  "servers": {
    "course-server": {
      "command": "${workspaceFolder}/.venv/Scripts/python.exe",
      "args": ["${workspaceFolder}/mcp_server.py"],
      "cwd": "${workspaceFolder}",
      "envFile": "${workspaceFolder}/.env"
    }
  }
}
```

`command`로 Python을 실행하고, `args`로 Server 파일을 전달한다. `cwd`는 상대 경로와 파일 접근의 기준이며, `envFile`에는 API Token이나 DB 연결 정보를 둔다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Resource | Tool | Prompt |
| --- | --- | --- | --- |
| 중심 역할 | 데이터 제공 | 기능 실행 | 지시 Template 제공 |
| 식별·호출 | URI로 읽기 | 이름과 입력 인자로 호출 | 이름과 Parameter로 가져오기 |
| 예시 | 문서, 설정, 조회 정보 | 계산, API·DB 호출 | 역할, 분석 절차 |

Tool도 데이터를 반환할 수 있지만 핵심은 실행 가능한 동작이라는 점이다. 단순히 읽을 데이터라면 Resource가 더 자연스럽다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- MCP Client는 Server가 제공하는 기능을 발견하고 호출한다.
- MCP Server는 Resource, Tool과 Prompt를 공개한다.
- MCP를 이용하면 기존 API, DB, RAG와 Agent를 여러 AI 환경에 연결할 수 있다.
- Client마다 설정 파일 Schema가 다를 수 있으므로 형식을 섞지 않는다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `FastMCP(name=...)` | MCP Server 생성 |
| `@mcp.resource(...)` | Resource 등록 |
| `@mcp.tool()` | Tool 등록 |
| `mcp.run()` | Server 실행 |

### ⭐ 한 줄 정리

> **MCP는 AI Client와 외부 데이터·기능을 공통 방식으로 연결하는 Client-Server Protocol이다.**

### 🔖 복습할 내용

- [ ] Client와 Server의 역할 구분하기
- [ ] Resource·Tool·Prompt 비교하기
- [ ] MCP Server 설정의 네 가지 핵심 값 확인하기
