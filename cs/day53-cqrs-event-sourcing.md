# Day 53 - 시스템 설계: CQRS, 이벤트 소싱

> 71일 CS 커리큘럼 - Day 53

---

## 1. 핵심 질문

> **이벤트 소싱에서 이벤트 스키마가 변경되면 어떻게 대응하는가?**

이벤트 소싱 시스템은 이벤트를 영구 저장하므로, 스키마 변경 시 과거 이벤트와의 호환성이 핵심 과제다. 이 질문에 대한 상세 답변은 섹션 6에서 다룬다.

---

## 2. 개념 설명

### 2.1 CQRS (Command Query Responsibility Segregation)

CQRS는 **명령(Command)과 조회(Query)의 책임을 분리**하는 아키텍처 패턴이다.

#### 아키텍처 다이어그램

```
┌─────────────────────────────────────────────────────┐
│                     Client                          │
│              ┌──────────┬──────────┐                │
│              │  Command  │  Query   │                │
│              └────┬─────┴────┬─────┘                │
│                   │          │                       │
│         ┌────────▼───┐  ┌───▼────────┐              │
│         │  Command   │  │   Query    │              │
│         │  Handler   │  │  Handler   │              │
│         └────┬───────┘  └───┬────────┘              │
│              │              │                       │
│      ┌───────▼──────┐  ┌───▼──────────┐            │
│      │ Write Model  │  │ Read Model   │            │
│      │ (정규화 DB)   │  │ (비정규화 DB) │            │
│      └───────┬──────┘  └───▲──────────┘            │
│              │              │                       │
│              └──── 동기화 ───┘                       │
│            (이벤트/메시지 기반)                       │
└─────────────────────────────────────────────────────┘
```

#### Command / Query 분리

| 구분 | Command (쓰기) | Query (읽기) |
|------|---------------|-------------|
| 목적 | 상태 변경 | 데이터 조회 |
| 반환값 | 성공/실패 | 데이터 |
| 모델 | 도메인 모델 (정규화) | 뷰 모델 (비정규화) |
| 최적화 | 일관성, 유효성 검증 | 조회 성능 |
| 스케일링 | 독립적 스케일링 | 독립적 스케일링 |

#### 읽기/쓰기 모델 분리

```
Write Model (정규화)              Read Model (비정규화)
┌──────────┐                     ┌─────────────────────┐
│ orders   │                     │ order_summary_view   │
│──────────│                     │─────────────────────│
│ id       │    ──동기화──▶      │ order_id             │
│ user_id  │                     │ user_name            │
│ status   │                     │ product_name         │
│ total    │                     │ status               │
└──────────┘                     │ total                │
┌──────────┐                     │ created_at           │
│ products │                     └─────────────────────┘
│ users    │
└──────────┘
```

#### 동기화 방법

1. **동기식**: Command 처리 후 즉시 Read Model 갱신 (단순하지만 성능 저하)
2. **비동기 이벤트**: 이벤트 발행 → 구독자가 Read Model 갱신 (Eventual Consistency)
3. **CDC (Change Data Capture)**: DB 변경 로그를 캡처하여 Read Model 반영

#### 장단점

| 장점 | 단점 |
|------|------|
| 읽기/쓰기 독립 스케일링 | 시스템 복잡도 증가 |
| 각 모델에 최적화된 저장소 사용 | Eventual Consistency 관리 필요 |
| 읽기 성능 극대화 | 데이터 동기화 지연 가능 |
| 관심사 분리로 유지보수 용이 | 중복 데이터 관리 비용 |

---

### 2.2 이벤트 소싱 (Event Sourcing)

상태를 직접 저장하는 대신, **상태 변경을 일으킨 이벤트의 시퀀스를 저장**하는 패턴이다.

#### 핵심 원리: 상태 대신 이벤트 저장

