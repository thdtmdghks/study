# Day 4 - CSS: Flexbox, Grid — 레이아웃 알고리즘 이해

---

## 1. 핵심 질문

> **Flexbox와 Grid는 각각 어떤 레이아웃 문제에 적합한가?**

CSS에서 요소를 배치하는 방법은 여러 가지가 있지만, 현대 웹 레이아웃의 핵심은 Flexbox와 Grid이다. 이 두 레이아웃 모듈은 서로 다른 문제를 해결하기 위해 설계되었다.

- **Flexbox**: 한 방향(행 또는 열)으로 아이템을 정렬하고 분배하는 **1차원 레이아웃**
- **Grid**: 행과 열을 동시에 제어하는 **2차원 레이아웃**

단순히 "어느 것이 더 좋은가"가 아니라, **어떤 레이아웃 문제를 풀고 있는가**에 따라 적합한 도구가 달라진다. 이 문서에서는 각각의 동작 원리, 핵심 속성, 실전 패턴, 그리고 선택 기준을 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 Flexbox (Flexible Box Layout)

Flexbox는 **콘텐츠 기반의 1차원 레이아웃** 시스템이다. 아이템의 크기와 개수에 따라 공간을 유연하게 분배한다.

#### 주축(Main Axis)과 교차축(Cross Axis)

Flexbox의 모든 동작은 두 축을 기준으로 이루어진다.

```
flex-direction: row (기본값)

주축(Main Axis) →
┌─────────────────────────────────┐
│  [Item1]  [Item2]  [Item3]      │ ↕ 교차축(Cross Axis)
└─────────────────────────────────┘

flex-direction: column

교차축(Cross Axis) →
┌──────────┐
│  [Item1]  │
│  [Item2]  │ ↕ 주축(Main Axis)
│  [Item3]  │
└──────────┘
```

#### flex-direction

주축의 방향을 결정한다.

```css
.container {
  display: flex;
  flex-direction: row;            /* → 왼쪽에서 오른쪽 (기본값) */
  /* flex-direction: row-reverse;    ← 오른쪽에서 왼쪽 */
  /* flex-direction: column;         ↓ 위에서 아래 */
  /* flex-direction: column-reverse; ↑ 아래에서 위 */
}
```

#### justify-content (주축 정렬)

주축 방향으로 아이템을 어떻게 분배할지 결정한다.

```css
.container {
  display: flex;
  justify-content: flex-start;    /* [A][B][C]         */
  /* justify-content: flex-end;      →      [A][B][C] */
  /* justify-content: center;        →  [A][B][C]     */
  /* justify-content: space-between; → [A]  [B]  [C]  */
  /* justify-content: space-around;  → _[A]_[B]_[C]_  */
  /* justify-content: space-evenly;  → _[A]__[B]__[C]_ */
}
```

#### align-items (교차축 정렬)

교차축 방향으로 아이템을 정렬한다.

```css
.container {
  display: flex;
  height: 200px;
  align-items: stretch;     /* 기본값: 아이템이 교차축 전체를 채움 */
  /* align-items: flex-start;  교차축 시작점 정렬 */
  /* align-items: flex-end;    교차축 끝점 정렬 */
  /* align-items: center;      교차축 중앙 정렬 */
  /* align-items: baseline;    텍스트 기준선 정렬 */
}
```

#### flex-grow / flex-shrink / flex-basis

아이템의 크기 분배를 제어하는 핵심 속성이다.

```css
.item {
  flex-basis: 200px;  /* 아이템의 기본 크기 (주축 방향) */
  flex-grow: 1;       /* 남은 공간을 비율대로 분배받음 */
  flex-shrink: 1;     /* 공간 부족 시 비율대로 줄어듦 */
}

/* 축약형 */
.item { flex: 1; }           /* flex: 1 1 0% */
.item { flex: 0 0 200px; }   /* 고정 크기, 늘어나지도 줄어들지도 않음 */
```

