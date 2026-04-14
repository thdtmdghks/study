# Day 47 - 언어론: GC 동작 원리, 콜 스택과 힙, 메모리 관리

> 71일 CS 커리큘럼 | Day 47 | 프로그래밍 언어론 - 메모리 관리

---

## 1. 핵심 질문

> **Generational GC가 효율적인 이유 (약한 세대 가설)는 무엇인가?**

대부분의 객체는 생성 직후 짧은 시간 내에 사용되지 않게 된다는 통계적 관찰에 기반한다. 이 "약한 세대 가설(Weak Generational Hypothesis)"을 활용하면, 전체 힙을 매번 스캔하지 않고 **젊은 세대(Young Generation)만 자주 수거**함으로써 GC 비용을 극적으로 줄일 수 있다. 상세 답변은 섹션 6에서 다룬다.

---

## 2. 개념 설명

### 2.1 메모리 영역

프로세스의 메모리는 크게 4개 영역으로 나뉜다.

```
┌─────────────────────────┐ 높은 주소
│       콜 스택 (Stack)     │ ← 아래로 성장 ↓
│  ┌───────────────────┐  │
│  │ 스택 프레임 (main) │  │
│  ├───────────────────┤  │
│  │ 스택 프레임 (foo)  │  │
│  ├───────────────────┤  │
│  │ 스택 프레임 (bar)  │  │
│  └───────────────────┘  │
│           ...            │
│           ↕ 여유 공간     │
│           ...            │
│       힙 (Heap)          │ ← 위로 성장 ↑
│  ┌───────────────────┐  │
│  │  동적 할당 객체들   │  │
│  └───────────────────┘  │
├─────────────────────────┤
│    정적/전역 영역 (Data)  │
│  ┌──────┬──────────┐    │
│  │ .bss │  .data   │    │
│  └──────┴──────────┘    │
├─────────────────────────┤
│     코드 영역 (Text)     │ ← 읽기 전용
└─────────────────────────┘ 낮은 주소
```

#### 콜 스택 (Stack)

- **스택 프레임**: 함수 호출 시 생성, 반환 시 제거 (LIFO)
- 각 프레임에는 **지역 변수, 매개변수, 반환 주소, 이전 프레임 포인터**가 저장
- 크기가 고정되어 있어 매우 빠른 할당/해제 (포인터 이동만으로 처리)

```
스택 프레임 구조:
┌──────────────────┐
│   반환 주소        │
├──────────────────┤
│   이전 프레임 포인터 │ ← Frame Pointer (FP/EBP)
├──────────────────┤
│   지역 변수 1      │
├──────────────────┤
│   지역 변수 2      │
├──────────────────┤
│   매개변수들       │
└──────────────────┘
```

**스택 오버플로우**: 재귀 호출이 너무 깊거나 스택 크기를 초과하면 발생

```java
// 스택 오버플로우 예시
void infinite() {
    infinite(); // StackOverflowError
}
```

#### 힙 (Heap)

- **동적 할당**: 런타임에 크기가 결정되는 데이터 저장
- 할당/해제 순서가 자유로움 → 관리 복잡
- **단편화(Fragmentation)** 문제:

```
외부 단편화:
[사용중][  빈  ][사용중][  빈  ][사용중][  빈  ]
         ↑ 각각은 작아서 큰 객체를 할당할 수 없음

내부 단편화:
[  요청: 12B  |  패딩: 4B  ]  ← 16B 블록에 12B만 사용
```

#### 정적 영역 (Data Segment)

- `.data`: 초기화된 전역/정적 변수
- `.bss`: 초기화되지 않은 전역/정적 변수 (0으로 초기화)

#### 코드 영역 (Text Segment)

- 컴파일된 기계어 코드 저장
- 읽기 전용 (쓰기 시도 시 Segmentation Fault)

---

### 2.2 수동 메모리 관리

C/C++에서는 프로그래머가 직접 메모리를 관리한다.

#### malloc / free 기본 흐름

