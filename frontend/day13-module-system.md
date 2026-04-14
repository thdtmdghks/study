# Day 13: JS 모듈 시스템 (ESM vs CJS), 번들링 개념 미리보기

## 핵심 질문

> ESM과 CJS의 근본적 차이는? (정적 vs 동적, 트리 쉐이킹 가능 여부)

---

## 개념 설명

### 1. CommonJS (CJS)

Node.js가 채택한 모듈 시스템으로, `require`와 `module.exports`를 사용한다.

- **동적 로딩**: `require()`는 런타임에 실행되는 함수이므로 조건문 안에서도 사용 가능
- **동기 로딩**: 모듈을 불러올 때 파일을 읽고 실행이 완료될 때까지 블로킹
- **값의 복사**: 내보낸 값은 복사본이므로 원본 변경이 반영되지 않음

```javascript
// 내보내기
module.exports = { add, subtract };

// 가져오기 - 동적이므로 조건부 가능
if (needMath) {
  const math = require('./math');
}
```

### 2. ECMAScript Modules (ESM)

ES2015에서 표준화된 모듈 시스템으로, `import`와 `export`를 사용한다.

- **정적 구조**: `import`/`export`는 파일 최상위에서만 사용 가능하며 컴파일 타임에 분석됨
- **비동기 로딩**: 브라우저 환경에서 비동기적으로 모듈을 로드
- **값의 참조(바인딩)**: 내보낸 값은 라이브 바인딩이므로 원본 변경이 반영됨

```javascript
// named export
export const add = (a, b) => a + b;

// default export
export default function subtract(a, b) { return a - b; }

// 가져오기
import subtract, { add } from './math.js';
```

### 3. ESM vs CJS 비교표

| 구분 | CJS | ESM |
|------|-----|-----|
| 문법 | `require` / `module.exports` | `import` / `export` |
| 로딩 시점 | 런타임 (동적) | 파싱 타임 (정적) |
| 로딩 방식 | 동기 | 비동기 |
| 값 전달 | 복사 | 라이브 바인딩 (참조) |
| 트리 쉐이킹 | ❌ 불가능 (동적 구조) | ✅ 가능 (정적 분석) |
| 조건부 로딩 | ✅ 가능 | ❌ 불가 (`import()` 동적 임포트는 별도) |
| 파일 확장자 | `.js` (기본) | `.mjs` 또는 `type: "module"` |
| `this` 스코프 | `module.exports` | `undefined` |

### 4. 트리 쉐이킹과 정적 분석

트리 쉐이킹은 사용하지 않는 코드를 번들에서 제거하는 최적화 기법이다.

```javascript
// utils.js (ESM)
export const used = () => 'used';
export const unused = () => 'unused';

// main.js - unused는 번들에서 제거됨
import { used } from './utils.js';
```

CJS는 `require()`가 런타임에 실행되므로 빌드 도구가 어떤 코드가 사용되는지 정적으로 판단할 수 없어 트리 쉐이킹이 불가능하다.

### 5. package.json의 `type` 필드

```json
{
  "type": "module"
}
```

- `"module"`: `.js` 파일을 ESM으로 해석
- `"commonjs"` (기본값): `.js` 파일을 CJS로 해석
- 개별 파일 오버라이드: `.mjs`(ESM), `.cjs`(CJS)

### 6. 번들링이 필요한 이유 미리보기 (→ Day 49 연결)

브라우저에서 수백 개의 모듈을 개별 HTTP 요청으로 로드하면 성능이 저하된다. 번들러(Webpack, Vite 등)는:

- 여러 모듈을 하나(또는 소수)의 파일로 합침
- 트리 쉐이킹으로 불필요한 코드 제거
- 코드 스플리팅으로 필요한 시점에 로드
- 트랜스파일링(TS → JS, JSX → JS)을 함께 처리

---

## 예시

### CJS에서 동적 로딩

```javascript
// 런타임 조건에 따라 다른 모듈 로드
const db = process.env.DB === 'mongo'
  ? require('./mongo')
  : require('./postgres');
```

### ESM 동적 임포트 (import())

