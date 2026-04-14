# Day 50: 빌드 — Vite (ESBuild + Rollup), HMR 동작 원리

## 핵심 질문
> **Vite가 Webpack보다 개발 서버 시작이 빠른 이유는?**
>
> Webpack은 서버 시작 전에 **모든 모듈을 번들링**해야 한다. Vite는 번들링 없이 브라우저의 **네이티브 ESM**을 활용하여 요청된 모듈만 즉시 제공한다. 의존성(node_modules)은 **ESBuild**(Go 기반, 10~100배 빠름)로 사전 번들링하고, 소스 코드는 변환만 하여 그대로 제공한다. 따라서 프로젝트 크기와 무관하게 서버 시작이 거의 즉시 이루어진다.

---

## 1. Vite 아키텍처

### 1-1. 개발 모드: ESBuild + 네이티브 ESM

```
브라우저 요청 → Vite Dev Server → 네이티브 ESM으로 모듈 제공
                    │
                    ├── 의존성(node_modules) → ESBuild로 사전 번들링 (Pre-bundling)
                    └── 소스 코드 → 변환만 수행 (esbuild transform)
```

**핵심 원리:**

1. **네이티브 ESM 활용**: 브라우저가 `<script type="module">`로 직접 `import`를 처리한다. Vite는 요청이 올 때만 해당 모듈을 변환하여 제공한다.
2. **ESBuild 사전 번들링**: `node_modules`의 의존성을 ESBuild로 미리 하나의 ESM 모듈로 변환한다. (예: lodash-es의 수백 개 파일 → 단일 파일)
3. **온디맨드 변환**: 소스 코드는 번들링하지 않고, 요청 시 esbuild로 변환(TSX→JS 등)만 수행한다.

```
// 브라우저가 실제로 보내는 요청
GET /src/App.tsx        → Vite가 TSX→JS 변환 후 응답
GET /src/utils.ts       → 요청 시점에 변환
GET /node_modules/.vite/deps/react.js  → 사전 번들링된 파일
```

### 1-2. 프로덕션 모드: Rollup

```
소스 코드 → Rollup 번들링 → 최적화된 정적 파일
```

프로덕션에서는 네이티브 ESM의 네트워크 오버헤드(수백 개 HTTP 요청) 문제 때문에 **Rollup**으로 번들링한다.

- 트리 쉐이킹 (Rollup의 강점)
- 코드 스플리팅
- CSS 코드 스플리팅 (자동)
- 에셋 해싱

---

## 2. HMR (Hot Module Replacement) 동작 원리

### 2-1. Webpack HMR vs Vite HMR

```
[Webpack HMR]
파일 변경 → 변경된 모듈 포함 청크 재빌드 → 브라우저에 전송
→ 프로젝트가 커질수록 느려짐 (전체 모듈 그래프 재계산)

[Vite HMR]
파일 변경 → 해당 모듈만 변환 → ESM import 체인 따라 경계까지만 전파
→ 프로젝트 크기와 무관하게 일정한 속도
```

### 2-2. Vite HMR 상세 동작

```
1. 파일 변경 감지 (chokidar)
2. 모듈 그래프에서 변경된 모듈 식별
3. HMR 경계(boundary)까지 무효화 전파
4. WebSocket으로 브라우저에 업데이트 알림
5. 브라우저가 변경된 모듈만 재요청 (?t=timestamp)
6. 새 모듈로 교체, 상태 유지
```

```js
// Vite HMR API (프레임워크 플러그인이 내부적으로 사용)
if (import.meta.hot) {
  import.meta.hot.accept((newModule) => {
    // 새 모듈로 업데이트 처리
  });

  import.meta.hot.dispose(() => {
    // 클린업 (타이머, 이벤트 리스너 제거)
  });
}
```

### 2-3. 모듈 그래프와 부분 업데이트

```
index.html
└── main.tsx
    ├── App.tsx          ← 변경 발생!
    │   ├── Header.tsx   (영향 없음)
    │   └── Button.tsx   (영향 없음)
    └── utils.ts         (영향 없음)

→ App.tsx만 재변환하여 브라우저에 전송
→ React Fast Refresh가 컴포넌트 상태 유지하며 교체
```

---

## 3. Webpack vs Vite 비교표

| 항목 | Webpack | Vite |
|------|---------|------|
| 개발 서버 시작 | 느림 (전체 번들링) | 즉시 (번들링 없음) |
| HMR 속도 | 프로젝트 크기에 비례 | 일정 (모듈 단위) |
| 프로덕션 번들러 | Webpack 자체 | Rollup |
| 설정 복잡도 | 높음 | 낮음 (합리적 기본값) |
| 트리 쉐이킹 | 지원 (설정 필요) | Rollup 기반 (우수) |
| CSS 코드 스플리팅 | 플러그인 필요 | 자동 지원 |
| 레거시 브라우저 | babel-loader | `@vitejs/plugin-legacy` |
| 생태계 성숙도 | 매우 넓음 | 빠르게 성장 중 |
| 적합한 경우 | 복잡한 레거시 프로젝트 | 신규 프로젝트, 빠른 DX |

