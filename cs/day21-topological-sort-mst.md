# Day 21 - 알고리즘: 그래프 — 위상 정렬, MST (Kruskal, Prim)

> 71일 CS 커리큘럼 · Day 21
> 연결: [Day 14 - Union-Find](day14-graph-trie-unionfind.md) | [Day 20 - 최단 경로](day20-graph-shortest-path.md)

---

## 1. 핵심 질문

> **위상 정렬이 불가능한 그래프의 조건은?**

이 질문에 대한 답은 문서 마지막 섹션(§6)에서 상세히 다룬다. 먼저 위상 정렬과 MST의 원리를 깊이 이해하자.

---

## 2. 개념 설명

### 2.1 위상 정렬 (Topological Sort)

#### 정의

**방향 비순환 그래프(DAG, Directed Acyclic Graph)** 의 모든 정점을 간선의 방향을 거스르지 않도록 일렬로 나열하는 것이다.

- 간선 `(u, v)`가 존재하면, 정렬 결과에서 `u`는 반드시 `v`보다 앞에 위치한다
- 위상 정렬의 결과는 **유일하지 않을 수 있다** (여러 유효한 순서 존재)

#### DAG 조건

위상 정렬은 **DAG에서만** 가능하다:

1. **방향 그래프**여야 한다 — 무방향 그래프에는 "선후 관계"가 없다
2. **사이클이 없어야 한다** — 사이클이 있으면 어떤 노드도 다른 노드보다 "먼저"일 수 없다

```
DAG (위상 정렬 가능):          사이클 있음 (불가능):

  A → B → D                    A → B
  |       ↑                    ↑   |
  └→ C ---┘                    └── C

유효한 정렬: [A, B, C, D]      A→B→C→A: 누가 먼저?
또는:       [A, C, B, D]      → 위상 정렬 불가능
```

---

#### 방법 1: Kahn's Algorithm (BFS 기반, 진입차수)

**핵심 아이디어:** 진입차수(in-degree)가 0인 노드부터 제거해 나간다.

**동작 원리:**
1. 모든 노드의 진입차수를 계산
2. 진입차수가 0인 노드를 큐에 삽입
3. 큐에서 노드를 꺼내 결과에 추가하고, 해당 노드의 모든 나가는 간선을 제거 (인접 노드의 진입차수 감소)
4. 진입차수가 0이 된 노드를 큐에 삽입
5. 큐가 빌 때까지 반복
6. **결과의 노드 수 < 전체 노드 수 → 사이클 존재**

**시간복잡도:** `O(V + E)`

```python
from collections import deque

def kahn_topological_sort(graph, n):
    in_degree = [0] * n
    for u in range(n):
        for v in graph[u]:
            in_degree[v] += 1

    queue = deque(v for v in range(n) if in_degree[v] == 0)
    result = []

    while queue:
        u = queue.popleft()
        result.append(u)
        for v in graph[u]:
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)

    if len(result) != n:
        return None  # 사이클 존재
    return result
```

**단계별 실행:**

```
그래프: 0→1, 0→2, 1→3, 2→3

진입차수: [0:0, 1:1, 2:1, 3:2]

Step 1: 큐=[0]        → 꺼냄: 0, 결과=[0]
        1의 진입차수: 1→0, 2의 진입차수: 1→0
Step 2: 큐=[1,2]      → 꺼냄: 1, 결과=[0,1]
        3의 진입차수: 2→1
Step 3: 큐=[2]        → 꺼냄: 2, 결과=[0,1,2]
        3의 진입차수: 1→0
Step 4: 큐=[3]        → 꺼냄: 3, 결과=[0,1,2,3] ✓
```

---

#### 방법 2: DFS 기반 위상 정렬

**핵심 아이디어:** DFS의 **후위 순서(post-order)** 를 역순으로 하면 위상 정렬이 된다.

**동작 원리:**
1. 방문하지 않은 노드에서 DFS 시작
2. 모든 인접 노드를 재귀적으로 방문한 **후에** 현재 노드를 스택에 push
3. 스택을 뒤집으면 위상 정렬 결과

