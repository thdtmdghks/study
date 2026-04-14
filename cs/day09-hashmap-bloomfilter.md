# Day 9 - 자료구조: HashMap (해시 충돌, 리사이징), Bloom Filter

> 📅 71일 CS 스터디 커리큘럼 | Day 2(확률/통계)의 연장선 — Bloom Filter 오탐률 분석에 확률 개념 적용

---

## 1. 핵심 질문

> **HashMap이 O(1)이 아니게 되는 조건은?**

> **Bloom Filter는 왜 false negative가 없는가?**

HashMap은 "평균 O(1)"이라고 알려져 있지만, 특정 조건에서 O(n)까지 퇴화할 수 있다. 어떤 조건에서 이런 일이 발생하며, 이를 방지하기 위한 메커니즘은 무엇인가?

Bloom Filter는 "있다"고 답했을 때 틀릴 수 있지만(false positive), "없다"고 답했을 때는 절대 틀리지 않는다(no false negative). 이 비대칭성은 어디서 오는가?

최종 답변은 섹션 6에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 HashMap 내부 구조

#### 버킷 배열과 해시 함수

HashMap은 내부적으로 **버킷(bucket) 배열**을 유지한다. 키를 저장할 때 해시 함수를 통해 인덱스를 결정한다.

```
put(key, value) 과정:

  key ──→ hashCode() ──→ 해시 코드 (정수)
                              │
                              ▼
                     index = hash % capacity
                              │
                              ▼
                     buckets[index]에 저장
```

```java
// Java HashMap의 내부 인덱스 계산 (단순화)
static int indexFor(int hash, int length) {
    return hash & (length - 1);  // length가 2의 거듭제곱일 때 모듈로 연산과 동일
}
```

#### 해시 코드 → 인덱스 변환 과정

```
┌─────────────────────────────────────────────────────┐
│  1. key.hashCode()  →  32비트 정수 (예: 0x7A3F01B2)  │
│  2. 보조 해시 (perturbation)                          │
│     h = hash ^ (hash >>> 16)  ← 상위/하위 비트 혼합    │
│  3. 인덱스 계산                                       │
│     index = h & (capacity - 1)                       │
│     capacity=16이면: index = h & 0x0F (하위 4비트)     │
└─────────────────────────────────────────────────────┘
```

보조 해시를 사용하는 이유: capacity가 작을 때 하위 비트만 사용되므로, 상위 비트의 정보를 하위 비트에 섞어 충돌을 줄인다.

#### 버킷 배열 시각화

```
capacity = 8 (인덱스 0~7)

Index │ Bucket
──────┼──────────────────────────
  0   │ null
  1   │ [Entry("apple", 100)]
  2   │ [Entry("banana", 200)] → [Entry("grape", 500)]  ← 충돌!
  3   │ null
  4   │ [Entry("cherry", 300)]
  5   │ null
  6   │ [Entry("date", 400)]
  7   │ null
```

### 2.2 해시 충돌 해결

두 개 이상의 키가 같은 인덱스에 매핑되면 **해시 충돌(collision)**이 발생한다. Day 2에서 배운 Birthday Problem에 의해, 버킷 수의 제곱근 정도의 키만 삽입해도 충돌 확률이 50%를 넘는다.

#### 2.2.1 Separate Chaining (분리 연결법)

각 버킷이 연결 리스트(또는 트리)를 유지하여 충돌된 엔트리를 체인으로 연결한다.

```
Index 2에 충돌 발생 시:

[버킷 2] → ("banana", 200) → ("grape", 500) → ("kiwi", 600) → null
              ↑ 연결 리스트로 체인 연결
```

**탐색 과정**: 인덱스로 이동 → 체인을 순회하며 key.equals()로 비교

**시간 복잡도**:
- 평균: O(1 + α), α = n/m (적재율)
- 최악: O(n) — 모든 키가 같은 버킷에 몰릴 때

#### Java 8의 Treeify (트리 변환)

Java 8부터 HashMap은 하나의 버킷에 엔트리가 **8개 이상** 쌓이면 연결 리스트를 **Red-Black Tree**로 변환한다.

```
변환 조건:
  - TREEIFY_THRESHOLD = 8   (리스트 → 트리)
  - UNTREEIFY_THRESHOLD = 6  (트리 → 리스트, 리사이징 시)
  - MIN_TREEIFY_CAPACITY = 64 (전체 capacity가 64 미만이면 트리 변환 대신 리사이징)

성능 변화:
  연결 리스트: O(n) 탐색 → Red-Black Tree: O(log n) 탐색

[버킷 2] 엔트리 8개 이상 시:

  리스트:  A → B → C → D → E → F → G → H → I    O(n)
                          ↓ treeify
  트리:           E                                O(log n)
               /     \
             C         G
            / \       / \
           B   D     F   H
          /               \
         A                 I
```

#### 2.2.2 Open Addressing (개방 주소법)

