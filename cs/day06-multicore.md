# Day 6 - 컴퓨터 구조: 멀티코어, 캐시 일관성(MESI), 메모리 배리어

---

## 1. 핵심 질문

> **멀티코어 프로세서에서 한 코어가 공유 변수를 수정했을 때, 다른 코어는 언제 그 변경된 값을 볼 수 있는가?**

이 질문은 멀티코어 시스템의 근본적인 문제를 관통한다. 각 코어는 자신만의 캐시를 가지고 있으며, 메인 메모리의 동일한 데이터에 대해 서로 다른 복사본을 보유할 수 있다. 이로 인해 **가시성(Visibility)** 문제가 발생하며, 이를 해결하기 위한 하드웨어/소프트웨어 메커니즘을 이해하는 것이 핵심이다.

---

## 2. 개념 설명

### 2.1 멀티코어 아키텍처

현대 프로세서는 하나의 칩 안에 여러 코어를 탑재한다. 각 코어는 독립적인 실행 유닛을 가지며, 메모리 계층 구조를 공유한다.

```
┌─────────────────────────────────────────────────┐
│                    CPU Package                   │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  Core 0  │  │  Core 1  │  │  Core 2  │ ...  │
│  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │      │
│  │ │L1 I/D│ │  │ │L1 I/D│ │  │ │L1 I/D│ │      │
│  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │      │
│  │ ┌──────┐ │  │ ┌──────┐ │  │ ┌──────┐ │      │
│  │ │  L2  │ │  │ │  L2  │ │  │ │  L2  │ │      │
│  │ └──────┘ │  │ └──────┘ │  │ └──────┘ │      │
│  └──────────┘  └──────────┘  └──────────┘      │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │            공유 L3 캐시 (LLC)              │   │
│  └──────────────────────────────────────────┘   │
│                                                  │
│  ┌──────────────────────────────────────────┐   │
│  │     버스 / 링 인터커넥트 / 메시 네트워크    │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
                        │
                ┌───────────────┐
                │   메인 메모리   │
                │   (DRAM)      │
                └───────────────┘
```

**각 계층의 특성:**

| 캐시 레벨 | 소유 | 용량 (일반적) | 지연 시간 | 역할 |
|-----------|------|-------------|----------|------|
| L1 (I/D) | 코어 전용 | 32~64KB | ~1ns (4 사이클) | 명령어/데이터 분리, 최고속 접근 |
| L2 | 코어 전용 | 256KB~1MB | ~3-5ns (12 사이클) | L1 미스 시 백업 |
| L3 (LLC) | 전체 코어 공유 | 8~64MB | ~10-20ns (40 사이클) | 코어 간 데이터 공유 지점 |
| 메인 메모리 | 시스템 전체 | GB 단위 | ~60-100ns | 최종 데이터 저장소 |

**인터커넥트 방식:**
- **공유 버스(Shared Bus):** 초기 멀티코어에서 사용. 모든 코어가 하나의 버스를 공유하여 통신. 코어 수 증가 시 병목 발생.
- **링 인터커넥트(Ring):** Intel에서 사용. 코어들이 링 형태로 연결. 확장성이 버스보다 우수.
- **메시 네트워크(Mesh):** 최신 서버 프로세서에서 사용. 코어들이 격자 형태로 연결. 최고의 확장성.

---

### 2.2 캐시 일관성 문제: 왜 발생하는가

캐시 일관성(Cache Coherence) 문제는 **여러 코어가 동일한 메모리 주소의 데이터를 각자의 캐시에 복사본으로 보유**할 때 발생한다. 한 코어가 자신의 캐시에서 값을 수정하면, 다른 코어의 캐시에는 여전히 이전 값(stale data)이 남아 있게 된다.

**발생 근본 원인:**
1. **성능을 위한 캐시 도입:** 메인 메모리 접근은 느리므로 각 코어에 전용 캐시를 둔다.
2. **쓰기 지연:** 캐시에 쓴 값이 즉시 메인 메모리나 다른 캐시에 반영되지 않는다.
3. **복사본 분산:** 같은 주소의 데이터가 여러 캐시에 동시에 존재할 수 있다.

**구체적 시나리오 — 두 코어가 변수 X를 공유:**