**사이클 감지:** 3가지 상태를 사용한다:
- `UNVISITED` (미방문)
- `IN_PROGRESS` (현재 DFS 경로에 있음)
- `DONE` (처리 완료)

`IN_PROGRESS` 노드를 다시 만나면 → **사이클 존재 (Back Edge)**

```python
def dfs_topological_sort(graph, n):
    UNVISITED, IN_PROGRESS, DONE = 0, 1, 2
    state = [UNVISITED] * n
    order = []

    def dfs(u):
        if state[u] == IN_PROGRESS:
            return False  # 사이클 감지
        if state[u] == DONE:
            return True
        state[u] = IN_PROGRESS
        for v in graph[u]:
            if not dfs(v):
                return False
        state[u] = DONE
        order.append(u)
        return True

    for u in range(n):
        if state[u] == UNVISITED:
            if not dfs(u):
                return None  # 사이클 존재
    return order[::-1]
```

---

#### 두 방법 비교

| 항목 | Kahn's (BFS) | DFS 기반 |
|------|-------------|----------|
| 시간복잡도 | O(V + E) | O(V + E) |
| 사이클 감지 | 결과 크기로 판단 | Back Edge로 판단 |
| 구현 | 반복문 (큐) | 재귀 (스택) |
| 결과 특성 | 사전순 정렬 가능 (우선순위 큐 사용 시) | 역 후위 순서 |
| 장점 | 직관적, 레벨별 처리 가능 | 사이클 경로 추적 용이 |


---

### 2.2 최소 신장 트리 (MST, Minimum Spanning Tree)

#### 정의

**무방향 가중 연결 그래프**에서 모든 정점을 포함하면서 **간선 가중치의 합이 최소**인 트리.

- 정점 V개 → 간선 정확히 **V-1개**
- 사이클 없음 (트리)
- 모든 정점이 연결됨

#### Cut Property (절단 속성)

MST의 정당성을 보장하는 핵심 정리:

> 그래프의 임의의 절단(Cut)에서, 절단을 가로지르는 간선 중 **가중치가 최소인 간선**은 반드시 어떤 MST에 포함된다.

```
절단(Cut): 정점을 두 집합 S와 V-S로 분할

    S = {A, B}     V-S = {C, D}
    ┌─────────┐    ┌─────────┐
    │  A ─ B  │    │  C ─ D  │
    └────┼────┘    └────┼────┘
         │    3         │
         ├──────────────┤  ← 절단을 가로지르는 간선들
         │    7         │
         ├──────────────┤
         │    5         │
         └──────────────┘

    가중치 3인 간선은 반드시 MST에 포함된다.
```

이 속성이 Kruskal과 Prim 알고리즘의 **정당성 근거**이다.

---

#### Kruskal's Algorithm (크루스칼)

**핵심 아이디어:** 간선을 가중치 순으로 정렬하고, 사이클을 만들지 않는 간선만 선택한다.

> 📌 **Day 14 연결:** 사이클 판단에 [Union-Find](day14-graph-trie-unionfind.md)를 사용한다. Day 14에서 배운 경로 압축 + 랭크 합치기 최적화가 여기서 핵심 역할을 한다.

**동작 원리:**
1. 모든 간선을 가중치 기준 **오름차순 정렬**
2. 각 정점을 독립 집합으로 초기화 (Union-Find)
3. 간선을 순서대로 확인:
   - `find(u) ≠ find(v)` → 사이클 아님 → MST에 추가, `union(u, v)`
   - `find(u) == find(v)` → 사이클 → 건너뜀
4. V-1개의 간선을 선택하면 종료

**시간복잡도:** `O(E log E)` (정렬이 지배적, Union-Find는 거의 O(1))

```python
class UnionFind:
    """Day 14에서 구현한 경로 압축 + 랭크 합치기 Union-Find"""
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
            return False
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        return True

def kruskal(n, edges):
    edges.sort(key=lambda e: e[2])  # (u, v, weight)
    uf = UnionFind(n)
    mst, cost = [], 0
    for u, v, w in edges:
        if uf.union(u, v):
            mst.append((u, v, w))
            cost += w
    return mst, cost
```

