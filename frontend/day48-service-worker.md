# Day 48: 성능 — Service Worker, 캐시 전략, 프리로드/프리페치, WebSocket/SSE

## 핵심 질문
> **Service Worker의 캐시 전략별 특성과 적합한 상황은?**

| 전략 | 동작 | 적합한 상황 |
|------|------|------------|
| Cache First | 캐시 확인 → 없으면 네트워크 | 정적 자산(JS, CSS, 이미지) — 변경 빈도 낮음 |
| Network First | 네트워크 시도 → 실패 시 캐시 | API 응답, 뉴스 피드 — 최신 데이터 우선 |
| Stale While Revalidate | 캐시 즉시 반환 + 백그라운드 갱신 | 프로필 이미지, 자주 변하지만 즉시성 불필요 |
| Cache Only | 캐시만 사용 | 오프라인 전용 앱 셸 |
| Network Only | 네트워크만 사용 | 결제, 인증 등 캐시 부적합 |

---

## 1. Service Worker 생명주기

```
[등록] → [설치(install)] → [대기(waiting)] → [활성화(activate)] → [fetch 제어]
                                    ↑
                          기존 SW가 제어 중이면 대기
```

### 1-1. 등록

```js
// main.js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/' })
    .then((reg) => console.log('SW 등록:', reg.scope))
    .catch((err) => console.error('SW 등록 실패:', err));
}
```

- `scope`는 SW가 제어할 URL 범위. 기본값은 SW 파일 위치.
- HTTPS 필수 (localhost 예외).

### 1-2. 설치 (install)

```js
// sw.js
const CACHE_NAME = 'v1';
const PRECACHE_URLS = ['/', '/index.html', '/styles.css', '/app.js'];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(PRECACHE_URLS))
      .then(() => self.skipWaiting()) // 대기 건너뛰고 즉시 활성화
  );
});
```

### 1-3. 활성화 (activate)

```js
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then((names) =>
      Promise.all(
        names.filter((name) => name !== CACHE_NAME).map((name) => caches.delete(name))
      )
    ).then(() => self.clients.claim()) // 즉시 모든 탭 제어
  );
});
```

### 1-4. 업데이트

- 브라우저는 SW 파일의 **바이트 단위 비교**로 변경 감지.
- 새 SW는 `install` 후 `waiting` 상태 → 기존 SW가 제어하는 모든 탭이 닫혀야 활성화.
- `skipWaiting()` + `clients.claim()`으로 즉시 전환 가능 (주의: 기존 탭과 새 SW 간 불일치 가능).

---

## 2. 캐시 전략 구현

### 2-1. Cache First

```js
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((cached) => cached || fetch(event.request))
  );
});
```

### 2-2. Network First

```js
self.addEventListener('fetch', (event) => {
  event.respondWith(
    fetch(event.request)
      .then((response) => {
        const clone = response.clone();
        caches.open(CACHE_NAME).then((cache) => cache.put(event.request, clone));
        return response;
      })
      .catch(() => caches.match(event.request))
  );
});
```

### 2-3. Stale While Revalidate

```js
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.open(CACHE_NAME).then((cache) =>
      cache.match(event.request).then((cached) => {
        const fetched = fetch(event.request).then((response) => {
          cache.put(event.request, response.clone());
          return response;
        });
        return cached || fetched;
      })
    )
  );
});
```

### 2-4. 전략 선택 가이드

```js
self.addEventListener('fetch', (event) => {
  const { request } = event;
  const url = new URL(request.url);

  if (request.destination === 'image') {
    // 이미지: Cache First
    event.respondWith(caches.match(request).then((c) => c || fetch(request)));
  } else if (url.pathname.startsWith('/api/')) {
    // API: Network First
    event.respondWith(
      fetch(request).catch(() => caches.match(request))
    );
  } else {
    // 기타: Stale While Revalidate
    event.respondWith(
      caches.open(CACHE_NAME).then((cache) =>
        cache.match(request).then((cached) => {
          const fetched = fetch(request).then((r) => { cache.put(request, r.clone()); return r; });
          return cached || fetched;
        })
      )
    );
  }
});
```

---

## 3. 프리로드 / 프리페치 / 프리커넥트

### 3-1. `<link rel="preload">`

```html
<link rel="preload" href="/fonts/main.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="/critical.css" as="style">
<link rel="preload" href="/hero.jpg" as="image">
```

- **현재 페이지**에서 곧 필요한 리소스를 높은 우선순위로 미리 로드.
- `as` 속성 필수 — 올바른 우선순위와 CSP 적용.
- 3초 내 사용하지 않으면 콘솔 경고.

### 3-2. `<link rel="prefetch">`

```html
<link rel="prefetch" href="/next-page.js" as="script">
<link rel="prefetch" href="/next-page-data.json" as="fetch">
```

- **다음 네비게이션**에서 필요할 리소스를 낮은 우선순위로 미리 로드.
- 브라우저 유휴 시간에 다운로드.

### 3-3. `<link rel="preconnect">`

