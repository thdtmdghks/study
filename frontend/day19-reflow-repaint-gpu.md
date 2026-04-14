# Day 19: 리플로우/리페인트, 합성 레이어, GPU 가속, will-change

## 핵심 질문
> 어떤 CSS 속성 변경이 리플로우를 일으키고 어떤 것이 합성만으로 처리되는가?

---

## 개념 설명

### 1. 렌더링 비용 3단계

Day 18에서 배운 렌더링 파이프라인에서, CSS 속성 변경 시 어느 단계부터 다시 실행되는지에 따라 비용이 달라진다.

```
비용 높음 ◀──────────────────────────────▶ 비용 낮음

┌──────────┐   ┌──────────┐   ┌──────────┐
│  Layout   │──▶│  Paint   │──▶│Composite │
│ (리플로우) │   │(리페인트) │   │  (합성)   │
└──────────┘   └──────────┘   └──────────┘
  width 변경      color 변경    transform 변경
  → 3단계 모두    → 2단계       → 1단계만
```

### 2. 리플로우 (Reflow / Layout) 트리거

요소의 기하학적 속성(크기, 위치)이 변경되면 Layout부터 다시 계산한다. 가장 비용이 큰 작업이다.

#### 리플로우를 일으키는 속성

```
크기 관련:    width, height, min-height, max-width, padding, margin, border-width
위치 관련:    top, left, right, bottom, position
텍스트 관련:  font-size, font-family, font-weight, line-height, text-align
레이아웃:     display, float, clear, overflow, flex 속성, grid 속성
기타:         box-sizing, vertical-align, white-space
```

#### 리플로우를 강제하는 JS 속성/메서드

```js
// 아래 속성을 읽으면 브라우저가 최신 레이아웃을 보장하기 위해 강제 리플로우 실행
element.offsetTop / offsetLeft / offsetWidth / offsetHeight
element.clientTop / clientLeft / clientWidth / clientHeight
element.scrollTop / scrollLeft / scrollWidth / scrollHeight
element.getBoundingClientRect()
window.getComputedStyle(element)
```

#### Layout Thrashing (강제 동기 레이아웃)

```js
// ❌ 읽기-쓰기가 반복되면 매번 리플로우 발생
for (const el of elements) {
  const h = el.offsetHeight;        // 읽기 → 강제 리플로우
  el.style.height = h + 10 + 'px';  // 쓰기 → 레이아웃 무효화
}

// ✅ 읽기를 먼저 일괄 수행
const heights = [...elements].map(el => el.offsetHeight);
elements.forEach((el, i) => {
  el.style.height = heights[i] + 10 + 'px';
});
```

### 3. 리페인트 (Repaint) 트리거

요소의 시각적 속성만 변경되고 기하학적 속성은 변하지 않을 때 발생한다. Layout을 건너뛰고 Paint부터 실행한다.

```
리페인트만 일으키는 속성:
  color, background-color, background-image
  visibility, outline, outline-color
  box-shadow, text-decoration, border-style
  border-radius (크기 변경 없을 때)
```

```js
// 리페인트만 발생 (리플로우 없음)
element.style.color = 'red';
element.style.backgroundColor = '#f0f0f0';
```

### 4. 합성만으로 처리되는 속성 (Compositor-only)

Layout과 Paint를 모두 건너뛰고 GPU의 합성 단계에서만 처리된다. 가장 저렴한 변경이다.

```
합성만 트리거하는 속성:
  transform (translate, scale, rotate, skew)
  opacity
  filter (※ 별도 합성 레이어로 승격된 요소에서만. 일반 요소에서는 Paint를 트리거함)
```

```
비교:

left/top 애니메이션:
  매 프레임: Layout → Paint → Composite  (메인 스레드 사용)

transform 애니메이션:
  매 프레임: Composite만  (GPU에서 처리, 메인 스레드 비차단)
```

```css
/* ❌ 리플로우 발생 — 매 프레임 Layout 재계산 */
.box {
  transition: left 0.3s;
}
.box:hover {
  left: 100px;
}

/* ✅ 합성만 — GPU에서 처리, 60fps 유지 */
.box {
  transition: transform 0.3s;
}
.box:hover {
  transform: translateX(100px);
}
```

### 5. 합성 레이어 (Compositing Layer)

브라우저는 특정 조건에서 요소를 별도의 합성 레이어로 승격(promote)시킨다. 각 레이어는 독립적으로 GPU에서 처리된다.

#### 레이어 생성 조건

