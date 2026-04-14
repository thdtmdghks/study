# Day 45: 성능 — 이미지 최적화 & 폰트 최적화

## 핵심 질문
> **srcset과 sizes 속성이 브라우저의 이미지 선택을 어떻게 도와주는가?**

`srcset`은 브라우저에게 **사용 가능한 이미지 후보 목록과 각 이미지의 실제 너비(또는 픽셀 밀도)**를 알려주고, `sizes`는 **뷰포트 조건별로 이미지가 차지할 레이아웃 너비**를 알려준다. 브라우저는 이 두 정보를 조합하여 현재 뷰포트 크기, 디바이스 픽셀 비율(DPR), 네트워크 상태 등을 고려해 **가장 적합한 이미지를 자율적으로 선택**한다. CSS가 파싱되기 전에 이미지 프리로드가 시작되므로, HTML 마크업 단계에서 힌트를 제공하는 것이 핵심이다.

---

## 1. 이미지 포맷: WebP / AVIF / 폴백

| 포맷 | 압축 | 브라우저 지원 | 특징 |
|------|------|-------------|------|
| JPEG | 손실 | 모든 브라우저 | 사진에 적합, 투명도 미지원 |
| PNG | 무손실 | 모든 브라우저 | 투명도 지원, 파일 크기 큼 |
| WebP | 손실/무손실 | 95%+ | JPEG 대비 25~35% 작음 |
| AVIF | 손실/무손실 | 85%+ | WebP 대비 20~30% 추가 절감, 인코딩 느림 |

### `<picture>`와 `<source>`를 이용한 포맷 폴백

```html
<picture>
  <source srcset="/img/hero.avif" type="image/avif">
  <source srcset="/img/hero.webp" type="image/webp">
  <img src="/img/hero.jpg" alt="히어로 이미지" width="800" height="400">
</picture>
```

- 브라우저는 위에서 아래로 지원 가능한 첫 번째 `<source>`를 선택한다.
- `<img>`는 **필수** — 폴백이자 접근성(alt)을 담당한다.
- `width`/`height` 명시로 CLS(Cumulative Layout Shift)를 방지한다.

---

## 2. Lazy Loading

### 2-1. 네이티브 lazy loading

```html
<img src="/img/photo.jpg" alt="사진" loading="lazy" width="600" height="400">
```

- `loading="lazy"`: 뷰포트에 가까워질 때 로드 시작.
- `loading="eager"`: 즉시 로드 (기본값). LCP 이미지에 사용.
- **주의**: 첫 화면(Above the fold) 이미지에는 `lazy`를 쓰지 않는다.

### 2-2. IntersectionObserver를 이용한 커스텀 lazy loading

```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;
      observer.unobserve(img);
    }
  });
}, { rootMargin: '200px' });

document.querySelectorAll('img[data-src]').forEach((img) => observer.observe(img));
```

```html
<img data-src="/img/lazy.jpg" alt="지연 로드 이미지" width="400" height="300">
```

- `rootMargin: '200px'`으로 뷰포트 진입 200px 전에 미리 로드 시작.
- 네이티브 `loading="lazy"`보다 세밀한 제어가 필요할 때 사용.

---

## 3. srcset과 sizes — 반응형 이미지

### 3-1. 너비 서술자(w descriptor)

```html
<img
  srcset="
    /img/photo-400.jpg  400w,
    /img/photo-800.jpg  800w,
    /img/photo-1200.jpg 1200w
  "
  sizes="
    (max-width: 600px) 100vw,
    (max-width: 1024px) 50vw,
    33vw
  "
  src="/img/photo-800.jpg"
  alt="반응형 사진"
>
```

**동작 원리:**
1. 브라우저가 `sizes`를 평가 → 현재 뷰포트에서 이미지가 차지할 CSS 픽셀 너비 결정.
2. DPR을 곱해 필요한 실제 픽셀 너비 계산.
3. `srcset`에서 가장 적합한 이미지 선택.

**예시:** 뷰포트 500px, DPR 2x → `sizes` 평가 결과 `100vw` = 500px → 필요 너비 500 × 2 = 1000px → `photo-1200.jpg` 선택.

### 3-2. 픽셀 밀도 서술자(x descriptor)

```html
<img
  srcset="/img/logo.png 1x, /img/logo@2x.png 2x, /img/logo@3x.png 3x"
  src="/img/logo.png"
  alt="로고"
>
```

- 고정 크기 이미지(로고, 아이콘)에 적합.
- `w` 서술자와 `x` 서술자는 **혼용 불가**.

### 3-3. `<picture>` + 아트 디렉션

