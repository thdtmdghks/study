# Day 12 - 자료구조: Tree, BST, 균형 트리 (AVL, Red-Black)

> 71일 CS 커리큘럼 | Day 12

---

## 1. 핵심 질문

> **BST가 최악의 경우 O(n)이 되는 상황은 언제이며, 균형 트리(AVL, Red-Black)는 이를 어떻게 해결하는가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 종합적으로 다룬다.

---

## 2. 개념 설명

### 2.1 트리 기본 개념

#### 용어 정리

```
            [A]          ← 루트(Root): 최상위 노드
           /   \
         [B]   [C]       ← A의 자식(Child), B와 C는 형제(Sibling)
        / \      \
      [D] [E]    [F]     ← 리프(Leaf): 자식이 없는 노드 (D, E, F)
```

| 용어 | 정의 |
|------|------|
| **루트(Root)** | 부모가 없는 최상위 노드 |
| **리프(Leaf)** | 자식이 없는 말단 노드 |
| **간선(Edge)** | 노드 간 연결선 |
| **높이(Height)** | 해당 노드에서 가장 먼 리프까지의 간선 수 (루트 기준 = 트리 높이) |
| **깊이(Depth)** | 루트에서 해당 노드까지의 간선 수 |
| **레벨(Level)** | 깊이와 동일 (루트 = 레벨 0) |
| **차수(Degree)** | 노드의 자식 수 |
| **서브트리(Subtree)** | 특정 노드를 루트로 하는 부분 트리 |

#### 이진 트리의 종류

**이진 트리(Binary Tree)**: 각 노드가 최대 2개의 자식을 가지는 트리

```
[완전 이진 트리]          [포화 이진 트리]          [편향 이진 트리]
  Complete Binary Tree     Full/Perfect Binary Tree   Skewed Binary Tree

       [1]                      [1]                    [1]
      /   \                    /   \                     \
    [2]   [3]               [2]    [3]                   [2]
   /  \                    / \    /  \                      \
  [4] [5]                [4] [5] [6] [7]                   [3]
                                                             \
                                                             [4]
```

| 종류 | 조건 |
|------|------|
| **완전 이진 트리** | 마지막 레벨 제외 모두 채워지고, 마지막 레벨은 왼쪽부터 채움 |
| **포화 이진 트리** | 모든 레벨이 완전히 채워진 트리 (노드 수 = 2^h+1 - 1) |
| **편향 이진 트리** | 모든 노드가 한쪽 방향으로만 자식을 가짐 → 사실상 연결 리스트 |

#### 이진 트리의 성질

- 높이가 h인 이진 트리의 최대 노드 수: `2^(h+1) - 1`
- n개 노드를 가진 완전 이진 트리의 높이: `⌊log₂n⌋`
- 리프 노드 수(n₀)와 차수 2인 노드 수(n₂)의 관계: `n₀ = n₂ + 1`

---

### 2.2 트리 순회 (Tree Traversal)

```
        [1]
       /   \
     [2]   [3]
    / \      \
  [4] [5]   [6]
```

#### 전위 순회 (Preorder) — Root → Left → Right

```
방문 순서: 1 → 2 → 4 → 5 → 3 → 6
```

**활용**: 트리 복사, 직렬화(Serialize), 디렉토리 구조 출력

```python
def preorder(node):
    if not node:
        return
    print(node.val)        # 루트 먼저
    preorder(node.left)
    preorder(node.right)
```

#### 중위 순회 (Inorder) — Left → Root → Right

```
방문 순서: 4 → 2 → 5 → 1 → 3 → 6
```

**활용**: BST에서 정렬된 순서로 데이터 출력 (핵심!)

```python
def inorder(node):
    if not node:
        return
    inorder(node.left)
    print(node.val)        # 왼쪽 다 방문 후 루트
    inorder(node.right)
```

#### 후위 순회 (Postorder) — Left → Right → Root

```
방문 순서: 4 → 5 → 2 → 6 → 3 → 1
```

**활용**: 트리 삭제(자식 먼저 삭제), 수식 트리 계산, 디스크 사용량 계산

```python
def postorder(node):
    if not node:
        return
    postorder(node.left)
    postorder(node.right)
    print(node.val)        # 자식 모두 방문 후 루트
```

#### 레벨 순회 (Level-order / BFS)

```
방문 순서: 1 → 2 → 3 → 4 → 5 → 6
```

**활용**: 최단 경로, 레벨별 처리, 완전 이진 트리 검증

