---
source:
  - "[[02 정리노트/week16/day68_11.16]]"
---

# Docker 볼륨

## 1. 개념

Docker 볼륨과 Bind Mount는 Container의 실행 환경과 데이터를 분리하기 위해 외부 저장 공간을 Container 경로에 연결하는 방법이다.

> **핵심:** 지속해야 하는 데이터는 Container의 쓰기 Layer에만 두지 않고 외부 저장 공간에 연결한다.

---

## 2. 쉽게 이해하기

Container를 교체 가능한 작업실이라고 보면, 중요한 데이터는 작업실 안에만 두지 않고 외부 창고에 보관해야 한다. 새 Container를 만들어도 같은 저장 공간을 다시 연결할 수 있다.

```text
Container A ─┐
             ├─ Host Directory 또는 Docker Volume
Container B ─┘
```

---

## 3. 사용 방법

```text
docker run -v HOST_PATH:CONTAINER_PATH IMAGE
```

- `HOST_PATH` → Host에서 데이터를 보관하거나 공유할 경로
- `CONTAINER_PATH` → 애플리케이션이 Container 안에서 사용하는 경로
- `:ro` → Container에서는 읽기만 허용
- Database처럼 지속 데이터가 있는 경로를 Mount하면 Container 삭제와 데이터 수명을 분리할 수 있다.

---

## 4. 예제

MySQL 데이터 보존 실습에서는 다음과 같이 Host Directory를 MySQL 데이터 경로에 연결했다.

```bash
docker run -d --name db \
  -v /Users/gyoungwon-cho/dev/docker/test/database:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=pass \
  mysql:latest
```

Container를 삭제해도 `/Users/gyoungwon-cho/dev/docker/test/database`에 저장된 데이터는 Host에 남는다. 경로는 실행하는 OS와 작업 환경에 맞게 바꿔야 한다.

Read-only 웹 데이터 실습에서는 다음과 같이 `ro`를 사용했다.

```bash
docker run -d --name web -p 80:80 \
  -v /Users/gyoungwon-cho/dev/docker/test/webdata:/usr/share/nginx/html:ro \
  nginx:1.14
```

Host에서 변경한 HTML은 Container에 보이지만 Container 내부에서는 해당 Mount의 파일을 수정할 수 없다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Container 쓰기 Layer | 외부 Mount |
| --- | --- | --- |
| 수명 | Container 삭제 시 함께 사라질 수 있음 | Container와 별도로 유지 가능 |
| 용도 | 임시 실행 상태 | Database, 사용자 파일, 공유 Source |
| 재사용 | 다른 Container가 바로 사용하기 어려움 | 새 Container에 다시 연결 가능 |

| 구분 | 읽기·쓰기 Mount | Read-only Mount |
| --- | --- | --- |
| 표기 | 기본값 | 경로 뒤에 `:ro` |
| Container 수정 | 가능 | 불가능 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Docker Storage를 설계할 때 Container의 임시 상태와 지속 데이터를 구분한다. Mount는 데이터 보존뿐 아니라 Host와 Container 사이의 파일 공유에도 사용한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `-v host:container` | Host와 Container 경로 연결 |
| `-v host:container:ro` | 읽기 전용으로 경로 연결 |
| `-e KEY=VALUE` | Container 환경변수 전달 |

### ⭐ 한 줄 정리

> **Docker 볼륨은 지속 데이터를 Container의 생성·삭제 수명과 분리한다.**

### 🔖 복습할 내용

- [ ] Container 내부 데이터가 사라질 수 있는 시점 설명하기
- [ ] Host Path와 Container Path 구분하기
- [ ] Read-only Mount가 필요한 상황 설명하기