```
초기 상태: 메모리의 X = 0, Core0 캐시의 X = 0, Core1 캐시의 X = 0

[시간 T1] Core0: X = 1 (Core0의 L1 캐시에만 기록)
           → Core0 캐시: X = 1
           → Core1 캐시: X = 0  ← stale!
           → 메인 메모리: X = 0  ← stale!

[시간 T2] Core1: read X → 0을 읽음 (자신의 캐시에서)
           → Core0이 쓴 1이 아닌 0을 읽는다!

이것이 캐시 일관성 문제의 본질이다.
```

**일관성이 보장되어야 하는 두 가지 속성:**
- **쓰기 전파(Write Propagation):** 한 코어의 쓰기가 다른 모든 코어에게 보여야 한다.
- **쓰기 직렬화(Write Serialization):** 동일 주소에 대한 쓰기들이 모든 코어에서 같은 순서로 관찰되어야 한다.

---

### 2.3 MESI 프로토콜

MESI는 캐시 일관성을 하드웨어 수준에서 보장하는 가장 대표적인 프로토콜이다. 각 캐시 라인은 4가지 상태 중 하나를 가진다.

**4가지 상태:**

| 상태 | 의미 | 메모리와 일치? | 다른 캐시에 존재? | 쓰기 가능? |
|------|------|--------------|-----------------|-----------|
| **M (Modified)** | 이 캐시만 가지고 있고, 수정됨 | ✗ (dirty) | ✗ | ✓ (즉시) |
| **E (Exclusive)** | 이 캐시만 가지고 있고, 수정 안 됨 | ✓ (clean) | ✗ | ✓ (M으로 전이) |
| **S (Shared)** | 여러 캐시가 가지고 있음, 수정 안 됨 | ✓ (clean) | ✓ | ✗ (무효화 필요) |
| **I (Invalid)** | 유효하지 않은 캐시 라인 | - | - | ✗ (미스 처리) |

**상태 전이 조건 상세:**

```
                    ┌──────────┐
         BusRd/     │          │  PrWr/
         Flush ───→ │ Invalid  │ ←─── BusRdX (다른 코어가 쓰기 요청)
                    │   (I)    │
                    └────┬─────┘
                PrRd │         │ PrRd (다른 캐시에 없음)
          (다른 캐시에 │         │
            있음)     ▼         ▼
              ┌──────────┐  ┌──────────┐
              │ Shared   │  │Exclusive │
              │   (S)    │  │   (E)    │
              └────┬─────┘  └────┬─────┘
                   │  PrWr       │ PrWr
                   │  (BusRdX    │ (버스 트랜잭션 불필요,
                   │   발생)     │  조용히 전이)
                   ▼             ▼
              ┌──────────────────────┐
              │     Modified (M)     │
              └──────────────────────┘
```

**주요 전이 시나리오:**

1. **I → E (PrRd, 다른 캐시에 없음):** 코어가 읽기 요청. 다른 캐시에 해당 라인이 없으면 메모리에서 가져와 Exclusive 상태로 설정.
2. **I → S (PrRd, 다른 캐시에 있음):** 코어가 읽기 요청. 다른 캐시에 이미 있으면 Shared 상태로 설정.
3. **E → M (PrWr):** Exclusive 상태에서 쓰기. 이미 독점이므로 버스 트랜잭션 없이 Modified로 전이. 이것이 E 상태의 핵심 이점.
4. **S → I (BusRdX):** 다른 코어가 쓰기 위해 무효화 요청을 보냄. 자신의 캐시 라인을 Invalid로 전이.
5. **S → M (PrWr):** Shared 상태에서 쓰기. BusRdX(또는 BusUpgr)를 발생시켜 다른 캐시의 복사본을 무효화한 후 Modified로 전이.
6. **M → S (BusRd):** 다른 코어가 읽기 요청. 수정된 데이터를 메모리에 쓰고(Write-back) Shared로 전이.
7. **M → I (BusRdX):** 다른 코어가 쓰기 요청. 수정된 데이터를 메모리에 쓰고 Invalid로 전이.