```html
<picture>
  <source media="(max-width: 768px)" srcset="/img/hero-mobile.jpg">
  <source media="(max-width: 1200px)" srcset="/img/hero-tablet.jpg">
  <img src="/img/hero-desktop.jpg" alt="히어로">
</picture>
```

- 뷰포트에 따라 **완전히 다른 이미지**(크롭, 구도 변경)를 보여줄 때 사용.
- `srcset/sizes`는 같은 이미지의 해상도만 다를 때, `<picture>`는 이미지 자체가 다를 때.

---

## 4. Next.js Image 컴포넌트

```jsx
import Image from 'next/image';

export default function Hero() {
  return (
    <Image
      src="/hero.jpg"
      alt="히어로"
      width={1200}
      height={600}
      priority        // LCP 이미지에 사용
      placeholder="blur"
      blurDataURL="data:image/jpeg;base64,..."
    />
  );
}
```

**자동 처리 항목:**
- WebP/AVIF 자동 변환 및 `<picture>` 생성
- `srcset` 자동 생성 (디바이스 크기별)
- lazy loading 기본 적용 (`priority` 미지정 시)
- `width`/`height`로 CLS 방지
- 이미지 리사이징 및 캐싱 (빌드 타임 또는 온디맨드)

---

## 5. 폰트 최적화

### 5-1. font-display

```css
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/Pretendard.woff2') format('woff2');
  font-display: swap;
}
```

| 값 | 동작 | 사용 시점 |
|----|------|----------|
| `auto` | 브라우저 기본 | 권장하지 않음 |
| `block` | 최대 3초 숨김 → 웹폰트 | 아이콘 폰트 |
| `swap` | 즉시 폴백 → 웹폰트 교체 | 본문 텍스트 (권장) |
| `fallback` | 100ms 숨김 → 폴백 → 3초 내 교체 | 균형 잡힌 선택 |
| `optional` | 100ms 숨김 → 캐시 있으면 교체 | 성능 최우선 |

### 5-2. 프리로드

```html
<link rel="preload" href="/fonts/Pretendard.woff2" as="font" type="font/woff2" crossorigin>
```

- `crossorigin` 필수 (폰트는 항상 CORS 요청).
- 크리티컬 폰트만 프리로드 (1~2개).

### 5-3. 서브셋

```css
@font-face {
  font-family: 'Pretendard';
  src: url('/fonts/Pretendard-korean.woff2') format('woff2');
  unicode-range: U+AC00-D7AF; /* 한글 음절 */
}
```

- 전체 폰트 대신 필요한 글리프만 포함 → 파일 크기 대폭 감소.
- Google Fonts는 자동으로 unicode-range 기반 분할 제공.

### 5-4. 가변 폰트 (Variable Font)

```css
@font-face {
  font-family: 'Pretendard Variable';
  src: url('/fonts/PretendardVariable.woff2') format('woff2-variations');
  font-weight: 100 900;
}

body { font-family: 'Pretendard Variable', sans-serif; }
h1 { font-weight: 700; }
p { font-weight: 400; }
```

- 하나의 파일에 모든 굵기/스타일 포함 → 여러 파일 대비 총 용량 절감.
- `font-variation-settings`로 세밀한 축 제어 가능.

---

## 6. Day 5 반응형 연결

Day 5에서 학습한 미디어 쿼리와 반응형 레이아웃이 이미지 최적화와 직결된다:
- `sizes` 속성의 미디어 조건은 CSS 미디어 쿼리와 동일한 문법.
- 반응형 레이아웃에서 이미지가 차지하는 비율을 `sizes`에 정확히 반영해야 최적 이미지가 선택됨.
- 모바일 퍼스트 접근: 작은 이미지를 기본으로, 큰 뷰포트에서 고해상도 제공.

---

## 체크리스트

- [ ] LCP 이미지에 `loading="eager"` + `fetchpriority="high"` 적용
- [ ] `<picture>`로 AVIF → WebP → JPEG 폴백 체인 구성
- [ ] 모든 `<img>`에 `width`/`height` 명시 (CLS 방지)
- [ ] 뷰포트 밖 이미지에 `loading="lazy"` 적용
- [ ] `srcset` + `sizes`로 반응형 이미지 제공
- [ ] 폰트에 `font-display: swap` 적용
- [ ] 크리티컬 폰트 프리로드
- [ ] 한글 폰트 서브셋 적용

---

## 면접 질문 & 답변

### Q1. WebP와 AVIF 포맷의 차이점과 폴백 전략을 설명해주세요.

