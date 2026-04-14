# Day 28: CSS 방법론 한계 → CSS Modules, Tailwind, CSS-in-JS 비교

## 핵심 질문
> **컴포넌트 기반 개발에서 CSS 방법론이 한계를 가지는 이유는?**

BEM, OOCSS 같은 전통적 CSS 방법론은 **전역 스코프** 환경에서 네이밍 규칙으로 충돌을 방지한다. 그러나 컴포넌트 기반 개발에서는 (1) 팀 규모가 커지면 **네이밍 규칙 준수가 어렵고**, (2) 컴포넌트가 삭제되어도 **사용하지 않는 CSS가 남으며**, (3) 스타일이 컴포넌트와 **물리적으로 분리**되어 있어 응집도가 낮다. 이를 해결하기 위해 CSS Modules, Tailwind, CSS-in-JS 같은 도구가 등장했다.

---

## 1. BEM/OOCSS의 한계

### 전역 스코프 문제

```css
/* 서로 다른 컴포넌트에서 같은 클래스명 사용 시 충돌 */
.title { color: red; }   /* Header 컴포넌트 */
.title { color: blue; }  /* Card 컴포넌트 — 덮어씀 */
```

### BEM으로 해결 시도

```css
.header__title { color: red; }
.card__title { color: blue; }
```

**BEM의 한계:**
- 클래스명이 길어짐: `.search-form__input--disabled`
- 규칙은 **컨벤션일 뿐** — 도구가 강제하지 않으므로 실수 가능
- 컴포넌트 삭제 시 관련 CSS를 수동으로 찾아 제거해야 함 (Dead CSS)
- CSS 파일과 컴포넌트 파일이 분리되어 **응집도 낮음**

---

## 2. CSS Modules

빌드 타임에 클래스명을 **자동으로 고유하게 변환**하여 로컬 스코프를 보장한다.

### 기본 사용법

```css
/* Button.module.css */
.button {
  padding: 8px 16px;
  border-radius: 4px;
}

.primary {
  background: #3b82f6;
  color: white;
}
```

```jsx
import styles from './Button.module.css';

function Button({ children }) {
  return (
    <button className={`${styles.button} ${styles.primary}`}>
      {children}
    </button>
  );
}
```

빌드 결과: `<button class="Button_button_x7ks Button_primary_a3d2">`

### composes (스타일 합성)

```css
/* Button.module.css */
.base {
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
}

.primary {
  composes: base;
  background: #3b82f6;
  color: white;
}

.danger {
  composes: base;
  background: #ef4444;
  color: white;
}
```

### 장단점

| 장점 | 단점 |
|------|------|
| 클래스명 충돌 원천 차단 | 동적 스타일링이 불편 |
| 기존 CSS 문법 그대로 사용 | 클래스명 조합 시 코드가 장황해질 수 있음 |
| 빌드 타임 처리 → 런타임 비용 없음 | TypeScript 타입 지원이 제한적 |

---

## 3. Tailwind CSS

**유틸리티 퍼스트(Utility-First)** 접근법. 미리 정의된 유틸리티 클래스를 조합하여 스타일링한다.

### 기본 사용법

```jsx
function Card({ title, description }) {
  return (
    <div className="rounded-lg bg-white p-6 shadow-md">
      <h2 className="mb-2 text-xl font-bold text-gray-900">{title}</h2>
      <p className="text-gray-600">{description}</p>
    </div>
  );
}
```

### 반응형 & 상태 변형

```jsx
<button className="bg-blue-500 px-4 py-2 text-white hover:bg-blue-600 md:px-6">
  버튼
</button>
```

- `hover:` — 호버 상태
- `md:` — 미디어 쿼리 (768px 이상)
- `dark:` — 다크 모드

### JIT (Just-In-Time) 모드

Tailwind v3부터 기본 활성화. **사용된 클래스만 CSS로 생성**하여 번들 크기를 최소화한다. 임의 값도 사용 가능:

```jsx
<div className="top-[117px] bg-[#1da1f2]">임의 값</div>
```

### 장단점

| 장점 | 단점 |
|------|------|
| CSS 파일을 별도로 관리할 필요 없음 | HTML/JSX의 className이 길어짐 |
| 디자인 시스템 일관성 (spacing, color 등) | 러닝 커브 (클래스명 암기) |
| JIT로 번들 크기 최소화 | 복잡한 애니메이션은 별도 CSS 필요 |
| 빌드 타임 처리 → 런타임 비용 없음 | 디자인 토큰 커스터마이징 시 설정 필요 |

---

## 4. CSS-in-JS

JavaScript 안에서 CSS를 작성한다. 대표 라이브러리: **styled-components**, **Emotion**.

### styled-components 예시

