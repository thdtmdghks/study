# Day 18: 브라우저 렌더링 파이프라인

## 핵심 질문
> 브라우저가 HTML을 받아서 화면에 그리기까지의 전체 과정은?

---

## 개념 설명

### 1. 전체 렌더링 파이프라인 개요

```
  네트워크 응답 (HTML 바이트)
        │
        ▼
  ┌─────────────┐     ┌─────────────┐
  │  HTML 파싱   │     │  CSS 파싱    │
  │ (토큰화→트리) │     │  (CSSOM)    │
  └──────┬──────┘     └──────┬──────┘
         │                    │
         ▼                    ▼
       DOM 트리           CSSOM 트리
         │                    │
         └────────┬───────────┘
                  ▼
           ┌────────────┐
           │  렌더 트리   │  (DOM + CSSOM 결합)
           │  구축       │
           └─────┬──────┘
                 ▼
           ┌────────────┐
           │  Layout     │  (요소 크기·위치 계산)
           │  (리플로우)  │
           └─────┬──────┘
                 ▼
           ┌────────────┐
           │  Paint      │  (픽셀 채우기)
           │  (리페인트)  │
           └─────┬──────┘
                 ▼
           ┌────────────┐
           │ Composite   │  (레이어 합성, GPU)
           └─────┬──────┘
                 ▼
              화면 출력
```

### 2. HTML 파싱: 토큰화 → 트리 구축

브라우저는 HTML 바이트를 다음 단계로 처리한다:

```
바이트 → 문자 → 토큰 → 노드 → DOM 트리
```

#### 토큰화 (Tokenization)

HTML 텍스트를 토큰(시작 태그, 종료 태그, 속성, 텍스트)으로 분해한다.

```html
<div class="box"><p>Hello</p></div>
```

```
토큰 흐름:
StartTag: div (class="box")
  StartTag: p
    Character: "Hello"
  EndTag: p
EndTag: div
```

#### DOM 트리 구축

토큰을 기반으로 부모-자식 관계의 트리를 구성한다.

```
document
 └─ html
     ├─ head
     └─ body
         └─ div.box
             └─ p
                 └─ "Hello"
```

파서는 HTML을 위에서 아래로 읽으며 점진적으로(incremental) 트리를 구축한다. `<script>` 태그를 만나면 파싱을 중단하고 스크립트를 실행한다(파서 차단).

### 3. CSS 파싱과 CSSOM

CSS도 HTML과 유사하게 파싱되어 CSSOM(CSS Object Model) 트리를 구성한다.

```css
body { font-size: 16px; }
.box { width: 200px; background: blue; }
.box p { color: white; }
```

```
CSSOM 트리:
body
 ├─ font-size: 16px
 └─ .box
     ├─ width: 200px
     ├─ background: blue
     └─ p
         └─ color: white
```

CSSOM은 CSS의 캐스케이딩 규칙(우선순위, 상속)을 반영한 최종 스타일 정보를 담는다. CSSOM 구축이 완료되기 전까지 렌더 트리를 만들 수 없으므로, CSS는 **렌더링 차단 리소스**다.

### 4. 렌더 트리 구축

DOM과 CSSOM을 결합하여 화면에 실제로 표시될 요소만 포함하는 렌더 트리를 만든다.

```
렌더 트리 규칙:
✅ 화면에 보이는 요소 포함
❌ display: none → 제외
❌ <head>, <script>, <meta> → 제외
⚠️ visibility: hidden → 포함 (공간 차지)
```

```
DOM 트리              렌더 트리
─────────            ──────────
html                 body
 ├─ head (제외)        └─ div.box (width:200px, bg:blue)
 └─ body                  └─ p (color:white)
     └─ div.box               └─ "Hello"
         ├─ p
         └─ span (display:none → 제외)
```

### 5. Layout (리플로우)

렌더 트리의 각 노드에 대해 뷰포트 내 정확한 위치와 크기를 계산한다.

```
┌─ 뷰포트 (1024px) ──────────────────────┐
│                                         │
│  ┌─ div.box ─────────────┐              │
│  │ x: 0, y: 0            │              │
│  │ width: 200px           │              │
│  │ height: 계산됨          │              │
│  │  ┌─ p ──────────────┐ │              │
│  │  │ x: 0, y: 0       │ │              │
│  │  │ "Hello"           │ │              │
│  │  └──────────────────┘ │              │
│  └───────────────────────┘              │
└─────────────────────────────────────────┘
```

