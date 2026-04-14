# Day 47: 성능 — Web Worker, 디바운스/스로틀, rAF, V8 심화

## 핵심 질문
> **메인 스레드 블로킹을 방지하는 전략들은?**

1. **Web Worker**: CPU 집약적 작업을 별도 스레드로 분리하여 메인 스레드 부하 제거.
2. **디바운스/스로틀**: 고빈도 이벤트의 콜백 실행 횟수를 제한하여 메인 스레드 점유 시간 감소.
3. **requestAnimationFrame**: 브라우저 렌더링 주기에 맞춰 작업을 스케줄링하여 프레임 드롭 방지.
4. **태스크 분할**: 긴 작업을 `setTimeout(fn, 0)` 또는 `scheduler.yield()`로 청크 단위 분할.
5. **V8 최적화 친화적 코드**: 히든 클래스 전환을 최소화하고 단형적 코드를 작성하여 JIT 최적화 유도.

---

## 1. Web Worker

### 1-1. 기본 생성과 통신

```js
// main.js
const worker = new Worker('/worker.js');
worker.postMessage({ type: 'CALC', data: [1, 2, 3, 4, 5] });
worker.onmessage = (e) => console.log('결과:', e.data);
worker.onerror = (e) => console.error('에러:', e.message);
```

```js
// worker.js
self.onmessage = (e) => {
  const { type, data } = e.data;
  if (type === 'CALC') {
    const result = data.reduce((sum, n) => sum + n, 0);
    self.postMessage(result);
  }
};
```

- `postMessage`로 데이터 전송 — **구조화된 복제 알고리즘**(Structured Clone)으로 복사됨.
- DOM 접근 불가, `window`/`document` 사용 불가.

### 1-2. Transferable Objects

```js
const buffer = new ArrayBuffer(1024 * 1024);
worker.postMessage(buffer, [buffer]); // 소유권 이전, 복사 없음
// buffer.byteLength === 0 (이전 후 메인 스레드에서 사용 불가)
```

- 대용량 데이터는 복사 대신 **소유권 이전**으로 성능 확보.

### 1-3. SharedWorker

```js
// shared-worker.js
const connections = [];
self.onconnect = (e) => {
  const port = e.ports[0];
  connections.push(port);
  port.onmessage = (event) => {
    connections.forEach((p) => p.postMessage(event.data));
  };
};
```

```js
// 여러 탭에서 공유
const shared = new SharedWorker('/shared-worker.js');
shared.port.start();
shared.port.onmessage = (e) => console.log(e.data);
shared.port.postMessage('hello');
```

- 여러 탭/iframe이 하나의 Worker 인스턴스를 공유.
- 탭 간 통신, 공유 캐시 등에 활용.

### 1-4. 제약사항

| 불가능 | 가능 |
|--------|------|
| DOM 조작 | `fetch`, `XMLHttpRequest` |
| `window`, `document` | `setTimeout`, `setInterval` |
| `localStorage` | `IndexedDB` |
| `alert`, `confirm` | `WebSocket` |
| 동기 XHR (메인 스레드) | `importScripts()` |

### 1-5. Comlink — Worker 통신 추상화

```js
// worker.js
import { expose } from 'comlink';
const api = {
  heavyCalc(data) { return data.reduce((s, n) => s + n, 0); }
};
expose(api);
```

```js
// main.js
import { wrap } from 'comlink';
const worker = new Worker('/worker.js', { type: 'module' });
const api = wrap(worker);
const result = await api.heavyCalc([1, 2, 3]); // 마치 로컬 함수처럼 호출
```

- `postMessage` 보일러플레이트 제거, Proxy 기반 RPC 스타일 통신.

---

## 2. 디바운스와 스로틀

### 2-1. 디바운스 (Debounce)

마지막 호출 후 일정 시간이 지나야 실행.

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