```
컨테이너 너비: 600px

[flex:1] [flex:2] [flex:1]  → 150px, 300px, 150px
  1/4      2/4      1/4     (남은 공간을 1:2:1로 분배)
```

#### flex-wrap과 gap

```css
.container {
  display: flex;
  flex-wrap: wrap;   /* 공간 부족 시 다음 줄로 넘김 */
  gap: 16px;         /* 아이템 간 간격 */
}
```

```
flex-wrap: nowrap (기본값)        flex-wrap: wrap
┌──────────────────────┐         ┌──────────────────────┐
│ [A][B][C][D][E][F]   │         │ [A] [B] [C] [D]      │
└──────────────────────┘         │ [E] [F]               │
  → 아이템이 줄어듦                └──────────────────────┘
                                   → 다음 줄로 넘어감
```

#### order

HTML 순서를 변경하지 않고 시각적 순서를 바꾼다.

```css
.item-c { order: -1; }  /* 가장 앞으로 이동 */
.item-a { order: 0; }   /* 기본값 */
.item-b { order: 1; }   /* 뒤로 이동 */
```

> ⚠️ `order`는 시각적 순서만 변경하며, 스크린 리더의 읽기 순서(DOM 순서)는 바뀌지 않으므로 접근성에 주의해야 한다.

---

### 2.2 CSS Grid Layout

Grid는 **레이아웃 기반의 2차원 시스템**이다. 행과 열을 먼저 정의하고, 아이템을 그 안에 배치한다.

#### grid-template-columns / grid-template-rows

그리드의 열과 행 구조를 정의한다.

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 200px;  /* 3열: 고정-유연-고정 */
  grid-template-rows: 80px 1fr 60px;       /* 3행: 헤더-본문-푸터 */
}
```

```
200px      1fr       200px
┌─────┬───────────┬─────┐  80px
│     │           │     │
├─────┼───────────┼─────┤
│     │           │     │  1fr (남은 공간)
│     │           │     │
├─────┼───────────┼─────┤
│     │           │     │  60px
└─────┴───────────┴─────┘
```

#### fr 단위 (fraction)

남은 공간을 비율로 분배하는 그리드 전용 단위이다.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  /* 사용 가능한 공간을 1:2:1 비율로 분배 */
}
```

#### repeat()

반복되는 트랙 정의를 간결하게 작성한다.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);          /* 1fr 1fr 1fr */
  grid-template-columns: repeat(4, 100px 1fr);    /* 100px 1fr 100px 1fr 100px 1fr 100px 1fr */
}
```

#### minmax()

트랙의 최소/최대 크기를 지정한다.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(200px, 1fr));
  /* 각 열은 최소 200px, 최대 1fr */
}
```

#### auto-fill vs auto-fit

컨테이너 크기에 따라 열 개수를 자동으로 결정한다.

```css
/* auto-fill: 빈 트랙도 공간을 차지함 */
.grid-fill {
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
}

/* auto-fit: 빈 트랙을 0으로 축소하여 아이템이 남은 공간을 채움 */
.grid-fit {
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

```
컨테이너 800px, 아이템 2개, minmax(200px, 1fr)

