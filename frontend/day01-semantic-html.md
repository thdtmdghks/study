# Day 1 - HTML: 시맨틱 마크업, 문서 구조, 메타 태그, SEO 기초

> 📅 63일 프론트엔드 커리큘럼 — 1일차

---

## 1. 핵심 질문

> **시맨틱 태그를 사용하면 SEO와 접근성에 어떤 영향을 미치는가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 종합적으로 다룬다.

---

## 2. 개념 설명

### 2-1. 시맨틱 마크업

시맨틱(Semantic) 마크업이란 **콘텐츠의 의미를 태그 자체로 전달**하는 HTML 작성 방식이다. `<div>`와 `<span>`은 의미가 없는 컨테이너지만, 시맨틱 태그는 브라우저·검색 엔진·보조 기술에 콘텐츠의 역할을 명확히 알려준다.

| 태그 | 의미 | 올바른 사용 |
|------|------|------------|
| `<header>` | 소개 콘텐츠, 내비게이션 보조 | 페이지 또는 섹션의 머리글 영역. 로고, 제목, 내비게이션 포함 |
| `<nav>` | 주요 내비게이션 링크 집합 | 메인 메뉴, 사이드바 메뉴, 페이지네이션, 브레드크럼 |
| `<main>` | 문서의 핵심 콘텐츠 | **페이지당 1개만** 사용. 반복되지 않는 고유 콘텐츠 영역 |
| `<section>` | 주제별로 그룹화된 콘텐츠 | 보통 제목(`h2`~`h6`)을 포함하는 논리적 구획 |
| `<article>` | 독립적으로 배포·재사용 가능한 콘텐츠 | 블로그 포스트, 뉴스 기사, 댓글, 위젯 |
| `<aside>` | 주변 콘텐츠와 간접적으로 관련된 콘텐츠 | 사이드바, 콜아웃 박스, 관련 링크 |
| `<footer>` | 가장 가까운 섹셔닝 콘텐츠의 꼬리글 | 저작권, 연락처, 관련 문서 링크 |

**핵심 원칙:**
- `<article>` 안에 `<header>`와 `<footer>`를 넣을 수 있다 (각 article이 독립 문서이므로).
- `<section>`과 `<article>`은 중첩 가능하다. 예: 블로그 글(`article`) 안에 챕터(`section`).
- `<nav>`는 모든 링크 그룹에 쓰는 것이 아니라, **주요 내비게이션 블록**에만 사용한다.

### 2-2. 문서 구조

```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>페이지 제목</title>
</head>
<body>
  <!-- 콘텐츠 -->
</body>
</html>
```

| 요소 | 설명 |
|------|------|
| `<!DOCTYPE html>` | HTML5 문서임을 선언. 브라우저가 **표준 모드(Standards Mode)**로 렌더링하도록 지시 |
| `<html lang="ko">` | 문서의 루트 요소. `lang` 속성은 스크린 리더의 음성 엔진 선택과 검색 엔진의 언어 판별에 사용 |
| `<head>` | 메타데이터 컨테이너. 브라우저에 표시되지 않는 정보(인코딩, 뷰포트, 스타일시트, 스크립트 등) |
| `<body>` | 사용자에게 표시되는 모든 콘텐츠 |

**문서 아웃라인 알고리즘:**

HTML5 명세에는 `<section>`, `<article>`, `<nav>`, `<aside>` 등 섹셔닝 콘텐츠가 자동으로 새 아웃라인 항목을 생성하는 알고리즘이 정의되어 있다. 하지만 **어떤 브라우저도 이를 구현하지 않았기 때문에**, 실무에서는 `h1`~`h6`의 계층을 직접 관리해야 한다.

```html
<!-- ✅ 권장: 명시적 제목 계층 -->
<body>
  <h1>사이트 제목</h1>
  <main>
    <article>
      <h2>글 제목</h2>
      <section>
        <h3>소제목</h3>
      </section>
    </article>
  </main>
</body>
```

### 2-3. 메타 태그

#### 필수 메타 태그

```html
<head>
  <!-- 문자 인코딩: 반드시 첫 1024바이트 안에 위치 -->
  <meta charset="UTF-8">

  <!-- 반응형 뷰포트 설정 -->
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- 페이지 설명: 검색 결과 스니펫에 표시 (약 155자 권장) -->
  <meta name="description" content="63일 프론트엔드 커리큘럼 1일차: 시맨틱 HTML 학습 가이드">

  <title>Day 1 - 시맨틱 HTML | 프론트엔드 스터디</title>
</head>
```

