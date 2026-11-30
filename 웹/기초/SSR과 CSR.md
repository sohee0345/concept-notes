---
source:
  - "[[02 정리노트/week16/day72_11.20]]"
---

# SSR과 CSR

## 1. 개념

SSR(Server-Side Rendering)은 Server가 HTML을 생성해 Browser에 전달하는 방식이고, CSR(Client-Side Rendering)은 Browser의 JavaScript가 데이터와 DOM을 이용해 화면을 구성하는 방식이다.

> **핵심:** SSR과 CSR의 가장 기본적인 차이는 주요 HTML을 Server와 Browser 중 어디에서 구성하는가에 있다.

---

## 2. 쉽게 이해하기

SSR은 완성된 문서를 받아 보는 방식, CSR은 문서의 재료와 조립 방법을 받은 뒤 Browser에서 화면을 만드는 방식에 비유할 수 있다.

```text
SSR: Server에서 HTML 완성 → Browser에 전달
CSR: 기본 문서·JavaScript 전달 → Browser에서 화면 구성
```

---

## 3. 사용 방법

### SSR 흐름

```text
사용자 Request
  ↓
Server 데이터 조회·HTML 생성
  ↓
완성된 HTML Response
  ↓
Browser Page 표시
```

### CSR 흐름

```text
사용자 Request
  ↓
기본 HTML·JavaScript Response
  ↓
Browser에서 JavaScript 실행
  ↓
Data 요청·DOM 구성
  ↓
Page 표시
```

Application의 모든 화면을 반드시 한 방식으로만 구성해야 하는 것은 아니다. 중요한 것은 각 Page에서 콘텐츠 생성 위치와 Data 흐름을 이해하는 것이다.

---

## 4. 예제

상품 목록 Page를 예로 들면 SSR에서는 Server가 상품 데이터를 조회해 목록이 포함된 HTML을 반환할 수 있다. CSR에서는 Browser가 기본 Page와 JavaScript를 받은 뒤 상품 API를 호출하고, 응답 데이터를 이용해 목록 DOM을 만든다.

```text
SSR
상품 Request → Server 상품 조회 → 목록 HTML 생성 → Browser 표시

CSR
기본 Page 요청 → JavaScript 실행 → 상품 API 요청 → Browser에서 목록 생성
```

두 방식 모두 같은 상품 목록을 보여 줄 수 있지만 HTML이 만들어지는 위치와 초기 Data 흐름이 다르다.

---

## 5. 헷갈리는 개념 비교

| 구분 | SSR | CSR |
| --- | --- | --- |
| HTML 생성 중심 | Server | Browser |
| 초기 콘텐츠 | Response HTML에 포함 가능 | JavaScript 실행 뒤 생성 가능 |
| 화면 변경 | Server에서 새 HTML을 받아 처리 가능 | DOM의 필요한 부분을 동적으로 변경 가능 |
| 검색 고려 | 초기 HTML 콘텐츠 활용 가능 | Rendering과 검색 시스템의 JavaScript 처리 고려 |

SSR이라고 항상 빠르거나 SEO에 절대적으로 유리한 것은 아니며, CSR이라고 검색 결과에 노출되지 않는 것도 아니다. 실제 결과는 Rendering 구성, Data 요청, Cache와 검색 시스템의 처리 방식에 따라 달라진다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- SSR은 Server가 HTML을 생성한다.
- CSR은 Browser의 JavaScript가 화면을 구성한다.
- 두 방식은 초기 콘텐츠 전달과 화면 갱신 흐름이 다르다.
- 검색 가능성과 성능은 Rendering 방식 하나만으로 단정하지 않는다.

### ⭐ 한 줄 정리

> **SSR과 CSR은 주요 HTML을 Server와 Browser 중 어디에서 구성하는지에 따라 Web Page의 Data와 Rendering 흐름이 달라지는 방식이다.**

### 🔖 복습할 내용

- [ ] SSR과 CSR의 HTML 생성 위치 비교하기
- [ ] 두 방식의 초기 Data 흐름 설명하기
- [ ] CSR이 반드시 검색되지 않는 것은 아닌 이유 설명하기