```javascript
// ESM에서도 동적 로딩이 필요할 때 import() 사용
const loadChart = async () => {
  const { Chart } = await import('./chart.js');
  return new Chart();
};
```

### 라이브 바인딩 vs 값 복사

```javascript
// counter.mjs (ESM - 라이브 바인딩)
export let count = 0;
export const increment = () => { count++; };

// main.mjs
import { count, increment } from './counter.mjs';
console.log(count); // 0
increment();
console.log(count); // 1 ← 원본 변경이 반영됨
```

```javascript
// counter.cjs (CJS - 값 복사)
let count = 0;
module.exports = { count, increment: () => { count++; } };

// main.cjs
const { count, increment } = require('./counter.cjs');
console.log(count); // 0
increment();
console.log(count); // 0 ← 복사본이므로 변경 안 됨
```

---

## 실무 활용

- **라이브러리 배포**: `package.json`의 `exports` 필드로 CJS/ESM 듀얼 패키지 지원
  ```json
  {
    "exports": {
      ".": {
        "import": "./dist/index.mjs",
        "require": "./dist/index.cjs"
      }
    }
  }
  ```
- **프론트엔드 프로젝트**: ESM 기반으로 작성하여 트리 쉐이킹 최적화 확보
- **Node.js 서버**: 점진적으로 CJS → ESM 마이그레이션 진행 (Node 12+)
- **동적 임포트**: 라우트 기반 코드 스플리팅에 `import()` 활용

---

## 면접 질문 & 답변

### Q1. CJS의 require와 ESM의 import의 가장 큰 차이점은 무엇인가요?

`require`는 런타임에 실행되는 함수로 동적이고 동기적입니다. 조건문 안에서도 사용할 수 있지만, 빌드 도구가 정적 분석을 할 수 없어 트리 쉐이킹이 불가능합니다. 반면 `import`는 파일 최상위에서만 선언 가능한 정적 구문으로, 컴파일 타임에 의존성 그래프를 분석할 수 있어 트리 쉐이킹이 가능합니다. 또한 CJS는 값을 복사하지만 ESM은 라이브 바인딩으로 원본 참조를 유지합니다.

### Q2. 트리 쉐이킹이 ESM에서만 가능한 이유는 무엇인가요?

트리 쉐이킹은 빌드 타임에 사용되지 않는 export를 제거하는 기법입니다. ESM의 `import`/`export`는 정적 구문이므로 코드를 실행하지 않고도 어떤 모듈의 어떤 값이 사용되는지 분석할 수 있습니다. CJS의 `require()`는 런타임 함수이고 `module.exports`에 동적으로 값을 할당할 수 있어, 실행 전에는 어떤 값이 내보내지는지 확정할 수 없기 때문에 트리 쉐이킹이 불가능합니다.

### Q3. ESM에서 동적으로 모듈을 로드하려면 어떻게 하나요?

`import()` 함수를 사용합니다. 이는 Promise를 반환하는 비동기 함수로, 런타임에 조건부로 모듈을 로드할 수 있습니다. React에서는 `React.lazy(() => import('./Component'))`와 같이 코드 스플리팅에 활용됩니다. 정적 `import` 선언과 달리 파일 어디서든 사용 가능하며, 번들러는 이를 별도 청크로 분리합니다.

---

## 핵심 질문 답변

> **ESM과 CJS의 근본적 차이는?**

ESM은 **정적 모듈 시스템**으로 `import`/`export` 선언이 파싱 타임에 분석된다. 이 덕분에 빌드 도구가 의존성 그래프를 코드 실행 없이 파악할 수 있고, **트리 쉐이킹이 가능**하다. 값은 라이브 바인딩으로 전달되어 원본 변경이 반영된다.

CJS는 **동적 모듈 시스템**으로 `require()`가 런타임에 실행되는 함수이다. 조건부 로딩이 가능하지만, 정적 분석이 불가능하여 **트리 쉐이킹을 할 수 없다**. 값은 복사본으로 전달된다.

현대 프론트엔드에서는 ESM을 기본으로 사용하여 번들 최적화를 극대화하고, 필요시 `import()`로 동적 로딩을 처리한다.
