# Day 48 - 언어론: 동시성 모델 — 코루틴, 액터 모델, CSP

> 71일 CS 커리큘럼 · Day 48 · 프로그래밍 언어론 — 동시성(Concurrency) 심화

---

## 1. 핵심 질문

> **코루틴이 스레드보다 가벼운 이유는 무엇인가?**

이 질문에 대한 답은 문서 마지막 섹션(§6)에서 상세히 다룬다. 먼저 동시성 모델 전반을 이해한 뒤 돌아오자.

---

## 2. 개념 설명

### 2.1 코루틴 (Coroutine)

코루틴은 **실행을 중단(suspend)하고 재개(resume)할 수 있는 서브루틴**이다. OS 스레드와 달리 유저 스페이스에서 스케줄링된다.

#### 협력적(Cooperative) vs 선점적(Preemptive) 스케줄링

| 구분 | 협력적 | 선점적 |
|------|--------|--------|
| 전환 시점 | 코루틴이 **명시적으로 양보**(yield/await) | OS 타이머 인터럽트에 의해 **강제 전환** |
| 제어 주체 | 프로그래머 / 런타임 | OS 커널 |
| 기아(Starvation) 위험 | 있음 — 양보하지 않으면 독점 | 낮음 |
| 대표 예 | Python asyncio, Kotlin coroutine | OS 스레드, Go goroutine(부분 선점) |

#### 스케줄러

- 코루틴 스케줄러는 **유저 스페이스**에서 동작한다.
- 이벤트 루프(Python asyncio), M:N 스케줄러(Go), 디스패처(Kotlin) 등 구현 방식이 다양하다.
- 커널 모드 전환(syscall)이 불필요하므로 전환 비용이 극히 낮다.

#### 스택 크기 비교

| 항목 | OS 스레드 | 코루틴 |
|------|-----------|--------|
| 기본 스택 | 1~8 MB (리눅스 기본 8 MB) | 수 KB ~ 수십 KB |
| 확장 방식 | 고정 또는 가드 페이지 | 필요 시 동적 확장(stackless는 스택 없음) |
| 10만 개 생성 시 메모리 | ~800 GB (불가능) | ~수백 MB (가능) |

#### 컨텍스트 스위칭 비용

- **OS 스레드**: 커널 모드 전환 → 레지스터 저장/복원 → TLB 플러시 가능 → **1~10 μs**
- **코루틴**: 유저 스페이스에서 프로그램 카운터 + 소수 레지스터 저장 → **수십~수백 ns**

---

### 2.2 액터 모델 (Actor Model)

1973년 Carl Hewitt가 제안한 동시성 모델. 모든 것이 **액터(Actor)** 이다.

#### 핵심 원칙

1. **메시지 패싱**: 액터 간 통신은 오직 비동기 메시지로만 이루어진다.
2. **상태 격리**: 각 액터는 자신만의 상태를 가지며, 외부에서 직접 접근할 수 없다.
3. **메일박스(Mailbox)**: 수신된 메시지는 메일박스 큐에 쌓이고, 액터가 순차적으로 처리한다.

#### 액터가 메시지를 받으면 할 수 있는 3가지

- 새로운 액터를 **생성**한다.
- 다른 액터에게 메시지를 **전송**한다.
- 자신의 내부 상태를 **변경**한다.

#### 장단점

| 장점 | 단점 |
|------|------|
| 공유 상태 없음 → 락 불필요 | 메시지 순서 보장이 어려울 수 있음 |
| 분산 시스템에 자연스럽게 확장 | 디버깅이 복잡 (비동기 메시지 추적) |
| 장애 격리 (let-it-crash) | 메일박스 오버플로우 관리 필요 |

#### 대표 구현

- **Erlang/OTP**: 경량 프로세스(~300 워드 (~2.4KB, 64비트 기준)), 감독 트리(Supervision Tree)
- **Akka (Scala/Java)**: JVM 위 액터 시스템, Akka Cluster로 분산 확장
- **Elixir/Phoenix**: Erlang VM(BEAM) 위에서 동작

---

### 2.3 CSP (Communicating Sequential Processes)

1978년 Tony Hoare가 제안. **채널(Channel)** 을 통해 독립적인 프로세스가 통신한다.

#### 핵심 개념

- **프로세스**: 독립적으로 실행되는 순차적 코드 블록
- **채널**: 프로세스 간 데이터를 주고받는 타입이 있는 파이프
- **동기 통신**: 기본적으로 송신자와 수신자가 모두 준비될 때까지 블로킹 (Go의 unbuffered channel)