#### Open Graph & Twitter Card

```html
<!-- Open Graph (Facebook, KakaoTalk, Slack 등) -->
<meta property="og:title" content="시맨틱 HTML 완벽 가이드">
<meta property="og:description" content="시맨틱 마크업, 문서 구조, SEO 기초를 다룹니다.">
<meta property="og:image" content="https://example.com/og-image.png">
<meta property="og:url" content="https://example.com/day01">
<meta property="og:type" content="article">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="시맨틱 HTML 완벽 가이드">
<meta name="twitter:description" content="시맨틱 마크업, 문서 구조, SEO 기초를 다룹니다.">
<meta name="twitter:image" content="https://example.com/twitter-image.png">
```

| 메타 태그 | 역할 |
|-----------|------|
| `charset` | 문자 인코딩 지정. UTF-8이 사실상 표준 |
| `viewport` | 모바일 브라우저의 뷰포트 크기·확대 비율 제어 |
| `description` | 검색 엔진 결과 페이지(SERP)의 스니펫 텍스트 |
| `og:*` | 소셜 미디어 공유 시 미리보기 카드 정보 |
| `twitter:card` | 트위터 전용 카드 형식 (`summary`, `summary_large_image` 등) |

### 2-4. SEO 기초

#### 제목 계층 (h1~h6)

- `<h1>`은 페이지당 **1개**만 사용 (검색 엔진이 페이지 주제를 판단하는 핵심 신호).
- 제목 레벨을 건너뛰지 않는다 (`h1` → `h3` ❌, `h1` → `h2` → `h3` ✅).
- 제목은 시각적 크기가 아닌 **콘텐츠의 논리적 계층**을 반영해야 한다.

#### 구조화된 데이터 (JSON-LD)

검색 엔진이 콘텐츠를 더 정확히 이해하도록 **구조화된 데이터**를 제공한다. Google은 JSON-LD 형식을 권장한다.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "시맨틱 HTML 완벽 가이드",
  "author": { "@type": "Person", "name": "홍길동" },
  "datePublished": "2025-01-01"
}
</script>
```

#### robots.txt

웹 크롤러의 접근을 제어하는 파일. 사이트 루트(`/robots.txt`)에 위치한다.

```
User-agent: *
Allow: /
Disallow: /admin/
Sitemap: https://example.com/sitemap.xml
```

#### sitemap.xml

검색 엔진에 사이트의 페이지 목록을 알려주는 XML 파일이다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/</loc>
    <lastmod>2025-01-01</lastmod>
  </url>
</urlset>
```

#### Canonical URL

중복 콘텐츠 문제를 방지하기 위해 **대표 URL**을 지정한다.

```html
<link rel="canonical" href="https://example.com/day01">
```

동일 콘텐츠가 여러 URL로 접근 가능할 때(`?sort=date`, `/page/1` 등), 검색 엔진에 원본 URL을 알려준다.

### 2-5. div/span 남용 문제와 시맨틱 대안

**"Div Soup"의 문제점:**

1. **접근성 저하**: 스크린 리더가 페이지 구조를 파악할 수 없다. `<div>`는 ARIA 랜드마크 역할이 없다.
2. **SEO 불이익**: 검색 엔진이 콘텐츠의 중요도와 관계를 판단하기 어렵다.
3. **유지보수 어려움**: 클래스명에 의존하므로 구조 파악이 힘들다.

| div/span 남용 | 시맨틱 대안 |
|---------------|------------|
| `<div class="header">` | `<header>` |
| `<div class="nav">` | `<nav>` |
| `<div class="main">` | `<main>` |
| `<div class="sidebar">` | `<aside>` |
| `<div class="footer">` | `<footer>` |
| `<span class="time">` | `<time datetime="...">` |
| `<div class="figure">` | `<figure>` + `<figcaption>` |
| `<span>` (강조 용도) | `<em>`, `<strong>` |

---

## 3. 예시

### 3-1. 올바른 시맨틱 구조 vs Div Soup

**❌ Div Soup:**

```html
<div class="header">
  <div class="logo">My Site</div>
  <div class="nav">
    <div class="nav-item"><a href="/">홈</a></div>
    <div class="nav-item"><a href="/about">소개</a></div>
  </div>
</div>
<div class="content">
  <div class="post">
    <div class="post-title">글 제목</div>
    <div class="post-body">본문 내용</div>
  </div>
  <div class="sidebar">관련 링크</div>
</div>
<div class="footer">© 2025</div>
```

**✅ 시맨틱 마크업:**