**버스 신호 정리:**
- **BusRd:** 다른 코어의 읽기 요청 (캐시 미스)
- **BusRdX:** 다른 코어의 쓰기 요청 (해당 라인의 독점 소유권 요청)
- **BusUpgr:** S → M 전이 시 사용 (데이터 전송 없이 무효화만)
- **Flush:** 수정된 데이터를 버스에 내보냄

---

### 2.4 스누핑 vs 디렉토리 기반 프로토콜

캐시 일관성 프로토콜은 **무효화 메시지를 전달하는 방식**에 따라 두 가지로 나뉜다.

**스누핑(Snooping) 기반:**
- 모든 캐시가 공유 버스를 **감시(snoop)** 한다.
- 한 코어가 버스에 요청을 보내면, 모든 코어가 이를 관찰하고 자신의 캐시 상태를 갱신한다.
- 장점: 구현이 단순하고 지연 시간이 짧다 (브로드캐스트).
- 단점: 코어 수가 많아지면 버스 대역폭이 병목. 일반적으로 8~16코어까지 적합.
- 사용 예: Intel의 데스크톱/노트북 프로세서.

**디렉토리(Directory) 기반:**
- 중앙 디렉토리가 각 캐시 라인의 공유 상태를 추적한다.
- 무효화가 필요한 코어에게만 **포인트-투-포인트(point-to-point)** 메시지를 보낸다.
- 장점: 버스 대역폭을 절약. 수십~수백 코어로 확장 가능.
- 단점: 디렉토리 조회에 추가 지연 시간 발생. 디렉토리 저장 공간 필요.
- 사용 예: AMD EPYC (ccNUMA), 대규모 서버 프로세서.

| 비교 항목 | 스누핑 | 디렉토리 |
|-----------|--------|---------|
| 메시지 방식 | 브로드캐스트 | 포인트-투-포인트 |
| 확장성 | 낮음 (8~16코어) | 높음 (수백 코어) |
| 지연 시간 | 낮음 | 상대적으로 높음 |
| 대역폭 사용 | 높음 | 낮음 |
| 구현 복잡도 | 단순 | 복잡 |

---

### 2.5 메모리 배리어(Memory Barrier/Fence)

**왜 필요한가?**

MESI 프로토콜이 캐시 일관성을 보장하더라도, CPU는 성능 최적화를 위해 **명령어 재배치(reordering)** 를 수행한다. 이로 인해 프로그래머가 작성한 순서와 실제 메모리 접근 순서가 달라질 수 있다.

```
// 프로그래머가 작성한 코드
store(data, 42);    // ①
store(flag, true);  // ②

// CPU가 실제로 실행할 수 있는 순서 (Store-Store 재배치)
store(flag, true);  // ② 먼저!
store(data, 42);    // ① 나중에

// 다른 코어에서:
if (load(flag) == true)
    use(load(data));  // data가 아직 42가 아닐 수 있다!
```

**재배치가 발생하는 이유:**
1. **Store Buffer:** 쓰기를 버퍼에 넣고 나중에 캐시에 반영. 쓰기 지연 시간을 숨긴다.
2. **Invalidation Queue:** 무효화 메시지를 큐에 넣고 나중에 처리. 응답 지연을 줄인다.
3. **비순차 실행(Out-of-Order Execution):** CPU가 독립적인 명령어를 먼저 실행.

**메모리 배리어의 종류:**

| 배리어 | 방지하는 재배치 | 의미 |
|--------|---------------|------|
| **LoadLoad** | Load → Load | 배리어 이전의 모든 읽기가 이후의 읽기보다 먼저 완료 |
| **StoreStore** | Store → Store | 배리어 이전의 모든 쓰기가 이후의 쓰기보다 먼저 완료 |
| **LoadStore** | Load → Store | 배리어 이전의 모든 읽기가 이후의 쓰기보다 먼저 완료 |
| **StoreLoad** | Store → Load | 배리어 이전의 모든 쓰기가 이후의 읽기보다 먼저 완료. **가장 비용이 크다** |

**StoreLoad가 가장 비싼 이유:**
- Store Buffer를 완전히 비워야(flush) 한다.
- 다른 배리어는 순서만 보장하면 되지만, StoreLoad는 쓰기가 실제로 다른 코어에 보이도록 강제한다.
- x86에서 `mfence` 명령어가 이에 해당한다.

