---
source:
  - "[[02 정리노트/week17/day75_11.25]]"
---

# Cookie와 Session

## 1. 개념

Cookie는 Browser가 값을 저장하고 HTTP Request에 함께 전송할 수 있게 하는 Client 측 저장 방식이다. Session은 Server가 사용자별 상태를 관리하는 방식이며, 일반적인 Session 인증에서는 Cookie에 Session 식별자를 넣어 Server의 Session과 연결한다.

> **핵심:** Cookie는 Browser에 저장되고 Session은 Server에서 관리되며, Session ID가 두 영역을 연결한다.

---

## 2. 쉽게 이해하기

Session을 물품 보관소에 맡긴 짐, Session Cookie를 그 짐을 찾기 위한 보관증에 비유할 수 있다. Browser는 보관증을 가지고 있고, 실제 상태 정보는 Server가 관리한다.

```text
Browser의 Session Cookie
  ↓ Session ID 전송
Server의 Session 저장소
  ↓ 사용자 상태 조회
인증된 사용자 확인
```

---

## 3. 사용 방법

Session 기반 로그인은 일반적으로 다음 순서로 동작한다.

1. 사용자가 ID와 비밀번호를 전송한다.
2. Server가 인증 정보를 검증한다.
3. 인증에 성공하면 Server가 Session을 생성한다.
4. Session 식별자를 Cookie로 Browser에 전달한다.
5. Browser는 이후 Request마다 해당 Cookie를 전송한다.
6. Server는 Session을 조회해 사용자 상태를 확인한다.

Session 식별자가 탈취되면 다른 사람이 인증 상태를 악용할 수 있으므로 HTTPS, Cookie 보안 속성, 만료와 Session 종료 정책을 함께 고려해야 한다.

---

## 4. 예제

Django의 `login()`은 인증된 사용자를 현재 Session과 연결하고, 이후 Request에서는 `request.user`로 사용자를 확인할 수 있게 한다. `logout()`은 현재 인증 Session을 종료한다.

```text
login(request, user)
  ↓
Session에 인증 상태 연결
  ↓
다음 Request에서 request.user 확인
  ↓
logout(request)
  ↓
인증 Session 종료
```

---

## 5. 헷갈리는 개념 비교

| 구분 | Cookie | Session |
| --- | --- | --- |
| 저장 위치 | Browser | Server |
| 저장 내용 | 일반 Data 또는 Session ID | 사용자별 상태 정보 |
| Request 전달 | 해당 조건의 Cookie가 자동 포함될 수 있음 | Session 자체가 직접 전송되지는 않음 |
| 주요 위험 | 탈취·변조·의도하지 않은 전송 | 식별자 탈취, 만료·저장소 관리 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Cookie와 Session은 저장 위치와 역할이 다르다.
- Session 인증에서는 Cookie가 Session ID를 전달한다.
- Server는 Session ID로 인증 상태를 조회한다.
- Session ID도 인증 정보처럼 안전하게 보호해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `login(request, user)` | 인증된 사용자를 Session과 연결 |
| `request.user` | 현재 Session에 연결된 사용자 확인 |
| `logout(request)` | 현재 인증 Session 종료 |

### ⭐ 한 줄 정리

> **Session 인증은 Browser의 Cookie에 저장된 식별자로 Server의 사용자 상태를 찾아 인증을 유지한다.**

### 🔖 복습할 내용

- [ ] Cookie와 Session의 저장 위치 비교하기
- [ ] Session ID가 필요한 이유 설명하기
- [ ] 로그인 후 다음 Request에서 사용자를 찾는 흐름 설명하기
