# Day 9 - JS: 이벤트 루프, 콜 스택, 마이크로/매크로 태스크 큐

> **핵심 질문:** 마이크로태스크와 매크로태스크의 실행 순서는 어떻게 결정되는가?

---

## 1. 왜 이벤트 루프가 필요한가?

JavaScript는 **싱글 스레드** 언어다. 한 번에 하나의 작업만 실행할 수 있다. 그런데 네트워크 요청, 타이머, 사용자 입력 같은 비동기 작업은 끊임없이 발생한다. 이벤트 루프는 이 싱글 스레드 환경에서 **비동기 작업을 효율적으로 처리하기 위한 런타임 메커니즘**이다.

---

## 2. 핵심 구성 요소

### 2.1 콜 스택 (Call Stack)

- 현재 실행 중인 함수들이 쌓이는 **LIFO(후입선출)** 자료구조
- 함수 호출 시 스택에 push, 실행 완료 시 pop
- 콜 스택이 비어야 다음 태스크를 처리할 수 있다

```
│ bar()    │ ← 현재 실행 중
│ foo()    │
│ main()   │
└──────────┘
```

> 📎 **CS Day 10 연결:** 콜 스택은 자료구조의 **스택(Stack)**, 태스크 큐는 **큐(Queue)** 의 실제 활용 사례다.

### 2.2 Web API / 브라우저 환경

- `setTimeout`, `fetch`, DOM 이벤트 리스너 등은 JS 엔진이 아닌 **브라우저(또는 Node.js)가 제공**
- 비동기 작업 완료 시 콜백을 적절한 큐에 등록한다

### 2.3 매크로태스크 큐 (Macrotask Queue)

| 소스 | 예시 |
|------|------|
| 타이머 | `setTimeout`, `setInterval` |
| I/O | 네트워크 응답, 파일 읽기 |
| UI 렌더링 | 이벤트 핸들러 (click, scroll 등) |
| 기타 | `setImmediate` (Node.js), `MessageChannel` |

### 2.4 마이크로태스크 큐 (Microtask Queue)

| 소스 | 예시 |
|------|------|
| Promise | `.then()`, `.catch()`, `.finally()` |
| DOM 감시 | `MutationObserver` |
| 명시적 등록 | `queueMicrotask()` |
| async/await | `await` 이후 코드 |

**마이크로태스크는 매크로태스크보다 항상 우선순위가 높다.**

---

## 3. 이벤트 루프 동작 순서

```
┌─────────────────────────────────────────────┐
│              이벤트 루프 한 사이클             │
│                                             │
│  ① 콜 스택이 비어있는지 확인                   │
│          ↓                                  │
│  ② 마이크로태스크 큐 전부 실행                  │
│     (큐가 빌 때까지 반복)                      │
│          ↓                                  │
│  ③ 렌더링 필요 시 수행                        │
│     (requestAnimationFrame 콜백 실행)         │
│          ↓                                  │
│  ④ 매크로태스크 큐에서 1개 꺼내 실행            │
│          ↓                                  │
│     ①로 돌아감                               │
└─────────────────────────────────────────────┘
```

### 핵심 규칙 정리

1. **콜 스택 비움** → 동기 코드가 모두 끝나야 비동기 콜백이 실행된다
2. **마이크로태스크 전부** → 마이크로태스크 큐가 완전히 빌 때까지 실행 (중간에 추가된 것도 포함)
3. **매크로태스크 1개** → 매크로태스크는 한 사이클에 딱 1개만 실행
4. **렌더링** → 브라우저가 필요하다고 판단하면 ②와 ④ 사이에 수행

---

## 4. requestAnimationFrame의 위치

`requestAnimationFrame(rAF)`은 매크로태스크도 마이크로태스크도 아니다.

```
마이크로태스크 전부 실행 → rAF 콜백 실행 → 렌더링(페인트) → 매크로태스크 1개
```

- rAF는 **다음 렌더링 직전**에 실행된다 (보통 16.6ms 간격, 60fps 기준)
- 애니메이션 로직은 `setTimeout`이 아닌 `rAF`에 넣어야 프레임 드랍을 방지할 수 있다

---

## 5. 블로킹 vs 논블로킹

| 구분 | 블로킹 | 논블로킹 |
|------|--------|----------|
| 동작 | 작업 완료까지 스레드 점유 | 작업을 위임하고 즉시 반환 |
| 예시 | `while(true)`, 무한 동기 루프 | `setTimeout`, `fetch`, `Promise` |
| 결과 | UI 멈춤, 이벤트 처리 불가 | UI 반응 유지 |

