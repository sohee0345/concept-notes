---
source:
  - "[[02 정리노트/week16/day72_11.20]]"
---

# BOM

## 1. 개념

BOM(Browser Object Model)은 Browser에서 실행되는 JavaScript가 Browser 창, 실행 환경, 현재 URL과 Session 방문 기록 등의 정보와 기능을 사용할 수 있게 제공하는 객체 모델이다.

> **핵심:** BOM은 HTML 문서가 아니라 Browser 환경의 정보와 동작을 다룬다.

---

## 2. 쉽게 이해하기

DOM이 현재 문서 안의 요소를 다루는 도구라면 BOM은 문서를 보여 주는 Browser 자체를 다루는 조종판과 비슷하다.

```text
window
  ├── navigator  실행 환경 정보
  ├── location   현재 URL과 이동
  ├── history    방문 기록 이동
  └── document   현재 문서의 DOM
```

---

## 3. 사용 방법

| 객체·Property | 역할 |
| --- | --- |
| `window` | Browser 창을 나타내며 전역 객체 역할도 수행 |
| `navigator.userAgent` | Browser가 제공하는 User-Agent 정보 |
| `navigator.platform` | Browser가 보고하는 Platform 정보 |
| `navigator.language` | 기본 언어 설정 |
| `location.href` | 전체 URL 확인 또는 다른 주소로 이동 |
| `location.hostname` | Host 이름 확인 |
| `location.pathname` | URL Path 확인 |
| `location.search` | Query String 확인 |
| `history.back()` | 이전 Session History로 이동 |
| `history.forward()` | 다음 Session History로 이동 |

환경 정보는 Browser가 제공하는 참고값이므로 사용자의 실제 장치나 특성을 확정하는 근거로 사용하지 않는다.

---

## 4. 예제

다음 코드는 Browser Console과 화면에서 BOM 정보를 확인하고 History 이동 Button을 연결한다.

```html
<button id="back">뒤로</button>
<pre id="environment"></pre>

<script>
  const environmentEl = document.getElementById("environment");
  const backEl = document.getElementById("back");

  environmentEl.textContent = [
    `language: ${navigator.language}`,
    `host: ${location.hostname}`,
    `path: ${location.pathname}`,
    `query: ${location.search}`,
  ].join("\n");

  backEl.addEventListener("click", () => {
    history.back();
  });
</script>
```

현재 Page에 이전 방문 기록이 없다면 `history.back()`을 호출해도 이동할 Page가 없을 수 있다. 출력되는 환경과 URL 값은 실행 위치에 따라 달라진다.

---

## 5. 헷갈리는 개념 비교

| 구분 | BOM | DOM |
| --- | --- | --- |
| 대상 | Browser 환경 | HTML 문서 |
| 대표 객체 | `window`, `navigator`, `location`, `history` | `document`, Element, Node |
| 주요 작업 | 환경 확인, URL·History 제어 | 요소 탐색과 내용·속성 변경 |

| 구분 | `location.assign()` | `location.replace()` |
| --- | --- | --- |
| 이동 | 새 URL로 이동 | 새 URL로 이동 |
| 현재 Page 기록 | 방문 기록에 남을 수 있음 | 현재 기록을 대체 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- `window`는 Browser 창을 나타내며 전역 객체 역할도 한다.
- `navigator`는 Browser가 보고하는 실행 환경 정보를 제공한다.
- `location`은 현재 URL 정보와 Page 이동 기능을 제공한다.
- `history`는 현재 Tab의 Session History 이동 기능을 제공한다.
- BOM 환경 정보는 사용자의 특성을 확정하는 정보가 아니다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `navigator.language` | 기본 언어 설정 확인 |
| `location.href` | 전체 URL 확인 또는 이동 |
| `location.pathname` | URL Path 확인 |
| `history.back()` | 이전 방문 기록으로 이동 |
| `history.forward()` | 다음 방문 기록으로 이동 |

### ⭐ 한 줄 정리

> **BOM은 JavaScript가 Browser의 환경 정보, URL과 방문 기록 같은 기능을 사용할 수 있게 한다.**

### 🔖 복습할 내용

- [ ] BOM과 DOM의 대상 비교하기
- [ ] `navigator`, `location`, `history`의 역할 설명하기
- [ ] `location.assign()`과 `location.replace()` 비교하기
