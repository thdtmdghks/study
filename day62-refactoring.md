# Day 62 - 설계 원칙: 리팩토링, 코드 스멜

> 71일 CS 커리큘럼 - Day 62

---

## 1. 핵심 질문

> **리팩토링 시 기능 변경 없음을 어떻게 보장하는가?**

리팩토링의 본질은 "외부 동작은 그대로, 내부 구조만 개선"하는 것이다. 그러나 코드를 변경하는 이상 버그가 유입될 위험은 항상 존재한다. 이 질문은 리팩토링의 안전성을 확보하는 전략 전체를 관통하는 핵심 주제이며, 마지막 섹션에서 상세히 답변한다.

---

## 2. 개념 설명

### 2.1 리팩토링 정의

리팩토링(Refactoring)이란 **소프트웨어의 외부 동작(observable behavior)을 보존**하면서 **내부 구조를 개선**하는 체계적인 코드 변환 과정이다.

| 구분 | 설명 |
|------|------|
| **목적** | 가독성 향상, 유지보수성 증대, 확장 용이성 확보 |
| **전제 조건** | 기존 기능이 동일하게 동작해야 함 |
| **시점** | 새 기능 추가 전, 버그 수정 전, 코드 리뷰 후 |
| **핵심 원칙** | 한 번에 하나의 변환만 수행 (작은 단계) |

Martin Fowler의 정의:
> "리팩토링은 소프트웨어의 관찰 가능한 동작을 변경하지 않으면서 내부 구조를 변경하는 것이다."

**리팩토링이 아닌 것:**
- 기능 추가와 동시에 구조 변경 → 혼합 변경
- 전체 재작성(rewrite) → 리팩토링이 아니라 재구축
- 최적화(optimization) → 목적이 다름 (성능 vs 구조)

### 2.2 코드 스멜 (Code Smells)

코드 스멜이란 **코드에 더 깊은 문제가 있음을 암시하는 표면적 징후**이다. 버그는 아니지만 리팩토링이 필요하다는 신호이다.

#### (1) Long Method (긴 메서드)
- **증상:** 하나의 메서드가 너무 많은 일을 수행하며 수십~수백 줄에 달함
- **문제:** 이해하기 어렵고, 재사용 불가, 테스트 곤란
- **해결:** Extract Method

#### (2) Large Class (거대한 클래스)
- **증상:** 하나의 클래스가 너무 많은 인스턴스 변수와 메서드를 보유
- **문제:** 단일 책임 원칙(SRP) 위반, 변경 영향 범위 과대
- **해결:** Extract Class, Extract Subclass

#### (3) Feature Envy (기능 편애)
- **증상:** 메서드가 자신의 클래스보다 다른 클래스의 데이터를 더 많이 사용
- **문제:** 응집도 저하, 결합도 증가
- **해결:** Move Method

#### (4) Data Clumps (데이터 뭉치)
- **증상:** 동일한 매개변수 그룹이 여러 곳에서 반복적으로 등장
- **문제:** 중복, 의미 있는 개념이 코드에 드러나지 않음
- **해결:** Introduce Parameter Object, Extract Class

#### (5) Primitive Obsession (기본형 집착)
- **증상:** 도메인 개념을 `String`, `int` 등 기본형으로만 표현
- **문제:** 유효성 검증 분산, 의미 불명확
- **해결:** Replace Primitive with Object (Value Object 도입)

#### (6) Shotgun Surgery (산탄총 수술)
- **증상:** 하나의 변경이 여러 클래스에 걸쳐 수정을 요구
- **문제:** 변경 비용 증가, 누락 위험
- **해결:** Move Method, Inline Class로 관련 로직 집중

#### (7) Divergent Change (발산적 변경)
- **증상:** 하나의 클래스가 서로 다른 이유로 반복적으로 변경됨
- **문제:** SRP 위반, 변경 충돌
- **해결:** Extract Class로 변경 원인별 분리

### 2.3 리팩토링 기법

#### (1) Extract Method (메서드 추출)
코드 블록을 의미 있는 이름의 별도 메서드로 분리한다.