충돌 시 다른 빈 버킷을 찾아 저장한다. 별도의 자료구조 없이 배열 내에서 해결한다.

**Linear Probing (선형 탐사)**

```
h(k, i) = (h(k) + i) mod m,  i = 0, 1, 2, ...

예시: capacity=8, hash("banana")=2, hash("grape")=2

put("banana"): index=2 → 비어있음 → 저장
put("grape"):  index=2 → 충돌! → index=3 → 비어있음 → 저장

Index │ 0    1    2        3       4    5    6    7
──────┼─────────────────────────────────────────────
      │ ..   ..  banana   grape   ..   ..   ..   ..
                  ↑ 원래위치  ↑ 밀려남
```

문제점: **Primary Clustering** — 연속된 점유 구간이 길어지면 탐색 시간 급증

**Quadratic Probing (이차 탐사)**

```
h(k, i) = (h(k) + c₁·i + c₂·i²) mod m

탐사 순서: +1, +4, +9, +16, ...
```

Primary Clustering은 완화되지만 **Secondary Clustering** 발생 가능 (같은 해시값을 가진 키들이 같은 탐사 순서를 따름)

**Double Hashing (이중 해싱)**

```
h(k, i) = (h₁(k) + i · h₂(k)) mod m

두 번째 해시 함수가 탐사 간격을 결정 → 키마다 다른 탐사 순서
```

가장 균등한 분포를 제공하지만 해시 함수 2개 계산 비용 발생

#### Chaining vs Open Addressing 비교

```
┌──────────────────┬─────────────────────┬─────────────────────┐
│       항목        │  Separate Chaining  │   Open Addressing   │
├──────────────────┼─────────────────────┼─────────────────────┤
│ 적재율 α 제한     │ α > 1 가능          │ α < 1 필수          │
│ 메모리 오버헤드    │ 포인터/노드 추가     │ 배열만 사용 (캐시 친화) │
│ 삭제 연산         │ 간단 (노드 제거)     │ 복잡 (tombstone 필요) │
│ 클러스터링        │ 없음                │ 발생 가능            │
│ 캐시 성능         │ 낮음 (포인터 추적)   │ 높음 (연속 메모리)    │
│ 구현 복잡도       │ 낮음                │ 중간~높음            │
│ 대표 구현         │ Java HashMap        │ Python dict          │
└──────────────────┴─────────────────────┴─────────────────────┘
```

### 2.3 Load Factor와 리사이징

#### Load Factor (적재율)

```
α = n / m
  n = 저장된 엔트리 수
  m = 버킷 배열의 크기 (capacity)
```

적재율은 해시 테이블의 "얼마나 차 있는가"를 나타내는 지표이다.

| α 범위 | 상태 | 성능 영향 |
|--------|------|----------|
| 0.0 ~ 0.25 | 여유 | 공간 낭비, 탐색 빠름 |
| 0.25 ~ 0.75 | 적정 | 공간/시간 균형 |
| 0.75 ~ 1.0 | 포화 근접 | 충돌 급증, 탐색 느려짐 |
| > 1.0 | 과포화 (Chaining만 가능) | 체인 길어짐 |

#### 리사이징 과정 (Rehashing)

Java HashMap 기준: 적재율이 **0.75 (기본 threshold)**를 초과하면 리사이징 발생

```
리사이징 과정:

1. 새 배열 할당: newCapacity = oldCapacity × 2

   Old: [0][1][2][3][4][5][6][7]          capacity = 8
   New: [0][1][2][3][4][5][6][7][8][9][10][11][12][13][14][15]  capacity = 16

2. 모든 엔트리를 새 배열에 재배치 (rehash):
   newIndex = hash & (newCapacity - 1)

   기존 index=2의 엔트리들:
     hash("banana") & 0x0F = 2   → 새 index 2 (그대로)
     hash("grape")  & 0x0F = 10  → 새 index 10 (이동!)

3. 기존 배열 해제
```

**핵심 관찰**: capacity가 2배가 되면, 기존 엔트리는 **원래 위치** 또는 **원래 위치 + oldCapacity** 둘 중 하나로만 이동한다. (비트 하나만 추가로 확인하면 됨)

```
oldCapacity = 8  → mask = 0111 (하위 3비트)
newCapacity = 16 → mask = 1111 (하위 4비트)

hash = ...1010 → old index: 010 = 2, new index: 1010 = 10 (이동)
hash = ...0010 → old index: 010 = 2, new index: 0010 = 2  (유지)
                                       ↑ 4번째 비트가 0이면 유지, 1이면 이동
```

#### 상각 분석 (Amortized Analysis)

리사이징은 O(n) 비용이 들지만, 자주 발생하지 않는다.

