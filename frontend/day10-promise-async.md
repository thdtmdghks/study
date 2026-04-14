# Day 10 - JS: Promise, async/await, 에러 핸들링, fetch API 기초

## 핵심 질문

> **async/await에서 에러 처리를 제대로 하지 않으면 어떤 문제가 발생하는가?**
>
> reject된 Promise가 어디에서도 catch되지 않으면 **Unhandled Promise Rejection**이 발생한다. Node.js에서는 프로세스가 종료될 수 있고, 브라우저에서는 콘솔 에러가 출력되며 후속 로직이 실행되지 않는다. 더 심각한 문제는 에러가 **조용히 무시**되어 디버깅이 극도로 어려워지고, 앱이 비정상 상태에서 계속 동작하는 것이다.

---

## 1. 콜백 지옥 (Callback Hell)

비동기 작업을 콜백으로 중첩하면 코드가 수평으로 깊어지는 문제가 발생한다.

```js
getUser(id, (user) => {
  getOrders(user.id, (orders) => {
    getOrderDetail(orders[0].id, (detail) => {
      console.log(detail); // 계속 깊어짐
    });
  });
});
```

**문제점:**
- 가독성 저하 (들여쓰기 지옥)
- 에러 처리가 각 콜백마다 필요 → 누락 가능성 높음
- 흐름 제어(병렬, 순차 실행)가 매우 어려움

이 문제를 해결하기 위해 **Promise**가 도입되었다.

---

## 2. Promise

### 2.1 Promise의 3가지 상태

```
pending (대기) → fulfilled (이행) 또는 rejected (거부)
```

| 상태 | 설명 | 전환 조건 |
|------|------|-----------|
| `pending` | 초기 상태, 아직 결과 없음 | 생성 직후 |
| `fulfilled` | 작업 성공 | `resolve()` 호출 |
| `rejected` | 작업 실패 | `reject()` 호출 |

> 한 번 fulfilled 또는 rejected로 전환되면 **다시 변경 불가** (settled 상태).

```js
const promise = new Promise((resolve, reject) => {
  const success = true;
  if (success) resolve("완료");
  else reject(new Error("실패"));
});
```

### 2.2 then / catch / finally

```js
promise
  .then((result) => console.log(result))   // fulfilled일 때
  .catch((error) => console.error(error))  // rejected일 때
  .finally(() => console.log("항상 실행")); // 성공/실패 무관
```

- `then`은 새로운 Promise를 반환 → 체이닝 가능
- `catch`는 `.then(null, onRejected)`의 축약형
- `finally`는 인자를 받지 않으며, 결과를 그대로 통과시킴

### 2.3 Promise 체이닝

```js
fetch("/api/user")
  .then((res) => res.json())
  .then((user) => fetch(`/api/orders/${user.id}`))
  .then((res) => res.json())
  .then((orders) => console.log(orders))
  .catch((err) => console.error("체인 어디서든 에러 캐치:", err));
```

체인 중간에서 발생한 에러는 가장 가까운 `.catch()`로 전파된다.

### 2.4 Promise 정적 메서드

#### Promise.all — 모두 성공해야 성공

```js
const results = await Promise.all([
  fetch("/api/a").then((r) => r.json()),
  fetch("/api/b").then((r) => r.json()),
]);
// 하나라도 reject되면 전체가 reject
```

#### Promise.allSettled — 성공/실패 상관없이 모두 완료 대기

```js
const results = await Promise.allSettled([
  fetch("/api/a"),
  fetch("/api/fail"),
]);
// [{ status: "fulfilled", value: ... }, { status: "rejected", reason: ... }]
```

#### Promise.race — 가장 먼저 settled된 결과 반환

```js
const fastest = await Promise.race([
  fetch("/api/server1"),
  fetch("/api/server2"),
]);
```

#### Promise.any — 가장 먼저 fulfilled된 결과 반환

```js
try {
  const first = await Promise.any([
    fetch("/api/server1"),
    fetch("/api/server2"),
  ]);
} catch (e) {
  // 모두 rejected일 때만 AggregateError 발생
}
```

