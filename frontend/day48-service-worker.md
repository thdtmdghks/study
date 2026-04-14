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
