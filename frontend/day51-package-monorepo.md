# Day 51: 도구 — 패키지 관리(npm/pnpm), 모노레포(Turborepo), ESLint, Prettier

## 핵심 질문
> **pnpm이 npm보다 디스크 효율적인 이유는?**
>
> npm은 각 프로젝트의 `node_modules`에 패키지를 **복사**하여 설치한다. 같은 패키지가 10개 프로젝트에 있으면 10번 복사된다. pnpm은 **콘텐츠 어드레서블 스토리지(Content-Addressable Store)**에 패키지를 한 번만 저장하고, 각 프로젝트의 `node_modules`에는 **하드 링크**로 연결한다. 동일 패키지는 디스크에 물리적으로 한 번만 존재하므로 디스크 사용량이 크게 줄어든다.

---

## 1. npm vs pnpm

### 1-1. npm의 플랫(Flat) 구조

```
node_modules/
├── react/           ← 직접 의존성
├── lodash/          ← A의 의존성이지만 최상위로 호이스팅됨
├── package-A/
└── package-B/
```

**문제: 팬텀 의존성 (Phantom Dependency)**

```json
// package.json에 lodash를 선언하지 않았지만...
{ "dependencies": { "package-A": "^1.0.0" } }
```

```js
// package-A가 lodash에 의존하므로 호이스팅되어 사용 가능 (위험!)
import _ from 'lodash'; // 동작하지만 package.json에 없음
// package-A가 lodash 의존성을 제거하면 갑자기 깨짐
```

### 1-2. pnpm의 콘텐츠 어드레서블 스토리지

```
~/.pnpm-store/              ← 글로벌 스토어 (패키지 한 번만 저장)
  v3/
    files/
      ab/cdef1234...        ← 파일 해시 기반 저장

프로젝트/node_modules/
├── .pnpm/                  ← 실제 패키지 (하드 링크)
│   ├── react@18.2.0/
│   │   └── node_modules/
│   │       └── react/      ← 글로벌 스토어로 하드 링크
│   └── package-A@1.0.0/
│       └── node_modules/
│           ├── package-A/  ← 하드 링크
│           └── lodash/     ← 심볼릭 링크 → .pnpm/lodash@4.17.21
├── react/                  ← 심볼릭 링크 → .pnpm/react@18.2.0
└── package-A/              ← 심볼릭 링크 → .pnpm/package-A@1.0.0
```

```js
// pnpm에서는 팬텀 의존성 불가능
import _ from 'lodash'; // ❌ 에러! package.json에 선언 안 됨
```

### 1-3. 비교표

| 항목 | npm | pnpm |
|------|-----|------|
| 저장 방식 | 프로젝트별 복사 | 글로벌 스토어 + 하드 링크 |
| node_modules 구조 | 플랫 (호이스팅) | 중첩 (심볼릭 링크) |
| 팬텀 의존성 | 허용 (위험) | 차단 (엄격) |
| 디스크 사용량 | 많음 | 적음 |
| 설치 속도 | 보통 | 빠름 (캐시 활용) |
| 모노레포 지원 | workspaces | workspaces (더 효율적) |

---

## 2. 모노레포 (Monorepo) — 개념 수준

### 2-1. 모노레포란?

```
monorepo/
├── apps/
│   ├── web/          ← 프론트엔드 앱
│   └── admin/        ← 어드민 앱
├── packages/
│   ├── ui/           ← 공유 UI 컴포넌트
│   ├── utils/        ← 공유 유틸리티
│   └── config/       ← 공유 설정 (ESLint, TS 등)
├── package.json
├── pnpm-workspace.yaml
└── turbo.json
```

여러 프로젝트(패키지)를 **하나의 저장소**에서 관리하는 전략이다.

**장점:**
- 코드 공유 용이 (공통 컴포넌트, 유틸리티)
- 일관된 도구/설정 관리
- 원자적 변경 (여러 패키지를 한 커밋으로)

**단점:**
- 저장소 크기 증가
- 빌드/CI 복잡도 증가
- 도구 설정 학습 비용

### 2-2. Turborepo 기본

Turborepo는 모노레포의 빌드 시스템으로, **캐싱**과 **병렬 실행**으로 빌드 속도를 극대화한다.

