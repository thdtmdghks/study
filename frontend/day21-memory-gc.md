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

---

## 면접 질문 & 답변

### Q1. JavaScript의 가비지 컬렉션은 어떤 알고리즘으로 동작하나요?

현대 브라우저(V8 등)는 **Mark & Sweep** 알고리즘을 사용합니다. 루트(window, 전역 변수, 콜 스택)에서 시작하여 도달 가능한 모든 객체를 Mark하고, Mark되지 않은 객체를 Sweep(해제)합니다. 과거의 Reference Counting 방식은 순환 참조 문제가 있었지만, Mark & Sweep은 루트에서 도달 불가능하면 순환 참조도 해제합니다. 추가로 V8은 **Generational GC**를 적용하여 Young Generation(Minor GC, 자주/빠르게)과 Old Generation(Major GC, 드물게/느리게)으로 힙을 나눠 효율을 높입니다.

### Q2. 프론트엔드에서 흔히 발생하는 메모리 누수 패턴과 해결법을 설명해주세요.

대표적으로 5가지가 있습니다. (1) **전역 변수**: `var`/`let`/`const` 없이 선언하면 전역에 할당되므로 strict mode를 사용합니다. (2) **타이머/콜백 미정리**: `setInterval`을 컴포넌트 언마운트 시 `clearInterval`로 정리합니다. (3) **분리된 DOM 참조**: DOM 노드를 제거해도 JS 변수가 참조를 유지하면 해제되지 않으므로 `null`로 참조를 끊습니다. (4) **클로저**: 사용하지 않는 큰 데이터가 클로저 스코프에 유지될 수 있습니다. (5) **이벤트 리스너 미정리**: `removeEventListener`나 `AbortController`로 일괄 정리합니다.

### Q3. WeakMap과 Map의 차이점은 무엇이고, WeakMap은 언제 사용하나요?

**Map**은 키에 대한 강한 참조를 유지하여 키 객체가 다른 곳에서 참조되지 않아도 GC되지 않습니다. **WeakMap**은 키에 대한 약한 참조를 유지하여 키 객체가 다른 곳에서 참조되지 않으면 GC 대상이 됩니다. WeakMap은 키로 객체만 사용 가능하고, 열거(`keys()`, `forEach()`)가 불가능합니다. 주로 **객체에 메타데이터를 연결하는 캐시**에 사용합니다. 예를 들어 DOM 노드에 추가 데이터를 연결할 때, 노드가 제거되면 캐시 엔트리도 자동으로 GC되어 메모리 누수를 방지합니다.

---

## 핵심 질문에 대한 답변

> **프론트엔드 메모리 누수 패턴과 탐지 방법**

프론트엔드에서 메모리 누수는 더 이상 필요하지 않은 객체가 GC되지 못하고 힙에 계속 남아있는 현상입니다.

**주요 누수 패턴:**

1. **전역 변수 오염**: `var`/`let`/`const` 없이 변수를 선언하면 `window` 객체에 할당되어 앱 생명주기 동안 해제되지 않습니다. `"use strict"` 모드로 방지합니다.

2. **타이머/인터벌 미정리**: `setInterval`이나 `setTimeout`의 콜백이 외부 변수를 참조하면, 타이머가 정리되지 않는 한 해당 변수도 GC되지 않습니다. React에서는 `useEffect`의 클린업 함수에서 `clearInterval`을 호출해야 합니다.

3. **분리된 DOM 참조(Detached DOM)**: DOM 노드를 `remove()`로 제거해도 JS 변수가 해당 노드를 참조하고 있으면 메모리에 남습니다. 참조 변수를 `null`로 설정하여 해결합니다.

4. **클로저에 의한 의도치 않은 참조 유지**: 클로저가 사용하지 않는 외부 변수까지 스코프에 유지할 수 있습니다. 특히 `eval()` 사용 시 엔진 최적화가 불가능해져 누수 가능성이 높아집니다.

5. **이벤트 리스너 미정리**: SPA에서 페이지 전환 시 `window`나 `document`에 등록한 리스너를 제거하지 않으면 콜백과 참조하는 모든 변수가 유지됩니다. `AbortController`를 활용하면 여러 리스너를 한 번에 정리할 수 있습니다.

**탐지 방법:**

1. **Performance Monitor**: DevTools의 Performance Monitor에서 JS Heap Size 추이를 관찰합니다. 특정 작업을 반복했을 때 메모리가 계속 증가하면 누수를 의심합니다.

2. **Heap Snapshot 비교**: Memory 탭에서 작업 전후 Heap Snapshot을 촬영하고 Comparison 뷰로 비교합니다. 증가한 객체의 Retained Size를 확인하고, Retainers 패널에서 해당 객체를 참조하는 체인을 추적하여 누수 원인을 찾습니다.

3. **Allocation Timeline**: Memory 탭에서 Allocation instrumentation on timeline을 선택하여 녹화합니다. 파란 막대(할당 후 유지된 메모리)가 지속적으로 쌓이면 누수입니다.

실무에서는 "작업 반복 → 메모리 증가 확인 → Heap Snapshot 비교 → Retainers 추적 → 코드 수정" 순서로 체계적으로 접근하는 것이 효과적입니다.