```jsx
import styled from 'styled-components';

const Button = styled.button`
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background: ${props => props.$primary ? '#3b82f6' : '#e5e7eb'};
  color: ${props => props.$primary ? 'white' : '#374151'};

  &:hover {
    opacity: 0.9;
  }
`;

function App() {
  return (
    <>
      <Button $primary>확인</Button>
      <Button>취소</Button>
    </>
  );
}
```

### Emotion 예시

```jsx
/** @jsxImportSource @emotion/react */
import { css } from '@emotion/react';

const buttonStyle = (primary) => css`
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background: ${primary ? '#3b82f6' : '#e5e7eb'};
  color: ${primary ? 'white' : '#374151'};
`;

function App() {
  return <button css={buttonStyle(true)}>확인</button>;
}
```

### 런타임 비용

CSS-in-JS는 **런타임에 스타일을 생성하고 `<style>` 태그에 주입**한다. 이로 인해:
- 컴포넌트 렌더링 시 스타일 직렬화 비용 발생
- 번들 크기 증가 (라이브러리 자체 크기)
- SSR 시 추가 설정 필요

> **최근 트렌드:** 런타임 비용 문제로 인해 **제로 런타임 CSS-in-JS** (Vanilla Extract, Panda CSS 등)가 부상하고 있다. 빌드 타임에 CSS를 추출하여 런타임 비용을 제거한다.

### 장단점

| 장점 | 단점 |
|------|------|
| JS 변수로 동적 스타일링 자유로움 | 런타임 성능 비용 |
| 컴포넌트와 스타일 완전 동일 위치 | 번들 크기 증가 |
| 자동 스코프 격리 | SSR 설정 복잡 |
| TypeScript 완벽 지원 | React Server Components와 호환 문제 |

---

## 5. 종합 비교표

| 기준 | CSS Modules | Tailwind CSS | CSS-in-JS |
|------|------------|-------------|-----------|
| 스코프 | 로컬 (빌드 타임) | 유틸리티 클래스 | 로컬 (런타임) |
| 동적 스타일 | 클래스 토글 | 클래스 조건부 조합 | JS 변수 직접 사용 |
| 런타임 비용 | 없음 | 없음 | 있음 |
| 번들 크기 | 작음 | 작음 (JIT) | 라이브러리 포함 |
| 러닝 커브 | 낮음 | 중간 | 중간 |
| TypeScript | 제한적 | 해당 없음 | 우수 |
| 컴포넌트 응집도 | 중간 (별도 파일) | 높음 (인라인) | 높음 (같은 파일) |

---

## 6. 선택 기준

```
성능 최우선 + 기존 CSS 경험 활용 → CSS Modules
디자인 시스템 일관성 + 빠른 프로토타이핑 → Tailwind CSS
동적 스타일이 많고 + 컴포넌트 응집도 중시 → CSS-in-JS
SSR/RSC 사용 + 런타임 비용 제거 → 제로 런타임 CSS-in-JS (Vanilla Extract 등)
```

---

## 7. 실습: React 컴포넌트에 각 방식 적용

동일한 카드 컴포넌트를 세 가지 방식으로 구현해보자.

### CSS Modules 버전

```css
/* Card.module.css */
.card {
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}
.title {
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 8px;
}
```

```jsx
import styles from './Card.module.css';

function Card({ title, children }) {
  return (
    <div className={styles.card}>
      <h2 className={styles.title}>{title}</h2>
      <p>{children}</p>
    </div>
  );
}
```

### Tailwind 버전

```jsx
function Card({ title, children }) {
  return (
    <div className="rounded-lg p-6 shadow-md">
      <h2 className="mb-2 text-xl font-bold">{title}</h2>
      <p>{children}</p>
    </div>
  );
}
```

### styled-components 버전

```jsx
import styled from 'styled-components';

const CardWrapper = styled.div`
  border-radius: 8px;
  padding: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
`;

const Title = styled.h2`
  font-size: 1.25rem;
  font-weight: bold;
  margin-bottom: 8px;
`;

function Card({ title, children }) {
  return (
    <CardWrapper>
      <Title>{title}</Title>
      <p>{children}</p>
    </CardWrapper>
  );
}
```

> 세 버전 모두 동일한 결과를 렌더링하지만, 스타일 관리 방식과 트레이드오프가 다르다. 프로젝트 특성에 맞게 선택하자.

---

## 체크리스트

- [ ] BEM/OOCSS가 컴포넌트 기반 개발에서 한계를 가지는 이유를 설명할 수 있는가?
- [ ] CSS Modules의 로컬 스코프 원리와 composes를 이해하는가?
- [ ] Tailwind의 유틸리티 퍼스트 접근법과 JIT 모드를 설명할 수 있는가?
- [ ] CSS-in-JS의 런타임 비용이 발생하는 원리를 아는가?
- [ ] 프로젝트 상황에 따라 적절한 CSS 도구를 선택할 수 있는가?
