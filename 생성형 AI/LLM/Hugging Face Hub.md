---
source:
  - "[[02 정리노트/week11/day43_10.12]]"
---

# Hugging Face Hub

## 1. 개념

Hugging Face Hub는 모델·데이터셋·Space를 저장소 단위로 공유하고 버전 관리하는 플랫폼이다. Python API로 검색, 다운로드, 저장소 생성, 파일 업로드를 수행할 수 있다.

> **핵심:** Hub 작업에서는 인증 토큰을 안전하게 관리하고 저장소 종류와 원격 변경 범위를 확인한다.

---

## 2. 쉽게 이해하기

모델과 데이터셋을 위한 원격 저장소 서비스다. 전체 저장소를 받거나 필요한 파일만 내려받고, 권한이 있으면 새 버전을 업로드할 수 있다.

```text
환경 변수의 인증 토큰
  ↓
검색·다운로드·업로드
  ↓
모델 또는 데이터셋 저장소 관리
```

---

## 3. 사용 방법

```python
from dotenv import load_dotenv
from huggingface_hub import login
import os

load_dotenv()
login(token=os.getenv("HF_TOKEN"))
```

- 토큰은 코드에 직접 작성하지 않는다.
- 저장소 ID는 `사용자 또는 조직/저장소명` 형식이다.
- 데이터셋 저장소 API에는 `repo_type="dataset"`을 지정한다.

---

## 4. 예제

```python
from huggingface_hub import hf_hub_download

path = hf_hub_download(
    repo_id="google/gemma-3-1b-it",
    filename="config.json",
    local_dir="./custom_models",
)

print(path)
```

실행 결과에서는 `config.json`을 로컬 폴더에 저장하고 해당 파일 경로를 반환했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `snapshot_download()` | `hf_hub_download()` |
| --- | --- | --- |
| 범위 | 저장소 snapshot 전체 | 지정한 파일 하나 |
| 사용 | 전체 모델이 필요할 때 | 설정 파일 등 일부만 필요할 때 |
| 반환 | snapshot 폴더 경로 | 파일 경로 |

`delete_repo()`는 다운로드와 달리 원격 데이터를 제거하는 파괴적 작업이다. 저장소 ID, 종류와 백업 여부를 확인한 후 실행한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| repository | 모델이나 데이터셋 파일의 버전 관리 단위 |
| snapshot | 특정 revision의 저장소 전체 상태 |
| token | 비공개 접근과 변경 권한에 사용하는 인증 정보 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `login(token=...)` | Hub 인증 |
| `snapshot_download(...)` | 전체 snapshot 다운로드 |
| `hf_hub_download(...)` | 단일 파일 다운로드 |
| `upload_file(...)` | 파일 업로드 |
| `push_to_hub(...)` | Dataset 등을 저장소에 업로드 |

### ⭐ 한 줄 정리

> **Hugging Face Hub는 모델과 데이터셋 저장소를 검색·다운로드·업로드하고 버전별로 관리한다.**

### 🔖 복습할 내용

- [ ] 인증 토큰을 환경 변수로 관리하는 이유 설명하기
- [ ] 모델 저장소와 데이터셋 저장소 구분하기
- [ ] 전체 snapshot과 단일 파일 다운로드 비교하기
