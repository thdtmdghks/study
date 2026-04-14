# Day 50 - 시스템 설계: 메시지 큐, 이벤트 드리븐 아키텍처

> 71일 CS 커리큘럼 | Day 50 | 분산 시스템 핵심 인프라

---

## 1. 핵심 질문

> **메시지 큐에서 at-least-once와 exactly-once의 차이와 구현 난이도는?**

메시지 전달 보장(Delivery Guarantee)은 분산 시스템의 신뢰성을 결정짓는 핵심 요소다.
at-least-once는 메시지가 최소 한 번 전달됨을 보장하지만 중복이 발생할 수 있고,
exactly-once는 정확히 한 번만 전달됨을 보장하지만 구현이 극도로 어렵다.

이 차이가 왜 중요한지, 실제 시스템에서 어떻게 구현하는지를 이번 학습에서 깊이 다룬다.

→ **상세 답변은 섹션 6에서 확인**

---

## 2. 개념 설명

### 2.1 메시지 큐: 왜 필요한가?

메시지 큐는 프로듀서(Producer)와 컨슈머(Consumer) 사이에 위치하여 메시지를 중개하는 미들웨어다.

#### 메시지 큐의 3대 핵심 가치

```
┌─────────────────────────────────────────────────────────────────┐
│                    메시지 큐의 핵심 가치                          │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   비동기 처리    │    디커플링      │         버퍼링               │
│                 │                 │                             │
│ Producer는 큐에  │ Producer와      │ 트래픽 급증 시               │
│ 넣고 즉시 반환   │ Consumer가      │ 큐가 버퍼 역할              │
│ → 응답 시간 단축 │ 서로 독립적     │ → 시스템 과부하 방지         │
│                 │ → 유연한 확장    │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

#### 비동기 처리 예시

```
동기 방식 (Without MQ):
  Client → [주문 API] → [결제] → [재고 차감] → [알림 발송] → Response
  총 응답 시간: 200ms + 500ms + 100ms + 300ms = 1,100ms

비동기 방식 (With MQ):
  Client → [주문 API] → [큐에 이벤트 발행] → Response (200ms)
                              ↓
                    ┌─────────┼─────────┐
                    ↓         ↓         ↓
                 [결제]   [재고 차감]  [알림 발송]
                 (비동기)  (비동기)    (비동기)
```

#### Point-to-Point vs Pub/Sub

```
Point-to-Point (1:1):
  ┌──────────┐    ┌───────┐    ┌──────────┐
  │ Producer │───→│ Queue │───→│ Consumer │
  └──────────┘    └───────┘    └──────────┘
  - 하나의 메시지는 하나의 컨슈머만 소비
  - 작업 분배(Task Distribution)에 적합
  - 예: SQS, RabbitMQ 기본 모드

Pub/Sub (1:N):
  ┌──────────┐    ┌───────┐    ┌────────────┐
  │ Producer │───→│ Topic │───→│ Consumer A │
  └──────────┘    └───────┘───→│ Consumer B │
                           ───→│ Consumer C │
                               └────────────┘
  - 하나의 메시지를 여러 컨슈머가 동시에 소비
  - 이벤트 브로드캐스트에 적합
  - 예: Kafka, SNS, RabbitMQ Fanout Exchange
```

---

### 2.2 전달 보장 (Delivery Guarantee)

#### 세 가지 전달 보장 수준

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        전달 보장 스펙트럼                                 │
│                                                                          │
│  ◄── 구현 쉬움                                        구현 어려움 ──►    │
│                                                                          │
│  At-Most-Once          At-Least-Once           Exactly-Once              │
│  (최대 1회)             (최소 1회)               (정확히 1회)              │
│                                                                          │
│  - 유실 가능            - 중복 가능               - 유실/중복 없음         │
│  - 중복 없음            - 유실 없음               - 이론적으로 불가능에     │
│  - 가장 빠름            - 가장 일반적              가까움                  │
│  - 로그/메트릭          - 결제/주문               - Kafka 트랜잭션으로     │
│                                                    근사 구현              │
└──────────────────────────────────────────────────────────────────────────┘
```

#### At-Most-Once (최대 1회)

```
Producer ──→ Broker ──→ Consumer
         ↑          ↑
      전송 후      수신 전 ACK
      잊어버림     (처리 전 커밋)

동작 방식:
1. Producer가 메시지 전송 (재시도 없음)
2. Consumer가 메시지 수신 즉시 오프셋 커밋
3. 처리 중 실패하면 메시지 유실

사용 사례: 로그 수집, 메트릭, 실시간 모니터링 (일부 유실 허용)
```

