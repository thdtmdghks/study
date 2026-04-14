# Day 43: 성능 — Core Web Vitals (LCP, INP, CLS) 측정과 개선

## 핵심 질문
> **Core Web Vitals 각 지표를 개선하는 구체적 방법은?**
>
> - **LCP**: 최대 콘텐츠 요소의 로딩 속도 → 이미지 최적화, 폰트 프리로드, TTFB 단축
> - **INP**: 사용자 인터랙션에 대한 응답 지연 → 이벤트 핸들러 경량화, 메인 스레드 양보, 웹워커 활용
> - **CLS**: 예기치 않은 레이아웃 이동 → 크기 명시, 폰트 swap, 동적 콘텐츠 공간 예약

> ※ 2024년 3월부터 INP가 FID(First Input Delay)를 공식 대체했다. FID는 첫 입력의 지연만 측정했지만, INP는 모든 상호작용의 응답성을 측정한다.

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

---

## 면접 질문 & 답변

### Q1. LCP, INP, CLS 각각의 정의와 좋음 기준값을 설명해주세요.

**LCP(Largest Contentful Paint)**는 뷰포트 내 가장 큰 콘텐츠 요소(이미지, 텍스트 블록 등)가 렌더링 완료되는 시점으로, 2.5초 이하가 좋음입니다. 사용자가 "페이지가 로드됐다"고 느끼는 시점을 측정합니다.

**INP(Interaction to Next Paint)**는 사용자 인터랙션(클릭, 탭, 키 입력)부터 다음 화면 업데이트까지의 지연 시간으로, 200ms 이하가 좋음입니다. 페이지 수명 동안 가장 느린 인터랙션(상위 이상치 제외)을 대표값으로 사용합니다.

**CLS(Cumulative Layout Shift)**는 페이지 수명 동안 발생하는 예기치 않은 레이아웃 이동의 누적 점수로, 0.1 이하가 좋음입니다. 사용자 입력 500ms 이내의 이동은 제외됩니다.

### Q2. Lighthouse의 Performance 점수가 낮을 때 어떤 순서로 개선하나요?

먼저 Lighthouse 리포트의 **Opportunities** 섹션을 확인합니다. 여기에 예상 절감 시간이 큰 순서로 개선 항목이 나열됩니다. 일반적으로 가장 효과가 큰 순서는: (1) 렌더 블로킹 리소스 제거 (2) 이미지 최적화(차세대 포맷, 적절한 크기) (3) 미사용 JS/CSS 제거(코드 스플리팅)입니다. 그 다음 **Diagnostics** 섹션에서 DOM 크기, 메인 스레드 작업 시간 등 세부 사항을 확인합니다. Coverage 탭으로 미사용 코드 비율을 파악하고, Treemap으로 번들 크기를 시각화하여 병목을 식별합니다. 개선 후 반드시 재측정하여 효과를 검증합니다.

### Q3. CLS가 발생하는 주요 원인과 방지 방법은?

주요 원인은 세 가지입니다. 첫째, **크기가 지정되지 않은 이미지/비디오**가 로드되면서 레이아웃을 밀어냅니다. `width`/`height` 속성이나 `aspect-ratio` CSS로 공간을 미리 예약하여 방지합니다. 둘째, **웹폰트 로딩** 시 폴백 폰트와 크기 차이로 텍스트가 이동합니다. `font-display: swap`과 `size-adjust`로 폴백 폰트 크기를 맞추어 방지합니다. 셋째, **동적으로 삽입되는 콘텐츠**(광고, 배너, 쿠키 동의 등)가 기존 콘텐츠를 밀어냅니다. `min-height`로 공간을 예약하거나, 기존 콘텐츠 위가 아닌 아래에 삽입하여 방지합니다. 또한 애니메이션은 `top`/`left` 대신 `transform`을 사용해야 레이아웃 이동을 유발하지 않습니다.

---

## 핵심 질문에 대한 답변

### Core Web Vitals 각 지표 개선 방법

**LCP 개선**의 핵심은 가장 큰 콘텐츠 요소를 최대한 빨리 렌더링하는 것입니다. 히어로 이미지에는 `fetchpriority="high"`와 `loading="eager"`를 설정하고, WebP/AVIF 같은 차세대 포맷으로 파일 크기를 줄입니다. `<link rel="preload">`로 LCP 리소스를 미리 로드하고, `<link rel="preconnect">`로 외부 도메인 연결을 사전 수행합니다. 서버 측에서는 CDN 활용, DB 쿼리 최적화, HTTP/2 사용으로 TTFB를 단축합니다. 렌더 블로킹 CSS/JS를 최소화하고, 크리티컬 CSS를 인라인으로 삽입하는 것도 효과적입니다.

**INP 개선**의 핵심은 이벤트 핸들러의 실행 시간을 줄이고 메인 스레드를 양보하는 것입니다. 무거운 동기 연산은 `startTransition`으로 우선순위를 낮추거나 Web Worker로 분리합니다. 검색 입력 같은 고빈도 이벤트에는 디바운스를 적용하고, 불필요한 리렌더링을 `React.memo`, `useMemo`로 방지합니다. 긴 태스크는 `setTimeout(fn, 0)` 또는 `scheduler.yield()`로 청크 단위로 분할하여 브라우저가 렌더링할 기회를 줍니다. 코드 스플리팅으로 초기 JS 크기를 줄이는 것도 간접적으로 INP를 개선합니다.

**CLS 개선**의 핵심은 레이아웃 이동을 사전에 방지하는 것입니다. 모든 이미지와 비디오에 `width`/`height`를 명시하거나 `aspect-ratio`를 설정하여 브라우저가 로드 전에 공간을 예약하도록 합니다. 웹폰트에는 `font-display: swap`을 적용하고, `size-adjust`로 폴백 폰트와 크기를 맞춥니다. 광고나 배너 같은 동적 콘텐츠에는 `min-height`로 공간을 확보하고, 스켈레톤 UI를 활용합니다. CSS 애니메이션은 `top`/`left` 대신 `transform`을 사용하여 레이아웃 트리거를 피합니다.