```html
<header>
  <h1>My Site</h1>
  <nav aria-label="메인 메뉴">
    <ul>
      <li><a href="/">홈</a></li>
      <li><a href="/about">소개</a></li>
    </ul>
  </nav>
</header>
<main>
  <article>
    <h2>글 제목</h2>
    <p>본문 내용</p>
  </article>
  <aside aria-label="관련 링크">관련 링크</aside>
</main>
<footer>
  <p><small>© 2025</small></p>
</footer>
```

**차이점 분석:**
- 스크린 리더 사용자는 시맨틱 버전에서 `header`, `nav`, `main`, `article`, `aside`, `footer` 랜드마크로 **즉시 이동**할 수 있다.
- 검색 엔진은 `<article>` 안의 `<h2>`를 핵심 콘텐츠 제목으로 인식한다.
- Div Soup에서는 클래스명을 분석해야만 구조를 추측할 수 있다.

### 3-2. 메타 태그 실전 설정 (완전한 `<head>`)

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>시맨틱 HTML 가이드 | 프론트엔드 스터디</title>
  <meta name="description" content="HTML 시맨틱 마크업의 올바른 사용법과 SEO 최적화 전략을 학습합니다.">
  <link rel="canonical" href="https://example.com/day01">

  <!-- Open Graph -->
  <meta property="og:title" content="시맨틱 HTML 가이드">
  <meta property="og:description" content="HTML 시맨틱 마크업과 SEO 최적화 전략">
  <meta property="og:image" content="https://example.com/images/day01-og.png">
  <meta property="og:url" content="https://example.com/day01">
  <meta property="og:type" content="article">
  <meta property="og:locale" content="ko_KR">

  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image">

  <!-- 구조화된 데이터 -->
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Article",
    "headline": "시맨틱 HTML 가이드",
    "author": { "@type": "Person", "name": "홍길동" },
    "datePublished": "2025-01-01",
    "image": "https://example.com/images/day01-og.png"
  }
  </script>
