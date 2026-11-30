---
source:
  - "[[02 정리노트/week11/day45_10.14]]"
---

# Ollama

## 1. 개념

Ollama는 공개 가중치 언어 모델을 로컬 컴퓨터에 내려받고 실행·관리하는 도구다. Ollama 자체가 언어 모델은 아니며, 사용할 모델을 별도로 설치하고 선택해야 한다.

> **핵심:** 로컬 모델의 실행 가능 여부는 모델 크기와 컴퓨터의 RAM·GPU 메모리 등 계산 자원에 영향을 받는다.

---

## 2. 쉽게 이해하기

Ollama를 모델을 보관하고 실행하는 관리 프로그램, Gemma나 Qwen을 실제로 답변을 만드는 모델이라고 생각할 수 있다.

```text
Ollama 설치·실행
  ↓
모델 다운로드
  ↓
로컬 서버에서 모델 호출
```

---

## 3. 사용 방법

```bash
ollama --version
ollama list
ollama pull 모델명
ollama run 모델명
```

- `ollama --version` → 설치된 버전을 확인한다.
- `ollama list` → 내려받은 모델을 확인한다.
- `ollama pull` / `ollama run` → 모델을 내려받고 실행한다.

---

## 4. 예제

```python
import os
from ollama import Client

host = os.getenv("OLLAMA_HOST", "http://localhost:11434")
model = os.getenv("OLLAMA_MODEL", "gemma4:e2b")
client = Client(host=host)

response = client.chat(
    model=model,
    messages=[{"role": "user", "content": "Python 변수를 설명해줘."}],
)
print(response.message.content)
```

`OLLAMA_HOST`와 `OLLAMA_MODEL`을 환경 변수로 두면 실행 환경과 모델을 코드에서 분리해 관리할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Ollama | 언어 모델 |
| --- | --- | --- |
| 의미 | 모델 실행·관리 도구 | 입력을 바탕으로 출력을 생성하는 모델 |
| 예시 | Ollama | Gemma, Qwen |
| 역할 | 다운로드, 서버 실행, 호출 인터페이스 | 실제 추론과 텍스트 생성 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Ollama는 로컬에서 모델을 실행할 수 있게 하지만, 필요한 자원과 지원 기능은 선택한 모델마다 다르다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `ollama list` | 설치된 모델 목록 확인 |
| `Client(host=...)` | Ollama 클라이언트 생성 |
| `client.chat(...)` | 메시지 기반 모델 호출 |

### ⭐ 한 줄 정리

> **Ollama는 언어 모델 자체가 아니라 로컬 모델을 내려받고 실행·관리하는 도구다.**

### 🔖 복습할 내용

- [ ] Ollama와 모델의 차이 설명하기
- [ ] 로컬 모델 실행 전 자원 확인하기
- [ ] 서버 주소와 모델명을 환경 변수로 관리하기