```python
# Before
def print_report(user):
    print("=== Report ===")
    print(f"Name: {user.name}")
    print(f"Email: {user.email}")
    total = sum(o.amount for o in user.orders)
    print(f"Total: {total}")

# After
def print_report(user):
    print_header()
    print_user_info(user)
    print_total(user.orders)

def print_header():
    print("=== Report ===")

def print_user_info(user):
    print(f"Name: {user.name}")
    print(f"Email: {user.email}")

def print_total(orders):
    print(f"Total: {sum(o.amount for o in orders)}")
```

#### (2) Move Method (메서드 이동)
메서드를 더 적절한 클래스로 이동시킨다.

```python
# Before: Order가 Customer의 할인율을 직접 계산
class Order:
    def discount(self):
        if self.customer.loyalty_years > 5:
            return self.amount * 0.1
        return 0

# After: 할인 로직을 Customer로 이동
class Customer:
    def discount_for(self, amount):
        return amount * 0.1 if self.loyalty_years > 5 else 0

class Order:
    def discount(self):
        return self.customer.discount_for(self.amount)
```

#### (3) Replace Conditional with Polymorphism (조건문을 다형성으로 대체)

```python
# Before
class Shape:
    def area(self):
        if self.type == "circle":
            return 3.14 * self.radius ** 2
        elif self.type == "rect":
            return self.width * self.height

# After
class Circle:
    def __init__(self, radius):
        self.radius = radius
    def area(self):
        return 3.14 * self.radius ** 2

class Rect:
    def __init__(self, w, h):
        self.width, self.height = w, h
    def area(self):
        return self.width * self.height
```

#### (4) Introduce Parameter Object (매개변수 객체 도입)

```python
# Before
def find_events(start_date, end_date, category):
    ...

def count_events(start_date, end_date, category):
    ...

# After
class EventFilter:
    def __init__(self, start, end, category):
        self.start, self.end, self.category = start, end, category

def find_events(f: EventFilter):
    ...

def count_events(f: EventFilter):
    ...
```

#### (5) Replace Temp with Query (임시 변수를 질의로 대체)

```python
# Before
def get_price(order):
    base = order.quantity * order.item_price
    discount = max(0, order.quantity - 100) * order.item_price * 0.05
    return base - discount

# After
class Order:
    def base_price(self):
        return self.quantity * self.item_price

    def discount(self):
        return max(0, self.quantity - 100) * self.item_price * 0.05

    def price(self):
        return self.base_price() - self.discount()
```

### 2.4 리팩토링 안전망

리팩토링 중 기능 파괴를 방지하기 위한 3대 안전망:

| 안전망 | 역할 | 실천 방법 |
|--------|------|-----------|
| **테스트** | 동작 보존 검증 | 리팩토링 전 충분한 테스트 작성, 매 단계 후 실행 |
| **작은 단계** | 변경 범위 최소화 | 한 번에 하나의 리팩토링만 적용, 컴파일·테스트 통과 확인 |
| **버전 관리** | 롤백 가능성 확보 | 각 리팩토링 단계를 개별 커밋, 문제 시 즉시 되돌리기 |

```bash
# 리팩토링 워크플로우 예시
git checkout -b refactor/extract-payment-logic
# 1단계: Extract Method 적용
python -m pytest tests/
git add -A && git commit -m "refactor: extract calculate_total method"
# 2단계: Move Method 적용
python -m pytest tests/
git add -A && git commit -m "refactor: move discount logic to Customer"
```

### 2.5 기술 부채 (Technical Debt)

**정의:** 빠른 개발을 위해 선택한 차선의 설계가 미래에 추가 비용을 발생시키는 현상. Ward Cunningham이 금융 부채에 비유하여 명명했다.

**기술 부채의 유형 (Martin Fowler의 사분면):**

|  | 신중한 (Prudent) | 무모한 (Reckless) |
|--|------------------|-------------------|
| **의도적** | "지금은 출시가 우선, 나중에 리팩토링" | "설계? 그런 거 할 시간 없어" |
| **비의도적** | "이제야 더 나은 방법을 알게 됐다" | "계층화가 뭐지?" |