```python
from collections import deque

def level_order(root):
    if not root:
        return
    q = deque([root])
    while q:
        node = q.popleft()
        print(node.val)
        if node.left:  q.append(node.left)
        if node.right: q.append(node.right)
```

#### 순회 비교 요약

| 순회 | 순서 | 시간복잡도 | 공간복잡도 | 주요 활용 |
|------|------|-----------|-----------|----------|
| 전위 | Root→L→R | O(n) | O(h) | 직렬화, 복사 |
| 중위 | L→Root→R | O(n) | O(h) | BST 정렬 출력 |
| 후위 | L→R→Root | O(n) | O(h) | 삭제, 수식 계산 |
| 레벨 | BFS | O(n) | O(w) | 최단경로, 레벨별 처리 |

> h = 트리 높이, w = 트리 최대 너비

---

### 2.3 이진 탐색 트리 (BST, Binary Search Tree)

#### 정의

모든 노드에 대해:
- **왼쪽 서브트리**의 모든 값 < 현재 노드 값
- **오른쪽 서브트리**의 모든 값 > 현재 노드 값
- 중복 값은 허용하지 않음 (구현에 따라 다름)

```
        [8]
       /   \
     [3]   [10]
    / \       \
  [1] [6]    [14]
     / \     /
   [4] [7] [13]
```

중위 순회 결과: 1, 3, 4, 6, 7, 8, 10, 13, 14 → **정렬된 순서!**

#### 검색 연산

```python
def search(node, key):
    if not node or node.val == key:
        return node
    if key < node.val:
        return search(node.left, key)
    return search(node.right, key)
```

#### 삽입 연산

```python
def insert(node, key):
    if not node:
        return TreeNode(key)
    if key < node.val:
        node.left = insert(node.left, key)
    elif key > node.val:
        node.right = insert(node.right, key)
    return node
```

#### 삭제 연산 — 3가지 경우

```
Case 1: 리프 노드 삭제        Case 2: 자식 1개           Case 3: 자식 2개
  그냥 제거                    자식을 부모에 연결          중위 후속자로 대체

    [5]         [5]             [5]        [5]            [5]        [5]
   / \    →    /               / \    →   / \            / \    →   / \
  [3] [7]    [3]             [3] [7]    [4] [7]        [3] [7]   [4] [7]
                             /                         /
                           [4]                       [4]
  (7 삭제)                  (3 삭제, 4가 대체)         (3 삭제, 중위후속자 4가 대체)
```

```python
def delete(node, key):
    if not node:
        return node
    if key < node.val:
        node.left = delete(node.left, key)
    elif key > node.val:
        node.right = delete(node.right, key)
    else:
        if not node.left:
            return node.right
        if not node.right:
            return node.left
        # 자식 2개: 중위 후속자(오른쪽 서브트리의 최솟값)로 대체
        succ = node.right
        while succ.left:
            succ = succ.left
        node.val = succ.val
        node.right = delete(node.right, succ.val)
    return node
```

#### 시간복잡도

| 연산 | 평균 | 최악 |
|------|------|------|
| 검색 | O(log n) | O(n) |
| 삽입 | O(log n) | O(n) |
| 삭제 | O(log n) | O(n) |

> 최악: 편향 트리 (정렬된 데이터 순차 삽입 시 발생)

---

### 2.4 AVL 트리

자가 균형 이진 탐색 트리. 1962년 Adelson-Velsky, Landis가 발명.

#### 핵심 규칙

- **균형 인수(Balance Factor)** = 왼쪽 서브트리 높이 - 오른쪽 서브트리 높이
- 모든 노드의 균형 인수는 반드시 **{-1, 0, 1}** 중 하나
- |BF| ≥ 2 이면 **회전(Rotation)**으로 재균형

```
  균형 상태 (BF = -1, 0, 1)         불균형 상태 (BF = 2)

       [10] BF=1                      [10] BF=2
       /  \                           /
     [5]  [15] BF=0                 [5] BF=1
     /                              /
   [3] BF=0                      [3] BF=0
```

#### 4가지 회전

**LL 회전 (Left-Left) — 단순 우회전**

왼쪽 자식의 왼쪽에 삽입되어 불균형 발생 시:

```
불균형:          우회전 후:
    [30]            [20]
    /               /  \
  [20]           [10]  [30]
  /
[10]
```

**RR 회전 (Right-Right) — 단순 좌회전**

오른쪽 자식의 오른쪽에 삽입되어 불균형 발생 시:

