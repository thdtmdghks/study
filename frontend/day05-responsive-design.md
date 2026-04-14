# Day 5 - CSS: 반응형 디자인, 미디어 쿼리, Container Queries, 모바일 퍼스트

## 핵심 질문

> **모바일 퍼스트 접근방식이 데스크톱 퍼스트보다 유리한 이유는?**

모바일 퍼스트는 가장 제약이 많은 환경(작은 화면, 느린 네트워크)을 기본으로 설계한 뒤, `min-width` 미디어 쿼리로 점진적으로 레이아웃을 확장한다. 이 방식이 유리한 이유는 다음과 같다:

1. **성능**: 모바일 기기는 기본 CSS만 로드하고, 데스크톱 전용 스타일은 조건부로 적용된다
2. **콘텐츠 우선순위**: 작은 화면에서 핵심 콘텐츠를 먼저 정리하면 UX가 명확해진다
3. **점진적 향상(Progressive Enhancement)**: 기능을 추가하는 것이 제거하는 것보다 쉽다
4. **트래픽 현실**: 전 세계 웹 트래픽의 약 60%가 모바일에서 발생한다
5. **CSS 효율성**: `min-width`로 확장하면 오버라이드가 적고 코드가 간결하다

---

## 1. Viewport Units

### 기본 단위

| 단위 | 설명 |
|------|------|
| `vw` | 뷰포트 너비의 1% |
| `vh` | 뷰포트 높이의 1% |
| `vmin` | `vw`와 `vh` 중 작은 값 |
| `vmax` | `vw`와 `vh` 중 큰 값 |

### 새로운 뷰포트 단위 (CSS Values Level 4)

모바일 브라우저에서 주소창이 나타나거나 사라질 때 `vh`가 불안정해지는 문제를 해결한다.

| 단위 | 설명 |
|------|------|
| `dvh` | Dynamic Viewport Height — 주소창 상태에 따라 실시간 변동 |
| `svh` | Small Viewport Height — 주소창이 보일 때(가장 작은 뷰포트) |
| `lvh` | Large Viewport Height — 주소창이 숨겨질 때(가장 큰 뷰포트) |

```css
/* 모바일에서 풀스크린 히어로 섹션 */
.hero {
  height: 100dvh; /* 주소창 변화에 동적 대응 */
}

/* dvh 미지원 브라우저 대비 폴백 */
.hero {
  height: 100vh;
  height: 100dvh;
}
```

---

## 2. Media Queries

### 기본 문법

```css
/* 기본 구조 */
@media <type> and (<condition>) {
  /* 스타일 */
}

/* 예시: 화면 너비 768px 이상일 때 */
@media screen and (min-width: 768px) {
  .container { max-width: 720px; }
}
```

### 자주 쓰는 미디어 특성

```css
/* 방향 */
@media (orientation: landscape) { }

/* 해상도 (고밀도 디스플레이) */
@media (min-resolution: 2dppx) { }

/* 사용자 선호 */
@media (prefers-color-scheme: dark) { }
@media (prefers-reduced-motion: reduce) { }

/* 범위 문법 (Media Queries Level 4) */
@media (768px <= width < 1024px) { }
```

### Breakpoint 전략

#### 권장 Breakpoint 테이블

| 이름 | min-width | 대상 기기 |
|------|-----------|-----------|
| `sm` | `640px` | 큰 모바일 (가로) |
| `md` | `768px` | 태블릿 |
| `lg` | `1024px` | 작은 데스크톱 / 태블릿 가로 |
| `xl` | `1280px` | 데스크톱 |
| `2xl` | `1536px` | 대형 모니터 |

> 이 값은 Tailwind CSS의 기본 breakpoint와 동일하며, 프로젝트 성격에 따라 조정한다.

#### 모바일 퍼스트 적용 예시

```css
/* 기본: 모바일 (1열) */
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

/* 태블릿: 2열 */
@media (min-width: 768px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* 데스크톱: 3열 */
@media (min-width: 1024px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
```

---

## 3. 모바일 퍼스트 vs 데스크톱 퍼스트

| 비교 항목 | 모바일 퍼스트 | 데스크톱 퍼스트 |
|-----------|--------------|----------------|
| 미디어 쿼리 방향 | `min-width` (확장) | `max-width` (축소) |
| 기본 스타일 대상 | 모바일 | 데스크톱 |
| CSS 오버라이드 양 | 적음 | 많음 (축소 시 제거 코드 필요) |
| 성능 (모바일) | 우수 — 불필요한 CSS 미로드 | 불리 — 전체 CSS 로드 후 덮어씀 |
| 설계 난이도 | 콘텐츠 우선순위 정리 필요 | 초기 설계는 쉬우나 축소 시 복잡 |
| 적합한 경우 | 대부분의 프로젝트 | 관리자 대시보드 등 데스크톱 전용 |