#### At-Least-Once (최소 1회)

```
Producer ──→ Broker ──→ Consumer
         ↑          ↑
      ACK 없으면   처리 완료 후
      재전송       ACK (커밋)

동작 방식:
1. Producer가 메시지 전송, ACK 대기
2. ACK 미수신 시 재전송 → 중복 발생 가능
3. Consumer가 처리 완료 후 오프셋 커밋
4. 커밋 전 크래시 → 재처리 → 중복 발생

사용 사례: 결제, 주문 (유실 불가, 중복은 멱등성으로 해결)
```

#### Exactly-Once (정확히 1회)

```
Producer ──→ Broker ──→ Consumer
         ↑          ↑
      트랜잭션    트랜잭션 읽기 +
      프로듀서    처리 + 커밋을 원자적으로

동작 방식 (Kafka EOS):
1. Producer: enable.idempotence=true + transactional.id 설정
2. Broker: 중복 메시지 감지 (PID + Sequence Number)
3. Consumer: read_committed + 처리/커밋 원자적 수행

한계: Kafka 내부에서만 보장, 외부 시스템 연동 시 멱등성 필요
```

#### 멱등성(Idempotency)과의 관계

```
┌─────────────────────────────────────────────────────────┐
│              멱등성 = 실용적 Exactly-Once                 │
│                                                         │
│  같은 연산을 여러 번 수행해도 결과가 동일                   │
│                                                         │
│  At-Least-Once + 멱등성 = 사실상 Exactly-Once            │
│                                                         │
│  구현 방법:                                              │
│  ┌─────────────────────────────────────────────┐        │
│  │ 1. 고유 메시지 ID로 중복 체크                  │        │
│  │ 2. DB Upsert (INSERT ON CONFLICT UPDATE)     │        │
│  │ 3. 상태 기반 처리 (이미 완료된 주문 무시)       │        │
│  │ 4. 버전 관리 (Optimistic Locking)             │        │
│  └─────────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────────┘
```

멱등성 구현 예시:

```java
// 멱등성 보장 컨슈머
public void processOrder(OrderEvent event) {
    // 중복 체크: 이미 처리된 이벤트인지 확인
    if (processedEventRepository.existsById(event.getEventId())) {
        log.info("이미 처리된 이벤트: {}", event.getEventId());
        return;
    }
    orderService.createOrder(event);
    processedEventRepository.save(new ProcessedEvent(event.getEventId()));
}
```

---

### 2.3 Apache Kafka 심층 분석

#### 핵심 아키텍처

```
                        Kafka Cluster
┌──────────────────────────────────────────────────────┐
│                                                      │
│   Topic: "orders"                                    │
│   ┌──────────────────────────────────────────┐       │
│   │ Partition 0: [msg0][msg3][msg6][msg9]... │ ← Broker 1 (Leader)
│   │              Broker 2 (Follower)         │       │
│   ├──────────────────────────────────────────┤       │
│   │ Partition 1: [msg1][msg4][msg7][msg10]...│ ← Broker 2 (Leader)
│   │              Broker 3 (Follower)         │       │
│   ├──────────────────────────────────────────┤       │
│   │ Partition 2: [msg2][msg5][msg8][msg11]...│ ← Broker 3 (Leader)
│   │              Broker 1 (Follower)         │       │
│   └──────────────────────────────────────────┘       │
│                                                      │
│   Consumer Group: "order-service"                    │
│   ┌────────────┐ ┌────────────┐ ┌────────────┐      │
│   │Consumer A  │ │Consumer B  │ │Consumer C  │      │
│   │← Part 0   │ │← Part 1   │ │← Part 2   │      │
│   └────────────┘ └────────────┘ └────────────┘      │
└──────────────────────────────────────────────────────┘
```

#### 토픽 / 파티션 / 컨슈머 그룹

| 개념 | 설명 | 핵심 포인트 |
|------|------|------------|
| **토픽(Topic)** | 메시지의 논리적 카테고리 | 주문, 결제, 알림 등 도메인별 분리 |
| **파티션(Partition)** | 토픽의 물리적 분할 단위 | 병렬 처리의 핵심, 순서 보장 단위 |
| **컨슈머 그룹** | 논리적 컨슈머 묶음 | 그룹 내 파티션 분배, 그룹 간 독립 소비 |
| **오프셋(Offset)** | 파티션 내 메시지 위치 | 컨슈머의 읽기 위치 추적 |

