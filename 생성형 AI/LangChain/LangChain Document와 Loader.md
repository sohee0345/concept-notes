---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# LangChain Document와 Loader

## 1. 개념

LangChain의 `Document`는 문서 본문과 메타데이터를 함께 저장하는 기본 객체이며, Document Loader는 파일이나 웹 자료를 읽어 `Document` 목록으로 변환한다.

> **핵심:** 본문은 의미 검색과 답변 근거에, 메타데이터는 출처 확인과 조건 필터에 사용한다.

---

## 2. 쉽게 이해하기

`page_content`가 책의 내용이라면 `metadata`는 책 제목, 페이지와 작성일을 적은 분류표와 같다.

```text
파일·웹페이지
  ↓ Loader
Document
  ├─ page_content: 본문
  └─ metadata: 출처·페이지·날짜
```

---

## 3. 사용 방법

```python
from langchain_core.documents import Document

document = Document(
    page_content="검색할 문서의 본문",
    metadata={
        "source": "guide.pdf",
        "page": 3,
        "category": "manual",
    },
)
```

- `page_content` → 임베딩과 답변 근거로 사용할 텍스트다.
- `metadata` → 출처 표시와 날짜·분류·권한 필터에 사용할 정보다.
- `load()` → 원본 자료를 `Document` 목록으로 읽는다.

---

## 4. 예제

```python
from langchain_community.document_loaders import CSVLoader

loader = CSVLoader(
    file_path="prices.csv",
    encoding="utf-8",
    content_columns=["Open", "High", "Low", "Close"],
    source_column="Date",
    metadata_columns=["Volume", "Change"],
)

documents = loader.load()
print(documents[0].page_content)
print(documents[0].metadata)
```

어떤 컬럼을 본문에 넣고 어떤 값을 메타데이터로 둘지 검색 목적에 맞게 정한다.

---

## 5. 헷갈리는 개념 비교

| 자료 | 일반적인 Document 생성 단위 | 주의점 |
| --- | --- | --- |
| 텍스트 | 파일 또는 설정된 단위 | 인코딩 확인 |
| CSV | 행 단위 | 본문·메타데이터 컬럼 선택 |
| PDF | 페이지 단위인 경우가 많음 | 레이아웃·표·스캔 품질 확인 |
| 웹 | URL 또는 추출 영역 | 접근 정책·HTML 노이즈 확인 |

파일 수와 생성되는 Document 수는 같지 않을 수 있다. PDF는 로더마다 레이아웃과 이미지 처리 품질이 다르므로 실제 추출 결과를 비교한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

텍스트 중심 PDF, 스캔 PDF, 표·도식이 많은 PDF는 필요한 처리 방식이 다르다. OCR은 이미지 속 문자를 읽고, 멀티모달 모델은 표·그래프의 의미를 설명할 수 있지만 결과를 원본과 대조해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `Document(...)` | 본문과 메타데이터 객체 생성 |
| `TextLoader(...)` | 텍스트 파일 로드 |
| `JSONLoader(...)` | JSON 경로에 맞춰 문서 생성 |
| `CSVLoader(...)` | CSV 행을 문서로 변환 |
| `PyPDFLoader(...)` | PDF를 페이지 단위로 로드 |

### ⭐ 한 줄 정리

> **Document Loader는 여러 원본 형식을 본문과 메타데이터가 있는 공통 Document 구조로 변환한다.**

### 🔖 복습할 내용

- [ ] page_content와 metadata의 역할 구분하기
- [ ] 자료 형식에 맞는 Loader 선택하기
- [ ] PDF 추출 결과를 원본과 대조하기