**하드웨어 수준 동작:**
- **Store Buffer Flush:** StoreStore/StoreLoad 배리어는 Store Buffer의 내용을 캐시에 반영하도록 강제.
- **Invalidation Queue Drain:** LoadLoad/LoadStore 배리어는 Invalidation Queue의 무효화 메시지를 처리하도록 강제.

```
// 올바른 코드 (배리어 삽입)
store(data, 42);
StoreStore_barrier();  // data 쓰기가 반드시 먼저 완료
store(flag, true);

// 다른 코어:
if (load(flag) == true) {
    LoadLoad_barrier();  // flag 읽기 이후의 읽기가 최신 값을 보도록
    use(load(data));     // 이제 반드시 42를 읽는다
}
```

---

### 2.6 메모리 순서 모델

CPU 아키텍처마다 허용하는 재배치의 범위가 다르다. 이를 **메모리 순서 모델(Memory Ordering Model)** 이라 한다.

**Sequential Consistency (SC) — 가장 엄격:**
- 모든 코어의 메모리 연산이 하나의 전역 순서로 인터리빙된 것처럼 보인다.
- 어떤 재배치도 허용하지 않는다.
- 프로그래머에게 가장 직관적이지만, 하드웨어 최적화를 크게 제한하여 성능이 낮다.
- 실제로 이 모델을 사용하는 상용 CPU는 거의 없다.

**Total Store Order (TSO) — x86/x64:**
- Store → Load 재배치만 허용한다 (Store Buffer 때문).
- Load → Load, Load → Store, Store → Store 재배치는 금지.
- 프로그래머에게 비교적 친화적. 대부분의 경우 배리어 없이도 올바르게 동작.
- x86이 이 모델을 사용하므로, x86에서 잘 동작하던 코드가 ARM에서 깨질 수 있다.

**Relaxed (Weak) Ordering — ARM, RISC-V, PowerPC:**
- 거의 모든 종류의 재배치를 허용한다.
- 최대한의 하드웨어 최적화가 가능하여 전력 효율이 높다.
- 프로그래머가 필요한 곳에 명시적으로 배리어를 삽입해야 한다.
- ARM의 `dmb`, `dsb`, `isb` 명령어가 이에 해당.

| 재배치 종류 | SC | TSO (x86) | Relaxed (ARM) |
|------------|-----|-----------|---------------|
| Load → Load | ✗ | ✗ | ✓ |
| Load → Store | ✗ | ✗ | ✓ |
| Store → Store | ✗ | ✗ | ✓ |
| Store → Load | ✗ | ✓ | ✓ |

**실무적 의미:**
- x86에서 개발하고 ARM 서버(AWS Graviton 등)로 배포할 때, 동기화 코드에서 버그가 발생할 수 있다.
- 고수준 언어의 동기화 프리미티브(Java `volatile`, C++ `std::atomic`)를 사용하면 컴파일러가 아키텍처에 맞는 배리어를 자동 삽입한다.

---

### 2.7 False Sharing

**정의:** 서로 다른 코어가 **논리적으로 독립적인 변수**를 수정하지만, 해당 변수들이 **같은 캐시 라인**에 위치하여 불필요한 캐시 무효화가 반복 발생하는 현상.

**왜 발생하는가:**
- 캐시 일관성 프로토콜은 **캐시 라인 단위**(보통 64바이트)로 동작한다.
- 변수 A와 변수 B가 같은 64바이트 캐시 라인에 있으면, Core0이 A를 수정할 때 Core1의 캐시 라인(B 포함)도 무효화된다.
- Core1이 B를 읽으려면 캐시 미스가 발생하여 다시 가져와야 한다.

```
캐시 라인 (64 bytes)
┌────────────────────────────────────────┐
│  counter_core0  │  counter_core1  │ ... │  ← 같은 캐시 라인!
└────────────────────────────────────────┘

Core0: counter_core0++ → 캐시 라인 Modified → Core1의 캐시 라인 Invalid
Core1: counter_core1++ → 캐시 미스! → 다시 가져옴 → Modified → Core0 Invalid
Core0: counter_core0++ → 캐시 미스! → 다시 가져옴 → ...

→ 핑퐁(ping-pong) 현상: 캐시 라인이 코어 간에 계속 왕복
```

