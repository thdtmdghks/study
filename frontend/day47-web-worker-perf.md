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