#### 오프셋 커밋 전략

```
자동 커밋 (enable.auto.commit=true):
  ┌─────────┐     ┌─────────┐     ┌─────────┐
  │ poll()  │────→│ 처리    │────→│ 자동커밋 │ (5초 간격)
  └─────────┘     └─────────┘     └─────────┘
  위험: 처리 중 크래시 → 메시지 유실 (at-most-once)

수동 커밋 (enable.auto.commit=false):
  ┌─────────┐     ┌─────────┐     ┌──────────────┐
  │ poll()  │────→│ 처리    │────→│ commitSync() │
  └─────────┘     └─────────┘     └──────────────┘
  안전: 처리 완료 후 커밋 → at-least-once 보장
```

Kafka 프로듀서 설정 예시:

```properties
# Producer 설정
bootstrap.servers=broker1:9092,broker2:9092,broker3:9092
acks=all                          # 모든 ISR 복제 완료 후 ACK
retries=3                         # 재시도 횟수
enable.idempotence=true           # 멱등성 프로듀서
max.in.flight.requests.per.connection=5

# Consumer 설정
group.id=order-service
enable.auto.commit=false          # 수동 커밋
auto.offset.reset=earliest        # 처음부터 읽기
isolation.level=read_committed    # 트랜잭션 커밋된 메시지만 읽기
```

#### 리텐션(Retention) & 리플리케이션(Replication)

```
리텐션 (데이터 보존):
  ┌──────────────────────────────────────────────┐
  │ log.retention.hours=168 (7일)                │
  │ log.retention.bytes=-1 (무제한)               │
  │ log.segment.bytes=1073741824 (1GB)           │
  │                                              │
  │ 특징: 소비 여부와 무관하게 보존               │
  │       → 컨슈머 장애 시 과거 데이터 재처리 가능 │
  └──────────────────────────────────────────────┘

리플리케이션 (데이터 복제):
  Partition 0:
    Broker 1 [Leader]   ──→ [msg1][msg2][msg3][msg4]
    Broker 2 [Follower] ──→ [msg1][msg2][msg3][msg4]  (ISR)
    Broker 3 [Follower] ──→ [msg1][msg2][msg3]        (Out-of-Sync)

  replication.factor=3     # 3개 브로커에 복제
  min.insync.replicas=2    # 최소 2개 동기화 필요
  acks=all                 # ISR 전체 복제 후 ACK
```

---

### 2.4 RabbitMQ 심층 분석

#### 핵심 아키텍처

```
Producer ──→ Exchange ──→ Binding ──→ Queue ──→ Consumer

┌──────────┐    ┌──────────┐    ┌─────────┐    ┌──────────┐
│ Producer │───→│ Exchange │───→│  Queue  │───→│ Consumer │
└──────────┘    └──────────┘    └─────────┘    └──────────┘
                 Routing Key     Binding Key
                 로 라우팅        로 매칭
```

#### Exchange 타입

```
1. Direct Exchange (1:1 정확 매칭)
   ┌──────────┐         ┌─────────────┐
   │ Exchange │──key:A─→│ Queue-A     │
   │ (Direct) │──key:B─→│ Queue-B     │
   └──────────┘         └─────────────┘
   용도: 특정 서비스로 메시지 라우팅

2. Topic Exchange (패턴 매칭)
   ┌──────────┐         ┌──────────────────┐
   │ Exchange │──order.*────→│ Queue-Order  │
   │ (Topic)  │──order.created─→│ Queue-New │
   │          │──#──────────→│ Queue-All    │
   └──────────┘              └──────────────┘
   * = 단어 1개, # = 단어 0개 이상
   용도: 유연한 메시지 필터링

3. Fanout Exchange (브로드캐스트)
   ┌──────────┐    ┌─────────┐
   │ Exchange │───→│ Queue-A │
   │ (Fanout) │───→│ Queue-B │
   │          │───→│ Queue-C │
   └──────────┘    └─────────┘
   용도: 모든 큐에 동일 메시지 전달 (이벤트 알림)

4. Headers Exchange (헤더 기반 매칭)
   Routing Key 대신 메시지 헤더 속성으로 라우팅
   용도: 복잡한 라우팅 조건
```

#### ACK 메커니즘

