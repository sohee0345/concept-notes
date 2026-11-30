---
source:
  - "[[02 정리노트/week16/day69_11.17]]"
---

# Linux 구조

## 1. 개념

Linux는 Linux Kernel을 기반으로 하는 오픈소스 Unix 계열 운영체제다. 운영체제의 동작을 이해하려면 Hardware, Kernel, Shell과 Application이 각각 어떤 역할을 담당하는지 구분해야 한다.

> **핵심:** Kernel은 System 자원을 관리하고, Shell은 사용자의 명령을 해석하여 프로그램 실행을 요청한다.

---

## 2. 쉽게 이해하기

Kernel은 Computer의 자원을 관리하는 중심 관리자이고, Shell은 사용자가 관리자에게 작업을 요청할 수 있도록 명령을 해석하는 창구와 비슷하다.

```text
사용자
  ↓ 명령 입력
Shell
  ↓ 명령 해석과 실행 요청
Kernel
  ↓ Process·Memory·File System·장치 관리
Hardware
```

Application은 운영체제가 제공하는 시스템 인터페이스를 사용해 Kernel의 기능을 이용한다. 모든 Application이 반드시 Shell을 거치는 것은 아니며, Shell은 사용자가 명령으로 프로그램을 실행할 때 사용하는 대표적인 인터페이스다.

---

## 3. 사용 방법

| 구성 요소 | 역할 |
| --- | --- |
| `Hardware` | CPU, Memory, Disk처럼 실제 Computer를 구성하는 장치 |
| `Kernel` | Process, Memory, File System과 Hardware 자원을 관리 |
| `Shell` | 사용자의 명령을 해석하고 프로그램 실행을 요청 |
| `Application` | 운영체제 위에서 목적에 맞는 기능을 수행하는 Software |

Linux는 목적에 따라 Ubuntu, CentOS, Kali Linux 같은 여러 배포판(Distribution)으로 제공된다. 배포판마다 기본 도구와 관리 방식은 다를 수 있지만 Linux Kernel을 기반으로 한다.

---

## 4. 예제

현재 지정된 Shell과 설치된 Shell 목록은 다음 명령으로 확인할 수 있다.

```bash
echo $SHELL
cat /etc/shells
```

- `echo $SHELL` → 현재 사용자에게 지정된 Shell 경로 확인
- `cat /etc/shells` → System에 등록된 Shell 목록 확인

환경에 따라 출력되는 Shell의 종류와 경로는 달라질 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Kernel | Shell |
| --- | --- | --- |
| 의미 | 운영체제의 핵심 | 명령을 처리하는 사용자 인터페이스 |
| 주요 역할 | Process, Memory, File System과 Hardware 관리 | 명령 해석과 프로그램 실행 요청 |
| 사용자가 직접 다루는 정도 | 일반적으로 직접 제어하지 않음 | Terminal에서 명령을 통해 사용 |

| 구분 | Linux Kernel | Linux 배포판 |
| --- | --- | --- |
| 의미 | System 자원을 관리하는 핵심 Program | Kernel과 도구, Library, Package 관리 체계를 묶은 운영체제 구성 |
| 예 | Linux Kernel | Ubuntu, CentOS, Kali Linux |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Linux는 Linux Kernel을 기반으로 하는 운영체제 계열이다.
- Kernel은 Process, Memory, File System과 Hardware 자원을 관리한다.
- Shell은 사용자의 명령을 해석하여 프로그램 실행을 요청한다.
- 배포판은 Kernel과 여러 System 도구를 목적에 맞게 구성한 운영체제다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `echo $SHELL` | 현재 지정된 Shell 확인 |
| `cat /etc/shells` | 등록된 Shell 목록 확인 |

### ⭐ 한 줄 정리

> **Linux에서는 Kernel이 자원을 관리하고 Shell이 사용자의 명령을 해석하여 운영체제 기능을 사용할 수 있게 한다.**

### 🔖 복습할 내용

- [ ] Hardware·Kernel·Shell·Application의 역할 설명하기
- [ ] Kernel과 Shell의 차이 비교하기
- [ ] Linux Kernel과 배포판의 관계 설명하기