---

#### Prim's Algorithm (프림)

**핵심 아이디어:** 하나의 정점에서 시작하여, MST에 연결된 간선 중 최소 가중치 간선을 반복적으로 추가한다.

> Day 20의 다익스트라와 구조가 매우 유사하다. 차이점: 다익스트라는 `dist[u] + w`를 비교하고, 프림은 `w` 자체를 비교한다.

**동작 원리:**
1. 임의의 시작 정점을 MST 집합에 추가
2. MST 집합에서 나가는 간선 중 **최소 가중치** 간선 `(u, v, w)` 선택 (우선순위 큐)
3. `v`가 MST에 없으면 추가, 있으면 건너뜀
4. V-1개의 간선을 선택하면 종료

**시간복잡도:** `O(E log V)` (이진 힙 기준)

```python
import heapq

def prim(graph, n):
    visited = [False] * n
    pq = [(0, 0, -1)]  # (weight, node, from)
    mst, cost = [], 0

    while pq and len(mst) < n:
        w, u, frm = heapq.heappop(pq)
        if visited[u]:
            continue
        visited[u] = True
        cost += w
        if frm != -1:
            mst.append((frm, u, w))
        for v, weight in graph[u]:
            if not visited[v]:
                heapq.heappush(pq, (weight, v, u))
    return mst, cost
```

---

#### Kruskal vs Prim 비교

| 항목 | Kruskal | Prim |
|------|---------|------|
| 전략 | 간선 중심 (전역 정렬) | 정점 중심 (점진적 확장) |
| 자료구조 | Union-Find | 우선순위 큐 (힙) |
| 시간복잡도 | O(E log E) | O(E log V) |
| 희소 그래프 (E ≈ V) | ✅ 유리 | 동등 |
| 밀집 그래프 (E ≈ V²) | 느림 | ✅ 유리 (피보나치 힙: O(E + V log V)) |
| 그래프 표현 | 간선 리스트 | 인접 리스트 |
| 연결 그래프 필요? | 아니오 (포레스트 가능) | 예 |
| 구현 난이도 | Union-Find 필요 | 다익스트라와 유사 |


---

## 3. 예시

### 3.1 수강신청 순서 (위상 정렬)

```
과목 의존성:
  선형대수(0) → 머신러닝(3)
  확률통계(1) → 머신러닝(3)
  프로그래밍(2) → 자료구조(4)
  자료구조(4) → 알고리즘(5)
  머신러닝(3) → 딥러닝(6)
  알고리즘(5) → 딥러닝(6)

그래프:
  0 → 3 → 6
  1 → 3 ↗
  2 → 4 → 5 ↗

진입차수: [0:0, 1:0, 2:0, 3:2, 4:1, 5:1, 6:2]
```

**Kahn's Algorithm 실행:**

| 단계 | 큐 | 꺼냄 | 결과 | 진입차수 변화 |
|------|-----|------|------|--------------|
| 초기 | [0,1,2] | - | [] | - |
| 1 | [1,2] | 0 | [0] | 3: 2→1 |
| 2 | [2] | 1 | [0,1] | 3: 1→0 → 큐에 추가 |
| 3 | [3] | 2 | [0,1,2] | 4: 1→0 → 큐에 추가 |
| 4 | [4] | 3 | [0,1,2,3] | 6: 2→1 |
| 5 | [] | 4 | [0,1,2,3,4] | 5: 1→0 → 큐에 추가 |
| 6 | [] | 5 | [0,1,2,3,4,5] | 6: 1→0 → 큐에 추가 |
| 7 | [] | 6 | [0,1,2,3,4,5,6] | 완료 ✓ |

**수강 순서:** 선형대수 → 확률통계 → 프로그래밍 → 머신러닝 → 자료구조 → 알고리즘 → 딥러닝

---

### 3.2 빌드 시스템 의존성 (사이클 감지)

