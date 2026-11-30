---
source:
  - "[[02 정리노트/week10/day41_10.07]]"
---

# LSTM

## 1. 개념

LSTM(Long Short-Term Memory)은 은닉 상태와 셀 상태를 함께 전달하고, 게이트로 정보의 유지·추가·출력을 조절하는 순환 신경망이다. 기본 RNN의 장기 의존성과 기울기 소실 문제를 완화하기 위해 사용한다.

> **핵심:** LSTM은 셀 상태에 흐르는 기억을 세 게이트로 조절하여 긴 시퀀스의 정보를 보존하기 쉽게 만든다.

---

## 2. 쉽게 이해하기

새 정보를 받을 때마다 메모장을 전부 다시 쓰지 않고, 지울 내용과 추가할 내용, 밖으로 보여 줄 내용을 각각 정하는 것과 같다.

```text
이전 셀 상태
  ↓ Forget Gate로 유지할 정보 선택
새 후보 정보
  ↓ Input Gate로 추가할 정보 선택
새 셀 상태
  ↓ Output Gate로 은닉 상태 생성
```

---

## 3. 사용 방법

```python
lstm = nn.LSTM(
    input_size=5,
    hidden_size=16,
    num_layers=1,
    batch_first=True,
)

output, (h_n, c_n) = lstm(features)
```

- `input_size` → 시점마다 입력되는 변수 수다.
- `hidden_size` → 은닉 상태와 셀 상태의 크기다.
- `h_n` → 각 층·방향의 최종 은닉 상태다.
- `c_n` → 각 층·방향의 최종 셀 상태다.

---

## 4. 예제

```python
import torch
from torch import nn

class LSTMForecast(nn.Module):
    def __init__(self):
        super().__init__()
        self.lstm = nn.LSTM(
            input_size=5,
            hidden_size=16,
            batch_first=True,
        )
        self.output = nn.Linear(16, 5)

    def forward(self, features):
        _, (h_n, _) = self.lstm(features)
        return self.output(h_n[-1])

model = LSTMForecast()
features = torch.randn(2, 10, 5)
predictions = model(features)
print(predictions.shape)
```

실행 결과:

```text
torch.Size([2, 5])
```

과거 10개 시점의 변수 5개를 입력받아 각 샘플마다 미래 값 5개를 출력한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 기본 RNN | LSTM |
| --- | --- | --- |
| 전달 상태 | 은닉 상태 | 은닉 상태와 셀 상태 |
| 기억 조절 | 단일 상태 갱신 | Forget·Input·Output Gate |
| 장기 정보 | 약해지기 쉬움 | 보존하기 쉬운 경로 제공 |
| 계산량 | 비교적 적음 | 게이트 연산으로 더 많음 |

LSTM은 장기 의존성을 완화하지만 데이터와 설정에 관계없이 항상 기본 RNN보다 좋은 것은 아니다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| 셀 상태 | 여러 시점에 기억을 전달하는 경로 |
| Forget Gate | 이전 기억의 유지량 결정 |
| Input Gate | 새 후보 기억의 추가량 결정 |
| Output Gate | 셀 상태에서 은닉 상태로 드러낼 양 결정 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `nn.LSTM(...)` | LSTM 계층 생성 |
| `output, (h_n, c_n) = lstm(x)` | 출력·은닉 상태·셀 상태 반환 |
| `h_n[-1]` | 단방향 마지막 층의 최종 은닉 상태 |
| `batch_first=True` | 입력을 배치 우선 형태로 사용 |

### ⭐ 한 줄 정리

> **LSTM은 셀 상태와 게이트를 이용해 시퀀스에서 기억할 정보와 잊을 정보를 학습한다.**

### 🔖 복습할 내용

- [ ] 은닉 상태와 셀 상태 구분하기
- [ ] 세 게이트의 역할 설명하기
- [ ] `output`, `h_n`, `c_n`의 형태 계산하기