```
자동 ACK (autoAck=true):
  Broker ──deliver──→ Consumer (즉시 큐에서 제거)
  위험: 처리 실패 시 메시지 유실

수동 ACK (autoAck=false):
  Broker ──deliver──→ Consumer
                      │ 처리 완료
                      ├──→ basicAck()     → 큐에서 제거
                      ├──→ basicNack()    → 재큐잉 또는 DLQ
                      └──→ basicReject()  → 단일 메시지 거부

prefetchCount 설정:
  channel.basicQos(10);  // 한 번에 10개까지만 미확인 메시지 허용
  → 컨슈머 과부하 방지
```

#### Dead Letter Queue (DLQ)

```
┌──────────┐    ┌───────────┐    ┌──────────┐
│ Producer │───→│ Main Queue│───→│ Consumer │
└──────────┘    └─────┬─────┘    └──────────┘
                      │ 실패 (reject/nack/TTL 만료/큐 초과)
                      ↓
                ┌─────────────┐    ┌──────────────┐
                │  DL Exchange│───→│  Dead Letter  │
                └─────────────┘    │    Queue      │
                                   └──────┬───────┘
                                          ↓
                                   ┌──────────────┐
                                   │ DLQ Consumer │
                                   │ (재처리/알림) │
                                   └──────────────┘

DLQ 발생 조건:
  1. Consumer가 basicReject/basicNack (requeue=false)
  2. 메시지 TTL 만료
  3. 큐 최대 길이 초과
```

DLQ 설정 예시:

```json
{
  "queue": "orders",
  "arguments": {
    "x-dead-letter-exchange": "dlx.orders",
    "x-dead-letter-routing-key": "dead.orders",
    "x-message-ttl": 60000,
    "x-max-length": 100000
  }
}
```

---

### 2.5 이벤트 드리븐 아키텍처 (EDA)

#### 핵심 개념

```
전통적 요청-응답 방식:
  Service A ──HTTP 요청──→ Service B ──응답──→ Service A
  문제: 강한 결합, 동기 대기, 장애 전파

이벤트 드리븐 방식:
  Service A ──이벤트 발행──→ [Event Broker] ──이벤트 구독──→ Service B
                                           ──이벤트 구독──→ Service C
  장점: 느슨한 결합, 비동기, 독립적 확장
```

#### 이벤트 소싱 (Event Sourcing)

```
전통적 방식 (상태 저장):
  Orders 테이블: { id: 1, status: "shipped", amount: 50000 }
  → 현재 상태만 알 수 있음, 변경 이력 유실

이벤트 소싱 (이벤트 저장):
  Event Store:
  ┌────┬──────────────────┬────────────────────────────┬──────────┐
  │ #  │ Event Type       │ Payload                    │ Time     │
  ├────┼──────────────────┼────────────────────────────┼──────────┤
  │ 1  │ OrderCreated     │ {orderId:1, amount:50000}  │ 10:00:00 │
  │ 2  │ PaymentCompleted │ {orderId:1, txId:"abc"}    │ 10:00:05 │
  │ 3  │ OrderShipped     │ {orderId:1, trackNo:"T1"}  │ 10:30:00 │
  └────┴──────────────────┴────────────────────────────┴──────────┘

  현재 상태 = 이벤트 순차 적용(Replay)의 결과
  → 완전한 감사 추적(Audit Trail)
  → 임의 시점의 상태 복원 가능
  → 디버깅 및 분석에 강력
```

#### 이벤트 스토어 (Event Store)

```
┌─────────────────────────────────────────────────┐
│                 Event Store                      │
│                                                  │
│  Aggregate ID │ Version │ Event Type │ Data      │
│  ─────────────┼─────────┼────────────┼────────── │
│  order-001    │    1    │ Created    │ {...}     │
│  order-001    │    2    │ Paid       │ {...}     │
│  order-001    │    3    │ Shipped    │ {...}     │
│  order-002    │    1    │ Created    │ {...}     │
│                                                  │
│  특성:                                           │
│  - Append-Only (수정/삭제 불가)                   │
│  - 불변(Immutable) 이벤트 로그                    │
│  - Aggregate 단위로 이벤트 스트림 관리             │
│  - 구현: EventStoreDB, Kafka, DynamoDB Streams   │
└─────────────────────────────────────────────────┘
```

#### CQRS (Command Query Responsibility Segregation)

