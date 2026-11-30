---
source:
  - "[[02 정리노트/week16/day68_11.16]]"
---

# Docker 포트 매핑

## 1. 개념

Docker 포트 매핑(Port Mapping)은 Host의 특정 Port로 들어온 연결을 Container 내부에서 애플리케이션이 사용하는 Port로 전달하는 설정이다.

> **핵심:** `-p Host Port:Container Port` 순서로 연결하며 두 Port는 서로 다른 Network 공간에 있다.

---

## 2. 쉽게 이해하기

Container 안의 웹 서버는 내부 Port에서 요청을 기다린다. Browser가 이 서버에 접근하려면 Host의 입구 역할을 하는 Port와 Container의 Port를 연결해야 한다.

```text
Browser
  ↓ localhost:8080
Host 8080
  ↓ Port Mapping
Container 80
  ↓
Nginx
```

---

## 3. 사용 방법

```text
docker run -p HOST_PORT:CONTAINER_PORT IMAGE
```

- `HOST_PORT` → 사용자나 다른 프로그램이 Host에서 접근할 Port
- `CONTAINER_PORT` → Container 내부 Service가 실제로 Listen하는 Port
- 한 Host의 같은 IP와 Port를 여러 Process가 동시에 사용할 수 없으므로 Host Port 충돌을 피해야 한다.

Dockerfile의 `EXPOSE`는 애플리케이션이 사용할 Container Port를 문서화한다. `EXPOSE`만으로 Host에 Port가 공개되지는 않는다.

---

## 4. 예제

```powershell
docker build -t hellojs:latest .

docker run --name hellojs-web -d -p 8080:8080 hellojs
```

실습의 Node.js Server는 Container 내부의 8080 Port에서 요청을 기다린다. `-p 8080:8080`은 Host의 `localhost:8080` 요청을 Container의 8080 Port로 전달한다.

다른 Container가 같은 내부 Port를 사용하더라도 Host Port가 서로 다르면 함께 연결할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Host Port | Container Port |
| --- | --- | --- |
| 위치 | Docker가 실행되는 Host | Container의 격리된 Network 공간 |
| 역할 | 외부 연결을 받는 입구 | 애플리케이션이 Listen하는 Port |
| 번호 | 다른 Container와 충돌하지 않아야 함 | Container마다 같은 번호 사용 가능 |

| 구분 | `EXPOSE` | `-p` |
| --- | --- | --- |
| 역할 | 사용할 Container Port 문서화 | Host와 Container Port 실제 연결 |
| 외부 접근 | 단독으로는 제공하지 않음 | 지정한 Host Port로 접근 가능 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Port Mapping은 Host와 Container의 Network 공간을 연결한다. 애플리케이션의 실제 Listen Port를 확인하고 Host에서 충돌하지 않는 Port를 선택해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `-p 8080:80` | Host 8080을 Container 80에 연결 |
| `EXPOSE 80` | Container Service Port 문서화 |

### ⭐ 한 줄 정리

> **Docker 포트 매핑은 Host의 접속 Port를 Container 내부 Service Port로 전달한다.**

### 🔖 복습할 내용

- [ ] `-p`의 Host·Container Port 순서 설명하기
- [ ] 여러 Container가 같은 내부 Port를 사용할 수 있는 이유 설명하기
- [ ] `EXPOSE`와 `-p`의 차이 비교하기
