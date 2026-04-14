# Day 60 - 설계 원칙: 디자인 패턴 + 함수형 대안 비교

> 71일 CS 커리큘럼 - Day 60 | 디자인 패턴의 OOP 구현과 함수형 프로그래밍 대안을 비교 분석한다.

---

## 1. 핵심 질문

> **Strategy 패턴을 함수형으로 대체하면 어떻게 되는가?**

OOP에서 Strategy 패턴은 알고리즘 군을 인터페이스 뒤에 캡슐화하고, 런타임에 교체 가능하게 만든다. 함수형 프로그래밍에서는 **함수 자체가 일급 객체**이므로, 인터페이스와 구현 클래스 없이 **고차 함수와 람다**만으로 동일한 유연성을 달성할 수 있다. 이 질문에 대한 상세 답변은 섹션 6에서 다룬다.

---

## 2. 개념 설명

### 2.1 생성 패턴 (Creational Patterns)

#### Factory Method
- **목적**: 객체 생성 로직을 서브클래스에 위임
- **OOP 핵심**: 상위 클래스가 인터페이스를 정의하고, 하위 클래스가 구체 타입을 결정
- **함수형 대안**: 팩토리 함수(클로저)가 생성 로직을 캡슐화

#### Abstract Factory
- **목적**: 관련 객체 군을 일관되게 생성
- **OOP 핵심**: 팩토리 인터페이스 + 구체 팩토리 클래스 계층
- **함수형 대안**: 팩토리 함수들의 맵(Map) 또는 레코드로 관련 생성 함수를 묶음

#### Builder
- **목적**: 복잡한 객체를 단계적으로 구성
- **OOP 핵심**: Builder 인터페이스 + Director가 빌드 순서 제어
- **함수형 대안**: 함수 체이닝 또는 파이프라인으로 불변 데이터를 단계적 변환

#### Singleton
- **목적**: 인스턴스를 하나만 보장
- **OOP 핵심**: private 생성자 + static 인스턴스
- **함수형 대안**: 모듈 스코프 상수 또는 클로저로 상태 캡슐화 (함수형에서는 가능한 한 회피)

### 2.2 구조 패턴 (Structural Patterns)

#### Adapter
- **목적**: 호환되지 않는 인터페이스를 연결
- **OOP 핵심**: 래퍼 클래스가 대상 인터페이스를 구현
- **함수형 대안**: 어댑터 함수가 입출력을 변환

#### Decorator
- **목적**: 객체에 동적으로 책임을 추가
- **OOP 핵심**: 동일 인터페이스를 구현하는 래퍼 체인
- **함수형 대안**: **함수 합성(Function Composition)** — 함수를 감싸서 기능을 추가

#### Proxy
- **목적**: 객체 접근을 제어 (지연 로딩, 캐싱, 접근 제어)
- **OOP 핵심**: 실제 객체와 동일한 인터페이스를 구현하는 대리 객체
- **함수형 대안**: 고차 함수로 원본 함수를 감싸 캐싱/로깅 등 부가 기능 삽입

#### Facade
- **목적**: 복잡한 서브시스템에 단순한 인터페이스 제공
- **OOP 핵심**: 서브시스템 클래스들을 조합하는 단일 클래스
- **함수형 대안**: 여러 함수를 조합하여 하나의 공개 함수로 노출

### 2.3 행동 패턴 (Behavioral Patterns)

#### Strategy
- **목적**: 알고리즘을 캡슐화하고 교체 가능하게 함
- **OOP 핵심**: Strategy 인터페이스 + 구체 전략 클래스 + Context
- **함수형 대안**: **고차 함수** — 전략을 함수 파라미터로 전달

#### Observer
- **목적**: 상태 변화를 구독자에게 자동 통지
- **OOP 핵심**: Subject가 Observer 리스트를 관리하고 notify 호출
- **함수형 대안**: 콜백 함수 리스트 관리 또는 리액티브 스트림(RxJS 등)

#### Template Method
- **목적**: 알고리즘 골격을 정의하고 일부 단계를 서브클래스에 위임
- **OOP 핵심**: 추상 클래스의 템플릿 메서드 + 추상 단계 메서드
- **함수형 대안**: 고차 함수가 알고리즘 골격을 정의하고, 단계 함수를 파라미터로 받음

