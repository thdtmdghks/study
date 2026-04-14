# Day 16 - 알고리즘: 정렬 (Quick, Merge, Counting, 안정성)

> **커리큘럼 연결**: Day 5에서 학습한 캐시 지역성(Cache Locality)이 Quick Sort의 실전 성능 우위를 설명하는 핵심 열쇠입니다.

---

## 1. 핵심 질문

> **Quick Sort의 최악 시간복잡도가 O(n²)인데, 왜 실전에서 가장 많이 쓰이는가?**

이 질문에 대한 답은 문서 마지막 섹션 6에서 상세히 다룹니다. 핵심 키워드:
- 캐시 지역성 (Day 5 복습)
- In-place 동작
- 평균 O(n log n)의 작은 상수 계수
- 피벗 선택 전략으로 최악 회피

---

## 2. 개념 설명

### 2.1 비교 기반 정렬의 하한: Ω(n log n) 증명

**결정 트리(Decision Tree) 모델:**

n개 원소의 모든 순열 = n!가지. 비교 기반 정렬은 각 비교마다 이진 분기를 하므로 결정 트리의 리프 노드 ≥ n!개.

```
높이 h인 이진 트리의 최대 리프 수 = 2^h
따라서: 2^h ≥ n!
       h ≥ log₂(n!)
       h ≥ n log₂n - n log₂e  (스털링 근사)
       h = Ω(n log n)
```

**n=3일 때 결정 트리 예시 (원소 a, b, c):**

```
              [a < b?]
             /        \
          Yes          No
         /                \
     [b < c?]          [a < c?]
     /     \            /     \
   Yes     No        Yes      No
   /         \        /         \
 (a,b,c)  [a<c?]  (b,a,c)   [b<c?]
           /   \              /   \
         Yes   No          Yes    No
         /       \          /       \
      (a,c,b) (c,a,b)  (b,c,a) (c,b,a)
```

> 리프 = 3! = 6개, 트리 높이 = 3 ≥ ⌈log₂6⌉ = 3 ✅

**결론**: 어떤 비교 기반 정렬도 최악의 경우 Ω(n log n) 비교가 필요하다. Counting Sort, Radix Sort 등은 비교를 하지 않으므로 이 하한을 우회한다.

---

### 2.2 Quick Sort

**핵심 아이디어**: 피벗을 기준으로 파티션(작은 것 왼쪽, 큰 것 오른쪽) → 재귀

```python
def quicksort(arr, lo, hi):
    if lo < hi:
        p = partition(arr, lo, hi)
        quicksort(arr, lo, p - 1)
        quicksort(arr, p + 1, hi)

def partition(arr, lo, hi):
    pivot = arr[hi]
    i = lo - 1
    for j in range(lo, hi):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i + 1], arr[hi] = arr[hi], arr[i + 1]
    return i + 1
```

#### 피벗 선택 전략

| 전략 | 설명 | 최악 회피 |
|------|------|-----------|
| 첫 번째/마지막 원소 | 구현 간단 | ❌ 정렬된 입력에 O(n²) |
| 랜덤 선택 | `pivot = arr[random(lo, hi)]` | ✅ 확률적으로 회피 |
| Median-of-Three | 첫/중간/마지막 중 중앙값 | ✅ 실전에서 가장 효과적 |

#### 복잡도 분석

| 케이스 | 시간 | 조건 |
|--------|------|------|
| 최선 | O(n log n) | 매번 균등 분할 |
| 평균 | O(n log n) | 랜덤 입력 |
| 최악 | O(n²) | 매번 편향 분할 (정렬된 배열 + 첫번째 피벗) |

- **공간복잡도**: O(log n) 평균 (재귀 스택), O(n) 최악
- **안정성**: ❌ 불안정 (파티션 과정에서 동일 키의 상대 순서 보장 안됨)

---

### 2.3 Merge Sort

**핵심 아이디어**: 분할 → 재귀 정렬 → 병합