```c
#include <stdlib.h>

void example() {
    int *arr = (int *)malloc(sizeof(int) * 10); // 힙에 40바이트 할당
    if (arr == NULL) return;                     // 할당 실패 체크
    arr[0] = 42;
    free(arr);                                   // 메모리 해제
    arr = NULL;                                  // 댄글링 포인터 방지
}
```

#### 주요 문제점

| 문제 | 설명 | 결과 |
|------|------|------|
| **메모리 누수 (Memory Leak)** | `free()`를 호출하지 않음 | 사용 가능한 메모리 점진적 감소 |
| **댄글링 포인터 (Dangling Pointer)** | 해제된 메모리를 참조 | 정의되지 않은 동작 (UB) |
| **Double Free** | 같은 메모리를 두 번 해제 | 힙 손상, 보안 취약점 |
| **Use After Free** | 해제 후 사용 | 보안 취약점 (CVE 다수) |

```c
// 메모리 누수
void leak() {
    int *p = malloc(100);
    // free(p) 누락 → 함수 반환 시 p 주소 유실, 메모리 회수 불가
}

// 댄글링 포인터
void dangling() {
    int *p = malloc(sizeof(int));
    free(p);
    *p = 10; // 위험! 해제된 메모리 접근
}

// Double Free
void double_free() {
    int *p = malloc(sizeof(int));
    free(p);
    free(p); // 힙 메타데이터 손상 → 크래시 또는 보안 취약점
}
```

---

### 2.3 GC 알고리즘

#### (1) Reference Counting (참조 카운팅)

각 객체에 참조 횟수를 기록하고, 0이 되면 즉시 해제한다.

```
객체 A (refcount=1) ←── 루트
객체 B (refcount=1) ←── A가 참조
객체 C (refcount=1) ←── B가 참조

A에 대한 루트 참조 제거:
  A.refcount = 0 → A 해제 → B.refcount = 0 → B 해제 → C.refcount = 0 → C 해제
```

**장점**: 즉시 회수, 일시 정지 없음
**단점**: 순환 참조 해결 불가

```python
# 순환 참조 문제
class Node:
    def __init__(self):
        self.ref = None

a = Node()  # a.refcount = 1
b = Node()  # b.refcount = 1
a.ref = b   # b.refcount = 2
b.ref = a   # a.refcount = 2

del a  # a.refcount = 1 (b가 여전히 참조)
del b  # b.refcount = 1 (a가 여전히 참조)
# → 둘 다 refcount > 0이므로 해제 불가! 메모리 누수
```

```
순환 참조 시각화:
    ┌──→ A (refcount=1) ──┐
    │                      ↓
    └── B (refcount=1) ←──┘
    루트에서 도달 불가하지만 refcount > 0 → 누수!
```

#### (2) Mark & Sweep

**2단계**로 동작:
1. **Mark**: 루트(GC Root)에서 시작하여 도달 가능한 모든 객체를 마킹
2. **Sweep**: 마킹되지 않은 객체를 해제

```
GC Roots: 스택 변수, 정적 변수, JNI 참조 등

[Mark 단계]
Root → A → B → D
            ↘ C

결과: A(✓) B(✓) C(✓) D(✓) E(✗) F(✗)

[Sweep 단계]
E, F 해제 → 빈 공간으로 반환

메모리 상태:
Before: [A][E][B][F][C][D]
After:  [A][  ][B][  ][C][D]  ← 외부 단편화 발생
```

**장점**: 순환 참조 해결
**단점**: STW(Stop-The-World) 필요, 단편화 발생

#### (3) Mark-Compact

Mark & Sweep + **압축(Compaction)** 단계 추가

```
Before: [A][  ][B][  ][C][D]  ← 단편화 상태
After:  [A][B][C][D][        ]  ← 압축 후 연속 빈 공간

장점: 단편화 해결, 할당 시 bump pointer 사용 가능
단점: 객체 이동 비용 (참조 업데이트 필요)
```

#### (4) Copying GC

힙을 **두 영역(From/To)**으로 나누어 살아있는 객체만 복사

