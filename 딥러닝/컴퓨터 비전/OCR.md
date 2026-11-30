---
source:
  - "[[02 정리노트/week14/day62_11.06]]"
---

# OCR

## 1. 개념

OCR(Optical Character Recognition, 광학 문자 인식)은 사진이나 스캔 문서에 포함된 글자를 인식하여 편집·검색 가능한 텍스트로 바꾸는 기술이다.

> **핵심:** OCR은 글자를 추출하는 기술이며, 추출한 문자의 의미 해석과 구조화는 별도의 처리 단계가 될 수 있다.

---

## 2. 쉽게 이해하기

영수증 사진은 사람에게는 문서지만 컴퓨터에는 픽셀 배열이다. OCR은 픽셀에서 글자 모양을 찾아 문자열로 바꾸고, LLM은 그 문자열에서 상호명·품목·총액 같은 의미를 정리할 수 있다.

```text
영수증 이미지
  ↓ OCR
원시 문자열
  ↓ LLM
필드별 JSON
```

VLM은 이 두 단계를 하나의 모델 호출로 처리하여 문자뿐 아니라 표의 배치와 시각적 문맥도 함께 참고할 수 있다.

---

## 3. 사용 방법

```python
import pytesseract

text = pytesseract.image_to_string(
    "data/receipt.png",
    lang="kor+eng",
)
print(text)
```

- `image_to_string(...)` → 이미지에서 문자열 추출
- `lang="kor+eng"` → 한국어와 영어 인식 언어 지정
- `tesseract_cmd` → Windows에서 실행 파일을 찾지 못할 때 경로 지정

---

## 4. 예제

```python
import json
import ollama
import pytesseract

receipt_text = pytesseract.image_to_string(
    "data/receipt.png",
    lang="kor+eng",
)

prompt = f"""아래 영수증 텍스트를 JSON으로만 정리해줘.
{{
  "store": "string",
  "date": "YYYY-MM-DD",
  "items": [{{"name": "string", "qty": "number", "price": "number"}}],
  "total": "number"
}}

영수증 텍스트:
{receipt_text}
"""

response = ollama.chat(
    model="gemma3:4b",
    messages=[{"role": "user", "content": prompt}],
    format="json",
)
result = json.loads(response["message"]["content"])
print(result)
```

실습에서는 OCR이 `500ml`이나 상품명을 잘못 읽었을 때 LLM도 그 오류를 그대로 구조화하는 사례가 있었다. 따라서 후처리 LLM은 OCR 원문에 없는 글자를 항상 복원할 수 있는 것이 아니며, 원본 이미지 대조와 필드 검증이 필요하다.

---

## 5. 헷갈리는 개념 비교

| 구분 | OCR + LLM | VLM |
| --- | --- | --- |
| 의미 | OCR 문자열을 LLM이 후처리 | 이미지와 질문을 모델이 직접 처리 |
| 특징 | 단계별 교체·검사가 쉽고 정형 문서에 효율적 | 배치와 시각 문맥을 함께 활용 가능 |
| 사용 | 반복 양식, 대량 문자 추출 | 복잡한 문서, 표·차트·이미지 질의 |

---

## 🟦 핵심 정리

### 💡 주요 개념

OCR 품질은 해상도, 글꼴, 배경, 기울기, 언어 모델에 영향을 받는다. CRNN은 CNN으로 글자 특징을 추출하고 RNN 계열로 순서를 처리하며, CTC를 사용하면 문자 위치 정렬 정보 없이 문자열을 학습할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `pytesseract.image_to_string(...)` | 이미지 문자 추출 |
| `lang="kor+eng"` | 인식 언어 지정 |
| `json.loads(...)` | LLM의 JSON 문자열 파싱 |

### ⭐ 한 줄 정리

> **OCR은 이미지의 글자를 텍스트로 바꾸며, 정확한 문서 자동화를 위해서는 추출 결과의 검증과 문맥 후처리가 필요하다.**

### 🔖 복습할 내용

- [ ] OCR과 VLM의 목적과 출력 비교하기
- [ ] OCR 오류가 후처리 LLM에 전달되는 과정 설명하기
- [ ] 정형 문서에서 OCR + LLM과 VLM의 속도·정확도 비교하기

