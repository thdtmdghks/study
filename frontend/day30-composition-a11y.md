# Day 30: React 합성(Composition) 패턴, Headless UI, 접근성 패턴

## 핵심 질문
> 합성(Composition)이 상속(Inheritance)보다 React에서 선호되는 이유는?

---

## 개념 설명

### 1. 합성 패턴

React 공식 문서에서도 상속 대신 합성을 권장한다. 합성은 컴포넌트를 **조합**하여 복잡한 UI를 구성하는 방식이다.

#### (1) children 패턴

가장 기본적인 합성. 컴포넌트가 자식으로 무엇이 올지 미리 알 수 없을 때 사용한다.

```tsx
interface CardProps {
  children: React.ReactNode;
}

function Card({ children }: CardProps) {
  return <div className="card">{children}</div>;
}

// 사용
<Card>
  <h2>제목</h2>
  <p>내용</p>
</Card>
```

#### (2) Render Props 패턴

렌더링 로직을 함수로 전달하여 부모가 렌더링을 제어한다.

```tsx
interface MouseTrackerProps {
  render: (pos: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ render }: MouseTrackerProps) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}

<MouseTracker render={({ x, y }) => <p>위치: {x}, {y}</p>} />
```

#### (3) Compound Components 패턴

관련 컴포넌트들이 암묵적으로 상태를 공유한다. `<select>`와 `<option>`의 관계와 유사하다.

```tsx
interface TabsContextType {
  activeIndex: number;
  setActiveIndex: (i: number) => void;
}

const TabsContext = createContext<TabsContextType | null>(null);

function Tabs({ children, defaultIndex = 0 }: { children: React.ReactNode; defaultIndex?: number }) {
  const [activeIndex, setActiveIndex] = useState(defaultIndex);
  return (
    <TabsContext.Provider value={{ activeIndex, setActiveIndex }}>
      {children}
    </TabsContext.Provider>
  );
}

function TabList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
}

function Tab({ index, children }: { index: number; children: React.ReactNode }) {
  const { activeIndex, setActiveIndex } = useContext(TabsContext)!;
  return (
    <button role="tab" aria-selected={activeIndex === index} onClick={() => setActiveIndex(index)}>
      {children}
    </button>
  );
}

function TabPanel({ index, children }: { index: number; children: React.ReactNode }) {
  const { activeIndex } = useContext(TabsContext)!;
  return activeIndex === index ? <div role="tabpanel">{children}</div> : null;
}

// 사용 — 구조가 명확하고 유연하다
<Tabs defaultIndex={0}>
  <TabList>
    <Tab index={0}>탭 1</Tab>
    <Tab index={1}>탭 2</Tab>
  </TabList>
  <TabPanel index={0}>내용 1</TabPanel>
  <TabPanel index={1}>내용 2</TabPanel>
</Tabs>
```

#### (4) Slot 패턴

named props로 특정 영역에 컴포넌트를 배치한다.

```tsx
interface LayoutProps {
  header: React.ReactNode;
  sidebar: React.ReactNode;
  children: React.ReactNode;
}

function Layout({ header, sidebar, children }: LayoutProps) {
  return (
    <div className="layout">
      <header>{header}</header>
      <aside>{sidebar}</aside>
      <main>{children}</main>
    </div>
  );
}

<Layout
  header={<Nav />}
  sidebar={<Menu />}
>
  <Content />
</Layout>
```

### 2. Headless UI — 로직과 UI 분리

Headless 컴포넌트는 **동작(로직, 상태, 접근성)만 제공**하고 시각적 렌더링은 소비자에게 위임한다.

```tsx
// Headless Hook: 토글 로직만 제공
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(prev => !prev), []);
  return { on, toggle, setOn };
}

// 소비자가 UI를 자유롭게 결정
function DropdownMenu() {
  const { on, toggle } = useToggle();
  return (
    <div>
      <button onClick={toggle} aria-expanded={on}>메뉴</button>
      {on && <ul role="menu"><li>항목 1</li></ul>}
    </div>
  );
}
```

Headless UI 라이브러리(Radix UI, Headless UI 등)는 이 패턴을 체계적으로 제공한다. 장점:
- 디자인 시스템에 종속되지 않음
- 접근성이 내장됨
- 테스트가 용이함

### 3. 접근성(a11y) 패턴

#### aria-live: 동적 콘텐츠 알림

```tsx
function SearchResults({ count }: { count: number }) {
  return (
    <div aria-live="polite" aria-atomic="true">
      {count}개의 결과를 찾았습니다.
    </div>
  );
}
```

- `aria-live="polite"`: 현재 읽기 완료 후 알림
- `aria-live="assertive"`: 즉시 알림 (에러 등 긴급 상황)

#### Focus Management

```tsx
function Modal({ isOpen, onClose, children }: { isOpen: boolean; onClose: () => void; children: React.ReactNode }) {
  const closeRef = useRef<HTMLButtonElement>(null);

  useEffect(() => {
    if (isOpen) closeRef.current?.focus();
  }, [isOpen]);

  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true">
      <button ref={closeRef} onClick={onClose}>닫기</button>
      {children}
    </div>
  );
}
```

#### 키보드 처리 & Roving Tabindex

Roving tabindex는 그룹 내에서 하나의 요소만 `tabIndex={0}`이고 나머지는 `tabIndex={-1}`인 패턴이다. 방향키로 포커스를 이동한다.