```
삽입 횟수:  1  2  3  4  5  6  7  8  9  ...  16  17  ...
리사이징:                  ↑(4→8)              ↑(16→32)
비용:       1  1  1  1+4  1  1  1  1  1+8  ... 1   1+16 ...

n번 삽입의 총 비용:
  = n + (1 + 2 + 4 + 8 + ... + n)
  = n + (2n - 1)
  = 3n - 1

상각 비용 = (3n - 1) / n ≈ 3 = O(1)
```

따라서 리사이징을 포함해도 삽입의 **상각 시간 복잡도는 O(1)**이다.

### 2.4 좋은 해시 함수의 조건

```
┌─────────────────────────────────────────────────────────────┐
│                  좋은 해시 함수의 4가지 조건                    │
├─────────────────────────────────────────────────────────────┤
│ 1. 균등 분포 (Uniform Distribution)                          │
│    → 모든 버킷에 키가 고르게 분포되어야 함                      │
│    → 특정 버킷에 몰리면 O(n) 퇴화                             │
│                                                             │
│ 2. 결정적 (Deterministic)                                    │
│    → 같은 입력에 항상 같은 출력                                │
│    → hash("apple") = 42이면 항상 42                          │
│                                                             │
│ 3. 빠른 계산 (Efficient)                                     │
│    → O(1) 또는 O(key 길이)에 계산 가능해야 함                  │
│    → 해시 계산이 느리면 HashMap 전체 성능 저하                  │
│                                                             │
│ 4. 눈사태 효과 (Avalanche Effect)                            │
│    → 입력이 1비트만 바뀌어도 출력이 크게 변해야 함               │
│    → "abc" → 0x7A3F, "abd" → 0xE1C2 (완전히 다른 값)        │
└─────────────────────────────────────────────────────────────┘
```

**나쁜 해시 함수 예시**:
```java
// 문자열의 첫 글자만 사용 → 같은 첫 글자를 가진 키들이 모두 충돌
int badHash(String key) {
    return key.charAt(0);
}
```

**Java String.hashCode() 구현**:
```java
// s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]
// 31을 사용하는 이유: 홀수 소수, 31*i = (i<<5) - i로 최적화 가능
public int hashCode() {
    int h = 0;
    for (int i = 0; i < value.length; i++) {
        h = 31 * h + value[i];
    }
    return h;
}
```

### 2.5 Bloom Filter

#### 기본 구조

Bloom Filter는 **비트 배열** + **다중 해시 함수**로 구성된 확률적 자료구조이다.

```
m = 비트 배열 크기
k = 해시 함수 개수
n = 삽입된 원소 수

비트 배열 (m=16):
Index:  0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
Bits:  [0][0][0][0][0][0][0][0][0][0][0][0][0][0][0][0]

해시 함수: h₁, h₂, h₃ (k=3)
```

#### 삽입 과정

```
insert("apple"):
  h₁("apple") = 3
  h₂("apple") = 7
  h₃("apple") = 11

  비트 배열의 인덱스 3, 7, 11을 1로 설정:

Index:  0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
Bits:  [0][0][0][1][0][0][0][1][0][0][0][1][0][0][0][0]
                 ↑              ↑              ↑
               h₁=3           h₂=7          h₃=11

insert("banana"):
  h₁("banana") = 1
  h₂("banana") = 7   ← 이미 1 (apple과 겹침)
  h₃("banana") = 14

Index:  0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15
Bits:  [0][1][0][1][0][0][0][1][0][0][0][1][0][0][1][0]
            ↑     ↑           ↑        ↑        ↑
          h₁(b) h₁(a)    h₂(a,b)   h₃(a)    h₃(b)
```

#### 조회 과정

```
query("apple"):
  h₁("apple") = 3  → bits[3]  = 1 ✓
  h₂("apple") = 7  → bits[7]  = 1 ✓
  h₃("apple") = 11 → bits[11] = 1 ✓
  → 모든 비트가 1 → "아마도 있음" (Maybe)

query("cherry"):
  h₁("cherry") = 3  → bits[3]  = 1 ✓
  h₂("cherry") = 5  → bits[5]  = 0 ✗  ← 하나라도 0이면 확실히 없음!
  → "확실히 없음" (Definitely Not)

query("date"):
  h₁("date") = 1  → bits[1]  = 1 ✓  (banana가 설정)
  h₂("date") = 3  → bits[3]  = 1 ✓  (apple이 설정)
  h₃("date") = 14 → bits[14] = 1 ✓  (banana가 설정)
  → 모든 비트가 1 → "아마도 있음" → 하지만 실제로 없음! = FALSE POSITIVE
```

#### 📌 Day 2 확률 리마인드: False Positive 확률 유도

Day 2에서 배운 **독립 사건의 확률 곱셈 법칙**과 **여사건 확률**을 활용하여 Bloom Filter의 오탐률을 유도한다.

**Day 2 복습**:
- 독립 사건: P(A ∩ B) = P(A) · P(B)
- 여사건: P(Aᶜ) = 1 - P(A)
- 근사: (1 - x)ⁿ ≈ e⁻ⁿˣ (x가 작을 때)

**유도 과정**:

```
Step 1: 하나의 해시 함수가 특정 비트를 설정할 확률
  P(특정 비트가 1로 설정) = 1/m

Step 2: 하나의 해시 함수가 특정 비트를 설정하지 않을 확률
  P(특정 비트가 0 유지) = 1 - 1/m

Step 3: k개의 해시 함수 모두 특정 비트를 설정하지 않을 확률 (독립 가정)
  P(한 원소 삽입 후 특정 비트가 0) = (1 - 1/m)^k

Step 4: n개의 원소 삽입 후 특정 비트가 여전히 0일 확률
  P(특정 비트가 0) = (1 - 1/m)^(kn)

Step 5: n개의 원소 삽입 후 특정 비트가 1일 확률
  P(특정 비트가 1) = 1 - (1 - 1/m)^(kn)

Step 6: 조회 시 k개의 해시 위치가 모두 1일 확률 (= false positive 확률)
  P(FP) = [1 - (1 - 1/m)^(kn)]^k

Step 7: 근사 (Day 2의 e 근사 적용)
  (1 - 1/m)^(kn) ≈ e^(-kn/m)

  ∴ P(FP) ≈ (1 - e^(-kn/m))^k
```

#### 최적 해시 함수 개수

P(FP)를 최소화하는 k를 구하기 위해 미분한다.

```
p = e^(-kn/m) 로 놓으면, P(FP) = (1-p)^k

ln(P(FP)) = k · ln(1-p) 를 k에 대해 미분하고 0으로 놓으면:

최적 조건: p = 1/2, 즉 e^(-kn/m) = 1/2

∴ k_opt = (m/n) · ln(2) ≈ 0.693 · (m/n)
```

이때 최소 false positive 확률:

```
P(FP)_min = (1/2)^k = (1/2)^((m/n)·ln2) = (0.6185)^(m/n)
```

#### 실용적 수치 예시

```
┌──────────┬──────────┬──────────────┬──────────────┐
│  m/n     │ k_opt    │ P(FP)        │ 용도 예시     │
│ (비트/원소)│ (해시 수) │ (오탐 확률)   │              │
├──────────┼──────────┼──────────────┼──────────────┤
│    4     │    3     │   5.61%      │ 빠른 필터링   │
│    8     │    6     │   0.21%      │ 일반적 사용   │
│   10     │    7     │   0.082%     │ 높은 정확도   │
│   16     │   11     │   0.00046%   │ 매우 높은 정확도│
│   24     │   17     │   0.0000006% │ 극한 정확도   │
└──────────┴──────────┴──────────────┴──────────────┘

예: 100만 개의 URL을 저장, m/n=10 (비트/원소)
  → 필요 메모리: 10 × 1,000,000 bits = 1.19 MB
  → 해시 함수: 7개
  → 오탐률: 0.082%
  → 비교: HashSet으로 저장 시 약 50~100 MB 필요
```

#### Bloom Filter의 한계

- **삭제 불가**: 비트를 0으로 되돌리면 다른 원소에 영향 → Counting Bloom Filter로 해결
- **크기 고정**: 삽입 후 비트 배열 크기 변경 불가 → Scalable Bloom Filter로 해결
- **원소 열거 불가**: 어떤 원소가 들어있는지 알 수 없음

---

## 3. 예시

### 3.1 HashMap put/get 과정 시각화

```
=== put("apple", 100) ===

1. hash("apple") = 0x7A3F01B2
2. 보조 해시: h = 0x7A3F01B2 ^ (0x7A3F01B2 >>> 16) = 0x7A3F7B83
3. index = 0x7A3F7B83 & 0x07 = 3  (capacity=8)
4. buckets[3]이 null → 새 Node 생성

buckets: [null][null][null][apple:100][null][null][null][null]

=== put("mango", 200) ===  (hash 충돌: index=3)

1. index = 3
2. buckets[3]이 null이 아님 → 체인 순회
3. "mango".equals("apple") = false → 체인 끝에 추가

buckets[3]: [apple:100] → [mango:200]

=== get("mango") ===

1. index = 3
2. buckets[3]의 첫 노드: key="apple" → equals 실패
3. 다음 노드: key="mango" → equals 성공! → return 200
```

### 3.2 충돌 시 Chaining vs Open Addressing 비교

동일한 데이터 삽입: keys = {A, B, C} 모두 hash % 8 = 2

