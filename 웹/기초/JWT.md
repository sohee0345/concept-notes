---
source:
  - "[[02 정리노트/week17/day75_11.25]]"
---

# JWT

## 1. 개념

JWT(JSON Web Token)는 여러 Claim을 JSON 형태로 표현하고 Signature를 붙여 전달하는 Token 형식이다. Server는 Signature와 만료 시간 등을 검증하여 Token이 변경되지 않았는지와 사용할 수 있는 상태인지 판단한다.

> **핵심:** JWT의 Signature는 무결성을 검증하지만 Payload를 비밀로 숨겨 주지는 않는다.

---

## 2. 쉽게 이해하기

JWT는 내용이 적힌 출입증에 발급자의 위조 방지 서명을 붙인 것과 비슷하다. 출입증의 내용은 읽을 수 있지만, 서명을 검증하면 누군가 내용을 바꾸었는지 확인할 수 있다.

```text
Header.Payload.Signature
   ↓       ↓       ↓
Algorithm Claim   무결성 검증
```

---

## 3. 사용 방법

| 구성 | 역할 |
| --- | --- |
| Header | Token 유형과 Signature Algorithm 표현 |
| Payload | 사용자 식별자와 `iat`, `exp` 같은 Claim 표현 |
| Signature | Header와 Payload의 변경 여부 및 서명 Key 검증 |

로그인에 성공하면 Token을 발급하고, Client는 보호된 Resource 요청에 Access Token을 포함한다. Server는 Algorithm, Signature와 만료 시간 등을 검증한 뒤 Claim을 사용한다.

Payload는 암호화된 비밀 공간이 아니므로 비밀번호나 민감한 개인정보를 넣지 않는다. Signing Key는 Code에 직접 작성하지 않고 안전한 설정에서 관리해야 한다.

---

## 4. 예제

PyJWT로 짧은 수명의 Access Token을 생성하고 검증하는 기본 구조다.

```python
from datetime import datetime, timedelta, timezone

import jwt
from django.conf import settings


now = datetime.now(timezone.utc)
payload = {
    "user_id": 1,
    "iat": now,
    "exp": now + timedelta(minutes=5),
}

token = jwt.encode(
    payload,
    settings.SECRET_KEY,
    algorithm="HS256",
)

claims = jwt.decode(
    token,
    settings.SECRET_KEY,
    algorithms=["HS256"],
)
```

`exp`가 지나거나 Signature가 올바르지 않으면 검증에 실패한다. 실제 Service에서는 예외 처리, Key 관리, Token 전달·저장 방식과 폐기 정책까지 함께 설계해야 한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Access Token | Refresh Token |
| --- | --- | --- |
| 역할 | 보호된 Resource 접근 | 새 Access Token 발급 |
| 사용 빈도 | 일반 인증 요청마다 사용 | Access Token 갱신 시 사용 |
| 수명 | 비교적 짧음 | 상대적으로 길 수 있음 |
| 탈취 영향 | 만료 전 Resource 접근 | Token 재발급 악용 가능 |

| 구분 | Server Session | JWT 기반 인증 |
| --- | --- | --- |
| 상태 확인 | Server의 Session 조회 | Token의 Signature·Claim 검증 |
| Client 전달 | 주로 Session ID Cookie | Token |
| 주요 관리 | Session 저장소·만료 | Key·Token 만료·폐기 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- JWT는 Header, Payload와 Signature로 구성된다.
- Payload는 기본적으로 암호화되지 않으므로 민감 정보를 넣지 않는다.
- Signature와 만료 시간을 반드시 검증해야 한다.
- Access Token은 Resource 접근, Refresh Token은 Access Token 재발급에 사용한다.
- Token 탈취와 폐기 문제도 인증 설계에 포함해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `jwt.encode(...)` | Claim을 담은 JWT 생성 |
| `jwt.decode(...)` | Signature와 Claim 검증 후 Payload 반환 |
| `iat` | Token 발급 시각 Claim |
| `exp` | Token 만료 시각 Claim |
| `algorithms=["HS256"]` | 허용할 검증 Algorithm 명시 |

### ⭐ 한 줄 정리

> **JWT는 Claim과 Signature를 이용해 인증 정보를 전달하며 Payload 공개성, 만료, Key와 폐기 정책을 함께 고려해야 한다.**

### 🔖 복습할 내용

- [ ] Header·Payload·Signature의 역할 설명하기
- [ ] Payload에 민감 정보를 넣으면 안 되는 이유 설명하기
- [ ] Access Token과 Refresh Token 비교하기
- [ ] JWT 발급과 검증 흐름 설명하기