```
전통적 방식 (상태 저장):
  orders 테이블: { id: 1, status: "shipped", total: 50000 }
  → 현재 상태만 알 수 있음, 변경 이력 소실

이벤트 소싱 방식 (이벤트 저장):
  Event 1: OrderCreated    { orderId: 1, items: [...], total: 50000 }
  Event 2: PaymentReceived { orderId: 1, amount: 50000 }
  Event 3: OrderShipped    { orderId: 1, trackingNo: "KR123" }
  → 모든 변경 이력 보존, 현재 상태는 이벤트 리플레이로 도출
```

#### 이벤트 스토어 구조

```
┌─────────────────────────────────────────────────────┐
│                   Event Store                       │
│─────────────────────────────────────────────────────│
│ sequence │ aggregate_id │ type           │ data     │
│──────────│──────────────│────────────────│──────────│
│    1     │  order-001   │ OrderCreated   │ {...}    │
│    2     │  order-001   │ PaymentReceived│ {...}    │
│    3     │  order-002   │ OrderCreated   │ {...}    │
│    4     │  order-001   │ OrderShipped   │ {...}    │
│    5     │  order-002   │ OrderCancelled │ {...}    │
└─────────────────────────────────────────────────────┘
  * append-only: 이벤트는 절대 수정/삭제하지 않음
  * 순서 보장: sequence로 전역 순서 관리
```

#### 스냅샷 (Snapshot)

이벤트가 수천 개 쌓이면 리플레이 비용이 커진다. 스냅샷은 특정 시점의 상태를 캐싱한다.

```
이벤트 리플레이 (스냅샷 없음):
  Event 1 → Event 2 → ... → Event 5000 → 현재 상태
  (5000개 이벤트 순차 적용 → 느림)

스냅샷 활용:
  Snapshot @Event 4990 → Event 4991 → ... → Event 5000 → 현재 상태
  (10개 이벤트만 적용 → 빠름)
```

#### 장단점

| 장점 | 단점 |
|------|------|
| 완전한 감사 추적 (Audit Trail) | 이벤트 스토어 용량 증가 |
| 시간 여행 디버깅 가능 | 이벤트 스키마 진화 복잡 |
| 이벤트 리플레이로 상태 재구성 | 학습 곡선이 높음 |
| 도메인 이벤트 기반 통합 용이 | Eventual Consistency 처리 필요 |

---

### 2.3 스키마 진화 (Schema Evolution)

이벤트는 영구 저장되므로, 스키마 변경 시 과거 이벤트와의 호환이 필수다.

#### 전략 1: 업캐스팅 (Upcasting)

이벤트를 읽을 때 **구버전을 신버전으로 변환**한다. 저장된 데이터는 변경하지 않는다.

```python
class OrderCreatedV1:
    order_id: str
    total: int  # 단일 통화 가정

class OrderCreatedV2:
    order_id: str
    total: int
    currency: str  # 신규 필드

def upcast_order_created_v1_to_v2(event_data: dict) -> dict:
    event_data["currency"] = "KRW"  # 기본값 부여
    return event_data
```

#### 전략 2: 레이지 마이그레이션 (Lazy Migration)

이벤트가 **읽힐 때만** 새 형식으로 변환하여 다시 저장한다.

```
읽기 요청 → 구버전 이벤트 발견 → 변환 → 신버전으로 재저장 → 반환
```

#### 전략 3: 버전 관리 (Versioning)

이벤트 타입에 **버전 번호를 포함**하여 여러 버전을 공존시킨다.

```python
# 이벤트 타입에 버전 명시
event = {
    "type": "OrderCreated",
    "version": 2,
    "data": {"order_id": "001", "total": 50000, "currency": "KRW"}
}
```

---

### 2.4 CQRS + 이벤트 소싱 조합

두 패턴은 독립적이지만, 함께 사용하면 강력한 시너지를 낸다.

