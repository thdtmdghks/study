# Day 7 - JS: 실행 컨텍스트, 호이스팅, 스코프 체인, 클로저

> **핵심 질문:** 클로저는 어떻게 동작하고 실무에서 어디에 활용되는가?

---

## 목차

1. [실행 컨텍스트 (Execution Context)](#1-실행-컨텍스트-execution-context)
2. [호이스팅 (Hoisting)](#2-호이스팅-hoisting)
3. [스코프 체인 (Scope Chain)](#3-스코프-체인-scope-chain)
4. [클로저 (Closure)](#4-클로저-closure)
5. [실전 연습 문제](#5-실전-연습-문제)
6. [핵심 요약 체크리스트](#6-핵심-요약-체크리스트)

---

## 1. 실행 컨텍스트 (Execution Context)

### 1.1 실행 컨텍스트란?

자바스크립트 엔진이 코드를 실행할 때 생성하는 **환경 정보 객체**다. 코드가 실행되기 위해 필요한 모든 정보(변수, 함수 선언, this, 외부 환경 참조 등)를 담고 있다.

실행 컨텍스트는 **콜 스택(Call Stack)** 에 쌓이며, 세 종류가 있다:

| 종류 | 생성 시점 |
|------|----------|
| **전역 실행 컨텍스트** | 스크립트 로드 시 자동 생성 (하나만 존재) |
| **함수 실행 컨텍스트** | 함수 호출 시마다 생성 |
| **eval 실행 컨텍스트** | `eval()` 호출 시 (사용 지양) |

### 1.2 실행 컨텍스트의 구성 요소

```
ExecutionContext = {
  VariableEnvironment: { ... },   // 변수 선언 정보 (var, 함수 선언)
  LexicalEnvironment: { ... },    // let, const, 블록 스코프 바인딩
  ThisBinding: <value>            // this가 가리키는 대상
}
```

각 Environment는 다시 두 부분으로 나뉜다:

- **Environment Record** — 현재 스코프의 식별자 바인딩 저장소
- **Outer Environment Reference** — 외부(상위) 렉시컬 환경에 대한 참조 → 스코프 체인의 근간

### 1.3 생성 단계 vs 실행 단계

실행 컨텍스트는 **두 단계**를 거쳐 동작한다.

#### 단계 1: 생성 단계 (Creation Phase)

- `VariableEnvironment` / `LexicalEnvironment` 생성
- 변수 선언을 스캔하여 메모리 확보 (값 할당은 아직 안 함)
  - `var` → `undefined`로 초기화
  - `let` / `const` → **초기화되지 않음** (TDZ 진입)
  - 함수 선언문 → **함수 객체 전체**가 메모리에 저장
- `this` 바인딩 결정

#### 단계 2: 실행 단계 (Execution Phase)

- 코드를 한 줄씩 실행하며 변수에 실제 값 할당
- 함수 호출 시 새로운 실행 컨텍스트 생성 → 콜 스택에 push

### 1.4 단계별 실행 추적 예제

```js
var a = 10;
function outer() {
  var b = 20;
  function inner() {
    var c = 30;
    console.log(a + b + c);
  }
  inner();
}
outer();
```

**추적:**

```
[1] 스크립트 로드 → 전역 실행 컨텍스트 생성, 콜 스택에 push
    ┌─ 생성 단계 ─┐
    │ a: undefined │  (var → undefined 초기화)
    │ outer: <func> │  (함수 선언 → 전체 저장)
    └──────────────┘
    ┌─ 실행 단계 ─┐
    │ a = 10       │
    │ outer() 호출 │ → 새 실행 컨텍스트 생성
    └──────────────┘

[2] outer() 실행 컨텍스트 → 콜 스택에 push
    ┌─ 생성 단계 ─┐
    │ b: undefined │
    │ inner: <func> │
    └──────────────┘
    ┌─ 실행 단계 ─┐
    │ b = 20       │
    │ inner() 호출 │ → 새 실행 컨텍스트 생성
    └──────────────┘

[3] inner() 실행 컨텍스트 → 콜 스택에 push
    ┌─ 생성 단계 ─┐
    │ c: undefined │
    └──────────────┘
    ┌─ 실행 단계 ─┐
    │ c = 30       │
    │ console.log(10 + 20 + 30) → 60 출력 │
    └──────────────┘

[4] inner() 종료 → 콜 스택에서 pop
[5] outer() 종료 → 콜 스택에서 pop
[6] 전역 컨텍스트만 남음

콜 스택 변화:
  [Global] → [Global, outer] → [Global, outer, inner] → [Global, outer] → [Global]
```

---

## 2. 호이스팅 (Hoisting)

### 2.1 호이스팅이란?

**생성 단계**에서 변수/함수 선언이 스코프 최상단으로 끌어올려지는 것처럼 동작하는 현상이다. 실제로 코드가 이동하는 것이 아니라, 생성 단계에서 미리 메모리에 등록되기 때문에 발생한다.

### 2.2 var / let / const 호이스팅 차이

```js
// ── var: 선언 + undefined 초기화 ──
console.log(x); // undefined (에러 아님!)
var x = 5;

// ── let: 선언만, 초기화 X → TDZ ──
console.log(y); // ❌ ReferenceError: Cannot access 'y' before initialization
let y = 5;

// ── const: let과 동일 + 반드시 선언 시 초기화 필요 ──
console.log(z); // ❌ ReferenceError
const z = 5;
```

| 키워드 | 호이스팅 | 초기화 시점 | TDZ | 재선언 | 재할당 |
|--------|---------|------------|-----|--------|--------|
| `var` | ✅ | 선언과 동시에 `undefined` | ❌ | ✅ | ✅ |
| `let` | ✅ | 실행 단계에서 할당문 도달 시 | ✅ | ❌ | ✅ |
| `const` | ✅ | 실행 단계에서 할당문 도달 시 | ✅ | ❌ | ❌ |

### 2.3 TDZ (Temporal Dead Zone)

`let`/`const`가 호이스팅은 되지만 **초기화 전까지 접근할 수 없는 구간**이다.

```js
{
  // ── TDZ 시작 ──────────────
  // myVar는 이 블록 스코프에 등록되었지만 아직 초기화 안 됨
  console.log(myVar); // ❌ ReferenceError
  // ── TDZ 끝 ────────────────
  let myVar = 'hello';  // 여기서 초기화 → 이후 접근 가능
  console.log(myVar);   // 'hello'
}
```

### 2.4 함수 선언문 vs 함수 표현식

```js
// 함수 선언문 → 전체가 호이스팅됨 (호출 가능)
sayHi(); // 'Hi!'
function sayHi() {
  console.log('Hi!');
}

// 함수 표현식 → 변수만 호이스팅, 함수 할당은 실행 단계
sayBye(); // ❌ TypeError: sayBye is not a function
var sayBye = function() {
  console.log('Bye!');
};
```

**추적:**

```
생성 단계:
  sayHi  → <function object>   (함수 선언문: 전체 호이스팅)
  sayBye → undefined            (var: undefined로 초기화)

실행 단계:
  sayHi()  → 함수 객체 존재 → 정상 호출 → 'Hi!'
  sayBye() → undefined() 호출 시도 → TypeError
```

---

## 3. 스코프 체인 (Scope Chain)

### 3.1 렉시컬 스코프 (Lexical Scope)

자바스크립트는 **렉시컬(정적) 스코프**를 따른다. 함수의 상위 스코프는 **함수가 호출된 위치가 아니라 정의된 위치**에 의해 결정된다.

```js
var value = 'global';

function printValue() {
  console.log(value);
}

function wrapper() {
  var value = 'local';
  printValue();
}

wrapper(); // 'global' ← printValue는 전역에서 정의됨
```

**추적:**

```
printValue()가 value를 탐색:
  1. printValue의 Environment Record → value 없음
  2. Outer Reference → 전역 환경 (정의된 위치 기준!)
  3. 전역 Environment Record → value: 'global' ✅

wrapper 내부의 value: 'local'은 printValue의 스코프 체인에 포함되지 않음
```

### 3.2 스코프 체인 탐색 과정

변수를 참조하면 엔진은 현재 스코프부터 시작해 **Outer Environment Reference**를 따라 상위로 올라가며 탐색한다. 전역 스코프까지 찾지 못하면 `ReferenceError`가 발생한다.

```js
var x = 1;
function a() {
  var y = 2;
  function b() {
    var z = 3;
    console.log(x + y + z); // 6
  }
  b();
}
a();
```

```
b()에서 x + y + z 평가:
  z → b의 Record에서 발견 (3) ✅
  y → b의 Record에 없음 → Outer(a의 환경) → 발견 (2) ✅
  x → b에 없음 → a에 없음 → Outer(전역) → 발견 (1) ✅

스코프 체인: b → a → Global
```

---

## 4. 클로저 (Closure)

### 4.1 클로저의 정의

> **클로저란 함수가 자신이 선언된 렉시컬 환경(Lexical Environment)을 기억하여, 해당 스코프 밖에서 실행되더라도 그 환경에 접근할 수 있는 함수를 말한다.**

핵심: 내부 함수가 외부 함수의 변수를 참조하고 있으면, 외부 함수가 종료되어도 해당 변수는 **가비지 컬렉션되지 않고 유지**된다.

### 4.2 클로저 동작 원리 — 단계별 추적

```js
function makeCounter() {
  let count = 0;
  return function () {
    return ++count;
  };
}

const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```

**추적:**

```
[1] makeCounter() 호출 → 실행 컨텍스트 생성
    LexicalEnvironment: { count: 0 }

[2] 내부 익명 함수 생성 → 이 함수의 [[Environment]]에
    makeCounter의 LexicalEnvironment 참조가 저장됨

[3] makeCounter() 종료 → 실행 컨텍스트는 콜 스택에서 pop
    ⚠️ 그러나 반환된 함수가 LexicalEnvironment를 참조 중
    → count 변수는 메모리에서 해제되지 않음

[4] counter() 첫 번째 호출
    → [[Environment]]를 통해 count 접근 → 0 → ++count → 1 반환

[5] counter() 두 번째 호출
    → 같은 LexicalEnvironment의 count 접근 → 1 → ++count → 2 반환

핵심: 반환된 함수가 외부 변수 count를 "닫아두고(close over)" 있으므로 클로저
```

### 4.3 실용 패턴

#### 패턴 1: 데이터 은닉 (Private Variable)

```js
function createUser(name) {
  let _loginCount = 0;
  return {
    getName: () => name,
    login() { return ++_loginCount; },
    getLoginCount: () => _loginCount
  };
}

const user = createUser('Kim');
console.log(user.getName());      // 'Kim'
console.log(user.login());        // 1
console.log(user.login());        // 2
console.log(user.getLoginCount());// 2
console.log(user._loginCount);    // undefined ← 외부 접근 불가
```

`_loginCount`는 `createUser`의 렉시컬 환경에만 존재하므로 외부에서 직접 접근/수정이 불가능하다. 오직 반환된 메서드를 통해서만 조작할 수 있다.

#### 패턴 2: 모듈 패턴 (Module Pattern)

```js
const Calculator = (function () {
  let result = 0;
  return {
    add(n) { result += n; return this; },
    sub(n) { result -= n; return this; },
    getResult: () => result
  };
})();

Calculator.add(10).sub(3);
console.log(Calculator.getResult()); // 7
```

IIFE + 클로저로 `result`를 캡슐화하고, 공개 API만 노출한다.

#### 패턴 3: 커링 (Currying)

```js
const multiply = (a) => (b) => a * b;

const double = multiply(2);
const triple = multiply(3);

console.log(double(5));  // 10
console.log(triple(5));  // 15
```

`multiply(2)` 호출 시 `a = 2`가 클로저에 캡처된다. 반환된 함수는 `a`를 기억하므로 `double`은 항상 2를 곱하는 함수가 된다.

#### 패턴 4: 메모이제이션 (Memoization)

```js
function memoize(fn) {
  const cache = {};
  return function (n) {
    if (n in cache) return cache[n];
    return (cache[n] = fn(n));
  };
}

const factorial = memoize(function f(n) {
  return n <= 1 ? 1 : n * f(n - 1);
});

console.log(factorial(5)); // 120 (계산)
console.log(factorial(5)); // 120 (캐시 히트)
```

`cache` 객체가 클로저에 의해 유지되므로, 동일 인자에 대한 재계산을 방지한다.

### 4.4 클로저 주의사항 — 반복문 문제

```js
// ❌ 흔한 실수: var + 반복문
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 출력: 3, 3, 3 (모두 같은 i를 참조)

// ✅ 해결 1: let 사용 (블록 스코프)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100);
}
// 출력: 0, 1, 2

// ✅ 해결 2: IIFE로 클로저 생성
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 100))(i);
}
// 출력: 0, 1, 2
```

**왜 `var`에서 3, 3, 3이 나오는가?**

```
var i는 함수 스코프 → 반복문 전체에서 하나의 i를 공유
setTimeout 콜백 실행 시점에 i는 이미 3
→ 세 콜백 모두 같은 i(= 3)를 참조

let i는 블록 스코프 → 반복마다 새로운 i 바인딩 생성
→ 각 콜백이 자신만의 i를 클로저로 캡처
```

### 4.5 클로저와 메모리

클로저가 참조하는 외부 변수는 GC되지 않으므로, 불필요한 클로저는 참조를 해제해야 한다.

```js
let heavyClosure = (function () {
  const bigData = new Array(10000).fill('*');
  return () => bigData.length;
})();

console.log(heavyClosure()); // 10000

// 더 이상 필요 없으면 참조 해제
heavyClosure = null; // bigData도 GC 대상이 됨
```

---

## 5. 실전 연습 문제

### 문제 1: 출력 예측

```js
function test() {
  console.log(a); // ?
  console.log(b); // ?
  var a = 1;
  let b = 2;
}
test();
```

<details>
<summary>정답</summary>

- `console.log(a)` → `undefined` (var 호이스팅, undefined 초기화)
- `console.log(b)` → `ReferenceError` (let 호이스팅되지만 TDZ)

</details>

### 문제 2: 출력 예측

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```

<details>
<summary>정답</summary>

`3, 3, 3` — var는 함수 스코프이므로 하나의 i를 공유. setTimeout 콜백 실행 시 i는 이미 3.

</details>

### 문제 3: 클로저 활용 — once 함수 구현

한 번만 실행되는 함수를 만들어라.

<details>
<summary>정답</summary>

```js
function once(fn) {
  let called = false;
  return function (...args) {
    if (called) return;
    called = true;
    return fn(...args);
  };
}

const pay = once((amount) => console.log(`${amount}원 결제`));
pay(1000); // '1000원 결제'
pay(2000); // (아무 일도 안 일어남)
```

</details>

### 문제 4: 스코프 체인 추적

```js
var x = 10;
function foo() {
  var x = 20;
  bar();
}
function bar() {
  console.log(x); // ?
}
foo();
```

<details>
<summary>정답</summary>

`10` — bar는 전역에서 정의되었으므로 렉시컬 스코프에 의해 전역의 x를 참조한다. foo 내부의 x = 20은 bar의 스코프 체인에 포함되지 않는다.

</details>

---

## 6. 핵심 요약 체크리스트

- [ ] 실행 컨텍스트는 **생성 단계**(선언 스캔, 메모리 확보)와 **실행 단계**(값 할당, 코드 실행)로 나뉜다
- [ ] `var`는 호이스팅 시 `undefined`로 초기화, `let`/`const`는 **TDZ**에 놓인다
- [ ] 함수 선언문은 전체가 호이스팅, 함수 표현식은 변수만 호이스팅된다
- [ ] 스코프 체인은 **함수가 정의된 위치**(렉시컬 스코프)를 기준으로 형성된다
- [ ] 클로저 = 함수 + 그 함수가 선언된 렉시컬 환경에 대한 참조
- [ ] 클로저 실용 패턴: **데이터 은닉, 모듈 패턴, 커링, 메모이제이션**
- [ ] 반복문에서 `var` + 비동기 조합 시 클로저 문제 → `let` 또는 IIFE로 해결
- [ ] 불필요한 클로저는 참조를 `null`로 해제하여 메모리 누수를 방지한다

---

> **다음 학습:** Day 8 — this 바인딩 규칙 (암시적, 명시적, new, 화살표 함수)


---

## 면접 질문 & 답변

### Q1. 실행 컨텍스트의 생성 단계와 실행 단계에서 각각 어떤 일이 일어나는지 설명해주세요.

**생성 단계(Creation Phase)** 에서는 코드를 실행하기 전에 환경을 준비한다. `VariableEnvironment`와 `LexicalEnvironment`를 생성하고, 변수 선언을 스캔하여 메모리를 확보한다. `var`는 `undefined`로 초기화하고, `let`/`const`는 초기화하지 않아 TDZ에 진입한다. 함수 선언문은 함수 객체 전체가 메모리에 저장된다. 또한 `this` 바인딩이 결정된다. **실행 단계(Execution Phase)** 에서는 코드를 한 줄씩 실행하며 변수에 실제 값을 할당하고, 함수 호출 시 새로운 실행 컨텍스트를 생성하여 콜 스택에 push한다.

### Q2. `var`, `let`, `const`의 호이스팅 차이와 TDZ(Temporal Dead Zone)를 설명해주세요.

세 키워드 모두 호이스팅된다. 차이는 초기화 시점이다. `var`는 선언과 동시에 `undefined`로 초기화되어 선언 전에 접근하면 `undefined`가 반환된다. `let`과 `const`는 호이스팅되지만 초기화되지 않아, 선언문에 도달하기 전까지 **TDZ(Temporal Dead Zone)** 에 놓인다. TDZ 구간에서 접근하면 `ReferenceError`가 발생한다. TDZ는 변수가 스코프에 등록된 시점부터 실제 선언문이 실행되는 시점까지의 구간이다. 이 설계는 선언 전 접근이라는 잠재적 버그를 방지하기 위한 것이다.

### Q3. 클로저란 무엇이고, 실무에서 어떻게 활용하나요?

클로저는 함수가 자신이 선언된 렉시컬 환경을 기억하여, 해당 스코프 밖에서 실행되더라도 그 환경의 변수에 접근할 수 있는 함수다. 내부 함수가 외부 함수의 변수를 참조하면, 외부 함수가 종료되어도 해당 변수는 가비지 컬렉션되지 않고 유지된다. 실무에서는 **데이터 은닉**(private 변수 구현), **모듈 패턴**(IIFE + 클로저로 캡슐화), **커링**(인자를 부분 적용하는 고차 함수), **메모이제이션**(캐시를 클로저에 유지), **이벤트 핸들러**(특정 상태를 캡처한 콜백) 등에 활용된다. 다만 불필요한 클로저는 메모리 누수를 유발할 수 있으므로 참조를 `null`로 해제하는 것이 중요하다.

---

## 핵심 질문에 대한 답변

> **클로저는 어떻게 동작하고 실무에서 어디에 활용되는가?**

**동작 원리:**

클로저의 동작은 자바스크립트의 렉시컬 스코프와 실행 컨텍스트 구조에 기반한다. 함수가 생성될 때, 해당 함수 객체의 내부 슬롯 `[[Environment]]`에 자신이 선언된 시점의 `LexicalEnvironment` 참조가 저장된다. 이후 외부 함수가 종료되어 실행 컨텍스트가 콜 스택에서 제거되더라도, 반환된 내부 함수가 `[[Environment]]`를 통해 외부 함수의 `LexicalEnvironment`를 참조하고 있으므로 해당 환경은 가비지 컬렉션되지 않는다.

예를 들어 `makeCounter` 함수가 `count` 변수를 선언하고 이를 참조하는 내부 함수를 반환하면, `makeCounter`의 실행이 끝나도 `count`는 메모리에 남아 있다. 반환된 함수를 호출할 때마다 같은 `count`에 접근하여 값을 증가시킬 수 있다. 이것이 클로저의 핵심 메커니즘이다.

**실무 활용:**

1. **데이터 은닉(Private Variable):** 외부에서 직접 접근할 수 없는 변수를 만들고, 공개 메서드를 통해서만 조작할 수 있게 한다. ES2022의 `#private` 필드 이전에는 클로저가 유일한 private 구현 방법이었다.

2. **모듈 패턴:** IIFE와 클로저를 결합하여 내부 상태를 캡슐화하고 공개 API만 노출한다. ES 모듈 이전의 코드베이스에서 널리 사용되었다.

3. **커링과 부분 적용:** `multiply(2)`가 `a = 2`를 클로저에 캡처하여 `double` 함수를 만드는 것처럼, 인자를 단계적으로 적용하는 고차 함수 패턴에 활용된다.

4. **메모이제이션:** 캐시 객체를 클로저에 유지하여 동일 인자에 대한 재계산을 방지한다. 비용이 큰 연산이나 API 호출 결과를 캐싱할 때 유용하다.

5. **이벤트 핸들러와 콜백:** 특정 시점의 상태를 캡처한 콜백 함수를 만들 때 사용된다. React의 `useState` 훅도 내부적으로 클로저를 활용하여 컴포넌트 상태를 유지한다.

**주의사항:** 클로저가 참조하는 변수는 GC되지 않으므로, 대용량 데이터를 캡처하는 클로저는 메모리 누수의 원인이 될 수 있다. 더 이상 필요 없는 클로저는 참조를 `null`로 해제해야 한다. 또한 반복문에서 `var`와 비동기 콜백을 함께 사용할 때 발생하는 클로저 문제는 `let`이나 IIFE로 해결해야 한다.