#### 액터 모델과의 차이

| 구분 | 액터 모델 | CSP |
|------|-----------|-----|
| 통신 대상 | 액터(이름/주소) | 채널(익명) |
| 통신 방식 | 비동기 (메일박스) | 동기 (기본) / 비동기 (버퍼 채널) |
| 결합도 | 액터 ID에 의존 | 채널에만 의존 → 느슨한 결합 |
| 대표 언어 | Erlang, Elixir | Go, Clojure (core.async) |

#### Go의 goroutine + channel

- goroutine: Go 런타임의 M:N 스케줄러가 관리하는 경량 스레드 (~2 KB 초기 스택)
- channel: goroutine 간 타입 안전한 통신 수단
- `select` 문으로 여러 채널을 다중화(multiplexing)

---

### 2.4 공유 메모리 vs 메시지 패싱 비교

| 구분 | 공유 메모리 | 메시지 패싱 |
|------|-------------|-------------|
| 통신 방식 | 공유 변수 직접 읽기/쓰기 | 메시지 송수신 |
| 동기화 | 락, 세마포어, CAS 등 필요 | 채널/메일박스가 동기화 담당 |
| 데이터 경합 | 발생 가능 (race condition) | 구조적으로 방지 |
| 성능 | 단일 머신에서 빠름 | 직렬화/역직렬화 오버헤드 |
| 확장성 | 단일 머신 한정 | 분산 시스템으로 자연스럽게 확장 |
| 디버깅 | 데드락, 라이브락 추적 어려움 | 메시지 흐름 추적 필요 |

> Go 격언: *"Do not communicate by sharing memory; instead, share memory by communicating."*

---

### 2.5 언어별 동시성 모델 비교표

| 언어 | 주요 모델 | 단위 | 스택 크기 | 스케줄링 | 특징 |
|------|-----------|------|-----------|----------|------|
| **Go** | CSP | goroutine | ~2 KB (동적) | M:N, 부분 선점 | channel + select |
| **Erlang** | 액터 | process | ~300 워드 (~2.4KB) | 선점적 (리덕션 카운트) | OTP, let-it-crash |
| **Python** | 코루틴 | coroutine | stackless | 협력적 (이벤트 루프) | GIL 제약, asyncio |
| **Kotlin** | 코루틴 | coroutine | stackless | 협력적 (디스패처) | structured concurrency |
| **Java 21+** | 가상 스레드 | virtual thread | 동적 | M:N | Project Loom |
| **Rust** | async/await + 채널 | Future/Task | stackless | 협력적 (tokio 등) | 소유권으로 안전성 보장 |
| **Scala** | 액터 (Akka) | Actor | JVM 스레드 풀 | 디스패처 | Akka Streams, Typed Actor |
| **Clojure** | CSP | go block | stackless | 이벤트 루프 | core.async |

---

## 3. 코드 예시

### 3.1 Python — asyncio 코루틴

```python
import asyncio

async def fetch(name, delay):
    print(f"{name} 시작")
    await asyncio.sleep(delay)  # 비동기 I/O 시뮬레이션
    print(f"{name} 완료")
    return f"{name} 결과"

async def main():
    results = await asyncio.gather(
        fetch("A", 2),
        fetch("B", 1),
    )
    print(results)

asyncio.run(main())
```

- `await` 지점에서 코루틴이 **양보**하고, 이벤트 루프가 다른 코루틴을 실행한다.
- `gather`로 여러 코루틴을 **동시에** 스케줄링한다.

---

### 3.2 Go — goroutine + channel (CSP)

```go
package main

import "fmt"

func producer(ch chan<- int) {
    for i := 0; i < 5; i++ {
        ch <- i
    }
    close(ch)
}

func main() {
    ch := make(chan int)
    go producer(ch)

    for v := range ch {
        fmt.Println("수신:", v)
    }
}
```

- `go` 키워드로 goroutine을 생성한다.
- unbuffered channel `ch`는 송수신이 동기적으로 이루어진다.
- `range`로 채널이 닫힐 때까지 반복 수신한다.

---

### 3.3 Erlang — 액터 모델

```erlang
-module(counter).
-export([start/0, loop/1]).

start() ->
    spawn(fun() -> loop(0) end).

loop(State) ->
    receive
        {increment, From} ->
            From ! {ok, State + 1},
            loop(State + 1);
        {get, From} ->
            From ! {ok, State},
            loop(State)
    end.

%% 사용:
%% Pid = counter:start().
%% Pid ! {increment, self()}.
%% Pid ! {get, self()}.
```

