# Day 6 - CSS: 애니메이션 — transition, keyframe, transform

## 핵심 질문

> **CSS 애니메이션에서 `transform`을 사용하면 성능이 좋은 이유는?**
>
> `transform`과 `opacity`는 레이아웃(Layout)이나 페인트(Paint) 단계를 건너뛰고 **합성(Composite) 단계만** 거친다. `left`, `top`, `width` 등을 변경하면 레이아웃 재계산 → 리페인트 → 합성의 전체 파이프라인을 다시 타지만, `transform`은 이미 그려진 레이어를 GPU가 이동/회전/확대만 하면 되므로 비용이 극히 낮다.
>
> ※ 합성 레이어와 GPU 가속의 내부 동작 원리는 **Day 19**에서 심화 학습한다.

---

## 1. transition

### 1-1. 개념

요소의 CSS 속성 값이 변할 때, 즉시 바뀌지 않고 **지정한 시간 동안 부드럽게 전환**되도록 하는 기능이다.

### 1-2. 문법

```css
transition: <property> <duration> <timing-function> <delay>;
```

| 하위 속성 | 설명 | 기본값 |
|---|---|---|
| `transition-property` | 전환 대상 속성 (`all`, 개별 속성명) | `all` |
| `transition-duration` | 전환 소요 시간 | `0s` |
| `transition-timing-function` | 가속 곡선 | `ease` |
| `transition-delay` | 전환 시작 전 대기 시간 | `0s` |

### 1-3. 예제

```css
.btn {
  background: #3498db;
  transform: scale(1);
  transition: transform 0.3s ease, background 0.3s ease;
}

.btn:hover {
  background: #2980b9;
  transform: scale(1.05);
}
```

### 1-4. 다중 전환

```css
.card {
  transition:
    transform 0.4s ease,
    box-shadow 0.4s ease 0.1s,   /* 0.1s 딜레이 */
    opacity 0.3s linear;
}
```

쉼표(`,`)로 구분하여 속성별로 duration, timing-function, delay를 개별 지정할 수 있다.

### 1-5. transition이 동작하지 않는 경우

- `display: none` ↔ `display: block` 전환 (display는 전환 불가 속성)
- 초기 렌더링 시점 (페이지 로드 직후)
- 값이 `auto`인 속성 (`height: auto` 등)

> **팁**: `display` 대신 `opacity` + `visibility` + `pointer-events` 조합을 사용하면 전환이 가능하다.

---

## 2. @keyframes와 animation

### 2-1. 개념

`transition`은 **시작 → 끝** 두 상태 사이의 전환만 가능하지만, `@keyframes`는 **중간 단계를 자유롭게 정의**하여 복잡한 애니메이션을 만들 수 있다.

### 2-2. @keyframes 문법

```css
@keyframes slideIn {
  0% {
    transform: translateX(-100%);
    opacity: 0;
  }
  100% {
    transform: translateX(0);
    opacity: 1;
  }
}
```

`from`/`to` 키워드도 사용 가능하다 (`from` = `0%`, `to` = `100%`).

### 2-3. animation 속성

```css
animation: <name> <duration> <timing-function> <delay> <iteration-count> <direction> <fill-mode> <play-state>;
```

| 하위 속성 | 설명 | 기본값 | 주요 값 |
|---|---|---|---|
| `animation-name` | `@keyframes` 이름 | `none` | — |
| `animation-duration` | 1회 재생 시간 | `0s` | `0.5s`, `2s` |
| `animation-timing-function` | 가속 곡선 | `ease` | `linear`, `ease-in-out`, `cubic-bezier()` |
| `animation-delay` | 시작 전 대기 | `0s` | 음수 값 가능 (중간부터 시작) |
| `animation-iteration-count` | 반복 횟수 | `1` | `infinite`, 숫자 |
| `animation-direction` | 재생 방향 | `normal` | `reverse`, `alternate`, `alternate-reverse` |
| `animation-fill-mode` | 재생 전후 스타일 유지 | `none` | `forwards`, `backwards`, `both` |
| `animation-play-state` | 재생/일시정지 | `running` | `paused` |

### 2-4. fill-mode 상세

