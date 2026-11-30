---
source:
  - "[[02 정리노트/week14/day60_11.04]]"
---

# Fine-Tuning 데이터셋

## 1. 개념

Fine-Tuning 데이터셋은 사전학습 Model을 특정 Domain이나 작업에 맞게 추가 학습하기 위한 입력과 기준 출력의 모음이다. 데이터의 정확성, 다양성, 형식과 출처가 Model의 학습 결과에 직접 영향을 준다.

> **핵심:** 많은 데이터를 모으는 것보다 목표 작업에 맞는 정확한 질문·답변을 만들고 검증 데이터와 분리하는 것이 중요하다.

---

## 2. 쉽게 이해하기

Model에게 특정 업무의 문제와 모범 답안을 반복해서 보여 주는 교재와 같다.

```text
Domain 원본 수집
  ↓
Cleaning과 품질 검토
  ↓
질문·기준 답변 생성
  ↓
Prompt 형식으로 변환
  ↓
Train / Validation 분리
```

---

## 3. 사용 방법

```python
from datasets import load_dataset

dataset = load_dataset(
    "good593/nutrition-dataset",
    split="train",
)

dataset = dataset.train_test_split(test_size=0.1)
train_dataset = dataset["train"]
eval_dataset = dataset["test"]
```

- `user_input` → Model에 전달할 질문이나 Instruction
- `reference` → 학습할 기준 Response
- `source` → 원본 영상·문서를 추적할 정보
- Train Split → Weight Update에 사용
- Validation Split → 학습 중 일반화 상태 평가

---

## 4. 예제

```python
EOS_TOKEN = tokenizer.eos_token

alpaca_prompt = """Below is an instruction that describes a task. Write a response that appropriately completes the request.

### Instruction:
{}

### Response:
{}"""

def formatting_prompts_func(examples):
    texts = []
    for instruction, output in zip(
        examples["user_input"],
        examples["reference"],
    ):
        texts.append(
            alpaca_prompt.format(instruction, output)
            + EOS_TOKEN
        )
    return {"text": texts}

dataset = dataset.map(
    formatting_prompts_func,
    batched=True,
)
```

EOS Token을 추가해 각 학습 예제의 끝을 알려 준다. 실습 Dataset은 총 198개이며 178개 Train, 20개 Validation 예제로 분리했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 학습 데이터셋 | 평가 데이터셋 |
| --- | --- | --- |
| 목적 | Model Parameter 학습 | 학습되지 않은 데이터에서 성능 측정 |
| 기준 답변 | 학습 신호로 사용 | 정답 비교에만 사용 |
| Model 노출 | 학습 중 노출 | 최종 평가 전 노출하지 않음 |

합성 질문·답변은 빠르게 만들 수 있지만 사실 오류, 중복과 부자연스러운 질문이 있을 수 있으므로 사람이 검토한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- 원본의 품질과 Domain 적합성을 먼저 확인한다.
- LLM Cleaning 결과가 원문의 의미를 바꾸지 않았는지 검증한다.
- 질문·답변 형식을 Model Prompt Template에 맞춘다.
- Train·Validation·Test 데이터의 역할을 분리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `load_dataset(...)` | Hugging Face Dataset Load |
| `dataset.map(...)` | Prompt 형식 변환 적용 |
| `train_test_split(...)` | Train과 Validation 분리 |
| `tokenizer.eos_token` | 학습 예제의 종료 표시 |

### ⭐ 한 줄 정리

> **Fine-Tuning 데이터셋은 목표 작업에 맞는 질문과 기준 답변을 검증하고 학습·평가 목적에 따라 분리한 데이터다.**

### 🔖 복습할 내용

- [ ] 데이터 수집 후 Cleaning 항목 정리하기
- [ ] Instruction·Response 형식 만들기
- [ ] Train·Validation·Test 역할 비교하기
