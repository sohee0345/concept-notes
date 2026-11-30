---
source:
  - "[[02 정리노트/week16/day70_11.18]]"
---

# HTML

## 1. 개념

HTML(HyperText Markup Language)은 Web 문서의 의미와 구조를 Tag로 표현하는 Markup Language다. 제목, 문단, Link와 Image처럼 콘텐츠의 역할을 Browser와 검색 시스템이 이해할 수 있도록 표시한다.

> **핵심:** HTML Tag는 화면 모양만 바꾸는 장식이 아니라 문서에서 콘텐츠가 맡은 의미를 나타낸다.

---

## 2. 쉽게 이해하기

HTML은 문서의 목차와 뼈대를 만드는 작업과 비슷하다. 제목에는 제목 Tag, 문단에는 문단 Tag를 사용하면 각 내용의 역할이 분명해진다.

```text
제목 → <h1> ~ <h6>
문단 → <p>
Link → <a>
Image → <img>
```

---

## 3. 사용 방법

- `<h1>` ~ `<h6>` → 제목 단계와 문서 계층 표현
- `<p>` → 하나의 문단 표현
- `<a href="주소">` → 다른 문서나 주소로 연결
- `<img src="경로" alt="대체 Text">` → Image와 대체 Text 제공
- `target="_blank"` → Link를 새 Browsing Context에서 열기

제목 Tag는 글자 크기 때문에 선택하지 않고 문서의 논리적 계층에 맞게 사용한다. Image에는 콘텐츠의 의미를 전달하는 `alt`를 작성한다.

---

## 4. 예제

```html
<h1>This is h1</h1>
<p>Lorem ipsum dolor sit amet.</p>

<a href="https://www.google.com" target="_blank">
  Google
</a>

<img
  src="../asset/sample.jpg"
  height="300"
  alt="카드 이미지"
  title="코딩좋아^^"
>
```

`<h1>`과 `<p>`가 제목과 본문 구조를 만들고, `<a>`는 목적지로 이동할 Link를 제공한다. `<img>`의 `alt`는 Image를 표시하지 못하거나 시각적으로 확인하기 어려운 환경에서도 Image의 의미를 전달한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `<h1>` ~ `<h6>` | `<p>` |
| --- | --- | --- |
| 역할 | 제목과 문서 계층 표현 | 본문 문단 표현 |
| 선택 기준 | 제목의 의미 단계 | 하나의 문단 범위 |

| 구분 | `<a>` | `<img>` |
| --- | --- | --- |
| 역할 | 다른 자원으로 이동 | 문서에 Image 표시 |
| 주요 속성 | `href`, `target` | `src`, `alt`, `title` |

---

## 🟦 핵심 정리

### 💡 주요 개념

- HTML은 Web 문서의 의미와 구조를 표현한다.
- 제목 Tag는 문서 계층에 맞게 사용한다.
- Link는 `href`, Image는 `src`로 대상 위치를 지정한다.
- `alt`는 접근성과 문서 이해에 중요한 대체 Text다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `<h1>` | 최상위 제목 |
| `<p>` | 문단 |
| `<a href="...">` | Link |
| `<img src="..." alt="...">` | 대체 Text를 포함한 Image |

### ⭐ 한 줄 정리

> **HTML은 콘텐츠의 역할에 맞는 Tag를 사용해 Web 문서의 의미와 계층을 표현한다.**

### 🔖 복습할 내용

- [ ] 제목 Tag와 문단 Tag의 역할 구분하기
- [ ] `href`, `target`, `src`, `alt` 설명하기
- [ ] 의미에 맞는 Tag가 접근성과 SEO에 도움이 되는 이유 설명하기
