# Day 59 - 설계 원칙: SOLID (예시 중심으로 깊게)

> 71일 CS 커리큘럼 — Day 59

---

## 1. 핵심 질문

> **OCP(개방-폐쇄 원칙)를 지키면서 기능을 추가하는 구체적 방법은?**

이 질문에 대한 답은 문서 마지막 섹션(6장)에서 전략 패턴, 템플릿 메서드 패턴, 데코레이터 패턴 세 가지로 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 SRP — 단일 책임 원칙 (Single Responsibility Principle)

**정의:** 클래스는 변경의 이유가 오직 하나여야 한다. 즉, 하나의 책임(하나의 액터)만 가져야 한다.

**위반 예시:**

```java
class Employee {
    void calculatePay()  { /* 회계팀 로직 */ }
    void generateReport() { /* 경영진 로직 */ }
    void saveToDB()       { /* DBA 로직 */ }
}
```

회계팀, 경영진, DBA — 세 액터가 하나의 클래스를 변경할 이유를 갖는다.

**개선 예시:**

```java
class PayCalculator    { void calculate(Employee e) { /* 급여 계산 */ } }
class ReportGenerator  { void generate(Employee e)  { /* 보고서 생성 */ } }
class EmployeeRepository { void save(Employee e)    { /* DB 저장 */ } }
```

각 클래스가 하나의 액터에 대해서만 책임진다. 한 액터의 요구사항 변경이 다른 액터에 영향을 주지 않는다.

---

### 2.2 OCP — 개방-폐쇄 원칙 (Open-Closed Principle)

**정의:** 소프트웨어 엔티티는 확장에는 열려 있고, 수정에는 닫혀 있어야 한다.

**위반 예시:**

```java
class DiscountService {
    double calculate(Order order) {
        if (order.type == "VIP")      return order.total * 0.2;
        else if (order.type == "GOLD") return order.total * 0.1;
        // 새 등급 추가 시 이 코드를 수정해야 함
    }
}
```

**개선 예시 — 다형성(전략 패턴):**

```java
interface DiscountPolicy {
    double discount(Order order);
}

class VipDiscount  implements DiscountPolicy {
    public double discount(Order order) { return order.total * 0.2; }
}
class GoldDiscount implements DiscountPolicy {
    public double discount(Order order) { return order.total * 0.1; }
}

class DiscountService {
    private final DiscountPolicy policy;
    DiscountService(DiscountPolicy policy) { this.policy = policy; }
    double calculate(Order order) { return policy.discount(order); }
}
```

새 등급(예: SILVER)을 추가할 때 `DiscountService`를 수정하지 않고 `SilverDiscount` 클래스만 추가하면 된다.

---

### 2.3 LSP — 리스코프 치환 원칙 (Liskov Substitution Principle)

**정의:** 상위 타입 객체를 하위 타입 객체로 치환해도 프로그램의 정확성이 깨지지 않아야 한다.

**정사각형/직사각형 문제:**

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w)  { this.width = w; }
    void setHeight(int h) { this.height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    void setWidth(int w)  { this.width = w; this.height = w; }
    void setHeight(int h) { this.width = h; this.height = h; }
}
```

```java
void test(Rectangle r) {
    r.setWidth(5);
    r.setHeight(4);
    assert r.area() == 20; // Square이면 16이 되어 실패!
}
```

`Square`가 `Rectangle`의 계약(width와 height를 독립적으로 설정 가능)을 위반한다.

**계약에 의한 설계(Design by Contract)로 개선:**

```java
interface Shape {
    int area();
}

class Rectangle implements Shape {
    private final int width, height;
    Rectangle(int w, int h) { this.width = w; this.height = h; }
    public int area() { return width * height; }
}

class Square implements Shape {
    private final int side;
    Square(int s) { this.side = s; }
    public int area() { return side * side; }
}
```

상속 대신 공통 인터페이스를 사용하고, 불변 객체로 만들어 계약 위반 가능성을 제거한다.

---

### 2.4 ISP — 인터페이스 분리 원칙 (Interface Segregation Principle)

**정의:** 클라이언트는 자신이 사용하지 않는 메서드에 의존하지 않아야 한다.

**뚱뚱한 인터페이스 문제:**

```java
interface Worker {
    void work();
    void eat();
    void sleep();
}

