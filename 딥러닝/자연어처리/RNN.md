---
source:
  - "[[02 정리노트/week10/day40_10.06]]"
---

# RNN

## 1. 개념

RNN(Recurrent Neural Network)은 이전 시점의 은닉 상태를 현재 입력과 함께 사용하여 순서가 있는 데이터를 처리하는 신경망이다. 모든 시점에서 같은 가중치를 공유하며 은닉 상태를 계속 갱신한다.

> **핵심:** RNN은 이전까지의 정보를 은닉 상태로 전달하면서 시퀀스를 순서대로 처리한다.

---

## 2. 쉽게 이해하기

문장을 한 단어씩 읽으면서 지금까지의 내용을 짧게 메모하고, 새 단어를 읽을 때 이전 메모와 함께 해석하는 과정과 같다.

```text
현재 입력 xₜ + 이전 상태 hₜ₋₁
  ↓ 같은 RNN 가중치 사용
현재 상태 hₜ
  ↓
다음 시점으로 전달
```

은닉 상태는 이전 입력 전체가 아니라 예측에 필요한 정보를 압축한 표현이다.

---

## 3. 사용 방법

```python
rnn = nn.RNN(
    input_size=embedding_dim,
    hidden_size=64,
    num_layers=2,
    batch_first=True,
    bidirectional=True,
)

output, h_n = rnn(embedded)
sentence_state = torch.cat([h_n[-2], h_n[-1]], dim=1)
```

- `input_size` → 각 시점의 입력 벡터 크기다.
- `hidden_size` → 각 방향의 은닉 상태 크기다.
- `num_layers` → 쌓은 RNN 층 수다.
- `bidirectional=True` → 정방향과 역방향을 함께 계산한다.

---

## 4. 예제

```python
import torch
from torch import nn

rnn = nn.RNN(
    input_size=7,
    hidden_size=5,
    num_layers=3,
    bidirectional=True,
)

features = torch.zeros(2, 3, 7)
output, h_n = rnn(features)

print(output.shape)
print(h_n.shape)
```

실행 결과:

```text
torch.Size([2, 3, 10])
torch.Size([6, 3, 5])
```

입력은 `(sequence_length, batch, input_size)` 순서다. 양방향이므로 `output`의 마지막 축은 $2\times5=10$이고, `h_n`의 첫 축은 $2\times3=6$이다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 시퀀스 길이 | RNN 층 수 |
| --- | --- | --- |
| 의미 | 처리하는 시점·토큰 수 | 세로로 쌓은 RNN 깊이 |
| 영향 | 시간축 반복 횟수 | `h_n`의 층 축 크기 |
| 증가 예 | 문장이 길어짐 | `num_layers` 증가 |

`output`은 마지막 층의 모든 시점 출력을 담고, `h_n`은 모든 층과 방향의 최종 상태를 담는다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| 은닉 상태 | 현재까지의 시퀀스 정보를 압축한 표현 |
| 시간축 가중치 공유 | 모든 시점에서 같은 처리 규칙 사용 |
| 양방향 RNN | 정방향과 역방향 문맥을 함께 처리 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `nn.RNN(...)` | RNN 계층 생성 |
| `output, h_n = rnn(x)` | 모든 시점 출력과 최종 상태 반환 |
| `h_n[-1]` | 단방향 마지막 층의 최종 상태 |
| `torch.cat([h_n[-2], h_n[-1]], 1)` | 양방향 최종 상태 결합 |

### ⭐ 한 줄 정리

> **RNN은 같은 가중치를 시간축에서 반복 사용하며 은닉 상태로 이전 문맥을 다음 시점에 전달한다.**

### 🔖 복습할 내용

- [ ] 은닉 상태의 역할 설명하기
- [ ] `output`과 `h_n`의 형태 계산하기
- [ ] 양방향 RNN의 두 최종 상태 결합하기