```
불균형:          좌회전 후:
[10]                [20]
   \               /  \
   [20]         [10]  [30]
      \
      [30]
```

**LR 회전 (Left-Right) — 좌회전 후 우회전**

왼쪽 자식의 오른쪽에 삽입되어 불균형 발생 시:

```
불균형:       Step1 좌회전:     Step2 우회전:
   [30]          [30]             [20]
   /             /                /  \
 [10]          [20]            [10]  [30]
    \          /
    [20]     [10]
```

**RL 회전 (Right-Left) — 우회전 후 좌회전**

오른쪽 자식의 왼쪽에 삽입되어 불균형 발생 시:

```
불균형:       Step1 우회전:     Step2 좌회전:
[10]          [10]                [20]
   \             \               /  \
   [30]          [20]         [10]  [30]
   /                \
 [20]               [30]
```

#### 회전 판별 요약

| 불균형 유형 | BF(노드) | BF(자식) | 회전 |
|------------|----------|----------|------|
| LL | +2 | +1 또는 0 | 우회전 |
| RR | -2 | -1 또는 0 | 좌회전 |
| LR | +2 | -1 | 좌회전 → 우회전 |
| RL | -2 | +1 | 우회전 → 좌회전 |

#### AVL 삽입 구현

```python
class AVLNode:
    def __init__(self, val):
        self.val = val
        self.left = self.right = None
        self.height = 1

def height(n):
    return n.height if n else 0

def bf(n):
    return height(n.left) - height(n.right) if n else 0

def rotate_right(y):
    x = y.left
    y.left = x.right
    x.right = y
    y.height = 1 + max(height(y.left), height(y.right))
    x.height = 1 + max(height(x.left), height(x.right))
    return x

def rotate_left(x):
    y = x.right
    x.right = y.left
    y.left = x
    x.height = 1 + max(height(x.left), height(x.right))
    y.height = 1 + max(height(y.left), height(y.right))
    return y

def avl_insert(node, key):
    if not node:
        return AVLNode(key)
    if key < node.val:
        node.left = avl_insert(node.left, key)
    elif key > node.val:
        node.right = avl_insert(node.right, key)
    else:
        return node

    node.height = 1 + max(height(node.left), height(node.right))
    b = bf(node)

    if b > 1 and key < node.left.val:       # LL
        return rotate_right(node)
    if b < -1 and key > node.right.val:      # RR
        return rotate_left(node)
    if b > 1 and key > node.left.val:        # LR
        node.left = rotate_left(node.left)
        return rotate_right(node)
    if b < -1 and key < node.right.val:      # RL
        node.right = rotate_right(node.right)
        return rotate_left(node)
    return node
```

#### AVL 시간복잡도

| 연산 | 시간복잡도 |
|------|-----------|
| 검색 | O(log n) — 항상 보장 |
| 삽입 | O(log n) — 최대 2회 회전 |
| 삭제 | O(log n) — 최대 O(log n)회 회전 |

---

### 2.5 Red-Black 트리

자가 균형 이진 탐색 트리. AVL보다 느슨한 균형을 유지하여 삽입/삭제 시 회전 횟수가 적다.

#### 5가지 속성 (불변 조건)

1. 모든 노드는 **빨강(Red)** 또는 **검정(Black)**
2. **루트**는 항상 **검정**
3. 모든 **NIL(리프)**는 **검정** (NIL = 가상의 null 노드)
4. **빨강 노드의 자식**은 반드시 **검정** (빨강-빨강 연속 불가 = "No Double Red")
5. 임의의 노드에서 모든 리프까지의 경로에 포함된 **검정 노드 수가 동일** (Black Height)

```
        [13B]
       /     \
    [8R]     [17R]
    / \       / \
  [1B] [11B] [15B] [25B]
    \              /
    [6R]         [22R]
                    \
                    [27R]  ← 이 상태는 속성 4 위반! (수정 필요)

B = Black, R = Red
```

#### Black Height (흑색 높이)

- 특정 노드에서 리프(NIL)까지 경로의 검정 노드 수 (자신 제외)
- 속성 5에 의해 모든 경로의 Black Height가 동일
- n개 노드의 Red-Black 트리 높이: **최대 2·log₂(n+1)**

#### 삽입 규칙

새 노드는 항상 **빨강**으로 삽입 → 속성 위반 시 수정

**Case 1: 삼촌(Uncle)이 빨강 → 색상 변경(Recoloring)**