auto-fill:  [Item1: 200px] [Item2: 200px] [빈: 200px] [빈: 200px]
auto-fit:   [Item1: 400px] [Item2: 400px]  ← 빈 공간을 채움
```

#### grid-area와 Named Lines

영역 이름으로 직관적인 레이아웃을 구성한다.

```css
.grid {
  display: grid;
  grid-template-columns: 200px 1fr 200px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header  header  header"
    "sidebar content aside"
    "footer  footer  footer";
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.aside   { grid-area: aside; }
.footer  { grid-area: footer; }
```

```
┌──────────────────────────────┐
│           header             │
├───────┬──────────────┬───────┤
│       │              │       │
│sidebar│   content    │ aside │
│       │              │       │
├───────┴──────────────┴───────┤
│           footer             │
└──────────────────────────────┘
```

---

### 2.3 Flexbox vs Grid 비교

| 기준 | Flexbox | Grid |
|------|---------|------|
| **차원** | 1차원 (행 또는 열) | 2차원 (행과 열 동시) |
| **접근 방식** | 콘텐츠 기반 (Content-first) | 레이아웃 기반 (Layout-first) |
| **크기 결정** | 아이템 크기가 레이아웃을 결정 | 레이아웃이 아이템 크기를 결정 |
| **정렬 방향** | 주축 한 방향 정렬에 강함 | 양방향 정렬에 강함 |
| **적합한 경우** | 네비게이션, 버튼 그룹, 카드 내부 | 페이지 레이아웃, 카드 그리드, 대시보드 |
| **아이템 배치** | 소스 순서 기반 흐름 | 명시적 좌표/영역 배치 가능 |

**핵심 차이: 콘텐츠 기반 vs 레이아웃 기반**

```
Flexbox (콘텐츠 기반):
아이템 크기에 따라 레이아웃이 달라짐
┌──────────────────────────┐
│ [짧은텍스트] [긴 텍스트 내용] [중간] │  ← 각 아이템 너비가 다름
└──────────────────────────┘

Grid (레이아웃 기반):
레이아웃을 먼저 정의하고 아이템을 배치
┌────────┬────────┬────────┐
│ Item1  │ Item2  │ Item3  │  ← 모든 열이 동일한 너비
└────────┴────────┴────────┘
```

---

### 2.4 중첩 레이아웃: Grid 안에 Flexbox

실전에서는 Grid와 Flexbox를 함께 사용하는 것이 일반적이다. **전체 페이지 구조는 Grid**, **컴포넌트 내부는 Flexbox**로 구성하는 패턴이 효과적이다.

```css
/* 페이지 전체: Grid */
.page {
  display: grid;
  grid-template-columns: 250px 1fr;
  grid-template-rows: 60px 1fr 40px;
  grid-template-areas:
    "nav    nav"
    "sidebar main"
    "footer footer";
  min-height: 100vh;
}

/* 네비게이션 내부: Flexbox */
.nav {
  grid-area: nav;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
}

/* 카드 내부: Flexbox */
.card {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  margin-top: auto;  /* 하단에 고정 */
}
```

```
┌─────────────────────────────────────┐
│ [Logo]  [Nav Links →]  [User Menu]  │  ← nav (Flexbox)
├─────────┬───────────────────────────┤
│         │ ┌─────┐ ┌─────┐ ┌─────┐  │
│ Sidebar │ │Card │ │Card │ │Card │  │  ← main 영역 안 카드들
│         │ │(Flex)│ │(Flex)│ │(Flex)│  │
│         │ └─────┘ └─────┘ └─────┘  │
├─────────┴───────────────────────────┤
│              Footer                 │
└─────────────────────────────────────┘
  ↑ 전체 구조: Grid
```

---

## 3. 예시

### 3.1 네비게이션 바 (Flexbox)

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 24px;
  height: 60px;
  background: #1a1a2e;
  color: white;
}

.nav-links {
  display: flex;
  gap: 24px;
  list-style: none;
}

.nav-right {
  display: flex;
  align-items: center;
  gap: 16px;
}
```

```html
<nav class="navbar">
  <div class="logo">MyApp</div>
  <ul class="nav-links">
    <li><a href="#">홈</a></li>
    <li><a href="#">서비스</a></li>
    <li><a href="#">소개</a></li>
  </ul>
  <div class="nav-right">
    <button>로그인</button>
  </div>
</nav>
```

```
┌──────────────────────────────────────────┐
│ MyApp     홈  서비스  소개       [로그인] │
└──────────────────────────────────────────┘
  ↑ space-between으로 양쪽 끝 + 중앙 배치
```

---

### 3.2 카드 그리드 (Grid)

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 24px;
  padding: 24px;
}

