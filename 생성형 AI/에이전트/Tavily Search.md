---
source:
  - "[[02 정리노트/week11/day47_10.16]]"
---

# Tavily Search

## 1. 개념

Tavily Search는 외부 웹을 검색하고 제목, 내용과 URL 등의 결과를 프로그램에서 사용할 수 있게 반환하는 검색 도구다. LLM 에이전트가 뉴스·날씨처럼 최신 정보가 필요한 요청을 처리할 때 활용할 수 있다.

> **핵심:** 검색 결과는 그대로 신뢰하지 않고 게시 시점·출처·내용을 확인하며, 모델에는 필요한 정보만 전달한다.

---

## 2. 쉽게 이해하기

LLM이 직접 웹을 읽는 대신 검색 담당 도구에 질의를 보내고, 검색 도구가 찾은 자료를 받아 답변의 근거로 사용하는 구조다.

```text
구체적인 검색 질의
  ↓
Tavily Search
  ↓
제목·내용·URL
  ↓
필요한 결과만 추출하여 LLM에 전달
```

---

## 3. 사용 방법

```python
from langchain_tavily import TavilySearch

search = TavilySearch(
    max_results=3,
    topic="general",
    include_answer=True,
    include_raw_content=False,
    search_depth="advanced",
)
```

- `max_results` → 반환할 결과 수를 제한한다.
- `include_domains` / `exclude_domains` → 검색 범위를 조절한다.
- `include_raw_content` → 원문 포함 여부를 정한다.

---

## 4. 예제

```python
from langchain_core.tools import tool

@tool
def search_latest_news(topic: str) -> str:
    """특정 주제의 최신 뉴스를 검색합니다."""
    result = search.invoke(f"{topic} 최신 뉴스 한국")

    if not result["results"]:
        return "검색 결과가 없습니다."

    item = result["results"][0]
    return (
        f"제목: {item.get('title', '')}\n"
        f"내용: {item.get('content', '')}\n"
        f"출처: {item.get('url', '')}"
    )
```

검색 결과는 검색 시점과 서비스 응답에 따라 달라진다. 결과가 없거나 불충분하면 그 사실을 반환하고 근거 없는 내용을 만들지 않는다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 검색 결과 | LLM 답변 |
| --- | --- | --- |
| 생성 주체 | 검색 서비스 | 언어 모델 |
| 주요 내용 | 웹에서 찾은 제목·본문·URL | 검색 결과를 바탕으로 한 설명 |
| 검증 | 출처와 게시 시점 확인 | 근거 반영과 과장 여부 확인 |

도메인을 제한하면 원하는 출처만 검색할 수 있지만, 해당 도메인에서 결과가 충분히 나오지 않을 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

시간에 따라 변하는 정보는 대상과 날짜를 구체적으로 질의한다. 결과 개수와 원문 포함 범위를 줄이면 LLM 입력 토큰과 처리 부담을 낮출 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `TavilySearch(...)` | 검색 도구 생성 |
| `search.invoke(query)` | 검색 실행 |
| `max_results` | 최대 결과 수 지정 |
| `include_domains` | 검색 대상 도메인 제한 |
| `result["results"]` | 개별 검색 결과 목록 확인 |

### ⭐ 한 줄 정리

> **Tavily Search는 최신 웹 정보를 에이전트에 제공하지만 결과의 시점과 출처는 별도로 검증해야 한다.**

### 🔖 복습할 내용

- [ ] 대상과 시점을 포함한 검색어 작성하기
- [ ] 검색 결과에서 필요한 필드만 추출하기
- [ ] 출처·게시 시점·결과 없음 처리하기