---

## 4. Vite 설정 (vite.config.ts)

### 4-1. 기본 설정

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': '/src' },
  },
  build: {
    outDir: 'dist',
    sourcemap: true,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
});
```

### 4-2. 플러그인

```ts
import react from '@vitejs/plugin-react';
import legacy from '@vitejs/plugin-legacy';
import svgr from 'vite-plugin-svgr';

export default defineConfig({
  plugins: [
    react(),                    // React Fast Refresh
    legacy({ targets: ['defaults'] }), // 레거시 브라우저 지원
    svgr(),                     // SVG를 React 컴포넌트로
  ],
});
```

### 4-3. 환경변수

```bash
# .env
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=My App
```

```ts
// 소스 코드에서 접근 (VITE_ 접두사 필수)
console.log(import.meta.env.VITE_API_URL);
console.log(import.meta.env.MODE); // 'development' | 'production'
```

```ts
// vite.config.ts에서 환경변수 사용
import { defineConfig, loadEnv } from 'vite';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd());
  return {
    define: { __APP_VERSION__: JSON.stringify('1.0.0') },
  };
});
```

### 4-4. 프록시 설정

```ts
export default defineConfig({
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

---

## 5. Webpack → Vite 마이그레이션 가이드

### 5-1. 단계별 절차

```
1. vite, @vitejs/plugin-react 설치
2. vite.config.ts 생성
3. index.html을 루트로 이동, <script type="module" src="/src/main.tsx"> 추가
4. 환경변수 REACT_APP_ → VITE_ 접두사 변경
5. process.env → import.meta.env 변경
6. require() → import 변환
7. webpack.config.js 삭제, 관련 의존성 제거
```

### 5-2. 주요 변환 포인트

```ts
// Before (Webpack)
const apiUrl = process.env.REACT_APP_API_URL;
const logo = require('./logo.png');

// After (Vite)
const apiUrl = import.meta.env.VITE_API_URL;
import logo from './logo.png';
```

```html
<!-- Before: public/index.html (Webpack) -->
<div id="root"></div>

<!-- After: index.html (프로젝트 루트, Vite) -->
<div id="root"></div>
<script type="module" src="/src/main.tsx"></script>
```

### 5-3. 흔한 마이그레이션 이슈

| 이슈 | 해결 |
|------|------|
| CommonJS 모듈 오류 | Vite 사전 번들링이 대부분 처리, 안 되면 `optimizeDeps.include`에 추가 |
| 글로벌 변수 (`process`) | `define: { 'process.env': {} }` 설정 |
| CSS Modules 파일명 | `.module.css` 확장자 사용 (Vite 자동 인식) |
| SVG import | `vite-plugin-svgr` 플러그인 사용 |

---

## 6. ESBuild가 빠른 이유

```
[기존 번들러 (JS 기반)]
파싱 → AST → 변환 → 코드 생성  (싱글 스레드, 인터프리터)

[ESBuild (Go 기반)]
파싱 → AST → 변환 → 코드 생성  (멀티 스레드, 네이티브 코드)
```

- **Go 언어**: 네이티브 바이너리로 컴파일, GC 오버헤드 최소
- **병렬 처리**: 멀티코어 활용한 병렬 파싱/변환
- **메모리 효율**: AST를 최소한으로 할당
- **결과**: Babel/Terser 대비 10~100배 빠른 변환 속도

---

## 핵심 요약

```
Vite 개발 = ESBuild(사전 번들링) + 네이티브 ESM(온디맨드) + 빠른 HMR
Vite 프로덕션 = Rollup(트리 쉐이킹 + 코드 스플리팅)

빠른 이유:
1. 번들링 없이 네이티브 ESM으로 모듈 제공
2. ESBuild로 의존성 사전 번들링 (Go 기반, 초고속)
3. HMR이 모듈 단위로 동작 (프로젝트 크기 무관)
```

> **Day 49 연결**: Webpack의 로더/플러그인 개념을 이해하면 Vite의 플러그인 시스템(Rollup 플러그인 호환)도 쉽게 이해할 수 있다. Vite는 Webpack의 복잡한 설정을 합리적 기본값으로 대체한 것이다.

---

## 면접 질문 & 답변

### Q1. ESBuild가 기존 JS 기반 번들러보다 빠른 이유는 무엇인가요?

ESBuild가 빠른 이유는 세 가지입니다. 첫째, **Go 언어로 작성**되어 네이티브 바이너리로 컴파일됩니다. JavaScript 기반 도구(Babel, Terser)는 인터프리터 위에서 실행되지만, ESBuild는 OS가 직접 실행하는 기계어 코드이므로 근본적으로 빠릅니다. 둘째, **멀티코어 병렬 처리**를 활용합니다. Go의 고루틴으로 파싱, 변환, 코드 생성을 여러 CPU 코어에서 동시에 수행합니다. 셋째, **메모리 효율**이 높습니다. AST를 최소한으로 할당하고 GC 오버헤드가 적어, Babel/Terser 대비 10~100배 빠른 변환 속도를 달성합니다.

### Q2. Vite의 HMR이 Webpack HMR보다 빠른 이유를 설명해주세요.

Webpack HMR은 파일이 변경되면 변경된 모듈을 포함하는 **청크 전체를 재빌드**합니다. 프로젝트가 커질수록 모듈 그래프 재계산과 번들링에 시간이 걸려 느려집니다.

Vite HMR은 네이티브 ESM을 활용하므로 번들링 과정이 없습니다. 파일이 변경되면 해당 모듈만 변환하고, ESM import 체인을 따라 **HMR 경계(boundary)까지만 무효화를 전파**합니다. 브라우저는 변경된 모듈만 `?t=timestamp` 쿼리로 재요청합니다. 따라서 프로젝트 크기와 무관하게 일정한 속도를 유지합니다. React 프로젝트에서는 Fast Refresh가 HMR 경계 역할을 하여 컴포넌트 상태를 유지하면서 교체합니다.

### Q3. Webpack에서 Vite로 마이그레이션할 때 주요 변경 사항은?

주요 변경 사항은 네 가지입니다. 첫째, `index.html`을 프로젝트 루트로 이동하고 `<script type="module" src="/src/main.tsx">`를 추가합니다. Vite는 index.html이 엔트리 포인트입니다. 둘째, 환경변수 접두사를 `REACT_APP_`에서 `VITE_`로 변경하고, `process.env`를 `import.meta.env`로 교체합니다. 셋째, `require()`를 ESM `import`로 변환합니다. Vite는 ESM 기반이므로 CommonJS를 직접 지원하지 않습니다(의존성은 사전 번들링이 처리). 넷째, webpack.config.js를 vite.config.ts로 대체하며, 대부분의 설정은 Vite의 합리적 기본값으로 불필요해집니다.

---

## 핵심 질문에 대한 답변

### Vite가 Webpack보다 빠른 이유

Vite가 Webpack보다 빠른 이유는 **개발 서버의 아키텍처가 근본적으로 다르기 때문**입니다.

**Webpack의 접근 방식**: Webpack은 개발 서버를 시작하기 전에 프로젝트의 **모든 모듈을 번들링**해야 합니다. 엔트리 포인트부터 의존성 그래프를 구성하고, 모든 파일을 로더로 변환한 뒤 하나 이상의 번들로 합칩니다. 프로젝트가 커질수록 이 과정이 길어져 서버 시작에 수십 초가 걸릴 수 있습니다. HMR도 변경된 모듈을 포함하는 청크를 재빌드해야 하므로 프로젝트 크기에 비례하여 느려집니다.

**Vite의 접근 방식**: Vite는 번들링 없이 브라우저의 **네이티브 ESM(ES Modules)**을 활용합니다. `<script type="module">`로 브라우저가 직접 `import`를 처리하며, Vite 서버는 요청이 올 때만 해당 모듈을 변환하여 응답합니다. 이를 통해 프로젝트 크기와 무관하게 서버가 거의 즉시 시작됩니다.

의존성(`node_modules`)은 **ESBuild로 사전 번들링(Pre-bundling)**합니다. ESBuild는 Go 기반으로 멀티코어 병렬 처리를 활용하여 Babel/Terser 대비 10~100배 빠릅니다. lodash-es처럼 수백 개의 파일로 구성된 패키지를 단일 ESM 모듈로 변환하여 브라우저의 HTTP 요청 수를 줄입니다. 이 결과는 캐시되어 의존성이 변경되지 않는 한 재실행되지 않습니다.

소스 코드는 번들링하지 않고 **온디맨드 변환**만 수행합니다. TSX → JS 변환 등을 esbuild로 처리하여 요청 시점에 즉시 응답합니다. HMR도 변경된 모듈만 변환하고 ESM import 체인을 따라 경계까지만 전파하므로, 프로젝트 크기와 무관하게 일정한 속도를 유지합니다.

프로덕션 빌드에서는 네이티브 ESM의 네트워크 오버헤드(수백 개 HTTP 요청) 문제 때문에 **Rollup**으로 번들링합니다. Rollup은 트리 쉐이킹이 우수하고 CSS 코드 스플리팅을 자동 지원합니다.