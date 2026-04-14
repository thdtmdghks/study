# Day 44: 성능 — 코드 스플리팅, 트리 쉐이킹, 동적 import, 리스트 가상화

## 핵심 질문
> **코드 스플리팅과 트리 쉐이킹의 차이는?**
>
> - **코드 스플리팅**: 하나의 번들을 여러 청크로 **분할**하여 필요한 시점에 로드 (로딩 시점 최적화)
> - **트리 쉐이킹**: 번들에서 **사용하지 않는 코드를 제거** (번들 크기 최적화)
>
> 코드 스플리팅은 "언제 로드할 것인가", 트리 쉐이킹은 "무엇을 포함할 것인가"의 문제다.

---

## 1. 코드 스플리팅 (Code Splitting)

### 1-1. React.lazy + Suspense

```tsx
import { lazy, Suspense } from 'react';

const HeavyChart = lazy(() => import('./HeavyChart'));

function Dashboard() {
  return (
    <Suspense fallback={<div>차트 로딩...</div>}>
      <HeavyChart />
    </Suspense>
  );
}
```

- `lazy()`는 동적 `import()`를 감싸서 컴포넌트가 렌더링될 때 로드
- `Suspense`는 로딩 중 폴백 UI를 표시

### 1-2. 라우트 기반 코드 스플리팅

가장 효과적인 분할 지점 — 페이지 단위로 청크를 나눈다.

```tsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./pages/Home'));
const Blog = lazy(() => import('./pages/Blog'));
const Admin = lazy(() => import('./pages/Admin'));

function App() {
  return (
    <Suspense fallback={<div>페이지 로딩...</div>}>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/blog" element={<Blog />} />
        <Route path="/admin" element={<Admin />} />
      </Routes>
    </Suspense>
  );
}
```

Next.js App Router는 **라우트 기반 코드 스플리팅이 자동 적용**된다.

### 1-3. 컴포넌트 기반 코드 스플리팅

특정 조건에서만 보이는 무거운 컴포넌트를 분리:

```tsx
const Modal = lazy(() => import('./HeavyModal'));

function Page() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <button onClick={() => setOpen(true)}>열기</button>
      {open && (
        <Suspense fallback={<div>로딩...</div>}>
          <Modal onClose={() => setOpen(false)} />
        </Suspense>
      )}
    </>
  );
}
```

---

## 2. 트리 쉐이킹 (Tree Shaking)

### 2-1. ESM 정적 분석

트리 쉐이킹은 **ES Modules의 정적 구조**를 분석하여 사용하지 않는 export를 제거한다.

```js
// utils.js
export function used() { return 'used'; }
export function unused() { return 'unused'; } // 번들에서 제거됨

// app.js
import { used } from './utils'; // unused는 import하지 않음 → 제거
```

**CommonJS는 트리 쉐이킹 불가:**

```js
// ❌ CJS — 동적 구조라 정적 분석 불가
const { used } = require('./utils'); // unused도 번들에 포함될 수 있음

// ✅ ESM — 정적 분석 가능
import { used } from './utils';
```

### 2-2. Side Effects

side effect가 있는 모듈은 트리 쉐이킹에서 제외된다.

```js
// side-effect.js — import만으로 전역 상태 변경
import './polyfill'; // 이 import는 제거하면 안 됨
```

### 2-3. package.json의 sideEffects 필드

```json
{
  "name": "my-library",
  "sideEffects": false
}
```

- `false`: 모든 파일이 side effect 없음 → 적극적 트리 쉐이킹
- 배열: side effect가 있는 파일만 명시

```json
{
  "sideEffects": ["*.css", "./src/polyfill.js"]
}
```

**라이브러리 import 방식의 영향:**

```js
// ❌ 전체 import — 트리 쉐이킹 실패 가능
import _ from 'lodash';
_.debounce(fn, 300);

// ✅ 개별 import — 필요한 함수만 번들에 포함
import debounce from 'lodash/debounce';
```

---

## 3. 동적 import()

### 3-1. 기본 사용

```js
// 조건부 로드
async function loadEditor() {
  const { Editor } = await import('./Editor');
  return Editor;
}

// 이벤트 기반 로드
button.addEventListener('click', async () => {
  const { openModal } = await import('./modal');
  openModal();
});
```

### 3-2. Next.js의 next/dynamic

```tsx
import dynamic from 'next/dynamic';

// SSR 비활성화 (브라우저 전용 라이브러리)
const Chart = dynamic(() => import('./Chart'), {
  ssr: false,
  loading: () => <p>차트 로딩...</p>,
});

export default function Page() {
  return <Chart />;
}
```

