# Day 61 - 설계 원칙: DDD, 클린 아키텍처, 헥사고날

> 71일 CS 커리큘럼 - 소프트웨어 아키텍처 설계 원칙 심화

---

## 1. 핵심 질문

> **Bounded Context 경계를 잘못 나누면 어떤 문제가 생기는가?**

이 질문은 DDD의 핵심인 도메인 경계 설정이 시스템 전체에 미치는 영향을 이해하는 데 중요하다. 답변은 문서 마지막 섹션에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 DDD (Domain-Driven Design)

DDD는 복잡한 소프트웨어의 핵심 복잡성을 **도메인 모델**에 집중하여 해결하는 설계 철학이다.

#### 2.1.1 Ubiquitous Language (보편 언어)

개발자와 도메인 전문가가 **동일한 용어**를 사용하여 소통하는 것이다.

```
❌ 잘못된 예:
  - 개발자: "User 테이블의 row를 insert한다"
  - 기획자: "회원가입을 한다"

✅ 올바른 예:
  - 개발자 + 기획자: "회원(Member)이 가입(Register)한다"
  → 코드에도 Member.register()로 반영
```

#### 2.1.2 Bounded Context (경계 컨텍스트)

동일한 용어가 **다른 의미**를 가지는 경계를 명확히 구분한다.

```
┌─────────────────────┐  ┌─────────────────────┐
│   주문 Context       │  │   배송 Context       │
│                     │  │                     │
│  "상품" = 주문 항목   │  │  "상품" = 배송 물품   │
│  "고객" = 주문자     │  │  "고객" = 수령인     │
│  "주소" = 청구지 주소 │  │  "주소" = 배송지 주소 │
└─────────────────────┘  └─────────────────────┘
         │                         │
         └────── 서로 다른 모델 ──────┘
```

#### 2.1.3 Entity vs Value Object

| 구분 | Entity | Value Object |
|------|--------|-------------|
| 식별성 | 고유 ID로 식별 | 속성 값으로 식별 |
| 가변성 | 상태 변경 가능 | 불변(Immutable) |
| 생명주기 | 독립적 생명주기 | Entity에 종속 |
| 동등성 | ID가 같으면 동일 | 모든 속성이 같으면 동일 |
| 예시 | 주문(Order), 회원(Member) | 금액(Money), 주소(Address) |

```java
// Entity - ID로 식별
public class Order {
    private OrderId id;
    private OrderStatus status;

    public void cancel() {
        if (this.status != OrderStatus.PLACED)
            throw new IllegalStateException("취소 불가 상태");
        this.status = OrderStatus.CANCELLED;
    }
}

// Value Object - 속성으로 식별, 불변
public record Money(int amount, Currency currency) {
    public Money add(Money other) {
        if (!this.currency.equals(other.currency))
            throw new IllegalArgumentException("통화 불일치");
        return new Money(this.amount + other.amount, this.currency);
    }
}
```

#### 2.1.4 Aggregate (집합체)

관련 Entity와 Value Object를 하나의 **일관성 경계**로 묶는 단위이다. Aggregate Root를 통해서만 내부 객체에 접근한다.

```
┌─────────────── Order Aggregate ───────────────┐
│                                               │
│   ┌──────────────┐                            │
│   │ Order (Root) │──┬── OrderLine (Entity)    │
│   │              │  ├── OrderLine (Entity)    │
│   │  - orderId   │  └── OrderLine (Entity)    │
│   │  - status    │                            │
│   │  - totalPrice│── ShippingInfo (VO)        │
│   └──────────────┘── Orderer (VO)             │
│                                               │
│  규칙: 외부에서 OrderLine에 직접 접근 불가       │
│        반드시 Order를 통해 조작                  │
└───────────────────────────────────────────────┘
```

#### 2.1.5 Domain Event

도메인에서 발생한 **의미 있는 사건**을 표현한다.

```java
public record OrderPlacedEvent(
    OrderId orderId, CustomerId customerId,
    Money totalAmount, Instant occurredAt
) implements DomainEvent {}
```

#### 2.1.6 Context Map

Bounded Context 간의 관계를 시각화한 지도이다.