```html
<link rel="preconnect" href="https://api.example.com">
<link rel="dns-prefetch" href="https://cdn.example.com">
```

- `preconnect`: DNS + TCP + TLS 핸드셰이크 미리 수행.
- `dns-prefetch`: DNS 조회만 미리 수행 (preconnect 폴백).
- 서드파티 도메인(CDN, API, 폰트 서버)에 사용.

### 비교 정리

| | preload | prefetch | preconnect |
|---|---------|----------|------------|
| 대상 | 현재 페이지 리소스 | 다음 페이지 리소스 | 도메인 연결 |
| 우선순위 | 높음 | 낮음 | - |
| 시점 | 즉시 | 유휴 시간 | 즉시 |

---

## 4. WebSocket

### 4-1. 기본 사용

```js
const ws = new WebSocket('wss://example.com/chat');

ws.onopen = () => ws.send(JSON.stringify({ type: 'join', room: 'general' }));
ws.onmessage = (e) => console.log('수신:', JSON.parse(e.data));
ws.onclose = (e) => console.log('종료:', e.code, e.reason);
ws.onerror = (e) => console.error('에러:', e);
```

**특징:**
- **양방향(Full-duplex)** 통신 — 클라이언트와 서버 모두 자유롭게 메시지 전송.
- HTTP 업그레이드 핸드셰이크 후 TCP 연결 유지.
- 바이너리 데이터(ArrayBuffer, Blob) 전송 가능.

**사용 사례:** 실시간 채팅, 게임, 협업 편집, 주식 시세.

### 4-2. 재연결 패턴

```js
function connect() {
  const ws = new WebSocket('wss://example.com/chat');
  ws.onclose = () => setTimeout(connect, 1000 * Math.min(attempt++, 30));
  ws.onopen = () => { attempt = 0; };
  return ws;
}
let attempt = 0;
connect();
```

---

## 5. Server-Sent Events (SSE)

### 5-1. 기본 사용

```js
const source = new EventSource('/api/notifications');

source.onmessage = (e) => console.log('메시지:', e.data);
source.addEventListener('update', (e) => console.log('업데이트:', JSON.parse(e.data)));
source.onerror = () => console.error('SSE 에러 — 자동 재연결 시도');
```

서버 측 (Node.js):

```js
app.get('/api/notifications', (req, res) => {
  res.writeHead(200, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache',
    'Connection': 'keep-alive',
  });

  const id = setInterval(() => {
    res.write(`event: update\ndata: ${JSON.stringify({ time: Date.now() })}\n\n`);
  }, 3000);

  req.on('close', () => clearInterval(id));
});
```

**특징:**
- **단방향** — 서버 → 클라이언트만 전송.
- HTTP 기반 — 별도 프로토콜 불필요.
- 자동 재연결 내장 (`EventSource`가 자동 처리).
- 텍스트 데이터만 전송 (바이너리 불가).

**사용 사례:** 알림, 실시간 피드, 진행률 표시, 로그 스트리밍.

---

## 6. WebSocket vs SSE 비교

| | WebSocket | SSE |
|---|-----------|-----|
| 방향 | 양방향 | 단방향 (서버→클라이언트) |
| 프로토콜 | ws:// / wss:// | HTTP |
| 데이터 형식 | 텍스트 + 바이너리 | 텍스트만 |
| 재연결 | 직접 구현 | 자동 내장 |
| 브라우저 지원 | 모든 브라우저 | IE 미지원 (폴리필 가능) |
| HTTP/2 멀티플렉싱 | 불가 (별도 TCP) | 가능 |
| 연결 수 제한 | 없음 | 도메인당 6개 (HTTP/1.1) |
| 적합한 상황 | 채팅, 게임, 양방향 필요 | 알림, 피드, 단방향 충분 |

**선택 기준:**
- 클라이언트→서버 메시지가 빈번하면 → **WebSocket**
- 서버→클라이언트 푸시만 필요하면 → **SSE** (더 단순, HTTP 인프라 활용)

---

## 7. CS Day 32 연결

Day 32(네트워크)에서 학습한 HTTP/TCP 개념과의 연결:
- **WebSocket**: HTTP 업그레이드(101 Switching Protocols) 후 TCP 연결을 재사용.
- **SSE**: 일반 HTTP 응답이지만 `Transfer-Encoding: chunked`로 스트리밍.
- **Service Worker의 fetch 가로채기**: HTTP 요청/응답 모델 위에서 동작.
- **preconnect**: TCP 3-way 핸드셰이크 + TLS 핸드셰이크를 미리 수행하여 TTFB 단축.

---

## 체크리스트

- [ ] Service Worker 등록 → 설치 → 활성화 흐름 이해
- [ ] 리소스 유형별 적절한 캐시 전략 선택
- [ ] `skipWaiting()` + `clients.claim()` 사용 시 주의점 인지
- [ ] preload/prefetch/preconnect 구분하여 적용
- [ ] WebSocket과 SSE 중 상황에 맞는 기술 선택
- [ ] SSE의 자동 재연결과 WebSocket의 수동 재연결 차이 이해

