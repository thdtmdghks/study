# Day 12 - JS: ES6+ — 구조분해, 스프레드, 이터레이터, 제너레이터

## 핵심 질문

> **이터레이터/제너레이터는 어떤 문제를 해결하는가?**
>
> 이터레이터는 **다양한 자료구조를 하나의 통일된 순회 프로토콜**로 접근할 수 있게 해준다. 제너레이터는 여기에 **지연 평가(lazy evaluation)** 를 더해, 무한 시퀀스나 대용량 데이터를 메모리 폭발 없이 한 번에 하나씩 처리할 수 있게 한다. 또한 함수 실행을 중간에 멈추고 재개할 수 있어 비동기 흐름 제어의 기반이 된다.

---

## 1. 구조분해 할당 (Destructuring Assignment)

### 1-1. 배열 구조분해

```js
const [a, b, c] = [1, 2, 3];
// a=1, b=2, c=3

// 요소 건너뛰기
const [first, , third] = [10, 20, 30];
// first=10, third=30

// 기본값
const [x = 5, y = 10] = [1];
// x=1, y=10

// 변수 교환
let p = 1, q = 2;
[p, q] = [q, p]; // p=2, q=1
```

### 1-2. 객체 구조분해

```js
const user = { name: '철수', age: 25, city: '서울' };

// 기본
const { name, age } = user;

// 변수명 변경 (rename)
const { name: userName, age: userAge } = user;

// 기본값
const { country = '한국' } = user;
```

### 1-3. 중첩 구조분해

```js
const data = {
  user: { name: '영희', scores: [90, 85, 92] }
};

const {
  user: {
    name,
    scores: [first, ...rest]
  }
} = data;
// name='영희', first=90, rest=[85, 92]
```

### 1-4. 함수 파라미터 구조분해

```js
function createUser({ name, age = 20, role = 'user' }) {
  return { name, age, role };
}

createUser({ name: '민수' });
// { name: '민수', age: 20, role: 'user' }
```

---

## 2. 스프레드 연산자와 Rest 파라미터

### 2-1. 배열 스프레드

```js
const arr1 = [1, 2];
const arr2 = [3, 4];
const merged = [...arr1, ...arr2]; // [1, 2, 3, 4]

// 배열 복사 (얕은 복사)
const copy = [...arr1];
```

### 2-2. 객체 스프레드

```js
const defaults = { theme: 'light', lang: 'ko' };
const userPref = { theme: 'dark' };

const config = { ...defaults, ...userPref };
// { theme: 'dark', lang: 'ko' } — 뒤의 값이 덮어씀
```

### 2-3. Rest 파라미터

```js
function sum(first, ...nums) {
  return nums.reduce((acc, n) => acc + n, first);
}
sum(1, 2, 3, 4); // 10
```

### 2-4. 얕은 복사 vs 깊은 복사

```js
const original = { a: 1, nested: { b: 2 } };

// 얕은 복사 — nested는 같은 참조
const shallow = { ...original };
shallow.nested.b = 99;
console.log(original.nested.b); // 99 (원본도 변경됨!)

// 깊은 복사 — structuredClone (모던 브라우저/Node 17+)
const deep = structuredClone(original);
deep.nested.b = 0;
console.log(original.nested.b); // 99 (원본 영향 없음)
```

> **주의:** `structuredClone`은 함수, DOM 노드, Symbol 등은 복사할 수 없다. 이런 경우 재귀 복사나 라이브러리를 사용해야 한다.

---

## 3. 이터레이터 프로토콜

### 3-1. 이터레이터란?

`{ next() }` 메서드를 가진 객체로, 호출할 때마다 `{ value, done }` 형태를 반환한다.

**이터러블(iterable)** 은 `Symbol.iterator` 메서드를 가진 객체로, 이터레이터를 반환한다.

```js
const arr = [10, 20, 30];
const iter = arr[Symbol.iterator]();

iter.next(); // { value: 10, done: false }
iter.next(); // { value: 20, done: false }
iter.next(); // { value: 30, done: false }
iter.next(); // { value: undefined, done: true }
```

### 3-2. for...of와 이터러블

`for...of`는 이터러블 프로토콜을 따르는 모든 객체에 사용 가능하다.

```js
// 내장 이터러블: Array, String, Map, Set
for (const char of '안녕') {
  console.log(char); // '안', '녕'
}

for (const [key, val] of new Map([['a', 1], ['b', 2]])) {
  console.log(key, val);
}
```

### 3-3. 커스텀 이터러블

```js
const range = {
  from: 1,
  to: 5,
  [Symbol.iterator]() {
    let current = this.from;
    const last = this.to;
    return {
      next() {
        return current <= last
          ? { value: current++, done: false }
          : { done: true };
      }
    };
  }
};

for (const n of range) console.log(n); // 1, 2, 3, 4, 5
console.log([...range]); // [1, 2, 3, 4, 5]
```

---

## 4. 제너레이터 (Generator)

### 4-1. 기본 문법

`function*`으로 선언하며, `yield`로 값을 하나씩 내보낸다. 호출 시 이터레이터를 반환한다.