```js
// 블로킹 예시 - 절대 하지 말 것
const start = Date.now();
while (Date.now() < start + 5000) {} // 5초간 콜 스택 점유 → UI 멈춤

// 논블로킹 예시
setTimeout(() => console.log("5초 후"), 5000); // 즉시 반환, 브라우저가 타이머 관리
```

---

## 6. 단계별 실행 추적 예제

### 예제 1: 기본 순서

```js
console.log("1");

setTimeout(() => {
  console.log("2");
}, 0);

Promise.resolve().then(() => {
  console.log("3");
});

console.log("4");
```

#### 실행 추적

| 단계 | 동작 | 콜 스택 | 마이크로태스크 큐 | 매크로태스크 큐 |
|------|------|---------|-----------------|---------------|
| 1 | `console.log("1")` 실행 | `log("1")` | - | - |
| 2 | `setTimeout` 등록 | `setTimeout` | - | `cb: log("2")` |
| 3 | `Promise.then` 등록 | `Promise.then` | `cb: log("3")` | `cb: log("2")` |
| 4 | `console.log("4")` 실행 | `log("4")` | `cb: log("3")` | `cb: log("2")` |
| 5 | 콜 스택 비어짐 → 마이크로태스크 | `log("3")` | - | `cb: log("2")` |
| 6 | 마이크로태스크 큐 비어짐 → 매크로태스크 | `log("2")` | - | - |

#### 출력

```
1
4
3
2
```

---

### 예제 2: 마이크로태스크 안에서 마이크로태스크 추가

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => {
  console.log("C");
  Promise.resolve().then(() => console.log("D"));
});

console.log("E");
```

#### 실행 추적

| 단계 | 동작 | 출력 |
|------|------|------|
| 1 | 동기: `log("A")` | A |
| 2 | `setTimeout` → 매크로태스크 큐에 등록 | |
| 3 | `Promise.then` → 마이크로태스크 큐에 등록 | |
| 4 | 동기: `log("E")` | E |
| 5 | 콜 스택 비어짐 → 마이크로태스크 실행: `log("C")` | C |
| 6 | 마이크로태스크 내부에서 새 마이크로태스크 등록: `log("D")` | |
| 7 | 마이크로태스크 큐 아직 안 비었음 → `log("D")` 실행 | D |
| 8 | 마이크로태스크 큐 비어짐 → 매크로태스크: `log("B")` | B |

#### 출력

```
A
E
C
D
B
```

> **핵심:** 마이크로태스크 실행 중 추가된 마이크로태스크도 **같은 사이클에서 즉시 처리**된다.

---

### 예제 3: async/await와 혼합

```js
async function foo() {
  console.log("1");
  await Promise.resolve();
  console.log("2");
}

console.log("3");
foo();
console.log("4");
```

#### 실행 추적

| 단계 | 동작 | 설명 |
|------|------|------|
| 1 | `log("3")` | 동기 |
| 2 | `foo()` 호출 → `log("1")` | `await` 이전까지는 동기 실행 |
| 3 | `await Promise.resolve()` | 여기서 foo 일시 중단, `await` 이후 코드가 마이크로태스크로 등록 |
| 4 | `log("4")` | 동기 |
| 5 | 콜 스택 비어짐 → 마이크로태스크: `log("2")` | `await` 이후 재개 |

#### 출력

```
3
1
4
2
```

---

### 예제 4: 종합 (setTimeout + Promise + queueMicrotask + rAF)

```js
console.log("1");

setTimeout(() => console.log("2"), 0);

Promise.resolve().then(() => console.log("3"));

queueMicrotask(() => console.log("4"));

requestAnimationFrame(() => console.log("5"));

console.log("6");
```

#### 출력 (브라우저 환경)

```
1
6
3
4
5  ← 다음 렌더링 사이클 직전 (rAF)
2  ← 매크로태스크
```

> `3`과 `4`는 둘 다 마이크로태스크이므로 등록 순서대로 실행된다. `5`(rAF)는 렌더링 단계에서, `2`(setTimeout)는 매크로태스크 단계에서 실행된다.

---

## 7. 출력 예측 연습 문제

### 문제 1

```js
setTimeout(() => console.log("A"), 0);

Promise.resolve()
  .then(() => {
    console.log("B");
    setTimeout(() => console.log("C"), 0);
  })
  .then(() => console.log("D"));