#### Command
- **목적**: 요청을 객체로 캡슐화 (실행 취소, 큐잉, 로깅)
- **OOP 핵심**: Command 인터페이스 + 구체 커맨드 클래스 + Invoker
- **함수형 대안**: **클로저** — 실행할 동작과 상태를 클로저에 캡처

### 2.4 함수형 대안 핵심 기법

#### 고차 함수로 Strategy 대체
전략 인터페이스와 구현 클래스 대신, 함수를 직접 파라미터로 전달한다. 인터페이스 정의, 클래스 선언, 의존성 주입 설정이 모두 불필요해진다.

#### 클로저로 Command 대체
Command 객체가 캡슐화하는 "실행 컨텍스트 + 동작"을 클로저가 자연스럽게 캡처한다. execute() 메서드 대신 클로저를 호출하면 된다.

#### 함수 합성으로 Decorator 대체
데코레이터 체인 대신 함수를 합성(compose)하여 기능을 겹겹이 추가한다. 각 데코레이터 함수는 원본 함수를 받아 확장된 함수를 반환한다.

### 2.5 함수형 사고의 핵심 원칙

| 원칙 | 설명 | 패턴과의 관계 |
|------|------|---------------|
| **불변성 (Immutability)** | 데이터를 변경하지 않고 새로운 데이터를 생성 | Builder → 파이프라인 변환 |
| **순수 함수 (Pure Function)** | 동일 입력 → 동일 출력, 부수 효과 없음 | Strategy → 순수 전략 함수 |
| **부수 효과 격리** | IO, 상태 변경 등을 프로그램 경계로 밀어냄 | Observer → 리액티브 스트림 |
| **일급 함수** | 함수를 값처럼 전달, 반환, 저장 | 대부분의 행동 패턴 대체 |
| **함수 합성** | 작은 함수를 조합하여 복잡한 동작 구성 | Decorator → compose 체인 |

### 2.6 OOP vs FP 패턴 비교표

| GoF 패턴 | OOP 구현 | 함수형 대안 | 코드량 변화 | 비고 |
|----------|----------|-------------|-------------|------|
| Factory Method | 인터페이스 + 서브클래스 | 팩토리 함수 | ↓ 감소 | 클로저로 상태 캡슐화 |
| Abstract Factory | 팩토리 인터페이스 계층 | 함수 맵/레코드 | ↓↓ 감소 | 타입 안전성 주의 |
| Builder | Builder 클래스 + Director | 파이프라인/체이닝 | ↓ 감소 | 불변 데이터 활용 |
| Singleton | static 인스턴스 | 모듈 상수 | ↓ 감소 | FP에서는 안티패턴 |
| Adapter | 래퍼 클래스 | 변환 함수 | ↓↓ 감소 | 가장 단순한 대체 |
| Decorator | 래퍼 체인 | 함수 합성 | ↓↓ 감소 | compose/pipe 활용 |
| Proxy | 프록시 클래스 | 고차 함수 래퍼 | ↓ 감소 | 메모이제이션 등 |
| Facade | 퍼사드 클래스 | 조합 함수 | → 유사 | 본질적으로 동일 |
| Strategy | 인터페이스 + 구현 클래스 | 고차 함수 | ↓↓↓ 감소 | 가장 극적인 차이 |
| Observer | Subject + Observer 리스트 | 콜백/리액티브 스트림 | → 유사 | RxJS 등 라이브러리 |
| Template Method | 추상 클래스 + 오버라이드 | 고차 함수 + 단계 함수 | ↓ 감소 | 상속 제거 |
| Command | Command 인터페이스 + 클래스 | 클로저 | ↓↓ 감소 | undo는 별도 설계 필요 |

---

## 3. 예시: OOP 구현 vs 함수형 구현 비교

### 3.1 Strategy 패턴

**OOP (Java)**
```java
interface PaymentStrategy {
    void pay(int amount);
}

class CreditCardPayment implements PaymentStrategy {
    public void pay(int amount) { System.out.println("카드 결제: " + amount); }
}

class PayPalPayment implements PaymentStrategy {
    public void pay(int amount) { System.out.println("페이팔 결제: " + amount); }
}

class ShoppingCart {
    private PaymentStrategy strategy;
    ShoppingCart(PaymentStrategy strategy) { this.strategy = strategy; }
    void checkout(int amount) { strategy.pay(amount); }
}

// 사용
new ShoppingCart(new CreditCardPayment()).checkout(100);
```

