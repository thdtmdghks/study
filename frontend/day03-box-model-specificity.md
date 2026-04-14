# Day 3 - CSS: Box Model, 선택자 우선순위(Specificity), 상속, 캐스케이드

## 1. 핵심 질문

> **CSS에서 같은 요소에 여러 규칙이 적용될 때, 최종 스타일은 어떻게 결정되는가?**

---

## 2. 개념 설명

### 2.1 Box Model

모든 HTML 요소는 **박스(Box)** 로 렌더링된다. 하나의 박스는 안쪽부터 바깥쪽으로 4개의 영역으로 구성된다.

```
┌─────────────────────────── margin ───────────────────────────┐
│  ┌─────────────────────── border ───────────────────────┐    │
│  │  ┌─────────────────── padding ──────────────────┐    │    │
│  │  │  ┌─────────────── content ──────────────┐    │    │    │
│  │  │  │                                      │    │    │    │
│  │  │  │         실제 콘텐츠 영역              │    │    │    │
│  │  │  │                                      │    │    │    │
│  │  │  └──────────────────────────────────────┘    │    │    │
│  │  └──────────────────────────────────────────────┘    │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

| 영역 | 설명 |
|------|------|
| **content** | 텍스트, 이미지 등 실제 콘텐츠가 표시되는 영역. `width`/`height`로 크기 지정 |
| **padding** | content와 border 사이의 안쪽 여백. 배경색이 적용됨 |
| **border** | padding 바깥의 테두리. 두께·스타일·색상 지정 가능 |
| **margin** | border 바깥의 바깥 여백. 요소 간 간격을 만듦. 배경색 적용 안 됨 |

#### box-sizing: content-box vs border-box

`box-sizing` 속성은 `width`/`height`가 **어디까지를 포함하는지** 결정한다.

| 값 | width/height가 포함하는 범위 | 실제 렌더링 너비 |
|----|---------------------------|-----------------|
| `content-box` (기본값) | content만 | width + padding + border |
| `border-box` | content + padding + border | width 그대로 |

```css
/* content-box: 실제 너비 = 200 + 20*2 + 1*2 = 242px */
.box-content {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 1px solid #000;
}

/* border-box: 실제 너비 = 200px (content는 자동으로 158px) */
.box-border {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 1px solid #000;
}
```

실무에서는 거의 항상 `border-box`를 전역 적용한다:

```css
*, *::before, *::after {
  box-sizing: border-box;
}
```

---

### 2.2 선택자 우선순위 (Specificity)

Specificity는 **4자리 가중치 (a, b, c, d)** 로 계산된다.

| 자리 | 대상 | 예시 |
|------|------|------|
| **a** | inline style (`style=""`) | `style="color:red"` → (1,0,0,0) |
| **b** | ID 선택자 | `#header` → (0,1,0,0) |
| **c** | class, 속성, 가상 클래스 선택자 | `.nav`, `[type="text"]`, `:hover` → (0,0,1,0) |
| **d** | 요소, 가상 요소 선택자 | `div`, `::before` → (0,0,0,1) |

**계산 규칙:**
- 각 자리를 왼쪽부터 비교하여 큰 쪽이 우선
- 같은 자리면 다음 자리로 넘어감
- 모두 같으면 **나중에 선언된 규칙**이 우선 (소스 순서)

**`!important` 예외:**
- `!important`가 붙은 선언은 일반 선언보다 항상 우선
- `!important`끼리 충돌하면 Specificity로 비교
- 남용하면 유지보수가 극도로 어려워지므로 **최후의 수단**으로만 사용

```css
/* !important는 specificity를 무시하고 최우선 적용 */
p { color: red !important; }
#main p.highlight { color: blue; } /* red가 적용됨 */
```

**주의:** 전체 선택자(`*`), 결합자(`>`, `+`, `~`), `:not()` 자체는 Specificity에 영향을 주지 않는다. 단, `:not()` 안의 선택자는 계산에 포함된다.

---

### 2.3 상속 (Inheritance)

부모 요소에 적용된 일부 CSS 속성은 자식 요소에 **자동으로 상속**된다.

#### 상속되는 속성 (주요)

