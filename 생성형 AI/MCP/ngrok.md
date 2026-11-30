---
source:
  - "[[02 정리노트/week14/day58_11.02]]"
---

# ngrok

## 1. 개념

ngrok은 로컬 컴퓨터에서 실행 중인 Server Port를 외부에서 접근 가능한 HTTPS 주소와 연결하는 Tunnel 도구이다.

> **핵심:** 외부 AI Client가 `localhost`에 직접 접근할 수 없을 때 ngrok URL을 통해 로컬 MCP Server에 연결할 수 있다.

---

## 2. 쉽게 이해하기

로컬 Server로 들어오는 임시 외부 통로를 만드는 것과 같다.

```text
ChatGPT
  ↓ HTTPS 요청
ngrok 공개 URL
  ↓ Tunnel
localhost:8001
  ↓
FastMCP Server
```

---

## 3. 사용 방법

```bash
ngrok http 8001
```

- `http` → HTTP Server를 Tunnel로 연결
- `8001` → 로컬 MCP Server가 실행 중인 Port
- Forwarding URL → 외부 Client가 사용할 HTTPS 주소

MCP Endpoint가 `/mcp`라면 ChatGPT에 등록할 주소는 다음 형태가 된다.

```text
https://...ngrok-free.app/mcp
```

---

## 4. 예제

```text
1. FastMCP Server를 127.0.0.1:8001에서 실행
2. 다른 PowerShell에서 ngrok http 8001 실행
3. 생성된 HTTPS URL 확인
4. HTTPS URL 뒤에 /mcp 추가
5. ChatGPT의 Custom MCP Server 연결에 등록
```

실습 종료 시에는 ChatGPT 플러그인을 제거하고 `ngrok` PowerShell에서 `Ctrl+C`를 누른 뒤 MCP Server를 종료한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | localhost | ngrok URL |
| --- | --- | --- |
| 접근 범위 | 현재 컴퓨터 | 외부 Network에서 접근 가능 |
| 주소 | `127.0.0.1:8001` | 임시 HTTPS Domain |
| 보안 영향 | 외부에서 직접 접근 불가 | 외부 공개에 따른 인증 필요 |
| 주소 유지 | 실행 환경에서 고정 가능 | 무료 URL은 재실행 시 변경 가능 |

ngrok은 Server를 Cloud에 배포하는 것이 아니라 외부 요청을 로컬 Server로 전달한다. 로컬 Server나 ngrok Process가 종료되면 연결도 끊어진다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Tunnel은 외부 URL과 로컬 Port를 연결한다.
- URL이 바뀌면 MCP Client 연결 정보도 갱신한다.
- 외부 공개 전 인증과 제공 Tool의 권한을 확인한다.
- 사용이 끝나면 Tunnel Process를 종료한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `ngrok http 8001` | 로컬 8001 Port를 외부에 연결 |
| `/mcp` | MCP Server의 HTTP Endpoint |
| `Ctrl+C` | 실행 중인 Tunnel 종료 |

### ⭐ 한 줄 정리

> **ngrok은 외부 HTTPS URL을 로컬 MCP Server Port와 연결하는 임시 Tunnel을 만든다.**

### 🔖 복습할 내용

- [ ] localhost와 외부 URL의 차이 설명하기
- [ ] ngrok URL에 MCP Endpoint 연결하기
- [ ] 외부 공개 시 보안 항목 점검하기
