# Day 49: 빌드 — Webpack 핵심 개념, 로더/플러그인, 번들링 원리

## 핵심 질문
> **Webpack의 로더와 플러그인의 차이는?**
>
> **로더**는 개별 파일(모듈)을 변환하는 역할을 한다. 번들링 전에 소스 파일을 JavaScript로 변환하는 파이프라인이다(예: TypeScript → JS, SCSS → CSS → JS). **플러그인**은 번들링 프로세스 전체에 개입하여 번들 최적화, 에셋 관리, 환경 변수 주입 등 광범위한 작업을 수행한다. 즉, 로더는 "파일 단위 변환", 플러그인은 "빌드 프로세스 단위 확장"이다.

---

## 1. Webpack 핵심 개념 5가지

Webpack은 모듈 번들러로, 모든 자원(JS, CSS, 이미지 등)을 모듈로 취급하고 하나 이상의 번들로 합친다.

```
Entry → [Loaders → 변환] → [Plugins → 최적화/처리] → Output
```

### 1-1. Entry (진입점)

의존성 그래프의 시작점이다. Webpack은 이 파일부터 재귀적으로 의존성을 추적한다.

```js
// webpack.config.js
module.exports = {
  entry: './src/index.js',
  // 다중 엔트리
  // entry: { app: './src/app.js', vendor: './src/vendor.js' }
};
```

### 1-2. Output (출력)

번들 파일의 이름과 경로를 지정한다.

```js
const path = require('path');

module.exports = {
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true, // 빌드 전 dist 폴더 정리
  },
};
```

- `[name]`: 엔트리 이름
- `[contenthash]`: 콘텐츠 기반 해시 (캐시 무효화용)

### 1-3. Loader (로더)

Webpack은 기본적으로 JS/JSON만 이해한다. 로더는 다른 파일 형식을 모듈로 변환한다.

```js
module.exports = {
  module: {
    rules: [
      { test: /\.tsx?$/, use: 'ts-loader', exclude: /node_modules/ },
      { test: /\.css$/, use: ['style-loader', 'css-loader'] }, // 우→좌 실행
      { test: /\.(png|svg)$/, type: 'asset/resource' },
    ],
  },
};
```

> **로더 실행 순서**: 배열의 **오른쪽에서 왼쪽**으로 실행된다. `css-loader`가 CSS를 JS 모듈로 변환하고, `style-loader`가 DOM에 `<style>` 태그로 삽입한다.

### 1-4. Plugin (플러그인)

빌드 프로세스의 특정 시점(훅)에 개입하여 번들 최적화, HTML 생성, 환경 변수 주입 등을 수행한다.

```js
const HtmlWebpackPlugin = require('html-webpack-plugin');
const { DefinePlugin } = require('webpack');

module.exports = {
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html' }),
    new DefinePlugin({ 'process.env.API_URL': JSON.stringify('https://api.example.com') }),
  ],
};
```

### 1-5. Mode (모드)

```js
module.exports = {
  mode: 'development', // 'production' | 'development' | 'none'
};
```

| 모드 | 동작 |
|------|------|
| `development` | 소스맵 활성화, 빠른 빌드, 디버깅 용이 |
| `production` | 트리 쉐이킹, 코드 압축(Terser), 최적화 활성화 |

---

## 2. 주요 로더 상세

### 2-1. babel-loader

최신 JS/JSX를 하위 호환 JS로 변환한다.

```js
{
  test: /\.jsx?$/,
  exclude: /node_modules/,
  use: {
    loader: 'babel-loader',
    options: {
      presets: ['@babel/preset-env', '@babel/preset-react'],
    },
  },
}
```

### 2-2. css-loader + style-loader / MiniCssExtractPlugin.loader

```js
// 개발: style-loader (DOM에 <style> 삽입)
{ test: /\.css$/, use: ['style-loader', 'css-loader'] }

// 프로덕션: 별도 CSS 파일 추출
{ test: /\.css$/, use: [MiniCssExtractPlugin.loader, 'css-loader'] }
```

### 2-3. ts-loader

TypeScript를 JavaScript로 컴파일한다. `tsconfig.json`을 참조한다.

```js
{ test: /\.tsx?$/, use: 'ts-loader', exclude: /node_modules/ }
```

---

## 3. 주요 플러그인 상세

| 플러그인 | 역할 |
|----------|------|
| `HtmlWebpackPlugin` | HTML 파일 생성, 번들 스크립트 자동 삽입 |
| `MiniCssExtractPlugin` | CSS를 별도 파일로 추출 |
| `DefinePlugin` | 컴파일 타임 전역 상수 정의 |
| `CopyWebpackPlugin` | 정적 파일을 dist로 복사 |
| `BundleAnalyzerPlugin` | 번들 크기 시각화 분석 |

