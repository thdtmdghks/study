# Day 52: 설계 — 디자인 시스템, 디자인 토큰, 컴포넌트 라이브러리, 접근성 실전 구현

## 핵심 질문
> **디자인 토큰이 디자인 시스템에서 중요한 이유는?**
>
> 디자인 토큰은 색상, 타이포그래피, 간격 등 디자인 결정을 **플랫폼에 독립적인 변수**로 추상화한 것이다. 토큰이 중요한 이유는: (1) 디자인과 개발 간 **공통 언어** 역할을 하여 소통 비용을 줄이고, (2) 토큰 값만 변경하면 전체 시스템에 **일괄 반영**되어 일관성을 보장하며, (3) 다크 모드/테마 전환을 토큰 세트 교체만으로 구현할 수 있다.

---

## 1. 디자인 토큰

### 1-1. 토큰 계층 구조

```
Global Token (원시 값)
  → Alias Token (의미 부여)
    → Component Token (컴포넌트 전용)
```

```css
:root {
  /* Global Tokens — 원시 값 */
  --color-blue-500: #3b82f6;
  --color-blue-600: #2563eb;
  --color-gray-50: #f9fafb;
  --color-gray-900: #111827;
  --spacing-4: 1rem;
  --spacing-8: 2rem;
  --radius-md: 0.375rem;
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --font-size-sm: 0.875rem;
  --font-size-base: 1rem;

  /* Alias Tokens — 의미 기반 */
  --color-primary: var(--color-blue-500);
  --color-primary-hover: var(--color-blue-600);
  --color-bg: var(--color-gray-50);
  --color-text: var(--color-gray-900);

  /* Component Tokens */
  --btn-padding: var(--spacing-4);
  --btn-radius: var(--radius-md);
  --btn-font-size: var(--font-size-sm);
}
```

### 1-2. 다크 모드 — 토큰 세트 교체

```css
[data-theme='dark'] {
  --color-primary: #60a5fa;
  --color-primary-hover: #93bbfd;
  --color-bg: #111827;
  --color-text: #f9fafb;
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.3);
}
```

```tsx
function ThemeToggle() {
  const toggle = () => {
    const next = document.documentElement.dataset.theme === 'dark' ? 'light' : 'dark';
    document.documentElement.dataset.theme = next;
  };
  return <button onClick={toggle}>테마 전환</button>;
}
```

### 1-3. 타이포그래피 토큰

```css
:root {
  --font-family-sans: 'Pretendard', -apple-system, sans-serif;
  --font-weight-normal: 400;
  --font-weight-bold: 700;
  --line-height-tight: 1.25;
  --line-height-normal: 1.5;

  /* 타이포그래피 스케일 */
  --text-xs: 0.75rem;
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.25rem;
  --text-2xl: 1.5rem;
}
```

---

## 2. 컴포넌트 라이브러리

### 2-1. Button 컴포넌트

```tsx
type ButtonProps = {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
} & React.ButtonHTMLAttributes<HTMLButtonElement>;

function Button({ variant = 'primary', size = 'md', children, ...props }: ButtonProps) {
  return (
    <button className={`btn btn--${variant} btn--${size}`} {...props}>
      {children}
    </button>
  );
}
```

```css
.btn {
  font-family: var(--font-family-sans);
  font-weight: var(--font-weight-bold);
  border: none;
  border-radius: var(--btn-radius);
  cursor: pointer;
  transition: background-color 0.15s;
}
.btn--primary { background: var(--color-primary); color: white; }
.btn--primary:hover { background: var(--color-primary-hover); }
.btn--secondary { background: transparent; border: 1px solid var(--color-primary); color: var(--color-primary); }
.btn--ghost { background: transparent; color: var(--color-text); }
.btn--sm { padding: 0.25rem 0.75rem; font-size: var(--text-sm); }
.btn--md { padding: 0.5rem 1rem; font-size: var(--text-base); }
.btn--lg { padding: 0.75rem 1.5rem; font-size: var(--text-lg); }
```

### 2-2. Input 컴포넌트