```
┌──────────┐  Upstream    ┌──────────┐
│  주문     │─────────────▶│  결제     │  (Customer-Supplier)
│ Context  │              │ Context  │
└──────────┘              └──────────┘
      │                        │
      │ Published Language     │ Conformist
      ▼                        ▼
┌──────────┐  ACL         ┌──────────┐
│  배송     │◀─────────────│  외부PG   │  (Anti-Corruption Layer)
│ Context  │              │ Context  │
└──────────┘              └──────────┘

관계 패턴:
- Customer-Supplier: 상류가 하류의 요구를 수용
- Conformist: 하류가 상류 모델을 그대로 따름
- ACL: 외부 모델 오염 방지 변환 계층
- Shared Kernel: 두 Context가 공유하는 모델 (최소화 권장)
```

---

### 2.2 클린 아키텍처 (Clean Architecture)

Robert C. Martin이 제안한 아키텍처로, **의존성 방향**을 안쪽(도메인)으로 향하게 하여 비즈니스 로직을 외부 기술로부터 보호한다.

#### 2.2.1 의존성 규칙 (Dependency Rule)

> **바깥 레이어가 안쪽 레이어에 의존한다. 안쪽은 바깥을 절대 모른다.**

```
        ┌─────────────────────────────────────┐
        │  Framework & Drivers (가장 바깥)      │
        │  ┌─────────────────────────────────┐ │
        │  │  Interface Adapters             │ │
        │  │  ┌─────────────────────────────┐│ │
        │  │  │  Use Cases (Application)    ││ │
        │  │  │  ┌─────────────────────────┐││ │
        │  │  │  │  Entities (Domain)      │││ │
        │  │  │  │  (가장 안쪽, 핵심)       │││ │
        │  │  │  └─────────────────────────┘││ │
        │  │  └─────────────────────────────┘│ │
        │  └─────────────────────────────────┘ │
        └─────────────────────────────────────┘
                    ← 의존성 방향 (바깥→안쪽)
```

#### 2.2.2 각 레이어의 역할

| 레이어 | 역할 | 포함 요소 |
|--------|------|----------|
| Entity | 핵심 비즈니스 규칙 | 도메인 모델, 비즈니스 규칙 |
| Use Case | 애플리케이션 비즈니스 규칙 | 유스케이스 구현, 입출력 포트 |
| Interface Adapter | 데이터 변환 | Controller, Presenter, Gateway |
| Framework & Driver | 외부 도구 | DB, Web Framework, UI |

#### 2.2.3 의존성 역전 (DIP) 적용

안쪽 레이어가 바깥 기술에 의존하지 않도록 **인터페이스를 안쪽에 정의**하고, 바깥에서 구현한다.

```java
// ── Domain 레이어 (안쪽) ──
public interface OrderRepository {
    Order findById(OrderId id);
    void save(Order order);
}

// ── Use Case 레이어 ──
public class PlaceOrderUseCase {
    private final OrderRepository orderRepository;

    public PlaceOrderUseCase(OrderRepository repo) {
        this.orderRepository = repo;
    }

    public OrderId execute(PlaceOrderCommand cmd) {
        Order order = Order.create(cmd.customerId(), cmd.items());
        orderRepository.save(order);
        return order.getId();
    }
}

// ── Infrastructure 레이어 (바깥) ──
public class JpaOrderRepository implements OrderRepository {
    private final JpaOrderEntityRepository jpaRepo;

    @Override
    public void save(Order order) {
        jpaRepo.save(OrderJpaEntity.from(order));
    }
}
```

```
의존성 흐름:

  JpaOrderRepository ──▶ OrderRepository(인터페이스) ◀── PlaceOrderUseCase
  (Infrastructure)        (Domain에 정의)               (Application)

  → 인프라가 도메인에 의존, 도메인은 인프라를 모름
```

---

### 2.3 헥사고날 아키텍처 (Hexagonal / Ports & Adapters)

Alistair Cockburn이 제안한 아키텍처로, 애플리케이션을 **포트(Port)**와 **어댑터(Adapter)**로 구성하여 도메인을 외부로부터 격리한다.

#### 2.3.1 포트와 어댑터