```
자동 승격:
  - transform: translateZ(0) 또는 translate3d()
  - will-change: transform | opacity
  - opacity 애니메이션 (1 미만)
  - position: fixed
  - <video>, <canvas>, <iframe>
  - CSS filter, backdrop-filter
  - mix-blend-mode

암묵적 승격 (Implicit Compositing):
  - 합성 레이어 위에 겹치는(overlap) 요소도 자동 승격
```

```
레이어 구조 예시:

┌─────────────────────────────┐
│  Layer 3: 모달 (will-change) │  ← GPU 레이어
├─────────────────────────────┤
│  Layer 2: 헤더 (fixed)       │  ← GPU 레이어
├─────────────────────────────┤
│  Layer 1: 메인 콘텐츠        │  ← 기본 레이어
└─────────────────────────────┘
```

#### 레이어 폭발 (Layer Explosion)

```css
/* ❌ 위험: 수백 개 요소가 각각 레이어로 승격 */
.card {
  will-change: transform;  /* 모든 카드가 GPU 레이어 */
}

/* ✅ 필요한 요소에만 적용 */
.card.animating {
  will-change: transform;
}
```

레이어가 과도하게 생성되면:
- GPU 메모리 폭증 (각 레이어는 비트맵으로 저장)
- 레이어 간 합성 비용 증가
- 모바일 기기에서 성능 저하 및 크래시 가능

### 6. GPU 가속

#### will-change

```css
/* 브라우저에 "이 속성이 곧 변경될 것"이라고 힌트 */
.animated-box {
  will-change: transform, opacity;
}
```

`will-change` 사용 규칙:

```css
/* ❌ 모든 요소에 적용 */
* { will-change: transform; }

/* ❌ 너무 많은 속성 */
.box { will-change: transform, opacity, top, left, width, height; }

/* ✅ 애니메이션 직전에 적용, 완료 후 제거 */
.box:hover {
  will-change: transform;
}
.box.animating {
  will-change: transform;
}
```

```js
// JS로 동적 관리
el.addEventListener('mouseenter', () => {
  el.style.willChange = 'transform';
});
el.addEventListener('transitionend', () => {
  el.style.willChange = 'auto';
});
```

#### translateZ(0) 핵(Hack)

```css
/* will-change 이전에 사용되던 GPU 승격 트릭 */
.gpu-accelerated {
  transform: translateZ(0);
  /* 또는 */
  transform: translate3d(0, 0, 0);
}
```

현대 브라우저에서는 `will-change`가 더 명시적이고 권장되는 방법이다.

### 7. Day 6 애니메이션 심화 연결

Day 6에서 배운 CSS 애니메이션/트랜지션의 성능을 이해하는 핵심:

```css
/* 성능 좋은 애니메이션 — 합성만 사용 */
@keyframes slide-in {
  from { transform: translateX(-100%); opacity: 0; }
  to   { transform: translateX(0);     opacity: 1; }
}

/* 성능 나쁜 애니메이션 — 매 프레임 리플로우 */
@keyframes slide-in-bad {
  from { left: -100%; opacity: 0; }
  to   { left: 0;     opacity: 1; }
}
```

```
60fps 달성 조건:
  1프레임 = 1000ms / 60 ≈ 16.67ms

  리플로우 포함 시: Layout(5ms) + Paint(4ms) + Composite(2ms) = 11ms
  → JS 실행 시간 5ms만 남음, 쉽게 프레임 드롭

  합성만 사용 시: Composite(2ms)
  → JS 실행 시간 14ms 확보, 여유로운 60fps
```

### 8. DevTools Layers 패널 활용

- Chrome DevTools → More tools → Layers
- 3D 뷰에서 합성 레이어 시각적 확인
- 각 레이어의 메모리 사용량, 생성 이유 확인
- Rendering 탭 → Paint flashing: 리페인트 영역 녹색 하이라이트
- Rendering 탭 → Layout Shift Regions: 레이아웃 변경 영역 표시
- Performance 탭에서 Layout/Paint 이벤트 시간 측정

---

## 예시

### 성능 최적화 전후 비교

```css
/* ❌ Before: 리플로우 유발 애니메이션 */
.sidebar {
  position: absolute;
  left: -300px;
  transition: left 0.3s ease;
}
.sidebar.open {
  left: 0;
}

/* ✅ After: 합성만 사용하는 애니메이션 */
.sidebar {
  transform: translateX(-100%);
  transition: transform 0.3s ease;
  will-change: transform;
}
.sidebar.open {
  transform: translateX(0);
}
```

### 스크롤 성능 최적화