**비교 요약:**

| 메서드 | 성공 조건 | 실패 조건 |
|--------|-----------|-----------|
| `all` | 모두 fulfilled | 하나라도 rejected |
| `allSettled` | 항상 fulfilled | 없음 (항상 결과 배열 반환) |
| `race` | 첫 번째 settled | 첫 번째가 rejected이면 |
| `any` | 첫 번째 fulfilled | 모두 rejected |

---

## 3. async/await

### 3.1 동작 원리

- `async` 함수는 항상 **Promise를 반환**한다
- `await`는 Promise가 settled될 때까지 함수 실행을 **일시 중단**한다
- 내부적으로 `.then()` 체이닝과 동일하게 동작하지만, 동기 코드처럼 읽힌다

```js
async function getUser(id) {
  const res = await fetch(`/api/users/${id}`);
  const user = await res.json();
  return user; // Promise.resolve(user)와 동일
}
```

### 3.2 에러 처리 — try/catch

```js
async function loadData() {
  try {
    const res = await fetch("/api/data");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error("데이터 로드 실패:", err.message);
    return null; // 기본값 반환
  }
}
```

### 3.3 병렬 실행 패턴

```js
// ❌ 순차 실행 — 느림
const a = await fetchA();
const b = await fetchB(); // fetchA 완료 후 실행

// ✅ 병렬 실행 — 빠름
const [a, b] = await Promise.all([fetchA(), fetchB()]);
```

> `await`를 연속으로 쓰면 **직렬 실행**이 된다. 독립적인 작업은 반드시 `Promise.all`로 병렬 처리하자.

---

## 4. 에러 핸들링 전략

### 4.1 Unhandled Promise Rejection

```js
// ❌ catch 없이 reject 발생
async function bad() {
  throw new Error("처리 안 됨");
}
bad(); // UnhandledPromiseRejection!

// ✅ 호출부에서 catch
bad().catch((err) => console.error(err));
```

### 4.2 전역 에러 핸들러

```js
// 브라우저
window.addEventListener("unhandledrejection", (e) => {
  console.error("미처리 Promise 거부:", e.reason);
  e.preventDefault(); // 콘솔 기본 에러 출력 방지
});

// Node.js
process.on("unhandledRejection", (reason) => {
  console.error("미처리 Promise 거부:", reason);
});
```

> 전역 핸들러는 **최후의 안전망**이다. 개별 try/catch가 우선이어야 한다.

### 4.3 에러 처리 실전 패턴

```js
// 유틸 함수: [error, data] 튜플 반환
async function to(promise) {
  try {
    return [null, await promise];
  } catch (err) {
    return [err, null];
  }
}

// 사용
const [err, user] = await to(fetchUser(1));
if (err) return handleError(err);
console.log(user);
```

---

## 5. fetch API 기초

### 5.1 GET 요청

```js
const res = await fetch("/api/users");
const users = await res.json();
```

### 5.2 POST 요청

```js
const res = await fetch("/api/users", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ name: "홍길동" }),
});
const created = await res.json();
```

### 5.3 응답 처리

```js
const res = await fetch("/api/data");

res.status;     // 200, 404, 500 등
res.ok;         // status가 200~299이면 true
res.headers;    // 응답 헤더

await res.json();  // JSON 파싱
await res.text();  // 텍스트
await res.blob();  // 바이너리
```

### 5.4 ⚠️ fetch 에러 처리 주의점 (매우 중요)

```js
// ❌ fetch는 HTTP 에러(404, 500)에서 reject되지 않는다!
try {
  const res = await fetch("/api/not-found"); // 404여도 여기서 안 잡힘
  console.log(res.ok); // false
} catch (err) {
  // 네트워크 장애일 때만 여기로 옴
}

// ✅ 올바른 에러 처리
async function safeFetch(url, options) {
  const res = await fetch(url, options);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```

**fetch가 reject되는 경우:**
- 네트워크 연결 실패
- CORS 에러
- DNS 조회 실패

