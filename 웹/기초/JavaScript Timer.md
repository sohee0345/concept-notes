---
source:
  - "[[02 정리노트/week16/day71_11.19]]"
  - "[[02 정리노트/week16/day72_11.20]]"
---

# JavaScript Timer

## 1. 개념

JavaScript Timer는 `setInterval()`과 `setTimeout()`으로 일정 시간이 지난 뒤 Callback 실행을 예약하고, 반환된 ID로 예약 작업을 취소하는 기능이다. Countdown Timer에서는 남은 시간을 감소시키고 Stopwatch에서는 경과 시간을 증가시키며, 두 기능 모두 실행 중인 Interval과 화면 표시를 상태 흐름에 맞게 관리해야 한다.

> **핵심:** Timer를 안전하게 구현하려면 시간 값뿐 아니라 예약 작업의 ID와 실행 상태도 함께 관리한다.

---

## 2. 쉽게 이해하기

`setInterval()`은 일정 간격으로 계속 울리는 알람, `setTimeout()`은 한 번만 울리는 알람과 비슷하다. 알람을 중지하려면 예약할 때 받은 ID를 보관해야 한다.

```text
Timer 등록
  ↓ ID 저장
시간 경과 후 Callback 실행
  ↓
상태 변경·화면 갱신
  ↓
저장한 ID로 Timer 취소
```

---

## 3. 사용 방법

| 함수 | 역할 |
| --- | --- |
| `setInterval(callback, delay)` | `delay` 간격으로 Callback 반복 예약 |
| `setTimeout(callback, delay)` | `delay` 이후 Callback 한 번 예약 |
| `clearInterval(id)` | Interval 취소 |
| `clearTimeout(id)` | Timeout 취소 |

`delay`는 millisecond 단위이며 `1000`ms가 1초다. 실제 실행 시점은 다른 JavaScript 작업의 영향을 받아 늦어질 수 있다.

Stopwatch에서 `10`ms Interval이 실행될 때마다 Counter를 증가시키는 방식은 학습용으로 사용할 수 있지만, Callback 실행 횟수와 실제 경과 시간은 차이가 날 수 있다. 정확도가 중요하면 실제 시작 시각과 현재 시각의 차이를 기준으로 경과 시간을 계산해야 한다.

Countdown의 `MM:SS` 표시는 다음처럼 계산한다.

```javascript
const minutes = Math.floor(timeLeft / 60);
const seconds = timeLeft % 60;
const formattedTime = `${minutes.toString().padStart(2, "0")}:${seconds
  .toString()
  .padStart(2, "0")}`;
```

---

## 4. 예제

다음 HTML을 Browser에서 열면 Start, Stop, Reset이 동작하는 25분 Timer를 확인할 수 있다.

```html
<p id="timer">25:00</p>
<button id="start">Start</button>
<button id="stop">Stop</button>
<button id="reset">Reset</button>

<script>
  const timerEl = document.getElementById("timer");
  const startEl = document.getElementById("start");
  const stopEl = document.getElementById("stop");
  const resetEl = document.getElementById("reset");

  const initialTime = 25 * 60;
  let timeLeft = initialTime;
  let intervalId = null;

  function updateTimer() {
    const minutes = Math.floor(timeLeft / 60);
    const seconds = timeLeft % 60;

    timerEl.textContent = `${minutes.toString().padStart(2, "0")}:${seconds
      .toString()
      .padStart(2, "0")}`;
  }

  function stopTimer() {
    clearInterval(intervalId);
    intervalId = null;
  }

  function startTimer() {
    if (intervalId !== null) return;

    if (timeLeft === 0) {
      timeLeft = initialTime;
      updateTimer();
    }

    intervalId = setInterval(() => {
      timeLeft -= 1;
      updateTimer();

      if (timeLeft === 0) {
        stopTimer();
      }
    }, 1000);
  }

  function resetTimer() {
    stopTimer();
    timeLeft = initialTime;
    updateTimer();
  }

  startEl.addEventListener("click", startTimer);
  stopEl.addEventListener("click", stopTimer);
  resetEl.addEventListener("click", resetTimer);
</script>
```

`intervalId !== null` 검사는 Start를 여러 번 눌러도 Interval이 중복 등록되지 않게 한다. Reset은 Interval을 취소한 뒤 상태와 화면을 초기값으로 되돌린다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Countdown Timer | Stopwatch |
| --- | --- | --- |
| 목적 | 남은 시간 표시 | 경과 시간 측정 |
| 초기값 | 설정한 시간 | 0 |
| 상태 변화 | 감소 | 증가 |
| 일반적인 종료 | 0 도달 | 사용자가 중지 |

| 구분 | `setInterval()` | `setTimeout()` |
| --- | --- | --- |
| 실행 횟수 | 취소할 때까지 반복 | 한 번 |
| 취소 함수 | `clearInterval()` | `clearTimeout()` |
| 주요 용도 | Countdown, 주기적 갱신 | 지연 실행 |

| 구분 | Stop | Reset |
| --- | --- | --- |
| Interval | 취소 | 취소 |
| 남은 시간 | 유지 | 초기값으로 복원 |
| 화면 | 현재 표시 유지 | 초기 표시로 갱신 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Timer 함수는 Callback 실행을 예약하고 ID를 반환한다.
- Interval ID를 보관해야 실행 중복을 막고 작업을 취소할 수 있다.
- 화면 표시와 내부 시간 상태는 항상 함께 갱신한다.
- Reset은 Timer 취소, 상태 복원과 화면 갱신을 모두 수행한다.
- 정밀한 Stopwatch는 Callback 실행 횟수만이 아니라 실제 경과 시간을 기준으로 계산한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `setInterval(callback, 1000)` | 1초 간격 Callback 예약 |
| `clearInterval(intervalId)` | Interval 취소 |
| `Math.floor(timeLeft / 60)` | 분 계산 |
| `timeLeft % 60` | 초 계산 |
| `padStart(2, "0")` | 두 자리 시간 형식 생성 |

### ⭐ 한 줄 정리

> **JavaScript Timer는 시간 값, 예약 ID와 DOM 표시를 함께 관리해야 중복 실행과 초기화 오류를 막을 수 있다.**

### 🔖 복습할 내용

- [ ] Interval과 Timeout의 실행 방식 비교하기
- [ ] Interval ID를 저장해야 하는 이유 설명하기
- [ ] Start·Stop·Reset의 상태 변화 설명하기
- [ ] Countdown Timer와 Stopwatch의 상태 변화 비교하기