**함수형 (Python)**
```python
def checkout(pay_fn, amount):
    pay_fn(amount)

checkout(lambda amt: print(f"카드 결제: {amt}"), 100)
checkout(lambda amt: print(f"페이팔 결제: {amt}"), 100)
```

> 인터페이스, 구현 클래스, Context 클래스가 모두 사라지고 **함수 하나**로 대체된다.

### 3.2 Decorator 패턴

**OOP (Java)**
```java
interface Logger {
    void log(String msg);
}

class BasicLogger implements Logger {
    public void log(String msg) { System.out.println(msg); }
}

class TimestampLogger implements Logger {
    private Logger inner;
    TimestampLogger(Logger inner) { this.inner = inner; }
    public void log(String msg) { inner.log("[" + System.currentTimeMillis() + "] " + msg); }
}

class UpperCaseLogger implements Logger {
    private Logger inner;
    UpperCaseLogger(Logger inner) { this.inner = inner; }
    public void log(String msg) { inner.log(msg.toUpperCase()); }
}

// 사용: 데코레이터 체이닝
Logger logger = new TimestampLogger(new UpperCaseLogger(new BasicLogger()));
logger.log("hello");
```

**함수형 (Python)**
```python
def with_timestamp(fn):
    def wrapper(msg):
        from time import time
        fn(f"[{time():.0f}] {msg}")
    return wrapper

def with_uppercase(fn):
    def wrapper(msg):
        fn(msg.upper())
    return wrapper

log = with_timestamp(with_uppercase(print))
log("hello")  # [1700000000] HELLO
```

> 래퍼 클래스 계층 대신 **함수 합성**으로 동일한 데코레이터 체이닝을 구현한다.

### 3.3 Command 패턴

**OOP (Java)**
```java
interface Command {
    void execute();
    void undo();
}

class LightOnCommand implements Command {
    private Light light;
    LightOnCommand(Light light) { this.light = light; }
    public void execute() { light.on(); }
    public void undo() { light.off(); }
}

class RemoteControl {
    private List<Command> history = new ArrayList<>();
    void submit(Command cmd) { cmd.execute(); history.add(cmd); }
    void undoLast() { history.removeLast().undo(); }
}
```

**함수형 (TypeScript)**
```typescript
type Command = { execute: () => void; undo: () => void };

const lightCommand = (light: { on: () => void; off: () => void }): Command => ({
  execute: () => light.on(),
  undo: () => light.off(),
});

const remoteControl = () => {
  const history: Command[] = [];
  return {
    submit: (cmd: Command) => { cmd.execute(); history.push(cmd); },
    undoLast: () => history.pop()?.undo(),
  };
};
```

> 클로저가 Command 객체의 상태 캡슐화를 자연스럽게 대체한다. undo가 필요하면 execute/undo 쌍을 클로저로 묶는다.

### 3.4 Observer 패턴

**OOP (Java)**
```java
interface Observer {
    void update(String event);
}

class EventBus {
    private Map<String, List<Observer>> listeners = new HashMap<>();
    void subscribe(String event, Observer o) {
        listeners.computeIfAbsent(event, k -> new ArrayList<>()).add(o);
    }
    void publish(String event) {
        listeners.getOrDefault(event, List.of()).forEach(o -> o.update(event));
    }
}
```

**함수형 (TypeScript)**
```typescript
const createEventBus = () => {
  const listeners: Record<string, Array<(e: string) => void>> = {};
  return {
    subscribe: (event: string, fn: (e: string) => void) => {
      (listeners[event] ??= []).push(fn);
    },
    publish: (event: string) => {
      listeners[event]?.forEach(fn => fn(event));
    },
  };
};

const bus = createEventBus();
bus.subscribe("click", e => console.log(`클릭 발생: ${e}`));
bus.publish("click");
```

### 3.5 Template Method 패턴

**OOP (Java)**
```java
abstract class DataProcessor {
    final void process() { read(); transform(); save(); }
    abstract void read();
    abstract void transform();
    abstract void save();
}

class CsvProcessor extends DataProcessor {
    void read() { System.out.println("CSV 읽기"); }
    void transform() { System.out.println("CSV 변환"); }
    void save() { System.out.println("CSV 저장"); }
}
```

**함수형 (Python)**
```python
def process(read, transform, save):
    read()
    transform()
    save()

process(
    read=lambda: print("CSV 읽기"),
    transform=lambda: print("CSV 변환"),
    save=lambda: print("CSV 저장"),
)
```