</head>
```

---

## 4. 실무 활용

### 4-1. Next.js의 Metadata 설정

Next.js App Router(13+)에서는 `metadata` 객체로 메타 태그를 관리한다.

```tsx
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "프론트엔드 스터디",
  description: "63일 프론트엔드 커리큘럼",
  openGraph: {
    title: "프론트엔드 스터디",
    description: "63일 프론트엔드 커리큘럼",
    images: ["/og-image.png"],
  },
};
```

페이지별로 `metadata`를 export하면 자동으로 병합·오버라이드된다.

### 4-2. SPA에서의 SEO 문제와 해결

**문제:** React, Vue 등 SPA는 JavaScript가 실행되어야 콘텐츠가 렌더링된다. 검색 엔진 크롤러가 JS를 실행하지 못하면 빈 페이지를 인덱싱한다.

**해결 방법:**

| 방법 | 설명 | 도구 |
|------|------|------|
| SSR (Server-Side Rendering) | 서버에서 HTML을 완성하여 전달 | Next.js, Nuxt.js |
| SSG (Static Site Generation) | 빌드 시 HTML을 미리 생성 | Next.js, Gatsby, Astro |
| ISR (Incremental Static Regeneration) | SSG + 주기적 재생성 | Next.js |
| 동적 렌더링 | 크롤러에게만 서버 렌더링 결과 제공 | Rendertron, Prerender.io |

**핵심:** Google 크롤러는 JS를 실행할 수 있지만, 렌더링 큐 대기 시간이 있고 다른 검색 엔진(Naver, Bing 등)은 JS 실행 능력이 제한적이다. 따라서 **SSR/SSG가 가장 안정적인 SEO 전략**이다.

---

## 5. 면접 질문 & 답변

### Q1. 시맨틱 태그를 사용하는 이유는 무엇인가요?

**A:** 세 가지 핵심 이유가 있습니다.

1. **접근성**: 시맨틱 태그는 암묵적 ARIA 역할을 가집니다. 예를 들어 `<nav>`는 `role="navigation"`과 동일하여, 스크린 리더 사용자가 랜드마크 탐색으로 페이지 구조를 빠르게 파악할 수 있습니다.
2. **SEO**: 검색 엔진은 `<article>`, `<main>` 등의 태그로 핵심 콘텐츠를 식별하고, `<nav>`의 링크를 사이트 구조 파악에 활용합니다.
3. **유지보수성**: 태그 자체가 역할을 설명하므로 코드 가독성이 높아지고, 클래스명에 의존하지 않아도 구조를 이해할 수 있습니다.

### Q2. `<section>`과 `<article>`의 차이는 무엇인가요?

**A:** `<article>`은 **독립적으로 의미가 완결**되는 콘텐츠입니다. RSS 피드에 단독으로 실어도 의미가 통하는지가 판단 기준입니다. 블로그 글, 뉴스 기사, 댓글이 해당합니다.

`<section>`은 **주제별로 그룹화**된 콘텐츠 구획입니다. 단독으로는 의미가 불완전하며, 보통 제목 태그를 포함합니다. 한 article 안의 챕터들이 대표적인 예입니다.

정리하면, article은 "독립 콘텐츠", section은 "주제별 구획"입니다.

### Q3. SPA에서 SEO를 개선하려면 어떻게 해야 하나요?

**A:** SPA는 클라이언트에서 JS로 렌더링하므로 크롤러가 콘텐츠를 인식하지 못할 수 있습니다. 해결 방법은 다음과 같습니다.

1. **SSR/SSG 프레임워크 사용**: Next.js(React), Nuxt.js(Vue)로 서버에서 완성된 HTML을 제공합니다.
2. **메타 태그 동적 관리**: `react-helmet`이나 Next.js의 `metadata` API로 페이지별 title, description, OG 태그를 설정합니다.
3. **구조화된 데이터 삽입**: JSON-LD로 검색 엔진에 콘텐츠 유형과 정보를 명시합니다.
4. **sitemap.xml과 robots.txt 제공**: 크롤러가 모든 페이지를 발견할 수 있도록 합니다.

---

## 6. 핵심 질문 답변

> **시맨틱 태그를 사용하면 SEO와 접근성에 어떤 영향을 미치는가?**

### 스크린 리더에 미치는 영향

시맨틱 태그는 **암묵적 ARIA 랜드마크 역할**을 가진다.

| 시맨틱 태그 | 암묵적 ARIA 역할 |
|------------|-----------------|
| `<header>` (최상위) | `role="banner"` |
| `<nav>` | `role="navigation"` |
| `<main>` | `role="main"` |
| `<aside>` | `role="complementary"` |
| `<footer>` (최상위) | `role="contentinfo"` |
| `<form>` (이름 있을 때) | `role="form"` |

스크린 리더 사용자는 이 랜드마크를 기반으로 **페이지 내 점프 탐색**을 수행한다. `<div>`만으로 구성된 페이지에서는 이 기능이 작동하지 않아, 사용자가 전체 콘텐츠를 순차적으로 읽어야 한다. 이는 시각 장애 사용자의 탐색 시간을 수 배로 증가시킨다.

### 검색 엔진 크롤러에 미치는 영향

1. **콘텐츠 중요도 판단**: 크롤러는 `<main>` 안의 콘텐츠를 핵심으로, `<aside>`를 부가 정보로, `<nav>`를 사이트 구조 정보로 분류한다.
2. **제목 계층 분석**: `<h1>`~`<h6>`의 계층 구조로 페이지의 주제와 하위 주제를 파악한다.
3. **링크 가치 평가**: `<nav>` 안의 링크는 사이트 구조를 나타내는 내비게이션 링크로, `<article>` 안의 링크는 콘텐츠 관련 링크로 구분하여 가중치를 다르게 부여한다.
4. **리치 스니펫**: 시맨틱 마크업 + JSON-LD 조합으로 검색 결과에 별점, 가격, FAQ 등 풍부한 정보가 표시될 수 있다.

### 브라우저 기본 스타일에 미치는 영향

브라우저는 시맨틱 태그에 **User Agent Stylesheet**을 적용한다.

- `<h1>`~`<h6>`: 크기별 기본 폰트 사이즈와 마진
- `<strong>`: `font-weight: bold`
- `<em>`: `font-style: italic`
- `<ul>`, `<ol>`: 기본 리스트 스타일과 들여쓰기
- `<blockquote>`: 기본 마진과 들여쓰기

이는 **CSS가 로드되지 않는 상황**(네트워크 오류, 저사양 기기 등)에서도 콘텐츠의 구조와 강조가 유지됨을 의미한다. `<div>`로만 구성된 페이지는 CSS 없이 평면적인 텍스트 덩어리가 된다.

### 결론

시맨틱 태그는 단순한 코딩 컨벤션이 아니라, **접근성·SEO·견고성**이라는 세 축을 동시에 강화하는 웹 표준의 핵심이다. `<div>`를 쓸 자리에 적절한 시맨틱 태그가 있는지 항상 먼저 확인하는 습관이 중요하다.
