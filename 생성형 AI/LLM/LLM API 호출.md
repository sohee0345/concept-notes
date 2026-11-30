---
source:
  - "[[02 정리노트/week11/day44_10.13]]"
---

# LLM API 호출

## 1. 개념

LLM API 호출은 프로그램에서 모델·입력·생성 설정을 요청으로 보내고 제공자 서버에서 생성된 응답을 받는 과정이다. 제공자별 SDK와 응답 구조는 달라도 요청 구성, 전송, 텍스트 추출과 오류 처리라는 흐름은 비슷하다.

> **핵심:** API 요청은 추론이며 비밀 키, 모델별 파라미터, 응답 구조와 토큰 사용량을 함께 관리한다.

---

## 2. 쉽게 이해하기

프로그램이 주문서를 만들어 모델 서버에 보내고, 서버가 답변과 영수증에 해당하는 사용량 정보를 돌려주는 과정과 같다.

```text
키·모델·입력 설정
  ↓ API 요청
모델 서버 추론
  ↓
텍스트·상태·사용량 응답
```

---

## 3. 사용 방법

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv()
api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise RuntimeError("OPENAI_API_KEY를 설정하세요.")

client = OpenAI(api_key=api_key)
```

- 키와 모델명은 환경 변수로 분리한다.
- 필수 키가 없으면 요청 전에 중단한다.
- 응답에서 텍스트와 실제 토큰 사용량을 확인한다.

---

## 4. 예제

```python
response = client.responses.create(
    model=os.getenv("OPENAI_MODEL"),
    instructions="초보자에게 쉽게 설명하세요.",
    input="Python의 변수를 한 문장으로 설명해줘.",
    max_output_tokens=180,
)

print(response.output_text)
print(response.usage.input_tokens)
print(response.usage.output_tokens)
```

실습 출력:

```text
변수는 값을 저장해 두었다가 이름으로 불러와 사용할 수 있는 공간입니다.
```

---

## 5. 헷갈리는 개념 비교

| 구분 | 호출 전 토큰 추정 | 응답 usage |
| --- | --- | --- |
| 기준 | 사용자 입력을 tokenizer로 계산 | API가 실제 처리한 토큰 |
| 포함 범위 | 입력 일부 | 지시문·메시지 형식·출력 등 실제 사용량 |
| 용도 | 길이 사전 점검 | 비용과 사용량 확정 |

모델별로 지원하는 설정이 다르므로 다른 모델에서 성공한 파라미터가 그대로 동작한다고 가정하지 않는다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| API 키 | 요청 인증과 프로젝트 권한을 연결하는 비밀 값 |
| 응답 객체 | 텍스트·상태·모델·사용량을 담은 결과 |
| 후처리 | 필요한 출력 추출과 서비스 형식 변환 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `os.getenv(...)` | 환경 변수 읽기 |
| `client.responses.create(...)` | OpenAI 모델 호출 |
| `response.output_text` | 답변 텍스트 추출 |
| `response.usage` | 실제 토큰 사용량 확인 |

### ⭐ 한 줄 정리

> **LLM API 호출은 안전하게 인증하고 모델에 입력을 보내 응답과 실제 사용량을 처리하는 추론 과정이다.**

### 🔖 복습할 내용

- [ ] API 키를 코드와 분리하기
- [ ] 응답에서 텍스트와 사용량 추출하기
- [ ] 인증·한도·잘못된 요청 오류 구분하기
