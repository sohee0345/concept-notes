---
source:
  - "[[02 정리노트/week14/day58_11.02]]"
---

# MCP 기반 RAG

## 1. 개념

MCP 기반 RAG는 Vector Store의 Retriever를 MCP Tool로 공개하여 ChatGPT 같은 AI Client가 관련 문서를 검색하고 답변 근거로 사용할 수 있게 하는 구조이다.

> **핵심:** MCP Server는 검색을 담당하고, AI Client의 LLM은 반환된 문서를 근거로 최종 답변을 생성할 수 있다.

---

## 2. 쉽게 이해하기

MCP Server는 질문에 맞는 자료를 찾아 전달하는 사서이고, AI Client의 LLM은 자료를 읽고 답변을 작성하는 상담원과 같다.

```text
사용자 질문
  ↓
AI Client가 MCP Tool 호출
  ↓
Retriever가 Vector Store 검색
  ↓
관련 Document 반환
  ↓
AI Client의 LLM이 답변 생성
```

---

## 3. 사용 방법

```python
from fastmcp import FastMCP
from common.vectordb import CustomCromaDB

mcp = FastMCP(name="Course - MCP With RAG")

@mcp.tool()
def search_content_from_vectordb(question: str) -> str:
    query = question.strip()
    documents = (
        CustomCromaDB()
        .get_retriever()
        .invoke(query)
    )
    context = "\n\n".join(
        document.page_content for document in documents
    )
    return f"<content>\n{context}\n</content>"
```

- MCP Tool → Client의 질문을 검색 Query로 전달
- Retriever → 질문과 관련된 `Document` 검색
- `page_content` → 답변 근거로 사용할 본문
- Metadata → 출처와 섹션 정보

검색 결과가 부족할 때 임의로 답하지 않도록 Tool 결과에 근거 부족 처리 지침을 함께 제공할 수 있다.

---

## 4. 예제

```python
if __name__ == "__main__":
    mcp.run(
        transport="http",
        host="127.0.0.1",
        port=8001,
    )
```

```bash
ngrok http 8001
```

MCP Server를 로컬 8001 Port에서 실행한 뒤 `ngrok`으로 외부 HTTPS 주소를 만든다. ChatGPT에는 생성된 주소의 `/mcp` Endpoint를 등록한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 일반 RAG App | MCP 기반 RAG |
| --- | --- | --- |
| 검색 호출 | App 내부에서 Retriever 호출 | AI Client가 MCP Tool 호출 |
| 답변 생성 | App의 LLM이 담당 | AI Client의 LLM이 담당 가능 |
| 재사용 범위 | 해당 App 중심 | 여러 MCP Client에서 사용 가능 |
| Server 반환 | 최종 답변 또는 검색 문서 | 주로 검색 근거와 출처 |

MCP Server에 별도 LLM을 넣을 수도 있지만, 검색 Tool만 제공하는 구조에서는 Client가 가진 LLM을 재사용하여 역할을 단순하게 나눌 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Retriever를 MCP Tool로 감싸 검색 기능을 외부에 공개한다.
- 검색 문서의 본문과 Metadata를 구분해 반환한다.
- 최종 답변은 AI Client의 LLM이 만들 수 있다.
- 외부 연결 전 Retriever 검색 결과를 독립적으로 검증한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `@mcp.tool()` | 검색 함수를 MCP Tool로 등록 |
| `retriever.invoke(query)` | 관련 Document 검색 |
| `doc.page_content` | 검색 근거 본문 사용 |
| `mcp.run(transport="http")` | HTTP 방식 MCP Server 실행 |

### ⭐ 한 줄 정리

> **MCP 기반 RAG는 Retriever를 Tool로 공개해 AI Client가 검색 문서를 받아 근거 기반 답변을 생성하게 한다.**

### 🔖 복습할 내용

- [ ] MCP Server와 AI Client의 역할 구분하기
- [ ] 검색 문서와 최종 답변의 차이 설명하기
- [ ] Metadata를 함께 반환해야 하는 이유 설명하기