```
┌──────────────────────────────────────────────────────────┐
│                    CQRS + Event Sourcing                 │
│                                                          │
│  [Command]                          [Query]              │
│     │                                  ▲                 │
│     ▼                                  │                 │
│  ┌──────────┐                   ┌──────────────┐         │
│  │ Command  │                   │   Query      │         │
│  │ Handler  │                   │   Handler    │         │
│  └────┬─────┘                   └──────▲───────┘         │
│       │                                │                 │
│       ▼                                │                 │
│  ┌──────────┐    Projection     ┌──────┴───────┐         │
│  │  Event   │ ──────────────▶   │  Read Model  │         │
│  │  Store   │   (이벤트 구독)    │  (View DB)   │         │
│  └──────────┘                   └──────────────┘         │
│                                                          │
│  Write 측: 이벤트 소싱으로 이벤트 저장                      │
│  Read 측: 이벤트를 구독하여 비정규화된 뷰 갱신               │
└──────────────────────────────────────────────────────────┘
```

- Write 측은 이벤트 스토어에 이벤트를 append
- Projection이 이벤트를 구독하여 Read Model(뷰 DB)을 갱신
- Read 측은 최적화된 뷰 DB에서 직접 조회
- 이벤트 스토어가 **단일 진실 공급원(Single Source of Truth)**

---

### 2.5 Eventual Consistency 처리

CQRS에서 Write와 Read 모델 사이에는 동기화 지연이 발생한다.

#### 처리 전략

| 전략 | 설명 |
|------|------|
| **Read-your-writes** | 쓰기 직후 자신의 읽기는 Write DB에서 직접 조회 |
| **Causal Consistency** | 인과 관계가 있는 이벤트의 순서를 보장 |
| **UI 낙관적 업데이트** | 클라이언트가 서버 응답 전에 UI를 먼저 갱신 |
| **폴링/SSE** | Read Model 갱신 완료 시 클라이언트에 알림 |

```
사용자 → 주문 생성 Command → 성공 응답
         │
         ├─ UI: 낙관적으로 "주문 완료" 표시
         │
         └─ 백그라운드: Event → Projection → Read Model 갱신
                        (수 ms ~ 수 초 지연)
```

---

## 3. 예시

### 3.1 주문 시스템 CQRS 아키텍처

```python
# === Command 측 ===
class CreateOrderCommand:
    user_id: str
    items: list

class OrderCommandHandler:
    def handle(self, cmd: CreateOrderCommand):
        order = Order.create(cmd.user_id, cmd.items)
        self.event_store.append(order.id, order.pending_events)
        self.event_bus.publish(order.pending_events)

# === Query 측 ===
class OrderQueryHandler:
    def get_order_summary(self, order_id: str) -> dict:
        return self.read_db.find_one({"order_id": order_id})

# === Projection (이벤트 → Read Model 동기화) ===
class OrderProjection:
    def on_order_created(self, event):
        self.read_db.insert({
            "order_id": event.order_id,
            "user_name": self.user_cache[event.user_id],
            "status": "created",
            "total": event.total
        })

    def on_order_shipped(self, event):
        self.read_db.update(
            {"order_id": event.order_id},
            {"status": "shipped", "tracking_no": event.tracking_no}
        )
```

### 3.2 이벤트 소싱 주문 상태 복원

```python
class Order:
    def __init__(self):
        self.status = None
        self.items = []
        self.total = 0

    @staticmethod
    def from_events(events: list) -> "Order":
        order = Order()
        for e in events:
            order.apply(e)
        return order

    def apply(self, event):
        match event["type"]:
            case "OrderCreated":
                self.status = "created"
                self.items = event["data"]["items"]
                self.total = event["data"]["total"]
            case "PaymentReceived":
                self.status = "paid"
            case "OrderShipped":
                self.status = "shipped"
            case "OrderCancelled":
                self.status = "cancelled"

# 사용 예시
events = event_store.get_events("order-001")
order = Order.from_events(events)
print(order.status)  # "shipped"
```

### 3.3 스냅샷 생성

```python
class SnapshotStore:
    def save(self, aggregate_id: str, version: int, state: dict):
        self.db.upsert({
            "aggregate_id": aggregate_id,
            "version": version,
            "state": state
        })

    def load_with_snapshot(self, aggregate_id: str) -> "Order":
        snapshot = self.db.find_one({"aggregate_id": aggregate_id})
        if snapshot:
            order = Order.from_snapshot(snapshot["state"])
            new_events = event_store.get_events_after(aggregate_id, snapshot["version"])
        else:
            order = Order()
            new_events = event_store.get_events(aggregate_id)
        for e in new_events:
            order.apply(e)
        return order
```