const handleSearch = debounce((query) => fetchResults(query), 300);
input.addEventListener('input', (e) => handleSearch(e.target.value));
```

**적용 사례:** 검색 자동완성, 윈도우 리사이즈 후 레이아웃 재계산, 폼 유효성 검사.

### 2-2. 스로틀 (Throttle)

일정 간격마다 최대 1회 실행.

```js
function throttle(fn, interval) {
  let lastTime = 0;
  return (...args) => {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn(...args);
    }
  };
}

window.addEventListener('scroll', throttle(handleScroll, 100));
```

**적용 사례:** 스크롤 이벤트, 마우스 이동 추적, 무한 스크롤 로딩 트리거.

### 2-3. 디바운스 vs 스로틀

| | 디바운스 | 스로틀 |
|---|---------|--------|
| 실행 시점 | 이벤트 멈춘 후 | 일정 간격마다 |
| 보장 | 마지막 1회 실행 | 간격당 최대 1회 |
| 사용처 | 입력 완료 후 처리 | 지속적 피드백 필요 |

---

## 3. requestAnimationFrame (rAF)

### 3-1. 기본 애니메이션 루프

```js
function animate(timestamp) {
  // timestamp: DOMHighResTimeStamp (ms)
  element.style.transform = `translateX(${timestamp * 0.1}px)`;
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

### 3-2. setTimeout 대비 장점

| | `setTimeout` | `requestAnimationFrame` |
|---|-------------|------------------------|
| 실행 타이밍 | 지정 시간 후 (부정확) | 다음 리페인트 직전 |
| 프레임 동기화 | 없음 (프레임 드롭 가능) | 디스플레이 주사율에 동기화 |
| 백그라운드 탭 | 계속 실행 | 자동 일시정지 (배터리 절약) |
| 정밀도 | 최소 4ms 제한 | 16.67ms (60Hz) 주기 |

### 3-3. 델타 타임 기반 애니메이션

```js
let prevTime = 0;
function animate(timestamp) {
  const delta = timestamp - prevTime;
  prevTime = timestamp;
  // 프레임 속도와 무관하게 일정한 속도
  position += speed * (delta / 1000);
  element.style.transform = `translateX(${position}px)`;
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

---

## 4. V8 심화: 히든 클래스와 인라인 캐싱

### 4-1. 히든 클래스 (Hidden Class / Map)

V8은 동적 객체에 **히든 클래스(내부적으로 Map)**를 부여하여 프로퍼티 접근을 최적화한다.

```js
// 좋은 예: 동일한 순서로 프로퍼티 초기화 → 같은 히든 클래스 공유
function Point(x, y) {
  this.x = x;
  this.y = y;
}
const p1 = new Point(1, 2); // HC0 → HC1(x) → HC2(x,y)
const p2 = new Point(3, 4); // 동일한 HC2 공유
```

```js
// 나쁜 예: 프로퍼티 추가 순서가 다름 → 히든 클래스 분기
const a = {}; a.x = 1; a.y = 2; // HC0 → HC1(x) → HC2(x,y)
const b = {}; b.y = 2; b.x = 1; // HC0 → HC3(y) → HC4(y,x) ← 다른 체인!
```

**규칙:**
- 생성자/클래스에서 모든 프로퍼티를 **동일한 순서**로 초기화.
- 생성 후 프로퍼티를 동적으로 추가/삭제하지 않기 (`delete` 사용 자제).

### 4-2. 인라인 캐싱 (Inline Caching, IC)

프로퍼티 접근 시 히든 클래스를 캐싱하여 반복 접근을 고속화.

```js
function getX(obj) { return obj.x; } // IC 슬롯 생성

getX({ x: 1, y: 2 }); // 단형적(monomorphic) — HC 1개 캐싱, 가장 빠름
getX({ x: 3, y: 4 }); // 같은 HC → 캐시 히트

getX({ x: 5, z: 6 }); // 다른 HC → 다형적(polymorphic) — 2~4개 캐싱
getX({ x: 7, w: 8 }); // 또 다른 HC → 메가모픽(megamorphic) — 캐시 포기, 느림
```

| IC 상태 | 캐싱 HC 수 | 성능 |
|---------|-----------|------|
| 단형적 (Monomorphic) | 1 | 최고 |
| 다형적 (Polymorphic) | 2~4 | 양호 |
| 메가모픽 (Megamorphic) | 5+ | 캐시 무효화, 느림 |

### 4-3. 단형적 코드 작성 가이드

```js
// 나쁜 예: 다양한 shape의 객체를 같은 함수에 전달
function process(item) { return item.value; }
process({ value: 1 });
process({ value: 2, extra: 3 });
process({ value: 4, other: 5, more: 6 });

// 좋은 예: 일관된 shape 유지
class Item {
  constructor(value) { this.value = value; }
}
function process(item) { return item.value; }
process(new Item(1));
process(new Item(2));
```

**핵심 원칙:**
- 같은 함수에 전달하는 객체는 **동일한 shape(히든 클래스)**를 유지.
- 클래스/생성자 함수를 사용하여 shape를 통일.
- 배열도 타입을 혼합하지 않기 (`[1, 'a', true]` 지양).

---

## 5. Day 20 심화 연결

Day 20에서 학습한 이벤트 루프·태스크 큐와의 연결:
- Web Worker는 **별도의 이벤트 루프**를 가짐 → 메인 스레드 이벤트 루프와 독립.
- `postMessage`는 메인 스레드의 **매크로태스크 큐**에 메시지를 넣음.
- `requestAnimationFrame` 콜백은 매크로태스크도 마이크로태스크도 아닌 **렌더링 단계 직전**에 실행.
- 디바운스의 `setTimeout`은 매크로태스크 → 마이크로태스크(Promise)보다 후순위.

---

## 체크리스트

- [ ] Web Worker로 CPU 집약적 작업 분리 구현
- [ ] Transferable Objects로 대용량 데이터 전송 최적화
- [ ] 검색 입력에 디바운스, 스크롤에 스로틀 적용
- [ ] CSS 애니메이션 불가 시 rAF 기반 JS 애니메이션 구현
- [ ] 객체 생성 시 프로퍼티 순서 일관성 유지 (히든 클래스 최적화)
- [ ] 함수에 전달하는 객체 shape 통일 (인라인 캐싱 최적화)

---

## 면접 질문 & 답변

### Q1. Web Worker의 제약사항과 메인 스레드와의 통신 방식을 설명해주세요.

Web Worker는 별도의 스레드에서 실행되므로 **DOM에 접근할 수 없고**, `window`, `document`, `localStorage` 등 브라우저 API를 사용할 수 없습니다. 메인 스레드와의 통신은 `postMessage`/`onmessage`를 통한 메시지 패싱 방식으로 이루어지며, 데이터는 구조화된 복제 알고리즘(Structured Clone)으로 복사됩니다. 대용량 데이터의 경우 복사 비용을 피하기 위해 `ArrayBuffer` 등의 Transferable Objects를 사용하여 소유권을 이전할 수 있습니다. 이전 후에는 원래 스레드에서 해당 데이터에 접근할 수 없게 됩니다. Comlink 같은 라이브러리를 사용하면 Proxy 기반 RPC 스타일로 통신 보일러플레이트를 줄일 수 있습니다.

### Q2. 디바운스와 스로틀의 차이점과 각각의 적합한 사용 사례는?

**디바운스**는 이벤트가 멈춘 후 일정 시간이 지나야 콜백을 실행합니다. 연속된 이벤트 중 마지막 한 번만 처리하므로, 검색 자동완성(타이핑이 끝난 후 API 호출), 윈도우 리사이즈 후 레이아웃 재계산, 폼 유효성 검사에 적합합니다.

**스로틀**은 일정 간격마다 최대 1회 콜백을 실행합니다. 이벤트가 지속되는 동안에도 주기적으로 처리하므로, 스크롤 이벤트 처리, 마우스 이동 추적, 무한 스크롤 로딩 트리거처럼 지속적인 피드백이 필요한 경우에 적합합니다.

핵심 차이는 디바운스는 "이벤트가 끝난 후" 처리하고, 스로틀은 "이벤트가 진행되는 동안 일정 간격으로" 처리한다는 것입니다.

### Q3. V8의 히든 클래스(Hidden Class)란 무엇이고, 성능에 어떤 영향을 주나요?

V8 엔진은 동적 타입 언어인 JavaScript의 프로퍼티 접근을 최적화하기 위해 내부적으로 **히든 클래스(Map)**를 생성합니다. 같은 순서로 같은 프로퍼티를 가진 객체들은 동일한 히든 클래스를 공유하여, 프로퍼티 접근 시 딕셔너리 탐색 대신 고정 오프셋으로 빠르게 접근합니다. 이를 기반으로 **인라인 캐싱(IC)**이 동작하여 반복적인 프로퍼티 접근을 고속화합니다.

성능에 영향을 주는 핵심은 **히든 클래스 전환 최소화**입니다. 생성자에서 모든 프로퍼티를 동일한 순서로 초기화하고, 생성 후 프로퍼티를 동적으로 추가/삭제(`delete`)하지 않아야 합니다. 같은 함수에 전달하는 객체의 shape를 통일하면 인라인 캐싱이 단형적(monomorphic) 상태를 유지하여 최고 성능을 발휘합니다.

---

## 핵심 질문에 대한 답변

### 메인 스레드 블로킹 방지 전략

브라우저의 메인 스레드는 JavaScript 실행, DOM 업데이트, 이벤트 처리, 렌더링을 모두 담당하므로, 하나의 작업이 오래 걸리면 전체 UI가 멈춥니다. 이를 방지하는 전략은 크게 다섯 가지입니다.

**첫째, Web Worker로 CPU 집약적 작업을 분리합니다.** 이미지 처리, 대량 데이터 정렬, 암호화 연산 등을 별도 스레드에서 실행하면 메인 스레드가 자유롭게 UI를 처리할 수 있습니다. `postMessage`로 통신하며, 대용량 데이터는 Transferable Objects로 복사 비용을 제거합니다.

**둘째, 디바운스/스로틀로 고빈도 이벤트의 콜백 실행 횟수를 제한합니다.** 스크롤, 리사이즈, 키 입력 같은 이벤트는 초당 수십~수백 회 발생할 수 있으므로, 불필요한 콜백 실행을 줄여 메인 스레드 점유 시간을 감소시킵니다.

**셋째, requestAnimationFrame으로 렌더링 주기에 맞춰 작업을 스케줄링합니다.** 브라우저의 리페인트 직전에 실행되므로 프레임 드롭 없이 부드러운 애니메이션을 구현할 수 있으며, 백그라운드 탭에서는 자동으로 일시정지되어 리소스를 절약합니다.

**넷째, 긴 태스크를 청크 단위로 분할합니다.** `setTimeout(fn, 0)` 또는 `scheduler.yield()`를 사용하여 하나의 긴 작업을 여러 매크로태스크로 나누면, 각 청크 사이에 브라우저가 렌더링과 이벤트 처리를 수행할 수 있습니다. React의 `startTransition`도 같은 원리로 우선순위가 낮은 업데이트를 양보합니다.

**다섯째, V8 최적화 친화적 코드를 작성합니다.** 히든 클래스 전환을 최소화하고 단형적 코드를 유지하면 JIT 컴파일러가 효율적으로 최적화하여 동일한 작업을 더 빠르게 처리합니다. 이는 간접적으로 메인 스레드 점유 시간을 줄여줍니다.