```
┌─────────────────────────────────────────────────────────────┐
│                        CQRS 패턴                             │
│                                                              │
│  Command (쓰기)                    Query (읽기)               │
│  ┌──────────┐                     ┌──────────┐              │
│  │ 주문 생성 │                     │ 주문 조회 │              │
│  │ 주문 취소 │                     │ 주문 목록 │              │
│  └────┬─────┘                     └────┬─────┘              │
│       ↓                                ↑                     │
│  ┌──────────┐    이벤트 발행     ┌──────────┐               │
│  │ Write DB │ ──────────────→   │ Read DB  │               │
│  │(정규화)   │   (비동기 동기화)  │(비정규화) │               │
│  └──────────┘                   └──────────┘               │
│                                                              │
│  Write DB: PostgreSQL (정규화, 트랜잭션 보장)                 │
│  Read DB: Elasticsearch, Redis, MongoDB (읽기 최적화)        │
│                                                              │
│  이벤트 소싱 + CQRS 조합:                                    │
│  - Event Store가 Write 모델                                  │
│  - 이벤트를 구독하여 Read 모델(Projection) 구축               │
│  - 최종 일관성(Eventual Consistency) 수용                     │
└─────────────────────────────────────────────────────────────┘
```

---

### 2.6 Kafka vs RabbitMQ vs SQS 비교표

| 항목 | **Kafka** | **RabbitMQ** | **AWS SQS** |
|------|-----------|-------------|-------------|
| **모델** | 분산 로그 (Pull) | 메시지 브로커 (Push/Pull) | 관리형 큐 (Pull) |
| **처리량** | 초당 수백만 건 | 초당 수만 건 | 초당 수천~수만 건 |
| **메시지 보존** | 설정 기간 동안 보존 | 소비 후 삭제 | 최대 14일 보존 |
| **순서 보장** | 파티션 내 보장 | 큐 내 보장 | FIFO 큐에서만 보장 |
| **전달 보장** | At-least-once / EOS | At-least-once | At-least-once / Exactly-once(FIFO) |
| **라우팅** | 토픽/파티션 | Exchange 기반 유연한 라우팅 | 단순 큐 |
| **스케일링** | 파티션 추가 | 클러스터링 | 자동 스케일링 |
| **운영 복잡도** | 높음 (ZK/KRaft) | 중간 | 낮음 (서버리스) |
| **적합 사례** | 로그 수집, 스트리밍, 이벤트 소싱 | 복잡한 라우팅, 작업 큐 | AWS 네이티브, 간단한 큐잉 |
| **재처리** | 오프셋 리셋으로 가능 | 불가 (DLQ 활용) | DLQ 활용 |
| **프로토콜** | 자체 바이너리 | AMQP 0-9-1 | HTTP/HTTPS |
| **비용 모델** | 인프라 비용 | 인프라 비용 | 요청당 과금 |

#### 선택 가이드

```
"대용량 실시간 스트리밍이 필요하다"     → Kafka
"복잡한 라우팅 로직이 필요하다"         → RabbitMQ
"AWS 환경에서 간단히 쓰고 싶다"        → SQS
"이벤트 소싱/재처리가 필요하다"         → Kafka
"작업 큐(Task Queue)가 필요하다"       → RabbitMQ / SQS
"운영 부담을 최소화하고 싶다"           → SQS (+ SNS)
```

---

## 3. 실전 예시

### 3.1 Kafka 토픽 설계: 이커머스 플랫폼

```
토픽 네이밍 컨벤션: {도메인}.{이벤트}.{버전}

┌─────────────────────────────────────────────────────────────┐
│                    Kafka 토픽 설계                            │
├─────────────────────┬───────────┬───────────┬───────────────┤
│ 토픽 이름            │ 파티션 수  │ 복제 팩터  │ 리텐션        │
├─────────────────────┼───────────┼───────────┼───────────────┤
│ order.created.v1    │ 12        │ 3         │ 7일           │
│ order.paid.v1       │ 12        │ 3         │ 7일           │
│ order.shipped.v1    │ 6         │ 3         │ 30일          │
│ payment.completed.v1│ 12        │ 3         │ 90일          │
│ inventory.updated.v1│ 6         │ 3         │ 7일           │
│ user.activity.v1    │ 24        │ 2         │ 3일           │
│ notification.send.v1│ 6         │ 3         │ 3일           │
└─────────────────────┴───────────┴───────────┴───────────────┘

파티션 키 전략:
  order 토픽 → orderId (같은 주문의 이벤트 순서 보장)
  user 토픽  → userId  (같은 유저의 활동 순서 보장)
```

토픽 생성 CLI:

```bash
kafka-topics.sh --create \
  --bootstrap-server broker1:9092 \
  --topic order.created.v1 \
  --partitions 12 \
  --replication-factor 3 \
  --config retention.ms=604800000 \
  --config min.insync.replicas=2
```

