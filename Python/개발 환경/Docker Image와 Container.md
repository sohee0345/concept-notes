---
source:
  - "[[02 정리노트/week14/day59_11.03]]"
---

# Docker Image와 Container

## 1. 개념

Docker Image는 Application 실행에 필요한 OS 환경, Library와 설정을 포함한 읽기 중심 Template이고, Container는 Image를 기반으로 실제 실행되는 Instance이다. Dockerfile은 Image를 만드는 과정을 명령으로 정의한다.

> **핵심:** Dockerfile로 Image를 만들고, 하나의 Image에서 필요한 만큼 Container를 실행한다.

---

## 2. 쉽게 이해하기

Dockerfile은 설계도, Image는 설계도로 만든 제품의 원형, Container는 그 원형을 실제로 실행한 개별 작업 공간과 비슷하다.

```text
Dockerfile
  ↓ docker build
Docker Image
  ↓ docker run
Docker Container
```

---

## 3. 사용 방법

```dockerfile
FROM python:3.11-slim-bookworm

ENV UV_PROJECT_ENVIRONMENT=/opt/venv \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /workspace

COPY --from=ghcr.io/astral-sh/uv:0.9.5 \
    /uv /uvx /usr/local/bin/

RUN uv venv /opt/venv --python /usr/local/bin/python3.11

COPY requirements.txt /workspace/requirements.txt

RUN --mount=type=cache,target=/root/.cache/uv \
    uv pip install \
    --python /opt/venv/bin/python \
    -r /workspace/requirements.txt

EXPOSE 8080

CMD ["bash", "-c", "code-server /workspace --bind-addr 0.0.0.0:8080 --auth none"]
```

- `FROM` → 기반이 되는 Base Image
- `WORKDIR` → Container 내부 작업 디렉터리
- `COPY` → Build Context의 파일을 Image에 복사
- `RUN` → Build 단계에서 명령 실행
- `EXPOSE` → Service가 사용할 Port 문서화
- `CMD` → Container의 기본 실행 명령

---

## 4. 예제

```powershell
docker run -d `
  --name ai-lecture `
  -p 127.0.0.1:8080:8080 `
  --restart unless-stopped `
  sohee0345/runpod-template:latest
```

실행 결과로 `ai-lecture` Container가 Background에서 시작되고, 로컬 Computer의 `127.0.0.1:8080` 요청이 Container의 8080 Port로 전달된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Dockerfile | Docker Image | Docker Container |
| --- | --- | --- | --- |
| 의미 | Image Build 명령 | 재사용 가능한 실행 환경 | 실행 중인 Instance |
| 생성 | 직접 작성 | `docker build` | `docker run` |
| 상태 | Text File | 저장·배포 가능 | 실행·중지·삭제 가능 |
| 개수 | 여러 Image의 기반 가능 | 여러 Container 생성 가능 | 각자 Process와 상태 보유 |

RunPod Template은 Docker Image 자체가 아니라 RunPod에서 Image, Storage와 Port를 어떤 설정으로 실행할지 저장한 배포 설정이다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Dockerfile 명령은 Image Layer를 만든다.
- Image는 실행 환경이고 Container는 실행 Instance다.
- Registry에 Image를 Push하면 다른 환경에서 Pull해 재사용할 수 있다.
- Container Port와 Host Port는 별도로 연결한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `FROM` | Base Image 지정 |
| `RUN` | Build 중 명령 실행 |
| `COPY` | 파일을 Image로 복사 |
| `CMD` | 기본 실행 명령 지정 |
| `docker run -d` | Background Container 실행 |
| `-p host:container` | Host와 Container Port 연결 |

### ⭐ 한 줄 정리

> **Dockerfile로 Image를 만들고 Image를 실행한 각 Instance가 Container이다.**

### 🔖 복습할 내용

- [ ] Dockerfile·Image·Container 비교하기
- [ ] Image Layer와 Build Cache 설명하기
- [ ] Host Port와 Container Port 구분하기