```js
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

module.exports = {
  plugins: [
    new MiniCssExtractPlugin({ filename: 'css/[name].[contenthash].css' }),
  ],
};
```

---

## 4. 번들링 원리: 의존성 그래프와 청크

### 4-1. 의존성 그래프

```
index.js
├── App.js
│   ├── Header.js
│   ├── utils/format.js
│   └── styles/app.css
└── vendor.js
    └── lodash
```

Webpack은 entry부터 `import`/`require`를 재귀적으로 추적하여 **의존성 그래프**를 구성한다. 그래프의 모든 노드가 하나 이상의 **청크(chunk)**로 묶인다.

### 4-2. 청크 종류

- **Initial chunk**: 엔트리 포인트에서 직접 생성
- **Async chunk**: 동적 `import()`로 생성 (코드 스플리팅)
- **Vendor chunk**: `splitChunks`로 분리된 서드파티 코드

---

## 5. 코드 스플리팅

### 5-1. 동적 import (Day 13 모듈 시스템 연결)

Day 13에서 학습한 ES 모듈의 동적 `import()`가 Webpack 코드 스플리팅의 핵심이다.

```js
// 라우트 기반 코드 스플리팅
const Dashboard = React.lazy(() => import('./pages/Dashboard'));
```

### 5-2. splitChunks 설정

```js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: 'all', // 동기+비동기 모듈 모두 분리
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },
};
```

---

## 6. 소스맵

번들된 코드를 원본 소스에 매핑하여 디버깅을 가능하게 한다.

```js
module.exports = {
  // 개발: 빠른 리빌드, 원본 소스 표시
  devtool: 'eval-cheap-module-source-map',
  // 프로덕션: 별도 .map 파일 (에러 추적용)
  // devtool: 'source-map',
};
```

| 옵션 | 빌드 속도 | 품질 | 용도 |
|------|-----------|------|------|
| `eval` | 매우 빠름 | 낮음 | 개발 |
| `eval-cheap-module-source-map` | 빠름 | 중간 | 개발 (추천) |
| `source-map` | 느림 | 높음 | 프로덕션 |

---

## 7. devServer

```js
module.exports = {
  devServer: {
    port: 3000,
    hot: true,           // HMR 활성화
    open: true,          // 브라우저 자동 열기
    historyApiFallback: true, // SPA 라우팅 지원
    proxy: [{ context: ['/api'], target: 'http://localhost:8080' }],
  },
};
```

---

## 8. 전체 설정 예시

```js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');

const isProd = process.env.NODE_ENV === 'production';

module.exports = {
  mode: isProd ? 'production' : 'development',
  entry: './src/index.tsx',
  output: {
    filename: '[name].[contenthash].js',
    path: path.resolve(__dirname, 'dist'),
    clean: true,
  },
  devtool: isProd ? 'source-map' : 'eval-cheap-module-source-map',
  module: {
    rules: [
      { test: /\.tsx?$/, use: 'ts-loader', exclude: /node_modules/ },
      {
        test: /\.css$/,
        use: [isProd ? MiniCssExtractPlugin.loader : 'style-loader', 'css-loader'],
      },
    ],
  },
  resolve: { extensions: ['.tsx', '.ts', '.js'] },
  plugins: [
    new HtmlWebpackPlugin({ template: './src/index.html' }),
    isProd && new MiniCssExtractPlugin({ filename: 'css/[name].[contenthash].css' }),
  ].filter(Boolean),
  optimization: {
    splitChunks: { chunks: 'all' },
  },
};
```

---

## 핵심 요약

| 구분 | 로더 (Loader) | 플러그인 (Plugin) |
|------|---------------|-------------------|
| 동작 범위 | 개별 파일(모듈) | 빌드 프로세스 전체 |
| 역할 | 파일 변환 (TS→JS, CSS→JS) | 번들 최적화, 에셋 관리 |
| 설정 위치 | `module.rules` | `plugins` |
| 실행 시점 | 모듈 로딩 시 | 컴파일 라이프사이클 훅 |

> **Day 13 연결**: ES 모듈의 정적 `import`가 의존성 그래프 구성의 기반이며, 동적 `import()`가 코드 스플리팅을 가능하게 한다.

---

## 면접 질문 & 답변

### Q1. Webpack 설정에서 entry, output, loader, plugin 각각의 역할을 설명해주세요.

**Entry**는 의존성 그래프의 시작점으로, Webpack이 이 파일부터 재귀적으로 `import`/`require`를 추적하여 모든 의존성을 파악합니다. 다중 엔트리로 여러 번들을 생성할 수도 있습니다.