```
[From 영역]                    [To 영역]
[A][쓰레기][B][쓰레기][C]  →   [A][B][C][          ]

GC 후 From ↔ To 역할 교체

장점: 단편화 없음, 할당이 매우 빠름 (bump pointer)
단점: 메모리 사용량 2배, 생존 객체가 많으면 복사 비용 증가
```

---

### 2.4 Generational GC

#### 약한 세대 가설 (Weak Generational Hypothesis)

1. **대부분의 객체는 젊은 나이에 죽는다** (Infant Mortality)
2. **오래된 객체가 젊은 객체를 참조하는 경우는 드물다**

```
객체 생존율 그래프:

생존율
100%│*
    │ *
    │  *
    │   **
    │     ***
    │        *****
    │             **********
  0%│________________________→ 시간(GC 횟수)
    
    → 대부분 초기에 사망, 소수만 장수
```

#### Young / Old Generation 구조

```
┌─────────────────────────────────────────────────┐
│                    JVM Heap                       │
├──────────────────────┬──────────────────────────┤
│   Young Generation   │     Old Generation        │
│  ┌─────┬─────┬─────┐│                           │
│  │Eden │ S0  │ S1  ││  Tenured Space            │
│  │     │(From│(To) ││                           │
│  │     │)    │     ││                           │
│  └─────┴─────┴─────┘│                           │
├──────────────────────┴──────────────────────────┤
│              Metaspace (Java 8+)                  │
└─────────────────────────────────────────────────┘
```

#### Minor GC vs Major GC

| 구분 | Minor GC | Major GC (Full GC) |
|------|----------|-------------------|
| 대상 | Young Generation | Old Generation (+ Young) |
| 빈도 | 자주 | 드물게 |
| 속도 | 빠름 (수 ms) | 느림 (수백 ms ~ 수 s) |
| 알고리즘 | Copying | Mark-Compact 등 |
| STW | 짧음 | 길음 |

#### 객체 승격(Promotion) 과정

```
1. 새 객체 → Eden 할당
2. Eden 가득 참 → Minor GC 발생
3. 살아남은 객체 → Survivor(S0) 이동, age=1
4. 다음 Minor GC → Eden + S0 살아남은 객체 → S1 이동, age++
5. age가 임계값(기본 15) 도달 → Old Generation으로 승격

Eden [새객체들] ──Minor GC──→ S0 [생존자 age=1]
                              ↓ 다음 Minor GC
Eden [새객체들] + S0 ────────→ S1 [생존자 age=2]
                              ↓ age >= threshold
                         Old Generation [장수 객체]
```

#### Write Barrier와 Card Table

Old → Young 참조 추적을 위한 메커니즘:

```
Old Generation을 512B 카드로 분할:
┌────┬────┬────┬────┬────┐
│Card│Card│Card│Card│Card│  ← Old Gen
│ 0  │ 1  │ 2  │ 3  │ 4  │
└────┴────┴────┴────┴────┘

Card Table: [0][1][0][0][1]  ← dirty bit
             ↑ Card 1의 객체가 Young Gen 참조

Minor GC 시 dirty card만 스캔 → 전체 Old Gen 스캔 불필요
```

---

### 2.5 JVM GC 종류

| GC | Young Gen | Old Gen | 특징 | 적합 환경 |
|----|-----------|---------|------|-----------|
| **Serial** | Copying | Mark-Compact | 단일 스레드 | 소규모 앱, 클라이언트 |
| **Parallel** | Copying (병렬) | Mark-Compact (병렬) | 처리량 최적화 | 배치 처리 |
| **CMS** | Copying (병렬) | Concurrent Mark-Sweep | 저지연 목표 | 웹 서버 (deprecated) |
| **G1** | Region 기반 | Region 기반 | 예측 가능한 STW | 범용 (Java 9+ 기본) |
| **ZGC** | Region 기반 | Region 기반 | STW < 1ms | 대용량 힙 (TB급) |
| **Shenandoah** | Region 기반 | Region 기반 | 동시 압축 | 저지연 요구 |