```python
def mergesort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = mergesort(arr[:mid])
    right = mergesort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:  # <= 로 안정성 보장
            result.append(left[i]); i += 1
        else:
            result.append(right[j]); j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

**복잡도:**
- 시간: **항상 O(n log n)** (최선 = 평균 = 최악)
- 공간: **O(n)** — 병합 시 임시 배열 필요
- **안정성**: ✅ 안정 (`<=` 비교로 동일 키 순서 유지)

**Quick Sort와의 핵심 차이:**
- Merge Sort는 **분할이 단순**(반으로 나눔), **병합이 복잡**
- Quick Sort는 **분할이 복잡**(파티션), **병합이 불필요**

---

### 2.4 Counting Sort

**조건**: 정수 키, 범위 k가 제한적일 때 (k = O(n))

```python
def counting_sort(arr, max_val):
    count = [0] * (max_val + 1)
    for x in arr:
        count[x] += 1
    for i in range(1, len(count)):
        count[i] += count[i - 1]  # 누적합
    output = [0] * len(arr)
    for x in reversed(arr):  # 역순 순회로 안정성 보장
        output[count[x] - 1] = x
        count[x] -= 1
    return output
```

- 시간: **O(n + k)**
- 공간: **O(n + k)**
- **안정성**: ✅ 안정 (역순 순회 시)
- **제약**: 키가 음이 아닌 정수이고 범위 k가 합리적이어야 함

---

### 2.5 Radix Sort & Bucket Sort

**Radix Sort:**
- 각 자릿수별로 안정 정렬(보통 Counting Sort)을 반복 적용
- **LSD(Least Significant Digit)**: 낮은 자리부터 → 가장 일반적
- **MSD(Most Significant Digit)**: 높은 자리부터 → 문자열 정렬에 유용
- 시간: **O(d × (n + k))**, d = 자릿수, k = 기수(보통 10)
- 공간: O(n + k)

```
예: [170, 45, 75, 90, 802, 24, 2, 66]

1의 자리 정렬: [170, 90, 802, 2, 24, 45, 75, 66]
10의 자리 정렬: [802, 2, 24, 45, 66, 170, 75, 90]
100의 자리 정렬: [2, 24, 45, 66, 75, 90, 170, 802]
```

**Bucket Sort:**
- 데이터를 균등 분포 가정하에 버킷으로 분배 → 각 버킷 내부 정렬 → 합치기
- 평균 **O(n)**, 최악 O(n²) (모든 원소가 한 버킷에 집중)
- 실수(float) 범위 [0, 1) 정렬에 특히 유용

---

### 2.6 안정 정렬 (Stable Sort)

**정의**: 동일한 키를 가진 원소들의 **상대적 순서**가 정렬 후에도 유지되는 정렬

```
입력: [(Kim, 25), (Lee, 30), (Park, 25)]
나이 기준 정렬 시:

✅ 안정 정렬:   [(Kim, 25), (Park, 25), (Lee, 30)]  ← Kim이 Park보다 앞 유지
❌ 불안정 정렬: [(Park, 25), (Kim, 25), (Lee, 30)]  ← 순서 보장 안됨
```

**왜 중요한가?**
1. **다중 키 정렬**: 먼저 이름순 → 나이순 정렬 시, 안정 정렬이면 같은 나이 내에서 이름순 유지
2. **DB ORDER BY**: `ORDER BY col1, col2` 구현의 기반
3. **UI 테이블 정렬**: 사용자가 여러 컬럼을 순차적으로 클릭할 때 기대하는 동작
4. **Radix Sort의 전제**: 각 자릿수 정렬이 안정해야 전체 결과가 올바름

**각 정렬의 안정성 정리:**

| 알고리즘 | 안정성 | 이유 |
|----------|--------|------|
| Bubble Sort | ✅ | 인접 원소만 교환, 같으면 교환 안함 |
| Insertion Sort | ✅ | 같은 키는 이동하지 않음 |
| Merge Sort | ✅ | 병합 시 `<=` 비교로 왼쪽 우선 |
| Quick Sort | ❌ | 파티션에서 원거리 교환 발생 |
| Heap Sort | ❌ | 힙 구조 재배치에서 순서 깨짐 |
| Selection Sort | ❌ | 최솟값과 교환 시 순서 깨짐 |
| Counting Sort | ✅ | 역순 순회로 보장 |
| Radix Sort | ✅ | 안정 정렬(Counting Sort) 기반 |

---

### 2.7 정렬 알고리즘 종합 비교표

| 알고리즘 | 최선 | 평균 | 최악 | 공간 | 안정 | 비교기반 | 핵심 특징 |
|----------|------|------|------|------|------|----------|-----------|
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | ✅ | 캐시 친화적, in-place |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | ✅ | 항상 일정한 성능 보장 |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | ✅ | in-place, 최악 보장 |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(n+k) | ✅ | ❌ | 정수, 범위 제한 필요 |
| Radix Sort | O(dn) | O(dn) | O(dn) | O(n+k) | ✅ | ❌ | 자릿수 d 고정 시 선형 |
| Bucket Sort | O(n) | O(n) | O(n²) | O(n+k) | ✅ | ❌ | 균등 분포 가정 |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | ✅ | ✅ | 소규모/거의 정렬된 데이터 최적 |

---

## 3. 예시 및 시각화

### 3.1 Quick Sort 파티션 과정 시각화

배열 `[8, 3, 1, 7, 0, 10, 2]`, 피벗 = 마지막 원소 `2`

```
초기:  [8, 3, 1, 7, 0, 10, 2]   pivot=2, i=-1
                                  ↑j

