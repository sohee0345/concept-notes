---
source:
  - "[[02 정리노트/week16/day71_11.19]]"
  - "[[02 정리노트/week16/day72_11.20]]"
---

# DOM과 이벤트

## 1. 개념

DOM(Document Object Model)은 HTML 문서를 JavaScript에서 접근하고 수정할 수 있는 객체 구조로 표현한다. Event는 Click처럼 사용자나 Browser에서 발생한 사건이며, Event Listener는 사건이 발생했을 때 실행할 Handler를 연결한다.

> **핵심:** Event Handler가 프로그램 상태를 바꾸고, DOM 조작이 변경 결과를 화면에 반영한다.

---

## 2. 쉽게 이해하기

DOM 요소가 화면의 부품이라면 Event Listener는 각 부품에 연결된 감지 장치와 비슷하다. Button을 누르면 Handler가 실행되고, 계산 결과가 다시 DOM Text에 표시된다.

```text
사용자 행동
  ↓ Event 발생
Event Listener
  ↓ Handler 실행
상태 계산·변경
  ↓
DOM 요소 갱신
```

---

## 3. 사용 방법

```javascript
const button = document.getElementById("start");
const result = document.getElementById("result");

button.addEventListener("click", () => {
  result.textContent = "시작했습니다.";
});
```

제거해야 하는 Listener는 Function 참조를 보관해서 등록한다.

```javascript
function handleClick() {
  result.textContent = "시작했습니다.";
}

button.addEventListener("click", handleClick);
button.removeEventListener("click", handleClick);
```

`removeEventListener()`는 Event Type과 Function 참조가 등록할 때와 모두 일치해야 한다. 같은 모양의 Arrow Function을 다시 작성해도 새 Function 객체이므로 기존 Listener를 제거할 수 없다.

- `getElementById()` → ID가 일치하는 DOM 요소 하나에 접근
- `querySelectorAll()` → CSS Selector에 맞는 요소들을 선택
- `addEventListener(type, handler)` → Event와 Handler 연결
- `removeEventListener(type, handler)` → 같은 참조로 등록한 Event Handler 해제
- `textContent` → 요소의 Text를 읽거나 변경
- `event.currentTarget` → 현재 Handler가 연결된 요소 확인

---

## 4. 예제

다음 예제는 Button Click, 난수 선택, 조건문과 DOM 갱신을 연결한 가위바위보다.

```html
<button id="rock">Rock</button>
<button id="paper">Paper</button>
<button id="scissors">Scissors</button>
<p id="result"></p>

<script>
  const buttons = document.querySelectorAll("button");
  const resultEl = document.getElementById("result");
  const choices = ["rock", "paper", "scissors"];

  function computerPlay() {
    const index = Math.floor(Math.random() * choices.length);
    return choices[index];
  }

  function playRound(playerChoice, computerChoice) {
    if (playerChoice === computerChoice) {
      return "무승부";
    }

    const playerWins =
      (playerChoice === "rock" && computerChoice === "scissors") ||
      (playerChoice === "paper" && computerChoice === "rock") ||
      (playerChoice === "scissors" && computerChoice === "paper");

    return playerWins ? "승리" : "패배";
  }

  buttons.forEach((button) => {
    button.addEventListener("click", () => {
      const computerChoice = computerPlay();
      resultEl.textContent = playRound(button.id, computerChoice);
    });
  });
</script>
```

각 Button의 `id`가 사용자 선택이 되고, `computerPlay()`가 Computer 선택을 만든다. `playRound()`가 승패를 반환하면 `textContent`로 결과를 화면에 표시한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | DOM | Event |
| --- | --- | --- |
| 의미 | HTML 문서를 표현한 객체 구조 | Click, 입력, 시간 경과처럼 발생한 사건 |
| 역할 | 요소 접근·변경 | Handler 실행 계기 제공 |

| 구분 | `textContent` | `innerHTML` |
| --- | --- | --- |
| 처리 방식 | Text로 읽고 씀 | HTML Markup으로 해석해 읽고 씀 |
| 단순 결과 표시 | 적합 | Markup이 필요할 때만 사용 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- DOM은 HTML 요소를 JavaScript 객체로 다룰 수 있게 한다.
- Event Listener는 사용자 행동과 Handler를 연결한다.
- Listener를 제거할 때는 등록한 Function 참조를 그대로 사용한다.
- Handler는 상태를 계산하고 DOM을 갱신한다.
- 단순 Text 출력에는 `textContent`를 사용할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `document.getElementById(id)` | ID로 요소 접근 |
| `document.querySelectorAll(selector)` | Selector에 맞는 여러 요소 선택 |
| `addEventListener("click", handler)` | Click Handler 등록 |
| `removeEventListener("click", handler)` | 동일한 참조의 Click Handler 해제 |
| `element.textContent = value` | Text 변경 |
| `button.id` | Click한 Button의 선택값 확인 |

### ⭐ 한 줄 정리

> **DOM과 Event를 연결하면 사용자의 행동으로 상태를 바꾸고 그 결과를 Web 화면에 표시할 수 있다.**

### 🔖 복습할 내용

- [ ] DOM과 Event의 역할 구분하기
- [ ] Event Listener에 함수 자체를 전달하는 이유 설명하기
- [ ] Event Listener를 제거할 때 Function 참조가 같아야 하는 이유 설명하기
- [ ] 사용자 Click부터 화면 갱신까지의 흐름 설명하기