```tsx
type InputProps = {
  label: string;
  error?: string;
} & React.InputHTMLAttributes<HTMLInputElement>;

function Input({ label, error, id, ...props }: InputProps) {
  const inputId = id || label.toLowerCase().replace(/\s+/g, '-');
  return (
    <div className="input-group">
      <label htmlFor={inputId}>{label}</label>
      <input
        id={inputId}
        aria-invalid={!!error}
        aria-describedby={error ? `${inputId}-error` : undefined}
        {...props}
      />
      {error && <p id={`${inputId}-error`} role="alert" className="input-error">{error}</p>}
    </div>
  );
}
```

### 2-3. Modal — Compound Component 패턴

Compound Component 패턴은 부모가 상태를 관리하고, 자식 컴포넌트들이 암묵적으로 상태를 공유하는 패턴이다.

```tsx
import { createContext, useContext, useState, useEffect, useRef } from 'react';

type ModalContextType = { isOpen: boolean; close: () => void };
const ModalContext = createContext<ModalContextType | null>(null);
const useModal = () => {
  const ctx = useContext(ModalContext);
  if (!ctx) throw new Error('Modal 컨텍스트 내부에서 사용해야 합니다');
  return ctx;
};

function Modal({ isOpen, onClose, children }: {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
}) {
  if (!isOpen) return null;
  return (
    <ModalContext.Provider value={{ isOpen, close: onClose }}>
      <div className="modal-overlay" onClick={onClose}>
        <div
          className="modal-content"
          role="dialog"
          aria-modal="true"
          onClick={(e) => e.stopPropagation()}
        >
          {children}
        </div>
      </div>
    </ModalContext.Provider>
  );
}

function ModalHeader({ children }: { children: React.ReactNode }) {
  const { close } = useModal();
  return (
    <header className="modal-header">
      {children}
      <button onClick={close} aria-label="닫기">&times;</button>
    </header>
  );
}

function ModalBody({ children }: { children: React.ReactNode }) {
  return <div className="modal-body">{children}</div>;
}

Modal.Header = ModalHeader;
Modal.Body = ModalBody;
```

```tsx
// 사용
function App() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Button onClick={() => setOpen(true)}>모달 열기</Button>
      <Modal isOpen={open} onClose={() => setOpen(false)}>
        <Modal.Header><h2>제목</h2></Modal.Header>
        <Modal.Body><p>내용</p></Modal.Body>
      </Modal>
    </>
  );
}
```

---

## 3. 접근성 실전 구현

> Day 2(a11y 기초) + Day 30(접근성 패턴)의 실전 적용

### 3-1. 포커스 트랩 (Focus Trap)

모달이 열렸을 때 포커스가 모달 밖으로 나가지 않도록 가둔다.

```tsx
function useFocusTrap(ref: React.RefObject<HTMLElement | null>, isActive: boolean) {
  useEffect(() => {
    if (!isActive || !ref.current) return;
    const el = ref.current;
    const focusable = el.querySelectorAll<HTMLElement>(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    const first = focusable[0];
    const last = focusable[focusable.length - 1];

    first?.focus();

    const handleKeyDown = (e: KeyboardEvent) => {
      if (e.key !== 'Tab') return;
      if (e.shiftKey && document.activeElement === first) {
        e.preventDefault();
        last?.focus();
      } else if (!e.shiftKey && document.activeElement === last) {
        e.preventDefault();
        first?.focus();
      }
    };

    el.addEventListener('keydown', handleKeyDown);
    return () => el.removeEventListener('keydown', handleKeyDown);
  }, [isActive, ref]);
}
```

```tsx
// Modal에 적용
function ModalContent({ children, onClose }: { children: React.ReactNode; onClose: () => void }) {
  const ref = useRef<HTMLDivElement>(null);
  useFocusTrap(ref, true);

  useEffect(() => {
    const handleEsc = (e: KeyboardEvent) => { if (e.key === 'Escape') onClose(); };
    document.addEventListener('keydown', handleEsc);
    return () => document.removeEventListener('keydown', handleEsc);
  }, [onClose]);

  return (
    <div ref={ref} role="dialog" aria-modal="true">
      {children}
    </div>
  );
}
```

### 3-2. 라이브 리전 (Live Region)

스크린 리더에게 동적 콘텐츠 변경을 알린다.