```yaml
# pnpm-workspace.yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

```json
// turbo.json
{
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {},
    "test": {
      "dependsOn": ["build"]
    }
  }
}
```

### 2-3. 캐싱

```bash
$ turbo build
# 첫 실행: 모든 패키지 빌드
# packages/ui: cache miss → 빌드 실행 (3.2s)
# apps/web:    cache miss → 빌드 실행 (8.1s)

$ turbo build
# 두 번째 실행: 변경 없으면 캐시 사용
# packages/ui: cache hit → 즉시 완료
# apps/web:    cache hit → 즉시 완료
```

- **로컬 캐시**: `.turbo/` 디렉토리에 빌드 결과 저장
- **리모트 캐시**: 팀원 간 캐시 공유 (Vercel Remote Cache)

### 2-4. 태스크 파이프라인

```
"build": { "dependsOn": ["^build"] }
```

`^` 접두사는 **의존하는 패키지의 build가 먼저 완료**되어야 함을 의미한다.

```
packages/utils (build) → packages/ui (build) → apps/web (build)
                                              → apps/admin (build)  ← 병렬 실행
```

---

## 3. ESLint

### 3-1. Flat Config (ESLint v9+)

```js
// eslint.config.js
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactPlugin from 'eslint-plugin-react';

export default [
  js.configs.recommended,
  ...tseslint.configs.recommended,
  {
    files: ['**/*.{ts,tsx}'],
    plugins: { react: reactPlugin },
    rules: {
      'no-unused-vars': 'off',
      '@typescript-eslint/no-unused-vars': 'error',
      'react/jsx-no-target-blank': 'error',
    },
    settings: { react: { version: 'detect' } },
  },
  { ignores: ['dist/', 'node_modules/'] },
];
```

### 3-2. 주요 플러그인

| 플러그인 | 역할 |
|----------|------|
| `@typescript-eslint` | TypeScript 린팅 |
| `eslint-plugin-react` | React 규칙 |
| `eslint-plugin-react-hooks` | Hooks 규칙 (의존성 배열 등) |
| `eslint-plugin-jsx-a11y` | 접근성 규칙 |
| `eslint-plugin-import` | import 순서, 경로 검증 |

---

## 4. Prettier

### 4-1. 설정

```json
// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 100
}
```

### 4-2. ESLint 통합

ESLint와 Prettier의 규칙 충돌을 방지한다.

```js
// eslint.config.js
import prettier from 'eslint-config-prettier';

export default [
  // ... 다른 설정
  prettier, // 반드시 마지막에 배치 (ESLint 포매팅 규칙 비활성화)
];
```

```json
// package.json scripts
{
  "scripts": {
    "lint": "eslint . --fix",
    "format": "prettier --write ."
  }
}
```

> **역할 분리**: ESLint = 코드 품질(버그 방지), Prettier = 코드 포매팅(스타일 통일)

---

## 5. npm audit / Supply Chain 보안

### 5-1. 의존성 취약점 검사

```bash
# 취약점 검사
npm audit
pnpm audit

# 자동 수정 (가능한 경우)
npm audit fix
```

### 5-2. Supply Chain 공격 방지

| 위협 | 대응 |
|------|------|
| 타이포스쿼팅 (유사 패키지명) | 패키지명 정확히 확인 |
| 악성 postinstall 스크립트 | `--ignore-scripts` 옵션 사용 |
| 의존성 혼동 공격 | 프라이빗 레지스트리 스코프 설정 |
| 버전 고정 안 됨 | `package-lock.json` / `pnpm-lock.yaml` 커밋 |

```bash
# lockfile 기반 정확한 설치 (CI 환경)
npm ci          # npm
pnpm install --frozen-lockfile  # pnpm
```

```json
// .npmrc — 보안 강화
engine-strict=true
ignore-scripts=true
```

---

## 핵심 요약

```
패키지 관리:
  npm  = 플랫 구조, 팬텀 의존성 허용, 디스크 비효율
  pnpm = 콘텐츠 어드레서블 스토어 + 하드 링크, 팬텀 의존성 차단, 디스크 효율

모노레포:
  하나의 저장소에 여러 패키지 → 코드 공유 + 일관된 설정
  Turborepo = 캐싱 + 병렬 실행 + 태스크 파이프라인

코드 품질:
  ESLint = 코드 품질 (버그 방지) → flat config (v9+)
  Prettier = 코드 포매팅 (스타일 통일) → eslint-config-prettier로 충돌 방지

보안:
  npm audit + lockfile 커밋 + CI에서 --frozen-lockfile
```