| 분류 | 속성 |
|------|------|
| 텍스트 | `color`, `font-family`, `font-size`, `font-weight`, `line-height`, `text-align`, `letter-spacing` |
| 리스트 | `list-style`, `list-style-type` |
| 기타 | `visibility`, `cursor`, `direction` |

#### 상속되지 않는 속성 (주요)

| 분류 | 속성 |
|------|------|
| 박스 모델 | `width`, `height`, `margin`, `padding`, `border` |
| 레이아웃 | `display`, `position`, `float`, `overflow` |
| 배경 | `background`, `background-color` |

#### 상속 제어 키워드

```css
.child {
  color: inherit;  /* 부모의 값을 명시적으로 상속 */
  border: initial; /* 속성의 초기값(스펙 기본값)으로 리셋 */
  margin: unset;   /* 상속되는 속성이면 inherit, 아니면 initial */
  padding: revert; /* 브라우저 기본 스타일시트의 값으로 되돌림 */
}
```

| 키워드 | 동작 |
|--------|------|
| `inherit` | 항상 부모 값을 상속받음 (상속 안 되는 속성도 강제 상속) |
| `initial` | CSS 스펙에 정의된 초기값으로 리셋 |
| `unset` | 상속 가능 속성 → `inherit`, 불가능 속성 → `initial` |
| `revert` | user-agent 스타일시트의 값으로 되돌림 |

---

### 2.4 캐스케이드 (Cascade)

캐스케이드는 여러 CSS 규칙이 충돌할 때 **최종 승자를 결정하는 알고리즘**이다. 다음 순서로 판단한다:

#### 1단계: Origin & Importance (출처와 중요도)

우선순위가 높은 순서:

1. user-agent `!important` (브라우저 기본 스타일의 !important)
2. user `!important` (사용자 스타일시트의 !important)
3. author `!important` (개발자 스타일시트의 !important)
4. CSS 애니메이션 (`@keyframes`)
5. **author normal** (개발자가 작성한 일반 스타일) ← 대부분 여기서 경쟁
6. user normal (사용자 스타일시트)
7. user-agent normal (브라우저 기본 스타일)

> `!important`의 출처 우선순위는 일반 선언과 **반대**임에 주의한다.

#### 2단계: Specificity (선택자 우선순위)

같은 출처·중요도라면 Specificity가 높은 규칙이 승리한다.

#### 3단계: Source Order (소스 순서)

출처·Specificity까지 동일하면 **나중에 선언된 규칙**이 적용된다.

```css
/* 같은 specificity (0,0,1,0) → 소스 순서에 의해 blue 적용 */
.text { color: red; }
.text { color: blue; }
```

---

### 2.5 Margin Collapse (마진 병합)

인접한 블록 요소의 **수직 마진**이 합쳐지는 현상이다.

#### 발생 조건

1. **인접 형제 요소**: 위 요소의 `margin-bottom`과 아래 요소의 `margin-top`이 병합
2. **부모-자식**: 부모의 `margin-top`과 첫 번째 자식의 `margin-top`이 병합 (border/padding이 없을 때)
3. **빈 블록**: 자신의 `margin-top`과 `margin-bottom`이 병합

#### 병합 규칙

| 상황 | 결과 |
|------|------|
| 양수 + 양수 | 둘 중 큰 값 |
| 음수 + 음수 | 절대값이 큰 음수 |
| 양수 + 음수 | 두 값의 합 |

#### 병합이 발생하지 않는 경우

- `float`, `position: absolute/fixed` 요소
- `display: flex/grid`의 자식 요소
- `overflow`가 `visible`이 아닌 요소
- `display: inline-block` 요소

---

## 3. 예시

### 3.1 Specificity 계산 연습

**문제 1:**
```css
p { }
```
- 요소 선택자 1개
- Specificity: **(0, 0, 0, 1)**

**문제 2:**
```css
div.container > p.text { }
```
- 요소 선택자 2개(`div`, `p`) + 클래스 선택자 2개(`.container`, `.text`)
- Specificity: **(0, 0, 2, 2)**

**문제 3:**
```css
#sidebar .widget li a:hover { }
```
- ID 1개(`#sidebar`) + 클래스 1개(`.widget`) + 가상 클래스 1개(`:hover`) + 요소 2개(`li`, `a`)
- Specificity: **(0, 1, 2, 2)**

