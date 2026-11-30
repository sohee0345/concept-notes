---
source:
  - "[[02 정리노트/week16/day69_11.17]]"
---

# Linux 파일 시스템

## 1. 개념

Linux File System은 `/`를 최상위로 하는 Tree 구조에서 파일과 Directory를 관리한다. Shell 명령은 현재 작업 Directory와 사용자의 권한을 기준으로 동작하므로 경로, 현재 위치와 계정을 함께 확인해야 한다.

> **핵심:** Linux에서 파일을 안전하게 관리하려면 `/`에서 시작하는 계층 구조와 현재 작업 Directory를 먼저 이해해야 한다.

---

## 2. 쉽게 이해하기

File System을 큰 건물에 비유하면 `/`는 건물 전체의 입구이고, `/home`, `/etc`, `/var`는 목적에 따라 나뉜 공간이다. 현재 작업 Directory는 지금 서 있는 위치이므로 같은 상대 경로라도 현재 위치에 따라 가리키는 대상이 달라진다.

```text
/
├── bin   기본 명령
├── etc   System 설정
├── home  일반 사용자 Home
├── root  root 계정 Home
├── tmp   임시 파일
├── usr   Program·Library·문서
└── var   Log 등 변경 데이터
```

`/`와 `/root`는 이름이 비슷하지만 역할이 다르다. `/`는 File System 전체의 최상위이고, `/root`는 관리자 계정인 root의 Home Directory다.

---

## 3. 사용 방법

### 경로 표현

| 표현 | 의미 |
| --- | --- |
| `.` | 현재 Directory |
| `..` | 상위 Directory |
| `/` | Root Directory |
| `~` | 현재 사용자의 Home Directory |

- **절대 경로** → `/`부터 시작하여 대상을 나타낸다.
- **상대 경로** → 현재 작업 Directory를 기준으로 대상을 나타낸다.

### 기본 명령

| 명령 | 역할 |
| --- | --- |
| `pwd` | 현재 작업 Directory 확인 |
| `ls -al` | 숨김 항목을 포함한 상세 목록 확인 |
| `cd PATH` | 작업 Directory 이동 |
| `mkdir -p PATH` | 필요한 상위 Directory까지 함께 생성 |
| `touch FILE` | 파일 생성 또는 시간 정보 갱신 |
| `cat FILE` | 파일 내용 출력 |
| `cp SOURCE DESTINATION` | 파일 복사 |
| `mv SOURCE DESTINATION` | 이동 또는 이름 변경 |
| `rm TARGET` | 파일 삭제 |
| `whoami` | 현재 사용자 계정 확인 |

---

## 4. 예제

```bash
pwd
mkdir -p tutorial/sample
cd tutorial/sample
touch test.txt
echo "Hello World" > test.txt
cat test.txt
mv test.txt message.txt
ls -al
whoami
```

이 예제는 현재 위치를 확인한 뒤 중간 Directory까지 생성하고, 파일을 만들어 내용을 기록한 다음 이름을 변경하여 목록을 확인하는 흐름이다. `>`는 대상 파일이 이미 있으면 기존 내용을 덮어쓰므로 경로와 파일명을 확인한 뒤 사용한다.

실제 출력 경로와 사용자 이름은 실행 환경에 따라 달라진다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `/` | `/root` |
| --- | --- | --- |
| 의미 | File System의 최상위 Directory | root 계정의 Home Directory |
| 범위 | 모든 파일과 Directory의 시작점 | 관리자 계정의 개인 작업 공간 |

| 구분 | 절대 경로 | 상대 경로 |
| --- | --- | --- |
| 시작 기준 | Root Directory `/` | 현재 작업 Directory |
| 예 | `/home/user/test.txt` | `../test.txt` |

| 구분 | `cp` | `mv` |
| --- | --- | --- |
| 동작 | 원본을 남기고 복사본 생성 | 대상을 이동하거나 이름 변경 |
| 원본 위치 | 유지 | 이동 후 더 이상 같은 위치에 없음 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Linux File System은 `/`에서 시작하는 Tree 구조다.
- 현재 작업 Directory는 상대 경로와 명령의 대상에 영향을 준다.
- root 계정과 Root Directory, `/root` Directory를 서로 구분한다.
- 파일 관리 전 현재 경로와 사용자 권한을 확인한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `pwd` | 현재 작업 Directory 확인 |
| `ls -al` | 숨김 항목을 포함한 상세 목록 확인 |
| `mkdir -p PATH` | 상위 Directory까지 함께 생성 |
| `mv SOURCE DESTINATION` | 이동 또는 이름 변경 |
| `echo "Hello World" > FILE` | 표준 출력을 파일에 덮어쓰기 |
| `whoami` | 현재 사용자 계정 확인 |

### ⭐ 한 줄 정리

> **Linux 파일 관리는 `/`에서 시작하는 경로 구조와 현재 위치, 사용자 권한을 확인하는 것에서 시작한다.**

### 🔖 복습할 내용

- [ ] `/`와 `/root`의 차이 설명하기
- [ ] 절대 경로와 상대 경로 비교하기
- [ ] `cp`, `mv`, `rm`의 동작과 주의점 설명하기