- `spawn`으로 새 프로세스(액터)를 생성한다.
- `receive`로 메일박스에서 메시지를 패턴 매칭하여 처리한다.
- 재귀 호출 `loop(State + 1)`로 상태를 갱신한다 — 변수는 불변이므로 새 값을 인자로 전달.

---

### 3.4 Java 21 — Virtual Thread

```java
import java.util.concurrent.Executors;

public class VThreadDemo {
    public static void main(String[] args) throws Exception {
        try (var exec = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 100_000; i++) {
                int id = i;
                exec.submit(() -> {
                    System.out.println("Task " + id + " on " + Thread.currentThread());
                });
            }
        }
    }
}
```

- `newVirtualThreadPerTaskExecutor()`로 가상 스레드 풀을 생성한다.
- 10만 개의 태스크를 가상 스레드로 실행 — OS 스레드로는 불가능한 규모.
- 기존 `Thread` API와 호환되므로 코드 변경이 최소화된다.

---

## 4. CS 활용

### 4.1 웹 서버 — 비동기 I/O (코루틴)

**문제**: C10K — 1만 개 이상의 동시 연결 처리

| 방식 | 모델 | 예시 |
|------|------|------|
| 스레드 per 요청 | 동기/블로킹 | Apache (prefork) |
| 이벤트 루프 + 코루틴 | 비동기/논블로킹 | Nginx, Node.js, Python uvicorn |
| 가상 스레드 | 동기 코드 + 비동기 실행 | Java 21 + Tomcat |

코루틴 기반 서버는 적은 OS 스레드로 수만 연결을 처리한다. I/O 대기 시 코루틴이 양보하므로 CPU를 낭비하지 않는다.

### 4.2 분산 시스템 — 액터 모델

**적용 사례**: 채팅 서버, IoT 디바이스 관리, 금융 거래 처리

- 각 엔티티(유저, 디바이스, 주문)를 **하나의 액터**로 모델링
- 액터는 네트워크를 넘어 분산 배치 가능 (location transparency)
- 장애 시 감독자(supervisor)가 자동 재시작 → **자가 치유(self-healing)**

```
[유저 액터] --메시지--> [채팅방 액터] --메시지--> [알림 액터]
     ↑                       |
     └── 감독자 (Supervisor) ──┘
```

### 4.3 마이크로서비스 통신 — CSP 패턴

- 서비스 간 통신을 **채널(메시지 큐)** 로 추상화
- Kafka, RabbitMQ, NATS 등이 CSP의 채널 역할
- 서비스는 채널에만 의존 → 서비스 간 직접 결합 제거

```
[주문 서비스] --채널(Kafka)--> [결제 서비스]
                          └--> [재고 서비스]
```

---

## 5. 면접 질문 & 답변

### Q1. 코루틴과 스레드의 차이를 설명하고, 코루틴이 적합한 상황을 말해주세요.

**A1.**

스레드는 OS 커널이 관리하는 실행 단위로, 선점적 스케줄링을 받고 기본 스택이 수 MB이다. 코루틴은 유저 스페이스에서 관리되며, 협력적으로 양보하고 스택이 수 KB에 불과하다.

코루틴이 적합한 상황:
- **I/O 바운드 작업**: 네트워크 요청, DB 쿼리 등 대기 시간이 긴 작업이 많을 때
- **대량 동시 연결**: 웹 서버에서 수만 클라이언트를 처리할 때
- CPU 바운드 작업에는 멀티스레드/멀티프로세스가 더 적합하다.

핵심 차이 요약:
- 스케줄링: 커널 vs 유저 스페이스
- 전환 비용: μs vs ns
- 메모리: MB vs KB
- 병렬성: 진정한 병렬 실행 가능 vs 동시성만 제공 (런타임에 따라 다름)

---

### Q2. 액터 모델에서 데드락이 발생할 수 있나요? 발생한다면 어떤 상황에서?

**A2.**

전통적인 락 기반 데드락은 발생하지 않는다. 액터 모델에는 락이 없기 때문이다. 그러나 **논리적 데드락**은 가능하다.

발생 시나리오:
- 액터 A가 액터 B에게 메시지를 보내고 응답을 기다림
- 동시에 액터 B가 액터 A에게 메시지를 보내고 응답을 기다림
- 두 액터 모두 상대방의 응답을 기다리며 영원히 블로킹

