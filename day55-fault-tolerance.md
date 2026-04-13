# Day 55 - 시스템 설계: 장애 대응 — Circuit Breaker, Retry, Bulkhead

> 71일 CS 커리큘럼 — Day 55 | 분산 시스템의 장애 대응 패턴

---

## 1. 핵심 질문

> **Circuit Breaker의 세 가지 상태(Closed, Open, Half-Open)와 각 상태 간 전이 조건은 무엇인가?**

---

## 2. 개념 설명

### 2.1 장애 유형 분류

| 분류 기준 | 유형 | 설명 | 예시 |
|-----------|------|------|------|
| 지속성 | **일시적(Transient)** | 짧은 시간 후 자동 복구 | 네트워크 순간 끊김, GC pause |
| | **영구적(Permanent)** | 수동 개입 필요 | 디스크 고장, 설정 오류 |
| 범위 | **부분(Partial)** | 일부 기능만 영향 | 특정 API 엔드포인트 장애 |
| | **전체(Total)** | 서비스 전체 불능 | 서버 다운, DB 크래시 |
| 전파 | **캐스케이드(Cascade)** | 한 서비스 장애가 연쇄 전파 | 서비스 A → B → C 순차 장애 |

**캐스케이드 장애 시나리오:**

```
[Service A] --요청--> [Service B] --요청--> [Service C (장애)]
     ↑                      ↑                      ✗
     |                      |               응답 없음/지연
     |               스레드 풀 고갈 ←──────────────┘
     |               (B도 장애 발생)
  스레드 풀 고갈 ←──────┘
  (A도 장애 발생)
```

> 핵심: 하나의 느린 서비스가 전체 시스템을 마비시킬 수 있다.

---

### 2.2 Circuit Breaker 패턴

전기 회로의 차단기에서 영감을 받은 패턴으로, 장애가 발생한 서비스로의 요청을 차단하여 시스템을 보호한다.

#### 상태 다이어그램

```
                    실패율 ≥ 임계값
            ┌──────────────────────────┐
            │                          ▼
        ┌───────┐               ┌──────────┐
   ──── │CLOSED │               │   OPEN   │
        └───────┘               └──────────┘
            ▲                          │
            │                          │ 대기 시간 경과
            │    성공                  ▼
            │  ┌───────────── ┌───────────┐
            └──┘              │ HALF-OPEN │
               실패 시        └───────────┘
               다시 OPEN ─────────┘
```

#### 각 상태 상세

| 상태 | 동작 | 전이 조건 |
|------|------|-----------|
| **Closed** | 모든 요청 통과, 실패 횟수 카운트 | 실패율 ≥ `failureRateThreshold` → **Open** |
| **Open** | 모든 요청 즉시 거부 (Fast Fail) | `waitDurationInOpenState` 경과 → **Half-Open** |
| **Half-Open** | 제한된 수의 요청만 허용하여 테스트 | 성공 → **Closed** / 실패 → **Open** |

#### 주요 설정 파라미터

| 파라미터 | 설명 | 권장값 |
|----------|------|--------|
| `failureRateThreshold` | Open 전이 실패율(%) | 50~70% |
| `slowCallRateThreshold` | 느린 호출 비율 임계값 | 80~100% |
| `slowCallDurationThreshold` | 느린 호출 판단 기준 시간 | 2~5초 |
| `slidingWindowSize` | 실패율 계산 윈도우 크기 | 10~100 |
| `minimumNumberOfCalls` | 통계 계산 최소 호출 수 | 5~20 |
| `waitDurationInOpenState` | Open 상태 유지 시간 | 10~60초 |
| `permittedNumberOfCallsInHalfOpenState` | Half-Open에서 허용 호출 수 | 3~10 |

---

### 2.3 Retry 패턴

일시적 장애에 대해 자동으로 재시도하는 패턴.

#### 재시도 전략 비교