class Robot implements Worker {
    public void work()  { /* 작업 */ }
    public void eat()   { /* 로봇은 먹지 않음 — 불필요한 구현 강제 */ }
    public void sleep() { /* 로봇은 자지 않음 — 불필요한 구현 강제 */ }
}
```

**분리 예시:**

```java
interface Workable  { void work(); }
interface Eatable   { void eat(); }
interface Sleepable { void sleep(); }

class Human implements Workable, Eatable, Sleepable {
    public void work()  { /* 작업 */ }
    public void eat()   { /* 식사 */ }
    public void sleep() { /* 수면 */ }
}

class Robot implements Workable {
    public void work() { /* 작업 */ }
}
```

`Robot`은 필요한 `Workable`만 구현한다. 인터페이스 변경의 영향 범위가 최소화된다.

---

### 2.5 DIP — 의존성 역전 원칙 (Dependency Inversion Principle)

**정의:** 고수준 모듈은 저수준 모듈에 의존하지 않아야 한다. 둘 다 추상(인터페이스)에 의존해야 한다.

**위반 예시:**

```java
class OrderService {
    private MySQLRepository repo = new MySQLRepository(); // 구체 클래스에 직접 의존
    void createOrder(Order o) { repo.save(o); }
}
```

DB를 PostgreSQL로 바꾸면 `OrderService` 코드를 수정해야 한다.

**개선 — 의존성 주입:**

```java
interface OrderRepository {
    void save(Order o);
}

class MySQLRepository implements OrderRepository {
    public void save(Order o) { /* MySQL 저장 */ }
}

class OrderService {
    private final OrderRepository repo;
    OrderService(OrderRepository repo) { this.repo = repo; } // 추상에 의존
    void createOrder(Order o) { repo.save(o); }
}
```

`OrderService`는 `OrderRepository` 인터페이스에만 의존한다. 구현체 교체가 자유롭고 테스트 시 Mock 주입이 가능하다.

---

### 2.6 SOLID 간의 관계

```
SRP ──→ 클래스가 작아짐 ──→ ISP 자연스럽게 달성
 │
 └──→ 변경 이유 분리 ──→ OCP 달성 용이
                            │
                            └──→ 다형성 활용 ──→ LSP 준수 필수
                                                    │
DIP ──→ 추상에 의존 ──→ OCP 달성의 핵심 메커니즘 ←──┘
```

| 관계 | 설명 |
|------|------|
| SRP → OCP | 책임이 분리되어야 확장 포인트가 명확해진다 |
| OCP → LSP | 다형성으로 확장하려면 하위 타입이 상위 타입 계약을 지켜야 한다 |
| ISP → SRP | 인터페이스를 분리하면 구현 클래스의 책임도 줄어든다 |
| DIP → OCP | 추상에 의존해야 구현체 교체(확장)가 가능하다 |
| LSP → DIP | 치환 가능성이 보장되어야 추상 의존이 의미를 갖는다 |

SOLID는 개별 원칙이 아니라 서로 강화하는 하나의 설계 철학이다.

---

## 3. 예시: 위반 코드 → 개선 코드 (실제 시나리오)

### 시나리오: 알림 시스템

**SOLID 위반 — 모든 원칙을 동시에 어기는 코드:**

```java
class NotificationService {
    void send(String type, String message, String to) {
        if (type.equals("email")) {
            // SMTP 직접 연결, 메일 전송 (DIP 위반: 구체 구현에 의존)
            SmtpClient smtp = new SmtpClient();
            smtp.send(to, message);
        } else if (type.equals("sms")) {
            // SMS API 직접 호출 (OCP 위반: 새 채널 추가 시 수정 필요)
            SmsApi api = new SmsApi();
            api.send(to, message);
        }
        // 전송 후 로그 기록 (SRP 위반: 전송 + 로깅 두 책임)
        Logger.log("Sent " + type + " to " + to);
    }
}
```

**SOLID 준수 — 개선 코드:**

```java
// ISP: 알림 전송이라는 단일 역할의 인터페이스
interface NotificationSender {
    void send(String to, String message);
}

// OCP + LSP: 각 채널이 인터페이스 계약을 준수하며 독립 확장
class EmailSender implements NotificationSender {
    public void send(String to, String message) { /* SMTP 전송 */ }
}
class SmsSender implements NotificationSender {
    public void send(String to, String message) { /* SMS 전송 */ }
}

