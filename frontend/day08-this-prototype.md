# Day 8 - JS: this 바인딩, 프로토타입 체인, class 문법

## 핵심 질문

> **화살표 함수와 일반 함수의 `this`가 다른 이유는?**
>
> 일반 함수의 `this`는 **호출 시점**에 동적으로 결정되지만, 화살표 함수는 자체 `this`를 갖지 않고 **선언 시점**의 상위 스코프 `this`를 렉시컬하게 캡처한다. 이는 화살표 함수가 `[[ThisMode]]` 내부 슬롯을 `lexical`로 설정하기 때문이다.

---

## 1. this 바인딩 규칙 4가지

JavaScript에서 `this`는 함수가 **어떻게 호출되느냐**에 따라 값이 결정된다.

### 1-1. 기본 바인딩 (Default Binding)

함수를 단독 호출할 때 적용된다.

```js
function showThis() {
  console.log(this);
}

showThis(); // 브라우저: window, strict mode: undefined
```

- 비엄격 모드 → `globalThis` (`window` 또는 `global`)
- 엄격 모드(`'use strict'`) → `undefined`

### 1-2. 암시적 바인딩 (Implicit Binding)

객체의 메서드로 호출하면, 해당 객체가 `this`가 된다.

```js
const user = {
  name: '민수',
  greet() {
    console.log(`안녕, ${this.name}`);
  }
};

user.greet(); // "안녕, 민수"

const fn = user.greet;
fn(); // "안녕, undefined" ← this가 user에서 분리됨 (암시적 바인딩 소실)
```

> ⚠️ **암시적 바인딩 소실**: 메서드를 변수에 할당하거나 콜백으로 전달하면 `this`가 분리된다.

### 1-3. 명시적 바인딩 (Explicit Binding) — call / apply / bind

`this`를 직접 지정한다.

```js
function introduce(lang) {
  console.log(`${this.name}은(는) ${lang} 개발자`);
}

const dev = { name: '지영' };

// call: 인수를 개별 전달
introduce.call(dev, 'JS');       // "지영은(는) JS 개발자"

// apply: 인수를 배열로 전달
introduce.apply(dev, ['TS']);    // "지영은(는) TS 개발자"

// bind: 새 함수를 반환 (즉시 실행 X)
const boundFn = introduce.bind(dev, 'React');
boundFn();                       // "지영은(는) React 개발자"
```

| 메서드 | 실행 | 인수 전달 |
|--------|------|-----------|
| `call` | 즉시 | 개별 `(a, b, c)` |
| `apply` | 즉시 | 배열 `([a, b, c])` |
| `bind` | 나중에 | 개별 (부분 적용 가능) |

### 1-4. new 바인딩

`new` 키워드로 생성자 함수를 호출하면, 새로 생성된 객체가 `this`가 된다.

```js
function Person(name) {
  // this = {} (새 객체가 암묵적으로 생성)
  this.name = name;
  // return this (암묵적 반환)
}

const p = new Person('수진');
console.log(p.name); // "수진"
```

### 바인딩 우선순위

```
new 바인딩 > 명시적 바인딩(call/apply/bind) > 암시적 바인딩 > 기본 바인딩
```

---

## 2. 화살표 함수의 렉시컬 this

화살표 함수는 자체 `this`를 생성하지 않는다. 대신 **선언된 위치의 상위 스코프 `this`**를 그대로 사용한다.

```js
const team = {
  name: '프론트엔드',
  members: ['민수', '지영'],
  showMembers() {
    // 여기서 this === team
    this.members.forEach((m) => {
      // 화살표 함수 → 상위 스코프(showMembers)의 this를 캡처
      console.log(`${m} → ${this.name}팀`);
    });
  }
};

team.showMembers();
// "민수 → 프론트엔드팀"
// "지영 → 프론트엔드팀"
```

만약 일반 함수를 콜백으로 사용했다면:

```js
showMembers() {
  this.members.forEach(function(m) {
    console.log(this.name); // undefined ← 기본 바인딩 적용
  });
}
```

### 화살표 함수에서 call/bind가 무시되는 이유

```js
const arrow = () => console.log(this);
arrow.call({ a: 1 }); // 여전히 상위 스코프의 this (call 무시됨)
```

> 화살표 함수는 `[[ThisMode]]: lexical`이므로 `call`, `apply`, `bind`로 `this`를 변경할 수 없다.