```css
/* ❌ 데스크톱 퍼스트 — max-width로 축소 */
.sidebar {
  width: 300px;
  float: left;
}
@media (max-width: 767px) {
  .sidebar {
    width: 100%;
    float: none;
  }
}

/* ✅ 모바일 퍼스트 — min-width로 확장 */
.sidebar {
  width: 100%;
}
@media (min-width: 768px) {
  .sidebar {
    width: 300px;
    float: left;
  }
}
```

---

## 4. Container Queries

미디어 쿼리는 **뷰포트** 기준이지만, Container Queries는 **부모 컨테이너** 크기를 기준으로 스타일을 적용한다. 재사용 가능한 컴포넌트에 필수적이다.

### 기본 사용법

```css
/* 1. 컨테이너 선언 */
.card-wrapper {
  container-type: inline-size; /* 너비 기준 쿼리 허용 */
  container-name: card;        /* 선택적 이름 지정 */
}

/* 2. 컨테이너 크기에 따른 스타일 */
@container card (min-width: 400px) {
  .card {
    display: flex;
    flex-direction: row;
  }
}

@container card (max-width: 399px) {
  .card {
    display: flex;
    flex-direction: column;
  }
}
```

### container-type 값

| 값 | 설명 |
|----|------|
| `normal` | 기본값, 쿼리 컨테이너 아님 |
| `inline-size` | 인라인 축(보통 너비) 기준 쿼리 |
| `size` | 너비와 높이 모두 기준 쿼리 |

### 축약 문법

```css
.wrapper {
  container: sidebar / inline-size;
  /* container-name: sidebar + container-type: inline-size */
}
```

> Container Queries는 미디어 쿼리를 대체하는 것이 아니라 **보완**한다. 뷰포트 레벨 레이아웃은 미디어 쿼리, 컴포넌트 레벨 적응은 Container Queries를 사용한다.

---

## 5. clamp() / min() / max()

뷰포트 크기에 따라 값이 유동적으로 변하되, 최솟값과 최댓값을 보장한다.

| 함수 | 동작 |
|------|------|
| `min(a, b)` | 둘 중 작은 값 선택 |
| `max(a, b)` | 둘 중 큰 값 선택 |
| `clamp(min, preferred, max)` | preferred를 사용하되 min~max 범위로 제한 |

```css
.container {
  /* 뷰포트의 90%를 사용하되 1200px을 넘지 않음 */
  width: min(90vw, 1200px);

  /* 최소 16px 패딩 보장 */
  padding: max(1rem, 2vw);
}
```

---

## 6. 반응형 타이포그래피

### clamp()를 활용한 유동 폰트 크기

미디어 쿼리 없이 뷰포트에 따라 부드럽게 크기가 변한다.

```css
h1 {
  /* 최소 1.5rem, 선호 4vw, 최대 3rem */
  font-size: clamp(1.5rem, 4vw, 3rem);
}

body {
  font-size: clamp(1rem, 0.5rem + 1vw, 1.25rem);
  line-height: 1.6;
}
```

### 계산 원리

`clamp(1.5rem, 4vw, 3rem)` 동작:
- 뷰포트 375px → `4vw = 15px` → 최소값 `1.5rem(24px)` 적용
- 뷰포트 800px → `4vw = 32px` → 선호값 `32px` 적용
- 뷰포트 1200px → `4vw = 48px` → 최대값 `3rem(48px)` 적용

> `rem + vw` 혼합 공식(`0.5rem + 1vw`)을 사용하면 사용자의 기본 폰트 크기 설정도 존중하면서 뷰포트에 반응할 수 있다.

---

## 7. 종합 예제: 모바일 퍼스트 카드 레이아웃

```css
/* 기본: 모바일 */
.card-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: clamp(0.5rem, 2vw, 1.5rem);
  padding: max(1rem, 3vw);
}

.card {
  container-type: inline-size;
}

.card-body {
  padding: 1rem;
}

/* 카드 내부: 컨테이너 너비 기준 */
@container (min-width: 350px) {
  .card-body {
    display: flex;
    gap: 1rem;
    align-items: center;
  }
}

/* 태블릿 */
@media (min-width: 768px) {
  .card-grid { grid-template-columns: repeat(2, 1fr); }
}

/* 데스크톱 */
@media (min-width: 1024px) {
  .card-grid { grid-template-columns: repeat(3, 1fr); }
}
```

---

## 체크리스트

- [ ] `vh` 대신 `dvh`를 사용해야 하는 상황을 설명할 수 있다
- [ ] `min-width`와 `max-width` 미디어 쿼리의 차이를 이해한다
- [ ] 모바일 퍼스트가 성능과 유지보수에 유리한 이유를 설명할 수 있다
- [ ] Container Queries와 Media Queries의 사용 시점을 구분할 수 있다
- [ ] `clamp()`로 반응형 타이포그래피를 구현할 수 있다
- [ ] breakpoint 전략을 프로젝트에 맞게 설계할 수 있다

---

## 연결 학습

- **Day 45**: 반응형 이미지 — `<picture>`, `srcset`, `sizes` 속성을 활용한 이미지 최적화와 아트 디렉션. 오늘 학습한 미디어 쿼리와 뷰포트 개념이 반응형 이미지 전략의 기반이 된다.