---

## 4. CS 활용

### 4.1 금융 시스템 (원장 / Ledger)

```
계좌 잔액을 직접 UPDATE하지 않고, 모든 거래를 이벤트로 기록한다.

Event Store (원장):
  ┌─────┬──────────────────┬────────────┬───────────┐
  │ seq │ type             │ account    │ amount    │
  │─────│──────────────────│────────────│───────────│
  │  1  │ AccountOpened    │ ACC-001    │ 0         │
  │  2  │ DepositMade      │ ACC-001    │ +1000000  │
  │  3  │ WithdrawalMade   │ ACC-001    │ -200000   │
  │  4  │ TransferSent     │ ACC-001    │ -300000   │
  └─────┴──────────────────┴────────────┴───────────┘

잔액 = 이벤트 리플레이: 0 + 1000000 - 200000 - 300000 = 500000원
```

- 모든 거래 내역이 불변으로 보존 → 규제 준수
- 특정 시점의 잔액 재계산 가능 (시간 여행)
- 이중 기장(Double-entry) 패턴과 자연스럽게 결합

### 4.2 감사 로그 (Audit Log)

- 이벤트 소싱 자체가 완전한 감사 추적
- **누가, 언제, 무엇을** 변경했는지 모든 이력 보존
- 컴플라이언스 요구사항 (GDPR, SOX 등) 충족
- 문제 발생 시 정확한 시점으로 되돌아가 원인 분석 가능

### 4.3 실시간 대시보드

```
┌──────────┐     ┌──────────┐     ┌──────────────┐     ┌────────────┐
│  Event   │ ──▶ │  Event   │ ──▶ │  Projection  │ ──▶ │ Dashboard  │
│  Store   │     │  Bus     │     │  (집계/변환)  │     │ (WebSocket)│
└──────────┘     └──────────┘     └──────────────┘     └────────────┘
```

- 이벤트 스트림을 실시간으로 구독하여 대시보드 갱신
- 여러 Projection을 만들어 다양한 뷰 제공 (매출 현황, 주문 통계 등)
- 새로운 대시보드 추가 시 기존 이벤트를 리플레이하여 초기 데이터 구축

---

## 5. 면접 질문 & 답변

### Q1. CQRS를 도입해야 하는 시점은 언제인가?

**A:** 다음 조건이 충족될 때 CQRS 도입을 고려한다:

1. **읽기/쓰기 비율이 극단적으로 다를 때** — 읽기가 쓰기보다 100배 이상 많은 경우, 읽기 모델을 별도로 최적화하면 큰 성능 이점을 얻는다.
2. **읽기와 쓰기의 데이터 모델이 크게 다를 때** — 쓰기는 정규화된 도메인 모델, 읽기는 여러 테이블을 조인한 비정규화 뷰가 필요한 경우.
3. **독립적 스케일링이 필요할 때** — 읽기와 쓰기를 각각 다른 인프라로 스케일링해야 하는 경우.

단순한 CRUD 애플리케이션에서는 오버엔지니어링이 되므로 도입하지 않는다.

---

### Q2. 이벤트 소싱에서 GDPR의 "잊힐 권리"를 어떻게 구현하는가?

**A:** 이벤트는 불변이므로 삭제가 원칙적으로 불가하다. 다음 전략을 사용한다:

1. **Crypto Shredding** — 개인정보를 암호화하여 이벤트에 저장하고, 삭제 요청 시 해당 사용자의 암호화 키만 폐기한다. 이벤트 데이터는 남아있지만 복호화가 불가능해진다.
2. **개인정보 분리 저장** — 이벤트에는 사용자 ID만 참조로 저장하고, 실제 개인정보는 별도 저장소에 보관한다. 삭제 요청 시 별도 저장소의 데이터만 삭제한다.