```tsx
function ToolbarButtons({ items }: { items: string[] }) {
  const [focusIndex, setFocusIndex] = useState(0);
  const refs = useRef<(HTMLButtonElement | null)[]>([]);

  const handleKeyDown = (e: React.KeyboardEvent) => {
    let next = focusIndex;
    if (e.key === 'ArrowRight') next = (focusIndex + 1) % items.length;
    if (e.key === 'ArrowLeft') next = (focusIndex - 1 + items.length) % items.length;
    if (next !== focusIndex) {
      setFocusIndex(next);
      refs.current[next]?.focus();
    }
  };

  return (
    <div role="toolbar" onKeyDown={handleKeyDown}>
      {items.map((item, i) => (
        <button
          key={item}
          ref={el => { refs.current[i] = el; }}
          tabIndex={i === focusIndex ? 0 : -1}
        >
          {item}
        </button>
      ))}
    </div>
  );
}
```

---

## 예시

### 상속 vs 합성 비교

```tsx
// ❌ 상속 방식 — React에서 비권장
class Button extends React.Component { /* ... */ }
class IconButton extends Button { /* render 오버라이드 복잡 */ }
class LoadingButton extends Button { /* 또 오버라이드... */ }
class LoadingIconButton extends ??? { /* 다중 상속 불가! */ }

// ✅ 합성 방식
function Button({ children, ...props }: React.ButtonHTMLAttributes<HTMLButtonElement>) {
  return <button className="btn" {...props}>{children}</button>;
}

// 자유롭게 조합
<Button>
  <Icon name="save" />
  {isLoading ? <Spinner /> : '저장'}
</Button>
```

상속은 단일 축으로만 확장 가능하지만, 합성은 다차원 조합이 가능하다.

---

## 실무 활용

1. **디자인 시스템 구축**: Compound Components로 일관된 API 제공 (`<Select>`, `<Select.Option>`)
2. **Headless + Styled 분리**: 로직 훅과 스타일 컴포넌트를 분리하여 여러 프로젝트에서 재사용
3. **접근성 체크리스트**:
   - 모든 인터랙티브 요소에 키보드 접근 가능
   - 모달 열림 시 포커스 트랩, 닫힘 시 트리거로 포커스 복귀
   - 동적 콘텐츠 변경 시 `aria-live`로 스크린 리더에 알림
   - 색상 대비 4.5:1 이상 (WCAG AA)
4. **Day 52 실전 구현으로 연결**: 이 패턴들을 조합하여 접근성 완비된 컴포넌트 라이브러리 구축

---

## 면접 질문 & 답변

### Q1. Compound Components 패턴의 장단점은?

**A1.** 장점은 사용자에게 유연한 구조를 제공하면서도 내부 상태를 암묵적으로 공유할 수 있다는 것이다. `<Tabs>`, `<Accordion>` 같은 관련 컴포넌트 그룹에 적합하다. 단점은 Context 의존으로 인해 컴포넌트 간 결합도가 생기고, 부모-자식 관계가 강제된다. 또한 TypeScript에서 하위 컴포넌트의 타입 추론이 복잡해질 수 있다.

### Q2. Headless UI 패턴이 필요한 상황은?

**A2.** 디자인 시스템이 프로젝트마다 다르지만 동일한 인터랙션 로직(드롭다운, 모달, 콤보박스 등)이 필요할 때 적합하다. 로직과 접근성을 한 번 구현하고, 각 프로젝트에서 자체 디자인을 입힌다. 또한 기존 CSS 프레임워크(Tailwind 등)와 충돌 없이 사용할 수 있다. 반면 빠른 프로토타이핑에는 스타일이 포함된 컴포넌트 라이브러리(MUI 등)가 더 효율적이다.

### Q3. 웹 접근성에서 focus trap이란 무엇이고 왜 필요한가?

**A3.** Focus trap은 모달이나 다이얼로그가 열렸을 때 Tab 키로 포커스가 모달 밖으로 나가지 않도록 제한하는 기법이다. 모달의 마지막 포커스 가능 요소에서 Tab을 누르면 첫 번째 요소로, 첫 번째에서 Shift+Tab을 누르면 마지막 요소로 순환한다. 이것이 없으면 스크린 리더 사용자가 모달 뒤의 콘텐츠와 상호작용하게 되어 혼란을 겪는다. `aria-modal="true"`와 함께 사용하여 보조 기술에 모달 컨텍스트를 알린다.

---

## 핵심 질문 답변

> **합성(Composition)이 상속(Inheritance)보다 React에서 선호되는 이유는?**

React에서 합성이 선호되는 핵심 이유는 **유연성**과 **명시성**이다.

1. **다중 조합 가능**: 상속은 단일 계층 구조로만 확장되지만, 합성은 여러 기능을 자유롭게 조합할 수 있다. `IconButton + Loading + Tooltip`처럼 독립적 관심사를 교차 조합하는 것이 상속으로는 불가능하다.

2. **명시적 데이터 흐름**: 합성은 props를 통해 데이터가 명시적으로 전달된다. 상속은 `this`를 통한 암묵적 공유로 어떤 메서드/속성이 어디서 오는지 추적이 어렵다.

3. **React의 선언적 모델과 일치**: React 컴포넌트는 props → UI 매핑 함수다. 합성은 이 함수를 조합하는 자연스러운 방식이고, 상속은 명령형 OOP 패러다임으로 React의 선언적 모델과 충돌한다.

4. **실용적 이유**: React 팀은 수천 개의 컴포넌트를 작성하면서 상속이 필요한 경우를 발견하지 못했다고 공식 문서에서 밝혔다. children, render props, hooks로 모든 재사용 시나리오를 커버할 수 있다.
