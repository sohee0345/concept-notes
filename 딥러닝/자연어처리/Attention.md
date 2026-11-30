---
source:
  - "[[02 정리노트/week10/day42_10.08]]"
---

# Attention

## 1. 개념

Attention은 Decoder가 출력 토큰을 생성하는 각 시점마다 Encoder의 어느 위치를 얼마나 참고할지 계산하는 방법이다. 입력 전체를 마지막 상태 하나에만 압축하는 정보 병목을 완화한다.

> **핵심:** Attention은 입력 위치별 가중치를 계산하고 Encoder 출력의 가중합으로 현재 출력에 필요한 컨텍스트를 만든다.

---

## 2. 쉽게 이해하기

번역문을 한 단어씩 쓸 때 원문의 모든 단어를 똑같이 보는 것이 아니라, 현재 번역할 단어와 관련된 부분에 더 집중하는 것과 같다.

```text
Decoder 현재 상태
  ↓ Encoder 각 위치와 관련성 비교
Attention 가중치
  ↓ Encoder 출력의 가중합
현재 출력용 컨텍스트
```

---

## 3. 사용 방법

```python
scores = torch.bmm(
    encoder_outputs,
    decoder_hidden.unsqueeze(2),
).squeeze(2)

scores = scores.masked_fill(~source_mask, float("-inf"))
weights = torch.softmax(scores, dim=1)

context = torch.bmm(
    weights.unsqueeze(1),
    encoder_outputs,
).squeeze(1)
```

- `scores` → Decoder 상태와 입력 위치별 관련성 점수다.
- `source_mask` → `<PAD>` 위치를 Attention 대상에서 제외한다.
- `weights` → 입력 길이 방향의 합이 1인 Attention 가중치다.
- `context` → Encoder 출력의 가중합이다.

---

## 4. 예제

```python
import torch

encoder_outputs = torch.tensor([
    [[1.0, 0.0], [0.0, 1.0], [1.0, 1.0]]
])
decoder_hidden = torch.tensor([[1.0, 0.0]])
source_mask = torch.tensor([[True, True, False]])

scores = torch.bmm(
    encoder_outputs,
    decoder_hidden.unsqueeze(2),
).squeeze(2)
scores = scores.masked_fill(~source_mask, float("-inf"))
weights = torch.softmax(scores, dim=1)
context = torch.bmm(
    weights.unsqueeze(1),
    encoder_outputs,
).squeeze(1)

print(weights)
print(context)
```

실행 결과:

```text
tensor([[0.7311, 0.2689, 0.0000]])
tensor([[0.7311, 0.2689]])
```

세 번째 위치는 마스킹되어 가중치가 0이 되고, 나머지 두 Encoder 출력만 컨텍스트 계산에 사용된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 기본 Seq2Seq | Attention 적용 Seq2Seq |
| --- | --- | --- |
| 입력 정보 | 마지막 요약 상태 중심 | 모든 Encoder 시점 출력 |
| 컨텍스트 | 출력 전체에서 고정 | 출력 시점마다 재계산 |
| 위치별 비중 | 명시적으로 계산하지 않음 | Softmax 가중치 계산 |
| 긴 입력 | 정보 병목이 커지기 쉬움 | 필요한 위치를 직접 참고 가능 |

내적 Attention과 코사인 유사도는 모두 벡터를 비교하지만 계산이 다르다. 내적은 벡터 크기의 영향을 포함하고, 코사인 유사도는 크기로 정규화해 방향을 비교한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| 관련성 점수 | Decoder 상태와 입력 위치의 연관 정도 |
| Attention 가중치 | Softmax로 변환한 위치별 비중 |
| 컨텍스트 벡터 | Encoder 출력의 가중합 |
| Attention 마스크 | PAD 위치를 계산에서 제외하는 표시 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `torch.bmm(...)` | 배치별 내적과 가중합 계산 |
| `masked_fill(...)` | PAD 위치 점수 제거 |
| `softmax(scores, dim=1)` | 위치별 가중치 계산 |
| `torch.cat(...)` | Decoder 표현과 컨텍스트 결합 |

### ⭐ 한 줄 정리

> **Attention은 출력 시점마다 입력 위치별 중요도를 계산해 필요한 Encoder 정보를 가중합한다.**

### 🔖 복습할 내용

- [ ] 관련성 점수부터 컨텍스트까지 계산 순서 설명하기
- [ ] PAD 마스크가 필요한 이유 설명하기
- [ ] 기본 Seq2Seq와 Attention 모델 비교하기