**관리 방법:**
1. **가시화:** 기술 부채를 백로그에 명시적으로 등록
2. **정량화:** 수정에 필요한 시간 추정
3. **점진적 상환:** 스프린트마다 일정 비율(예: 20%)을 리팩토링에 할당
4. **예방:** 코드 리뷰, 정적 분석, 리팩토링 문화 정착

---

## 3. 예시: 코드 스멜별 위반 코드 → 리팩토링 코드

### 3.1 Long Method → Extract Method

```java
// Before: 하나의 메서드에 모든 로직
public void processOrder(Order order) {
    // 재고 확인
    if (inventory.get(order.itemId) < order.qty) {
        throw new RuntimeException("재고 부족");
    }
    // 가격 계산
    double price = order.qty * catalog.getPrice(order.itemId);
    if (order.qty > 100) price *= 0.9;
    // 결제
    paymentGateway.charge(order.customerId, price);
    // 재고 차감
    inventory.put(order.itemId, inventory.get(order.itemId) - order.qty);
}

// After: 각 책임을 별도 메서드로 분리
public void processOrder(Order order) {
    validateStock(order);
    double price = calculatePrice(order);
    charge(order.customerId, price);
    deductStock(order);
}

private void validateStock(Order o) {
    if (inventory.get(o.itemId) < o.qty)
        throw new RuntimeException("재고 부족");
}

private double calculatePrice(Order o) {
    double price = o.qty * catalog.getPrice(o.itemId);
    return o.qty > 100 ? price * 0.9 : price;
}

private void charge(String customerId, double amount) {
    paymentGateway.charge(customerId, amount);
}

private void deductStock(Order o) {
    inventory.put(o.itemId, inventory.get(o.itemId) - o.qty);
}
```

### 3.2 Feature Envy → Move Method

```python
# Before: Report가 Employee의 내부 데이터에 지나치게 의존
class Report:
    def monthly_pay(self, emp):
        base = emp.salary / 12
        bonus = emp.salary * emp.bonus_rate / 12
        return base + bonus

# After: 계산 로직을 Employee로 이동
class Employee:
    def monthly_pay(self):
        return (self.salary + self.salary * self.bonus_rate) / 12

class Report:
    def monthly_pay(self, emp):
        return emp.monthly_pay()
```

### 3.3 Data Clumps → Introduce Parameter Object

```python
# Before: 좌표 값이 항상 함께 전달됨
def distance(x1, y1, x2, y2):
    return ((x2 - x1)**2 + (y2 - y1)**2) ** 0.5

def midpoint(x1, y1, x2, y2):
    return (x1 + x2) / 2, (y1 + y2) / 2

# After: Point 객체로 묶음
class Point:
    def __init__(self, x, y):
        self.x, self.y = x, y

def distance(a: Point, b: Point):
    return ((b.x - a.x)**2 + (b.y - a.y)**2) ** 0.5

def midpoint(a: Point, b: Point):
    return Point((a.x + b.x) / 2, (a.y + b.y) / 2)
```

### 3.4 Primitive Obsession → Value Object

```python
# Before: 이메일을 단순 문자열로 처리
def send_mail(email: str, body: str):
    if "@" not in email:
        raise ValueError("invalid")
    ...

# After: Email 값 객체 도입
class Email:
    def __init__(self, address: str):
        if "@" not in address:
            raise ValueError("invalid")
        self.address = address

def send_mail(email: Email, body: str):
    ...  # 유효성은 이미 보장됨
```

### 3.5 Shotgun Surgery → 관련 로직 집중

```python
# Before: 로깅 형식 변경 시 여러 클래스 수정 필요
class OrderService:
    def create(self, order):
        print(f"[{datetime.now()}] INFO: Order created")

class UserService:
    def register(self, user):
        print(f"[{datetime.now()}] INFO: User registered")

# After: 로깅을 한 곳으로 집중
class Logger:
    @staticmethod
    def info(msg):
        print(f"[{datetime.now()}] INFO: {msg}")

class OrderService:
    def create(self, order):
        Logger.info("Order created")

class UserService:
    def register(self, user):
        Logger.info("User registered")
```