.card {
  display: flex;
  flex-direction: column;
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  overflow: hidden;
}

.card-body {
  flex: 1;
  padding: 16px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  padding: 12px 16px;
  border-top: 1px solid #e0e0e0;
}
```

```
넓은 화면 (3열):
┌──────────┐ ┌──────────┐ ┌──────────┐
│  이미지   │ │  이미지   │ │  이미지   │
│  제목     │ │  제목     │ │  제목     │
│  설명     │ │  설명     │ │  설명     │
│ [더보기] ♥│ │ [더보기] ♥│ │ [더보기] ♥│
└──────────┘ └──────────┘ └──────────┘

좁은 화면 (1열) — 미디어 쿼리 없이 자동 반응형:
┌────────────────────────────────┐
│  이미지                         │
│  제목                           │
│  설명                           │
│  [더보기]                    ♥  │
└────────────────────────────────┘
```

---

### 3.3 Holy Grail 레이아웃

전통적인 웹 레이아웃 패턴을 Grid로 간결하게 구현한다.

```css
.holy-grail {
  display: grid;
  grid-template: 
    "header header header" 80px
    "left   main   right"  1fr
    "footer footer footer" 60px
    / 200px 1fr    200px;
  min-height: 100vh;
  gap: 1px;
}

.header { grid-area: header; background: #2d3436; color: white; }
.left   { grid-area: left;   background: #dfe6e9; }
.main   { grid-area: main;   background: #ffffff; }
.right  { grid-area: right;  background: #dfe6e9; }
.footer { grid-area: footer; background: #2d3436; color: white; }

/* 반응형: 모바일에서 단일 열 */
@media (max-width: 768px) {
  .holy-grail {
    grid-template:
      "header" 60px
      "main"   1fr
      "left"   auto
      "right"  auto
      "footer" 60px
      / 1fr;
  }
}
```

```
데스크톱:                          모바일:
┌──────────────────────┐          ┌──────────┐
│       Header         │          │  Header  │
├──────┬────────┬──────┤          ├──────────┤
│      │        │      │          │          │
│ Left │  Main  │Right │          │   Main   │
│      │        │      │          │          │
├──────┴────────┴──────┤          ├──────────┤
│       Footer         │          │   Left   │
└──────────────────────┘          ├──────────┤
                                  │  Right   │
                                  ├──────────┤
                                  │  Footer  │
                                  └──────────┘
```

---

### 3.4 반응형 갤러리

미디어 쿼리 없이 완전한 반응형 갤러리를 구현한다.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 16px;
}

.gallery-item {
  aspect-ratio: 1;
  overflow: hidden;
  border-radius: 8px;
}

.gallery-item img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* 특정 아이템을 크게 표시 */
.gallery-item.featured {
  grid-column: span 2;
  grid-row: span 2;
}
```

```
┌──────────────┬───────┬───────┐
│              │       │       │
│   Featured   │  Img  │  Img  │
│   (2x2)     │       │       │
│              ├───────┼───────┤
│              │       │       │
│              │  Img  │  Img  │
├───────┬──────┴┬──────┼───────┤
│       │       │      │       │
│  Img  │  Img  │ Img  │  Img  │
└───────┴───────┴──────┴───────┘
```

---

## 4. 실무 활용

### 4.1 레이아웃 선택 기준

```
레이아웃 결정 플로우차트:

Q: 행과 열을 동시에 제어해야 하는가?
├── Yes → CSS Grid
│         Q: 아이템 위치를 명시적으로 지정해야 하는가?
│         ├── Yes → grid-area / grid-column + grid-row
│         └── No  → auto-placement + repeat(auto-fit, ...)
│
└── No → Flexbox
          Q: 아이템 크기가 콘텐츠에 따라 달라져야 하는가?
          ├── Yes → flex: 0 0 auto (기본 흐름)
          └── No  → flex: 1 (균등 분배)
```

**실무 선택 가이드:**

| 상황 | 추천 | 이유 |
|------|------|------|
| 네비게이션 바 | Flexbox | 한 줄 수평 정렬 |
| 폼 필드 정렬 | Flexbox | 라벨-입력 쌍 정렬 |
| 카드 리스트 | Grid | 균일한 열 배치 |
| 대시보드 | Grid | 복잡한 2차원 배치 |
| 버튼 그룹 | Flexbox | 가변 너비 아이템 정렬 |
| 이미지 갤러리 | Grid | 행/열 span 활용 |
| 모달 내부 | Flexbox | 단순 수직 정렬 |
| 전체 페이지 구조 | Grid | 헤더/사이드바/메인/푸터 |

---

### 4.2 CSS Grid로 디자인 시스템 그리드 구현

실무에서 사용하는 12열 그리드 시스템을 CSS Grid로 구현한다.

```css
.grid-system {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: 24px;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 24px;
}

/* 유틸리티 클래스 */
.col-1  { grid-column: span 1; }
.col-2  { grid-column: span 2; }
.col-3  { grid-column: span 3; }
.col-4  { grid-column: span 4; }
.col-6  { grid-column: span 6; }
.col-8  { grid-column: span 8; }
.col-12 { grid-column: span 12; }

/* 반응형 */
@media (max-width: 768px) {
  .grid-system { grid-template-columns: repeat(4, 1fr); gap: 16px; }
  .col-md-4 { grid-column: span 4; }  /* 모바일에서 전체 너비 */
}
```

```
12열 그리드 시스템:
┌─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┬─┐
│1│2│3│4│5│6│7│8│9│10│11│12│
└─┴─┴─┴─┴─┴─┴─┴─┴─┴─┴──┴──┘

col-4 + col-8 조합:
┌──────────┬──────────────────────┐
│  col-4   │       col-8          │
│ (사이드바)│      (메인 콘텐츠)    │
└──────────┴──────────────────────┘

col-3 × 4 조합:
┌───────┬───────┬───────┬───────┐
│ col-3 │ col-3 │ col-3 │ col-3 │
└───────┴───────┴───────┴───────┘
```

---

## 5. 면접 질문 & 답변

### Q1. `flex: 1`은 정확히 무엇을 의미하는가?

**A:** `flex: 1`은 `flex: 1 1 0%`의 축약형이다.

- `flex-grow: 1` — 남은 공간을 다른 flex-grow 아이템과 비율대로 나눠 가짐
- `flex-shrink: 1` — 공간이 부족하면 비율대로 줄어듦
- `flex-basis: 0%` — 아이템의 기본 크기를 0으로 설정하여, **모든 공간이 flex-grow 비율로만 분배**됨

주의할 점은 `flex: 1`과 `flex: auto`(`flex: 1 1 auto`)의 차이다. `flex: auto`는 아이템의 콘텐츠 크기를 기본값으로 사용한 뒤 남은 공간을 분배하지만, `flex: 1`은 콘텐츠 크기를 무시하고 전체 공간을 비율로 분배한다.

---

### Q2. `auto-fill`과 `auto-fit`의 차이는 무엇인가?

**A:** 둘 다 `repeat()` 함수 안에서 사용되며, 컨테이너 크기에 따라 트랙 수를 자동으로 결정한다. 차이는 **아이템이 부족할 때** 나타난다.

- `auto-fill`: 빈 트랙도 공간을 유지한다. 아이템이 적어도 그리드 구조가 보존된다.
- `auto-fit`: 빈 트랙을 0으로 축소하여, 기존 아이템이 남은 공간을 채운다.

```css
/* 아이템 2개, 컨테이너 800px */
grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
/* → [200px] [200px] [200px] [200px]  빈 트랙 유지 */

grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
/* → [400px] [400px]  아이템이 공간을 채움 */
```

실무에서는 대부분 `auto-fit`을 사용한다. 아이템이 적을 때도 공간을 효율적으로 활용하기 때문이다.

---

### Q3. Flexbox에서 `margin: auto`가 특별하게 동작하는 이유는?

**A:** Flexbox 컨테이너 안에서 `margin: auto`는 **남은 여백 공간을 모두 흡수**한다. 이는 일반 블록 레이아웃에서 `margin: 0 auto`가 수평 중앙 정렬만 하는 것과 다르다.

```css
/* 네비게이션에서 마지막 아이템을 오른쪽 끝으로 밀기 */
.nav { display: flex; }
.nav-item:last-child { margin-left: auto; }
```

```
margin-left: auto 적용 전:  [A] [B] [C] [D]
margin-left: auto 적용 후:  [A] [B] [C]          [D]
                                        ← auto가 공간 흡수 →
```

이 동작은 Flexbox 명세에 정의되어 있으며, `justify-content`보다 우선순위가 높다. 수직 방향에서도 동일하게 작동하므로, `margin-top: auto`로 아이템을 하단에 고정할 수 있다.

---

## 6. 핵심 질문 답변

> **Flexbox와 Grid는 각각 어떤 레이아웃 문제에 적합한가?**

### Flexbox의 레이아웃 알고리즘

Flexbox는 **1차원 흐름 기반** 알고리즘으로 동작한다:

1. **주축 결정**: `flex-direction`으로 아이템이 흐르는 방향을 설정
2. **기본 크기 계산**: 각 아이템의 `flex-basis` (또는 width/height)로 초기 크기 결정
3. **남은 공간 분배**: 컨테이너에 여유 공간이 있으면 `flex-grow` 비율로 분배
4. **초과 공간 축소**: 아이템 합이 컨테이너를 초과하면 `flex-shrink` 비율로 축소
5. **교차축 정렬**: `align-items`로 교차축 방향 정렬 수행

Flexbox는 **콘텐츠가 레이아웃을 결정**한다. 아이템의 크기, 개수, 내용에 따라 레이아웃이 유동적으로 변한다. 따라서 다음과 같은 상황에 적합하다:

- 한 줄의 아이템을 정렬하고 간격을 분배할 때
- 아이템 크기가 콘텐츠에 따라 달라져야 할 때
- 컴포넌트 내부의 미시적 레이아웃

### Grid의 레이아웃 알고리즘

Grid는 **2차원 좌표 기반** 알고리즘으로 동작한다:

1. **트랙 정의**: `grid-template-columns/rows`로 행과 열의 구조를 먼저 생성
2. **아이템 배치**: 명시적 배치(`grid-area`) 또는 자동 배치 알고리즘 사용
3. **트랙 크기 조정**: `fr`, `minmax()` 등으로 트랙 크기를 유연하게 계산
4. **정렬**: 트랙 내에서 아이템 정렬 수행

Grid는 **레이아웃이 콘텐츠를 결정**한다. 먼저 격자 구조를 정의하고, 아이템을 그 안에 배치한다. 따라서 다음과 같은 상황에 적합하다:

- 행과 열을 동시에 제어해야 할 때
- 아이템을 특정 위치에 명시적으로 배치할 때
- 페이지 전체의 거시적 레이아웃

### 선택 기준 요약

```
"이 아이템들을 한 줄로 예쁘게 정렬하고 싶다" → Flexbox
"이 페이지를 격자 구조로 나누고 싶다"        → Grid
"둘 다 필요하다"                            → Grid(구조) + Flexbox(내부)
```

**결론**: Flexbox와 Grid는 경쟁 관계가 아니라 **상호 보완 관계**이다. 전체 페이지 구조는 Grid로 잡고, 각 컴포넌트 내부는 Flexbox로 정렬하는 것이 현대 CSS 레이아웃의 모범 사례이다.