**fetch가 reject되지 않는 경우:**
- 404 Not Found
- 500 Internal Server Error
- 기타 모든 HTTP 에러 상태 코드

---

## 6. 흔한 실수 & 주의사항

### ❌ 실수 1: await 빠뜨리기

```js
async function getUser() {
  const data = fetch("/api/user"); // await 빠짐!
  console.log(data); // Promise 객체가 출력됨
}
```

### ❌ 실수 2: forEach에서 await 사용

```js
// ❌ forEach는 await를 기다리지 않는다
[1, 2, 3].forEach(async (id) => {
  await fetch(`/api/${id}`); // 병렬로 실행되고 완료를 기다리지 않음
});

// ✅ for...of 사용 (순차)
for (const id of [1, 2, 3]) {
  await fetch(`/api/${id}`);
}

// ✅ Promise.all 사용 (병렬)
await Promise.all([1, 2, 3].map((id) => fetch(`/api/${id}`)));
```

### ❌ 실수 3: async 함수의 반환값 무시

```js
// ❌ 에러가 조용히 사라짐
function init() {
  loadData(); // async 함수인데 await/catch 없음
}

// ✅
async function init() {
  await loadData();
}
// 또는
function init() {
  loadData().catch(console.error);
}
```

### ❌ 실수 4: res.json()을 두 번 호출

```js
const res = await fetch("/api/data");
const a = await res.json();
const b = await res.json(); // ❌ TypeError: body already consumed
```

> Response body는 **한 번만** 읽을 수 있다. 재사용하려면 변수에 저장하자.

---

## 7. 핵심 정리

| 개념 | 핵심 포인트 |
|------|-------------|
| Promise | 비동기 작업의 미래 결과를 나타내는 객체 (pending → fulfilled/rejected) |
| then/catch | 체이닝으로 비동기 흐름 제어, catch는 체인 전체의 에러를 잡음 |
| Promise.all | 병렬 실행 후 모두 성공 시 결과 배열 반환 |
| async/await | Promise의 문법적 설탕, 동기 코드처럼 읽히는 비동기 코드 |
| try/catch | async 함수 내 에러 처리의 기본 패턴 |
| fetch 주의 | HTTP 에러 상태에서 reject되지 않음 → `res.ok` 확인 필수 |
| unhandledrejection | 미처리 Promise 에러의 전역 안전망 |

---

## 8. 연습 문제

1. `Promise.all`과 `Promise.allSettled`의 차이를 설명하고, 각각 적합한 사용 사례를 하나씩 제시하라.
2. 아래 코드의 문제점을 찾고 수정하라:
   ```js
   async function loadAll(ids) {
     const results = [];
     ids.forEach(async (id) => {
       const res = await fetch(`/api/items/${id}`);
       results.push(await res.json());
     });
     return results;
   }
   ```
3. fetch로 POST 요청을 보내고, HTTP 에러와 네트워크 에러를 모두 처리하는 `safeFetch` 함수를 작성하라.
4. 3개의 독립적인 API 호출을 병렬로 실행하되, 하나가 실패해도 나머지 결과는 받을 수 있도록 구현하라.


---

## 면접 질문 & 답변

### Q1. Promise의 3가지 상태와 `Promise.all` vs `Promise.allSettled`의 차이를 설명해주세요.

Promise는 `pending`(대기), `fulfilled`(이행), `rejected`(거부) 3가지 상태를 가진다. `pending`에서 `fulfilled` 또는 `rejected`로 한 번 전환되면 다시 변경할 수 없다(settled). `Promise.all`은 모든 Promise가 fulfilled되면 결과 배열을 반환하고, **하나라도 rejected되면 즉시 전체가 rejected**된다. 모든 결과가 필요한 경우(예: 여러 API 데이터를 조합하여 화면을 구성)에 적합하다. `Promise.allSettled`는 성공/실패 상관없이 **모든 Promise가 settled될 때까지 기다리고**, 각각의 상태와 결과를 담은 배열을 반환한다. 일부 실패해도 나머지 결과가 필요한 경우(예: 여러 서비스의 상태 체크)에 적합하다.