**성능 영향:**
- False Sharing이 발생하면 캐시 미스율이 급증하여 성능이 **10배~100배** 저하될 수 있다.
- 각 캐시 라인 전송에 L3 접근 지연(~40 사이클) 이상이 소요된다.
- 코어 수가 많을수록 무효화 트래픽이 증가하여 더 심해진다.

---

## 3. 예시

### 3.1 MESI 상태 전이 시나리오 (2코어가 변수 X를 읽기/쓰기)

```
초기 상태: X는 어떤 캐시에도 없음. 메모리의 X = 0

[Step 1] Core0: read X
  → Core0이 BusRd 발생. 다른 캐시에 X 없음.
  → 메모리에서 X = 0 로드.
  → Core0 캐시: X = 0, 상태 = E (Exclusive)

[Step 2] Core1: read X
  → Core1이 BusRd 발생. Core0이 스누핑하여 자신이 X를 가지고 있음을 알림.
  → Core0: E → S, Core1: I → S
  → Core0 캐시: X = 0 (S), Core1 캐시: X = 0 (S)

[Step 3] Core0: write X = 1
  → Core0이 BusUpgr(또는 BusRdX) 발생. Core1의 X를 무효화.
  → Core1: S → I
  → Core0: S → M, X = 1
  → Core0 캐시: X = 1 (M), Core1 캐시: X = Invalid

[Step 4] Core1: read X
  → Core1이 BusRd 발생. Core0이 스누핑.
  → Core0은 Modified 상태이므로 데이터를 버스에 Flush (X = 1을 메모리에 쓰기).
  → Core0: M → S, Core1: I → S
  → Core0 캐시: X = 1 (S), Core1 캐시: X = 1 (S), 메모리: X = 1

[Step 5] Core1: write X = 2
  → Core1이 BusUpgr 발생. Core0의 X를 무효화.
  → Core0: S → I
  → Core1: S → M, X = 2
  → Core1 캐시: X = 2 (M), Core0 캐시: X = Invalid
```

### 3.2 False Sharing 발생 코드와 해결 (C++)

**문제 코드:**
```cpp
#include <thread>
#include <chrono>
#include <iostream>

struct Counters {
    long counter0;  // 8 bytes
    long counter1;  // 8 bytes — 같은 캐시 라인에 위치!
};

Counters counters{};

void increment(long& counter) {
    for (int i = 0; i < 100'000'000; i++)
        counter++;
}

int main() {
    auto start = std::chrono::high_resolution_clock::now();
    std::thread t0(increment, std::ref(counters.counter0));
    std::thread t1(increment, std::ref(counters.counter1));
    t0.join(); t1.join();
    auto end = std::chrono::high_resolution_clock::now();
    std::cout << std::chrono::duration_cast<std::chrono::milliseconds>(end - start).count()
              << "ms\n";  // ~1500ms (False Sharing 발생)
}
```

**해결 — 패딩으로 캐시 라인 분리:**
```cpp
struct alignas(64) PaddedCounter {
    long counter;
    // 나머지 56바이트는 패딩으로 채워져 다음 변수가 다른 캐시 라인에 위치
};

PaddedCounter counters[2]{};

// 사용: counters[0].counter, counters[1].counter
// 결과: ~300ms (5배 이상 빨라짐)
```

Java에서는 `@Contended` 어노테이션 또는 수동 패딩으로 해결:
```java
// Java 8+
@sun.misc.Contended
class PaddedCounter {
    volatile long counter;
}
```

### 3.3 메모리 배리어 없이 발생하는 버그 시나리오

**전형적인 Double-Checked Locking 버그 (배리어 없는 경우):**

```
// 공유 변수
Object* instance = nullptr;
bool initialized = false;

// Thread A (생산자)
instance = new Object();  // ① 객체 생성 + 필드 초기화
initialized = true;       // ② 플래그 설정

// Thread B (소비자)
if (initialized) {            // ③ 플래그 확인
    instance->doSomething();  // ④ 객체 사용
}
```