> 추상 클래스와 상속 없이, 고차 함수가 알고리즘 골격을 정의하고 단계 함수를 주입받는다.

### 3.6 Factory Method 패턴

**OOP (Java)**
```java
interface Notification { void send(String msg); }
class EmailNotification implements Notification {
    public void send(String msg) { System.out.println("이메일: " + msg); }
}
class SmsNotification implements Notification {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}

class NotificationFactory {
    static Notification create(String type) {
        return switch (type) {
            case "email" -> new EmailNotification();
            case "sms" -> new SmsNotification();
            default -> throw new IllegalArgumentException();
        };
    }
}
```

**함수형 (Python)**
```python
factories = {
    "email": lambda msg: print(f"이메일: {msg}"),
    "sms": lambda msg: print(f"SMS: {msg}"),
}

def notify(type_, msg):
    factories[type_](msg)

notify("email", "안녕하세요")
```

> 인터페이스 + 구현 클래스 + 팩토리 클래스가 **딕셔너리 하나**로 대체된다.

---

## 4. CS 활용

### 4.1 Spring Framework — 패턴의 집약체

| 패턴 | Spring 적용 사례 |
|------|-----------------|
| Factory | `BeanFactory`, `ApplicationContext`가 빈 생성을 관리 |
| Singleton | 스프링 빈의 기본 스코프가 싱글톤 |
| Proxy | AOP(관점 지향 프로그래밍) — `@Transactional`, `@Cacheable` 등이 프록시로 동작 |
| Template Method | `JdbcTemplate`, `RestTemplate` — 골격은 고정, 콜백으로 커스터마이징 |
| Observer | `ApplicationEvent` + `@EventListener`로 이벤트 기반 아키텍처 |
| Strategy | `HandlerMapping`, `ViewResolver` — 인터페이스 기반 전략 교체 |

```java
// Spring의 Template Method + 함수형 콜백 조합
jdbcTemplate.query("SELECT * FROM users", (rs, rowNum) ->
    new User(rs.getString("name"), rs.getInt("age"))
);
```

### 4.2 React — Observer + HOC + 함수형 패러다임

- **Observer**: `useState`, `useEffect`가 상태 변화를 감지하고 리렌더링 트리거
- **HOC (Higher-Order Component)**: Decorator 패턴의 함수형 구현

```tsx
// HOC — Decorator 패턴의 함수형 버전
function withAuth<P>(Component: React.FC<P>): React.FC<P> {
  return (props) => {
    const isAuth = useAuth();
    return isAuth ? <Component {...props} /> : <Login />;
  };
}

// Custom Hook — Strategy 패턴의 함수형 버전
function useSort(data: number[], strategy: (a: number, b: number) => number) {
  return useMemo(() => [...data].sort(strategy), [data, strategy]);
}
```

### 4.3 리액티브 프로그래밍 — Observer의 진화

리액티브 프로그래밍(RxJS, Reactor, Kotlin Flow)은 Observer 패턴을 **스트림 기반**으로 확장한다.

```typescript
// RxJS — Observer 패턴 + 함수형 합성
import { fromEvent } from 'rxjs';
import { debounceTime, map, filter } from 'rxjs/operators';

fromEvent(input, 'input').pipe(
  debounceTime(300),                          // Proxy: 호출 제어
  map((e: Event) => (e.target as HTMLInputElement).value),  // Adapter: 변환
  filter(val => val.length > 2),              // Strategy: 필터 전략
).subscribe(val => search(val));              // Observer: 구독
```

> 리액티브 파이프라인 하나에 Observer, Proxy, Adapter, Strategy가 함수형으로 녹아있다.

---

## 5. 면접 질문 & 답변

### Q1. Strategy 패턴과 고차 함수의 차이점은 무엇인가요?

**A:** 본질적으로 같은 문제를 해결합니다. Strategy 패턴은 OOP에서 인터페이스와 클래스 계층으로 알고리즘을 캡슐화하고, 고차 함수는 함수를 직접 파라미터로 전달하여 동일한 유연성을 달성합니다.