#### G1 GC 상세

```
힙을 동일 크기 Region으로 분할 (1~32MB):

┌───┬───┬───┬───┬───┬───┬───┬───┐
│ E │ S │ O │ O │ E │ H │ H │   │
├───┼───┼───┼───┼───┼───┼───┼───┤
│ O │ E │   │ O │ S │ E │ O │   │
├───┼───┼───┼───┼───┼───┼───┼───┤
│   │ O │ E │   │ O │ O │ E │ S │
└───┴───┴───┴───┴───┴───┴───┴───┘

E = Eden, S = Survivor, O = Old, H = Humongous,   = Free

핵심: "Garbage First" → 쓰레기가 가장 많은 Region부터 수거
```

**G1 GC 동작 단계**:
1. **Young GC**: Eden Region 가득 → 살아남은 객체를 Survivor/Old로 이동
2. **Concurrent Marking**: Old Region의 살아있는 객체 비율 계산 (동시 수행)
3. **Mixed GC**: Young + 쓰레기 비율 높은 Old Region 함께 수거
4. **Full GC**: 최후의 수단 (단일 스레드, STW) — 발생하면 튜닝 필요

#### ZGC 핵심 기술

```
Colored Pointers (64비트 포인터에 메타데이터 저장):
┌────────────────────────────────────────────────────────────────┐
│ 0...0 │ Finalizable │ Remapped │ Marked1 │ Marked0 │ Address  │
│ 16bit │    1bit     │   1bit   │  1bit   │  1bit   │  42bit   │
└────────────────────────────────────────────────────────────────┘

Load Barrier: 객체 로드 시 포인터 상태 확인 → 필요 시 자동 수정
→ STW 없이 동시에 객체 이동 가능 → 일시 정지 < 1ms
```

---

### 2.6 Rust의 소유권 모델: GC 없는 메모리 안전성

Rust는 **컴파일 타임**에 메모리 안전성을 보장한다.

#### 3가지 핵심 규칙

1. **소유권(Ownership)**: 각 값은 정확히 하나의 소유자를 가짐
2. **빌림(Borrowing)**: 불변 참조(`&T`)는 여러 개, 가변 참조(`&mut T`)는 하나만
3. **수명(Lifetime)**: 참조는 원본보다 오래 살 수 없음

```rust
fn main() {
    let s1 = String::from("hello"); // s1이 소유자
    let s2 = s1;                     // 소유권 이동(move), s1 사용 불가
    // println!("{}", s1);           // 컴파일 에러!

    let s3 = s2.clone();            // 깊은 복사, s2도 여전히 유효
    println!("{} {}", s2, s3);      // OK
} // s2, s3 스코프 종료 → 자동 drop (RAII)
```

#### C++ vs Rust 비교

```
C++:   malloc → 사용 → free 잊음 → 누수
       또는 free → 다시 사용 → UB

Java:  new → 사용 → GC가 알아서 회수 (STW 비용)

Rust:  let x = Box::new(5);
       // 스코프 끝에서 자동 해제, 컴파일러가 안전성 보장
       // GC 없음, 런타임 비용 없음
```

---

## 3. 예시

### 3.1 스택 프레임 시각화

```java
public class StackExample {
    public static void main(String[] args) {
        int result = add(3, 5);
        System.out.println(result);
    }
    static int add(int a, int b) {
        int sum = a + b;
        return sum;
    }
}
```

```
호출 순서에 따른 스택 변화:

(1) main 호출          (2) add 호출           (3) add 반환
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│              │      │  add         │      │              │
│              │      │  a = 3       │      │              │
│              │      │  b = 5       │      │              │
│              │      │  sum = 8     │      │              │
│              │      ├──────────────┤      │              │
│  main        │      │  main        │      │  main        │
│  args = ref  │      │  args = ref  │      │  args = ref  │
│  result = ?  │      │  result = ?  │      │  result = 8  │
└──────────────┘      └──────────────┘      └──────────────┘
     SP ↑                   SP ↑                  SP ↑
```

