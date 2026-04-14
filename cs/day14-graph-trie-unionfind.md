# Day 14 - 자료구조: Graph, Trie, Union-Find

> 71일 CS 커리큘럼 · Day 14

---

## 1. 핵심 질문

> **Union-Find에서 경로 압축(Path Compression)과 랭크 합치기(Union by Rank)가 왜 거의 O(1)을 만드는가?**

이 질문에 대한 답변은 문서 마지막 섹션(§6)에서 상세히 다룬다. 먼저 세 자료구조의 개념을 탄탄히 쌓자.

---

## 2. 개념 설명

### 2.1 Graph (그래프)

#### 정의

그래프 `G = (V, E)` 는 **정점(Vertex)** 집합 `V`와 **간선(Edge)** 집합 `E`로 구성된다.

#### 분류

| 기준 | 종류 | 설명 |
|------|------|------|
| 방향 | 무방향(Undirected) | 간선 `(u,v) = (v,u)` |
|      | 방향(Directed) | 간선 `(u,v) ≠ (v,u)` |
| 가중치 | 비가중(Unweighted) | 모든 간선 동일 |
|        | 가중(Weighted) | 간선마다 비용 존재 |

#### 차수(Degree)

- **무방향 그래프**: `deg(v)` = v에 연결된 간선 수
- **방향 그래프**: `in-deg(v)` (진입 차수), `out-deg(v)` (진출 차수)

#### 연결 요소(Connected Component)

무방향 그래프에서 서로 도달 가능한 정점들의 최대 부분 집합. DFS/BFS 또는 Union-Find로 구할 수 있다.

#### 인접 행렬 vs 인접 리스트

```
예시 그래프 (무방향, 정점 4개):

    0 --- 1
    |     |
    3 --- 2
```

**인접 행렬 (Adjacency Matrix)**

```
    0  1  2  3
0 [ 0, 1, 0, 1 ]
1 [ 1, 0, 1, 0 ]
2 [ 0, 1, 0, 1 ]
3 [ 1, 0, 1, 0 ]
```

**인접 리스트 (Adjacency List)**

```
0 → [1, 3]
1 → [0, 2]
2 → [1, 3]
3 → [0, 2]
```

**비교표**

| 연산 | 인접 행렬 | 인접 리스트 |
|------|-----------|-------------|
| 공간 | O(V²) | O(V + E) |
| 간선 존재 확인 | O(1) | O(deg(v)) |
| 정점의 모든 이웃 탐색 | O(V) | O(deg(v)) |
| 간선 추가 | O(1) | O(1) |
| 적합한 경우 | 밀집 그래프 (E ≈ V²) | 희소 그래프 (E ≪ V²) |

> **실무 기준**: 대부분의 실제 그래프는 희소하므로 **인접 리스트**가 기본 선택이다.

#### Python 구현

```python
# 인접 리스트 (딕셔너리)
graph = {0: [1, 3], 1: [0, 2], 2: [1, 3], 3: [0, 2]}

# 인접 행렬
matrix = [
    [0, 1, 0, 1],
    [1, 0, 1, 0],
    [0, 1, 0, 1],
    [1, 0, 1, 0],
]
```

---

### 2.2 Trie (트라이)

#### 구조

Trie는 **문자열 집합**을 저장하는 트리 자료구조다. 각 노드는 하나의 문자를 나타내며, 루트에서 특정 노드까지의 경로가 하나의 **접두사(prefix)** 를 형성한다.

```
삽입 단어: "car", "cat", "cap", "do"

        (root)
       /      \
      c        d
      |        |
      a        o ●
    / | \
   r● t●  p●

● = 단어의 끝(is_end)
```

#### 시간복잡도

| 연산 | 시간복잡도 | 설명 |
|------|-----------|------|
| 삽입 | O(L) | L = 문자열 길이 |
| 검색 | O(L) | 정확히 L번 노드 탐색 |
| 접두사 검색 | O(L) | 삽입/검색과 동일 |
| 삭제 | O(L) | 역추적하며 불필요 노드 제거 |