```
              Driving (Primary)                    Driven (Secondary)
              외부 → 애플리케이션                    애플리케이션 → 외부

  ┌────────┐    ┌──────┐    ┌──────────────┐    ┌──────┐    ┌────────┐
  │  REST  │───▶│Inbound│───▶│              │───▶│Outbnd│───▶│  DB    │
  │  API   │    │ Port  │    │   Domain     │    │ Port │    │        │
  └────────┘    └──────┘    │   (Core)     │    └──────┘    └────────┘
  ┌────────┐    ┌──────┐    │              │    ┌──────┐    ┌────────┐
  │  CLI   │───▶│Inbound│───▶│              │───▶│Outbnd│───▶│ Kafka  │
  │        │    │ Port  │    └──────────────┘    │ Port │    │        │
  └────────┘    └──────┘                        └──────┘    └────────┘
                Adapter                                      Adapter
```

- **Inbound Port**: 외부가 도메인을 호출하는 인터페이스 (Use Case 인터페이스)
- **Inbound Adapter**: 포트를 호출하는 구현체 (REST Controller, CLI 등)
- **Outbound Port**: 도메인이 외부를 호출하는 인터페이스 (Repository 등)
- **Outbound Adapter**: 포트를 구현하는 외부 기술 (JPA, Kafka Producer 등)

```java
// Inbound Port (도메인이 정의)
public interface PlaceOrderPort {
    OrderId placeOrder(PlaceOrderCommand cmd);
}

// Inbound Adapter (외부에서 구현)
@RestController
public class OrderController {
    private final PlaceOrderPort placeOrderPort;

    @PostMapping("/orders")
    public ResponseEntity<OrderId> place(@RequestBody OrderRequest req) {
        return ResponseEntity.ok(placeOrderPort.placeOrder(req.toCommand()));
    }
}

// Outbound Port (도메인이 정의)
public interface SendOrderEventPort {
    void send(OrderPlacedEvent event);
}

// Outbound Adapter (외부에서 구현)
public class KafkaOrderEventAdapter implements SendOrderEventPort {
    private final KafkaTemplate<String, Object> kafka;

    @Override
    public void send(OrderPlacedEvent event) {
        kafka.send("order-events", event);
    }
}
```

---

### 2.4 레이어드 vs 헥사고날 vs 클린 아키텍처 비교

| 비교 항목 | 레이어드 | 헥사고날 | 클린 |
|-----------|---------|---------|------|
| 핵심 개념 | 수직 레이어 분리 | 포트와 어댑터 | 동심원 의존성 규칙 |
| 의존성 방향 | 위→아래 (단방향) | 안쪽→바깥 (양방향 포트) | 바깥→안쪽 (엄격) |
| 도메인 위치 | 중간 레이어 | 정중앙 | 가장 안쪽 원 |
| 테스트 용이성 | 낮음 (DB 의존) | 높음 (포트 Mock) | 높음 (경계 명확) |
| 복잡도 | 낮음 | 중간 | 높음 |
| 적합한 상황 | 단순 CRUD | 외부 연동 많은 시스템 | 복잡한 비즈니스 로직 |

```
레이어드:                헥사고날:              클린:
┌────────────┐                                ┌──────────┐
│ Presentation│         ┌──────┐              │Framework │
├────────────┤      ┌───┤Domain├───┐          │┌────────┐│
│  Business  │      │   └──────┘   │          ││Adapter ││
├────────────┤    Port          Port          ││┌──────┐││
│    Data    │      │              │          │││UseCase│││
├────────────┤   Adapter      Adapter        ││││Entity││││
│     DB     │                                │││└──────┘│││
└────────────┘                                ││└────────┘││
  (위→아래)        (안쪽↔바깥)                 │└──────────┘│
                                              └────────────┘
                                                (바깥→안쪽)
```

---

## 3. 실전 예시

### 3.1 주문 도메인 DDD 모델링

```
Context Map:
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  회원 Context │     │  주문 Context │     │  결제 Context │
│              │     │              │     │              │
│  Member      │────▶│  Order       │────▶│  Payment     │
│  MemberGrade │     │  OrderLine   │     │  PaymentMethod│
│              │     │  Orderer(VO) │     │              │
└──────────────┘     └──────┬───────┘     └──────────────┘
                            │
                     Domain Event:
                     OrderPlacedEvent
                            │
                     ┌──────▼───────┐     ┌──────────────┐
                     │  재고 Context │     │  배송 Context │
                     │              │     │              │
                     │  Stock       │     │  Delivery    │
                     │  StockHistory│     │  DeliveryItem│
                     └──────────────┘     └──────────────┘
```

