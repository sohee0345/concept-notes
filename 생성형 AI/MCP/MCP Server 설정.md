---
source:
  - "[[02 정리노트/week13/day57_10.30]]"
---

# MCP Server 설정

## 1. 개념

MCP Server 설정은 AI Client가 Server Process를 어떤 명령으로, 어느 작업 디렉터리에서, 어떤 환경변수와 함께 실행할지 정의하는 구성이다.

> **핵심:** Server 코드가 올바르더라도 `command`, `args`, `cwd`와 환경변수 설정이 실제 경로와 맞지 않으면 Client가 Server를 시작할 수 없다.

---

## 2. 쉽게 이해하기

AI Client에게 MCP Server의 실행 설명서를 제공하는 것과 같다.

```text
AI Client
  ↓ 설정 파일 확인
command로 Python 실행
  ↓
args의 Server 파일 전달
  ↓
cwd에서 Process 시작
  ↓
env·envFile의 환경변수 주입
  ↓
MCP Server 연결
```

---

## 3. 사용 방법

```json
{
  "servers": {
    "course-sql": {
      "command": "${workspaceFolder}/.venv/Scripts/python.exe",
      "args": ["${workspaceFolder}/mcp_sql.py"],
      "cwd": "${workspaceFolder}",
      "envFile": "${workspaceFolder}/.env"
    }
  }
}
```

- `servers` → 등록할 MCP Server 목록
- `command` → Process를 시작할 Python 등의 실행 파일
- `args` → 실행 파일에 전달할 MCP Server 파일과 추가 인자
- `cwd` → Process의 현재 작업 디렉터리
- `envFile` → 환경변수를 불러올 파일
- `env` → 설정 안에서 직접 전달할 환경변수

API Token과 데이터베이스 비밀번호는 설정 파일에 직접 노출하기보다 `.env`처럼 별도로 관리하고 저장소에 포함되지 않게 한다.

---

## 4. 예제

```json
{
  "servers": {
    "course-github": {
      "command": "${workspaceFolder}/.venv/Scripts/python.exe",
      "args": ["${workspaceFolder}/mcp_github.py"],
      "cwd": "${workspaceFolder}"
    },
    "course-sql": {
      "command": "${workspaceFolder}/.venv/Scripts/python.exe",
      "args": ["${workspaceFolder}/mcp_sql.py"],
      "cwd": "${workspaceFolder}",
      "envFile": "${workspaceFolder}/.env"
    }
  }
}
```

두 Server는 각각 독립된 Process로 실행된다. GitHub Server는 API를 호출하고, SQL Server는 `.env`에서 PostgreSQL 연결 정보를 읽어 데이터베이스에 접근한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `command` | `args` | `cwd` |
| --- | --- | --- | --- |
| 의미 | 실행할 프로그램 | 프로그램에 전달할 값 | Process의 작업 위치 |
| 실습 예 | 가상환경 Python | MCP Server `.py` 파일 | 프로젝트 폴더 |
| 오류 사례 | Python 경로가 없음 | Server 파일 경로가 틀림 | 상대 경로와 파일 탐색 실패 |

Client와 설정 파일 위치에 따라 최상위 Key가 `servers` 또는 `mcpServers`처럼 다를 수 있다. 이름이 비슷해도 Schema를 임의로 섞지 말고 해당 Client가 요구하는 형식을 사용한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- MCP 설정은 Client가 Server Process를 시작하는 방법을 정의한다.
- Windows에서는 가상환경 Python 경로와 경로 구분을 정확히 확인한다.
- Server 코드나 환경변수를 변경한 뒤에는 Process를 Restart한다.
- Token과 비밀번호는 환경변수로 분리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `command` | 실행 프로그램 지정 |
| `args` | Server 파일과 실행 인자 지정 |
| `cwd` | 작업 디렉터리 지정 |
| `envFile` | 환경변수 파일 연결 |
| `${workspaceFolder}` | 현재 Workspace 경로 참조 |

### ⭐ 한 줄 정리

> **MCP Server 설정은 AI Client가 올바른 Python·Server 파일·작업 경로·환경변수로 Server를 실행하도록 안내한다.**

### 🔖 복습할 내용

- [ ] `command`, `args`, `cwd`의 역할 구분하기
- [ ] 환경변수가 Server Process에 전달되는 과정 설명하기
- [ ] Server가 시작되지 않을 때 점검 순서 정리하기