```js
function* count(start, end) {
  for (let i = start; i <= end; i++) {
    yield i;
  }
}

const gen = count(1, 3);
gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
gen.next(); // { value: undefined, done: true }
```

### 4-2. 지연 평가 (Lazy Evaluation)

제너레이터는 값을 요청할 때만 계산하므로 **무한 시퀀스**도 표현 가능하다.

```js
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

// 처음 5개만 가져오기
const fib = fibonacci();
const first5 = Array.from({ length: 5 }, () => fib.next().value);
// [0, 1, 1, 2, 3]
```

### 4-3. yield*로 위임

```js
function* inner() {
  yield 'a';
  yield 'b';
}

function* outer() {
  yield 1;
  yield* inner(); // inner 제너레이터에 위임
  yield 2;
}

console.log([...outer()]); // [1, 'a', 'b', 2]
```

### 4-4. 비동기 제너레이터

`for await...of`와 함께 비동기 데이터 스트림을 순회할 수 있다.

```js
async function* fetchPages(baseUrl, totalPages) {
  for (let i = 1; i <= totalPages; i++) {
    const res = await fetch(`${baseUrl}?page=${i}`);
    yield await res.json();
  }
}

// 사용
(async () => {
  for await (const page of fetchPages('/api/items', 3)) {
    console.log(page);
  }
})();
```

---

## 5. 기타 ES6+ 주요 문법

### 5-1. 옵셔널 체이닝 (`?.`)

중첩 객체에서 안전하게 프로퍼티에 접근한다. 중간에 `null`/`undefined`가 있으면 `undefined`를 반환한다.

```js
const user = { profile: { address: { city: '서울' } } };

console.log(user.profile?.address?.city);   // '서울'
console.log(user.profile?.phone?.number);   // undefined (에러 없음)

// 메서드 호출
user.greet?.(); // user.greet가 없으면 undefined
```

### 5-2. Nullish Coalescing (`??`)

`null` 또는 `undefined`일 때만 기본값을 적용한다. `||`와 달리 `0`, `''`, `false`는 유효한 값으로 취급한다.

```js
const count = 0;
console.log(count || 10);  // 10 (0이 falsy)
console.log(count ?? 10);  // 0  (null/undefined만 체크)
```

### 5-3. 논리적 할당 연산자

```js
let a = null;
a ??= '기본값';  // a가 null/undefined면 할당 → '기본값'

let b = '';
b ||= '대체값';  // b가 falsy면 할당 → '대체값'

let c = 1;
c &&= c * 2;    // c가 truthy면 할당 → 2
```

### 5-4. 유용한 배열 메서드 (ES2022+)

```js
const arr = [1, 2, 3, 4, 5];

// at() — 음수 인덱스 지원
arr.at(-1); // 5

// findLast / findLastIndex
arr.findLast(n => n % 2 === 0);      // 4
arr.findLastIndex(n => n % 2 === 0); // 3

// toSorted, toReversed, with — 원본 불변
arr.toSorted((a, b) => b - a); // [5, 4, 3, 2, 1] (arr 변경 없음)
arr.toReversed();               // [5, 4, 3, 2, 1]
arr.with(0, 99);                // [99, 2, 3, 4, 5]

// Object.groupBy (ES2024)
const items = [
  { name: '사과', type: '과일' },
  { name: '당근', type: '채소' },
  { name: '바나나', type: '과일' },
];
Object.groupBy(items, item => item.type);
// { 과일: [{name:'사과',...}, {name:'바나나',...}], 채소: [{name:'당근',...}] }
```

---

## 6. 핵심 정리

| 개념 | 핵심 포인트 |
|------|------------|
| 구조분해 | 배열은 순서, 객체는 키 기반. 기본값·중첩·rename 가능 |
| 스프레드 | 얕은 복사. 깊은 복사는 `structuredClone` 사용 |
| Rest 파라미터 | 나머지 인자를 배열로 수집. 항상 마지막에 위치 |
| 이터레이터 | `Symbol.iterator` + `next()` → 통일된 순회 프로토콜 |
| 제너레이터 | `function*` + `yield` → 지연 평가, 무한 시퀀스, 비동기 스트림 |
| `?.` / `??` | 안전한 접근 + null/undefined 전용 기본값 |
| 논리적 할당 | `??=`, `||=`, `&&=` — 조건부 할당을 간결하게 |

---

## 7. 실습 과제

1. **커스텀 이터러블 만들기:** 주어진 시작·끝·간격(step)으로 숫자를 생성하는 `rangeWithStep` 이터러블을 구현하라.
2. **제너레이터 파이프라인:** 무한 자연수 제너레이터 → 짝수 필터 제너레이터 → 처음 10개 수집하는 파이프라인을 구성하라.
3. **깊은 병합 함수:** 스프레드 연산자의 얕은 복사 한계를 이해하고, 중첩 객체를 재귀적으로 병합하는 `deepMerge` 함수를 작성하라.
4. **안전한 데이터 접근:** 옵셔널 체이닝과 nullish coalescing을 활용하여 불완전한 API 응답 객체에서 안전하게 값을 추출하는 유틸리티 함수를 작성하라.


---