주문 Aggregate 상세 모델:

```java
// Aggregate Root
public class Order {
    private OrderId id;
    private Orderer orderer;          // VO
    private List<OrderLine> lines;    // Entity
    private ShippingInfo shipping;    // VO
    private Money totalPrice;         // VO
    private OrderStatus status;

    public static Order create(Orderer orderer, List<OrderLineRequest> items, ShippingInfo shipping) {
        Order order = new Order();
        order.id = OrderId.generate();
        order.orderer = orderer;
        order.shipping = shipping;
        order.lines = items.stream()
            .map(i -> new OrderLine(i.productId(), i.price(), i.quantity()))
            .toList();
        order.recalculateTotal();
        order.status = OrderStatus.PAYMENT_WAITING;
        return order;
    }

    public void pay() {
        if (status != OrderStatus.PAYMENT_WAITING)
            throw new IllegalStateException("결제 대기 상태가 아닙니다");
        this.status = OrderStatus.PREPARING;
        Events.raise(new OrderPaidEvent(this.id));
    }

    public void cancel() {
        if (!isCancellable())
            throw new IllegalStateException("취소 불가 상태: " + status);
        this.status = OrderStatus.CANCELLED;
        Events.raise(new OrderCancelledEvent(this.id));
    }

    private boolean isCancellable() {
        return status == OrderStatus.PAYMENT_WAITING || status == OrderStatus.PREPARING;
    }

    private void recalculateTotal() {
        this.totalPrice = lines.stream()
            .map(OrderLine::totalPrice)
            .reduce(Money.ZERO, Money::add);
    }
}
```

### 3.2 헥사고날 패키지 구조

```
com.example.order/
├── domain/                          # 도메인 핵심
│   ├── model/
│   │   ├── Order.java               # Aggregate Root
│   │   ├── OrderLine.java           # Entity
│   │   ├── OrderId.java             # VO
│   │   ├── Money.java               # VO
│   │   └── OrderStatus.java         # Enum
│   ├── event/
│   │   ├── OrderPlacedEvent.java
│   │   └── OrderCancelledEvent.java
│   └── exception/
│       └── OrderNotFoundException.java
│
├── application/                     # 유스케이스 (Inbound Port)
│   ├── port/
│   │   ├── in/
│   │   │   ├── PlaceOrderUseCase.java
│   │   │   └── CancelOrderUseCase.java
│   │   └── out/
│   │       ├── LoadOrderPort.java
│   │       ├── SaveOrderPort.java
│   │       └── OrderEventPort.java
│   └── service/
│       ├── PlaceOrderService.java   # UseCase 구현
│       └── CancelOrderService.java
│
└── adapter/                         # 어댑터 (외부 기술)
    ├── in/
    │   ├── web/
    │   │   ├── OrderController.java
    │   │   ├── OrderRequest.java
    │   │   └── OrderResponse.java
    │   └── cli/
    │       └── OrderCliAdapter.java
    └── out/
        ├── persistence/
        │   ├── JpaOrderRepository.java
        │   ├── OrderJpaEntity.java
        │   └── OrderMapper.java
        └── messaging/
            └── KafkaOrderEventAdapter.java
```

### 3.3 클린 아키텍처 디렉토리 구조

```
src/main/java/com/example/order/
│
├── entity/                          # 가장 안쪽 원 - 도메인
│   ├── Order.java
│   ├── OrderLine.java
│   ├── Money.java
│   └── OrderStatus.java
│
├── usecase/                         # 두 번째 원 - 애플리케이션
│   ├── PlaceOrderUseCase.java       # Input Port
│   ├── PlaceOrderInteractor.java    # 구현체
│   ├── OrderDataGateway.java        # Output Port (인터페이스)
│   ├── PlaceOrderRequest.java       # Input DTO
│   └── PlaceOrderResponse.java      # Output DTO
│
├── adapter/                         # 세 번째 원 - Interface Adapter
│   ├── controller/
│   │   ├── OrderController.java     # Presenter + Controller
│   │   └── OrderViewModel.java
│   ├── gateway/
│   │   └── OrderDatabaseGateway.java # Gateway 구현
│   └── presenter/
│       └── OrderPresenter.java
│
└── framework/                       # 가장 바깥 원 - Framework
    ├── config/
    │   └── BeanConfig.java
    ├── persistence/
    │   ├── OrderJpaEntity.java
    │   └── SpringDataOrderRepo.java
    └── web/
        └── WebConfig.java
```