---

## 4. CS 활용

### 4.1 CI/CD와 리팩토링

리팩토링은 CI/CD 파이프라인과 결합될 때 가장 안전하다.

```yaml
# GitHub Actions 예시: 리팩토링 PR에 자동 테스트
name: Refactoring CI
on:
  pull_request:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: pip install -r requirements.txt
      - run: python -m pytest --tb=short
      - run: flake8 src/          # 정적 분석
      - run: radon cc src/ -a -nc  # 복잡도 체크
```

**CI에서 리팩토링 품질을 지키는 방법:**
- 테스트 커버리지 임계값 설정 (예: 80% 미만이면 빌드 실패)
- 정적 분석 도구로 코드 스멜 자동 탐지
- 복잡도 메트릭(Cyclomatic Complexity) 모니터링

### 4.2 코드 리뷰 문화

| 리뷰 관점 | 확인 사항 |
|-----------|-----------|
| **스멜 탐지** | "이 메서드가 너무 길지 않은가?", "이 클래스의 책임이 과다하지 않은가?" |
| **리팩토링 분리** | 기능 변경과 리팩토링이 같은 커밋에 섞여 있지 않은가? |
| **테스트 동반** | 리팩토링 후 기존 테스트가 모두 통과하는가? |
| **네이밍** | 추출된 메서드/클래스의 이름이 의도를 명확히 드러내는가? |

**Boy Scout Rule:** "코드를 발견했을 때보다 더 깨끗하게 남겨라" — 매 커밋마다 작은 리팩토링을 습관화한다.

### 4.3 IDE 리팩토링 도구

| IDE | 주요 리팩토링 기능 |
|-----|-------------------|
| **IntelliJ IDEA** | Extract Method (`Ctrl+Alt+M`), Rename (`Shift+F6`), Move Class, Inline Variable |
| **VS Code** | Rename Symbol (`F2`), Extract to Function, Extract to Variable |
| **PyCharm** | Extract Method, Change Signature, Pull Members Up/Down |
| **Eclipse** | Extract Method, Extract Interface, Move Type |

IDE의 자동 리팩토링은 AST(추상 구문 트리) 기반으로 동작하므로 단순 텍스트 치환보다 안전하다.

---

## 5. 면접 질문 & 답변

### Q1. 리팩토링과 리라이트(재작성)의 차이는 무엇인가?

**A:** 리팩토링은 기존 코드를 **작은 단계로 점진적으로** 개선하며, 매 단계마다 시스템이 정상 동작함을 보장한다. 반면 리라이트는 기존 코드를 **폐기하고 처음부터 다시 작성**하는 것이다.

| 비교 항목 | 리팩토링 | 리라이트 |
|-----------|----------|----------|
| 위험도 | 낮음 (점진적) | 높음 (빅뱅) |
| 기능 보존 | 매 단계 보장 | 완료 시점까지 불확실 |
| 소요 시간 | 지속적, 분산 | 집중적, 장기 |
| 적용 시점 | 구조 개선이 필요할 때 | 기존 코드가 완전히 유지보수 불가능할 때 |

### Q2. 코드 스멜과 안티패턴의 차이는?

**A:** 코드 스멜은 **문제가 있을 수 있다는 징후(hint)**이며, 반드시 수정해야 하는 것은 아니다. 맥락에 따라 허용될 수 있다. 안티패턴은 **반복적으로 나타나는 잘못된 해결책**으로, 알려진 부정적 결과를 초래하는 구체적인 패턴이다.

예시:
- 코드 스멜: Long Method — 길다고 반드시 나쁜 것은 아님 (단순 매핑 로직 등)
- 안티패턴: God Object — 하나의 객체가 모든 것을 아는 구조는 항상 문제

### Q3. 레거시 코드에서 리팩토링을 시작하려면 어떻게 해야 하는가?

**A:** Michael Feathers의 접근법을 따른다:

1. **변경 지점 식별:** 수정이 필요한 코드 영역을 파악
2. **이음새(seam) 찾기:** 코드를 변경하지 않고 동작을 바꿀 수 있는 지점 탐색
3. **특성화 테스트(characterization test) 작성:** 현재 동작을 그대로 기록하는 테스트 작성
4. **의존성 깨기:** 테스트 가능하도록 의존성을 분리
5. **리팩토링 수행:** 테스트 보호 하에 구조 개선

