# Day 43: 성능 — Core Web Vitals (LCP, INP, CLS) 측정과 개선

## 핵심 질문
> **Core Web Vitals 각 지표를 개선하는 구체적 방법은?**
>
> - **LCP**: 최대 콘텐츠 요소의 로딩 속도 → 이미지 최적화, 폰트 프리로드, TTFB 단축
> - **INP**: 사용자 인터랙션에 대한 응답 지연 → 이벤트 핸들러 경량화, 메인 스레드 양보, 웹워커 활용
> - **CLS**: 예기치 않은 레이아웃 이동 → 크기 명시, 폰트 swap, 동적 콘텐츠 공간 예약

---

## 1. LCP (Largest Contentful Paint)

### 1-1. 정의

뷰포트 내 **가장 큰 콘텐츠 요소**(이미지, 비디오, 텍스트 블록)가 렌더링 완료되는 시점.

| 등급 | 시간 |
|------|------|
| 좋음 | ≤ 2.5초 |
| 개선 필요 | 2.5 ~ 4.0초 |
| 나쁨 | > 4.0초 |

### 1-2. 측정

```js
// web-vitals 라이브러리
import { onLCP } from 'web-vitals';
onLCP(console.log);
```

### 1-3. 개선 방법

**이미지 최적화:**

```html
<!-- 차세대 포맷 + 반응형 -->
<img
  src="/hero.webp"
  srcset="/hero-480.webp 480w, /hero-800.webp 800w"
  sizes="(max-width: 600px) 480px, 800px"
  width="800" height="400"
  loading="eager"
  fetchpriority="high"
  alt="히어로 이미지"
/>
```

```tsx
// Next.js Image 컴포넌트 — 자동 최적화
import Image from 'next/image';

<Image src="/hero.jpg" width={800} height={400} priority alt="히어로" />
```

**폰트 최적화:**

```css
/* font-display: swap으로 FOIT 방지 */
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap;
}
```

```html
<!-- 폰트 프리로드 -->
<link rel="preload" href="/fonts/custom.woff2" as="font" type="font/woff2" crossorigin />
```

**TTFB 단축:**
- CDN 사용
- 서버 응답 시간 최적화 (DB 쿼리, 캐싱)
- HTTP/2 또는 HTTP/3 사용

**리소스 프리로드:**

```html
<!-- LCP 요소에 사용되는 리소스를 미리 로드 -->
<link rel="preload" href="/hero.webp" as="image" />
<link rel="preconnect" href="https://cdn.example.com" />
```

---

## 2. INP (Interaction to Next Paint)

### 2-1. 정의

사용자 인터랙션(클릭, 탭, 키 입력)부터 **다음 화면 업데이트**까지의 지연 시간. 페이지 수명 동안 가장 느린 인터랙션(상위 이상치 제외)을 측정한다.

| 등급 | 시간 |
|------|------|
| 좋음 | ≤ 200ms |
| 개선 필요 | 200 ~ 500ms |
| 나쁨 | > 500ms |

### 2-2. 측정

```js
import { onINP } from 'web-vitals';
onINP(console.log);
```

### 2-3. 개선 방법

**이벤트 핸들러 최적화:**

```tsx
// ❌ 무거운 동기 작업
function handleClick() {
  const result = heavyComputation(data); // 메인 스레드 블로킹
  setResult(result);
}

// ✅ 비동기로 분리 + 메인 스레드 양보
function handleClick() {
  startTransition(() => {
    const result = heavyComputation(data);
    setResult(result);
  });
}
```

**디바운스/스로틀:**

```tsx
import { useMemo } from 'react';

function SearchInput() {
  const [query, setQuery] = useState('');

  const debouncedSearch = useMemo(() => {
    let timer: NodeJS.Timeout;
    return (value: string) => {
      clearTimeout(timer);
      timer = setTimeout(() => fetchResults(value), 300);
    };
  }, []);

  return <input onChange={e => { setQuery(e.target.value); debouncedSearch(e.target.value); }} />;
}
```

**웹워커로 무거운 연산 분리:**

```js
// worker.js
self.onmessage = (e) => {
  const result = heavyComputation(e.data);
  self.postMessage(result);
};
```

```tsx
// 메인 스레드
const worker = new Worker('/worker.js');
worker.postMessage(data);
worker.onmessage = (e) => setResult(e.data);
```

---

## 3. CLS (Cumulative Layout Shift)

### 3-1. 정의

페이지 수명 동안 발생하는 **예기치 않은 레이아웃 이동**의 누적 점수. 사용자 입력 500ms 이내의 이동은 제외.