```
Makefile 의존성:
  main.o → app (main.o가 있어야 app 빌드)
  lib.o  → app
  lib.o  → test
  util.o → lib.o

정상 DAG:
  util.o → lib.o → app ← main.o
                 → test

만약 app → util.o 의존성이 추가되면?
  util.o → lib.o → app → util.o  ← 사이클!

DFS 사이클 감지:
  dfs(util.o) → state = IN_PROGRESS
    dfs(lib.o) → state = IN_PROGRESS
      dfs(app) → state = IN_PROGRESS
        dfs(util.o) → state == IN_PROGRESS → 사이클 발견! ❌
```

---

### 3.3 Kruskal 단계별 실행

```
그래프 (6개 정점, 9개 간선):

    0 ---1--- 1 ---6--- 2
    |  \      |       / |
    3   5     2     4   8
    |    \    |   /     |
    3 ---7--- 4 ---9--- 5

간선 정렬: (0,1,1) (1,4,2) (0,3,3) (2,4,4) (0,4,5) (1,2,6) (3,4,7) (2,5,8) (4,5,9)
```

| 순서 | 간선 | 가중치 | find(u)==find(v)? | 동작 | Union-Find 상태 |
|------|------|--------|-------------------|------|-----------------|
| 1 | (0,1) | 1 | 0≠1 | ✅ MST에 추가 | {0,1} {2} {3} {4} {5} |
| 2 | (1,4) | 2 | 0≠4 | ✅ MST에 추가 | {0,1,4} {2} {3} {5} |
| 3 | (0,3) | 3 | 0≠3 | ✅ MST에 추가 | {0,1,3,4} {2} {5} |
| 4 | (2,4) | 4 | 2≠0 | ✅ MST에 추가 | {0,1,2,3,4} {5} |
| 5 | (0,4) | 5 | 0==0 | ❌ 사이클 → 건너뜀 | - |
| 6 | (1,2) | 6 | 0==0 | ❌ 사이클 → 건너뜀 | - |
| 7 | (3,4) | 7 | 0==0 | ❌ 사이클 → 건너뜀 | - |
| 8 | (2,5) | 8 | 0≠5 | ✅ MST에 추가 | {0,1,2,3,4,5} |

**MST 간선:** (0,1,1), (1,4,2), (0,3,3), (2,4,4), (2,5,8) → **총 비용: 18**

```
MST 결과:

    0 ---1--- 1         2
    |         |       / |
    3         2     4   8
    |         |   /     |
    3         4         5
```

---

### 3.4 Prim 단계별 실행 (같은 그래프)

```
시작 정점: 0
```

| 단계 | 힙에서 꺼냄 | MST 정점 | 추가된 간선 | 힙에 추가 |
|------|------------|----------|------------|----------|
| 초기 | (0, 0) | {0} | - | (1,1), (3,3), (5,4) |
| 1 | (1, 1) | {0,1} | (0,1,1) | (2,4), (6,2) |
| 2 | (2, 4) | {0,1,4} | (1,4,2) | (4,2), (7,3), (9,5) |
| 3 | (3, 3) | {0,1,3,4} | (0,3,3) | (7,4) ← 이미 방문 |
| 4 | (4, 2) | {0,1,2,3,4} | (4,2,4) | (8,5) |
| 5 | (5, 4) | 4 이미 방문 → 건너뜀 | - | - |
| 6 | (6, 2) | 2 이미 방문 → 건너뜀 | - | - |
| 7 | (7, 3) | 3 이미 방문 → 건너뜀 | - | - |
| 8 | (8, 5) | {0,1,2,3,4,5} | (2,5,8) | 완료 ✓ |

**MST 간선:** (0,1,1), (1,4,2), (0,3,3), (4,2,4), (2,5,8) → **총 비용: 18** ✓ (Kruskal과 동일)


---

## 4. CS 활용

### 4.1 빌드 시스템 (Make, Gradle)

위상 정렬은 빌드 시스템의 **핵심 알고리즘**이다.

```
Makefile 예시:
  app: main.o lib.o
  main.o: main.c header.h
  lib.o: lib.c header.h

의존성 그래프:
  header.h → main.o → app
  main.c  → main.o ↗
  header.h → lib.o → app
  lib.c   → lib.o ↗

위상 정렬 결과 (빌드 순서):
  header.h, main.c, lib.c → main.o, lib.o → app
```

