---
source:
  - "[[02 정리노트/week16/day68_11.16]]"
---

# Docker 명령어

## 1. 개념

Docker 명령어는 Image를 검색·다운로드·삭제하고, Container를 생성·실행·중지·접속·삭제하는 작업을 Docker Client에서 요청하는 명령이다.

> **핵심:** Image 작업과 Container 작업을 구분하고, `docker run`이 새 Container를 생성한다는 점을 기억한다.

---

## 2. 쉽게 이해하기

Image는 실행 환경의 원본이고 Container는 그 원본으로 만든 실행 Instance다. 따라서 Image 목록과 Container 목록, Image 삭제와 Container 삭제에 서로 다른 명령을 사용한다.

```text
docker pull
  ↓
Local Image
  ↓ docker run
Container 생성·시작
  ↓ docker stop
Container 중지
  ↓ docker start
기존 Container 재시작
```

---

## 3. 사용 방법

| 명령 | 역할 |
| --- | --- |
| `docker search NAME` | Docker Hub에서 Image 검색 |
| `docker pull NAME:TAG` | Image 다운로드 |
| `docker image ls` | Local Image 목록 확인 |
| `docker run IMAGE` | 새 Container 생성 후 시작 |
| `docker ps` | 실행 중인 Container 확인 |
| `docker ps -a` | 모든 Container 확인 |
| `docker stop NAME` | Container 중지 |
| `docker start NAME` | 기존 Container 시작 |
| `docker exec NAME CMD` | 실행 중인 Container에서 추가 명령 실행 |
| `docker rm NAME` | Container 삭제 |
| `docker rmi IMAGE` | Image 삭제 |

---

## 4. 예제

```powershell
docker search nginx
docker pull nginx

docker run --name web -d -p 80:80 nginx
docker ps

docker stop web
docker ps -a

docker rm web
docker rmi nginx
```

이 흐름은 Nginx Image를 내려받아 `web` Container를 Background에서 실행하고, 중지한 뒤 Container와 Image를 순서대로 삭제한다. Image를 사용하는 Container가 남아 있으면 Image 삭제가 제한될 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `docker run` | `docker start` |
| --- | --- | --- |
| 대상 | Image | 중지된 기존 Container |
| 동작 | 새 Container 생성 후 시작 | 기존 Container 다시 시작 |
| 옵션 | 이름, Port, Volume 등을 생성 시 설정 | 기존 설정을 그대로 사용 |

| 구분 | `docker rm` | `docker rmi` |
| --- | --- | --- |
| 삭제 대상 | Container | Image |

---

## 🟦 핵심 정리

### 💡 주요 개념

Docker Resource를 관리할 때 Image와 Container를 구분한다. 실행 상태는 `docker ps`, 생성된 전체 Container는 `docker ps -a`로 확인한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `docker run` | Container 생성·시작 |
| `docker start` | 기존 Container 시작 |
| `docker stop` | Container 중지 |
| `docker rm` | Container 삭제 |
| `docker rmi` | Image 삭제 |

### ⭐ 한 줄 정리

> **Docker 명령어는 Image의 배포 수명과 Container의 실행 수명을 구분하여 관리한다.**

### 🔖 복습할 내용

- [ ] `docker run`과 `docker start` 비교하기
- [ ] `docker ps`와 `docker ps -a` 비교하기
- [ ] Container와 Image 삭제 순서 설명하기