j=0: arr[0]=8 > 2  → skip
      [8, 3, 1, 7, 0, 10, 2]   i=-1

j=1: arr[1]=3 > 2  → skip
      [8, 3, 1, 7, 0, 10, 2]   i=-1

j=2: arr[2]=1 ≤ 2  → i=0, swap(arr[0], arr[2])
      [1, 3, 8, 7, 0, 10, 2]   i=0

j=3: arr[3]=7 > 2  → skip

j=4: arr[4]=0 ≤ 2  → i=1, swap(arr[1], arr[4])
      [1, 0, 8, 7, 3, 10, 2]   i=1

j=5: arr[5]=10 > 2 → skip

최종: swap(arr[i+1], arr[hi]) → swap(arr[2], arr[6])
      [1, 0, 2, 7, 3, 10, 8]
             ↑ 피벗 위치 = 2

결과: [1, 0] | 2 | [7, 3, 10, 8]
      < pivot   =   > pivot
```

---

### 3.2 Merge Sort 병합 과정 시각화

배열 `[38, 27, 43, 3, 9, 82, 10]`

```
분할 단계:
[38, 27, 43, 3, 9, 82, 10]
├── [38, 27, 43, 3]
│   ├── [38, 27]
│   │   ├── [38]
│   │   └── [27]
│   └── [43, 3]
│       ├── [43]
│       └── [3]
└── [9, 82, 10]
    ├── [9, 82]
    │   ├── [9]
    │   └── [82]
    └── [10]

병합 단계 (아래에서 위로):
[38] + [27] → merge → [27, 38]
  비교: 38 vs 27 → 27 먼저

[43] + [3]  → merge → [3, 43]
  비교: 43 vs 3  → 3 먼저

[27, 38] + [3, 43] → merge → [3, 27, 38, 43]
  비교: 27 vs 3  → 3
  비교: 27 vs 43 → 27
  비교: 38 vs 43 → 38
  나머지: 43

[9] + [82] → merge → [9, 82]
[9, 82] + [10] → merge → [9, 10, 82]

최종 병합:
[3, 27, 38, 43] + [9, 10, 82] → [3, 9, 10, 27, 38, 43, 82] ✅
```

---

### 3.3 Counting Sort 과정 시각화

배열 `[4, 2, 2, 8, 3, 3, 1]`, max_val = 8

```
Step 1: 카운트 배열 생성
index:  0  1  2  3  4  5  6  7  8
count: [0, 1, 2, 2, 1, 0, 0, 0, 1]
        ↑  ↑  ↑  ↑  ↑           ↑
       0개 1개 2개 2개 1개        1개

Step 2: 누적합 계산
index:  0  1  2  3  4  5  6  7  8
count: [0, 1, 3, 5, 6, 6, 6, 6, 7]
              ↑ "2 이하 원소가 3개" → 2는 인덱스 2까지 차지

Step 3: 역순 순회하며 배치 (안정성 보장)
원본 역순: 1, 3, 3, 8, 2, 2, 4

x=1: count[1]=1 → output[0]=1, count[1]=0
x=3: count[3]=5 → output[4]=3, count[3]=4
x=3: count[3]=4 → output[3]=3, count[3]=3  ← 같은 3이 앞에 배치 (안정!)
x=8: count[8]=7 → output[6]=8, count[8]=6
x=2: count[2]=3 → output[2]=2, count[2]=2
x=2: count[2]=2 → output[1]=2, count[2]=1
x=4: count[4]=6 → output[5]=4, count[4]=5