> 해시맵 검색도 O(L)이지만, Trie는 **접두사 기반 연산**(자동완성, 사전순 정렬)에서 압도적으로 유리하다.

#### 구현

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):
        node = self._find(word)
        return node is not None and node.is_end

    def starts_with(self, prefix):
        return self._find(prefix) is not None

    def _find(self, s):
        node = self.root
        for ch in s:
            if ch not in node.children:
                return None
            node = node.children[ch]
        return node
```

#### 공간 최적화: 압축 트라이 (Compressed Trie / Radix Tree)

분기가 없는 단일 자식 체인을 **하나의 노드로 합친다**.

```
일반 Trie:              압축 Trie:
    (root)                (root)
      |                  /      \
      c                "ca"     "do" ●
      |               / | \
      a              r●  t●  p●
    / | \
   r●  t●  p●
```

- 노드 수 감소 → 메모리 절약
- 실무에서 IP 라우팅 테이블(Longest Prefix Match)에 활용

---

### 2.3 Union-Find (Disjoint Set Union)

#### 기본 개념

서로소 집합(Disjoint Set)을 관리하는 자료구조. 두 가지 핵심 연산:

- **Find(x)**: x가 속한 집합의 대표(루트)를 반환
- **Union(x, y)**: x와 y가 속한 두 집합을 합침

#### 기본 구현 (배열 기반)

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))

    def find(self, x):
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx != ry:
            self.parent[rx] = ry
```

> 기본 구현의 문제: 최악의 경우 트리가 **일직선(skewed)** 이 되어 Find가 **O(n)** 이 된다.

#### 최적화 1: 경로 압축 (Path Compression)

`find` 호출 시 경로상의 모든 노드를 **직접 루트에 연결**한다.

```python
def find(self, x):
    if self.parent[x] != x:
        self.parent[x] = self.find(self.parent[x])  # 재귀적 압축
    return self.parent[x]
```

#### 최적화 2: 랭크 합치기 (Union by Rank)

항상 **낮은 트리를 높은 트리 아래에** 붙여 높이 증가를 최소화한다.

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
```

#### 역 아커만 함수 α(n)

두 최적화를 결합하면 m번의 연산에 대해 총 시간복잡도가 **O(m · α(n))** 이 된다.

| n | α(n) |
|---|------|
| 1 | 0 |
| 2 | 1 |
| ≤ 2↑↑65536 (사실상 모든 실용적 n) | ≤ 4 |

> α(n)은 **역 아커만 함수**로, 아커만 함수 A(k, n)의 역함수다. 아커만 함수는 극도로 빠르게 증가하므로, 그 역함수는 극도로 느리게 증가한다. 실질적으로 **상수**로 취급한다.

---

## 3. 예시

### 3.1 그래프 표현 비교

```
그래프 (방향, 가중치):

  0 --5--> 1
  |        |
  2(비용)  3(비용)
  |        |
  v        v
  3 --1--> 2
```

**인접 행렬 (가중치)**

```
     0    1    2    3
0 [  0,   5,  ∞,   2 ]
1 [  ∞,   0,   3,  ∞ ]
2 [  ∞,   ∞,   0,  ∞ ]
3 [  ∞,   ∞,   1,   0 ]
```

**인접 리스트 (가중치)**

```
0 → [(1, 5), (3, 2)]
1 → [(2, 3)]
2 → []
3 → [(2, 1)]
```

---

### 3.2 Trie 삽입/검색 시각화

```
단어 삽입 순서: "go", "god", "good"

Step 1: "go" 삽입
  (root) → g → o●

Step 2: "god" 삽입
  (root) → g → o● → d●

Step 3: "good" 삽입
  (root) → g → o● → d●
                  ↘ o → d●

