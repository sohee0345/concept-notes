---
source:
  - "[[02 정리노트/week14/day62_11.06]]"
---

# VLM

## 1. 개념

VLM(Vision-Language Model)은 이미지와 텍스트를 함께 이해하여 이미지 설명, 시각 질의응답, 문서·차트 분석 등을 수행하는 모델이다. 이미지 생성 모델과 달리 주어진 이미지의 의미를 읽고 언어로 답하는 데 초점을 둔다.

> **핵심:** VLM은 Image Encoder가 추출한 시각적 특징을 언어 정보와 연결하여 답변을 생성한다.

---

## 2. 쉽게 이해하기

VLM은 이미지 내용을 언어 모델이 이해할 수 있는 형태로 번역해 주는 통로가 있는 LLM이라고 생각할 수 있다.

```text
이미지 → Image Encoder → 시각 특징 ─┐
                                     ├→ 언어 모델 → 텍스트 응답
질문   → Tokenizer / Embedding ──────┘
```

같은 상품 사진이라도 “색상은?”, “어떤 무늬야?”, “쇼핑몰용 설명을 써 줘”처럼 질문이 달라지면 모델이 선택하고 표현하는 정보도 달라진다.

---

## 3. 사용 방법

```python
import ollama

response = ollama.chat(
    model="qwen3-vl:4b",
    messages=[{
        "role": "user",
        "content": "상품의 색상과 형태를 한 문장으로 설명해줘.",
        "images": ["data/product.png"],
    }],
    think=False,
    options={"num_predict": 2048},
)

print(response["message"]["content"])
```

- `model` → 이미지 입력을 지원하는 VLM 이름
- `content` → 이미지에 관해 수행할 작업을 설명하는 프롬프트
- `images` → 모델에 함께 전달할 이미지 경로 목록
- `think` → 추가 추론 과정 사용 여부

---

## 4. 예제

```python
from vlm_utils import ask_json

prompt = """
아래 JSON 스키마로만 답해.
{
  "category": "string",
  "color": "string",
  "pattern": "string",
  "size": "string"
}
"""

result = ask_json("data/product.png", prompt)
print(result)
```

실습에서는 상품 이미지에서 다음과 같이 Python Dictionary로 변환 가능한 결과를 얻었다.

```text
{'category': 'T-shirt', 'color': 'navy blue',
 'pattern': 'horizontal stripes', 'size': 'M'}
```

구조가 올바르더라도 이미지 내용까지 정확하다고 단정할 수 없으므로 필수 Key와 값의 타당성을 별도로 검사해야 한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | LLM | VLM |
| --- | --- | --- |
| 의미 | 언어 중심 모델 | 시각과 언어를 함께 처리하는 모델 |
| 특징 | 텍스트 Token을 중심으로 처리 | 이미지 특징과 텍스트 Token을 연결 |
| 사용 | 요약, 번역, 챗봇 | 이미지 설명, OCR, 문서·차트 분석 |

---

## 🟦 핵심 정리

### 💡 주요 개념

VLM은 Image Encoder로 시각 특징을 추출하고 이를 언어 모델이 처리할 수 있는 표현으로 연결한다. 모델 크기, 이미지 복잡도, Prompt, Thinking 설정에 따라 정확도와 속도가 달라진다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `ollama.chat(...)` | Ollama 모델 호출 |
| `messages[].images` | 이미지 입력 전달 |
| `think=False` | 추가 Thinking 비활성화 |

### ⭐ 한 줄 정리

> **VLM은 이미지의 시각 특징과 텍스트 지시를 결합하여 이미지에 관한 답을 생성한다.**

### 🔖 복습할 내용

- [ ] Image Encoder의 역할 설명하기
- [ ] LLM과 VLM의 입력과 활용 비교하기
- [ ] JSON 형식과 내용 정확도를 각각 검증하기