```
=== Separate Chaining ===

Index: 0    1    2              3    4    5    6    7
      [ ]  [ ]  [A]→[B]→[C]  [ ]  [ ]  [ ]  [ ]  [ ]

get(C): index=2 → A(miss) → B(miss) → C(hit!) → 비교 3회

=== Linear Probing ===

Index: 0    1    2    3    4    5    6    7
      [ ]  [ ]  [A]  [B]  [C]  [ ]  [ ]  [ ]
                  ↑    ↑    ↑
               원래  +1   +2

get(C): index=2 → A(miss) → index=3 → B(miss) → index=4 → C(hit!) → 비교 3회

=== Double Hashing (h₂ = 3) ===

Index: 0    1    2    3    4    5    6    7
      [ ]  [ ]  [A]  [ ]  [ ]  [B]  [ ]  [ ]
                  ↑              ↑
               원래           +3(h₂)
      [C]  [ ]  [A]  [ ]  [ ]  [B]  [ ]  [ ]
       ↑                        
    +3+3=8%8=0

get(C): index=2 → A(miss) → index=5 → B(miss) → index=0 → C(hit!) → 비교 3회
        (하지만 데이터가 분산되어 클러스터링 방지)
```

### 3.3 Bloom Filter 삽입/조회 시각화

```
=== 초기 상태 (m=12, k=3) ===
Index:  0  1  2  3  4  5  6  7  8  9  10 11
Bits:  [0][0][0][0][0][0][0][0][0][0][0][0]

=== insert("cat") : h₁=1, h₂=5, h₃=9 ===
Bits:  [0][1][0][0][0][1][0][0][0][1][0][0]
            ↑           ↑           ↑

=== insert("dog") : h₁=3, h₂=5, h₃=11 ===
Bits:  [0][1][0][1][0][1][0][0][0][1][0][1]
            ↑     ↑     ↑           ↑     ↑
           cat   dog  cat,dog      cat   dog

=== query("cat") : h₁=1, h₂=5, h₃=9 ===
  bits[1]=1 ✓  bits[5]=1 ✓  bits[9]=1 ✓
  → "아마도 있음" ✅ (실제로 있음 — True Positive)

=== query("bird") : h₁=1, h₂=3, h₃=11 ===
  bits[1]=1 ✓  bits[3]=1 ✓  bits[11]=1 ✓
  → "아마도 있음" ⚠️ (실제로 없음 — FALSE POSITIVE!)
  → 모든 비트가 다른 원소들에 의해 우연히 설정됨

=== query("fish") : h₁=2, h₂=7, h₃=10 ===
  bits[2]=0 ✗  → 즉시 "확실히 없음" ✅ (True Negative)
  → 비트 하나라도 0이면 절대 삽입된 적 없음
```

### 3.4 Java HashMap의 Treeify 조건 상세

```java
// Java HashMap 내부 — treeify 판단 로직 (단순화)
final void putVal(int hash, K key, V value) {
    // ... 버킷에 삽입 후 체인 길이 확인
    for (int binCount = 0; ; ++binCount) {
        if ((e = p.next) == null) {
            p.next = newNode(hash, key, value, null);
            if (binCount >= TREEIFY_THRESHOLD - 1) // 8개 이상
                treeifyBin(tab, hash);
            break;
        }
        // ...
    }
}

final void treeifyBin(Node<K,V>[] tab, int hash) {
    if (tab == null || tab.length < MIN_TREEIFY_CAPACITY) // 64 미만
        resize();  // 트리 변환 대신 리사이징!
    else
        // 연결 리스트 → Red-Black Tree 변환
}
```

```
Treeify 판단 흐름:

  버킷 체인 길이 ≥ 8?
       │
       ├── No → 그대로 연결 리스트 유지
       │
       └── Yes → capacity ≥ 64?
                    │
                    ├── No → resize() (배열 확장으로 분산)
                    │
                    └── Yes → treeifyBin() (Red-Black Tree 변환)

이유: capacity가 작을 때는 리사이징으로 충돌을 해소하는 것이 더 효율적.
      capacity가 충분히 큰데도 한 버킷에 8개 이상 몰리면 해시 분포 문제이므로
      트리로 변환하여 O(log n) 탐색을 보장.
```

---

## 4. CS에서의 활용

### 4.1 DB 인덱스 (해시 인덱스)

```
해시 인덱스 vs B-Tree 인덱스:

┌──────────────┬──────────────────┬──────────────────┐
│              │   해시 인덱스      │   B-Tree 인덱스   │
├──────────────┼──────────────────┼──────────────────┤
│ 등호 검색     │ O(1) 평균 ✅     │ O(log n)         │
│ 범위 검색     │ 불가능 ✗         │ O(log n + k) ✅  │
│ 정렬         │ 불가능 ✗         │ 가능 ✅           │
│ 부분 키 검색  │ 불가능 ✗         │ 가능 ✅           │
│ 메모리       │ 고정 크기         │ 가변 크기         │
└──────────────┴──────────────────┴──────────────────┘

사용 사례:
  - MySQL MEMORY 엔진: 해시 인덱스 기본 지원
  - PostgreSQL: CREATE INDEX ... USING hash
  - Redis: 내부적으로 해시 테이블 사용
  - 적합한 쿼리: SELECT * FROM users WHERE id = 12345
  - 부적합한 쿼리: SELECT * FROM users WHERE age BETWEEN 20 AND 30
```

### 4.2 캐시 구현