### Q2. `async/await`에서 에러 처리를 하지 않으면 어떤 문제가 발생하나요?

reject된 Promise가 어디에서도 catch되지 않으면 **Unhandled Promise Rejection**이 발생한다. Node.js 15+에서는 프로세스가 종료될 수 있고, 브라우저에서는 콘솔에 에러가 출력된다. 더 심각한 문제는 에러가 조용히 무시되어 앱이 비정상 상태에서 계속 동작하는 것이다. 예를 들어 데이터 로드 실패 후 `undefined` 데이터로 렌더링을 시도하면 연쇄적인 에러가 발생한다. 해결 방법은 `try/catch`로 개별 처리하거나, 호출부에서 `.catch()`를 체이닝하거나, 전역 `unhandledrejection` 이벤트 핸들러를 최후의 안전망으로 설정하는 것이다.

### Q3. `fetch` API에서 HTTP 에러(404, 500)를 처리할 때 주의할 점은 무엇인가요?

`fetch`는 네트워크 장애나 CORS 에러 같은 **네트워크 레벨 실패**에서만 reject된다. HTTP 404, 500 같은 **서버 응답 에러**에서는 reject되지 않고 정상적으로 Response 객체를 반환한다. 따라서 `try/catch`만으로는 HTTP 에러를 잡을 수 없다. 반드시 `res.ok`(status 200~299 여부)를 확인하거나 `res.status`를 검사하여 수동으로 에러를 throw해야 한다. 실무에서는 `if (!res.ok) throw new Error(\`HTTP ${res.status}\`)`와 같은 검증을 포함한 래퍼 함수를 만들어 사용하는 것이 일반적이다.

---

## 핵심 질문에 대한 답변

> **async/await에서 에러 처리를 제대로 하지 않으면 어떤 문제가 발생하는가?**

async/await에서 에러 처리가 미흡하면 여러 단계의 문제가 발생한다.

**1단계: Unhandled Promise Rejection**

`async` 함수 내에서 `await`한 Promise가 reject되었는데 `try/catch`로 감싸지 않았거나, 호출부에서 `.catch()`를 체이닝하지 않으면 Unhandled Promise Rejection이 발생한다. Node.js 15 이상에서는 이 에러가 프로세스를 종료시킬 수 있으며, 브라우저에서는 콘솔에 경고가 출력된다.

**2단계: 조용한 실패(Silent Failure)**

더 위험한 상황은 에러가 발생했지만 아무런 피드백 없이 무시되는 경우다. 예를 들어 `async` 함수를 `await` 없이 호출하면(`loadData()` 대신 `await loadData()`), 반환된 Promise의 rejection이 어디에서도 처리되지 않는다. 앱은 에러를 인지하지 못한 채 `undefined` 데이터로 후속 로직을 실행하게 되고, 이는 예측 불가능한 동작과 디버깅 난이도 상승으로 이어진다.

**3단계: 연쇄적 장애**

API 호출 실패를 처리하지 않으면 `undefined` 응답으로 UI를 렌더링하려 시도하고, 이는 `TypeError: Cannot read properties of undefined`와 같은 2차 에러를 유발한다. React에서는 컴포넌트 전체가 크래시될 수 있다.

**올바른 에러 처리 전략:**

- **개별 try/catch**: 각 `await` 호출을 `try/catch`로 감싸고, 에러 시 기본값 반환이나 사용자 알림을 처리한다.
- **호출부 catch**: `async` 함수를 호출하는 곳에서 `.catch()`를 체이닝한다.
- **유틸리티 패턴**: `[error, data]` 튜플을 반환하는 래퍼 함수를 만들어 Go 스타일의 에러 처리를 적용한다.
- **전역 안전망**: `window.addEventListener('unhandledrejection', handler)`로 미처리 에러를 로깅한다. 단, 이는 최후의 수단이며 개별 처리가 우선이다.
- **fetch 래퍼**: `res.ok` 검증을 포함한 `safeFetch` 함수를 만들어 HTTP 에러도 reject로 변환한다.