차이점:
- **구조**: Strategy는 인터페이스 + N개 클래스가 필요하지만, 고차 함수는 함수 시그니처만 맞으면 됩니다
- **상태**: Strategy 객체는 내부 상태를 가질 수 있고, 함수형에서는 클로저로 상태를 캡처합니다
- **타입 안전성**: Java 같은 정적 타입 언어에서 Strategy 인터페이스는 명시적 계약을 제공하지만, 함수 타입은 시그니처만으로 계약을 표현합니다
- **적합한 상황**: 전략이 복잡한 상태와 여러 메서드를 가지면 OOP가 유리하고, 단일 동작이면 함수형이 간결합니다

### Q2. Decorator 패턴을 함수 합성으로 대체할 때의 장단점은?

**A:**

**장점:**
- 보일러플레이트 코드가 대폭 감소합니다 (인터페이스, 래퍼 클래스 불필요)
- 합성 순서를 `compose`/`pipe`로 선언적으로 표현할 수 있습니다
- 테스트가 용이합니다 — 각 데코레이터 함수를 독립적으로 테스트 가능합니다

**단점:**
- 데코레이터가 복잡한 상태를 관리해야 하면 클로저가 복잡해집니다
- 디버깅 시 함수 합성 체인의 중간 상태를 추적하기 어려울 수 있습니다
- OOP에 익숙한 팀에서는 가독성이 떨어질 수 있습니다

### Q3. 함수형 프로그래밍에서 Singleton 패턴은 어떻게 처리하나요?

**A:** 함수형 프로그래밍에서 Singleton은 대부분 **안티패턴**으로 간주됩니다. 전역 가변 상태는 순수 함수 원칙에 위배되기 때문입니다.

대안:
- **모듈 스코프 상수**: 모듈이 한 번만 평가되는 특성을 활용하여 상수를 모듈 레벨에 선언합니다
- **의존성 주입**: 필요한 인스턴스를 함수 파라미터로 전달합니다
- **Reader Monad**: Haskell 등에서 환경(설정값 등)을 암묵적으로 전달하는 패턴입니다
- 정말 필요하다면 클로저로 캡슐화하되, 가변 상태를 최소화합니다

---

## 6. 핵심 질문 답변

### Strategy 패턴의 OOP vs 함수형 구현 상세 비교

Strategy 패턴을 함수형으로 대체하면, **인터페이스 정의 → 구현 클래스 작성 → Context에 주입**이라는 3단계가 **함수를 파라미터로 전달**하는 1단계로 축소된다.

#### OOP 방식의 구조

```
[Strategy Interface] ←── [ConcreteStrategyA]
                     ←── [ConcreteStrategyB]
        ↑
    [Context] ── uses ── strategy.execute()
```

- 새 전략 추가 시: 새 클래스 파일 생성 필요
- 장점: 명시적 계약, IDE 자동완성, 복잡한 전략에 적합
- 단점: 보일러플레이트, 클래스 폭발

#### 함수형 방식의 구조

```
[고차 함수(context)] ── 파라미터 ── [전략 함수 A]
                                    [전략 함수 B]
                                    [인라인 람다]
```

- 새 전략 추가 시: 함수 하나 작성 또는 인라인 람다
- 장점: 극도로 간결, 즉석 전략 생성 가능, 합성 용이
- 단점: 복잡한 상태 관리 시 클로저가 난해해질 수 있음

#### 핵심 통찰

```python
# OOP: 5개 파일, ~50줄
# 함수형: 1개 파일, ~10줄 — 동일한 유연성

# 함수형에서 전략의 합성까지 가능
def combined_strategy(amount):
    discount = apply_discount(amount)
    return apply_tax(discount)

checkout(combined_strategy, 100)
```

**결론**: 단일 메서드 인터페이스(SAM)로 표현 가능한 전략은 함수형이 압도적으로 간결하다. 여러 메서드와 내부 상태를 가진 복잡한 전략은 OOP 클래스가 여전히 유리하다. 현대 언어(Java 8+, Kotlin, TypeScript)는 두 패러다임을 혼합하여 상황에 맞게 선택할 수 있다.

---

> **Day 60 핵심 정리**: 디자인 패턴은 OOP의 한계를 보완하기 위해 탄생했다. 함수형 프로그래밍에서는 일급 함수, 클로저, 함수 합성이 많은 패턴을 자연스럽게 대체한다. 그러나 "패턴이 불필요하다"가 아니라, **문제 해결의 도구가 다양해졌다**는 것이 핵심이다. 상황에 맞는 패러다임을 선택하는 것이 진정한 설계 능력이다.