| 값 | 애니메이션 시작 전 | 애니메이션 종료 후 |
|---|---|---|
| `none` | 원래 스타일 | 원래 스타일로 복귀 |
| `forwards` | 원래 스타일 | **마지막 키프레임 유지** |
| `backwards` | **첫 키프레임 적용** | 원래 스타일로 복귀 |
| `both` | **첫 키프레임 적용** | **마지막 키프레임 유지** |

### 2-5. 예제 — 바운스 효과

```css
@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(-20px); }
}

.icon {
  animation: bounce 0.6s ease-in-out infinite;
}
```

### 2-6. 예제 — 음수 delay 활용

```css
/* 3개의 점이 시차를 두고 깜빡이는 로딩 인디케이터 */
@keyframes blink {
  0%, 100% { opacity: 0.2; }
  50%      { opacity: 1; }
}

.dot { animation: blink 1.4s infinite; }
.dot:nth-child(2) { animation-delay: -0.2s; }
.dot:nth-child(3) { animation-delay: -0.4s; }
```

음수 delay는 대기 없이 **애니메이션 중간 지점부터** 즉시 시작한다.

---

## 3. transform

### 3-1. 개념

요소의 **시각적 형태를 변형**한다. 레이아웃에 영향을 주지 않으며, 요소가 차지하는 공간은 변하지 않는다.

### 3-2. 주요 함수

| 함수 | 설명 | 예시 |
|---|---|---|
| `translateX/Y/Z` | 이동 | `translate(-50%, -50%)` |
| `rotate` | 회전 | `rotate(45deg)` |
| `scaleX/Y` | 확대/축소 | `scale(1.5)` |
| `skewX/Y` | 기울이기 | `skewX(10deg)` |

### 3-3. 복합 사용

```css
.card:hover {
  transform: translateY(-8px) rotate(1deg) scale(1.02);
}
```

**순서가 중요하다.** `rotate` 후 `translateX`를 하면 회전된 축 기준으로 이동한다.

### 3-4. transform-origin

변형의 기준점을 설정한다. 기본값은 `center center` (50% 50%).

```css
/* 왼쪽 상단을 기준으로 회전 */
.element {
  transform-origin: top left;
  transform: rotate(15deg);
}
```

| 값 | 의미 |
|---|---|
| `center center` | 중앙 (기본값) |
| `top left` | 좌상단 |
| `50% 100%` | 하단 중앙 |
| `0 0` | 좌상단 (px 단위) |

### 3-5. 3D transform (참고)

```css
.card {
  transform: perspective(800px) rotateY(15deg);
}
```

`perspective`는 원근감을 부여한다. 값이 작을수록 왜곡이 크다.

---

## 4. timing-function과 cubic-bezier

### 4-1. 내장 키워드

```
ease        : 느리게 시작 → 빠르게 → 느리게 끝  ── 가장 자연스러운 기본값
linear      : 일정한 속도                        ── 진행 바, 회전 등
ease-in     : 느리게 시작 → 점점 빠르게          ── 화면 밖으로 나가는 요소
ease-out    : 빠르게 시작 → 점점 느리게          ── 화면 안으로 들어오는 요소
ease-in-out : 느리게 → 빠르게 → 느리게           ── 왕복 애니메이션
```

### 4-2. cubic-bezier 곡선

```
cubic-bezier(x1, y1, x2, y2)
```

두 제어점 `(x1, y1)`, `(x2, y2)`로 가속 곡선을 정의한다.

```
시간(x축) →
  1 |          ___---
    |       --/
    |     /
    |   /
    | _/
  0 |________________
    0               1
         진행도(y축) →
```

- `x` 값은 `0~1` 범위여야 한다 (시간축).
- `y` 값은 `0~1` 범위를 벗어날 수 있다 (오버슈트 효과).

### 4-3. 실용적인 커스텀 곡선

```css
/* 탄성 효과 (overshoot) */
.elastic {
  transition: transform 0.5s cubic-bezier(0.68, -0.55, 0.27, 1.55);
}

/* 빠른 시작, 부드러운 착지 */
.smooth-out {
  transition: transform 0.3s cubic-bezier(0.25, 0.1, 0.25, 1);
}
```