## 면접 질문 & 답변

### Q1. 구조분해 할당에서 배열과 객체의 차이점, 그리고 기본값과 rename은 어떻게 사용하나요?

배열 구조분해는 **순서(인덱스)** 기반으로 값을 추출하고, 객체 구조분해는 **키 이름** 기반으로 추출한다. 배열에서는 `const [a, , c] = [1, 2, 3]`처럼 쉼표로 요소를 건너뛸 수 있고, 객체에서는 `const { name: userName } = obj`처럼 콜론으로 변수명을 변경(rename)할 수 있다. 기본값은 추출한 값이 `undefined`일 때 적용되며, 배열은 `const [x = 5] = []`, 객체는 `const { age = 20 } = {}`처럼 `=`로 지정한다. 함수 파라미터에서도 `function fn({ name, role = 'user' })`처럼 구조분해와 기본값을 함께 사용하여 가독성 높은 API를 설계할 수 있다.

### Q2. 스프레드 연산자로 객체를 복사할 때 주의할 점은 무엇인가요?

스프레드 연산자(`...`)는 **얕은 복사(shallow copy)** 만 수행한다. 1단계 프로퍼티는 독립적으로 복사되지만, 중첩된 객체나 배열은 **참조만 복사**되므로 원본과 복사본이 같은 중첩 객체를 공유한다. 복사본의 중첩 객체를 수정하면 원본도 변경된다. 깊은 복사가 필요하면 `structuredClone()`(모던 브라우저/Node 17+)을 사용한다. 다만 `structuredClone`은 함수, DOM 노드, Symbol을 복사할 수 없으므로 이런 경우 재귀 복사나 라이브러리를 사용해야 한다. 또한 객체 스프레드에서 동일 키가 있으면 뒤의 값이 덮어쓰므로, `{ ...defaults, ...userPref }` 패턴으로 기본값과 사용자 설정을 병합할 수 있다.

### Q3. 제너레이터의 지연 평가(lazy evaluation)란 무엇이고, 어떤 상황에서 유용한가요?

지연 평가란 값을 미리 모두 계산하지 않고 **요청할 때마다 하나씩 계산**하는 방식이다. 제너레이터는 `yield`에서 실행을 멈추고 `next()`가 호출될 때 다음 `yield`까지만 실행하므로 자연스럽게 지연 평가를 구현한다. 이 덕분에 무한 피보나치 수열 같은 **무한 시퀀스**를 메모리 폭발 없이 표현할 수 있고, 대용량 데이터를 한 번에 메모리에 올리지 않고 한 건씩 처리할 수 있다. 실무에서는 페이지네이션된 API 응답을 `async function*`으로 순회하거나, 대용량 파일을 청크 단위로 읽는 스트림 처리, 복잡한 데이터 변환 파이프라인 구성 등에 활용된다.

---

## 핵심 질문에 대한 답변

> **이터레이터/제너레이터가 해결하는 문제**

이터레이터와 제너레이터는 각각 다른 문제를 해결하며, 함께 사용할 때 시너지가 극대화된다.

**이터레이터가 해결하는 문제: 순회 프로토콜의 통일**

이터레이터 이전에는 배열은 인덱스로, 객체는 `for...in`으로, Map/Set은 각자의 방식으로 순회해야 했다. 이터레이터 프로토콜(`Symbol.iterator` + `next()`)은 이 다양한 자료구조를 **하나의 통일된 인터페이스**로 순회할 수 있게 해준다. `for...of`, 스프레드 연산자(`...`), 구조분해 할당, `Promise.all` 등이 모두 이터러블 프로토콜을 기반으로 동작한다. 커스텀 자료구조도 `Symbol.iterator`만 구현하면 이 모든 문법과 호환된다.

**제너레이터가 해결하는 문제: 지연 평가와 실행 제어**

제너레이터는 세 가지 핵심 문제를 해결한다.

첫째, **지연 평가(Lazy Evaluation)** 다. 일반 함수는 모든 결과를 한 번에 계산하여 배열로 반환해야 하므로, 무한 시퀀스를 표현할 수 없고 대용량 데이터는 메모리를 과도하게 사용한다. 제너레이터는 `yield`로 값을 하나씩 내보내므로 무한 피보나치 수열도 메모리 걱정 없이 표현할 수 있고, 필요한 만큼만 소비할 수 있다.

둘째, **이터레이터 구현의 간소화**다. 커스텀 이터러블을 직접 구현하려면 `Symbol.iterator` 메서드, 상태 관리 변수, `next()` 메서드를 모두 수동으로 작성해야 한다. 제너레이터는 `function*`과 `yield`만으로 동일한 이터레이터를 훨씬 간결하게 만들 수 있다.

셋째, **비동기 데이터 스트림 처리**다. `async function*`(비동기 제너레이터)와 `for await...of`를 결합하면 페이지네이션된 API 응답, WebSocket 메시지, 파일 스트림 등을 순차적으로 깔끔하게 처리할 수 있다. 각 청크를 `yield`하고 소비자가 `for await...of`로 순회하는 패턴은 복잡한 콜백이나 수동 상태 관리를 제거해준다.