---

## 4. CS 활용

### 4.1 마이크로서비스 경계 설계

DDD의 Bounded Context는 마이크로서비스 분리의 **가장 자연스러운 기준**이다.

```
모노리스 → 마이크로서비스 전환 시:

  ❌ 기술 기준 분리 (안티패턴)
  ┌──────────┐ ┌──────────┐ ┌──────────┐
  │ API 서비스│ │ DB 서비스 │ │ 캐시 서비스│
  └──────────┘ └──────────┘ └──────────┘
  → 모든 서비스가 서로 의존, 분산 모노리스 발생

  ✅ 도메인 기준 분리 (DDD)
  ┌──────────┐ ┌──────────┐ ┌──────────┐
  │ 주문 서비스│ │ 결제 서비스│ │ 배송 서비스│
  └──────────┘ └──────────┘ └──────────┘
  → 각 서비스가 독립적 배포/확장 가능
```

서비스 간 통신은 Domain Event를 통해 **비동기 이벤트 기반**으로 설계한다:

```
주문 서비스 ──OrderPlacedEvent──▶ 메시지 브로커 ──▶ 결제 서비스
                                      │
                                      └──▶ 재고 서비스
                                      └──▶ 알림 서비스
```

### 4.2 모노리스 모듈화

마이크로서비스 전환 전, 모노리스 내에서 **모듈 경계를 먼저 정리**하는 전략이다.

```
Modular Monolith 구조:

src/
├── order-module/           # 주문 Bounded Context
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── OrderModuleApi.java # 다른 모듈에 공개하는 인터페이스
│
├── payment-module/         # 결제 Bounded Context
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── PaymentModuleApi.java
│
└── shared-kernel/          # 공유 커널 (최소화)
    ├── Money.java
    └── DomainEvent.java

규칙:
1. 모듈 간 직접 참조 금지 → 반드시 공개 API를 통해 통신
2. 모듈별 독립 DB 스키마 (또는 스키마 분리)
3. 이벤트 기반 모듈 간 통신
```

```java
// 모듈 간 통신 예시 - 주문 모듈이 결제 모듈 호출
// 주문 모듈 내부
public class PlaceOrderService {
    private final PaymentModuleApi paymentApi; // 인터페이스만 의존

    public void placeOrder(PlaceOrderCommand cmd) {
        Order order = Order.create(cmd);
        orderRepository.save(order);
        paymentApi.requestPayment(order.getId(), order.getTotalPrice());
    }
}
```

---

## 5. 면접 질문 & 답변

### Q1. DDD에서 Aggregate를 설계할 때 주의할 점은?

**A1:**

1. **Aggregate는 작게 유지한다**: 하나의 트랜잭션에서 하나의 Aggregate만 수정하는 것이 원칙이다. 큰 Aggregate는 동시성 충돌과 성능 저하를 유발한다.

2. **Aggregate 간 참조는 ID로 한다**: 직접 객체 참조 대신 ID 참조를 사용하여 경계를 명확히 한다.
```java
// ❌ 직접 참조
public class Order {
    private Member member; // 다른 Aggregate 직접 참조
}

// ✅ ID 참조
public class Order {
    private MemberId ordererId; // ID로만 참조
}
```

3. **Aggregate 간 일관성은 결과적 일관성(Eventual Consistency)**으로 처리한다. Domain Event를 통해 비동기로 다른 Aggregate를 갱신한다.

---

### Q2. 클린 아키텍처에서 의존성 역전 원칙(DIP)이 왜 중요한가?

**A2:**

DIP가 없으면 비즈니스 로직이 특정 기술(JPA, Spring 등)에 직접 의존하게 되어 다음 문제가 발생한다:

- **테스트 어려움**: DB 없이 비즈니스 로직 테스트 불가
- **기술 교체 비용**: ORM 변경 시 비즈니스 로직까지 수정 필요
- **관심사 혼재**: 비즈니스 규칙과 기술 코드가 섞임