### 3.2 이벤트 드리븐 주문 시스템 아키텍처

```
┌─────────┐     ┌──────────────┐
│  Client  │────→│  API Gateway │
└─────────┘     └──────┬───────┘
                       │ POST /orders
                       ↓
              ┌─────────────────┐
              │  Order Service  │
              │  (주문 생성)     │
              └────────┬────────┘
                       │ OrderCreated 이벤트 발행
                       ↓
              ┌─────────────────┐
              │   Kafka Broker  │
              │                 │
              │ order.created   │
              │ order.paid      │
              │ order.shipped   │
              └───┬───┬───┬────┘
                  │   │   │
        ┌─────────┘   │   └──────────┐
        ↓             ↓              ↓
┌──────────────┐ ┌──────────┐ ┌────────────┐
│Payment Service│ │Inventory │ │Notification│
│(결제 처리)    │ │Service   │ │Service     │
│              │ │(재고 차감)│ │(알림 발송)  │
└──────┬───────┘ └────┬─────┘ └────────────┘
       │              │
       │ PaymentCompleted    │ InventoryUpdated
       ↓              ↓
┌──────────────────────────────┐
│      Saga Orchestrator       │
│  (분산 트랜잭션 관리)          │
│                              │
│  성공: Order → Paid → Shipped│
│  실패: 보상 트랜잭션 실행      │
│        (결제 취소, 재고 복구)  │
└──────────────────────────────┘

이벤트 흐름:
  1. OrderCreated → Payment Service가 결제 처리
  2. PaymentCompleted → Inventory Service가 재고 차감
  3. InventoryUpdated → Notification Service가 알림 발송
  4. 실패 시 → 보상 이벤트 발행 (PaymentCancelled, InventoryRestored)
```

이벤트 스키마 예시:

```json
{
  "eventId": "evt-uuid-001",
  "eventType": "OrderCreated",
  "aggregateId": "order-12345",
  "version": 1,
  "timestamp": "2024-01-15T10:30:00Z",
  "payload": {
    "orderId": "order-12345",
    "userId": "user-789",
    "items": [
      {"productId": "prod-001", "quantity": 2, "price": 25000}
    ],
    "totalAmount": 50000
  },
  "metadata": {
    "correlationId": "corr-uuid-001",
    "source": "order-service"
  }
}
```

---

## 4. CS 활용

### 4.1 마이크로서비스 통신

```
동기 통신 (REST/gRPC):           비동기 통신 (메시지 큐):
┌───┐ ←→ ┌───┐                  ┌───┐    ┌─────┐    ┌───┐
│ A │    │ B │                  │ A │──→│Queue│──→│ B │
└───┘    └───┘                  └───┘    └─────┘    └───┘
- 즉시 응답 필요 시              - 느슨한 결합
- 강한 결합                     - 장애 격리
- 장애 전파 위험                 - 독립적 스케일링

실무 패턴:
  - 조회(Query): 동기 (REST/gRPC)
  - 명령(Command): 비동기 (메시지 큐)
  - 이벤트(Event): 비동기 (Kafka Pub/Sub)
```

### 4.2 로그 수집 파이프라인

```
┌──────────┐    ┌──────────┐    ┌───────┐    ┌───────────────┐    ┌──────────┐
│ App 서버  │───→│ Filebeat │───→│ Kafka │───→│ Logstash/Flink│───→│Elastic   │
│ (로그생성)│    │ (수집)    │    │(버퍼) │    │ (변환/집계)    │    │Search    │
└──────────┘    └──────────┘    └───────┘    └───────────────┘    └──────────┘
                                                                       │
                                                                  ┌────┴─────┐
                                                                  │ Kibana   │
                                                                  │(시각화)   │
                                                                  └──────────┘

Kafka의 역할:
  - 로그 유실 방지 (버퍼링)
  - 다수 소스 → 다수 싱크 연결 (허브)
  - 피크 트래픽 흡수
  - 재처리 가능 (오프셋 리셋)
```

### 4.3 실시간 데이터 파이프라인