**Output**은 번들 파일의 이름과 출력 경로를 지정합니다. `[contenthash]`를 사용하면 콘텐츠 기반 해시가 파일명에 포함되어 브라우저 캐시 무효화에 활용됩니다.

**Loader**는 JS/JSON 외의 파일(TypeScript, CSS, 이미지 등)을 Webpack이 이해할 수 있는 모듈로 변환합니다. `module.rules`에 정의하며, 배열의 오른쪽에서 왼쪽으로 체이닝되어 실행됩니다.

**Plugin**은 번들링 프로세스의 특정 시점(훅)에 개입하여 HTML 생성, CSS 추출, 환경변수 주입, 번들 최적화 등 광범위한 작업을 수행합니다. 로더가 파일 단위 변환이라면, 플러그인은 빌드 프로세스 단위 확장입니다.

### Q2. Webpack의 코드 스플리팅은 어떻게 동작하나요?

Webpack의 코드 스플리팅은 세 가지 방식으로 동작합니다. 첫째, **동적 import()** — `import('./module')`을 만나면 Webpack이 자동으로 별도의 비동기 청크를 생성합니다. React.lazy와 함께 라우트 기반 스플리팅에 주로 사용됩니다. 둘째, **다중 엔트리** — 여러 entry를 설정하면 각각 별도의 번들이 생성됩니다. 셋째, **splitChunks** — `optimization.splitChunks` 설정으로 `node_modules`의 벤더 코드를 별도 청크로 분리하거나, 여러 엔트리에서 공유하는 모듈을 공통 청크로 추출합니다. `chunks: 'all'`을 설정하면 동기/비동기 모듈 모두에 대해 최적 분리를 수행합니다.

### Q3. 소스맵(Source Map)이란 무엇이고, 개발/프로덕션에서 어떻게 다르게 설정하나요?

소스맵은 번들된(압축/변환된) 코드를 **원본 소스 코드에 매핑**하는 파일로, 디버깅 시 원본 코드의 파일명과 줄 번호를 확인할 수 있게 합니다.

개발 환경에서는 `eval-cheap-module-source-map`을 사용합니다. 빌드와 리빌드가 빠르고 원본 소스를 충분히 확인할 수 있어 개발 생산성에 적합합니다.

프로덕션에서는 `source-map`을 사용하여 별도의 `.map` 파일을 생성합니다. 에러 추적 서비스(Sentry 등)에 업로드하여 프로덕션 에러를 원본 코드로 추적할 수 있습니다. `.map` 파일은 일반 사용자에게 노출되지 않도록 서버 설정으로 접근을 제한하거나, `hidden-source-map`을 사용합니다.

---

## 핵심 질문에 대한 답변

### 로더와 플러그인 차이

Webpack의 로더와 플러그인은 모두 빌드 과정을 확장하지만, 동작 범위와 역할이 근본적으로 다릅니다.

**로더(Loader)**는 **개별 파일(모듈) 단위의 변환기**입니다. Webpack은 기본적으로 JavaScript와 JSON만 이해하므로, TypeScript, CSS, 이미지 등 다른 형식의 파일을 JavaScript 모듈로 변환하는 역할을 합니다. `module.rules`에 정의하며, `test`로 대상 파일을 매칭하고 `use`로 적용할 로더를 지정합니다. 여러 로더를 체이닝할 수 있으며, 배열의 오른쪽에서 왼쪽으로 실행됩니다. 예를 들어 `['style-loader', 'css-loader']`는 `css-loader`가 CSS를 JS 모듈로 변환하고, `style-loader`가 DOM에 `<style>` 태그로 삽입합니다. 로더는 모듈이 로딩되는 시점에 실행됩니다.

**플러그인(Plugin)**은 **빌드 프로세스 전체에 개입하는 확장 메커니즘**입니다. Webpack의 컴파일 라이프사이클에는 다양한 훅(hook)이 있으며, 플러그인은 이 훅에 등록하여 번들 최적화, HTML 파일 생성, CSS 파일 추출, 환경변수 주입, 번들 크기 분석 등 광범위한 작업을 수행합니다. `plugins` 배열에 인스턴스를 추가하며, `new HtmlWebpackPlugin()`처럼 생성자로 옵션을 전달합니다.

요약하면, 로더는 "이 파일을 어떻게 변환할 것인가"(파일 → 모듈), 플러그인은 "빌드 과정에서 무엇을 추가로 할 것인가"(프로세스 확장)의 문제를 해결합니다. 로더 없이는 JS 외 파일을 처리할 수 없고, 플러그인 없이는 번들 최적화나 에셋 관리를 할 수 없습니다.