console.log("E");
```

<details>
<summary>정답 보기</summary>

```
E
B
D
A
C
```

**풀이:**
1. 동기: `E`
2. 마이크로태스크: `B` → 내부에서 `setTimeout(C)` 매크로태스크 등록
3. `.then` 체이닝이므로 `D`도 마이크로태스크 → `D`
4. 매크로태스크 큐: `A` (먼저 등록됨) → `C`

</details>

---

### 문제 2

```js
async function a() {
  console.log("1");
  await b();
  console.log("2");
}

async function b() {
  console.log("3");
}

console.log("4");
a();
console.log("5");
```

<details>
<summary>정답 보기</summary>

```
4
1
3
5
2
```

**풀이:**
1. 동기: `4`
2. `a()` 호출 → 동기: `1`
3. `await b()` → `b()` 호출 → 동기: `3`
4. `await`에서 `a()` 일시 중단, `log("2")`가 마이크로태스크로 등록
5. 동기: `5`
6. 콜 스택 비어짐 → 마이크로태스크: `2`

</details>

---

### 문제 3

```js
console.log("start");

setTimeout(() => {
  console.log("timeout1");
  Promise.resolve().then(() => console.log("promise inside timeout"));
}, 0);

setTimeout(() => {
  console.log("timeout2");
}, 0);

Promise.resolve().then(() => console.log("promise1"));

console.log("end");
```

<details>
<summary>정답 보기</summary>

```
start
end
promise1
timeout1
promise inside timeout
timeout2
```

**풀이:**
1. 동기: `start`, `end`
2. 마이크로태스크: `promise1`
3. 매크로태스크 1개: `timeout1` → 내부에서 마이크로태스크 등록
4. 콜 스택 비어짐 → 마이크로태스크: `promise inside timeout`
5. 매크로태스크 1개: `timeout2`

> 매크로태스크 실행 후에도 마이크로태스크 큐를 확인한다는 점이 핵심이다.

</details>

---

## 8. 실무에서 자주 하는 실수

### ❌ setTimeout(fn, 0)이 "즉시" 실행된다는 착각

```js
setTimeout(() => console.log("나중"), 0);
Promise.resolve().then(() => console.log("먼저"));
// 출력: 먼저 → 나중
```

`setTimeout(fn, 0)`은 "0ms 후"가 아니라 **"다음 매크로태스크 사이클에"** 라는 의미다.

### ❌ 마이크로태스크 무한 루프

```js
// 절대 하지 말 것 - 브라우저가 멈춘다
function loop() {
  Promise.resolve().then(loop);
}
loop();
```

마이크로태스크가 계속 추가되면 매크로태스크와 렌더링에 도달하지 못해 **UI가 완전히 멈춘다.**

---

## 9. 한눈에 보는 우선순위 정리

```
동기 코드 (콜 스택)
    ↓
마이크로태스크 (Promise.then, queueMicrotask, MutationObserver)
    ↓
requestAnimationFrame
    ↓
렌더링 (Layout, Paint)
    ↓
매크로태스크 1개 (setTimeout, setInterval, I/O)
    ↓