```
수정 전:                    수정 후:
      [G:B]                     [G:R]  ← 색 변경 (위로 전파)
     /    \                    /    \
   [P:R]  [U:R]             [P:B]  [U:B]
   /                         /
 [N:R] ← 새 노드           [N:R]

G=조부모, P=부모, U=삼촌, N=새 노드
부모와 삼촌을 검정으로, 조부모를 빨강으로 변경
→ 조부모에서 다시 위반 검사 (재귀적)
```

**Case 2: 삼촌이 검정 + 꺾인 형태(Triangle) → 회전 후 Case 3으로**

```
수정 전:                  회전 후 (Case 3 형태):
      [G:B]                    [G:B]
     /    \                   /    \
   [P:R]  [U:B]            [N:R]  [U:B]
      \                    /
      [N:R]              [P:R]

P의 오른쪽 자식이 N → P 기준 좌회전
```

**Case 3: 삼촌이 검정 + 일직선(Line) → 회전 + 색상 변경**

```
수정 전:                  수정 후:
      [G:B]                    [P:B]
     /    \                   /    \
   [P:R]  [U:B]            [N:R]  [G:R]
   /                                 \
 [N:R]                              [U:B]

G 기준 우회전 + P와 G 색상 교환
```

#### AVL vs Red-Black 비교

| 항목 | AVL | Red-Black |
|------|-----|-----------|
| 균형 기준 | BF ∈ {-1,0,1} (엄격) | Black Height 동일 (느슨) |
| 최대 높이 | ~1.44·log₂n | ~2·log₂n |
| 검색 속도 | 더 빠름 (높이 낮음) | 약간 느림 |
| 삽입/삭제 | 회전 많음 (최대 O(log n)) | 회전 적음 (최대 2~3회) |
| 적합한 용도 | 검색 빈도 높은 경우 | 삽입/삭제 빈도 높은 경우 |
| 실제 사용 | DB 인덱스 일부 | Java TreeMap, Linux CFS |

---

### 2.6 B-Tree 맛보기

> Day 38 (DB 인덱스)에서 상세히 다룸. 여기서는 개념만 소개.

- **다진 탐색 트리**: 하나의 노드에 여러 키를 저장, 2개 이상의 자식 가능
- **차수(Order) m인 B-Tree**: 각 노드는 최대 m-1개 키, 최대 m개 자식
- 모든 리프가 같은 레벨 → 완벽한 균형
- **디스크 I/O 최적화**: 노드 크기를 디스크 블록에 맞춤 → DB 인덱스의 표준

```
B-Tree (차수 3):

         [10 | 20]
        /    |    \
   [3|7]  [12|15]  [25|30]
```

| 트리 | 노드당 키 | 주요 용도 |
|------|----------|----------|
| BST/AVL/RB | 1개 | 메모리 내 탐색 |
| B-Tree | 여러 개 | 디스크 기반 DB 인덱스 |
| B+Tree | 여러 개 (리프에 데이터) | MySQL InnoDB 등 |

---

## 3. 예시 및 시각화

### 3.1 BST 삽입 과정 시각화

삽입 순서: `8, 3, 10, 1, 6, 14, 4, 7, 13`

```
Step 1: 8              Step 2: 8           Step 3: 8
                              /                   / \
                            3                   3   10

Step 4: 8              Step 5: 8            Step 6:    8
       / \                   / \                      / \
      3   10               3   10                   3   10
     /                    / \                      / \    \
    1                    1   6                    1   6   14

Step 7:    8           Step 8:    8          Step 9(최종):
          / \                   / \                8
        3   10               3   10              / \
       / \    \             / \    \            3    10
      1   6   14           1   6   14          / \     \
         /                  / \   /           1   6    14
        4                  4   7 13              / \   /
                                               4   7 13
```

### 3.2 편향 트리 발생 시나리오

삽입 순서: `1, 2, 3, 4, 5` (정렬된 데이터)

```
[1]
  \
  [2]
    \
    [3]
      \
      [4]
        \
        [5]

높이 = 4 (노드 수 - 1)
검색 시간: O(n) — 연결 리스트와 동일!
```

같은 데이터를 균형 있게 삽입하면:

```
      [3]
     /   \
   [2]   [4]
   /       \
  [1]      [5]

높이 = 2
검색 시간: O(log n)
```

### 3.3 AVL 회전 과정 단계별 시각화

삽입 순서: `1, 2, 3, 4, 5, 6, 7`