- **Make:** 의존성 DAG를 위상 정렬하여 빌드 순서 결정
- **Gradle:** 멀티 프로젝트 빌드에서 모듈 간 의존성을 위상 정렬
- **Bazel:** 병렬 빌드 시 독립적인 타스크(진입차수 0)를 동시에 실행

### 4.2 패키지 매니저

```
npm install 시:
  my-app → react → scheduler
        → webpack → tapable
                  → watchpack → glob-to-regexp

위상 정렬로 설치 순서 결정:
  1. glob-to-regexp, scheduler, tapable (의존성 없음)
  2. watchpack, react (1단계 의존)
  3. webpack (2단계 의존)
  4. my-app (최종)

순환 의존성 감지:
  A → B → C → A  ← npm이 에러를 발생시키는 이유
```

- **pip, npm, apt:** 패키지 의존성 해결에 위상 정렬 사용
- 순환 의존성 발견 시 설치 거부 또는 경고

### 4.3 네트워크 설계 (MST)

```
5개 도시를 광케이블로 연결 (최소 비용):

  서울 --10-- 대전 --8-- 대구
    |    \                |
   15     12              7
    |       \             |
  인천       부산 --------┘

Kruskal 결과:
  대구-부산(7), 대전-대구(8), 서울-대전(10), 서울-인천(15)
  → 총 비용: 7 + 8 + 10 + 15 = 40 (최소)
```

- **통신 네트워크:** 최소 비용으로 모든 노드를 연결
- **전력망 설계:** 변전소 간 최소 케이블 길이
- **도로 건설:** 모든 마을을 연결하는 최소 도로

### 4.4 클러스터링 (MST 기반)

MST에서 **가장 비용이 큰 간선 k-1개를 제거**하면 k개의 클러스터가 생긴다.

```
MST:
  A --1-- B --5-- C --2-- D --8-- E --3-- F

2개 클러스터로 분할 → 가장 큰 간선(8) 제거:
  클러스터 1: {A, B, C, D}
  클러스터 2: {E, F}

3개 클러스터로 분할 → 큰 간선 2개(8, 5) 제거:
  클러스터 1: {A, B}
  클러스터 2: {C, D}
  클러스터 3: {E, F}
```

- **이미지 세분화:** 픽셀 간 유사도를 가중치로 MST 구성 후 분할
- **유전자 분석:** 유전적 거리 기반 계통수(phylogenetic tree) 구성

---

## 5. 면접 질문 & 답변

### Q1. 위상 정렬 결과가 여러 개일 수 있는 이유는? 유일한 결과를 보장하려면?

**A:**
위상 정렬에서 동시에 진입차수가 0인 노드가 **2개 이상**이면, 어떤 것을 먼저 처리해도 유효하므로 결과가 여러 개가 된다.

```
A → C, B → C 에서 A와 B는 순서가 자유롭다.
→ [A, B, C] 또는 [B, A, C] 모두 유효
```

유일한 결과를 보장하려면 **해밀턴 경로(Hamiltonian Path)** 가 존재해야 한다. 즉, 위상 정렬의 매 단계에서 진입차수가 0인 노드가 **정확히 1개**여야 한다. 이는 DAG에서 모든 연속된 노드 쌍 사이에 간선이 존재하는 경우에만 성립한다.

실무에서 결정적(deterministic) 순서가 필요하면, Kahn's Algorithm에서 일반 큐 대신 **최소 힙(우선순위 큐)** 을 사용하여 사전순으로 가장 작은 노드를 먼저 선택한다.

---

### Q2. MST가 유일하지 않은 경우는? MST의 가중치 합은 항상 유일한가?

**A:**
동일한 가중치를 가진 간선이 여러 개 있을 때 MST가 유일하지 않을 수 있다.

```
    1       1
A ----- B ----- C
 \             /
  \     1     /
   \---------/

세 간선 모두 가중치 1. MST는 아무 2개를 선택해도 됨.
→ {AB, BC}, {AB, AC}, {BC, AC} 모두 유효한 MST
```

