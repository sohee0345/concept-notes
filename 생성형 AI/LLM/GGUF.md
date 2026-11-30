---
source:
  - "[[02 정리노트/week14/day61_11.05]]"
---

# GGUF

## 1. 개념

GGUF는 Model Weight, Tokenizer와 추론에 필요한 Metadata를 저장하는 File Format으로 llama.cpp와 Ollama 같은 Local LLM 추론 환경에서 사용한다.

> **핵심:** GGUF는 File Format이며 Quantization 여부와 정밀도는 별도로 선택한다.

---

## 2. 쉽게 이해하기

여러 Model 구성 요소를 Local 추론 프로그램이 읽기 쉬운 하나의 포장 형식으로 만드는 것과 같다.

```text
Fine-Tuned Model
  ↓ Base + Adapter Merge
Merged Model
  ↓ GGUF 변환
F16 GGUF
  ↓ 선택적 Quantization
4bit GGUF
  ↓
llama.cpp / Ollama 실행
```

---

## 3. 사용 방법

먼저 PEFT Adapter를 Base Model에 Merge한다. Merge된 Model을 llama.cpp 변환 도구로 GGUF 형식으로 바꾸고, 필요하면 목표 정밀도로 추가 Quantization한다. 생성된 GGUF를 Ollama Modelfile의 `FROM`에 지정하여 등록한다.

- F16 GGUF → 상대적으로 높은 정밀도와 큰 File
- 4bit GGUF → 작은 File과 낮은 Memory 요구량
- Quantization 방식 → Model 크기와 품질에 영향
- Metadata → Model 구조와 Tokenizer 정보를 추론 Engine에 전달

---

## 4. 예제

```text
Qwen2.5 3B Base Model
  + DoRA Adapter
  ↓ Merge
Fine-Tuned Merged Model
  ↓ GGUF 변환
F16 GGUF
  ↓ 4bit Quantization
Local Ollama Model
```

Quantized Model은 원본보다 Memory 사용량을 줄일 수 있지만 답변 품질이 달라질 수 있으므로 같은 평가 질문으로 비교한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | GGUF | Quantization | Ollama |
| --- | --- | --- | --- |
| 의미 | Model File Format | Weight 정밀도 축소 기술 | Model 실행·관리 도구 |
| 역할 | Weight·Metadata 저장 | File·Memory 크기 절감 | GGUF Model 등록과 추론 |
| 관계 | F16·Quantized 형식 모두 가능 | GGUF에 적용 가능 | GGUF를 Load해 실행 가능 |

GGUF라고 모두 4bit Model인 것은 아니다. File 이름과 Quantization Type을 확인한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- GGUF는 llama.cpp 생태계의 Model File Format이다.
- Adapter Model은 필요에 따라 Base Model과 Merge한다.
- Quantization은 정밀도와 Memory 사이의 Trade-off다.
- Ollama Modelfile로 Custom GGUF Model을 등록할 수 있다.

### ⭐ 한 줄 정리

> **GGUF는 Fine-Tuned LLM을 llama.cpp와 Ollama에서 실행하기 위한 Model File Format이며 Quantization은 별도 선택이다.**

### 🔖 복습할 내용

- [ ] GGUF와 Quantization 구분하기
- [ ] Adapter Merge부터 GGUF 변환까지 흐름 설명하기
- [ ] F16과 4bit Model 비교하기