```css
/* 고정 헤더 — 별도 레이어로 승격하여 스크롤 시 리페인트 방지 */
.header {
  position: fixed;
  top: 0;
  will-change: transform; /* 합성 레이어 승격 */
}
```

```js
// ❌ 스크롤 이벤트에서 레이아웃 속성 읽기
window.addEventListener('scroll', () => {
  const rect = element.getBoundingClientRect(); // 강제 리플로우
  element.style.top = rect.top + 'px';
});

// ✅ IntersectionObserver 사용
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    entry.target.classList.toggle('visible', entry.isIntersecting);
  });
});
observer.observe(element);
```

---

## 실무 활용

1. **애니메이션 속성 선택**: `transform`과 `opacity`만 애니메이션하여 60fps를 보장한다. `width`, `height`, `top`, `left` 애니메이션은 피한다.
2. **will-change 관리**: 항상 켜두지 말고, 애니메이션 시작 직전에 적용하고 완료 후 제거한다.
3. **Layout Thrashing 방지**: DOM 읽기와 쓰기를 분리하거나, `requestAnimationFrame`으로 배치 처리한다.
4. **모바일 최적화**: GPU 메모리가 제한적이므로 레이어 수를 최소화한다. DevTools Layers 패널로 모니터링한다.

---

## 면접 질문 & 답변

### Q1. requestAnimationFrame이 리플로우 최적화에 도움이 되는 이유는?

`requestAnimationFrame`(rAF)은 브라우저의 다음 리페인트 직전에 콜백을 실행한다. 여러 DOM 변경을 하나의 rAF 콜백에 모으면, 브라우저가 한 프레임 내에서 배치 처리하여 리플로우를 최소화한다. 또한 탭이 비활성화되면 rAF가 중단되어 불필요한 연산을 방지한다. `setTimeout`/`setInterval`은 프레임 타이밍과 무관하게 실행되므로 프레임 드롭이 발생할 수 있다.

### Q2. 합성 레이어가 항상 좋은 것은 아닌 이유는?

각 합성 레이어는 GPU 메모리에 별도의 비트맵 텍스처로 저장된다. 레이어가 과도하게 생성되면(레이어 폭발) GPU 메모리가 부족해지고, 레이어 간 합성 비용도 증가한다. 특히 모바일 기기에서는 GPU 메모리가 제한적이므로 성능 저하나 크래시가 발생할 수 있다. 또한 암묵적 합성(겹치는 요소의 자동 승격)으로 의도치 않은 레이어가 생성될 수 있어, DevTools Layers 패널로 모니터링해야 한다.

### Q3. CSS containment(contain 속성)는 리플로우 최적화에 어떻게 도움이 되는가?

`contain` 속성은 브라우저에게 해당 요소의 렌더링이 외부와 독립적임을 알려준다. `contain: layout`은 해당 요소 내부의 레이아웃 변경이 외부에 영향을 주지 않음을 보장하여, 리플로우 범위를 해당 서브트리로 제한한다. `contain: paint`는 자식 요소가 부모 경계 밖에 그려지지 않음을 보장하여 리페인트 범위를 제한한다. `contain: strict`(`size + layout + paint`)는 가장 강력한 격리를 제공한다.

```css
.widget {
  contain: layout paint; /* 내부 변경이 외부에 영향 없음 */
}
```

---

## 핵심 질문 답변

> **어떤 CSS 속성 변경이 리플로우를 일으키고 어떤 것이 합성만으로 처리되는가?**

CSS 속성 변경은 렌더링 파이프라인의 어느 단계를 다시 실행하는지에 따라 3가지로 분류된다:

1. **리플로우 트리거** (Layout → Paint → Composite 전체 재실행):
   - 기하학적 속성: `width`, `height`, `margin`, `padding`, `border-width`, `font-size`, `top`, `left`, `display`, `position`, `float`, `flex`, `grid` 관련 속성
   - 가장 비용이 크며, 변경된 요소뿐 아니라 주변 요소의 레이아웃도 연쇄적으로 재계산된다.

2. **리페인트 트리거** (Paint → Composite 재실행, Layout 건너뜀):
   - 시각적 속성: `color`, `background-color`, `visibility`, `box-shadow`, `outline`, `text-decoration`
   - 레이아웃 재계산은 없지만 픽셀을 다시 그려야 한다.

3. **합성만** (Composite만 재실행, Layout과 Paint 모두 건너뜀):
   - `transform`과 `opacity`
   - GPU에서 기존 레이어의 위치/투명도만 변경하므로 메인 스레드를 차단하지 않는다.
   - 60fps 애니메이션을 위해 이 두 속성만 사용하는 것이 핵심 원칙이다.