- 상대 단위(`%`, `em`, `vh`)를 절대 픽셀 값으로 변환
- 박스 모델(margin, border, padding, content) 계산
- 플로트, 플렉스박스, 그리드 등 레이아웃 알고리즘 적용

### 6. Paint (리페인트)

레이아웃 정보를 바탕으로 실제 픽셀을 채운다. 텍스트, 색상, 이미지, 그림자, 보더 등 시각적 속성을 그린다.

페인트는 여러 레이어에 걸쳐 수행되며, 페인트 순서는 다음과 같다:

```
1. 배경색 (background-color)
2. 배경이미지 (background-image)
3. 보더 (border)
4. 자식 요소
5. 아웃라인 (outline)
```

### 7. Composite (합성)

여러 레이어를 올바른 순서로 합성하여 최종 화면을 만든다. GPU에서 처리되므로 매우 빠르다.

```
레이어 합성 과정:

Layer 3 (z-index: 2)  ─┐
Layer 2 (z-index: 1)  ─┼─→  GPU 합성  →  최종 화면
Layer 1 (배경)         ─┘
```

별도 합성 레이어가 생성되는 조건:
- `transform`, `opacity` 애니메이션
- `will-change` 속성
- `<video>`, `<canvas>` 요소
- `position: fixed`

### 8. Critical Rendering Path (CRP)

HTML 수신부터 첫 화면 렌더링까지의 최소 경로를 말한다.

```
CRP 최적화 전략:

1. 크리티컬 리소스 수 최소화
   └─ 불필요한 CSS/JS 제거, 코드 스플리팅

2. 크리티컬 바이트 수 최소화
   └─ 압축(gzip/brotli), 미니파이

3. 크리티컬 경로 길이 최소화
   └─ CSS 인라인, async/defer, preload
```

### 9. script 태그 위치와 async/defer

```html
<!-- 1. 기본: 파서 차단 -->
<script src="app.js"></script>
<!-- HTML 파싱 중단 → JS 다운로드 → JS 실행 → 파싱 재개 -->

<!-- 2. async: 비동기 다운로드, 다운 완료 즉시 실행 -->
<script async src="analytics.js"></script>
<!-- HTML 파싱과 병렬 다운로드 → 다운 완료 시 파싱 중단 후 실행 -->

<!-- 3. defer: 비동기 다운로드, DOM 파싱 완료 후 실행 -->
<script defer src="app.js"></script>
<!-- HTML 파싱과 병렬 다운로드 → 파싱 완료 후 순서대로 실행 -->
```

```
기본 <script>:
HTML ──██████──┃다운로드┃──┃실행┃──██████──

async:
HTML ──████████████──┃실행┃──██████──
                ┃다운로드┃↗

defer:
HTML ──██████████████████████──┃실행┃
                ┃다운로드┃
```

| 속성 | 다운로드 | 실행 시점 | 실행 순서 보장 | 용도 |
|------|---------|-----------|---------------|------|
| 없음 | 파서 차단 | 즉시 | ✅ | DOM 의존 인라인 스크립트 |
| `async` | 병렬 | 다운 완료 즉시 | ❌ | 독립적 스크립트 (분석, 광고) |
| `defer` | 병렬 | DOMContentLoaded 전 | ✅ | DOM 의존 스크립트 |

### 10. DevTools Performance 탭 활용

- Performance 탭에서 녹화 → 페이지 로드 과정의 타임라인 확인
- Parse HTML, Recalculate Style, Layout, Paint, Composite 각 단계 시간 측정
- Main 스레드의 Long Task(50ms 초과) 식별
- 네트워크 워터폴에서 리소스 로딩 순서와 차단 관계 파악

---

## 예시

### CRP 최적화 적용 HTML