```python
# 특성화 테스트 예시: 현재 동작을 "있는 그대로" 기록
def test_legacy_calculate_tax():
    result = legacy_calculate_tax(income=50000, region="KR")
    assert result == 4500  # 현재 반환값을 그대로 기대값으로 설정
```

---

## 6. 핵심 질문 답변

> **리팩토링 시 기능 변경 없음을 어떻게 보장하는가?**

기능 보존은 단일 기법이 아닌 **3가지 안전망의 조합**으로 보장한다.

### 6.1 테스트 (자동화된 검증)

가장 강력한 안전망이다. 리팩토링 전에 충분한 테스트가 존재해야 하며, 매 리팩토링 단계 후 전체 테스트를 실행한다.

```python
# 리팩토링 전: 기존 동작을 검증하는 테스트 확보
def test_order_total():
    order = Order(items=[Item(100), Item(200)])
    assert order.total() == 300

def test_order_discount():
    order = Order(items=[Item(100)] * 150)
    assert order.total() == 13500  # 10% 할인 적용
```

- **단위 테스트:** 개별 메서드/함수의 입출력 검증
- **통합 테스트:** 모듈 간 상호작용 검증
- **특성화 테스트:** 레거시 코드의 현재 동작 기록
- **커버리지 목표:** 리팩토링 대상 코드는 최소 80% 이상 커버

### 6.2 작은 단계 (Incremental Changes)

한 번에 하나의 리팩토링만 적용하고, 즉시 테스트를 실행한다.

```
[작은 단계 워크플로우]

코드 분석 → 리팩토링 1개 적용 → 컴파일 → 테스트 실행 → 통과?
  ├─ Yes → 커밋 → 다음 리팩토링
  └─ No  → 즉시 되돌리기 (변경이 작으므로 원인 파악 용이)
```

**왜 작은 단계인가?**
- 실패 시 원인 범위가 좁아 디버깅이 쉬움
- 각 단계가 독립적이므로 중간에 멈춰도 시스템은 정상
- 코드 리뷰가 용이함

### 6.3 버전 관리 (Version Control)

각 리팩토링 단계를 개별 커밋으로 기록하여 언제든 롤백할 수 있게 한다.

```bash
# 리팩토링 브랜치 전략
git checkout -b refactor/simplify-payment

# 단계별 커밋
git commit -m "refactor: extract validateStock method"
git commit -m "refactor: move discount logic to Customer"
git commit -m "refactor: replace conditional with polymorphism in Shape"

# 문제 발생 시 특정 단계로 롤백
git revert HEAD  # 마지막 단계만 되돌리기
```

### 6.4 종합: 3중 안전망의 시너지

```
┌─────────────────────────────────────────┐
│           리팩토링 안전 보장              │
│                                         │
│  ┌───────────┐  ┌──────────┐  ┌───────┐ │
│  │  테스트    │  │ 작은 단계 │  │ VCS   │ │
│  │ (검증)    │←→│ (범위제한)│←→│(롤백) │ │
│  └───────────┘  └──────────┘  └───────┘ │
│                                         │
│  테스트가 실패를 감지하고,               │
│  작은 단계가 실패 범위를 제한하며,        │
│  버전 관리가 최후의 안전망을 제공한다.     │
└─────────────────────────────────────────┘
```

**실전 체크리스트:**
- [ ] 리팩토링 대상 코드에 충분한 테스트가 있는가?
- [ ] 한 번에 하나의 리팩토링만 적용하고 있는가?
- [ ] 매 단계 후 테스트를 실행하는가?
- [ ] 각 단계를 개별 커밋으로 기록하는가?
- [ ] 기능 변경과 리팩토링을 분리하고 있는가?

이 세 가지를 조합하면 리팩토링 중 기능이 깨질 확률을 극도로 낮출 수 있으며, 만약 깨지더라도 즉시 감지하고 복구할 수 있다.