| 등급 | 점수 |
|------|------|
| 좋음 | ≤ 0.1 |
| 개선 필요 | 0.1 ~ 0.25 |
| 나쁨 | > 0.25 |

### 3-2. 측정

```js
import { onCLS } from 'web-vitals';
onCLS(console.log);
```

### 3-3. 개선 방법

**이미지/비디오 크기 명시:**

```html
<!-- ✅ width/height 명시 → 브라우저가 공간 예약 -->
<img src="/photo.jpg" width="600" height="400" alt="사진" />

<!-- ✅ CSS aspect-ratio 사용 -->
<style>
  .video-container { aspect-ratio: 16 / 9; }
</style>
```

**웹폰트 레이아웃 이동 방지:**

```css
@font-face {
  font-family: 'CustomFont';
  src: url('/fonts/custom.woff2') format('woff2');
  font-display: swap; /* 또는 optional */
  /* size-adjust로 대체 폰트와 크기 맞춤 */
  size-adjust: 105%;
}
```

**동적 콘텐츠 공간 예약:**

```css
/* 광고/배너 등 동적 삽입 요소에 최소 높이 지정 */
.ad-slot {
  min-height: 250px;
}

/* 스켈레톤 UI로 공간 확보 */
.skeleton {
  width: 100%;
  height: 200px;
  background: linear-gradient(90deg, #f0f0f0 25%, #e0e0e0 50%, #f0f0f0 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}
```

**애니메이션은 transform 사용:**

```css
/* ❌ top/left 변경 → 레이아웃 이동 유발 */
.bad { top: 10px; }

/* ✅ transform → 레이아웃 이동 없음 */
.good { transform: translateY(10px); }
```

---

## 4. Lighthouse 사용법

### 4-1. Chrome DevTools

1. DevTools 열기 (F12)
2. **Lighthouse** 탭 선택
3. 카테고리: Performance 체크
4. 모드: Navigation / Timespan / Snapshot
5. "Analyze page load" 클릭

### 4-2. CLI

```bash
# 설치
npm install -g lighthouse

# 실행
lighthouse https://example.com --output html --output-path report.html

# 모바일 시뮬레이션 (기본값)
lighthouse https://example.com --preset=desktop  # 데스크톱 모드
```

### 4-3. 주요 확인 항목

- Performance 점수 (LCP, INP, CLS 포함)
- Opportunities: 개선 가능한 항목과 예상 절감 시간
- Diagnostics: 성능에 영향을 주는 세부 사항
- Treemap: JS 번들 크기 시각화

---

## 5. web-vitals 라이브러리

### 5-1. 설치 및 사용

```bash
npm install web-vitals
```

```tsx
import { onCLS, onINP, onLCP } from 'web-vitals';

function sendToAnalytics(metric: any) {
  const body = JSON.stringify({
    name: metric.name,
    value: metric.value,
    rating: metric.rating, // 'good' | 'needs-improvement' | 'poor'
    id: metric.id,
  });
  navigator.sendBeacon('/api/vitals', body);
}

onCLS(sendToAnalytics);
onINP(sendToAnalytics);
onLCP(sendToAnalytics);
```

### 5-2. Next.js에서 사용

```tsx
// app/components/WebVitals.tsx
'use client';

import { useReportWebVitals } from 'next/web-vitals';

export function WebVitals() {
  useReportWebVitals((metric) => {
    console.log(metric.name, metric.value, metric.rating);
  });
  return null;
}
```

---

## 6. Core Web Vitals 개선 요약표

| 지표 | 주요 원인 | 핵심 개선 |
|------|----------|----------|
| LCP | 큰 이미지, 느린 서버, 렌더 블로킹 리소스 | 이미지 최적화, 프리로드, CDN |
| INP | 무거운 JS, 긴 태스크, 과도한 리렌더링 | 코드 분할, 디바운스, 웹워커 |
| CLS | 크기 미지정 미디어, 동적 삽입, 웹폰트 | 크기 명시, font-display, 공간 예약 |

---

## 7. 체크리스트

- [ ] LCP/INP/CLS 각각의 정의와 좋음/나쁨 기준값을 아는가?
- [ ] LCP 개선을 위한 이미지 최적화, 프리로드 방법을 적용할 수 있는가?
- [ ] INP 개선을 위한 이벤트 핸들러 최적화 전략을 설명할 수 있는가?
- [ ] CLS를 유발하는 원인과 방지 방법을 아는가?
- [ ] Lighthouse와 web-vitals 라이브러리를 사용할 수 있는가?