| 전략 | 대기 시간 | 장점 | 단점 |
|------|-----------|------|------|
| **즉시 재시도** | 0 | 빠른 복구 | 서버 부하 가중 |
| **고정 간격** | 항상 동일 (예: 1초) | 단순 | Thundering Herd 문제 |
| **Exponential Backoff** | 2^n초 (1, 2, 4, 8...) | 서버 부하 분산 | 복구 지연 가능 |
| **Exponential Backoff + Jitter** | 2^n + random | 최적의 부하 분산 | 구현 약간 복잡 |

#### Exponential Backoff + Jitter 공식

```
delay = min(base * 2^attempt + random(0, jitter), maxDelay)
```

```
시도 1: 1초 + random(0, 500ms)
시도 2: 2초 + random(0, 500ms)
시도 3: 4초 + random(0, 500ms)  ← 지수적 증가
시도 4: 8초 + random(0, 500ms)
(최대 30초 cap)
```

#### 멱등성 전제 조건

> **재시도는 반드시 멱등(Idempotent)한 연산에만 적용해야 한다.**

| 연산 | 멱등성 | 재시도 가능 |
|------|--------|-------------|
| GET /users/123 | ✅ | ✅ |
| PUT /users/123 (전체 교체) | ✅ | ✅ |
| DELETE /users/123 | ✅ | ✅ |
| POST /orders (생성) | ❌ | ⚠️ 멱등키 필요 |

비멱등 연산에 재시도 시 → 중복 주문, 이중 결제 등 심각한 부작용 발생.

---

### 2.4 Bulkhead 패턴

선박의 격벽(Bulkhead)에서 영감을 받은 격리 패턴. 한 부분의 장애가 전체로 전파되지 않도록 리소스를 분리한다.

#### 격리 방식

**1) 스레드 풀 격리**

```
┌─────────────────────────────────────────┐
│              Application                │
│  ┌──────────────┐  ┌──────────────┐     │
│  │ Thread Pool A│  │ Thread Pool B│     │
│  │ (주문 서비스)│  │ (결제 서비스)│     │
│  │  [T1][T2][T3]│  │  [T1][T2][T3]│     │
│  └──────┬───────┘  └──────┬───────┘     │
│         │                 │             │
└─────────┼─────────────────┼─────────────┘
          ▼                 ▼
    [Order Service]   [Payment Service]
    (장애 발생!) ✗     (정상 동작) ✓
    
→ 주문 서비스 장애 시에도 결제 서비스는 영향 없음
```

**2) 세마포어 격리**

| 방식 | 스레드 풀 격리 | 세마포어 격리 |
|------|---------------|--------------|
| 격리 수준 | 높음 (별도 스레드) | 중간 (동시성 제한) |
| 오버헤드 | 높음 (컨텍스트 스위칭) | 낮음 |
| 타임아웃 지원 | 자체 지원 | 별도 구현 필요 |
| 적합한 경우 | 네트워크 호출 | 로컬/빠른 호출 |

---

### 2.5 Timeout 패턴

#### 적절한 타임아웃 설정

```
권장 타임아웃 = p99 응답시간 × 2~3배

예) p99 = 200ms → 타임아웃 = 400~600ms
```

#### 캐스케이드 타임아웃

```
[Gateway]  ──timeout: 3s──>  [Service A]  ──timeout: 1.5s──>  [Service B]
                                                                    │
                                          ◄──timeout: 0.5s──  [Service C]

규칙: 상위 서비스 타임아웃 > 하위 서비스 타임아웃의 합
      Gateway(3s) > A→B(1.5s) + B→C(0.5s)
```

---

### 2.6 Fallback 패턴 (Graceful Degradation)

장애 시 대체 응답을 제공하여 사용자 경험을 유지한다.

| Fallback 전략 | 설명 | 예시 |
|---------------|------|------|
| **캐시 응답** | 이전 캐시된 데이터 반환 | 상품 목록 캐시 반환 |
| **기본값** | 미리 정의된 기본값 반환 | 추천 → 인기 상품 목록 |
| **대체 서비스** | 백업 서비스로 라우팅 | 주 결제사 → 보조 결제사 |
| **기능 축소** | 일부 기능 비활성화 | 실시간 재고 → "재고 확인 중" |