```
HashMap 기반 LRU Cache 구조:

  HashMap (O(1) 접근)
  ┌─────────────────────────┐
  │ key → DoublyLinkedNode  │
  └─────────────────────────┘
           │
           ▼
  Doubly Linked List (O(1) 삽입/삭제로 순서 관리)
  HEAD ↔ [최근] ↔ [중간] ↔ [오래됨] ↔ TAIL
                                        ↑ 제거 대상

  get(key):  HashMap에서 O(1) 조회 → 노드를 HEAD로 이동
  put(key):  HashMap에 O(1) 삽입 → HEAD에 추가 → 용량 초과 시 TAIL 제거
```

### 4.3 중복 검사

```
활용 예시:

1. 웹 크롤러 — 방문한 URL 중복 방지
   visited = HashSet()
   if url not in visited:
       visited.add(url)
       crawl(url)

2. 스트림 데이터 고유 원소 카운팅
   unique_ips = HashSet()
   for packet in stream:
       unique_ips.add(packet.src_ip)

3. 컴파일러 — 심볼 테이블
   변수/함수 이름 → 타입, 스코프, 메모리 주소 매핑
```

### 4.4 Bloom Filter 실전 활용

#### Redis — 대규모 캐시 미스 방지

```
문제: 존재하지 않는 키에 대한 요청이 DB까지 도달 (Cache Penetration)

해결:
  Client → Bloom Filter → Redis Cache → Database
              │
              ├── "확실히 없음" → 즉시 반환 (DB 접근 차단)
              └── "아마도 있음" → Redis 조회 → 없으면 DB 조회
```

#### 네트워크 라우터 — 패킷 필터링

```
라우터에서 차단 IP 목록을 Bloom Filter로 관리:
  - 수백만 개의 차단 IP를 수 MB로 저장
  - 패킷마다 O(k) 시간에 검사 (k = 해시 함수 수)
  - False positive: 정상 IP가 차단될 수 있음 → 2차 검증으로 해결
  - False negative 없음: 차단 IP는 절대 통과하지 않음 ← 핵심!
```

#### Chrome 악성 URL 검사 (Safe Browsing)

```
동작 방식:
  1. Google이 악성 URL 목록을 Bloom Filter로 압축하여 브라우저에 배포
  2. 사용자가 URL 접속 시 로컬 Bloom Filter로 1차 검사
  3. "확실히 없음" → 안전, 바로 접속
  4. "아마도 있음" → Google 서버에 2차 확인 요청

장점:
  - 수백만 악성 URL을 수 MB로 로컬 저장
  - 대부분의 정상 URL은 서버 요청 없이 즉시 통과
  - 프라이버시: 정상 URL 접속 기록이 서버로 전송되지 않음
```

#### 기타 활용

```
- Apache HBase: StoreFile에 Bloom Filter 적용 → 불필요한 디스크 읽기 방지
- Bitcoin: SPV 노드가 관심 트랜잭션 필터링
- Medium: 추천 시스템에서 이미 읽은 글 필터링
- Akamai CDN: 캐시할 가치가 있는 URL 판별 (한 번만 요청된 URL 필터링)
```

---

## 5. 면접 질문 & 답변

### Q1. HashMap과 HashTable의 차이점은 무엇인가요? ConcurrentHashMap은 어떻게 다른가요?

**답변**:

| 항목 | HashMap | HashTable | ConcurrentHashMap |
|------|---------|-----------|-------------------|
| 동기화 | 없음 (비동기) | 전체 메서드 synchronized | 세그먼트/노드 단위 락 |
| null 허용 | key/value 모두 null 가능 | null 불가 | null 불가 |
| 성능 | 단일 스레드 최고 | 멀티 스레드에서 병목 | 멀티 스레드 최적 |
| 반복자 | fail-fast | fail-fast | weakly consistent |

ConcurrentHashMap은 Java 8부터 **CAS(Compare-And-Swap) 연산**과 **노드 단위 synchronized**를 조합하여 동시성을 확보합니다. 읽기 연산은 락 없이 수행되고, 쓰기 연산은 해당 버킷의 첫 번째 노드에만 락을 걸어 다른 버킷에 대한 동시 접근을 허용합니다.

```
HashTable:     [전체 테이블 락] → 한 번에 하나의 스레드만 접근
ConcurrentHashMap: [버킷0 락][버킷1 락][버킷2 락]... → 버킷별 독립 접근
```

### Q2. Bloom Filter에서 원소를 삭제하려면 어떻게 해야 하나요?

**답변**:

기본 Bloom Filter는 삭제를 지원하지 않습니다. 비트를 0으로 되돌리면 같은 비트를 공유하는 다른 원소까지 영향을 받아 false negative가 발생할 수 있기 때문입니다.

```
예시: "cat"과 "dog"이 bits[5]를 공유
  delete("cat") → bits[5] = 0으로 변경
  query("dog") → bits[5] = 0 → "없음" → FALSE NEGATIVE 발생!
```

