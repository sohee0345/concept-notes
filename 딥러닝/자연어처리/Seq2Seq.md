---
source:
  - "[[02 정리노트/week10/day42_10.08]]"
---

# Seq2Seq

## 1. 개념

Seq2Seq(Sequence to Sequence)는 Encoder가 입력 시퀀스를 상태로 표현하고 Decoder가 그 상태를 이용해 출력 시퀀스를 생성하는 구조다. 입력과 출력의 길이가 달라도 사용할 수 있어 기계 번역 같은 문제에 적합하다.

> **핵심:** Encoder의 최종 상태가 입력 정보를 Decoder에 전달하고, Decoder는 이전 토큰을 이용해 다음 토큰을 순서대로 생성한다.

---

## 2. 쉽게 이해하기

Encoder가 원문을 읽고 핵심 내용을 메모하면, Decoder가 그 메모를 바탕으로 번역문을 한 토큰씩 말하는 과정과 같다.

```text
입력 시퀀스
  ↓ Encoder
은닉 상태·셀 상태
  ↓ Decoder 초기 상태
<SOS> → 첫 토큰 → 다음 토큰 → <EOS>
```

---

## 3. 사용 방법

```python
encoder_outputs, (hidden, cell) = encoder(source)

decoder_input = target[:, 0:1]
predictions = []

for step in range(1, target.size(1)):
    logits, hidden, cell = decoder(
        decoder_input,
        hidden,
        cell,
    )
    predictions.append(logits)
    decoder_input = target[:, step:step + 1]
```

- `source` → Encoder가 읽을 입력 시퀀스다.
- `hidden`, `cell` → Encoder에서 Decoder로 전달할 LSTM 상태다.
- `target[:, 0:1]` → `<SOS>` 토큰이다.
- 정답 토큰을 다음 입력으로 사용하는 부분이 Teacher Forcing이다.

---

## 4. 예제

```python
import numpy as np
import torch

characters = [char for char in "SEPabcdefghijklmnopqrstuvwxyz"]
char_to_index = {
    char: index for index, char in enumerate(characters)
}

encoder_text = "manPP"
decoder_text = "Swomen"
target_text = "womenE"

encoder = torch.tensor(
    np.eye(len(characters))[
        [char_to_index[char] for char in encoder_text]
    ],
    dtype=torch.float32,
)
decoder = torch.tensor(
    np.eye(len(characters))[
        [char_to_index[char] for char in decoder_text]
    ],
    dtype=torch.float32,
)
target = torch.tensor(
    [char_to_index[char] for char in target_text]
)

print(encoder.shape, decoder.shape, target.shape)
```

실행 결과:

```text
torch.Size([5, 29]) torch.Size([6, 29]) torch.Size([6])
```

Decoder 입력은 `S`로 시작하고 target은 같은 내용을 한 칸 앞당긴 뒤 `E`로 끝난다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 감성분류 | Seq2Seq 번역 |
| --- | --- | --- |
| 입력 | 문장 시퀀스 | 원문 시퀀스 |
| 출력 | 클래스 하나 | 번역 토큰 시퀀스 |
| 구조 | Many-to-One | Many-to-Many |
| 종료 | 클래스 출력으로 완료 | `<EOS>` 또는 최대 길이에서 종료 |

Teacher Forcing은 학습에서만 정답 토큰을 다음 입력으로 제공한다. 추론에서는 정답을 알 수 없으므로 모델이 생성한 토큰을 다시 입력한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| Encoder | 입력 시퀀스를 상태로 표현 |
| Decoder | 상태와 이전 토큰으로 다음 토큰 생성 |
| Teacher Forcing | 학습 중 이전 정답을 다음 입력으로 사용 |
| `<SOS>`·`<EOS>` | 출력 생성의 시작과 종료 표시 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `encoder(source)` | 입력 시퀀스 인코딩 |
| `target[:, 0:1]` | Decoder의 첫 `<SOS>` 입력 |
| `logits.argmax(...)` | 추론 시 다음 토큰 선택 |
| `CrossEntropyLoss(...)` | 출력 토큰 분류 손실 계산 |

### ⭐ 한 줄 정리

> **Seq2Seq는 Encoder가 만든 입력 표현을 Decoder가 받아 출력 시퀀스를 한 토큰씩 생성한다.**

### 🔖 복습할 내용

- [ ] Encoder와 Decoder의 역할 비교하기
- [ ] Decoder 입력과 target을 한 칸 이동해 구성하기
- [ ] Teacher Forcing 학습과 추론 구분하기