결과: [1, 2, 2, 3, 3, 4, 8] ✅
```

---

### 3.4 안정성이 중요한 실무 시나리오

**시나리오: 전자상거래 상품 정렬**

```
원본 데이터 (등록순):
1. (운동화A, ₩50,000, 평점 4.5)
2. (운동화B, ₩50,000, 평점 4.2)
3. (운동화C, ₩30,000, 평점 4.5)
4. (운동화D, ₩30,000, 평점 4.8)

요구사항: "가격 오름차순, 같은 가격이면 등록순 유지"

✅ 안정 정렬 결과 (기대하는 결과):
1. (운동화C, ₩30,000) ← 등록순 유지
2. (운동화D, ₩30,000)
3. (운동화A, ₩50,000) ← 등록순 유지
4. (운동화B, ₩50,000)

❌ 불안정 정렬 결과 (예측 불가):
1. (운동화D, ₩30,000) ← 순서 뒤바뀜!
2. (운동화C, ₩30,000)
3. (운동화B, ₩50,000) ← 순서 뒤바뀜!
4. (운동화A, ₩50,000)
```

**시나리오: 다중 키 정렬 (2단계)**

```
1단계: 이름순 정렬 (안정 정렬 사용)
→ [Alice(25), Bob(30), Charlie(25), Dave(25)]

2단계: 나이순 정렬 (안정 정렬 사용)
→ [Alice(25), Charlie(25), Dave(25), Bob(30)]
   ↑ 같은 나이 25 내에서 이름순(1단계 결과) 유지!

만약 2단계에서 불안정 정렬을 사용하면:
→ [Dave(25), Alice(25), Charlie(25), Bob(30)]  ← 이름순 깨짐
```

---

## 4. CS 활용

### 4.1 언어별 내장 정렬 알고리즘

| 언어/런타임 | 알고리즘 | 안정성 | 특징 |
|-------------|----------|--------|------|
| Python (`sorted`, `list.sort`) | **TimSort** | ✅ | Merge Sort + Insertion Sort 하이브리드 |
| Java (객체 배열) | **TimSort** | ✅ | Java 7부터 도입 |
| Java (기본형 배열) | **Dual-Pivot Quick Sort** | ❌ | 기본형은 안정성 불필요 |
| C++ (`std::sort`) | **IntroSort** | ❌ | Quick Sort + Heap Sort + Insertion Sort |
| C++ (`std::stable_sort`) | **TimSort 변형** | ✅ | 안정성 필요 시 명시적 사용 |
| Go (`sort.Sort`) | **IntroSort 변형** | ❌ | pdqsort (Pattern-Defeating QuickSort) |
| JavaScript (V8) | **TimSort** | ✅ | Chrome/Node.js |

**TimSort 핵심 아이디어:**
- 실제 데이터는 부분적으로 정렬된 "run"이 존재한다는 관찰에 기반
- 자연적 run을 탐지 → Insertion Sort로 run 확장 → Merge Sort로 run 병합
- 최선 O(n), 평균/최악 O(n log n)

**IntroSort 핵심 아이디어:**
- Quick Sort로 시작 → 재귀 깊이가 2·log₂n을 초과하면 Heap Sort로 전환
- 파티션 크기가 16 이하이면 Insertion Sort 사용
- 최악 O(n log n) 보장하면서 Quick Sort의 평균 성능 유지

### 4.2 DB ORDER BY와 정렬

```sql
SELECT * FROM employees ORDER BY department, salary DESC;
```

- DB 엔진은 내부적으로 안정 정렬 또는 다중 키 비교를 사용
- **인덱스가 있는 경우**: 정렬 없이 인덱스 순서로 반환 (O(1) 추가 비용)
- **인덱스가 없는 경우**: `filesort` 발생 → 메모리 내 Quick Sort 또는 외부 정렬
- MySQL의 `sort_buffer_size` 초과 시 디스크 기반 외부 정렬로 전환

### 4.3 외부 정렬 (External Sort)

메모리에 다 올릴 수 없는 대용량 데이터 정렬 시 사용.

```
[디스크의 100GB 데이터]
        ↓
Step 1: 청크 분할 (메모리 크기만큼, 예: 1GB씩)
        ↓
Step 2: 각 청크를 메모리에서 정렬 (Quick Sort 등)
        → 100개의 정렬된 청크 파일 생성
        ↓
