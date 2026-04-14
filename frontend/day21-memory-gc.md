# Day 21: 브라우저 메모리 관리와 가비지 컬렉션

## 핵심 질문
> **프론트엔드에서 흔한 메모리 누수 패턴과 탐지 방법은?**

---

## 1. 메모리 생명주기

```
할당(Allocate) → 사용(Use) → 해제(Release)
```

### 1-1. 할당

```js
// 원시값 — 스택에 할당
const num = 42;
const str = "hello";

// 객체 — 힙에 할당
const obj = { name: "Kiro" };
const arr = [1, 2, 3];

// 함수도 객체이므로 힙에 할당
function greet() { return "hi"; }
```

### 1-2. 사용

```js
console.log(obj.name); // 읽기
obj.name = "New";      // 쓰기
```

### 1-3. 해제

JavaScript는 **가비지 컬렉터(GC)**가 자동으로 해제를 담당한다. 개발자가 직접 `free()`를 호출하지 않는다. 하지만 GC가 모든 것을 완벽히 처리하지는 못하기 때문에 메모리 누수가 발생한다.

---

## 2. 가비지 컬렉션(GC) 알고리즘

### 2-1. Reference Counting (레거시)

참조 횟수가 0이 되면 해제한다. **순환 참조** 문제가 있어 현대 브라우저에서는 사용하지 않는다.

```js
function circular() {
  const a = {};
  const b = {};
  a.ref = b;
  b.ref = a;
  // 함수 종료 후에도 서로 참조 → 해제 안 됨
}
```

### 2-2. Mark & Sweep (현대 브라우저)

**루트(root)**에서 도달 가능한(reachable) 객체만 살리고, 나머지를 해제한다.

```
1. 루트(window, 전역 변수, 콜 스택)에서 시작
2. 도달 가능한 모든 객체를 "Mark"
3. Mark되지 않은 객체를 "Sweep"(해제)
```

- 루트: `window`, 현재 실행 중인 함수의 지역 변수, 전역 변수
- 순환 참조도 루트에서 도달 불가능하면 해제됨

### 2-3. Generational GC

V8 엔진은 힙을 **Young Generation**과 **Old Generation**으로 나눈다.

| 영역 | 특징 | GC 방식 |
|------|------|---------|
| Young Generation | 새로 생성된 객체, 크기 작음 | Minor GC (Scavenge) — 자주, 빠르게 |
| Old Generation | 오래 살아남은 객체 | Major GC (Mark-Sweep-Compact) — 드물게, 느리게 |

- 대부분의 객체는 생성 직후 사라진다 (**세대 가설**)
- Young에서 살아남은 객체는 Old로 승격(promotion)

---

## 3. 메모리 누수 패턴 5가지

### 패턴 1: 전역 변수

```js
function handler() {
  leaked = "이 변수는 전역"; // var/let/const 없이 선언
}

// 해결: strict mode 사용
"use strict";
```

### 패턴 2: 타이머/콜백 미정리

```js
// 누수: 컴포넌트 제거 후에도 타이머가 계속 실행
const id = setInterval(() => {
  document.getElementById("status").textContent = Date.now();
}, 1000);

// 해결
clearInterval(id);
```

React 예시:

```jsx
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(id); // cleanup
}, []);
```

### 패턴 3: 분리된 DOM 참조 (Detached DOM)

```js
const elements = {};

function setup() {
  elements.button = document.getElementById("myBtn");
}

function teardown() {
  document.getElementById("myBtn").remove();
  // elements.button이 여전히 DOM 노드를 참조 → 메모리 해제 안 됨
}

// 해결: 참조도 함께 제거
function teardownFixed() {
  document.getElementById("myBtn").remove();
  elements.button = null;
}
```

### 패턴 4: 클로저

```js
function outer() {
  const bigData = new Array(1000000).fill("x");
  return function inner() {
    // bigData를 사용하지 않지만, 클로저 스코프에 유지될 수 있음
    console.log("inner called");
  };
  // eval() 사용 시 엔진 최적화 불가 → 누수 가능
}
```

### 패턴 5: 이벤트 리스너 미정리

```js
// 누수
window.addEventListener("resize", handleResize);

// 해결
window.removeEventListener("resize", handleResize);
```

