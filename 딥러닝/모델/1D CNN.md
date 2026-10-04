---
source:
  - "[[02 정리노트/week09/day38_10.01]]"
---

# 1D CNN

## 1. 개념

1D CNN은 하나의 순서 축을 따라 커널을 이동시키며 가까이 있는 값들의 지역 패턴을 추출하는 합성곱 신경망이다. 텍스트에서는 연속된 토큰 임베딩의 조합을 학습하는 데 사용할 수 있다.

> **핵심:** 텍스트 1D CNN은 시퀀스 방향으로 합성곱하여 인접한 토큰의 패턴을 특징으로 만든다.

---

## 2. 쉽게 이해하기

문장을 일정한 크기의 창으로 조금씩 훑으며 자주 함께 등장하는 표현의 패턴을 찾는 것과 같다.

```text
토큰 임베딩
  ↓ 채널과 길이 축 정렬
Conv1d → ReLU → Pooling
  ↓
고정 크기 특징 → Linear → 예측 logit
```

---

## 3. 사용 방법

```python
conv = nn.Conv1d(
    in_channels=embedding_dim,
    out_channels=embedding_dim * 2,
    kernel_size=3,
)

conv_input = embedded.permute(0, 2, 1)
features = conv(conv_input)
```

- `in_channels` → 입력 임베딩 차원이다.
- `out_channels` → 만들 특징 채널 수다.
- `kernel_size` → 한 번에 살펴볼 연속 위치 수다.
- `permute(0, 2, 1)` → `(B, L, E)`를 `(B, E, L)`로 바꾼다.

---

## 4. 예제

```python
import torch
from torch import nn

model = nn.Sequential(
    nn.Conv1d(128, 256, kernel_size=3),
    nn.ReLU(),
    nn.MaxPool1d(2),
    nn.Conv1d(256, 512, kernel_size=3),
    nn.ReLU(),
    nn.AdaptiveAvgPool1d(1),
)

embedded = torch.randn(256, 576, 128)
output = model(embedded.permute(0, 2, 1))
print(output.shape)
```

실행 결과:

```text
torch.Size([256, 512, 1])
```

실습에서 확인한 것처럼 전역 풀링을 거치면 시퀀스 길이 축이 1이 된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 1D CNN | 2D CNN |
| --- | --- | --- |
| 이동 축 | 한 개의 길이 축 | 높이와 너비 두 축 |
| 대표 입력 | 시계열, 토큰 시퀀스 | 이미지 |
| PyTorch 계층 | `Conv1d` | `Conv2d` |

---

## 🟦 핵심 정리

### 💡 주요 개념

1D CNN은 시퀀스의 지역 패턴을 합성곱으로 추출하고 풀링으로 길이 축을 줄여 분류에 사용할 고정 크기 특징을 만든다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `nn.Conv1d(...)` | 1차원 합성곱 수행 |
| `permute(0, 2, 1)` | 채널과 길이 축 교환 |
| `nn.MaxPool1d(2)` | 길이 축 축소 |
| `nn.AdaptiveAvgPool1d(1)` | 길이 축을 1로 변환 |

### ⭐ 한 줄 정리

> **1D CNN은 시퀀스를 따라 커널을 이동시키며 인접한 토큰의 지역 패턴을 학습한다.**

### 🔖 복습할 내용

- [ ] `Conv1d` 입력의 세 축 설명하기
- [ ] 임베딩 출력에 `permute()`가 필요한 이유 설명하기
- [ ] Max Pooling과 Adaptive Average Pooling의 역할 구분하기
