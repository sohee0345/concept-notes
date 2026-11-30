---
source:
  - "[[02 정리노트/week14/day61_11.05]]"
---

# YAML 설정 파일

## 1. 개념

YAML은 들여쓰기와 Key-Value 구조로 설정 정보를 표현하는 Text 형식이다. 코드와 설정을 분리하여 실행 조건을 저장하고 재사용할 때 활용한다.

> **핵심:** 들여쓰기가 데이터의 계층을 나타내므로 공백 구조와 자료형을 정확히 유지한다.

---

## 2. 쉽게 이해하기

프로그램을 수정하지 않고 Model, Dataset과 학습 Parameter를 바꾸기 위한 설정표와 같다.

```text
YAML에 실험 설정 저장
  ↓
프로그램·GUI에서 Load
  ↓
동일 조건으로 실행
  ↓
설정 파일별 실험 비교
```

---

## 3. 사용 방법

```yaml
top.model_path: Qwen/Qwen2.5-3B
top.finetuning_type: lora

train.dataset:
  - illnesses_dataset

train.learning_rate: "5e-5"
train.num_train_epochs: "3.0"
train.batch_size: 2
train.use_dora: true
```

- `key: value` → 하나의 설정 항목
- `- item` → List 항목
- 들여쓰기 → 계층 구조 표현
- `#` → Comment
- Quote → 문자열로 보존해야 하는 값 표시

Tab 대신 Space를 사용하고 같은 계층의 들여쓰기 폭을 맞춘다.

---

## 4. 예제

```yaml
train.training_stage: Supervised Fine-Tuning
train.dataset_dir: data
train.dataset:
  - illnesses_dataset

train.logging_steps: 10
train.save_steps: 100

train.output_dir: train_illnesses_dora
```

Dataset, 평가·저장 주기와 Output Directory를 설정 파일에 함께 기록하면 어떤 조건과 경로로 실험했는지 다시 확인하기 쉽다.

---

## 5. 헷갈리는 개념 비교

| 구분 | YAML | JSON |
| --- | --- | --- |
| 계층 표현 | 들여쓰기 | 중괄호·대괄호 |
| Comment | 지원 | 표준 JSON은 지원하지 않음 |
| 가독성 | 설정 파일에 편리 | 기계 간 데이터 교환에 널리 사용 |
| 주의 | 공백과 자동 자료형 해석 | 쉼표·Quote 문법 |

문자열처럼 보존해야 하는 숫자나 지수 표기 값은 Quote를 사용한다. Parser에 따라 Boolean·날짜처럼 자동 변환되는 값도 확인한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- 들여쓰기와 List 표시로 계층 구조를 만든다.
- 설정을 코드에서 분리하면 실험을 반복하기 쉽다.
- 실제 실행 설정과 저장된 YAML이 같은지 확인한다.
- Secret은 YAML에 직접 저장하지 않고 환경변수로 분리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `key: value` | 설정 항목 정의 |
| `- item` | List 항목 정의 |
| `# comment` | 설명 Comment 작성 |
| `train.output_dir` | 학습 결과 저장 위치 지정 |

### ⭐ 한 줄 정리

> **YAML은 계층적인 실행 설정을 코드와 분리해 저장하고 재사용하는 Text 형식이다.**

### 🔖 복습할 내용

- [ ] YAML의 들여쓰기 규칙 설명하기
- [ ] List와 Key-Value 구조 작성하기
- [ ] 실험 재현에 함께 기록할 정보 정리하기