```
Step 1: [1]

Step 2: [1]          Step 3 (삽입 3 → RR 불균형):
          \
          [2]           [1] BF=-2        좌회전→     [2]
                          \                         / \
                          [2] BF=-1               [1] [3]
                            \
                            [3]

Step 4 (삽입 4):        Step 5 (삽입 5 → RR 불균형):

     [2]                    [2]  BF=-2
    / \                    / \
  [1] [3]               [1] [3] BF=-2
        \                       \
        [4]                     [4] BF=-1
                                   \
                                   [5]

  [4]에서 RR → 좌회전:     [2]에서 재균형:

     [2]                       [4]
    / \                       /   \
  [1] [4]                   [2]   [5]
     / \                   / \
    [3] [5]              [1] [3]

Step 6 (삽입 6):          Step 7 (삽입 7 → RR):

       [4]                      [4]
      /   \                    /   \
    [2]   [5]               [2]   [6]
   / \      \              / \   / \
  [1] [3]   [6]         [1] [3][5] [7]

최종 결과: 높이 2의 균형 트리 (편향 없이 7개 노드 저장)
```

### 3.4 Red-Black 삽입 과정 시각화

삽입 순서: `10, 20, 30, 15`

```
Step 1: [10:B]          ← 루트는 항상 Black

Step 2: [10:B]          ← 부모가 Black이면 위반 없음
           \
          [20:R]

Step 3 (삽입 30 → Double Red, 삼촌=NIL=Black → Case 3):

  [10:B]                좌회전 + 색변경:     [20:B]
     \                                      /    \
    [20:R]                               [10:R] [30:R]
       \
      [30:R]  ← 위반!

Step 4 (삽입 15 → Double Red, 삼촌=30:R → Case 1 Recoloring):

     [20:B]              색변경:           [20:B]
    /    \                                /    \
  [10:R] [30:R]                        [10:B] [30:B]
     \                                    \
    [15:R] ← 위반!                       [15:R]

삼촌이 Red → 부모와 삼촌을 Black, 조부모를 Red로
조부모가 루트이므로 다시 Black으로 유지
```

---

## 4. CS에서의 활용

### 4.1 DB 인덱스 (B-Tree / B+Tree)

- MySQL InnoDB: **B+Tree** 기반 인덱스
- 디스크 블록 단위 읽기에 최적화
- 범위 검색(Range Query)에 효율적 (B+Tree의 리프 연결 리스트)
- Day 38에서 상세히 다룸

### 4.2 Java TreeMap / TreeSet (Red-Black Tree)

```java
TreeMap<String, Integer> map = new TreeMap<>();
// 내부적으로 Red-Black Tree 사용
// 키가 정렬된 상태 유지
// get/put/remove: O(log n) 보장
```

- `java.util.TreeMap`, `java.util.TreeSet`
- C++ `std::map`, `std::set`도 보통 Red-Black Tree

### 4.3 파일 시스템

- Linux ext4: **extent tree** (B-Tree 변형)로 파일 블록 관리
- NTFS: **B+Tree**로 디렉토리 인덱싱
- ZFS, Btrfs: B-Tree 기반 Copy-on-Write 구조

### 4.4 컴파일러 AST (Abstract Syntax Tree)

```
소스코드: a = b + c * 2

        [=]
       /   \
     [a]   [+]
          /   \
        [b]   [*]
             /   \
           [c]   [2]
```

- 구문 분석(Parsing) 결과를 트리로 표현
- 후위 순회로 코드 생성, 최적화 수행

### 4.5 기타 활용

| 분야 | 트리 종류 | 용도 |
|------|----------|------|
| Linux 스케줄러 (CFS) | Red-Black | 프로세스 스케줄링 |
| 네트워크 라우팅 | Trie (트라이) | IP 주소 매칭 |
| 압축 (Huffman) | 이진 트리 | 빈도 기반 인코딩 |
| 게임 AI | 탐색 트리 | 의사결정 (Minimax) |

---

## 5. 면접 질문 & 답변

### Q1. BST에서 삭제 연산 시 자식이 2개인 노드를 어떻게 처리하는가?

**A1.**
자식이 2개인 노드를 삭제할 때는 **중위 후속자(Inorder Successor)** 또는 **중위 선행자(Inorder Predecessor)**로 대체한다.

- **중위 후속자**: 오른쪽 서브트리에서 가장 작은 값 (오른쪽으로 간 뒤 왼쪽 끝까지)
- **중위 선행자**: 왼쪽 서브트리에서 가장 큰 값 (왼쪽으로 간 뒤 오른쪽 끝까지)