```html
<!DOCTYPE html>
<html>
<head>
  <!-- 크리티컬 CSS 인라인 -->
  <style>
    body { margin: 0; font-family: sans-serif; }
    .hero { height: 100vh; background: #333; color: #fff; }
  </style>

  <!-- 비크리티컬 CSS는 비동기 로드 -->
  <link rel="preload" href="styles.css" as="style"
        onload="this.onload=null;this.rel='stylesheet'">

  <!-- 메인 스크립트는 defer -->
  <script defer src="app.js"></script>

  <!-- 독립 스크립트는 async -->
  <script async src="analytics.js"></script>
</head>
<body>
  <section class="hero">
    <h1>First Contentful Paint 최적화</h1>
  </section>
</body>
</html>
```

---

## 실무 활용

1. **FCP/LCP 최적화**: 크리티컬 CSS를 인라인하고 나머지는 비동기 로드하여 First Contentful Paint를 앞당긴다.
2. **defer 기본 사용**: 대부분의 JS는 `defer`로 로드하여 HTML 파싱을 차단하지 않는다.
3. **폰트 최적화**: `font-display: swap`과 `<link rel="preload">`로 FOIT(Flash of Invisible Text)를 방지한다.
4. **서버 사이드 렌더링(SSR)**: 서버에서 완성된 HTML을 보내 CRP를 단축하고 초기 렌더링 속도를 높인다.

---

## 면접 질문 & 답변

### Q1. CSS가 렌더링 차단 리소스인 이유는?

렌더 트리는 DOM과 CSSOM을 결합하여 만들어진다. CSSOM이 완성되지 않으면 렌더 트리를 구축할 수 없고, 따라서 Layout과 Paint도 진행할 수 없다. 브라우저가 CSSOM 없이 렌더링하면 스타일이 적용되지 않은 콘텐츠가 잠깐 보이는 FOUC(Flash of Unstyled Content) 현상이 발생하므로, 의도적으로 CSS 로딩이 완료될 때까지 렌더링을 차단한다.

### Q2. DOMContentLoaded와 load 이벤트의 차이는?

`DOMContentLoaded`는 HTML 파싱이 완료되고 DOM 트리가 구축된 시점에 발생한다. 외부 이미지, 스타일시트, 서브프레임 로딩은 기다리지 않는다. `load` 이벤트는 이미지, CSS, iframe 등 모든 리소스 로딩이 완료된 후 발생한다. 일반적으로 DOM 조작 스크립트는 `DOMContentLoaded`에, 전체 페이지 로딩 완료 후 실행할 로직은 `load`에 바인딩한다.

### Q3. async와 defer를 동시에 지정하면 어떻게 되는가?

`async`와 `defer`를 동시에 지정하면 `async`가 우선한다. 단, `async`를 지원하지 않는 구형 브라우저에서는 `defer`로 폴백된다. 이 패턴은 하위 호환성을 위해 사용되기도 하지만, 현대 브라우저에서는 둘 중 하나만 명시하는 것이 명확하다.

---

## 핵심 질문 답변

> **브라우저가 HTML을 받아서 화면에 그리기까지의 전체 과정은?**

1. **HTML 파싱**: 바이트 → 문자 → 토큰 → 노드 → DOM 트리 구축. 파서는 위에서 아래로 점진적으로 처리하며, `<script>` 태그를 만나면 파싱을 중단한다.

2. **CSS 파싱**: 외부/내부 CSS를 파싱하여 CSSOM 트리를 구축한다. CSSOM이 완성될 때까지 렌더링이 차단된다.

3. **렌더 트리 구축**: DOM과 CSSOM을 결합하여 화면에 표시될 요소만 포함하는 렌더 트리를 만든다. `display: none` 요소는 제외된다.

4. **Layout (리플로우)**: 렌더 트리의 각 노드에 대해 뷰포트 내 정확한 위치와 크기를 픽셀 단위로 계산한다.

5. **Paint (리페인트)**: 레이아웃 정보를 바탕으로 배경, 텍스트, 보더 등 시각적 속성을 픽셀로 그린다. 여러 레이어에 걸쳐 수행된다.

6. **Composite (합성)**: 여러 페인트 레이어를 GPU에서 올바른 순서로 합성하여 최종 화면을 출력한다.

이 전체 과정을 Critical Rendering Path라 하며, 각 단계를 최적화하는 것이 웹 성능의 핵심이다.
