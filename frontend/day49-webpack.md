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