Step 3: K-way Merge (k=100)
        → 각 청크에서 최솟값을 Min-Heap으로 관리
        → 하나씩 꺼내며 최종 정렬 파일 작성
        ↓
[정렬된 100GB 데이터]
```

- **핵심**: Merge Sort의 병합 단계를 디스크 I/O에 최적화
- **시간**: O(n log n) (I/O 횟수 기준으로는 O((n/B) · log_{M/B}(n/B)), B=블록크기, M=메모리)
- **활용**: Hadoop MapReduce의 Shuffle & Sort, DB의 대규모 ORDER BY

---

## 5. 면접 질문 & 답변

### Q1. "100만 개의 정수(범위 0~999)를 정렬하는 가장 효율적인 방법은?"

**모범 답변:**

Counting Sort를 사용합니다.

- 키가 정수이고 범위 k=1000으로 제한적이므로 Counting Sort의 조건에 완벽히 부합합니다.
- 시간복잡도: O(n + k) = O(1,000,000 + 1,000) ≈ O(n)
- 비교 기반 정렬의 하한 Ω(n log n)보다 빠릅니다.
- 비교 기반 정렬(Quick Sort 등)을 사용하면 O(n log n) ≈ 2천만 연산이지만, Counting Sort는 약 100만 연산으로 끝납니다.

**추가 포인트**: 만약 범위가 0~10억이라면 Counting Sort는 메모리 낭비가 심하므로, Radix Sort(O(d·n), d=10)나 Quick Sort가 더 적합합니다.

---

### Q2. "Quick Sort가 불안정한데, 안정하게 만들 수 있는가?"

**모범 답변:**

가능하지만 트레이드오프가 있습니다.

1. **인덱스 태깅**: 각 원소에 원래 인덱스를 붙여 `(value, index)` 쌍으로 정렬. 같은 value면 index로 비교.
   - 단점: 추가 공간 O(n), 비교 비용 증가
2. **Linked List 기반 파티션**: 포인터 조작으로 안정성 유지 가능
   - 단점: 캐시 지역성 상실 → Quick Sort의 핵심 장점 소멸
3. **실무적 결론**: 안정성이 필요하면 Quick Sort를 안정하게 만드는 것보다 **Merge Sort나 TimSort를 사용**하는 것이 합리적. Python/Java가 이 선택을 한 이유.

---

### Q3. "10억 개의 레코드를 8GB RAM 머신에서 정렬해야 한다면?"

**모범 답변:**

외부 정렬(External Sort)을 사용합니다.

1. **분할**: 데이터를 메모리에 들어가는 크기(예: 4GB)의 청크로 나눔
2. **내부 정렬**: 각 청크를 메모리에서 Quick Sort/TimSort로 정렬 후 디스크에 저장
3. **K-way Merge**: 모든 정렬된 청크를 Min-Heap 기반 K-way merge로 병합
   - 각 청크에서 버퍼만큼만 읽어 메모리 사용량 제어

**최적화 포인트:**
- 순차 I/O 최대화 (랜덤 I/O 최소화)
- 더블 버퍼링으로 I/O와 CPU 연산 오버랩
- 이것이 Hadoop MapReduce의 Shuffle & Sort 단계의 원리

---

## 6. 핵심 질문 답변: Quick Sort가 실전에서 가장 빠른 이유

> Day 5에서 학습한 캐시 지역성을 떠올리며 읽어보세요.

### 6.1 캐시 지역성 (Cache Locality) — Day 5 연결

Day 5에서 배운 핵심: CPU는 메모리 접근 시 캐시 라인(보통 64바이트) 단위로 데이터를 가져온다. **연속된 메모리를 순차 접근하면 캐시 히트율이 극대화**된다.

```
Quick Sort의 메모리 접근 패턴:
┌─────────────────────────────────┐
│ [3, 1, 4, 1, 5, 9, 2, 6, 5, 3] │  ← 연속 배열
│  → → → → → → → → → →          │  ← 파티션: 순차 스캔
│  i→              ←j             │  ← 양쪽에서 접근해도 연속 메모리
└─────────────────────────────────┘
캐시 라인 1개에 여러 원소 포함 → 캐시 히트!