다시 처음으로 ↑
```

---

## 10. 핵심 요약

| 항목 | 내용 |
|------|------|
| 콜 스택 | 동기 코드 실행, LIFO 구조 |
| 마이크로태스크 | Promise.then, queueMicrotask, MutationObserver — 콜 스택 비면 **전부** 실행 |
| 매크로태스크 | setTimeout, setInterval, I/O — 한 사이클에 **1개만** 실행 |
| rAF | 렌더링 직전 실행, 애니메이션에 사용 |
| 실행 순서 | 동기 → 마이크로 전부 → rAF → 렌더 → 매크로 1개 → 반복 |
| 블로킹 | 콜 스택을 오래 점유하면 UI 멈춤 |

---

## 📎 CS 연결

- **Day 10 (스택/큐):** 콜 스택 = Stack, 태스크 큐 = Queue — 오늘 배운 개념이 자료구조의 실전 적용 사례
- 이벤트 루프를 이해하면 **디바운스/스로틀**, **React의 배치 업데이트**, **Node.js 비동기 I/O** 등 후속 주제를 깊이 이해할 수 있다


---

## 면접 질문 & 답변

### Q1. 이벤트 루프의 동작 과정을 단계별로 설명해주세요.

이벤트 루프는 다음 순서로 반복된다. (1) **콜 스택 확인**: 현재 실행 중인 동기 코드가 모두 완료되어 콜 스택이 비어야 한다. (2) **마이크로태스크 큐 전부 실행**: `Promise.then`, `queueMicrotask`, `MutationObserver` 등의 콜백을 큐가 완전히 빌 때까지 실행한다. 실행 중 추가된 마이크로태스크도 같은 사이클에서 처리한다. (3) **렌더링**: 브라우저가 필요하다고 판단하면 `requestAnimationFrame` 콜백 실행 후 Layout, Paint를 수행한다. (4) **매크로태스크 1개 실행**: `setTimeout`, `setInterval`, I/O 콜백 중 하나를 꺼내 실행한다. 이후 다시 (1)로 돌아간다. 핵심은 마이크로태스크가 매크로태스크보다 항상 우선하며, 매크로태스크는 한 사이클에 1개만 실행된다는 점이다.

### Q2. 마이크로태스크와 매크로태스크의 차이점과 각각의 예시를 말해주세요.

**마이크로태스크**는 현재 실행 중인 태스크가 끝난 직후, 다음 매크로태스크 전에 실행되는 높은 우선순위의 작업이다. `Promise.then/catch/finally`, `queueMicrotask()`, `MutationObserver`, `await` 이후 코드가 해당된다. **매크로태스크**는 이벤트 루프의 각 사이클에서 하나씩 처리되는 일반적인 비동기 작업이다. `setTimeout`, `setInterval`, `setImmediate`(Node.js), I/O 콜백, UI 이벤트 핸들러가 해당된다. 가장 중요한 차이는 마이크로태스크 큐는 **전부** 비울 때까지 실행하지만, 매크로태스크는 한 사이클에 **1개만** 실행한다는 점이다.

### Q3. `setTimeout(fn, 0)`이 즉시 실행되지 않는 이유를 설명해주세요.

`setTimeout(fn, 0)`의 `0`은 "0ms 후 즉시 실행"이 아니라 "가능한 빨리 매크로태스크 큐에 등록"이라는 의미다. 콜백은 매크로태스크 큐에 들어가므로, 현재 콜 스택의 동기 코드가 모두 완료되고, 마이크로태스크 큐가 완전히 비워진 후에야 실행된다. 따라서 `Promise.resolve().then(fn)`보다 항상 늦게 실행된다. 또한 브라우저는 중첩된 `setTimeout`에 대해 최소 4ms의 지연을 강제하는 사양이 있어, 실제로는 0ms보다 더 늦게 실행될 수 있다.

---

## 핵심 질문에 대한 답변

> **마이크로태스크와 매크로태스크의 실행 순서는 어떻게 결정되는가?**

이벤트 루프에서 마이크로태스크와 매크로태스크의 실행 순서는 명확한 규칙을 따른다.

**기본 원칙:** 콜 스택이 비어지면 이벤트 루프는 먼저 **마이크로태스크 큐를 전부** 비운 후, **매크로태스크를 1개** 실행한다. 매크로태스크 1개가 끝나면 다시 마이크로태스크 큐를 확인하여 전부 비우고, 그 다음 매크로태스크 1개를 실행하는 과정을 반복한다.

**구체적인 실행 순서:**

1. 전역 스크립트(동기 코드)가 실행되어 콜 스택이 비워진다.
2. 마이크로태스크 큐에 있는 모든 콜백을 순서대로 실행한다. 이 과정에서 새로운 마이크로태스크가 추가되면 그것도 같은 사이클에서 처리한다. 큐가 완전히 빌 때까지 계속한다.
3. 브라우저가 렌더링이 필요하다고 판단하면 `requestAnimationFrame` 콜백을 실행하고 화면을 갱신한다.
4. 매크로태스크 큐에서 가장 오래된 태스크 1개를 꺼내 실행한다.
5. 해당 매크로태스크 실행이 끝나면 다시 2번으로 돌아간다.

**이 순서가 중요한 이유:**

마이크로태스크가 항상 우선하므로, `Promise.then` 콜백은 `setTimeout` 콜백보다 반드시 먼저 실행된다. 이는 `setTimeout(fn, 0)`과 `Promise.resolve().then(fn)`을 동시에 등록했을 때 항상 Promise 콜백이 먼저 실행되는 이유다.

또한 마이크로태스크 내부에서 새 마이크로태스크를 계속 추가하면 매크로태스크와 렌더링에 도달하지 못해 UI가 멈추는 문제가 발생할 수 있다. 이것이 마이크로태스크 무한 루프가 위험한 이유다.

매크로태스크 실행 후에도 마이크로태스크 큐를 확인한다는 점도 중요하다. `setTimeout` 콜백 내부에서 `Promise.then`을 등록하면, 다음 `setTimeout` 콜백 전에 해당 Promise 콜백이 먼저 실행된다.