### 3.2 Mark & Sweep 과정 상세

```java
class Node {
    Node left, right;
    String data;
}

// 시나리오
Node root = new Node("A");
root.left = new Node("B");
root.right = new Node("C");
root.left.left = new Node("D");
Node orphan = new Node("E"); // 루트에서 도달 불가
orphan = null;
```

```
[Mark 단계] - DFS/BFS로 루트에서 탐색

GC Root (스택의 root 변수)
    │
    ▼
   (A) ✓ marked
   / \
  ▼   ▼
 (B)✓ (C)✓
  |
  ▼
 (D)✓

 (E) ✗ unmarked ← 도달 불가

[Sweep 단계]
힙 메모리 순회:
[A:marked] → 유지, mark 해제
[B:marked] → 유지, mark 해제
[C:marked] → 유지, mark 해제
[D:marked] → 유지, mark 해제
[E:unmarked] → 해제! free list에 추가

[결과]
힙: [A][B][빈공간][C][D]
free list: [E의 이전 위치] → 새 할당에 재사용 가능
```

### 3.3 G1 GC 동작 과정

```
[초기 상태] - 24개 Region
┌───┬───┬───┬───┬───┬───┐
│ E │ E │ E │ S │ O │ O │
├───┼───┼───┼───┼───┼───┤
│ O │ O │   │   │ E │ E │
├───┼───┼───┼───┼───┼───┤
│   │ O │ O │   │   │   │
└───┴───┴───┴───┴───┴───┘

[1단계: Young GC 발생] - Eden 가득 참
  → Eden의 살아있는 객체 → Survivor로 복사
  → 나이 든 객체 → Old로 승격
  → Eden Region 해제

┌───┬───┬───┬───┬───┬───┐
│   │   │   │ S │ O │ O │  ← Eden 해제됨
├───┼───┼───┼───┼───┼───┤
│ O │ O │ S │   │   │   │  ← 새 Survivor
├───┼───┼───┼───┼───┼───┤
│   │ O │ O │ O │   │   │  ← 승격된 Old
└───┴───┴───┴───┴───┴───┘

[2단계: Concurrent Marking]
  → 각 Old Region의 생존 객체 비율 계산
  
  Region별 생존율:
  O(0,4): 80%  O(0,5): 20%  ← 쓰레기 많음!
  O(1,0): 60%  O(1,1): 30%  ← 쓰레기 많음!
  O(2,1): 90%  O(2,2): 50%  O(2,3): 10%  ← 쓰레기 가장 많음!

[3단계: Mixed GC] - 목표 STW 시간 내에서 최대 회수
  → Young Region + 쓰레기 비율 높은 Old Region 선택
  → 선택: O(2,3)=10%, O(0,5)=20%, O(1,1)=30%
  → 살아있는 객체만 새 Region으로 복사, 선택된 Region 해제
```

### 3.4 GC 로그 분석

```bash
# JVM GC 로그 활성화 (Java 11+)
java -Xlog:gc*:file=gc.log:time,uptime,level,tags -jar app.jar
```

```
# G1 GC 로그 예시 분석

[2024-01-15T10:30:15.123+0900][0.456s][info][gc] GC(0) Pause Young (Normal)
  (G1 Evacuation Pause) 24M->8M(256M) 5.234ms
#  ↑ GC 종류          ↑ Young GC     ↑ 힙: 24MB→8MB(전체256MB) ↑ STW 시간

[2024-01-15T10:30:45.789+0900][31.122s][info][gc] GC(15) Pause Young
  (Concurrent Start) (G1 Humongous Allocation) 180M->150M(256M) 12.567ms
#  ↑ Concurrent Marking 시작 트리거    ↑ 대형 객체 할당이 원인

[2024-01-15T10:30:46.012+0900][31.345s][info][gc] GC(15) Concurrent Mark 234.567ms
#  ↑ 동시 마킹 완료 (STW 아님)

[2024-01-15T10:30:50.456+0900][35.789s][info][gc] GC(18) Pause Young (Mixed)
  200M->120M(256M) 18.901ms
#  ↑ Mixed GC: Young + Old 함께 수거   ↑ 80MB 회수

# 위험 신호: Full GC 발생
[2024-01-15T10:31:30.000+0900][75.333s][info][gc] GC(25) Pause Full
  (Allocation Failure) 250M->100M(256M) 1523.456ms
#  ↑ Full GC!  ↑ 할당 실패가 원인      ↑ 1.5초 STW → 튜닝 필요!
```