해결책은 **Counting Bloom Filter**입니다:

```
기본 Bloom Filter:  각 위치가 1비트 (0 또는 1)
Counting BF:        각 위치가 카운터 (0, 1, 2, 3, ...)

insert("cat"):  counters[1]++, counters[5]++, counters[9]++
insert("dog"):  counters[3]++, counters[5]++, counters[11]++

counters: [0][1][0][1][0][2][0][0][0][1][0][1]
                              ↑ 2 = cat + dog 공유

delete("cat"):  counters[1]--, counters[5]--, counters[9]--

counters: [0][0][0][1][0][1][0][0][0][0][0][1]
                              ↑ 1 = dog만 남음

query("dog"):  counters[3]>0 ✓  counters[5]>0 ✓  counters[11]>0 ✓ → 정상!
```

단점: 메모리 사용량이 3~4배 증가 (각 위치에 4비트 카운터 사용 시)

### Q3. HashMap의 초기 capacity를 알고 있다면 어떻게 설정하는 것이 좋은가요?

**답변**:

저장할 데이터 수를 미리 알고 있다면, 리사이징을 방지하기 위해 적절한 초기 capacity를 설정해야 합니다.

```
공식: initialCapacity = (예상 데이터 수 / loadFactor) + 1

예: 100개의 데이터를 저장할 예정, loadFactor = 0.75
    initialCapacity = (100 / 0.75) + 1 = 134.33 → 135
    Java HashMap은 2의 거듭제곱으로 올림 → 실제 capacity = 256
```

```java
// 나쁜 예: 기본 capacity(16)로 시작 → 여러 번 리사이징 발생
Map<String, Integer> map = new HashMap<>();  // capacity=16
// 100개 삽입 시: 16→32→64→128→256 (4번 리사이징)

// 좋은 예: 초기 capacity 지정
Map<String, Integer> map = new HashMap<>(135);  // capacity=256 (내부 올림)
// 리사이징 0번!
```

Google Guava의 `Maps.newHashMapWithExpectedSize(100)`은 이 계산을 자동으로 수행합니다.

---

## 6. 핵심 질문에 대한 답변

### 6.1 HashMap이 O(n)이 되는 조건

> **모든 키가 같은 버킷에 매핑될 때 O(n)으로 퇴화한다.**

#### 발생 조건

```
조건 1: 나쁜 해시 함수
  → 모든 키가 동일한 해시값을 반환
  → 예: hashCode() { return 42; }  // 모든 키가 버킷 42%m에 집중

조건 2: 의도적 공격 (Hash Flooding / HashDoS)
  → 공격자가 같은 버킷에 매핑되는 키를 의도적으로 생성
  → 웹 서버의 POST 파라미터 파싱 시 HashMap 사용 → DoS 공격 가능

조건 3: hashCode()는 다르지만 index가 동일
  → hash("A") = 16, hash("B") = 32 → capacity=16일 때 둘 다 index=0
```

#### 시간 복잡도 분석

```
n개의 키가 모두 같은 버킷에 매핑된 경우:

  Separate Chaining (연결 리스트):
    buckets[i]: [K₁] → [K₂] → [K₃] → ... → [Kₙ]
    탐색: O(n) — 리스트 전체 순회

  Separate Chaining (Java 8, 트리 변환 후):
    buckets[i]: Red-Black Tree with n nodes
    탐색: O(log n) — 트리 탐색

  Open Addressing (Linear Probing):
    buckets: [K₁][K₂][K₃]...[Kₙ][empty]...
    탐색: O(n) — 연속된 슬롯 전체 탐사

정리:
┌─────────────────────┬──────────┬──────────┬──────────┐
│                     │ 평균     │ 최악     │ Java 8   │
├─────────────────────┼──────────┼──────────┼──────────┤
│ 삽입 (put)          │ O(1)     │ O(n)     │ O(log n) │
│ 탐색 (get)          │ O(1)     │ O(n)     │ O(log n) │
│ 삭제 (remove)       │ O(1)     │ O(n)     │ O(log n) │
└─────────────────────┴──────────┴──────────┴──────────┘
  ※ Java 8 최악: treeify 덕분에 O(n) → O(log n)으로 개선
```

#### 방어 메커니즘

```
1. Java 8 Treeify
   → 체인 길이 ≥ 8이면 Red-Black Tree로 변환
   → 최악 O(n) → O(log n)

2. 해시 함수 랜덤화 (Hash Randomization)
   → Python 3.3+: 프로세스마다 다른 해시 시드 사용
   → 공격자가 충돌 키를 예측할 수 없게 함

3. 적절한 리사이징
   → 적재율을 낮게 유지하여 충돌 확률 감소
   → Day 2 Birthday Problem: n ≈ 1.177√m 에서 50% 충돌

4. Universal Hashing
   → 해시 함수 패밀리에서 무작위 선택
   → 어떤 입력에도 기대 충돌률 1/m 보장
```