---

## 4. 리스트 가상화 (List Virtualization)

### 4-1. 원리

수천 개의 리스트 아이템 중 **뷰포트에 보이는 항목만 DOM에 렌더링**한다. 나머지는 스크롤 위치에 따라 동적으로 마운트/언마운트.

```
전체 리스트: [1] [2] [3] [4] [5] [6] [7] [8] [9] [10] ... [10000]
                      ↕ 뷰포트
실제 DOM:              [3] [4] [5] [6] [7]  ← 보이는 것만 렌더링
```

### 4-2. react-window

```bash
npm install react-window
```

```tsx
import { FixedSizeList } from 'react-window';

function VirtualList({ items }: { items: string[] }) {
  return (
    <FixedSizeList
      height={400}
      width="100%"
      itemCount={items.length}
      itemSize={50}
    >
      {({ index, style }) => (
        <div style={style}>{items[index]}</div>
      )}
    </FixedSizeList>
  );
}
```

가변 높이 아이템:

```tsx
import { VariableSizeList } from 'react-window';

<VariableSizeList
  height={400}
  itemCount={items.length}
  itemSize={index => items[index].height} // 각 아이템별 높이
  width="100%"
>
  {({ index, style }) => <div style={style}>{items[index].content}</div>}
</VariableSizeList>
```

### 4-3. react-virtuoso

더 많은 기능을 제공하는 대안 (자동 높이 측정, 그룹 헤더 등):

```bash
npm install react-virtuoso
```

```tsx
import { Virtuoso } from 'react-virtuoso';

function VirtualList({ items }: { items: string[] }) {
  return (
    <Virtuoso
      style={{ height: 400 }}
      totalCount={items.length}
      itemContent={index => <div>{items[index]}</div>}
    />
  );
}
```

### 4-4. 적용 기준

| 아이템 수 | 권장 |
|----------|------|
| < 100 | 가상화 불필요 |
| 100 ~ 1000 | 성능 측정 후 판단 |
| > 1000 | 가상화 적극 권장 |

가상화가 특히 필요한 경우:
- 각 아이템이 복잡한 DOM 구조를 가질 때
- 모바일 환경에서 메모리가 제한적일 때
- 스크롤 성능이 저하될 때

---

## 5. 번들 분석

### 5-1. webpack-bundle-analyzer

```bash
npm install --save-dev webpack-bundle-analyzer
```

```js
// webpack.config.js
const { BundleAnalyzerPlugin } = require('webpack-bundle-analyzer');

module.exports = {
  plugins: [new BundleAnalyzerPlugin()],
};
```

### 5-2. Next.js 번들 분석

```bash
npm install --save-dev @next/bundle-analyzer
```

```js
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});
module.exports = withBundleAnalyzer({});
```

```bash
ANALYZE=true npm run build
```

### 5-3. DevTools Network / Coverage

**Network 탭:**
- JS/CSS 파일 크기 확인 (전송 크기 vs 실제 크기)
- 워터폴 차트로 로딩 순서 분석
- 불필요한 요청 식별

**Coverage 탭:**
1. DevTools → `Ctrl+Shift+P` → "Show Coverage"
2. 페이지 새로고침
3. 각 파일의 **사용률** 확인 (빨간색 = 미사용 코드)

미사용 비율이 높은 파일 → 코드 스플리팅 또는 트리 쉐이킹 대상

---

## 6. 최적화 전략 요약

| 기법 | 목적 | 도구 |
|------|------|------|
| 코드 스플리팅 | 초기 로딩 크기 감소 | React.lazy, dynamic import |
| 트리 쉐이킹 | 미사용 코드 제거 | Webpack/Rollup + ESM |
| 동적 import | 조건부/지연 로딩 | import() |
| 리스트 가상화 | 대량 DOM 렌더링 최적화 | react-window, react-virtuoso |
| 번들 분석 | 병목 식별 | bundle-analyzer, Coverage |

---

## 7. 체크리스트

- [ ] React.lazy + Suspense로 코드 스플리팅을 구현할 수 있는가?
- [ ] 라우트 기반 vs 컴포넌트 기반 스플리팅의 차이를 아는가?
- [ ] 트리 쉐이킹이 ESM 정적 분석에 의존하는 이유를 설명할 수 있는가?
- [ ] sideEffects 필드의 역할을 이해하는가?
- [ ] 리스트 가상화의 원리와 적용 기준을 설명할 수 있는가?
- [ ] 번들 분석 도구와 DevTools Coverage를 사용할 수 있는가?