**GC 로그 핵심 지표**:
- **STW 시간**: 애플리케이션 정지 시간 (짧을수록 좋음)
- **GC 빈도**: 너무 잦으면 힙 크기 부족
- **회수율**: GC 전후 힙 사용량 차이
- **Full GC 발생 여부**: 발생하면 즉시 원인 분석 필요

---

## 4. CS 활용

### 4.1 GC 튜닝

#### 주요 JVM 옵션

```bash
# 힙 크기 설정
-Xms4g -Xmx4g          # 초기/최대 힙 동일하게 (리사이징 방지)

# G1 GC 튜닝
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200       # 목표 STW 시간 (ms)
-XX:G1HeapRegionSize=16m       # Region 크기
-XX:InitiatingHeapOccupancyPercent=45  # Concurrent Marking 시작 임계값

# ZGC (Java 17+)
-XX:+UseZGC
-XX:+ZGenerational               # Generational ZGC (Java 21+)
```

#### 튜닝 판단 기준

```
문제 진단 플로우차트:

Full GC 빈번? ──Yes──→ Old Gen 부족
    │                    → -Xmx 증가 또는 메모리 누수 확인
    No
    ↓
Young GC 너무 잦음? ──Yes──→ Eden 크기 부족
    │                        → -XX:NewRatio 조정
    No
    ↓
STW 시간 너무 김? ──Yes──→ GC 알고리즘 변경
    │                      → G1 → ZGC 전환 고려
    No
    ↓
현재 설정 유지
```

### 4.2 메모리 누수 탐지

#### Java에서 흔한 메모리 누수 패턴

```java
// 1. 정적 컬렉션에 계속 추가
class LeakExample {
    static List<byte[]> cache = new ArrayList<>();
    
    void process() {
        cache.add(new byte[1024 * 1024]); // 1MB씩 누적, 제거 안 함
    }
}

// 2. 리스너/콜백 미해제
class EventManager {
    List<EventListener> listeners = new ArrayList<>();
    
    void register(EventListener l) { listeners.add(l); }
    // unregister 메서드 없음 → 리스너 객체 영원히 유지
}

// 3. 커넥션/스트림 미닫기
void readFile() {
    InputStream is = new FileInputStream("data.txt");
    // is.close() 누락 → 파일 디스크립터 + 버퍼 메모리 누수
    // try-with-resources 사용 권장
}
```

#### 탐지 도구

```bash
# 힙 덤프 생성
jmap -dump:format=b,file=heap.hprof <PID>

# OOM 시 자동 덤프
-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/var/log/heap.hprof

# 실시간 모니터링
jstat -gcutil <PID> 1000   # 1초 간격 GC 통계

# 출력 예시:
#   S0     S1     E      O      M     CCS    YGC   YGCT   FGC  FGCT   CGC  CGCT   GCT
#   0.00  45.23  67.89  78.12  95.34  92.11   150  1.234    2  0.567    5  0.089  1.890
#   ↑ Survivor  ↑ Eden ↑ Old                  ↑ Young GC 횟수  ↑ Full GC 횟수
```

### 4.3 STW 최소화 전략

| 전략 | 설명 | 효과 |
|------|------|------|
| **GC 알고리즘 선택** | ZGC/Shenandoah 사용 | STW < 1ms |
| **힙 크기 최적화** | 너무 크면 Full GC 시 오래 걸림 | GC 시간 단축 |
| **객체 할당률 감소** | 불필요한 객체 생성 줄이기 | GC 빈도 감소 |
| **객체 풀링** | 자주 쓰는 객체 재사용 | 할당/GC 부담 감소 |
| **Off-Heap 메모리** | `ByteBuffer.allocateDirect()` | GC 대상 제외 |
| **Escape Analysis** | JIT가 힙 대신 스택 할당 | GC 대상 자체를 줄임 |