DIP를 적용하면:
```
[UseCase] ──의존──▶ [Repository 인터페이스] ◀──구현── [JPA Repository]
                    (도메인 레이어에 정의)           (인프라 레이어)
```
- 도메인은 인터페이스만 알고, 구현 기술을 모른다
- 테스트 시 Mock 구현체로 교체 가능
- 기술 변경 시 어댑터만 교체하면 됨

---

### Q3. 헥사고날 아키텍처에서 Inbound Port와 Outbound Port의 차이는?

**A3:**

| 구분 | Inbound Port | Outbound Port |
|------|-------------|---------------|
| 방향 | 외부 → 도메인 | 도메인 → 외부 |
| 역할 | 도메인이 제공하는 기능 정의 | 도메인이 필요로 하는 기능 정의 |
| 구현 위치 | 도메인 내부 (Service) | 인프라 외부 (Adapter) |
| 호출 주체 | Inbound Adapter (Controller) | 도메인 Service |
| 예시 | `PlaceOrderUseCase` | `OrderRepository`, `EventPublisher` |

핵심은 **두 포트 모두 도메인이 정의**한다는 것이다. 도메인이 "나는 이런 기능을 제공한다(Inbound)"와 "나는 이런 기능이 필요하다(Outbound)"를 선언하고, 외부 어댑터가 이를 연결한다.

---

## 6. 핵심 질문 답변

### Bounded Context 경계를 잘못 나누면 생기는 문제들

#### 6.1 경계가 너무 넓은 경우 (God Context)

하나의 Context에 너무 많은 도메인 개념이 포함된다.

```
┌─────────────────────────────────────────┐
│           거대한 단일 Context             │
│                                         │
│  주문 + 결제 + 배송 + 재고 + 회원 + 정산  │
│                                         │
│  문제:                                   │
│  - 모델이 비대해져 이해/수정 어려움         │
│  - 하나의 변경이 전체에 영향 (Big Ball of Mud) │
│  - 팀 간 코드 충돌 빈번                   │
│  - 독립 배포 불가능                       │
└─────────────────────────────────────────┘
```

#### 6.2 경계가 너무 좁은 경우 (Nano Context)

지나치게 세분화하여 불필요한 복잡성이 발생한다.

```
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│주문  │ │주문  │ │주문  │ │주문  │ │주문  │
│생성  │→│검증  │→│가격  │→│상태  │→│이력  │
│      │ │      │ │계산  │ │관리  │ │관리  │
└──────┘ └──────┘ └──────┘ └──────┘ └──────┘

문제:
- 하나의 비즈니스 로직이 여러 Context에 분산
- Context 간 과도한 통신 → 성능 저하
- 트랜잭션 관리 복잡 (분산 트랜잭션 필요)
- 데이터 정합성 유지 어려움
```

#### 6.3 도메인 개념이 잘못된 Context에 배치된 경우

```
예: "할인 정책"을 주문 Context에 넣은 경우

주문 Context:
  - Order, OrderLine, DiscountPolicy, Coupon, PromotionRule...

문제:
  - 마케팅팀이 할인 정책 변경 시 주문 서비스 재배포 필요
  - 주문 모델이 할인 로직으로 오염
  - 할인 관련 테스트가 주문 테스트와 결합

올바른 분리:
  주문 Context: Order, OrderLine, DiscountAmount(VO)
  프로모션 Context: DiscountPolicy, Coupon, PromotionRule
  → 주문은 계산된 할인 금액만 받아서 사용
```

#### 6.4 종합: 잘못된 경계가 미치는 영향

| 문제 영역 | 구체적 증상 |
|-----------|-----------|
| 개발 생산성 | 하나의 기능 변경에 여러 팀/서비스 수정 필요 |
| 데이터 정합성 | 동일 개념의 중복 모델로 데이터 불일치 |
| 성능 | 불필요한 서비스 간 호출 증가, 네트워크 지연 |
| 배포 | 독립 배포 불가, 배포 의존성 체인 발생 |
| 조직 | Conway's Law 위반 - 팀 구조와 시스템 구조 불일치 |
| 유지보수 | 변경 영향 범위 예측 불가, 회귀 버그 빈번 |

> **핵심 원칙**: Bounded Context는 **비즈니스 능력(Business Capability)** 단위로 나누되, 하나의 팀이 소유할 수 있는 크기여야 한다. 기술적 기준이 아닌 도메인 전문가의 언어 경계를 따라야 한다.