---

### 2.7 패턴 조합: 실전 구성

```
요청 → [Timeout] → [Retry] → [Circuit Breaker] → [Bulkhead] → 외부 서비스
                                      │
                                      ▼ (Open 상태)
                                  [Fallback]
```

**적용 순서 (바깥 → 안쪽):**
1. **Timeout** — 전체 요청의 최대 시간 제한
2. **Retry** — 실패 시 재시도 (Circuit Breaker가 허용할 때만)
3. **Circuit Breaker** — 연속 실패 시 요청 차단
4. **Bulkhead** — 리소스 격리로 장애 전파 방지
5. **Fallback** — 모든 시도 실패 시 대체 응답

---

## 3. 예시

### 3.1 Circuit Breaker 상태 전이 시각화

```
시간 ──────────────────────────────────────────────────────────►

[CLOSED]
  요청 1: ✓ 성공    실패 카운터: 0/10
  요청 2: ✓ 성공    실패 카운터: 0/10
  요청 3: ✗ 실패    실패 카운터: 1/10
  요청 4: ✗ 실패    실패 카운터: 2/10
  ...
  요청 9: ✗ 실패    실패 카운터: 6/10  ← 실패율 60% ≥ 50%
  ─── 전이: CLOSED → OPEN ───

[OPEN]
  요청 10: ⊘ 즉시 거부 (CallNotPermittedException)
  요청 11: ⊘ 즉시 거부
  ... (30초 대기)
  ─── 전이: OPEN → HALF-OPEN ───

[HALF-OPEN]
  테스트 요청 1: ✓ 성공
  테스트 요청 2: ✓ 성공
  테스트 요청 3: ✓ 성공  ← 3/3 성공
  ─── 전이: HALF-OPEN → CLOSED ───

[CLOSED]  ← 정상 복귀
```

### 3.2 Resilience4j 설정 예제

**Circuit Breaker + Retry + Bulkhead + TimeLimiter 조합:**

```java
// application.yml
// resilience4j 설정
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
        slowCallRateThreshold: 80
        slowCallDurationThreshold: 3s

  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException

  bulkhead:
    instances:
      paymentService:
        maxConcurrentCalls: 20
        maxWaitDuration: 500ms

  timelimiter:
    instances:
      paymentService:
        timeoutDuration: 3s
```

**Java 서비스 코드:**

```java
@Service
public class PaymentService {

    @CircuitBreaker(name = "paymentService", fallbackMethod = "fallback")
    @Retry(name = "paymentService")
    @Bulkhead(name = "paymentService")
    @TimeLimiter(name = "paymentService")
    public CompletableFuture<PaymentResult> processPayment(PaymentRequest req) {
        return CompletableFuture.supplyAsync(() -> paymentClient.call(req));
    }

    private CompletableFuture<PaymentResult> fallback(PaymentRequest req, Throwable t) {
        return CompletableFuture.completedFuture(
            new PaymentResult("PENDING", "결제 처리 지연 중. 잠시 후 확인해주세요.")
        );
    }
}
```

### 3.3 Bulkhead 아키텍처 예시

```
┌──────────────────────────────────────────────────────┐
│                   API Gateway                        │
└──────────┬──────────────┬──────────────┬─────────────┘
           │              │              │
    ┌──────▼──────┐ ┌─────▼──────┐ ┌────▼───────┐
    │ Bulkhead A  │ │ Bulkhead B │ │ Bulkhead C │
    │ max: 20     │ │ max: 10    │ │ max: 30    │
    │ ████████░░  │ │ ██████░░░░ │ │ ███░░░░░░░ │
    │ (16/20 사용)│ │ (6/10 사용)│ │ (3/30 사용)│
    └──────┬──────┘ └─────┬──────┘ └────┬───────┘
           │              │              │
    ┌──────▼──────┐ ┌─────▼──────┐ ┌────▼───────┐
    │ 주문 서비스 │ │ 결제 서비스 │ │ 알림 서비스 │
    │  (느려짐!)  │ │  (정상)    │ │  (정상)    │
    └─────────────┘ └────────────┘ └────────────┘

→ 주문 서비스가 느려져도 Bulkhead A의 20개 스레드만 영향
→ 결제/알림 서비스는 독립적으로 정상 동작
```