**배리어 없이 발생하는 문제:**
1. CPU가 ①과 ②를 재배치하여 ②가 먼저 실행될 수 있다 (Store-Store 재배치).
2. Thread B가 `initialized = true`를 보고 ④를 실행하지만, `instance`의 필드가 아직 초기화되지 않았다.
3. 결과: 초기화되지 않은 객체에 접근 → **정의되지 않은 동작(UB)** 또는 크래시.

**해결:**
```
// Thread A
instance = new Object();
StoreStore_barrier();   // 객체 초기화가 반드시 먼저 완료
initialized = true;

// Thread B
if (initialized) {
    LoadLoad_barrier();   // 최신 instance 값을 읽도록 보장
    instance->doSomething();
}
```

### 3.4 Java volatile / C++ atomic과 메모리 배리어의 관계

고수준 언어의 동기화 키워드는 내부적으로 메모리 배리어를 삽입한다.

**Java `volatile`:**
- volatile 쓰기 전에 **StoreStore** 배리어 삽입 → 이전 쓰기가 모두 완료.
- volatile 쓰기 후에 **StoreLoad** 배리어 삽입 → 쓰기가 다른 코어에 보이도록.
- volatile 읽기 후에 **LoadLoad + LoadStore** 배리어 삽입 → 이후 연산이 최신 값 기반.

```java
// Java volatile의 내부 동작
volatile boolean flag;

// flag = true; 는 다음과 같이 변환됨:
StoreStore_barrier();
store(flag, true);
StoreLoad_barrier();

// boolean f = flag; 는 다음과 같이 변환됨:
boolean f = load(flag);
LoadLoad_barrier();
LoadStore_barrier();
```

**C++ `std::atomic`:**
- 메모리 순서를 명시적으로 지정할 수 있다:
  - `memory_order_seq_cst` (기본값): 모든 배리어. Java volatile과 유사.
  - `memory_order_acquire`: LoadLoad + LoadStore. 읽기 측에서 사용.
  - `memory_order_release`: StoreStore + LoadStore. 쓰기 측에서 사용.
  - `memory_order_relaxed`: 배리어 없음. 원자성만 보장.

```cpp
std::atomic<bool> flag{false};
int data = 0;

// 생산자
data = 42;
flag.store(true, std::memory_order_release);
// → StoreStore 배리어: data = 42가 반드시 flag 쓰기 전에 완료

// 소비자
if (flag.load(std::memory_order_acquire)) {
// → LoadLoad 배리어: flag 읽기 이후의 읽기가 최신 값을 보도록
    assert(data == 42);  // 항상 성공
}
```

**x86 vs ARM에서의 차이:**
- x86 (TSO): `memory_order_acquire/release`는 추가 명령어 없이 컴파일됨 (하드웨어가 이미 보장).
- ARM (Relaxed): `memory_order_acquire`는 `dmb ishld`, `release`는 `dmb ish` 명령어로 변환됨.

---

## 4. CS에서의 활용

### 4.1 멀티스레드 프로그래밍에서의 가시성 문제

가시성 문제는 멀티스레드 프로그래밍의 가장 미묘한 버그 원인이다.

- **문제:** 한 스레드가 쓴 값이 다른 스레드에 즉시 보이지 않는다. 단일 코어에서는 재현되지 않아 디버깅이 극히 어렵다.
- **해결 원칙:** 공유 변수에 접근할 때는 반드시 동기화 메커니즘(lock, volatile, atomic)을 사용한다.
- **실무 사례:** 플래그 기반 스레드 종료 신호, 싱글턴 패턴의 Double-Checked Locking, 생산자-소비자 큐.

### 4.2 Lock-free 자료구조

Lock-free 자료구조는 뮤텍스 없이 CAS(Compare-And-Swap) 연산과 메모리 배리어를 활용하여 동시성을 달성한다.

- **CAS 연산:** 원자적으로 "현재 값이 기대값과 같으면 새 값으로 교체"를 수행. MESI 프로토콜의 독점 소유권 획득과 직결.
- **ABA 문제:** CAS가 값만 비교하므로, A → B → A 변경을 감지하지 못함. 버전 카운터로 해결.
- **예시:** `java.util.concurrent.ConcurrentLinkedQueue`, Linux 커널의 lock-free 리스트.
- **메모리 배리어 필수:** Lock-free 코드에서 배리어를 빠뜨리면 x86에서는 동작하지만 ARM에서 깨지는 이식성 버그가 발생한다.