```java
// Escape Analysis 예시 - JIT 최적화
Point createPoint() {
    Point p = new Point(1, 2); // 이 객체는 메서드 밖으로 탈출하지 않음
    return p.x + p.y;          // JIT가 스택 할당 또는 스칼라 치환
}
// → 힙 할당 없음 → GC 부담 없음
```

---

## 5. 면접 질문 & 답변

### Q1. Mark & Sweep과 Reference Counting의 차이점과 각각의 한계는?

**A1.**

**Reference Counting**은 각 객체의 참조 횟수를 추적하여 0이 되면 즉시 해제한다. 장점은 즉시 회수와 예측 가능한 성능이지만, **순환 참조를 해결할 수 없다**는 치명적 단점이 있다. Python은 이를 보완하기 위해 별도의 순환 참조 탐지기를 함께 사용한다. 또한 참조 카운트 갱신 시 멀티스레드 환경에서 원자적 연산이 필요하여 오버헤드가 발생한다.

**Mark & Sweep**은 GC Root에서 도달 가능한 객체를 마킹한 후 나머지를 해제한다. 순환 참조를 자연스럽게 해결하지만, **Stop-The-World**가 필요하고 **외부 단편화**가 발생한다. 이를 보완한 것이 Mark-Compact(압축으로 단편화 해결)와 Copying GC(반공간 복사로 단편화 해결)이다.

실무에서는 두 방식을 조합하기도 한다. CPython은 Reference Counting을 기본으로 하되, 순환 참조 탐지를 위해 세대별 Mark & Sweep을 보조적으로 사용한다.

---

### Q2. G1 GC의 동작 원리와 CMS 대비 장점은?

**A2.**

G1 GC는 힙을 동일 크기의 **Region**으로 분할하고, 각 Region을 Eden/Survivor/Old/Humongous 중 하나로 동적 할당한다. "Garbage First"라는 이름처럼 **쓰레기가 가장 많은 Region부터 우선 수거**하여 최소 비용으로 최대 메모리를 회수한다.

CMS 대비 핵심 장점:
1. **예측 가능한 STW**: `-XX:MaxGCPauseMillis`로 목표 정지 시간 설정 가능. G1은 수거할 Region 수를 조절하여 목표 시간을 맞춘다.
2. **단편화 해결**: CMS는 Mark-Sweep만 수행하여 단편화가 누적되면 Serial Full GC가 발생한다. G1은 Region 단위 Copying으로 압축 효과를 얻는다.
3. **대형 객체 처리**: Humongous Region으로 Region 크기의 50%를 초과하는 객체를 별도 관리한다.
4. **Mixed GC**: Young과 Old를 함께 수거하여 Old Gen 회수를 점진적으로 수행한다.

---

### Q3. Rust는 GC 없이 어떻게 메모리 안전성을 보장하는가?

**A3.**

Rust는 **소유권(Ownership) 시스템**을 통해 컴파일 타임에 메모리 안전성을 보장한다.

핵심 메커니즘 3가지:
1. **소유권 규칙**: 모든 값은 정확히 하나의 소유자를 가지며, 소유자가 스코프를 벗어나면 자동으로 `drop`(해제)된다. 이는 C++의 RAII와 유사하지만 컴파일러가 강제한다.
2. **빌림 규칙**: 불변 참조(`&T`)는 동시에 여러 개 가능하지만, 가변 참조(`&mut T`)는 동시에 하나만 허용된다. 이로써 데이터 레이스를 컴파일 타임에 방지한다.
3. **수명(Lifetime)**: 참조가 원본 데이터보다 오래 살 수 없음을 컴파일러가 검증하여 댄글링 포인터를 원천 차단한다.