---

## 4. CS 활용

### 4.1 마이크로서비스 레질리언스

| 계층 | 패턴 | 목적 |
|------|------|------|
| 클라이언트 | Retry + Timeout | 일시적 장애 자동 복구 |
| 서비스 간 | Circuit Breaker | 장애 전파 차단 |
| 서비스 내부 | Bulkhead | 리소스 격리 |
| 응답 | Fallback | 사용자 경험 유지 |

### 4.2 주요 구현체 비교

| 항목 | Netflix Hystrix | Resilience4j | Istio (서비스 메시) |
|------|----------------|--------------|---------------------|
| 상태 | 유지보수 모드 (deprecated) | 활발히 개발 중 | 활발히 개발 중 |
| 구현 위치 | 애플리케이션 코드 | 애플리케이션 코드 | 인프라 (사이드카 프록시) |
| 언어 | Java 전용 | Java/Kotlin | 언어 무관 |
| Circuit Breaker | ✅ | ✅ | ✅ (Envoy 기반) |
| Retry | ✅ | ✅ | ✅ |
| Bulkhead | ✅ (스레드 풀) | ✅ (스레드 풀 + 세마포어) | ✅ (커넥션 풀) |
| 코드 변경 | 필요 | 필요 | **불필요** |

### 4.3 Istio를 활용한 인프라 레벨 장애 대응

```yaml
# Istio DestinationRule - 코드 변경 없이 장애 대응 적용
apiVersion: networking.istio.io/v1beta1
kind: DestinationRule
metadata:
  name: payment-service
spec:
  host: payment-service
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100        # Bulkhead
      http:
        h2UpgradePolicy: DEFAULT
        http1MaxPendingRequests: 50
        http2MaxRequests: 100
    outlierDetection:               # Circuit Breaker
      consecutive5xxErrors: 5
      interval: 30s
      baseEjectionTime: 30s
      maxEjectionPercent: 50
```

---

## 5. 면접 질문 & 답변

### Q1. Circuit Breaker와 Retry를 함께 사용할 때 주의할 점은?

**A:**

Retry는 Circuit Breaker **안쪽**에 위치해야 한다. 즉, Circuit Breaker가 Open 상태이면 Retry 자체가 실행되지 않아야 한다.

- **잘못된 순서:** Retry → Circuit Breaker → 서비스
  - Circuit Breaker가 Open이어도 Retry가 계속 시도 → 불필요한 실패 누적
- **올바른 순서:** Circuit Breaker → Retry → 서비스
  - Open 상태에서는 즉시 Fallback, Closed 상태에서만 Retry 동작

또한 Retry 횟수가 Circuit Breaker의 `slidingWindowSize`에 영향을 주므로, 1번의 요청 실패가 3번의 실패로 카운트되지 않도록 Retry 실패는 최종 실패 1건으로만 집계해야 한다.

---

### Q2. Bulkhead 패턴에서 스레드 풀 격리와 세마포어 격리의 차이점과 선택 기준은?

**A:**

| 기준 | 스레드 풀 격리 | 세마포어 격리 |
|------|---------------|--------------|
| 실행 스레드 | 별도 스레드 풀에서 실행 | 호출자 스레드에서 실행 |
| 타임아웃 | 자체 타임아웃 지원 (Future.get) | 별도 TimeLimiter 필요 |
| 오버헤드 | 높음 (스레드 생성, 컨텍스트 스위칭) | 낮음 (카운터만 관리) |
| 적합한 경우 | 외부 네트워크 호출 (HTTP, gRPC) | 내부 서비스 호출, 빠른 연산 |