검색 "goo": o에서 끝 → is_end=False → 단어 아님 (접두사만 존재)
검색 "god": d에서 끝 → is_end=True  → 단어 존재 ✓
```

---

### 3.3 Union-Find 연산 과정 (경로 압축 전후 비교)

```
초기 상태: {0}, {1}, {2}, {3}, {4}
parent = [0, 1, 2, 3, 4]

연산 1: union(0, 1)  →  1의 부모 = 0
연산 2: union(1, 2)  →  find(1)=0, 2의 부모 = 0
연산 3: union(3, 4)  →  4의 부모 = 3
연산 4: union(2, 4)  →  find(2)=0, find(4)=3, 3의 부모 = 0

트리 구조 (경로 압축 전):
        0
      / | \
     1  2   3
            |
            4

find(4) 호출 시 경로: 4 → 3 → 0

경로 압축 후:
        0
      / | \ \
     1  2   3  4    ← 4가 직접 루트(0)에 연결됨

다음 find(4) 호출: 4 → 0  (O(1))
```

---

## 4. CS 활용

### 4.1 소셜 네트워크 (Graph)

- 사용자 = 정점, 친구 관계 = 간선
- 친구 추천: BFS로 2-hop 이내 탐색
- 영향력 분석: PageRank (방향 가중 그래프)

### 4.2 자동완성 (Trie)

```
사용자 입력: "pro"

Trie 탐색:
  root → p → r → o → [gram, cess, duct, file, ...]

결과: program, process, product, profile
```

- 검색 엔진 자동완성
- IDE 코드 자동완성
- 스마트폰 키보드 예측

### 4.3 네트워크 연결성 판단 (Union-Find)

```
서버 5대: A, B, C, D, E
연결: (A-B), (B-C), (D-E)

Union-Find 결과:
  집합 1: {A, B, C}  ← 서로 통신 가능
  집합 2: {D, E}     ← 서로 통신 가능

A와 D는 통신 불가 → find(A) ≠ find(D)
```

### 4.4 크루스칼 MST (Union-Find + Graph)

최소 신장 트리(Minimum Spanning Tree)를 구하는 크루스칼 알고리즘:

1. 모든 간선을 가중치 기준 오름차순 정렬
2. 간선을 순서대로 확인하며, **사이클을 만들지 않으면** 추가
3. 사이클 판단 = `find(u) == find(v)` → Union-Find 활용

```python
def kruskal(n, edges):
    edges.sort(key=lambda e: e[2])  # (u, v, weight)
    uf = UnionFind(n)
    mst = []
    for u, v, w in edges:
        if uf.find(u) != uf.find(v):
            uf.union(u, v)
            mst.append((u, v, w))
    return mst