---

## 3. 프로토타입 체인

### 3-1. 동작 원리

JavaScript의 모든 객체는 내부 슬롯 `[[Prototype]]`을 통해 다른 객체를 참조한다. 프로퍼티를 찾을 때 자신에게 없으면 **프로토타입 체인을 따라 상위로 탐색**한다.

```
┌─────────────┐
│   instance   │  ── 자신의 프로퍼티 탐색
└──────┬──────┘
       │ [[Prototype]]
       ▼
┌─────────────────────┐
│ Constructor.prototype │  ── 메서드 탐색
└──────┬──────────────┘
       │ [[Prototype]]
       ▼
┌──────────────────┐
│ Object.prototype  │  ── toString, hasOwnProperty 등
└──────┬───────────┘
       │ [[Prototype]]
       ▼
      null  ← 체인의 끝
```

```js
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() {
  return `${this.name} says hello`;
};

const cat = new Animal('나비');

console.log(cat.speak());           // "나비 says hello" (프로토타입에서 발견)
console.log(cat.hasOwnProperty('name')); // true (Object.prototype에서 발견)
```

### 3-2. `__proto__` vs `prototype`

```
┌──────────────────────────────────────────────────────┐
│  함수(생성자)                                          │
│  ┌────────────────────┐                               │
│  │ Animal (function)   │                               │
│  │  .prototype ────────┼──▶ Animal.prototype 객체      │
│  └────────────────────┘    │  .constructor → Animal   │
│                             │  .speak → function       │
│                             └──────────────────────────│
│                                       ▲                │
│  ┌────────────────────┐               │                │
│  │ cat (인스턴스)       │               │                │
│  │  .name = '나비'     │               │                │
│  │  .__proto__ ────────┼───────────────┘                │
│  └────────────────────┘                                │
└──────────────────────────────────────────────────────┘
```

| 구분 | 설명 |
|------|------|
| `prototype` | **함수 객체**에만 존재. `new`로 생성된 인스턴스의 `[[Prototype]]`이 될 객체 |
| `__proto__` | **모든 객체**에 존재. 자신의 `[[Prototype]]`에 접근하는 접근자 프로퍼티 (비표준, `Object.getPrototypeOf()` 권장) |

```js
console.log(cat.__proto__ === Animal.prototype);           // true
console.log(Object.getPrototypeOf(cat) === Animal.prototype); // true
```

### 3-3. Object.create

프로토타입을 직접 지정하여 객체를 생성한다.

```js
const proto = {
  greet() { return `안녕, ${this.name}`; }
};

const obj = Object.create(proto);
obj.name = '현우';

console.log(obj.greet());                          // "안녕, 현우"
console.log(Object.getPrototypeOf(obj) === proto);  // true
```

---

## 4. class 문법

ES6 `class`는 프로토타입 기반 상속의 **문법적 설탕(syntactic sugar)**이다.

### 4-1. 기본 구조: constructor, 메서드, static, private

```js
class User {
  // private 필드 (# 접두사)
  #password;

  // static 프로퍼티
  static role = 'member';

  constructor(name, pw) {
    this.name = name;
    this.#password = pw;
  }

  // 프로토타입 메서드
  greet() {
    return `안녕, ${this.name}`;
  }

  // private 메서드
  #encrypt(val) {
    return val.split('').reverse().join('');
  }

  // static 메서드
  static create(name, pw) {
    return new User(name, pw);
  }
}

const u = new User('민수', 'abc123');
console.log(u.greet());      // "안녕, 민수"
console.log(User.role);      // "member"
// console.log(u.#password); // SyntaxError: private 필드 외부 접근 불가
```

| 키워드 | 위치 | 접근 |
|--------|------|------|
| `constructor` | 인스턴스 초기화 | `new`로 호출 시 자동 실행 |
| 메서드 | `Class.prototype`에 저장 | 인스턴스에서 호출 |
| `static` | 클래스 자체에 저장 | `Class.method()`로 호출 |
| `#` (private) | 인스턴스 내부 | 클래스 내부에서만 접근 가능 |

### 4-2. 상속: extends / super