### 6.2 Bloom Filter의 False Negative 불가능 원리

> **삽입 시 설정된 비트는 절대 0으로 돌아가지 않으므로, 삽입된 원소의 조회는 반드시 모든 비트가 1이다.**

#### 비트 연산으로 상세 설명

```
핵심 불변식 (Invariant):
  원소 x가 삽입되었다면, h₁(x), h₂(x), ..., hₖ(x) 위치의 비트는 모두 1이다.

증명 (귀류법):
  가정: 원소 x가 삽입되었는데 query(x) = "없음" (false negative)

  query(x) = "없음"이 되려면:
    ∃ i ∈ {1,...,k} : bits[hᵢ(x)] = 0

  하지만 insert(x) 시:
    ∀ i ∈ {1,...,k} : bits[hᵢ(x)] = 1 로 설정됨

  Bloom Filter는 비트를 1→0으로 변경하는 연산이 없음 (삭제 미지원)

  따라서 insert(x) 이후 bits[hᵢ(x)] = 0인 i가 존재할 수 없음

  ∴ 가정에 모순 → false negative는 불가능 ∎
```

#### 비트 연산 시뮬레이션

```
m=8, k=2, 해시 함수: h₁, h₂

=== insert("X"): h₁("X")=2, h₂("X")=5 ===

  Before: 0 0 0 0 0 0 0 0
  OR:     0 0 1 0 0 1 0 0   ← 비트 2, 5를 OR로 설정
  After:  0 0 1 0 0 1 0 0

=== insert("Y"): h₁("Y")=5, h₂("Y")=7 ===

  Before: 0 0 1 0 0 1 0 0
  OR:     0 0 0 0 0 1 0 1   ← 비트 5(이미 1), 7을 OR로 설정
  After:  0 0 1 0 0 1 0 1

=== query("X"): h₁("X")=2, h₂("X")=5 ===

  bits:   0 0 1 0 0 1 0 1
  mask:   0 0 1 0 0 1 0 0   ← h₁=2, h₂=5 위치
  AND:    0 0 1 0 0 1 0 0   ← bits & mask = mask → 모든 비트 1 → "있음"

  핵심: bits |= mask (삽입)이므로, bits & mask = mask는 항상 보장됨
        왜냐하면 OR 연산은 1을 설정만 하고 절대 해제하지 않기 때문

=== False Positive 발생 과정 ===

  query("Z"): h₁("Z")=2, h₂("Z")=7

  bits:   0 0 1 0 0 1 0 1
  mask:   0 0 1 0 0 0 0 1   ← h₁=2, h₂=7 위치
  AND:    0 0 1 0 0 0 0 1   ← bits & mask = mask → "있음"

  하지만 "Z"는 삽입된 적 없음!
  bits[2]=1은 "X"가, bits[7]=1은 "Y"가 설정한 것
  → 다른 원소들의 비트가 우연히 겹쳐서 발생한 FALSE POSITIVE

=== False Negative가 불가능한 이유 요약 ===

  insert(x): bits = bits | mask(x)     ← OR은 비트를 켜기만 함
  query(x):  (bits & mask(x)) == mask(x) 검사

  insert 후 bits는 mask(x)의 모든 1-비트를 포함
  → bits & mask(x) = mask(x)는 수학적으로 보장됨
  → query(x)는 반드시 "있음"을 반환
  → false negative 불가능
```

#### Day 2 확률 연결: False Positive vs False Negative 비대칭성

```
Day 2에서 배운 여사건 확률 P(Aᶜ) = 1 - P(A) 를 적용:

False Positive (오탐):
  P(FP) = P(k개 비트 모두 1 | 원소 미삽입)
        = [1 - (1-1/m)^(kn)]^k
        ≈ (1 - e^(-kn/m))^k
        > 0  (n > 0인 한 항상 양수)

False Negative (미탐):
  P(FN) = P(∃ 비트가 0 | 원소 삽입됨)
        = 0  (삽입 시 해당 비트를 1로 설정했고, 0으로 돌아갈 수 없으므로)

비대칭성의 근본 원인:
  - 삽입: 비트를 0→1로만 변경 (단방향 연산)
  - 조회: 모든 비트가 1인지 확인
  - 다른 원소가 같은 비트를 1로 설정할 수 있음 → FP 가능
  - 한번 1이 된 비트는 0이 될 수 없음 → FN 불가능
```

---

> **요약**: HashMap은 해시 충돌이 극단적으로 발생하면 O(n)으로 퇴화하며, Java 8의 treeify, 해시 랜덤화, 적절한 리사이징으로 방어한다. Bloom Filter는 비트 OR 연산의 단방향성(1→0 불가)으로 인해 false negative가 구조적으로 불가능하며, Day 2에서 배운 독립 사건의 확률 곱셈과 여사건 확률로 false positive 확률을 정밀하게 분석할 수 있다.