**선택 기준:**
- 외부 서비스 호출처럼 지연이 예측 불가능한 경우 → **스레드 풀 격리**
- 내부 호출이나 응답이 빠른 경우 → **세마포어 격리** (오버헤드 최소화)
- 리액티브 프로그래밍 환경 → **세마포어 격리** (논블로킹 스레드 차단 방지)

---

### Q3. 캐스케이드 장애를 방지하기 위한 종합적인 전략은?

**A:**

캐스케이드 장애 방지는 단일 패턴이 아닌 다층 방어 전략이 필요하다:

1. **Timeout 설정** — 모든 외부 호출에 타임아웃 필수. 상위 > 하위 타임아웃 규칙 준수
2. **Circuit Breaker** — 연속 실패 감지 시 빠른 차단으로 리소스 보호
3. **Bulkhead** — 서비스별 리소스 격리로 장애 범위 제한
4. **Retry + Backoff** — 일시적 장애 자동 복구, 단 멱등성 보장 필수
5. **Fallback** — 장애 시에도 사용자에게 의미 있는 응답 제공
6. **비동기 통신** — 가능한 경우 메시지 큐(Kafka 등)로 동기 의존성 제거
7. **모니터링/알림** — 실시간 장애 감지 및 자동 스케일링

핵심은 **"Fail Fast, Fail Gracefully"** — 빠르게 실패를 감지하고, 우아하게 대응하는 것이다.

---

## 6. 핵심 질문 답변

> **Circuit Breaker의 세 가지 상태와 전이 조건은?**

### Closed (닫힘) — 정상 상태

- **동작:** 모든 요청이 정상적으로 통과한다.
- **내부:** 슬라이딩 윈도우로 최근 N개 요청의 성공/실패를 추적한다.
- **전이 조건 → Open:**
  - `slidingWindowSize`(예: 10) 내에서 `minimumNumberOfCalls`(예: 5) 이상 호출이 발생하고
  - 실패율이 `failureRateThreshold`(예: 50%) 이상이거나
  - 느린 호출 비율이 `slowCallRateThreshold`(예: 80%) 이상일 때

### Open (열림) — 차단 상태

- **동작:** 모든 요청을 즉시 거부한다 (`CallNotPermittedException`).
- **목적:** 장애 서비스에 추가 부하를 주지 않고, 호출 측 리소스를 보호한다.
- **전이 조건 → Half-Open:**
  - `waitDurationInOpenState`(예: 30초)가 경과하면 자동으로 Half-Open으로 전이

### Half-Open (반열림) — 탐색 상태

- **동작:** `permittedNumberOfCallsInHalfOpenState`(예: 5)개의 요청만 허용하여 서비스 복구 여부를 테스트한다.
- **전이 조건 → Closed:**
  - 허용된 요청들의 실패율이 `failureRateThreshold` 미만이면 정상 복귀
- **전이 조건 → Open:**
  - 허용된 요청들의 실패율이 `failureRateThreshold` 이상이면 다시 Open으로 전이

### 상태 전이 요약도

```
                 실패율 ≥ threshold
    ┌─────────┐ ──────────────────► ┌──────┐
    │ CLOSED  │                     │ OPEN │
    │ (정상)  │ ◄─── 성공 ───────── │(차단)│
    └─────────┘                     └──────┘
         ▲                              │
         │         waitDuration 경과     │
         │                              ▼
         │                        ┌───────────┐
         └─── 실패율 < threshold ─│ HALF-OPEN │
              (복구 확인)         │  (탐색)   │
                                  └───────────┘
                                        │
                    실패율 ≥ threshold   │
                    ────────────────────►┘ (다시 OPEN)
```

> **핵심 포인트:** Circuit Breaker는 "빠른 실패(Fast Fail)"를 통해 장애 서비스에 불필요한 요청을 보내지 않고, 주기적으로 복구 여부를 확인하여 자동으로 정상 상태로 복귀하는 자가 치유(Self-Healing) 메커니즘이다.