```js
class Animal {
  constructor(name) {
    this.name = name;
  }
  speak() {
    return `${this.name} makes a sound`;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name); // 부모 constructor 호출 (필수)
    this.breed = breed;
  }
  speak() {
    return `${this.name} barks! (${super.speak()})`;
  }
}

const d = new Dog('바둑이', '진돗개');
console.log(d.speak());
// "바둑이 barks! (바둑이 makes a sound)"
```

상속 시 프로토타입 체인:

```
d (Dog 인스턴스)
  │ [[Prototype]]
  ▼
Dog.prototype  (speak 오버라이드)
  │ [[Prototype]]
  ▼
Animal.prototype  (speak 원본)
  │ [[Prototype]]
  ▼
Object.prototype
  │ [[Prototype]]
  ▼
null
```

> `super` 규칙:
> - `constructor` 안에서 `this`를 사용하기 **전에** 반드시 `super()`를 호출해야 한다.
> - 메서드 안에서 `super.method()`로 부모 메서드를 호출할 수 있다.

---

## 5. class vs 프로토타입 관계

`class`는 내부적으로 프로토타입 기반으로 동작한다.

```js
class Foo {
  hello() { return 'hi'; }
}

// 위 class는 아래와 동일하게 동작한다:
function Foo2() {}
Foo2.prototype.hello = function() { return 'hi'; };

// 증명
console.log(typeof Foo);                          // "function"
console.log(Foo.prototype.hello);                 // [Function: hello]
console.log(new Foo().__proto__ === Foo.prototype); // true
```

### class와 생성자 함수의 차이점

| 구분 | class | 생성자 함수 |
|------|-------|-------------|
| `new` 없이 호출 | TypeError 발생 | 일반 함수로 실행됨 |
| 호이스팅 | TDZ 적용 (선언 전 사용 불가) | 함수 선언문은 호이스팅됨 |
| strict mode | 자동 적용 | 수동 설정 필요 |
| `[[IsClassConstructor]]` | `true` | `false` |
| 열거 가능성 | 메서드 non-enumerable | 기본 enumerable |

---

## 6. 정리 요약

```
┌─────────────────────────────────────────────────────┐
│                    this 바인딩 정리                    │
├──────────────┬──────────────────────────────────────┤
│ 기본 바인딩    │ 단독 호출 → global / undefined        │
│ 암시적 바인딩  │ obj.method() → obj                   │
│ 명시적 바인딩  │ call/apply/bind → 지정한 객체          │
│ new 바인딩    │ new Fn() → 새 객체                    │
│ 화살표 함수   │ 선언 시점 상위 스코프의 this (불변)      │
└──────────────┴──────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│               프로토타입 & class 정리                  │
├──────────────┬──────────────────────────────────────┤
│ 프로토타입 체인 │ 프로퍼티 탐색 시 상위로 위임            │
│ __proto__     │ 인스턴스 → 생성자.prototype 참조       │
│ Object.create │ 프로토타입 직접 지정하여 객체 생성       │
│ class         │ 프로토타입의 문법적 설탕                │
│ extends/super │ 프로토타입 체인 기반 상속               │
└──────────────┴──────────────────────────────────────┘
```

---

## 체크리스트

- [ ] `this` 바인딩 4가지 규칙과 우선순위를 설명할 수 있다
- [ ] 화살표 함수의 렉시컬 `this`가 왜 `call/bind`로 변경 불가능한지 설명할 수 있다
- [ ] `__proto__`와 `prototype`의 차이를 다이어그램으로 그릴 수 있다
- [ ] `Object.create()`로 프로토타입 체인을 직접 구성할 수 있다
- [ ] `class`의 `constructor`, `static`, `#private`, `extends/super`를 사용할 수 있다
- [ ] `class`가 프로토타입의 문법적 설탕임을 코드로 증명할 수 있다


---

## 면접 질문 & 답변

### Q1. JavaScript에서 `this` 바인딩의 4가지 규칙과 우선순위를 설명해주세요.

`this`는 함수 호출 방식에 따라 동적으로 결정된다. (1) **기본 바인딩**: 단독 호출 시 `globalThis`(strict mode에서는 `undefined`). (2) **암시적 바인딩**: `obj.method()` 형태로 호출하면 `obj`가 `this`. (3) **명시적 바인딩**: `call`, `apply`, `bind`로 `this`를 직접 지정. (4) **new 바인딩**: `new` 키워드로 호출하면 새로 생성된 객체가 `this`. 우선순위는 `new > 명시적(call/apply/bind) > 암시적(obj.method) > 기본` 순이다. 화살표 함수는 이 규칙을 따르지 않고 선언 시점의 상위 스코프 `this`를 렉시컬하게 캡처한다.