```
Event: { type: "OrderCreated", user_ref: "user-123", ... }
Personal DB: { id: "user-123", name: "암호화된 값", encryption_key_id: "key-456" }

삭제 요청 → key-456 폐기 → 개인정보 복호화 불가
```

---

### Q3. 이벤트 소싱 시스템에서 성능 병목이 발생하면 어떻게 해결하는가?

**A:** 주요 병목 지점과 해결책:

1. **이벤트 리플레이 느림** → 스냅샷 도입. N개 이벤트마다 또는 주기적으로 스냅샷을 생성하여 리플레이 범위를 줄인다.
2. **이벤트 스토어 쓰기 병목** → 파티셔닝. Aggregate ID 기반으로 이벤트 스토어를 샤딩한다.
3. **Projection 지연** → 병렬 Projection. 독립적인 Read Model별로 별도 프로세스에서 이벤트를 소비한다. 필요 시 Projection을 처음부터 재구축(Rebuild)할 수 있다.

---

## 6. 핵심 질문 답변

> **이벤트 소싱에서 이벤트 스키마가 변경되면 어떻게 대응하는가?**

이벤트 소싱에서 이벤트는 **불변(immutable)**이므로 과거 이벤트를 수정할 수 없다. 따라서 스키마 변경 시 다음 3가지 전략을 활용한다.

### 전략 1: 업캐스팅 (Upcasting)

이벤트를 **이벤트 스토어에서 읽는 시점에** 구버전을 신버전으로 변환한다. 저장된 원본 데이터는 변경하지 않는다.

```
Event Store: { type: "OrderCreated", version: 1, data: { total: 50000 } }
                                    │
                              Upcaster 적용
                                    │
                                    ▼
Application: { type: "OrderCreated", version: 2, data: { total: 50000, currency: "KRW" } }
```

- 장점: 원본 데이터 보존, 마이그레이션 불필요
- 단점: 읽기 시마다 변환 비용 발생, 버전이 많아지면 체인이 복잡해짐
- 적합: 필드 추가, 필드명 변경 등 단순한 변경

### 전략 2: 레이지 마이그레이션 (Lazy Migration)

이벤트가 **읽힐 때 변환하고, 변환된 결과를 다시 저장**한다. 점진적으로 모든 이벤트가 신버전으로 전환된다.

```
1차 읽기: v1 이벤트 발견 → v2로 변환 → v2로 재저장 → 반환
2차 읽기: v2 이벤트 발견 → 변환 불필요 → 바로 반환

시간이 지나면 자주 접근되는 이벤트는 모두 최신 버전으로 전환됨
```

- 장점: 대규모 일괄 마이그레이션 불필요, 점진적 전환
- 단점: 읽기 시 쓰기 발생 (성능 영향), 전환 완료 시점 예측 불가
- 적합: 접근 빈도가 높은 이벤트가 많은 시스템

### 전략 3: 버전 관리 (Versioning)

이벤트 타입에 **명시적 버전 번호를 포함**하여 여러 버전이 공존하도록 한다. 소비자는 자신이 처리할 수 있는 버전을 선택한다.

```
Event Store:
  { type: "OrderCreated", version: 1, data: { total: 50000 } }
  { type: "OrderCreated", version: 2, data: { total: 30000, currency: "USD" } }

Consumer:
  match event.version:
      case 1: handle_v1(event)  # 레거시 처리
      case 2: handle_v2(event)  # 최신 처리
```

- 장점: 하위 호환성 완벽 보장, 소비자별 독립적 마이그레이션
- 단점: 소비자 코드에 여러 버전 핸들러 유지 필요
- 적합: 다수의 소비자가 있는 분산 시스템

### 실무 권장 조합

```
단순 변경 (필드 추가)     → 업캐스팅
중간 복잡도 (구조 변경)   → 업캐스팅 + 버전 관리
대규모 변경 (완전 재설계) → 버전 관리 + 레이지 마이그레이션
```

핵심 원칙: **이벤트 스토어의 원본 데이터는 가능한 한 보존**하고, 변환 로직을 읽기 경로에 배치하여 하위 호환성을 유지한다.