> **도구**: [cubic-bezier.com](https://cubic-bezier.com)에서 곡선을 시각적으로 조정할 수 있다.

### 4-4. steps()

프레임 단위 애니메이션에 사용한다.

```css
/* 스프라이트 시트 애니메이션 */
.sprite {
  width: 64px;
  height: 64px;
  background: url('sprite.png');
  animation: walk 0.8s steps(8) infinite;
}

@keyframes walk {
  to { background-position: -512px 0; }
}
```

---

## 5. 성능 좋은 속성 vs 나쁜 속성

| 구분 | 속성 | 파이프라인 | 비용 |
|---|---|---|---|
| ✅ 좋음 | `transform`, `opacity` | Composite만 | 낮음 |
| ⚠️ 보통 | `color`, `background-color`, `box-shadow` | Paint + Composite | 중간 |
| ❌ 나쁨 | `width`, `height`, `top`, `left`, `margin`, `padding` | Layout + Paint + Composite | 높음 |

### 핵심 원칙

```css
/* ❌ 나쁜 예: left 변경 → 레이아웃 재계산 발생 */
.box {
  position: absolute;
  left: 0;
  transition: left 0.3s;
}
.box:hover { left: 100px; }

/* ✅ 좋은 예: transform 사용 → 합성만 발생 */
.box {
  transition: transform 0.3s;
}
.box:hover { transform: translateX(100px); }
```

결과는 시각적으로 동일하지만, `transform` 버전이 훨씬 부드럽다.

> ※ 합성 레이어 생성 원리, `will-change`, GPU 메모리 트레이드오프 등 심화 내용은 **Day 19**에서 다룬다.

---

## 6. 애니메이션 조합 패턴

### 6-1. 페이드 + 슬라이드 (등장 애니메이션)

```css
@keyframes fadeSlideUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.card {
  animation: fadeSlideUp 0.4s ease-out both;
}
```

### 6-2. 스태거(stagger) 패턴 — 리스트 순차 등장

```css
.list-item {
  animation: fadeSlideUp 0.4s ease-out both;
}

.list-item:nth-child(1) { animation-delay: 0s; }
.list-item:nth-child(2) { animation-delay: 0.1s; }
.list-item:nth-child(3) { animation-delay: 0.2s; }
.list-item:nth-child(4) { animation-delay: 0.3s; }
```

### 6-3. 펄스(pulse) 효과

```css
@keyframes pulse {
  0%   { transform: scale(1); }
  50%  { transform: scale(1.1); }
  100% { transform: scale(1); }
}

.notification-badge {
  animation: pulse 2s ease-in-out infinite;
}
```

### 6-4. 스피너(spinner)

```css
@keyframes spin {
  to { transform: rotate(360deg); }
}

.spinner {
  width: 24px;
  height: 24px;
  border: 3px solid #eee;
  border-top-color: #3498db;
  border-radius: 50%;
  animation: spin 0.8s linear infinite;
}
```

---

## 7. 실무 팁 정리

| 주제 | 내용 |
|---|---|
| `prefers-reduced-motion` | 접근성을 위해 모션 감소 설정을 존중해야 한다 |
| 애니메이션 시간 | UI 피드백은 `0.15s~0.3s`, 등장 효과는 `0.3s~0.5s`가 적절하다 |
| `will-change` | 남용하면 메모리 낭비. 필요한 요소에만 사용 (Day 19 심화) |
| JS 라이브러리 | Framer Motion, GSAP 등은 복잡한 시퀀스/물리 기반 애니메이션에 유용 (심화 참고) |

### prefers-reduced-motion 적용

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## 8. 체크리스트

- [ ] `transition`의 4가지 하위 속성을 설명할 수 있는가?
- [ ] `@keyframes`에서 중간 단계(%)를 자유롭게 정의할 수 있는가?
- [ ] `animation-fill-mode`의 `forwards`, `backwards`, `both` 차이를 아는가?
- [ ] `transform` 함수 4종(translate, rotate, scale, skew)을 사용할 수 있는가?
- [ ] `transform-origin`의 역할과 기본값을 아는가?
- [ ] `cubic-bezier`의 제어점 개념을 이해하고 커스텀 곡선을 만들 수 있는가?
- [ ] 성능이 좋은 속성(`transform`, `opacity`)과 나쁜 속성(`left`, `width`)을 구분할 수 있는가?
- [ ] `prefers-reduced-motion` 미디어 쿼리를 적용할 수 있는가?

---

> **다음 학습**: Day 7 예정 내용 확인
>
> **심화 참고**: 합성(Compositing), GPU 가속, `will-change` 전략 → **Day 19**