### 4.3 DB의 동시성 제어와의 유사성

캐시 일관성 프로토콜과 데이터베이스의 동시성 제어는 놀라울 정도로 유사하다.

| CPU 캐시 일관성 | DB 동시성 제어 |
|----------------|---------------|
| MESI 무효화 | 비관적 잠금 (Exclusive Lock) |
| 캐시 라인 상태 (M/E/S/I) | 잠금 모드 (X-lock, S-lock) |
| Store Buffer (지연 쓰기) | WAL (Write-Ahead Log) |
| 메모리 배리어 | 트랜잭션 격리 수준 |
| Sequential Consistency | Serializable 격리 |
| TSO | Snapshot Isolation |
| False Sharing | Lock Contention (핫 레코드) |

핵심 통찰: 두 시스템 모두 **성능(동시성)과 일관성 사이의 트레이드오프**를 다루며, 엄격한 일관성일수록 성능이 낮아진다.

---

## 5. 면접 질문 & 답변

### Q1. MESI 프로토콜에서 Exclusive 상태가 왜 필요한가? Shared와 Modified만으로 충분하지 않은가?

**A:** Exclusive 상태는 **성능 최적화**를 위해 존재한다. 만약 E 상태가 없다면, 한 코어만 데이터를 가지고 있어도 S 상태가 되고, 쓰기 시 반드시 버스에 무효화 메시지(BusUpgr)를 보내야 한다. E 상태에서는 이 코어가 유일한 소유자임을 알고 있으므로, **버스 트랜잭션 없이** 바로 M 상태로 전이할 수 있다. 이는 단일 스레드가 데이터를 반복적으로 읽고 쓰는 일반적인 패턴에서 버스 트래픽을 크게 줄여준다.

### Q2. x86에서 개발한 멀티스레드 코드를 ARM 서버로 이식할 때 주의할 점은?

**A:** x86은 TSO(Total Store Order) 모델로 Store→Load 재배치만 허용하지만, ARM은 Relaxed 모델로 거의 모든 재배치를 허용한다. 따라서:
1. x86에서 배리어 없이 우연히 동작하던 코드가 ARM에서 깨질 수 있다.
2. 저수준 동기화 코드(lock-free 자료구조 등)는 반드시 `std::atomic`이나 언어 수준의 동기화 프리미티브를 사용해야 한다.
3. 컴파일러 배리어(`asm volatile("" ::: "memory")`)는 CPU 재배치를 막지 못하므로 불충분하다.
4. 실제 ARM 하드웨어에서 스트레스 테스트를 수행해야 한다. 에뮬레이터에서는 재현되지 않을 수 있다.

### Q3. False Sharing은 어떻게 탐지하고 해결하는가?

**A:**
- **탐지:** `perf c2c`(Linux), Intel VTune의 "Memory Access Analysis", `perf stat`에서 L1 캐시 미스율 확인. 특정 캐시 라인에 대한 HITM(Hit Modified) 이벤트가 높으면 False Sharing 의심.
- **해결:**
  1. 패딩: 변수 사이에 캐시 라인 크기만큼 패딩 삽입 (`alignas(64)`).
  2. 구조체 재배치: 같은 스레드가 접근하는 변수를 같은 캐시 라인에 모으고, 다른 스레드가 접근하는 변수는 분리.
  3. 스레드-로컬 저장소: 각 스레드가 자신만의 카운터를 사용하고 마지막에 합산.
  4. Java: `@Contended` 어노테이션 사용 (`-XX:-RestrictContended` JVM 옵션 필요).

---

## 6. 핵심 질문 답변

> **멀티코어 프로세서에서 한 코어가 공유 변수를 수정했을 때, 다른 코어는 언제 그 변경된 값을 볼 수 있는가?**

이 과정을 MESI 프로토콜과 메모리 배리어를 통해 단계별로 설명한다.

### 단계 1: 쓰기 발생 — Store Buffer에 진입

Core0이 `X = 1`을 실행하면, 값은 즉시 캐시에 쓰이지 않고 **Store Buffer**에 들어간다. Store Buffer는 쓰기 지연 시간을 숨겨 CPU 파이프라인이 멈추지 않도록 하는 하드웨어 큐이다.