// SRP: 전송 책임만 담당 / DIP: 추상에 의존
class NotificationService {
    private final NotificationSender sender;
    NotificationService(NotificationSender sender) { this.sender = sender; }
    void send(String to, String message) { sender.send(to, message); }
}

// SRP: 로깅은 별도 데코레이터로 분리
class LoggingNotification implements NotificationSender {
    private final NotificationSender delegate;
    LoggingNotification(NotificationSender delegate) { this.delegate = delegate; }
    public void send(String to, String message) {
        delegate.send(to, message);
        Logger.log("Sent to " + to);
    }
}
```

```java
// 사용
NotificationSender sender = new LoggingNotification(new EmailSender());
NotificationService service = new NotificationService(sender);
service.send("user@example.com", "Hello");
```

새 채널(Push, Slack 등) 추가 시 `NotificationSender` 구현체만 만들면 된다.

---

## 4. CS 활용

### 4.1 프레임워크 설계 — Spring DI

Spring은 DIP를 프레임워크 수준에서 구현한다.

```java
@Service
class OrderService {
    private final OrderRepository repo; // 인터페이스에 의존

    @Autowired
    OrderService(OrderRepository repo) { this.repo = repo; }
}

@Repository
class JpaOrderRepository implements OrderRepository {
    public void save(Order o) { /* JPA 저장 */ }
}
```

- IoC 컨테이너가 의존성 그래프를 관리 → DIP 자동 달성
- `@Profile`로 환경별 구현체 교체 → OCP 달성
- 각 `@Service`, `@Repository`가 단일 책임 → SRP 달성

### 4.2 마이크로서비스 경계 설계

| SOLID 원칙 | 마이크로서비스 적용 |
|------------|-------------------|
| SRP | 서비스 하나가 하나의 비즈니스 도메인만 담당 (주문 서비스, 결제 서비스) |
| OCP | 새 기능은 새 서비스로 추가, 기존 서비스 수정 최소화 |
| LSP | 서비스 API 버전 관리 — v2가 v1의 계약을 깨지 않아야 함 |
| ISP | API Gateway에서 클라이언트별 맞춤 API 제공 (BFF 패턴) |
| DIP | 서비스 간 통신은 메시지 큐/이벤트 등 추상 계층을 통해 수행 |

---

## 5. 면접 질문 & 답변

### Q1. SOLID 원칙 중 가장 중요한 것은 무엇이고 왜인가?

**A:** 하나만 고르기 어렵지만, OCP가 가장 실용적 가치가 크다. 소프트웨어의 본질은 변경이며, OCP를 지키면 변경 비용이 최소화된다. 다만 OCP를 달성하려면 DIP(추상 의존)와 LSP(치환 가능성)가 전제되어야 하므로, 실질적으로는 세 원칙이 함께 작동한다. SRP는 OCP를 적용할 수 있는 구조를 만들어주는 기반이고, ISP는 인터페이스 수준에서 SRP를 보완한다.

### Q2. LSP 위반을 실무에서 어떻게 감지하는가?

**A:** 세 가지 신호가 있다.
1. 하위 클래스에서 `instanceof` 검사가 필요한 경우 — 타입별 분기가 생기면 치환이 안 되는 것이다.
2. 상위 클래스 메서드를 오버라이드하면서 예외를 던지거나 빈 구현을 하는 경우 — 계약 위반이다.
3. 하위 클래스가 상위 클래스의 사전/사후 조건을 강화하거나 약화하는 경우 — 사전 조건은 같거나 약해야 하고, 사후 조건은 같거나 강해야 한다.

### Q3. DIP와 DI(의존성 주입)의 차이는?

**A:** DIP는 설계 원칙이고, DI는 그 원칙을 구현하는 기법이다.
- **DIP:** "고수준 모듈이 저수준 모듈에 의존하지 말고, 둘 다 추상에 의존하라"는 방향성.
- **DI:** 객체가 자신의 의존성을 직접 생성하지 않고 외부에서 주입받는 구체적 메커니즘. 생성자 주입, 세터 주입, 인터페이스 주입 등이 있다.

DI 없이도 DIP를 지킬 수 있고(팩토리 패턴 등), DI를 쓰더라도 구체 클래스를 주입하면 DIP 위반이다.

---

## 6. 핵심 질문 답변: OCP를 지키면서 기능을 추가하는 3가지 방법

### 방법 1: 전략 패턴 (Strategy Pattern)

행위를 인터페이스로 추출하고, 구현체를 교체하여 기능을 확장한다.

```java
// 결제 수단 추가 시나리오
interface PaymentStrategy {
    void pay(int amount);
}