---

## 면접 질문 & 답변

### Q1. Service Worker의 생명주기(등록 → 설치 → 활성화)를 설명하고, skipWaiting()의 역할은 무엇인가요?

Service Worker는 먼저 `navigator.serviceWorker.register()`로 **등록**됩니다. 등록 후 **설치(install)** 이벤트가 발생하며, 이 단계에서 정적 자산을 프리캐싱합니다. 설치가 완료되면 기존 SW가 아직 제어 중이면 **대기(waiting)** 상태에 머무르고, 기존 SW가 제어하는 모든 탭이 닫혀야 **활성화(activate)**됩니다. 활성화 단계에서는 이전 버전의 캐시를 정리합니다.

`skipWaiting()`은 대기 단계를 건너뛰고 즉시 활성화되도록 합니다. `clients.claim()`과 함께 사용하면 새 SW가 즉시 모든 탭을 제어합니다. 단, 기존 탭이 이전 SW의 캐시된 자산으로 동작 중이므로 새 SW와 불일치가 발생할 수 있어 주의가 필요합니다.

### Q2. Cache First와 Stale While Revalidate 전략의 차이점은?

**Cache First**는 캐시에 있으면 즉시 반환하고, 없을 때만 네트워크에 요청합니다. 캐시된 데이터가 갱신되지 않으므로 변경 빈도가 낮은 정적 자산(JS, CSS, 이미지)에 적합합니다. 캐시 갱신은 SW 업데이트 시에만 이루어집니다.

**Stale While Revalidate**는 캐시에 있으면 즉시 반환하면서 **동시에 백그라운드에서 네트워크 요청**을 보내 캐시를 갱신합니다. 사용자는 빠른 응답을 받고, 다음 요청부터 최신 데이터를 받습니다. 프로필 이미지, 아바타 등 자주 변하지만 즉시 최신일 필요는 없는 리소스에 적합합니다.

핵심 차이는 Cache First는 캐시 후 갱신하지 않고, SWR은 캐시 반환과 동시에 갱신한다는 것입니다.

### Q3. WebSocket과 SSE(Server-Sent Events)는 각각 어떤 상황에서 선택하나요?

**WebSocket**은 양방향(Full-duplex) 통신이 필요할 때 선택합니다. 클라이언트와 서버가 모두 자유롭게 메시지를 보낼 수 있으므로 실시간 채팅, 게임, 협업 편집에 적합합니다. 바이너리 데이터 전송도 가능하지만, 재연결 로직을 직접 구현해야 합니다.

**SSE**는 서버에서 클라이언트로의 단방향 푸시만 필요할 때 선택합니다. HTTP 기반이므로 별도 프로토콜이 불필요하고, `EventSource` API가 자동 재연결을 내장하고 있어 구현이 간단합니다. 알림, 실시간 피드, 진행률 표시에 적합합니다. HTTP/2 환경에서는 멀티플렉싱이 가능하여 연결 수 제한 문제도 해결됩니다.

---

## 핵심 질문에 대한 답변

### Service Worker 캐시 전략별 특성

Service Worker의 캐시 전략은 **네트워크 요청을 가로채서 캐시와 네트워크 중 어디서 응답을 가져올지** 결정하는 패턴입니다.

**Cache First**는 캐시를 먼저 확인하고, 캐시에 없을 때만 네트워크에 요청합니다. 응답이 가장 빠르지만 캐시가 갱신되지 않으므로, 버전이 붙은 정적 자산(JS, CSS, 이미지)처럼 변경 빈도가 낮고 URL이 변경되면 새 파일이 되는 리소스에 적합합니다.

**Network First**는 네트워크를 먼저 시도하고, 실패(오프라인 등) 시 캐시에서 응답합니다. 항상 최신 데이터를 우선하므로 API 응답, 뉴스 피드 등 데이터 신선도가 중요한 리소스에 적합합니다. 성공한 응답은 캐시에 저장하여 오프라인 폴백으로 활용합니다.

**Stale While Revalidate**는 캐시에서 즉시 응답하면서 백그라운드에서 네트워크 요청을 보내 캐시를 갱신합니다. 빠른 응답과 데이터 신선도를 모두 확보하므로, 프로필 이미지나 자주 변하지만 즉시 최신일 필요는 없는 리소스에 적합합니다.

**Cache Only**는 캐시에서만 응답하며 네트워크 요청을 하지 않습니다. install 단계에서 프리캐싱한 앱 셸(HTML, 기본 CSS/JS)에 사용하여 완전한 오프라인 경험을 제공합니다.

**Network Only**는 네트워크에서만 응답하며 캐시를 사용하지 않습니다. 결제, 인증 등 항상 최신이어야 하고 캐시가 부적합한 요청에 사용합니다.

실제 애플리케이션에서는 리소스 유형별로 전략을 조합합니다. fetch 이벤트에서 요청 URL이나 `request.destination`을 기준으로 분기하여, 이미지는 Cache First, API는 Network First, 기타는 Stale While Revalidate를 적용하는 것이 일반적인 패턴입니다.