---

## 참고 자료

- [MDN - Responsive Design](https://developer.mozilla.org/ko/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [MDN - Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [web.dev - New Viewport Units](https://web.dev/blog/viewport-units)


---

## 면접 질문 & 답변

### Q1. 미디어 쿼리의 `min-width`와 `max-width` 차이점과 각각 어떤 전략에서 사용하는지 설명해주세요.

`min-width`는 지정한 너비 **이상**일 때 스타일이 적용되며, 모바일 퍼스트 전략에서 사용한다. 기본 스타일을 모바일용으로 작성하고 화면이 커질수록 스타일을 추가하는 방식이다. `max-width`는 지정한 너비 **이하**일 때 적용되며, 데스크톱 퍼스트 전략에서 사용한다. 기본 스타일을 데스크톱용으로 작성하고 화면이 작아질수록 스타일을 덮어쓰는 방식이다. 모바일 퍼스트(`min-width`)가 CSS 오버라이드가 적고 모바일 성능에 유리하여 대부분의 프로젝트에서 권장된다.

### Q2. Container Queries와 Media Queries의 차이점은 무엇이고, 각각 언제 사용하나요?

Media Queries는 **뷰포트(브라우저 창)** 크기를 기준으로 스타일을 적용한다. 페이지 전체 레이아웃을 제어할 때 적합하다. Container Queries는 **부모 컨테이너** 크기를 기준으로 스타일을 적용한다. 재사용 가능한 컴포넌트가 어디에 배치되든 자신의 컨테이너 크기에 맞게 적응해야 할 때 사용한다. 예를 들어 같은 카드 컴포넌트가 사이드바(좁은 영역)와 메인 콘텐츠(넓은 영역)에 모두 사용될 때, Container Queries를 쓰면 각 위치에 맞는 레이아웃을 자동으로 적용할 수 있다. 두 기술은 대체 관계가 아니라 보완 관계다.

### Q3. `clamp()` 함수는 무엇이고, 반응형 타이포그래피에서 어떻게 활용하나요?

`clamp(min, preferred, max)`는 선호값(preferred)을 사용하되 최솟값과 최댓값 범위로 제한하는 CSS 함수다. 반응형 타이포그래피에서 `font-size: clamp(1rem, 0.5rem + 2vw, 2rem)`처럼 사용하면, 뷰포트가 작을 때는 최소 `1rem`, 클 때는 최대 `2rem`을 보장하면서 중간 크기에서는 뷰포트에 비례하여 부드럽게 변한다. 미디어 쿼리 없이도 유동적인 폰트 크기를 구현할 수 있으며, `rem + vw` 혼합 공식을 사용하면 사용자의 기본 폰트 크기 설정도 존중할 수 있다.

---

## 핵심 질문에 대한 답변

> **모바일 퍼스트가 데스크톱 퍼스트보다 유리한 이유**

모바일 퍼스트 접근방식이 유리한 이유는 크게 다섯 가지다.

첫째, **성능 측면**에서 유리하다. 모바일 퍼스트는 기본 CSS를 최소한으로 작성하고 `min-width` 미디어 쿼리로 큰 화면에서만 추가 스타일을 로드한다. 모바일 기기는 불필요한 데스크톱 전용 CSS를 파싱하거나 적용할 필요가 없으므로 렌더링 성능이 향상된다. 반면 데스크톱 퍼스트는 모바일에서도 전체 CSS를 로드한 뒤 `max-width`로 덮어써야 하므로 불필요한 연산이 발생한다.

둘째, **콘텐츠 우선순위 정리**에 도움이 된다. 작은 화면이라는 제약 조건에서 출발하면 핵심 콘텐츠와 기능을 먼저 결정하게 된다. 이 과정에서 불필요한 요소가 자연스럽게 걸러지고, 사용자 경험이 명확해진다.

셋째, **점진적 향상(Progressive Enhancement)** 원칙에 부합한다. 기능을 추가하는 것이 제거하는 것보다 항상 쉽다. 모바일 기본 레이아웃에 데스크톱용 사이드바, 다단 그리드 등을 추가하는 것은 직관적이지만, 데스크톱 레이아웃에서 요소를 숨기거나 재배치하는 것은 복잡한 오버라이드를 필요로 한다.

넷째, **CSS 코드 효율성**이 높다. `min-width`로 확장하면 각 breakpoint에서 새로운 속성만 추가하면 되지만, `max-width`로 축소하면 기존 속성을 `none`, `0`, `auto` 등으로 되돌리는 리셋 코드가 필요하다. 결과적으로 모바일 퍼스트의 CSS가 더 간결하고 유지보수하기 쉽다.

다섯째, **현실적인 트래픽 분포**를 반영한다. 전 세계 웹 트래픽의 약 60%가 모바일에서 발생하며, 이 비율은 계속 증가하고 있다. 다수의 사용자가 접하는 환경을 기본으로 설계하는 것이 합리적이다.