WebP는 JPEG 대비 25~35% 작은 파일 크기를 제공하며 브라우저 지원율이 95% 이상입니다. AVIF는 WebP보다 20~30% 추가 절감이 가능하지만 인코딩이 느리고 브라우저 지원율이 85% 정도입니다. 폴백 전략은 `<picture>` 요소를 사용하여 `<source srcset="hero.avif" type="image/avif">`, `<source srcset="hero.webp" type="image/webp">`, `<img src="hero.jpg">`순으로 선언합니다. 브라우저는 위에서 아래로 지원 가능한 첫 번째 소스를 선택하므로, 최신 포맷을 먼저 배치하고 JPEG를 최종 폴백으로 둡니다.

### Q2. 이미지 lazy loading 시 주의할 점은 무엇인가요?

가장 중요한 주의점은 **첫 화면(Above the fold)에 보이는 이미지, 특히 LCP 요소에는 `loading="lazy"`를 사용하지 않는 것**입니다. LCP 이미지에 lazy loading을 적용하면 뷰포트에 진입할 때까지 로드가 지연되어 LCP 점수가 악화됩니다. LCP 이미지에는 `loading="eager"`(기본값)과 `fetchpriority="high"`를 사용해야 합니다. 또한 lazy loading 이미지에도 반드시 `width`/`height`를 명시하여 로드 전 공간을 예약해야 CLS를 방지할 수 있습니다. `IntersectionObserver`를 사용한 커스텀 구현 시에는 `rootMargin`을 설정하여 뷰포트 진입 전에 미리 로드를 시작하면 사용자 경험이 개선됩니다.

### Q3. font-display 속성의 swap과 optional의 차이는 무엇인가요?

`font-display: swap`은 웹폰트 로드 전까지 **즉시 폴백 폰트를 표시**하고, 웹폰트가 로드되면 교체합니다. 텍스트가 항상 보이므로 FOIT(Flash of Invisible Text)를 방지하지만, 폰트 교체 시 FOUT(Flash of Unstyled Text)가 발생하여 CLS를 유발할 수 있습니다. 본문 텍스트에 권장됩니다.

`font-display: optional`은 100ms 동안 텍스트를 숨기고, 그 안에 웹폰트가 로드되면 사용하고 아니면 **폴백 폰트를 유지**합니다. 이후 웹폰트가 로드되어도 교체하지 않으므로 CLS가 전혀 발생하지 않습니다. 다음 방문 시 캐시된 폰트를 사용합니다. 성능을 최우선으로 할 때 적합합니다.

---

## 핵심 질문에 대한 답변

### srcset/sizes가 브라우저 이미지 선택을 돕는 원리

브라우저가 이미지를 로드할 때, CSS가 파싱되기 전에 HTML 프리로더가 먼저 이미지 요청을 시작합니다. 이 시점에서 브라우저는 이미지가 화면에서 얼마나 큰 크기로 표시될지 알 수 없습니다. `srcset`과 `sizes`는 이 문제를 해결하기 위해 HTML 마크업 단계에서 브라우저에게 힌트를 제공합니다.

`srcset`은 **사용 가능한 이미지 후보 목록**을 제공합니다. 너비 서술자(`w`)를 사용하면 각 이미지의 실제 픽셀 너비를 알려줍니다. 예를 들어 `photo-400.jpg 400w, photo-800.jpg 800w, photo-1200.jpg 1200w`는 세 가지 크기의 동일한 이미지가 있음을 의미합니다.

`sizes`는 **뷰포트 조건별로 이미지가 차지할 레이아웃 너비**를 알려줍니다. `(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 33vw`는 모바일에서 전체 너비, 태블릿에서 절반, 데스크톱에서 1/3을 차지한다는 의미입니다.

브라우저는 이 두 정보를 조합하여 최적의 이미지를 선택합니다. 구체적으로: (1) `sizes`를 평가하여 현재 뷰포트에서 이미지가 차지할 CSS 픽셀 너비를 결정하고, (2) 디바이스 픽셀 비율(DPR)을 곱해 필요한 실제 픽셀 너비를 계산한 뒤, (3) `srcset`에서 가장 적합한 이미지를 선택합니다. 예를 들어 뷰포트 500px, DPR 2x 환경에서 `sizes` 평가 결과가 `100vw`(500px)이면, 필요 너비는 500 × 2 = 1000px이므로 1200w 이미지가 선택됩니다.

이 메커니즘의 핵심은 **브라우저에게 선택권을 위임**한다는 것입니다. 브라우저는 네트워크 상태, 데이터 절약 모드 등 추가 요소도 고려하여 자율적으로 최적의 이미지를 결정할 수 있습니다.