---
source:
  - "[[02 정리노트/week16/day70_11.18]]"
---

# HTTP

## 1. 개념

HTTP(Hypertext Transfer Protocol)는 Client와 Server가 Request와 Response를 교환하기 위한 통신 규약이다. URL은 자원의 위치를, Method는 수행할 작업을, 상태 코드는 처리 결과를 나타낸다.

> **핵심:** HTTP 통신은 어디에 어떤 작업을 요청했는지와 Server가 어떻게 처리했는지를 구분해 읽는다.

---

## 2. 쉽게 이해하기

URL은 목적지 주소, Method는 요청할 행동, 상태 코드는 처리 결과표와 비슷하다.

```text
URL + Method를 포함한 Request
  ↓
Server 처리
  ↓
상태 코드 + 본문을 포함한 Response
```

---

## 3. 사용 방법

### URL 구성

```text
https://example.com:443/products/10?category=book
```

| 요소 | 역할 |
| --- | --- |
| `https` | 통신 Scheme |
| `example.com` | Server Host |
| `443` | 연결 Port |
| `/products/10` | 자원 Path |
| `category=book` | Query 조건 |

### Method와 상태 코드

| Method | 용도 |
| --- | --- |
| `GET` | 조회 |
| `POST` | 제출·생성 |
| `PUT` | 전체 수정·교체 |
| `PATCH` | 일부 수정 |
| `DELETE` | 삭제 |

상태 코드는 `2xx` 성공, `3xx` 이동 등 추가 처리, `4xx` Client 측 문제, `5xx` Server 측 문제로 구분한다. GET 요청의 Query Parameter와 Header를 Python에서 다루는 방법은 [[HTTP GET 요청]]에서 확인할 수 있다.

---

## 4. 예제

```text
GET 방식으로 /products/10 조회 요청
  ↓
Server가 자원 확인
  ├── 존재하고 처리 성공 → 200 OK
  ├── 존재하지 않음 → 404 Not Found
  └── 처리 중 오류 → 500 Internal Server Error
```

상태 코드는 결과의 범주를 알려 주므로 Response 본문과 함께 확인해야 원인을 구체적으로 판단할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | HTTP | HTTPS |
| --- | --- | --- |
| 의미 | Request·Response 통신 규약 | TLS로 보호하는 HTTP 통신 |
| 전송 보호 | 자체 TLS 보호 없음 | 기밀성과 무결성 보호 |

| 구분 | Authentication | Authorization |
| --- | --- | --- |
| 질문 | 사용자가 누구인가 | 이 사용자가 접근할 수 있는가 |
| 예 | 로그인 확인 | 관리자 Page 접근 권한 확인 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- HTTP는 Client와 Server의 Request·Response 규칙이다.
- URL은 Scheme, Host, Port, Path와 Query로 구성할 수 있다.
- Method는 자원에 수행할 작업을 나타낸다.
- 상태 코드는 Server의 처리 결과 범주를 나타낸다.
- HTTPS는 HTTP 통신을 TLS로 보호한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `GET` | 자원 조회 |
| `POST` | 데이터 제출 또는 자원 생성 |
| `PATCH` | 자원 일부 수정 |
| `404 Not Found` | 요청한 자원을 찾지 못함 |
| `500 Internal Server Error` | Server 처리 오류 |

### ⭐ 한 줄 정리

> **HTTP는 URL과 Method로 작업을 요청하고 상태 코드와 본문으로 처리 결과를 전달한다.**

### 🔖 복습할 내용

- [ ] URL 구성 요소 설명하기
- [ ] GET·POST·PUT·PATCH·DELETE 비교하기
- [ ] 상태 코드 범위와 HTTP·HTTPS 차이 설명하기
