# Day 2 - HTML: 폼, 접근성(a11y), WAI-ARIA, 키보드 내비게이션

> **학습 목표**: 시맨틱한 폼 마크업, 웹 접근성 원칙, WAI-ARIA 속성, 키보드 내비게이션을 이해하고 실무에 적용할 수 있다.
>
> **연결 학습**: Day 30(접근성 패턴 심화), Day 52(디자인 시스템 접근성)의 기반이 되는 핵심 개념을 다룬다.

---

## 1. 핵심 질문

**접근성 트리(Accessibility Tree)란 무엇이고, DOM 트리와 어떻게 다른가?**

이 질문에 대한 답변은 모든 개념을 학습한 뒤 [섹션 6](#6-핵심-질문-답변)에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 폼 요소

#### input 타입들

HTML5는 다양한 `input` 타입을 제공하며, 올바른 타입 사용은 모바일 키보드 최적화와 기본 유효성 검사를 제공한다.

| 타입 | 용도 | 비고 |
|------|------|------|
| `text` | 일반 텍스트 | 기본값 |
| `email` | 이메일 | 자동 형식 검증 |
| `password` | 비밀번호 | 입력값 마스킹 |
| `tel` | 전화번호 | 모바일에서 숫자 키패드 표시 |
| `number` | 숫자 | `min`, `max`, `step` 속성 지원 |
| `date` | 날짜 | 브라우저 내장 날짜 선택기 |
| `search` | 검색 | 일부 브라우저에서 X 버튼 표시 |
| `url` | URL | 프로토콜 포함 형식 검증 |
| `checkbox` | 체크박스 | 다중 선택 |
| `radio` | 라디오 버튼 | 단일 선택 (같은 `name` 그룹) |

#### label 연결

`label`은 폼 컨트롤에 접근 가능한 이름을 부여하는 가장 기본적인 방법이다.

```html
<!-- 명시적 연결 (권장) -->
<label for="username">사용자 이름</label>
<input type="text" id="username" name="username">

<!-- 암시적 연결 -->
<label>
  이메일
  <input type="email" name="email">
</label>
```

#### fieldset / legend

관련 폼 컨트롤을 논리적으로 그룹화한다. 스크린 리더는 `legend`를 그룹의 제목으로 읽어준다.

```html
<fieldset>
  <legend>배송 방법 선택</legend>
  <label><input type="radio" name="shipping" value="standard"> 일반 배송</label>
  <label><input type="radio" name="shipping" value="express"> 빠른 배송</label>
</fieldset>
```

#### Form Validation: HTML5 내장 vs 커스텀

**HTML5 내장 검증:**

```html
<form novalidate>
  <!-- novalidate: 내장 UI를 끄고 커스텀 검증 사용 시 -->
</form>

<input type="email" required minlength="5" pattern="[a-z]+@[a-z]+\.[a-z]+">
```

주요 속성: `required`, `minlength`, `maxlength`, `pattern`, `min`, `max`

**커스텀 검증 (Constraint Validation API):**

```html
<form id="signupForm">
  <label for="pw">비밀번호</label>
  <input type="password" id="pw" required minlength="8">
  <span id="pw-error" role="alert"></span>
  <button type="submit">가입</button>
</form>

<script>
document.getElementById('signupForm').addEventListener('submit', (e) => {
  const pw = document.getElementById('pw');
  const error = document.getElementById('pw-error');
  if (pw.validity.tooShort) {
    e.preventDefault();
    error.textContent = '비밀번호는 8자 이상이어야 합니다.';
    pw.setAttribute('aria-invalid', 'true');
  }
});
</script>
```

> **실무 팁**: `novalidate`로 브라우저 기본 UI를 끄고, JS로 커스텀 에러 메시지를 표시하되 `role="alert"`로 스크린 리더에 즉시 알린다.

---

### 2.2 접근성(a11y)

#### WCAG 2.1 원칙 — POUR

| 원칙 | 영문 | 설명 | 예시 |
|------|------|------|------|
| **인식 가능** | Perceivable | 모든 정보를 사용자가 인식할 수 있어야 함 | 이미지에 `alt` 텍스트 제공 |
| **운용 가능** | Operable | 모든 기능을 키보드로 조작할 수 있어야 함 | 키보드 내비게이션 지원 |
| **이해 가능** | Understandable | 콘텐츠와 UI 동작을 이해할 수 있어야 함 | 명확한 에러 메시지 |
| **견고함** | Robust | 다양한 보조 기술과 호환되어야 함 | 유효한 HTML, ARIA 사용 |

적합성 수준: **A** (최소) → **AA** (권장, 법적 기준) → **AAA** (최고)

#### 접근성 트리 (Accessibility Tree)

브라우저는 DOM 트리를 파싱한 후 **접근성 트리**를 별도로 생성한다. 이 트리는 OS의 접근성 API(Windows: UI Automation, macOS: NSAccessibility)를 통해 스크린 리더 등 보조 기술에 전달된다.

```
DOM 트리                          접근성 트리
─────────                        ──────────
<div>                            (무시됨 - 시맨틱 의미 없음)
  <nav>                          navigation (랜드마크)
    <a href="/home">홈</a>         link "홈"
  </nav>
  <main>                         main (랜드마크)
    <h1>제목</h1>                  heading level 1 "제목"
    <img src="x" alt="로고">      image "로고"
    <div aria-hidden="true">     (접근성 트리에서 제거됨)
      장식 요소
    </div>
  </main>
</div>
```

접근성 트리의 각 노드가 가지는 속성:
- **Role**: 요소의 역할 (button, link, heading 등)
- **Name**: 접근 가능한 이름 (label 텍스트, alt 텍스트 등)
- **State**: 현재 상태 (checked, expanded, disabled 등)
- **Value**: 현재 값 (input의 입력값 등)

> Chrome DevTools → Elements → Accessibility 탭에서 접근성 트리를 직접 확인할 수 있다.

#### 스크린 리더 동작 원리

```
[웹 페이지] → [DOM 트리] → [접근성 트리] → [OS 접근성 API] → [스크린 리더] → [음성 출력]
```

1. 브라우저가 DOM을 파싱하여 접근성 트리를 구축
2. OS 접근성 API를 통해 보조 기술에 트리 정보 전달
3. 스크린 리더가 Role, Name, State, Value를 조합하여 음성으로 출력
4. DOM 변경 시 접근성 트리도 업데이트 → `aria-live` 영역은 변경 사항을 자동 알림

---

### 2.3 WAI-ARIA

WAI-ARIA(Web Accessibility Initiative - Accessible Rich Internet Applications)는 HTML의 시맨틱이 부족한 경우 보조 기술에 추가 정보를 제공한다.

> **첫 번째 규칙**: 네이티브 HTML 요소로 충분하면 ARIA를 사용하지 않는다. `<button>`이 있는데 `<div role="button">`을 쓰지 않는다.

#### 주요 속성

| 속성 | 용도 | 예시 |
|------|------|------|
| `role` | 요소의 역할 정의 | `role="alert"`, `role="dialog"` |
| `aria-label` | 보이지 않는 접근 가능한 이름 | 아이콘 버튼에 텍스트 부여 |
| `aria-labelledby` | 다른 요소의 텍스트를 이름으로 참조 | 제목을 다이얼로그 이름으로 사용 |
| `aria-describedby` | 추가 설명 연결 | 입력 필드에 도움말 연결 |
| `aria-live` | 동적 콘텐츠 변경 알림 | `polite` (현재 읽기 후), `assertive` (즉시) |
| `aria-hidden` | 접근성 트리에서 제거 | 장식용 아이콘 숨기기 |
| `aria-expanded` | 펼침/접힘 상태 | 아코디언, 드롭다운 |
| `aria-invalid` | 유효성 검사 실패 상태 | 폼 에러 표시 |
| `aria-required` | 필수 입력 표시 | (HTML `required`가 우선) |

#### 랜드마크 역할

```html
<header>  <!-- role="banner" 암시 -->
<nav>     <!-- role="navigation" 암시 -->
<main>    <!-- role="main" 암시 -->
<aside>   <!-- role="complementary" 암시 -->
<footer>  <!-- role="contentinfo" 암시 -->
<form>    <!-- aria-label 또는 aria-labelledby가 있으면 role="form" 암시 -->
```

스크린 리더 사용자는 랜드마크 간 빠르게 이동할 수 있으므로, 시맨틱 HTML 요소를 올바르게 사용하는 것이 중요하다.

---

### 2.4 키보드 내비게이션

#### tabindex

| 값 | 동작 |
|----|------|
| `tabindex="0"` | 자연스러운 탭 순서에 포함 (비대화형 요소를 포커스 가능하게) |
| `tabindex="-1"` | 탭 순서에서 제외, JS로 `.focus()` 가능 |
| `tabindex="1+"` | **사용 금지** — 탭 순서를 강제 변경하여 혼란 유발 |

#### Focus 관리

```html
<!-- 모달 열릴 때 포커스 이동 -->
<div id="modal" role="dialog" aria-labelledby="modal-title" aria-modal="true">
  <h2 id="modal-title">확인</h2>
  <p>정말 삭제하시겠습니까?</p>
  <button id="confirm">삭제</button>
  <button id="cancel">취소</button>
</div>

<script>
function openModal() {
  const modal = document.getElementById('modal');
  modal.style.display = 'block';
  document.getElementById('confirm').focus(); // 첫 번째 대화형 요소로 포커스 이동
}
</script>
```

#### Skip Navigation

페이지 상단에 "본문으로 건너뛰기" 링크를 제공하여 키보드 사용자가 반복 내비게이션을 건너뛸 수 있게 한다.

```html
<a href="#main-content" class="skip-link">본문으로 건너뛰기</a>
<nav><!-- 내비게이션 --></nav>
<main id="main-content"><!-- 본문 --></main>

<style>
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  z-index: 100;
}
.skip-link:focus {
  top: 0;
}
</style>
```

#### Focus Trap

모달이 열려 있을 때 포커스가 모달 밖으로 나가지 않도록 가둔다.

```javascript
function trapFocus(modal) {
  const focusable = modal.querySelectorAll('button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])');
  const first = focusable[0];
  const last = focusable[focusable.length - 1];

  modal.addEventListener('keydown', (e) => {
    if (e.key !== 'Tab') return;
    if (e.shiftKey && document.activeElement === first) {
      e.preventDefault();
      last.focus();
    } else if (!e.shiftKey && document.activeElement === last) {
      e.preventDefault();
      first.focus();
    }
  });
}
```

---

### 2.5 axe DevTools

[axe DevTools](https://www.deque.com/axe/)는 자동 접근성 검사 도구로, WCAG 위반 사항을 탐지한다.

**사용 방법:**
1. Chrome 확장 프로그램 설치
2. DevTools → axe DevTools 탭 → "Scan ALL of my page" 클릭
3. 위반 사항 목록에서 영향도(Critical/Serious/Moderate/Minor)와 수정 방법 확인

**CI/CD 통합 (axe-core):**

```bash
npm install --save-dev @axe-core/cli
npx axe http://localhost:3000
```

> **한계**: 자동 검사는 WCAG 위반의 약 30~40%만 탐지 가능. 키보드 테스트, 스크린 리더 수동 테스트가 반드시 병행되어야 한다.

---

## 3. 예시

### 3.1 접근성 나쁜 폼 vs 좋은 폼

**❌ 나쁜 폼:**

```html
<div class="form">
  <span>이름</span>
  <input type="text" placeholder="이름 입력">

  <span>이메일</span>
  <input type="text" placeholder="이메일 입력">

  <div class="btn" onclick="submit()">제출</div>
</div>
```

문제점:
- `label`이 없어 스크린 리더가 입력 필드의 용도를 알 수 없음
- `placeholder`만으로는 접근 가능한 이름이 되지 않음 (일부 스크린 리더에서 무시)
- `<div>`를 버튼으로 사용 → 키보드로 Enter/Space 동작 안 함, 포커스 불가
- `<form>` 태그 없음 → Enter 키 제출 불가

**✅ 좋은 폼:**

```html
<form action="/submit" method="post">
  <fieldset>
    <legend>회원 가입</legend>

    <label for="name">이름</label>
    <input type="text" id="name" name="name" required autocomplete="name">

    <label for="email">이메일</label>
    <input type="email" id="email" name="email" required autocomplete="email"
           aria-describedby="email-hint">
    <span id="email-hint">예: user@example.com</span>

    <button type="submit">제출</button>
  </fieldset>
</form>
```

개선점:
- `label`과 `for`로 명시적 연결
- 시맨틱 `<form>`, `<fieldset>`, `<legend>` 사용
- `<button>` 사용으로 키보드 접근성 자동 확보
- `aria-describedby`로 추가 힌트 연결
- `autocomplete` 속성으로 자동 완성 지원

### 3.2 ARIA 적용 예제 — 아코디언

```html
<div class="accordion">
  <h3>
    <button aria-expanded="false" aria-controls="panel1" id="header1">
      자주 묻는 질문
    </button>
  </h3>
  <div id="panel1" role="region" aria-labelledby="header1" hidden>
    <p>답변 내용입니다.</p>
  </div>
</div>

<script>
document.getElementById('header1').addEventListener('click', function() {
  const expanded = this.getAttribute('aria-expanded') === 'true';
  this.setAttribute('aria-expanded', !expanded);
  document.getElementById('panel1').hidden = expanded;
});
</script>
```

스크린 리더 출력: "자주 묻는 질문, 접힘, 버튼" → 클릭 후 → "자주 묻는 질문, 펼침, 버튼"

### 3.3 aria-live를 활용한 동적 알림

```html
<div aria-live="polite" id="status"></div>
<button onclick="addToCart()">장바구니 추가</button>

<script>
function addToCart() {
  document.getElementById('status').textContent = '상품이 장바구니에 추가되었습니다.';
}
</script>
```

`aria-live="polite"`: 스크린 리더가 현재 읽고 있는 내용을 마친 후 변경 사항을 알린다.

---

## 4. 실무 활용

### React에서의 접근성

```jsx
// JSX에서 htmlFor 사용 (for는 예약어)
<label htmlFor="search">검색</label>
<input id="search" type="search" />

// 동적 에러 메시지
function FormField({ error }) {
  return (
    <>
      <input aria-invalid={!!error} aria-describedby={error ? 'error-msg' : undefined} />
      {error && <span id="error-msg" role="alert">{error}</span>}
    </>
  );
}

// 페이지 전환 시 포커스 관리 (SPA)
useEffect(() => {
  document.getElementById('main-heading')?.focus();
}, [location.pathname]);
```

### eslint-plugin-jsx-a11y

```bash
npm install --save-dev eslint-plugin-jsx-a11y
```

```json
// .eslintrc.json
{
  "plugins": ["jsx-a11y"],
  "extends": ["plugin:jsx-a11y/recommended"]
}
```

주요 검출 규칙:
- `img-redundant-alt`: alt에 "image", "사진" 등 중복 단어 사용 금지
- `no-noninteractive-element-interactions`: 비대화형 요소에 이벤트 핸들러 금지
- `anchor-is-valid`: `<a>` 태그에 유효한 href 필수
- `label-has-associated-control`: label과 입력 필드 연결 필수

---

## 5. 면접 질문 & 답변

### Q1. `aria-label`, `aria-labelledby`, `aria-describedby`의 차이는?

**A:**
- `aria-label`: 요소에 직접 접근 가능한 이름을 문자열로 지정한다. 화면에 보이는 텍스트가 없을 때 사용한다. (예: 아이콘 버튼)
- `aria-labelledby`: 다른 요소의 `id`를 참조하여 그 요소의 텍스트를 접근 가능한 이름으로 사용한다. 화면에 이미 보이는 텍스트를 재활용할 때 적합하다. `aria-label`보다 우선순위가 높다.
- `aria-describedby`: 접근 가능한 **설명**(description)을 연결한다. 이름(name)과 달리 부가 정보를 제공하며, 스크린 리더가 이름을 읽은 후 잠시 뒤에 설명을 읽는다.

```html
<!-- aria-label -->
<button aria-label="닫기">✕</button>

<!-- aria-labelledby -->
<h2 id="dialog-title">설정</h2>
<div role="dialog" aria-labelledby="dialog-title">...</div>

<!-- aria-describedby -->
<input aria-describedby="pw-help">
<span id="pw-help">8자 이상, 특수문자 포함</span>
```

### Q2. `tabindex="0"`과 `tabindex="-1"`의 차이와 사용 사례는?

**A:**
- `tabindex="0"`: 요소를 DOM 순서에 따른 자연스러운 탭 순서에 포함시킨다. 기본적으로 포커스를 받지 않는 요소(예: `<div>`, `<span>`)를 키보드로 접근 가능하게 만들 때 사용한다.
- `tabindex="-1"`: 탭 키로는 도달할 수 없지만, JavaScript의 `.focus()` 메서드로 프로그래밍적으로 포커스를 이동시킬 수 있다. 모달 열기, 에러 발생 시 특정 요소로 포커스 이동, SPA 라우트 전환 시 제목으로 포커스 이동 등에 사용한다.
- `tabindex="1+"`: 탭 순서를 강제로 변경하므로 사용하지 않는다. DOM 순서를 조정하는 것이 올바른 방법이다.

### Q3. SPA(Single Page Application)에서 접근성을 보장하기 위해 신경 써야 할 점은?

**A:**
1. **라우트 전환 알림**: 페이지가 실제로 새로고침되지 않으므로, 스크린 리더 사용자에게 페이지 변경을 알려야 한다. `aria-live` 영역에 새 페이지 제목을 삽입하거나, 새 페이지의 `<h1>`에 `tabindex="-1"`을 주고 `.focus()`로 포커스를 이동시킨다.
2. **포커스 관리**: 라우트 전환 후 포커스가 페이지 상단이나 주요 콘텐츠로 이동해야 한다. 그렇지 않으면 포커스가 이전 페이지의 사라진 요소에 남아 혼란을 준다.
3. **문서 제목 업데이트**: `document.title`을 각 라우트에 맞게 변경하여 스크린 리더 사용자가 현재 위치를 파악할 수 있게 한다.
4. **로딩 상태 알림**: 비동기 데이터 로딩 시 `aria-live="polite"` 영역으로 "로딩 중", "로딩 완료" 등의 상태를 알린다.

---

## 6. 핵심 질문 답변

### 접근성 트리(Accessibility Tree)란 무엇이고, DOM 트리와 어떻게 다른가?

**접근성 트리**는 브라우저가 DOM 트리와 CSS 정보를 기반으로 생성하는 **별도의 트리 구조**로, 운영체제의 접근성 API를 통해 스크린 리더 등 보조 기술에 전달된다.

#### DOM 트리와의 핵심 차이

| 비교 항목 | DOM 트리 | 접근성 트리 |
|-----------|----------|-------------|
| **목적** | 문서의 전체 구조 표현 | 보조 기술에 의미 있는 정보만 전달 |
| **포함 요소** | 모든 HTML 요소 | 시맨틱 의미가 있는 요소만 |
| **노드 속성** | 태그명, 속성, 스타일 등 | Role, Name, State, Value |
| **시각적 요소** | 장식용 요소 포함 | 장식용 요소 제외 (`aria-hidden`, `display:none`) |
| **소비자** | 렌더링 엔진, JavaScript | 스크린 리더, 음성 인식 등 보조 기술 |

#### 접근성 트리 구축 과정

1. 브라우저가 DOM 트리를 순회한다.
2. 각 요소의 **시맨틱 역할**을 결정한다 (HTML 태그의 암시적 역할 또는 `role` 속성).
3. **접근 가능한 이름**을 계산한다 (label, alt, aria-label, aria-labelledby 등의 우선순위에 따라).
4. 현재 **상태**를 수집한다 (checked, disabled, expanded 등).
5. `aria-hidden="true"`, `display: none`, `visibility: hidden`인 요소는 **제외**한다.
6. 시맨틱 의미가 없는 `<div>`, `<span>` 등은 기본적으로 **무시**되거나 자식 요소만 포함된다.

#### 구체적 예시

```html
<div class="wrapper">                    <!-- 접근성 트리: 무시됨 -->
  <nav aria-label="메인 메뉴">             <!-- navigation "메인 메뉴" -->
    <ul>                                  <!-- list -->
      <li><a href="/">홈</a></li>          <!-- listitem → link "홈" -->
    </ul>
  </nav>
  <main>                                  <!-- main -->
    <h1>환영합니다</h1>                     <!-- heading level 1 "환영합니다" -->
    <div aria-hidden="true">              <!-- 접근성 트리에서 완전히 제거 -->
      <img src="decoration.svg" alt="">
    </div>
    <button disabled>제출</button>         <!-- button "제출" (state: disabled) -->
  </main>
</div>
```

이처럼 접근성 트리는 DOM 트리의 **의미론적 부분집합**이며, 보조 기술이 효율적으로 콘텐츠를 탐색하고 전달할 수 있도록 최적화된 구조이다. 올바른 시맨틱 HTML 사용과 적절한 ARIA 속성 적용이 접근성 트리의 품질을 결정하며, 이것이 곧 웹 접근성의 핵심이다.

---

## 참고 자료

- [WCAG 2.1 가이드라인](https://www.w3.org/TR/WCAG21/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [MDN - Accessibility](https://developer.mozilla.org/ko/docs/Web/Accessibility)
- [The A11Y Project](https://www.a11yproject.com/)
