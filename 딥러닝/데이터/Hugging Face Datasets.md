---
source:
  - "[[02 정리노트/week11/day43_10.12]]"
---

# Hugging Face Datasets

## 1. 개념

Hugging Face Datasets는 공개 데이터셋과 로컬 파일을 불러오고 조회·변환·분할하는 라이브러리다. `Dataset`은 하나의 데이터 분할이고 `DatasetDict`는 여러 분할을 이름으로 묶은 구조다.

> **핵심:** 데이터를 불러온 뒤 분할 이름, 열 구조, 행 수와 label 의미를 확인하고 학습·평가 데이터로 나눈다.

---

## 2. 쉽게 이해하기

Dataset은 표 한 장이고 DatasetDict는 `train`, `test` 같은 이름표를 붙인 여러 표를 담는 파일함과 같다.

```text
DatasetDict
  ├─ train → Dataset
  └─ test  → Dataset
```

---

## 3. 사용 방법

```python
from datasets import load_dataset

dataset = load_dataset("good593/nutrition-dataset")
train_dataset = dataset["train"]

sample = train_dataset[0]
shuffled = train_dataset.shuffle(seed=42)
filtered = train_dataset.filter(
    lambda row: row["query_style"] == "MISSPELLED"
)
```

- 인덱싱 → 한 행 조회
- 슬라이싱 → 여러 행 조회
- `shuffle()` → 행 순서 변경
- `filter()` → 조건에 맞는 행 선택

---

## 4. 예제

```python
from datasets import Dataset

dataset = Dataset.from_dict({
    "text": ["재미있다", "지루하다"],
    "label": [1, 0],
})

splits = dataset.train_test_split(
    test_size=0.5,
    seed=42,
)

print(splits)
```

실습에서는 198개 샘플을 `test_size=0.2`, `seed=42`로 분리해 학습 158개와 평가 40개를 만들었다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `shuffle()` | `filter()` |
| --- | --- | --- |
| 목적 | 데이터 순서 변경 | 사용할 행 선택 |
| 행 수 | 유지 | 줄어들 수 있음 |
| 조건 | random seed | 행별 조건 함수 |

PyTorch의 사용자 정의 Dataset은 모델 학습 시 샘플을 반환하는 인터페이스에 초점을 두고, Hugging Face Dataset은 데이터 로드·변환·공유 기능까지 제공한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| `Dataset` | 하나의 데이터 분할 |
| `DatasetDict` | 여러 분할의 이름별 묶음 |
| seed | 무작위 처리 결과를 재현하기 위한 출발값 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `load_dataset(...)` | 데이터셋 로드 |
| `dataset[index]` | 샘플 조회 |
| `shuffle(seed=...)` | 순서 섞기 |
| `filter(function)` | 조건별 행 추출 |
| `train_test_split(...)` | 학습·평가 분리 |

### ⭐ 한 줄 정리

> **Hugging Face Datasets는 데이터의 분할·열·행을 관리하고 학습용 형태로 가공하는 라이브러리다.**

### 🔖 복습할 내용

- [ ] Dataset과 DatasetDict 구분하기
- [ ] 인덱싱과 슬라이싱 결과 비교하기
- [ ] 같은 seed로 분할을 재현하기