```tsx
function LiveAnnouncer() {
  const [message, setMessage] = useState('');

  return (
    <>
      {/* 시각적으로 숨기되 스크린 리더는 읽음 */}
      <div
        role="status"
        aria-live="polite"
        aria-atomic="true"
        className="sr-only"
      >
        {message}
      </div>
      <button onClick={() => setMessage('항목이 장바구니에 추가되었습니다')}>
        장바구니 추가
      </button>
    </>
  );
}
```

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}
```

| 속성 | 용도 |
|------|------|
| `aria-live="polite"` | 현재 작업 완료 후 알림 (일반 알림) |
| `aria-live="assertive"` | 즉시 알림 (에러, 긴급 메시지) |
| `aria-atomic="true"` | 변경 시 전체 영역을 다시 읽음 |

### 3-3. 키보드 내비게이션

```tsx
function TabList({ tabs }: { tabs: { id: string; label: string; content: React.ReactNode }[] }) {
  const [activeIndex, setActiveIndex] = useState(0);

  const handleKeyDown = (e: React.KeyboardEvent) => {
    let next = activeIndex;
    if (e.key === 'ArrowRight') next = (activeIndex + 1) % tabs.length;
    else if (e.key === 'ArrowLeft') next = (activeIndex - 1 + tabs.length) % tabs.length;
    else if (e.key === 'Home') next = 0;
    else if (e.key === 'End') next = tabs.length - 1;
    else return;
    e.preventDefault();
    setActiveIndex(next);
  };

  return (
    <div>
      <div role="tablist" onKeyDown={handleKeyDown}>
        {tabs.map((tab, i) => (
          <button
            key={tab.id}
            role="tab"
            id={`tab-${tab.id}`}
            aria-selected={i === activeIndex}
            aria-controls={`panel-${tab.id}`}
            tabIndex={i === activeIndex ? 0 : -1}
            onClick={() => setActiveIndex(i)}
            ref={(el) => { if (i === activeIndex) el?.focus(); }}
          >
            {tab.label}
          </button>
        ))}
      </div>
      {tabs.map((tab, i) => (
        <div
          key={tab.id}
          role="tabpanel"
          id={`panel-${tab.id}`}
          aria-labelledby={`tab-${tab.id}`}
          hidden={i !== activeIndex}
        >
          {tab.content}
        </div>
      ))}
    </div>
  );
}
```

**키보드 패턴 요약:**

| 키 | 동작 |
|----|------|
| `Tab` | 위젯 간 이동 |
| `Arrow` | 위젯 내부 항목 이동 |
| `Enter` / `Space` | 선택/활성화 |
| `Escape` | 닫기/취소 |
| `Home` / `End` | 처음/마지막 항목 |

---

## 4. Storybook 연동

### 4-1. 컴포넌트 스토리

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  argTypes: {
    variant: { control: 'select', options: ['primary', 'secondary', 'ghost'] },
    size: { control: 'select', options: ['sm', 'md', 'lg'] },
  },
};
export default meta;

type Story = StoryObj<typeof Button>;

export const Primary: Story = { args: { variant: 'primary', children: '버튼' } };
export const Secondary: Story = { args: { variant: 'secondary', children: '버튼' } };
export const AllSizes: Story = {
  render: () => (
    <div style={{ display: 'flex', gap: '1rem', alignItems: 'center' }}>
      <Button size="sm">Small</Button>
      <Button size="md">Medium</Button>
      <Button size="lg">Large</Button>
    </div>
  ),
};
```

### 4-2. 접근성 테스트 (a11y 애드온)

```ts
// .storybook/main.ts
export default {
  addons: ['@storybook/addon-a11y'],
};
```

Storybook의 a11y 애드온은 각 스토리에 대해 자동으로 axe-core 접근성 검사를 실행하여 위반 사항을 패널에 표시한다.

### 4-3. 디자인 토큰 문서화

```tsx
// DesignTokens.stories.tsx
const colors = [
  { name: '--color-primary', value: '#3b82f6' },
  { name: '--color-primary-hover', value: '#2563eb' },
];

export const ColorTokens = {
  render: () => (
    <div style={{ display: 'grid', gridTemplateColumns: 'repeat(4, 1fr)', gap: '1rem' }}>
      {colors.map(({ name, value }) => (
        <div key={name}>
          <div style={{ width: 64, height: 64, background: value, borderRadius: 8 }} />
          <code>{name}</code>
        </div>
      ))}
    </div>
  ),
};
```

---

## 핵심 요약