대체 후 중위 후속자/선행자 노드를 재귀적으로 삭제한다. 이 노드는 자식이 최대 1개이므로 간단히 처리된다. 이 방식으로 BST 속성(왼쪽 < 루트 < 오른쪽)이 유지된다.

### Q2. AVL 트리와 Red-Black 트리 중 어떤 상황에서 어떤 것을 선택해야 하는가?

**A2.**

- **검색이 빈번한 경우 → AVL**: 더 엄격한 균형(높이 차이 ≤ 1)으로 트리 높이가 낮아 검색이 빠르다.
- **삽입/삭제가 빈번한 경우 → Red-Black**: 느슨한 균형으로 재균형 시 회전 횟수가 적다(삽입 시 최대 2회, 삭제 시 최대 3회). AVL은 삭제 시 루트까지 O(log n)회 회전이 필요할 수 있다.

실무에서는 Red-Black이 더 널리 사용된다(Java TreeMap, C++ std::map, Linux CFS). 이는 대부분의 실제 워크로드에서 삽입/삭제가 검색과 혼합되어 발생하기 때문이다.

### Q3. 이진 트리의 높이를 구하는 알고리즘과 시간복잡도는?

**A3.**

```python
def tree_height(node):
    if not node:
        return -1  # 빈 트리 높이 = -1 (간선 기준)
    return 1 + max(tree_height(node.left), tree_height(node.right))
```

- **시간복잡도**: O(n) — 모든 노드를 한 번씩 방문
- **공간복잡도**: O(h) — 재귀 호출 스택 (h = 트리 높이, 최악 O(n))

후위 순회 방식으로 동작한다. 왼쪽/오른쪽 서브트리 높이를 먼저 구한 뒤, 큰 값에 1을 더한다. 이 함수를 활용하면 AVL의 균형 인수(BF)도 계산할 수 있다: `BF = height(left) - height(right)`.

---

## 6. 핵심 질문에 대한 답변

> **BST가 최악 O(n)이 되는 경우와 균형 트리가 이를 어떻게 해결하는가?**

### 편향 발생 원리

BST는 삽입 순서에 따라 구조가 결정된다. **정렬된 데이터**(1, 2, 3, 4, 5)를 순차 삽입하면:

```
[1] → [1] → [1] → [1] → [1]
       \      \      \      \
       [2]    [2]    [2]    [2]
                \      \      \
                [3]    [3]    [3]
                        \      \
                        [4]    [4]
                                \
                                [5]
```

모든 노드가 오른쪽으로만 연결 → **연결 리스트와 동일한 구조**
- 높이 = n - 1
- 검색/삽입/삭제 모두 O(n)

역순(5, 4, 3, 2, 1)도 마찬가지로 왼쪽 편향이 발생한다.

### AVL의 해결 방식 — 엄격한 균형

- 삽입/삭제 후 **모든 노드의 BF를 검사**
- |BF| ≥ 2이면 즉시 **회전**으로 재균형
- 높이를 항상 **~1.44·log₂n** 이하로 유지
- 장점: 검색이 매우 빠름
- 단점: 삭제 시 루트까지 연쇄 회전 가능 → 쓰기 비용 높음

### Red-Black의 해결 방식 — 느슨한 균형

- 5가지 색상 속성으로 **간접적 균형** 유지
- 가장 긴 경로 ≤ 가장 짧은 경로 × 2 (Black Height 속성)
- 높이를 항상 **~2·log₂n** 이하로 유지
- 삽입 시 최대 **2회 회전**, 삭제 시 최대 **3회 회전**
- 장점: 삽입/삭제가 빠름 (회전 횟수 상수)
- 단점: AVL보다 높이가 높아 검색이 약간 느림

### 결론

| | BST (편향) | AVL | Red-Black |
|---|-----------|-----|-----------|
| 높이 | O(n) | O(1.44·log n) | O(2·log n) |
| 검색 | O(n) | O(log n) ★ | O(log n) |
| 삽입 회전 | 없음 | 최대 2회 | 최대 2회 |
| 삭제 회전 | 없음 | 최대 O(log n)회 | 최대 3회 ★ |
| 실무 선택 | ✗ | 읽기 중심 | 범용 ★ |

균형 트리는 **"삽입 시 약간의 추가 비용(회전)을 지불하여, 모든 연산에서 O(log n)을 보장"**하는 트레이드오프 전략이다.

---

> 📌 다음: Day 13에서 계속
