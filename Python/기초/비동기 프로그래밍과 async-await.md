---
source:
  - "[[02 정리노트/week13/day57_10.30]]"
---

# 비동기 프로그래밍과 async-await

## 1. 개념

비동기 프로그래밍은 API, 데이터베이스와 파일 통신처럼 결과를 기다리는 동안 실행 흐름을 효율적으로 전환하는 방식이다. Python에서는 `async def`로 Coroutine 함수를 정의하고 `await`로 비동기 작업의 완료를 기다린다.

> **핵심:** 비동기는 한 작업의 계산을 자동으로 빠르게 만드는 것이 아니라 I/O 대기 시간을 다른 작업이 활용할 수 있게 한다.

---

## 2. 쉽게 이해하기

동기 방식은 주문한 음식이 나올 때까지 계산대 앞에서 기다리는 것과 비슷하다. 비동기 방식은 주문을 접수한 뒤 음식이 준비되는 동안 다른 주문을 처리하고, 준비가 끝나면 다시 결과를 받는 방식과 비슷하다.

```text
API 요청 전송
  ↓
응답 대기 중 실행 흐름 양보
  ↓
다른 작업 처리 가능
  ↓
응답 준비 완료
  ↓
중단한 위치에서 실행 재개
```

---

## 3. 사용 방법

```python
from fastmcp.server.dependencies import get_context

async def get_data_from_resources(topic: str) -> str:
    ctx = get_context()
    uri = f"course://database/{topic}"
    response = await ctx.read_resource(uri)

    content = response.contents[0].content
    return content if isinstance(content, str) else content.decode("utf-8")
```

- `async def` → 호출하면 Coroutine 객체를 만드는 비동기 함수 정의
- `await` → 비동기 작업이 끝날 때까지 현재 Coroutine을 양보하고 결과를 받음
- `ctx.read_resource()` → MCP Resource를 비동기로 읽는 작업

`await`는 일반적으로 `async def` 안에서 사용한다. CPU 계산이 오래 걸리는 작업은 `async`만 붙여도 다른 작업에 실행 기회를 주지 않으므로 별도의 Process나 Thread 전략이 필요할 수 있다.

---

## 4. 예제

```python
import httpx

async def request_to_github(url: str) -> dict:
    async with httpx.AsyncClient(timeout=30.0) as client:
        response = await client.get(
            url,
            headers=get_headers(),
        )
        response.raise_for_status()
        return response.json()

@mcp.tool()
async def select_repository(owner: str, repo_name: str) -> str:
    url = f"https://api.github.com/repos/{owner}/{repo_name}"
    data = await request_to_github(url)
    return data.get("full_name", "")
```

`client.get()`이 GitHub 응답을 기다리는 동안 Event Loop는 다른 Coroutine을 실행할 수 있다. 응답이 준비되면 `await` 다음 줄부터 실행을 이어 간다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 동기 실행 | 비동기 실행 |
| --- | --- | --- |
| 실행 흐름 | 작업이 끝날 때까지 다음 단계 대기 | I/O 대기 중 다른 작업 실행 가능 |
| 함수 정의 | `def` | `async def` |
| 결과 받기 | 일반 함수 호출 | `await` 사용 |
| 적합한 작업 | 짧은 계산, 단순 변환 | API·DB·네트워크 I/O |

비동기와 병렬 실행은 같은 개념이 아니다. 비동기는 주로 하나의 Thread에서 대기 시간을 효율적으로 사용하는 동시성 방식이고, 병렬 실행은 여러 Core나 Process가 실제로 같은 시간에 계산을 수행하는 방식이다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Coroutine은 중간에 실행을 양보하고 나중에 재개할 수 있는 작업이다.
- Event Loop는 실행 가능한 Coroutine을 선택하고 관리한다.
- `await`는 비동기 작업의 결과를 받으면서 대기 중 실행 흐름을 양보한다.
- API와 데이터베이스처럼 I/O 대기가 많은 작업에 효과적이다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `async def` | 비동기 함수 정의 |
| `await` | 비동기 작업의 결과 대기 |
| `async with` | 비동기 Context Manager 사용 |
| `ctx.read_resource()` | MCP Resource 비동기 호출 |

### ⭐ 한 줄 정리

> **비동기 프로그래밍은 I/O 대기 중 실행 흐름을 양보하여 여러 작업을 효율적으로 처리한다.**

### 🔖 복습할 내용

- [ ] Coroutine과 일반 함수의 차이 설명하기
- [ ] `await`가 실행 흐름을 어떻게 바꾸는지 설명하기
- [ ] 비동기와 병렬 실행 비교하기