```
디자인 토큰:
  Global(원시 값) → Alias(의미) → Component(전용)
  CSS 변수 기반 → 다크 모드는 토큰 세트 교체

컴포넌트 라이브러리:
  variant/size props로 변형 관리
  Compound Component 패턴으로 유연한 합성 (Modal)

접근성 실전 (Day 2 + Day 30 적용):
  포커스 트랩 → 모달에서 포커스 가두기
  라이브 리전 → 동적 변경 스크린 리더 알림
  키보드 내비게이션 → Arrow/Tab/Escape 패턴

Storybook:
  컴포넌트 문서화 + a11y 자동 검사 + 디자인 토큰 시각화
```

---

## 면접 질문 & 답변

### Q1. 디자인 토큰의 계층 구조(Global → Alias → Component)를 나누는 이유는?

Global 토큰은 `blue-500` 같은 원시 값으로 변경 가능성이 낮다. Alias 토큰은 `color-primary`처럼 의미를 부여하여 다크 모드 전환 시 Alias 세트만 교체하면 전체 테마가 바뀐다. Component 토큰은 `btn-padding`처럼 특정 컴포넌트 전용 값을 정의하여 컴포넌트 수준의 미세 조정이 가능하다. 이 계층 구조 덕분에 변경 영향 범위를 정확히 제어할 수 있고, 디자이너와 개발자가 같은 토큰 이름으로 소통할 수 있다.

### Q2. 컴포넌트 라이브러리에서 API를 설계할 때 가장 중요한 원칙은?

첫째, **일관성** — `variant`, `size` 같은 prop 네이밍을 모든 컴포넌트에서 통일한다. 둘째, **합성 가능성** — Compound Component 패턴이나 `children`을 활용하여 사용자가 내부 구조를 유연하게 조합할 수 있게 한다. 셋째, **HTML 네이티브 확장** — `React.ButtonHTMLAttributes`를 extends하여 `onClick`, `disabled` 등 네이티브 속성을 그대로 전달할 수 있게 한다. 이렇게 하면 학습 비용이 낮고 예측 가능한 API가 된다.

### Q3. 디자인 시스템에서 접근성(a11y)을 보장하기 위해 컴포넌트 수준에서 어떤 조치를 하는가?

모달에는 `role="dialog"`, `aria-modal="true"`를 설정하고 포커스 트랩을 구현하여 Tab 키가 모달 밖으로 나가지 않게 한다. 폼 입력에는 `label`과 `htmlFor`를 연결하고, 에러 메시지는 `aria-describedby`와 `role="alert"`로 스크린 리더에 전달한다. 동적 콘텐츠 변경은 `aria-live="polite"` 라이브 리전으로 알린다. Storybook의 a11y 애드온으로 axe-core 검사를 자동화하여 개발 중 위반 사항을 즉시 확인한다.

---

## 핵심 질문에 대한 답변

> **디자인 토큰이 디자인 시스템에서 중요한 이유**

디자인 토큰은 색상, 타이포그래피, 간격, 그림자 등 디자인 결정을 플랫폼에 독립적인 변수로 추상화한 것이다. 중요한 이유는 크게 세 가지다.

첫째, **디자인-개발 간 공통 언어** 역할을 한다. 디자이너가 Figma에서 `color-primary`라고 정의하면 개발자도 `var(--color-primary)`로 동일한 이름을 사용한다. 이로써 "이 파란색 좀 더 진하게"가 아니라 "color-primary를 blue-600으로 변경"이라는 정확한 소통이 가능해진다.

둘째, **일괄 변경과 일관성 보장**이다. 토큰 값 하나를 수정하면 해당 토큰을 참조하는 모든 컴포넌트에 자동 반영된다. 예를 들어 브랜드 색상을 변경할 때 수백 개 컴포넌트를 개별 수정할 필요 없이 Global 토큰 한 줄만 바꾸면 된다.

셋째, **테마 전환이 토큰 세트 교체만으로 가능**하다. 다크 모드는 `[data-theme='dark']` 선택자에서 Alias 토큰 값만 재정의하면 구현된다. 이 구조는 고대비 모드, 브랜드별 테마 등 다양한 테마 요구사항에도 동일하게 적용된다.

결국 디자인 토큰은 디자인 시스템의 **단일 진실 공급원(Single Source of Truth)**으로서, 규모가 커질수록 일관성 유지 비용을 획기적으로 줄여주는 핵심 인프라다.