### Q2. 프로토타입 체인이란 무엇이고, 프로퍼티 탐색은 어떻게 이루어지나요?

JavaScript의 모든 객체는 내부 슬롯 `[[Prototype]]`을 통해 다른 객체를 참조한다. 프로퍼티에 접근할 때 자신에게 해당 프로퍼티가 없으면 `[[Prototype]]`이 가리키는 상위 객체에서 탐색하고, 거기에도 없으면 다시 상위로 올라간다. 이 연쇄적인 탐색 경로가 프로토타입 체인이다. 체인의 끝은 `Object.prototype`이며, 그 `[[Prototype]]`은 `null`이다. `null`까지 도달해도 프로퍼티를 찾지 못하면 `undefined`를 반환한다. `hasOwnProperty`나 `toString` 같은 메서드를 모든 객체에서 사용할 수 있는 이유가 바로 프로토타입 체인을 통해 `Object.prototype`에서 상속받기 때문이다.

### Q3. `call`, `apply`, `bind`의 차이점과 각각의 사용 사례를 설명해주세요.

세 메서드 모두 함수의 `this`를 명시적으로 지정한다. `call`은 인수를 개별적으로 전달하며 즉시 실행한다(`fn.call(obj, a, b)`). `apply`는 인수를 배열로 전달하며 즉시 실행한다(`fn.apply(obj, [a, b])`). `bind`는 `this`가 고정된 새 함수를 반환하며 즉시 실행하지 않는다(`const bound = fn.bind(obj)`). 사용 사례로, `call`은 유사 배열 객체에 배열 메서드를 빌려 쓸 때(`Array.prototype.slice.call(arguments)`), `apply`는 배열을 인수 목록으로 펼칠 때(스프레드 연산자 이전), `bind`는 이벤트 핸들러나 콜백에서 `this`가 소실되는 것을 방지할 때 주로 사용한다.

---

## 핵심 질문에 대한 답변

> **화살표 함수와 일반 함수의 `this` 차이**

일반 함수와 화살표 함수의 `this` 결정 방식은 근본적으로 다르다.

**일반 함수의 `this`는 호출 시점에 동적으로 결정된다.** 같은 함수라도 어떻게 호출하느냐에 따라 `this`가 달라진다. `obj.method()`로 호출하면 `obj`가 `this`이고, 같은 함수를 변수에 할당하여 단독 호출하면 `globalThis`(또는 strict mode에서 `undefined`)가 `this`가 된다. `call`, `apply`, `bind`로 명시적으로 지정할 수도 있고, `new`로 호출하면 새 객체가 `this`가 된다.

**화살표 함수는 자체 `this` 바인딩을 생성하지 않는다.** 대신 함수가 **선언된 위치**의 상위 스코프에서 `this`를 렉시컬하게 캡처한다. 이는 화살표 함수의 내부 슬롯 `[[ThisMode]]`가 `lexical`로 설정되기 때문이다. 한 번 캡처된 `this`는 `call`, `apply`, `bind`로도 변경할 수 없다.

이 차이가 실무에서 가장 크게 드러나는 상황은 **콜백 함수**다. 일반 함수를 콜백으로 전달하면 `this`가 원래 객체에서 분리되는 "암시적 바인딩 소실" 문제가 발생한다:

```js
const obj = {
  name: '팀',
  members: ['A', 'B'],
  show() {
    this.members.forEach(function(m) {
      console.log(this.name); // undefined — this가 obj에서 분리됨
    });
  }
};
```

화살표 함수를 사용하면 `show()` 메서드의 `this`(= `obj`)를 그대로 캡처하므로 이 문제가 해결된다:

```js
show() {
  this.members.forEach((m) => {
    console.log(this.name); // '팀' — 상위 스코프의 this 캡처
  });
}
```

반면 화살표 함수를 사용하면 안 되는 경우도 있다. 객체의 메서드를 화살표 함수로 정의하면 `this`가 객체가 아닌 상위 스코프(보통 전역)를 가리키게 된다. 프로토타입 메서드, 생성자 함수, `addEventListener`의 콜백(이벤트 타겟이 `this`여야 할 때)에서도 일반 함수를 사용해야 한다.