`AbortController`를 활용한 일괄 정리:

```js
const controller = new AbortController();
window.addEventListener("resize", handleResize, { signal: controller.signal });
window.addEventListener("scroll", handleScroll, { signal: controller.signal });

// 한 번에 모든 리스너 제거
controller.abort();
```

---

## 4. WeakRef, WeakMap, WeakSet

### 4-1. WeakMap

키가 **약한 참조**로 유지되어, 키 객체가 다른 곳에서 참조되지 않으면 GC 대상이 된다.

```js
const cache = new WeakMap();

function process(obj) {
  if (cache.has(obj)) return cache.get(obj);
  const result = obj.value * 2;
  cache.set(obj, result);
  return result;
}

let data = { value: 21 };
process(data);
data = null; // data가 GC되면 캐시 엔트리도 자동 제거
```

| 특징 | Map | WeakMap |
|------|-----|---------|
| 키 타입 | 모든 값 | 객체만 |
| 열거 가능 | O (`keys()`, `forEach()`) | X |
| GC 대상 | X (강한 참조) | O (약한 참조) |

### 4-2. WeakSet

```js
const visited = new WeakSet();

function track(obj) {
  if (visited.has(obj)) return;
  visited.add(obj);
}
```

### 4-3. WeakRef

```js
let target = { data: "important" };
const ref = new WeakRef(target);

console.log(ref.deref()); // { data: "important" }
target = null;
// GC 이후
console.log(ref.deref()); // undefined
```

### 4-4. FinalizationRegistry

```js
const registry = new FinalizationRegistry((value) => {
  console.log(`${value} 가 GC되었습니다`);
});

let obj = { name: "temp" };
registry.register(obj, "temp 객체");
obj = null; // GC 후 콜백 실행
```

> ⚠️ `FinalizationRegistry`와 `WeakRef`는 GC 타이밍이 보장되지 않으므로, 핵심 로직에 의존하면 안 된다.

---

## 5. DevTools Memory 탭 활용

### 5-1. Heap Snapshot

1. DevTools → Memory → **Heap snapshot** 선택
2. 작업 전 스냅샷 촬영
3. 의심되는 작업 수행
4. 작업 후 스냅샷 촬영
5. **Comparison** 뷰로 두 스냅샷 비교 → 증가한 객체 확인

주요 컬럼:
- **Shallow Size**: 객체 자체의 크기
- **Retained Size**: 객체가 GC되면 해제될 총 크기

### 5-2. Allocation Timeline

1. Memory → **Allocation instrumentation on timeline** 선택
2. 녹화 시작 → 작업 수행 → 녹화 중지
3. 파란 막대: 할당 후 유지된 메모리 (누수 의심)
4. 회색 막대: 할당 후 해제된 메모리

### 5-3. 실전 탐지 흐름

```
1. Performance Monitor에서 JS Heap Size 추이 관찰
2. 특정 작업 반복 후 메모리가 계속 증가하면 누수 의심
3. Heap Snapshot 비교로 어떤 객체가 증가했는지 확인
4. Retainers 패널에서 해당 객체를 참조하는 체인 추적
5. 코드에서 참조를 끊거나 정리 로직 추가
```

---

## 핵심 정리

| 개념 | 요약 |
|------|------|
| 메모리 생명주기 | 할당 → 사용 → 해제 |
| Mark & Sweep | 루트에서 도달 불가능한 객체 해제 |
| Generational GC | Young/Old 세대 분리, 세대 가설 기반 |
| 5대 누수 패턴 | 전역 변수, 타이머, DOM 참조, 클로저, 이벤트 리스너 |
| WeakMap/WeakRef | 약한 참조로 GC 허용, 캐시에 적합 |
| DevTools | Heap Snapshot 비교 + Allocation Timeline |

---

## 실습 과제

1. 의도적으로 메모리 누수를 만들고, DevTools Heap Snapshot으로 탐지해보기
2. `WeakMap`을 사용한 캐시와 `Map`을 사용한 캐시의 메모리 차이를 비교해보기
3. `AbortController`로 이벤트 리스너를 일괄 정리하는 유틸 함수 작성하기