**문제 4:**
```css
body #content .data img:hover { }
```
- ID 1개(`#content`) + 클래스 1개(`.data`) + 가상 클래스 1개(`:hover`) + 요소 2개(`body`, `img`)
- Specificity: **(0, 1, 2, 2)**

> 문제 3과 4는 동일한 Specificity → 소스 순서로 결정

**문제 5:**
```css
#nav .list li a { }           /* (0, 1, 1, 2) */
.list li.active a:hover { }   /* (0, 0, 3, 2) */
```
- 첫 번째 규칙의 b자리(1)가 두 번째(0)보다 크므로 **첫 번째가 우선**
- ID 선택자 1개가 class 선택자 아무리 많아도 이긴다

---

### 3.2 Margin Collapse 시나리오

```html
<div class="box-a">Box A</div>
<div class="box-b">Box B</div>
```

```css
.box-a { margin-bottom: 30px; }
.box-b { margin-top: 20px; }
/* 두 박스 사이 간격: max(30, 20) = 30px (50px이 아님!) */
```

부모-자식 병합:

```html
<div class="parent">
  <div class="child">Child</div>
</div>
```

```css
.parent { margin-top: 0; }
.child { margin-top: 40px; }
/* parent에 border/padding이 없으면 child의 margin이 parent 밖으로 빠져나감 */

/* 해결 방법 */
.parent {
  overflow: hidden; /* 또는 padding-top: 1px, border-top: 1px solid transparent */
}
```

---

### 3.3 box-sizing 차이 시각화

```
content-box (width: 200px, padding: 20px, border: 5px)
├── content:  200px
├── padding:  20px × 2 = 40px
├── border:   5px × 2  = 10px
└── 총 렌더링 너비: 250px

border-box (width: 200px, padding: 20px, border: 5px)
├── border:   5px × 2  = 10px
├── padding:  20px × 2 = 40px
├── content:  200 - 40 - 10 = 150px
└── 총 렌더링 너비: 200px
```

---

## 4. 실무 활용

### 4.1 CSS 리셋 / 노멀라이즈

브라우저마다 기본 스타일(user-agent stylesheet)이 다르기 때문에 일관된 출발점이 필요하다.

| 방식 | 설명 |
|------|------|
| **CSS Reset** (Eric Meyer) | 모든 기본 스타일을 0으로 초기화. 처음부터 직접 스타일링 |
| **Normalize.css** | 브라우저 간 차이만 통일. 유용한 기본 스타일은 유지 |
| **Modern Reset** | `box-sizing: border-box` 전역 적용 + 최소한의 리셋 |