class CardPayment implements PaymentStrategy {
    public void pay(int amount) { /* 카드 결제 */ }
}
class CryptoPayment implements PaymentStrategy {
    public void pay(int amount) { /* 암호화폐 결제 — 새로 추가 */ }
}

class Checkout {
    private final PaymentStrategy strategy;
    Checkout(PaymentStrategy s) { this.strategy = s; }
    void process(int amount) { strategy.pay(amount); }
}
```

- `Checkout`은 수정하지 않는다 (Closed).
- 새 결제 수단은 `PaymentStrategy` 구현체 추가로 해결 (Open).
- **적합한 경우:** 런타임에 알고리즘/행위를 교체해야 할 때.

### 방법 2: 템플릿 메서드 패턴 (Template Method Pattern)

알고리즘의 골격은 상위 클래스에 고정하고, 변하는 단계만 하위 클래스에서 오버라이드한다.

```java
abstract class DataExporter {
    // 템플릿 메서드 — 골격 고정
    final void export() {
        Data data = fetchData();
        byte[] formatted = format(data);
        write(formatted);
    }
    abstract Data fetchData();
    abstract byte[] format(Data data); // 확장 포인트
    abstract void write(byte[] data);
}

class CsvExporter extends DataExporter {
    Data fetchData()          { return db.query(); }
    byte[] format(Data data)  { return toCsv(data); }
    void write(byte[] data)   { saveToFile(data); }
}

class JsonExporter extends DataExporter { // 새로 추가
    Data fetchData()          { return db.query(); }
    byte[] format(Data data)  { return toJson(data); }
    void write(byte[] data)   { uploadToS3(data); }
}
```

- `DataExporter`의 `export()` 흐름은 수정하지 않는다 (Closed).
- 새 포맷은 하위 클래스 추가로 해결 (Open).
- **적합한 경우:** 알고리즘 흐름은 동일하고 세부 단계만 다를 때.

### 방법 3: 데코레이터 패턴 (Decorator Pattern)

기존 객체를 감싸서 기능을 동적으로 추가한다. 원본 클래스를 수정하지 않는다.

```java
interface Logger {
    void log(String msg);
}

class ConsoleLogger implements Logger {
    public void log(String msg) { System.out.println(msg); }
}

// 타임스탬프 기능 추가 — ConsoleLogger 수정 없음
class TimestampLogger implements Logger {
    private final Logger delegate;
    TimestampLogger(Logger delegate) { this.delegate = delegate; }
    public void log(String msg) {
        delegate.log(Instant.now() + " " + msg);
    }
}

// 암호화 기능 추가 — 기존 코드 수정 없음
class EncryptedLogger implements Logger {
    private final Logger delegate;
    EncryptedLogger(Logger delegate) { this.delegate = delegate; }
    public void log(String msg) {
        delegate.log(encrypt(msg));
    }
}
```

```java
// 조합: 암호화 → 타임스탬프 → 콘솔 출력
Logger logger = new EncryptedLogger(new TimestampLogger(new ConsoleLogger()));
logger.log("Hello");
```

- 기존 `ConsoleLogger`는 수정하지 않는다 (Closed).
- 새 기능은 데코레이터 추가로 해결하며, 자유롭게 조합 가능 (Open).
- **적합한 경우:** 기존 객체에 부가 기능을 동적으로 조합해야 할 때.

### 세 패턴 비교

| 기준 | 전략 패턴 | 템플릿 메서드 | 데코레이터 |
|------|----------|-------------|-----------|
| 확장 방식 | 인터페이스 구현체 교체 | 하위 클래스 오버라이드 | 객체 래핑 |
| 결합도 | 낮음 (합성) | 높음 (상속) | 낮음 (합성) |
| 조합 가능성 | 단일 교체 | 단일 교체 | 다중 조합 가능 |
| 런타임 교체 | 가능 | 불가 | 가능 |

---

> **정리:** SOLID는 "변경에 강한 소프트웨어"를 만들기 위한 원칙이다. 각 원칙은 독립적이지 않으며, 함께 적용될 때 유연하고 유지보수 가능한 설계가 완성된다.
