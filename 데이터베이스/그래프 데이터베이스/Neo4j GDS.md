---
source:
  - "[[02 정리노트/week13/day53_10.26]]"
---

# Neo4j GDS

## 1. 개념

Neo4j Graph Data Science(GDS)는 Neo4j의 그래프 구조에 중앙성, 커뮤니티 탐지, 유사도, 경로 탐색, 임베딩 같은 분석 알고리즘을 적용하는 라이브러리이다.

> **핵심:** GDS는 Neo4j 데이터를 분석용 In-Memory 그래프로 프로젝션한 뒤 그래프 알고리즘을 실행한다.

---

## 2. 쉽게 이해하기

Neo4j에 저장된 전체 데이터는 서비스 운영을 위한 원본이고, GDS 프로젝션은 특정 분석을 위해 필요한 부분만 메모리에 펼쳐 놓은 작업 공간이라고 볼 수 있다.

```text
Neo4j 저장 그래프
  ↓ 필요한 노드·관계 선택
GDS In-Memory 그래프
  ↓ 알고리즘 실행
PageRank·유사도·커뮤니티 결과
```

같은 원본 데이터에서도 목적에 따라 사용자-영화 그래프와 영화-장르 그래프를 따로 프로젝션할 수 있다.

---

## 3. 사용 방법

```python
from graphdatascience import GraphDataScience

gds = GraphDataScience(
    "bolt://localhost:7687",
    auth=("neo4j", "test1234"),
)

G, result = gds.graph.project(
    "movie-user-graph",
    ["Movie", "User"],
    "RATED",
    relationshipProperties=["rating"],
)
```

- `gds.graph.project()` → 저장 그래프에서 분석용 그래프 생성
- `G` → 프로젝션된 In-Memory 그래프 객체
- `nodeProperties` → 분석에 사용할 노드 속성 선택
- `relationshipProperties` → 가중치 등에 사용할 관계 속성 선택
- `G.drop()` → 사용이 끝난 프로젝션을 제거해 메모리 반환

프로젝션 후에는 `stream`으로 결과를 반환하거나, `mutate`로 In-Memory 그래프에 결과를 추가하거나, `write`로 Neo4j에 결과를 기록할 수 있다.

---

## 4. 예제

```python
pagerank_result = gds.pageRank.mutate(
    G_movies_users,
    mutateProperty="pagerank",
    relationshipWeightProperty="rating",
    dampingFactor=0.85,
    maxIterations=20,
)

print(pagerank_result["nodePropertiesWritten"])
```

실행 결과:

```text
5668
```

실습에서는 사용자와 영화 사이의 `RATED` 관계에 저장된 평점을 가중치로 사용해 PageRank를 계산했고, 5,668개 노드의 결과 속성을 In-Memory 그래프에 추가했다. PageRank 값은 연결 구조에서의 상대적 중요도를 나타내므로 영화 평점 자체와 동일하게 해석하면 안 된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 일반 Cypher | GDS |
| --- | --- | --- |
| 주목적 | 저장 데이터 생성·조회·수정 | 그래프 구조 분석 |
| 처리 대상 | Neo4j 저장 그래프 | 주로 프로젝션된 In-Memory 그래프 |
| 대표 작업 | 패턴 조회, 경로 탐색 | PageRank, Louvain, Node Similarity |
| 결과 활용 | 쿼리 결과 반환 | 스트리밍, 메모리 반영, DB 기록 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- 그래프 프로젝션은 분석에 필요한 데이터만 메모리 내 그래프로 구성하는 과정이다.
- PageRank는 연결 구조에 따른 상대적 중요도를 계산한다.
- Louvain은 연결 패턴을 바탕으로 커뮤니티를 탐지한다.
- Node Similarity는 이웃 구조가 비슷한 노드를 찾는다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `gds.graph.project()` | In-Memory 그래프 생성 |
| `gds.pageRank.mutate()` | PageRank 결과를 프로젝션에 추가 |
| `gds.louvain.write()` | 커뮤니티 결과를 Neo4j에 기록 |
| `G.drop()` | 프로젝션 삭제와 메모리 반환 |

### ⭐ 한 줄 정리

> **Neo4j GDS는 프로젝션된 그래프에 알고리즘을 실행해 중요도, 유사도, 커뮤니티 같은 구조적 특징을 분석한다.**

### 🔖 복습할 내용

- [ ] 그래프 프로젝션이 필요한 이유 설명하기
- [ ] Cypher 조회와 GDS 분석의 차이 비교하기
- [ ] PageRank 점수의 의미와 해석상 주의점 설명하기