방지 전략:
1. **비동기 메시지만 사용**: 응답을 동기적으로 기다리지 않는다.
2. **타임아웃 설정**: 일정 시간 내 응답이 없으면 실패 처리한다.
3. **단방향 메시지 흐름 설계**: 순환 의존을 구조적으로 제거한다.

---

### Q3. Go의 goroutine은 코루틴인가요, 스레드인가요?

**A3.**

goroutine은 둘 다의 특성을 가진 **하이브리드**이다.

코루틴과 유사한 점:
- 유저 스페이스에서 Go 런타임이 스케줄링 (M:N 모델)
- 초기 스택 ~2 KB로 매우 가벼움
- 수십만 개 생성 가능

스레드와 유사한 점:
- **선점적 스케줄링** 지원 (Go 1.14+, 함수 호출 시 선점 포인트 삽입)
- 여러 OS 스레드 위에서 **진정한 병렬 실행** 가능 (`GOMAXPROCS`)

Go 런타임의 GMP 모델:
- **G** (Goroutine): 실행 단위
- **M** (Machine): OS 스레드
- **P** (Processor): 논리 프로세서, G를 M에 할당

결론적으로 goroutine은 코루틴의 경량성과 스레드의 병렬성을 결합한 Go만의 동시성 프리미티브이다.

---

## 6. 핵심 질문 답변

> **코루틴이 스레드보다 가벼운 이유는?**

### 이유 1: 유저 스페이스 스케줄링

OS 스레드의 컨텍스트 스위칭 과정:
```
유저 모드 → 커널 모드 전환 (syscall)
→ 현재 스레드의 레지스터 전체 저장 (범용, FPU, SIMD 등)
→ 스케줄러가 다음 스레드 선택
→ 다음 스레드의 레지스터 복원
→ TLB 플러시 가능 (프로세스가 다를 경우)
→ 커널 모드 → 유저 모드 복귀
```

코루틴의 전환 과정:
```
현재 코루틴의 프로그램 카운터 + 소수 레지스터 저장
→ 스케줄러(유저 스페이스)가 다음 코루틴 선택
→ 다음 코루틴의 상태 복원
→ 실행 재개
```

커널 모드 전환이 없으므로 **수십~수백 배 빠르다**.

### 이유 2: 스택 메모리 차이

OS 스레드는 생성 시 **고정 크기 스택**(리눅스 기본 8 MB)을 할당받는다. 실제 사용량과 무관하게 가상 메모리 주소 공간을 점유한다.

코루틴은 두 가지 방식으로 메모리를 절약한다:

1. **Stackless 코루틴** (Python, Kotlin, Rust):
   - 별도 스택을 할당하지 않음
   - 상태를 **상태 머신(state machine)** 으로 변환하여 힙에 저장
   - 코루틴당 수십~수백 바이트만 사용

2. **Stackful 코루틴** (Go goroutine):
   - 초기 스택 ~2 KB로 시작
   - 필요 시 **동적으로 확장** (copy & grow)
   - 대부분의 goroutine은 수 KB만 사용

### 이유 3: 커널 자원 불필요

| 자원 | OS 스레드 | 코루틴 |
|------|-----------|--------|
| 커널 스레드 구조체 (task_struct) | 필요 (~10 KB) | 불필요 |
| 커널 스택 | 필요 (~16 KB) | 불필요 |
| 파일 디스크립터 테이블 | 스레드별 참조 | 해당 없음 |
| 시그널 마스크 | 스레드별 관리 | 해당 없음 |

### 정량적 비교

```
1만 개 생성 시:
  OS 스레드: 8 MB × 10,000 = 80 GB (가상 메모리) → 사실상 불가능
  Go goroutine: 2 KB × 10,000 = 20 MB → 문제없음
  Python coroutine: ~200 B × 10,000 = 2 MB → 매우 가벼움
```

### 결론

코루틴이 가벼운 핵심 이유는 세 가지로 요약된다:
1. **유저 스페이스 스케줄링** → 커널 모드 전환 비용 제거
2. **최소한의 스택 메모리** → stackless 또는 동적 확장
3. **커널 자원 미사용** → OS 오버헤드 제거

이 세 가지 덕분에 코루틴은 단일 프로세스에서 수십만~수백만 개를 동시에 실행할 수 있으며, 이는 I/O 바운드 고동시성 시스템의 핵심 기반이 된다.

---

> 📅 다음: Day 49 | 📌 복습 주기: Day 51, Day 55, Day 62