GC 대비 장점은 **런타임 오버헤드가 없다**는 것이다. STW도 없고, GC 스레드도 없다. 단점은 학습 곡선이 가파르고, 복잡한 자료구조(그래프 등)에서는 `Rc<T>`, `RefCell<T>` 같은 런타임 참조 카운팅을 사용해야 할 수 있다.

---

## 6. 핵심 질문 답변

### Generational GC가 효율적인 이유: 약한 세대 가설의 통계적 근거

#### 약한 세대 가설 (Weak Generational Hypothesis)

1983년 Lieberman과 Hewitt가 제안한 이 가설은 두 가지 관찰에 기반한다:

> **관찰 1**: 대부분의 객체는 생성 직후 매우 짧은 시간 내에 도달 불가능해진다 (Infant Mortality).
> **관찰 2**: 오래 생존한 객체일수록 앞으로도 계속 생존할 확률이 높다.

#### 통계적 근거

실제 애플리케이션 측정 결과:

```
일반적인 Java 애플리케이션에서:
- 생성된 객체의 약 80~98%가 첫 번째 Minor GC 이전에 사망
- Young Generation에서 Old로 승격되는 객체는 전체의 1~5%
- Old Generation의 객체 중 GC 대상이 되는 비율은 매우 낮음

객체 수명 분포:
수명 < 1ms    : ████████████████████████████ 60%
수명 1~10ms   : ████████████ 25%
수명 10~100ms : ████ 8%
수명 100ms~1s : ██ 4%
수명 > 1s     : █ 3%  ← 이들이 Old Generation으로 승격
```

#### Generational GC의 효율성 분석

**비세대별 GC (Non-Generational)**:
```
매 GC마다 전체 힙 스캔:
비용 = O(전체 힙 크기) = O(H)
빈도 = 높음 (Young 객체가 빨리 채우므로)
총 비용 = 높은 빈도 × 큰 비용 = 매우 높음
```

**세대별 GC (Generational)**:
```
Minor GC: Young Generation만 스캔
  비용 = O(Young Gen 크기) ≪ O(H)
  빈도 = 높음
  회수율 = 80~98% (대부분 죽어있으므로)
  복사 비용 = O(생존 객체) = 매우 적음

Major GC: Old Generation 포함 스캔
  비용 = O(H)
  빈도 = 매우 낮음 (Old Gen이 천천히 차므로)

총 비용 = (높은 빈도 × 작은 비용) + (낮은 빈도 × 큰 비용) = 훨씬 낮음
```

#### 효율성의 수학적 직관

```
가정:
- 전체 힙 H = 1GB, Young Gen Y = 256MB, Old Gen O = 768MB
- 객체 생존율: Young 5%, Old 95%
- 비세대별 GC: 매번 1GB 스캔, 1초 소요

세대별 GC:
- Minor GC: 256MB 스캔, 0.25초 → 생존 객체 12.8MB만 복사 → 실제 ~5ms
- Major GC: 1GB 스캔, 1초 → 하지만 10배 덜 자주 발생

결과: 같은 시간 동안 처리량 5~10배 향상
```

#### 핵심 정리

| 요소 | 비세대별 GC | Generational GC |
|------|------------|-----------------|
| 스캔 범위 | 전체 힙 | Young Gen (작음) |
| GC 빈도 | 동일 | Minor 자주, Major 드물게 |
| 복사/이동 비용 | 전체 생존 객체 | Young 생존 객체 (매우 적음) |
| STW 시간 | 길고 균일 | Minor 짧음, Major 길지만 드묾 |
| 단편화 | 전체 힙 | Young은 Copying으로 해결 |

Generational GC는 약한 세대 가설이라는 **경험적으로 검증된 통계적 사실**을 활용하여, 가장 효과적인 곳(Young Generation)에 GC 노력을 집중함으로써 **최소 비용으로 최대 메모리를 회수**하는 전략이다. 이것이 현대 거의 모든 프로덕션 GC(G1, ZGC, .NET GC, V8 GC 등)가 세대별 접근을 채택하는 이유다.