Merge Sort의 메모리 접근 패턴:
┌──────────────┐  ┌──────────────┐
│ left 배열     │  │ right 배열    │  ← 별도 할당된 임시 배열
│  →            │  │  →            │  ← 두 배열을 번갈아 접근
└──────────────┘  └──────────────┘
                  ↓
┌──────────────────────────────┐
│ output 배열                   │  ← 또 다른 메모리 영역
└──────────────────────────────┘
3개 메모리 영역을 번갈아 접근 → 캐시 미스 증가!
```

**정량적 차이**: 실측에서 Quick Sort는 Merge Sort 대비 캐시 미스가 약 2~3배 적다.

### 6.2 In-place 동작

| | Quick Sort | Merge Sort |
|---|---|---|
| 추가 메모리 | O(log n) 스택만 | O(n) 임시 배열 |
| 메모리 할당 | 없음 | 매 병합마다 `malloc`/`new` |
| 메모리 해제 | 없음 | 매 병합마다 `free`/`delete` |

- 메모리 할당/해제는 시스템 콜을 수반할 수 있어 **숨겨진 비용**이 큼
- Quick Sort는 원본 배열 위에서 swap만 하므로 이 비용이 0

### 6.3 평균 성능의 상수 계수

둘 다 O(n log n)이지만 상수가 다르다:

```
Quick Sort 평균 비교 횟수: ≈ 1.39 × n × log₂n
Merge Sort 비교 횟수:      ≈ 1.00 × n × log₂n  (비교는 적음)

하지만 총 연산(비교 + 이동 + 메모리 접근)을 합산하면:
Quick Sort: swap 횟수가 적고, 메모리 접근이 캐시 친화적
Merge Sort: 비교는 적지만, 복사 연산 2n회(임시→원본), 캐시 미스 다수

실측 결과: Quick Sort가 Merge Sort보다 2~3배 빠른 경우가 흔함
```

### 6.4 피벗 전략으로 최악 회피

이론적 O(n²)는 실전에서 거의 발생하지 않는다:

1. **Median-of-Three**: 첫/중간/마지막 원소의 중앙값 → 정렬된 입력에서도 균등 분할
2. **랜덤 피벗**: 적대적 입력에도 기대값 O(n log n)
3. **IntroSort**: 재귀 깊이 초과 시 Heap Sort로 전환 → O(n log n) 최악 보장

### 6.5 종합 비교: Quick Sort vs Merge Sort

```
                    Quick Sort          Merge Sort
                    ──────────          ──────────
시간 (평균)         O(n log n)          O(n log n)
시간 (최악)         O(n²) *회피가능     O(n log n)
공간                O(log n)            O(n)
캐시 지역성         ★★★★★              ★★☆☆☆
메모리 할당         없음                빈번
안정성              ❌                  ✅
상수 계수           작음                큼 (복사 비용)
실측 속도           ★★★★★              ★★★☆☆

결론:
├─ 범용 정렬 (안정성 불필요) → Quick Sort (또는 IntroSort)
├─ 안정성 필요              → Merge Sort (또는 TimSort)
├─ 최악 보장 + in-place     → Heap Sort
└─ 정수/제한 범위           → Counting/Radix Sort
```

> **Day 5 연결 핵심**: Quick Sort의 승리는 알고리즘 복잡도(Big-O)만으로는 설명할 수 없다. **하드웨어 수준의 캐시 계층 구조**를 이해해야 비로소 "왜 O(n²) 가능성이 있는 알고리즘이 실전 왕인가"를 설명할 수 있다. 이것이 Day 5 캐시 지역성 학습이 알고리즘 선택에 직결되는 이유이다.

---

## 체크리스트

- [ ] 비교 기반 정렬의 Ω(n log n) 하한을 결정 트리로 설명할 수 있다
- [ ] Quick Sort 파티션을 손으로 시뮬레이션할 수 있다
- [ ] Merge Sort의 병합 과정을 구현할 수 있다
- [ ] Counting Sort의 조건과 동작 원리를 설명할 수 있다
- [ ] 안정 정렬의 정의와 중요성을 실무 예시로 설명할 수 있다
- [ ] Quick Sort가 Merge Sort보다 실전에서 빠른 이유를 캐시 지역성으로 설명할 수 있다
- [ ] TimSort, IntroSort의 설계 철학을 설명할 수 있다
- [ ] 외부 정렬의 필요성과 동작 원리를 설명할 수 있다