```
┌──────────────┐    ┌───────┐    ┌──────────────┐    ┌──────────────┐
│ 데이터 소스   │───→│ Kafka │───→│ Stream 처리   │───→│ 데이터 싱크   │
│              │    │       │    │              │    │              │
│ - DB CDC     │    │ 토픽들 │    │ - Kafka      │    │ - Data Lake  │
│ - API 이벤트  │    │       │    │   Streams    │    │ - DW         │
│ - IoT 센서   │    │       │    │ - Flink      │    │ - Redis      │
│ - 클릭스트림  │    │       │    │ - Spark      │    │ - ES         │
└──────────────┘    └───────┘    └──────────────┘    └──────────────┘

CDC (Change Data Capture) 예시:
  MySQL → Debezium → Kafka → Flink → Elasticsearch
  → DB 변경사항을 실시간으로 검색 인덱스에 반영
```

---

## 5. 면접 질문 & 답변

### Q1. Kafka에서 메시지 순서를 보장하려면 어떻게 해야 하나요?

**A:**

Kafka는 **파티션 단위**로만 순서를 보장한다. 전체 토픽 수준의 순서 보장은 불가능하다.

순서 보장 전략:
1. **파티션 키 설계**: 순서가 필요한 메시지를 같은 파티션 키로 발행. 예를 들어 주문 이벤트는 `orderId`를 키로 사용하면 같은 주문의 모든 이벤트가 같은 파티션에 들어간다.
2. **파티션 수 = 1**: 극단적으로 파티션을 1개만 두면 전체 순서 보장이 가능하지만, 처리량이 단일 컨슈머로 제한된다.
3. **Producer 설정**: `max.in.flight.requests.per.connection=1` 또는 `enable.idempotence=true`로 설정하여 재시도 시 순서 역전을 방지한다.

주의사항:
- 컨슈머 그룹 내에서 하나의 파티션은 하나의 컨슈머만 소비하므로, 파티션 수 ≥ 컨슈머 수로 설계해야 한다.
- 파티션 키의 카디널리티가 낮으면 핫 파티션이 발생할 수 있다.

---

### Q2. RabbitMQ와 Kafka 중 어떤 상황에서 무엇을 선택해야 하나요?

**A:**

핵심 차이는 **메시지 소비 모델**이다.

| 기준 | Kafka 선택 | RabbitMQ 선택 |
|------|-----------|--------------|
| 처리량 | 초당 수십만~수백만 건 | 초당 수천~수만 건 |
| 메시지 재처리 | 오프셋 리셋으로 가능 | 불가 (소비 후 삭제) |
| 라우팅 복잡도 | 단순 (토픽 기반) | 복잡 (Exchange 패턴) |
| 소비 패턴 | 다수 컨슈머 그룹이 독립 소비 | 하나의 큐에서 경쟁 소비 |
| 사용 사례 | 로그, 이벤트 스트리밍, CDC | 작업 큐, 복잡한 라우팅, RPC |

Kafka는 "분산 커밋 로그"로 데이터를 보존하며 여러 컨슈머가 독립적으로 읽는 구조이고, RabbitMQ는 "스마트 브로커"로 메시지를 적극적으로 라우팅하고 소비 후 삭제하는 구조다.

---

### Q3. 메시지 큐에서 중복 메시지를 어떻게 처리하나요?

**A:**

분산 시스템에서 중복은 불가피하므로, **컨슈머 측에서 멱등성(Idempotency)**을 보장하는 것이 핵심이다.

구현 방법:

1. **고유 메시지 ID 기반 중복 체크**
   - 처리된 메시지 ID를 별도 테이블/캐시에 저장
   - 새 메시지 수신 시 이미 처리되었는지 확인
   - Redis SET이나 DB unique constraint 활용

2. **DB Upsert 활용**
   ```sql
   INSERT INTO orders (id, status, amount)
   VALUES ('order-123', 'CREATED', 50000)
   ON CONFLICT (id) DO UPDATE SET status = EXCLUDED.status;
   ```

3. **상태 기반 처리**
   - 현재 상태를 확인하고 유효한 전이만 수행
   - 예: 이미 "PAID" 상태인 주문에 대한 결제 이벤트 무시

4. **Kafka Exactly-Once Semantics (EOS)**
   - `enable.idempotence=true` + `transactional.id` 설정
   - Kafka 내부 처리에 한해 정확히 한 번 보장
   - 외부 시스템 연동 시에는 여전히 멱등성 필요

---

## 6. 핵심 질문 답변

> **메시지 큐에서 at-least-once와 exactly-once의 차이와 구현 난이도는?**

### 세 가지 전달 보장의 구현 방법

```
구현 난이도 스펙트럼:

  At-Most-Once ◄────────────────────────────────► Exactly-Once
  (매우 쉬움)        At-Least-Once                  (극도로 어려움)
                     (보통)
```

#### At-Most-Once 구현