```
Core0: store X = 1 → [Store Buffer: X = 1] → 아직 캐시/메모리에 미반영
```

이 시점에서 Core1은 X의 변경을 전혀 알 수 없다.

### 단계 2: Store Buffer에서 캐시로 — MESI 프로토콜 작동

Store Buffer의 항목이 캐시에 반영될 때, MESI 프로토콜이 작동한다.

1. Core0이 X가 포함된 캐시 라인의 **독점 소유권**을 요청한다 (BusRdX).
2. 버스(또는 인터커넥트)를 통해 이 요청이 브로드캐스트된다.
3. Core1이 이를 스누핑하고, 자신의 캐시에 X가 있다면:
   - S 상태 → I (Invalid)로 전이하고 ACK 응답.
   - M 상태 → 데이터를 Flush하고 I로 전이.
4. Core0이 모든 ACK를 받으면, 캐시 라인을 **M (Modified)** 상태로 설정하고 X = 1을 기록.

```
Core0 캐시: X = 1 (Modified)
Core1 캐시: X = Invalid
메모리: X = 0 (아직 이전 값)
```

### 단계 3: 다른 코어의 읽기 — 무효화된 캐시 라인 갱신

Core1이 X를 읽으려 하면:

1. Core1의 캐시에서 X는 Invalid → **캐시 미스** 발생.
2. Core1이 BusRd를 발생시킨다.
3. Core0이 스누핑하여 자신이 Modified 상태의 X를 가지고 있음을 알린다.
4. Core0이 X = 1을 버스에 Flush → 메모리에도 반영.
5. Core0: M → S, Core1: I → S.
6. Core1은 이제 X = 1을 읽는다.

### 단계 4: 메모리 배리어의 역할 — 순서 보장

위 과정에서 MESI는 **최종적 일관성**을 보장하지만, **언제** 보이는지는 보장하지 않는다. Store Buffer와 Invalidation Queue 때문이다.

**메모리 배리어가 하는 일:**

1. **쓰기 측 (StoreStore/Release 배리어):**
   - Store Buffer를 비우도록 강제한다.
   - 배리어 이전의 모든 쓰기가 캐시에 반영되고, MESI 무효화가 전파된 후에야 배리어 이후의 쓰기가 진행된다.

2. **읽기 측 (LoadLoad/Acquire 배리어):**
   - Invalidation Queue를 처리하도록 강제한다.
   - 큐에 쌓여 있던 무효화 메시지를 모두 적용하여, 이후의 읽기가 최신 캐시 상태를 기반으로 수행된다.

```
Core0 (생산자):                    Core1 (소비자):
  data = 42                          while (!flag) { }
  StoreStore_barrier()               LoadLoad_barrier()
  → Store Buffer flush               → Invalidation Queue drain
  → data=42가 캐시에 반영             → flag의 무효화 적용
  → MESI 무효화 전파                  → flag 캐시 미스 → 최신 값 읽기
  flag = true                        read data → 반드시 42
```

### 종합 정리

```
[프로그래머 코드]
     ↓
[컴파일러] ← 컴파일러 배리어로 재배치 방지
     ↓
[Store Buffer] ← StoreStore/StoreLoad 배리어로 flush 강제
     ↓
[MESI 프로토콜] ← 하드웨어가 캐시 간 일관성 보장 (무효화/전파)
     ↓
[Invalidation Queue] ← LoadLoad/LoadStore 배리어로 drain 강제
     ↓
[다른 코어의 캐시] ← 최신 값 도착
```

**결론:** 다른 코어가 변경된 값을 볼 수 있는 시점은:
1. **배리어 없이:** MESI가 최종적으로 보장하지만, Store Buffer/Invalidation Queue 지연으로 **비결정적**이다. 수 나노초~수 마이크로초 지연 가능.
2. **배리어 있으면:** 배리어가 Store Buffer flush와 Invalidation Queue drain을 강제하므로, 배리어 이후의 연산은 **반드시 최신 값**을 기반으로 수행된다.
3. **고수준 동기화(volatile, atomic, lock):** 내부적으로 적절한 배리어를 삽입하여 프로그래머가 하드웨어 세부사항을 몰라도 올바른 가시성을 보장받는다.