그러나 **MST의 총 가중치 합은 항상 유일하다.** 모든 간선의 가중치가 서로 다르면 MST 자체도 유일하다. 이는 Cut Property에 의해 증명된다: 절단을 가로지르는 최소 간선이 유일하면 선택이 강제되기 때문이다.

---

### Q3. Kruskal에서 Union-Find 대신 DFS로 사이클을 감지하면?

**A:**
가능하지만 비효율적이다.

- **Union-Find:** 사이클 판단 `O(α(n)) ≈ O(1)` → 전체 `O(E log E)`
- **DFS:** 사이클 판단 `O(V + E)` → 간선마다 호출하면 전체 `O(E × (V + E))`

Day 14에서 배운 경로 압축 + 랭크 합치기 최적화 덕분에 Union-Find의 find/union이 사실상 O(1)이므로, Kruskal의 병목은 **정렬(O(E log E))** 이 된다. DFS를 사용하면 사이클 판단이 병목이 되어 실용적이지 않다.

---

## 6. 핵심 질문 답변

> **위상 정렬이 불가능한 그래프의 조건은?**

### 조건: 사이클이 존재하는 방향 그래프

위상 정렬은 **DAG(Directed Acyclic Graph)에서만** 가능하다. 다음 두 조건 중 하나라도 해당하면 불가능하다:

1. **무방향 그래프** — 선후 관계가 정의되지 않음
2. **사이클이 있는 방향 그래프** — 순서를 정할 수 없음

### 사이클이 있으면 왜 불가능한가?

사이클 `A → B → C → A`가 있다고 하자:

- A가 B보다 앞에 와야 한다 (A → B)
- B가 C보다 앞에 와야 한다 (B → C)
- C가 A보다 앞에 와야 한다 (C → A)
- 따라서 A < B < C < A → **모순**

어떤 선형 순서로도 이 세 조건을 동시에 만족할 수 없다.

### 감지 방법

**방법 1: Kahn's Algorithm (BFS)**

```
진입차수가 0인 노드가 없어지면 사이클 내부 노드만 남는다.

사이클: A(진입1) → B(진입1) → C(진입1) → A
→ 진입차수가 0인 노드 없음 → 큐가 비어도 처리 안 된 노드 존재
→ len(result) < n → 사이클 감지
```

**방법 2: DFS (Back Edge)**

```
DFS 탐색 중 IN_PROGRESS 상태의 노드를 다시 만남 = Back Edge = 사이클

dfs(A): A=IN_PROGRESS
  dfs(B): B=IN_PROGRESS
    dfs(C): C=IN_PROGRESS
      dfs(A): A==IN_PROGRESS → 사이클! ❌
```

### 실무에서의 의미

| 상황 | 사이클의 의미 | 대응 |
|------|-------------|------|
| 빌드 시스템 | 순환 의존성 → 빌드 불가 | 에러 출력, 사이클 경로 표시 |
| 패키지 매니저 | 순환 참조 → 설치 순서 결정 불가 | lazy loading 또는 에러 |
| 스프레드시트 | 순환 참조 셀 → 값 계산 불가 | 순환 참조 경고 |
| 데이터 파이프라인 | 순환 워크플로 → 무한 루프 | DAG 강제 (예: Apache Airflow) |

> **핵심:** 위상 정렬의 존재 여부는 곧 "이 방향 그래프에 사이클이 없는가?"와 **동치**이다. 따라서 위상 정렬 알고리즘은 동시에 **사이클 감지 알고리즘**이기도 하다.

---

## 참고 자료

- Cormen, T. H. et al. "Introduction to Algorithms" (CLRS) - Chapter 22: Topological Sort, Chapter 23: MST
- Sedgewick, R. "Algorithms" - Minimum Spanning Trees
- Kahn, A. B. (1962). "Topological sorting of large networks"
- Kruskal, J. B. (1956). "On the shortest spanning subtree of a graph"
- Prim, R. C. (1957). "Shortest connection networks and some generalizations"

---

> **다음 학습:** Day 22에서는 문자열 알고리즘 — KMP, Rabin-Karp를 다룬다.