```
난이도: ★☆☆☆☆

Producer: fire-and-forget (ACK 대기 안 함)
  acks=0, retries=0

Consumer: 수신 즉시 오프셋 커밋 후 처리
  enable.auto.commit=true

장점: 가장 빠르고 단순
단점: 네트워크 장애 시 메시지 유실
적합: 로그, 메트릭 (일부 유실 허용)
```

#### At-Least-Once 구현

```
난이도: ★★★☆☆

Producer: ACK 대기 + 재시도
  acks=all, retries=3

Consumer: 처리 완료 후 오프셋 커밋
  enable.auto.commit=false
  처리 → commitSync()

중복 발생 시나리오:
  1. Consumer가 메시지 처리 완료
  2. 오프셋 커밋 전 크래시
  3. 재시작 후 같은 메시지 재처리
  → 중복 발생!

해결: 컨슈머 측 멱등성 구현 필수
적합: 대부분의 비즈니스 로직 (결제, 주문)
```

#### Exactly-Once 구현

```
난이도: ★★★★★

방법 1: Kafka EOS (Kafka 내부 한정)
  Producer:
    enable.idempotence=true
    transactional.id=my-tx-id
  Consumer:
    isolation.level=read_committed
  Broker:
    PID + Sequence Number로 중복 감지
    트랜잭션 로그로 원자적 커밋

  한계: Kafka → Kafka 처리에서만 보장
        Kafka → DB 등 외부 시스템은 미보장

방법 2: At-Least-Once + 멱등성 (실용적 접근)
  ┌──────────────────────────────────────────────┐
  │  이것이 실무에서 가장 많이 쓰이는 패턴이다      │
  │                                              │
  │  1. At-Least-Once로 메시지 전달               │
  │  2. 컨슈머에서 멱등성 보장                     │
  │     - 고유 이벤트 ID로 중복 체크               │
  │     - DB 트랜잭션 내에서 처리 + 이벤트 ID 저장  │
  │  3. 결과적으로 비즈니스 로직은 1회만 실행        │
  └──────────────────────────────────────────────┘
```

#### 멱등성 연계 상세

```
┌─────────────────────────────────────────────────────────────┐
│              실용적 Exactly-Once 구현 패턴                    │
│                                                              │
│  Kafka Consumer                                              │
│       │                                                      │
│       ↓                                                      │
│  ┌─────────────────────────────────────────┐                │
│  │         DB Transaction BEGIN             │                │
│  │                                         │                │
│  │  1. SELECT FROM processed_events        │                │
│  │     WHERE event_id = ?                  │                │
│  │     → 이미 존재하면 SKIP                 │                │
│  │                                         │                │
│  │  2. 비즈니스 로직 실행                    │                │
│  │     (주문 생성, 결제 처리 등)              │                │
│  │                                         │                │
│  │  3. INSERT INTO processed_events        │                │
│  │     (event_id, processed_at)            │                │
│  │                                         │                │
│  │         DB Transaction COMMIT            │                │
│  └─────────────────────────────────────────┘                │
│       │                                                      │
│       ↓                                                      │
│  Kafka Offset Commit                                         │
│                                                              │
│  ※ DB 커밋 성공 + 오프셋 커밋 실패 시:                        │
│     → 메시지 재수신 → 중복 체크에서 걸림 → 안전               │
└─────────────────────────────────────────────────────────────┘
```

### 핵심 정리

| 보장 수준 | 구현 난이도 | 중복 | 유실 | 실무 적용 |
|-----------|-----------|------|------|----------|
| At-Most-Once | ★☆☆☆☆ | ✗ | ✓ | 로그/메트릭 |
| At-Least-Once | ★★★☆☆ | ✓ | ✗ | 대부분의 서비스 |
| Exactly-Once (Kafka EOS) | ★★★★★ | ✗ | ✗ | Kafka 내부 처리 |
| At-Least-Once + 멱등성 | ★★★☆☆ | ✗* | ✗ | **실무 표준** |

> *멱등성으로 중복 효과를 제거하므로 비즈니스 관점에서 중복 없음

**결론**: 순수한 Exactly-Once는 분산 시스템에서 이론적으로 불가능에 가깝다 (Two Generals Problem). 실무에서는 **At-Least-Once + 멱등성** 조합이 가장 현실적이고 널리 사용되는 패턴이다. Kafka EOS도 내부적으로는 멱등성 + 트랜잭션의 조합으로 구현된 것이다.

---

> 📅 Day 50 완료 | 다음: Day 51