```css
/* 실무에서 자주 쓰는 최소 리셋 */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

### 4.2 DevTools Computed 탭으로 디버깅

1. 요소를 우클릭 → **검사(Inspect)** 선택
2. **Elements** 패널 → 우측 **Computed** 탭 클릭
3. 확인 가능한 정보:
   - Box Model 시각화 (margin/border/padding/content 수치)
   - 최종 적용된 모든 속성값
   - 각 속성 옆 화살표 클릭 → 해당 값을 결정한 규칙과 출처 확인
4. **Styles** 탭에서 취소선이 그어진 규칙 = 캐스케이드에서 패배한 규칙

> 스타일이 예상대로 적용되지 않을 때: Computed 탭에서 해당 속성을 검색 → 어떤 규칙이 이겼는지 확인 → Specificity 또는 소스 순서 문제인지 판단

---

## 5. 면접 질문 & 답변

### Q1. `box-sizing: content-box`와 `border-box`의 차이를 설명하고, 실무에서 어떤 것을 선호하는지 이유와 함께 답하세요.

**A:**
`content-box`는 CSS 기본값으로, `width`/`height`가 content 영역만 지정합니다. padding과 border는 별도로 추가되어 실제 렌더링 크기가 커집니다.

`border-box`는 `width`/`height`에 padding과 border까지 포함합니다. 지정한 크기가 곧 최종 렌더링 크기입니다.

실무에서는 `border-box`를 전역 적용합니다. 이유는:
- 레이아웃 계산이 직관적 (`width: 50%`가 정확히 50%)
- padding을 변경해도 전체 크기가 변하지 않아 유지보수가 쉬움
- 대부분의 CSS 프레임워크(Bootstrap, Tailwind 등)가 기본으로 채택

---

### Q2. Specificity가 (0,1,0,0)인 선택자와 (0,0,10,0)인 선택자가 충돌하면 어느 쪽이 이기나요?

**A:**
**(0,1,0,0)이 이깁니다.** Specificity는 각 자리를 독립적으로 비교합니다. b자리(ID)의 1이 c자리(class)의 10보다 우선합니다. 클래스 선택자를 아무리 많이 조합해도 ID 선택자 하나를 이길 수 없습니다.

이것은 Specificity가 10진수 숫자가 아니라 **자릿수별 독립 비교** 방식이기 때문입니다. `(0,1,0,0)` vs `(0,0,10,0)`에서 b자리 `1 > 0`이므로 c자리는 비교할 필요 없이 첫 번째가 승리합니다.

---

### Q3. margin collapse란 무엇이며, 어떤 상황에서 발생하고 어떻게 방지하나요?

**A:**
Margin collapse는 인접한 블록 요소의 수직 마진이 겹쳐서 하나로 합쳐지는 현상입니다.

발생 상황:
1. 인접 형제의 `margin-bottom`과 `margin-top`이 만날 때
2. 부모의 `margin-top`과 첫 자식의 `margin-top`이 만날 때 (사이에 border/padding 없음)
3. 내용이 없는 빈 블록의 상하 마진끼리

방지 방법:
- 부모에 `overflow: hidden` 또는 `display: flow-root` 적용 (BFC 생성)
- 부모에 `padding` 또는 `border` 추가
- `display: flex` 또는 `grid` 사용 (자식 간 마진 병합 안 됨)
- `display: inline-block` 사용

---

## 6. 핵심 질문 답변

> **CSS에서 같은 요소에 여러 규칙이 적용될 때, 최종 스타일은 어떻게 결정되는가?**

CSS는 **캐스케이드(Cascade) 알고리즘**을 통해 최종 스타일을 결정한다. 하나의 속성에 여러 선언이 충돌할 때, 다음 단계를 순서대로 적용한다:

### 단계 1: 출처와 중요도 (Origin & Importance)

모든 CSS 선언을 출처별로 분류하고, `!important` 여부에 따라 우선순위를 매긴다.

우선순위 (높은 순):
1. Transition 선언
2. user-agent `!important`
3. user `!important`
4. author `!important`
5. CSS Animation (`@keyframes`)
6. author normal ← **개발자가 작성한 대부분의 CSS**
7. user normal
8. user-agent normal ← **브라우저 기본 스타일**

대부분의 충돌은 같은 출처(author normal) 내에서 발생하므로 다음 단계로 넘어간다.

### 단계 2: Specificity (선택자 우선순위)

같은 출처·중요도의 선언들 사이에서 Specificity를 비교한다.

```
(a, b, c, d) 형식으로 계산:
a: inline style 여부 (0 또는 1)
b: ID 선택자 개수
c: class / 속성 / 가상 클래스 선택자 개수
d: 요소 / 가상 요소 선택자 개수
```

왼쪽 자리부터 비교하여 큰 쪽이 승리한다. 하위 자리는 상위 자리를 절대 이길 수 없다.

### 단계 3: 소스 순서 (Source Order)

출처·Specificity까지 동일하면, **CSS 파일에서 나중에 선언된 규칙**이 적용된다.

```css
/* 동일 Specificity → 나중에 선언된 blue가 최종 적용 */
.title { color: red; }
.title { color: blue; }
```

### 단계 4: 상속 (Inheritance)

위 단계에서 어떤 값도 결정되지 않은 속성은:
- 상속 가능한 속성이면 → 부모의 computed value를 상속
- 상속 불가능한 속성이면 → CSS 스펙의 initial value 적용

### 최종 정리

```
충돌 발생
  → 출처 & !important 비교
    → 같으면 Specificity 비교
      → 같으면 소스 순서 비교 (나중이 승리)
        → 값이 없으면 상속 또는 initial value
```

이 전체 과정을 이해하면 CSS 디버깅 시 "왜 이 스타일이 적용되지 않는가?"라는 질문에 체계적으로 답할 수 있다.