```

---

## 5. 면접 질문 & 답변

### Q1. 그래프에서 인접 행렬 대신 인접 리스트를 선택해야 하는 상황은?

**A1.**
정점 수 V에 비해 간선 수 E가 훨씬 적은 **희소 그래프**에서 인접 리스트를 선택한다.

- 인접 행렬: 공간 O(V²) → V=10만이면 10⁰ 개의 셀 필요 (약 40GB)
- 인접 리스트: 공간 O(V+E) → E가 V에 비례하면 O(V) 수준

또한 **모든 이웃 탐색**이 빈번한 BFS/DFS에서는 인접 리스트가 O(deg(v))로 효율적이다. 반면, 두 정점 간 간선 존재 여부를 O(1)로 자주 확인해야 하는 경우(밀집 그래프)에는 인접 행렬이 유리하다.

---

### Q2. Trie와 HashMap의 차이점은? 각각 언제 사용하는가?

**A2.**

| 기준 | Trie | HashMap |
|------|------|---------|
| 검색 시간 | O(L) | O(L) 평균 (해시 계산 포함) |
| 접두사 검색 | O(L) + 결과 순회 | 불가능 (전체 키 스캔 필요) |
| 사전순 정렬 | 자연스럽게 지원 | 별도 정렬 필요 |
| 공간 | 공통 접두사 공유로 절약 가능 | 키마다 독립 저장 |
| 해시 충돌 | 없음 | 최악 O(n) 가능 |

- **Trie 선택**: 자동완성, 접두사 매칭, 사전순 출력, 와일드카드 검색
- **HashMap 선택**: 단순 키-값 조회, 문자열이 아닌 키, 구현 단순성 우선

---

### Q3. Union-Find에서 경로 압축만 적용하면 시간복잡도는?

**A3.**
경로 압축만 적용하면 m번의 연산에 대해 **O(m log n)** 의 상각 시간복잡도를 가진다. 랭크 합치기만 적용해도 **O(m log n)** 이다.

두 최적화를 **결합**해야 비로소 **O(m · α(n))** 이 되며, 이는 사실상 O(m)이다. 하나만 적용하면 최악의 경우 트리 높이가 O(log n)까지 커질 수 있지만, 둘을 함께 쓰면 트리 높이가 α(n) 이하로 유지된다.

---

## 6. 핵심 질문 답변

> **Union-Find에서 경로 압축과 랭크 합치기가 왜 거의 O(1)을 만드는가?**

### 각 최적화의 역할

**랭크 합치기 (Union by Rank)**
- 항상 작은 트리를 큰 트리 아래에 붙인다
- 이로 인해 트리의 높이가 **O(log n)** 을 초과하지 않는다
- 직관: n개 노드로 높이 h인 트리를 만들려면 최소 2ʰ개 노드가 필요 → h ≤ log₂n

**경로 압축 (Path Compression)**
- `find` 호출 시 경로상의 모든 노드를 루트에 직접 연결한다
- 한 번 비용을 지불하면, 이후 같은 노드의 `find`는 O(1)이 된다
- 직관: 트리를 점점 **납작하게** 만든다

### 결합의 시너지

```
랭크 합치기만:  높이 ≤ log n  →  find = O(log n)
경로 압축만:    상각 O(log n)
둘 다 적용:     상각 O(α(n)) ≈ O(1)
```

두 최적화가 결합되면:

1. 랭크 합치기가 트리의 **초기 구조를 균형 있게** 유지한다
2. 경로 압축이 반복 접근 시 트리를 **점진적으로 평탄화**한다
3. 이미 균형 잡힌 트리에서 경로 압축이 일어나므로, 압축 효과가 극대화된다

### 역 아커만 함수 α(n)

아커만 함수 A(k, n)은 다음과 같이 정의된다:

```
A(0, n) = n + 1
A(k, 0) = A(k-1, 1)                    (k ≥ 1)
A(k, n) = A(k-1, A(k, n-1))            (k ≥ 1, n ≥ 1)
```

이 함수는 **극도로 빠르게** 증가한다:

```
A(1, 1) = 3
A(2, 2) = 7
A(3, 3) = 61
A(4, 2) = 2↑↑↑2 - 3  (천문학적 수)
```

역 아커만 함수 α(n)은 `A(k, k) ≥ n`을 만족하는 **최소 k**이다.

- 관측 가능한 우주의 원자 수(~10⁸⁰)에 대해서도 α(n) ≤ 4
- 따라서 **모든 실용적 입력에서 상수**로 취급한다

### 결론

경로 압축과 랭크 합치기의 결합은 트리 높이를 α(n) 이하로 유지하여, Union과 Find 연산 모두 **상각 O(α(n)) ≈ 사실상 O(1)** 의 성능을 달성한다. 이는 이론적으로 O(1)은 아니지만, 실무에서는 상수 시간과 구별할 수 없다.

---

## 참고 자료

- Tarjan, R. E. (1975). "Efficiency of a Good But Not Linear Set Union Algorithm"
- Cormen, T. H. et al. "Introduction to Algorithms" (CLRS) - Chapter 21: Disjoint Sets
- Sedgewick, R. "Algorithms" - Union-Find 장