---

## 면접 질문 & 답변

### Q1. React.lazy와 Suspense를 사용한 코드 스플리팅의 동작 원리를 설명해주세요.

`React.lazy()`는 동적 `import()`를 감싸서 컴포넌트를 **지연 로드**합니다. 해당 컴포넌트가 실제로 렌더링될 때 비로소 네트워크 요청이 발생하여 별도의 JS 청크를 다운로드합니다. `Suspense`는 이 로딩 과정에서 폴백 UI를 표시하는 경계 역할을 합니다. 내부적으로 lazy 컴포넌트가 Promise를 throw하면 가장 가까운 Suspense가 이를 catch하여 폴백을 렌더링하고, Promise가 resolve되면 실제 컴포넌트로 교체합니다. 라우트 기반으로 적용하면 페이지 단위로 청크가 분리되어 초기 번들 크기를 크게 줄일 수 있습니다.

### Q2. package.json의 sideEffects 필드는 트리 쉐이킹에 어떤 영향을 주나요?

번들러는 기본적으로 모듈에 side effect(import만으로 전역 상태를 변경하는 코드)가 있을 수 있다고 가정하여, 사용하지 않는 export가 있어도 모듈 자체를 제거하지 못합니다. `"sideEffects": false`를 선언하면 번들러에게 "이 패키지의 모든 파일은 side effect가 없으니 사용하지 않는 export는 안전하게 제거해도 된다"고 알려줍니다. CSS 파일이나 폴리필처럼 import 자체가 의미 있는 파일은 `"sideEffects": ["*.css", "./src/polyfill.js"]`처럼 배열로 예외를 지정합니다. 이 설정이 없으면 트리 쉐이킹 효과가 크게 감소할 수 있습니다.

### Q3. 리스트 가상화(Virtualization)는 어떤 원리로 성능을 개선하나요?

리스트 가상화는 수천 개의 아이템 중 **뷰포트에 보이는 항목만 실제 DOM에 렌더링**합니다. 전체 리스트의 높이는 CSS로 유지하되, 스크롤 위치에 따라 보이는 범위의 아이템만 동적으로 마운트/언마운트합니다. 이를 통해 DOM 노드 수가 수천 개에서 수십 개로 줄어들어 초기 렌더링 시간, 메모리 사용량, 스크롤 성능이 크게 개선됩니다. `react-window`의 `FixedSizeList`는 고정 높이 아이템에, `VariableSizeList`는 가변 높이 아이템에 사용하며, 일반적으로 1,000개 이상의 아이템에서 적극 권장됩니다.

---

## 핵심 질문에 대한 답변

### 코드 스플리팅과 트리 쉐이킹 차이

코드 스플리팅과 트리 쉐이킹은 모두 번들 최적화 기법이지만, 해결하는 문제가 다릅니다.

**코드 스플리팅**은 "언제 로드할 것인가"의 문제를 해결합니다. 하나의 큰 번들을 여러 개의 작은 청크로 분할하여, 사용자가 실제로 필요로 하는 시점에 해당 청크만 로드합니다. 동적 `import()`가 핵심 메커니즘이며, 라우트 기반(페이지 단위 분할)과 컴포넌트 기반(모달, 차트 등 조건부 UI 분할)으로 적용합니다. 초기 로딩에 필요한 JS 크기를 줄여 FCP와 TTI를 개선합니다.

**트리 쉐이킹**은 "무엇을 포함할 것인가"의 문제를 해결합니다. ES Modules의 정적 구조(`import`/`export`)를 분석하여 실제로 사용하지 않는 코드를 번들에서 완전히 제거합니다. 이를 위해 ESM 문법이 필수이며(CommonJS는 동적 구조라 정적 분석 불가), `package.json`의 `sideEffects` 필드로 번들러에게 안전하게 제거 가능한 범위를 알려줘야 합니다. 라이브러리 import 시 `import _ from 'lodash'` 대신 `import debounce from 'lodash/debounce'`처럼 개별 import하는 것도 트리 쉐이킹 효과를 높이는 방법입니다.

요약하면, 코드 스플리팅은 **로딩 시점을 최적화**하고, 트리 쉐이킹은 **번들 크기 자체를 최적화**합니다. 두 기법은 상호 보완적이며 함께 적용할 때 최대 효과를 얻습니다.