# Day 58: 설계 — 프로젝트 구조, Feature-based 아키텍처, 관심사 분리

## 핵심 질문
> **Feature-based 아키텍처가 레이어 기반 구조보다 유리한 이유는?**

Feature-based 구조는 관련 코드를 기능 단위로 응집시켜, 하나의 기능을 수정할 때 여러 디렉토리를 오가지 않아도 된다. 레이어 기반은 기술적 역할(components, hooks, utils)로 분리하므로 기능이 여러 폴더에 흩어져 변경 영향 범위 파악이 어렵고, 프로젝트가 커질수록 파일 탐색 비용이 급증한다.

---

## 1. 레이어 기반 구조와 한계

### 전형적인 레이어 기반 구조

```
src/
├── components/
│   ├── Button.tsx
│   ├── UserCard.tsx
│   ├── ProductList.tsx
│   └── CartItem.tsx
├── hooks/
│   ├── useUser.ts
│   ├── useProduct.ts
│   └── useCart.ts
├── services/
│   ├── userService.ts
│   ├── productService.ts
│   └── cartService.ts
├── utils/
├── types/
└── pages/
```

### 한계점

| 문제 | 설명 |
|------|------|
| 낮은 응집도 | "장바구니" 기능을 수정하려면 components/, hooks/, services/, types/ 4개 폴더를 오가야 한다 |
| 암묵적 의존성 | `UserCard`가 `useProduct`를 import해도 구조적으로 제한할 방법이 없다 |
| 스케일링 한계 | 파일이 100개를 넘으면 각 폴더 내에서 관련 파일을 찾기 어렵다 |
| 삭제 어려움 | 기능 하나를 제거할 때 여러 폴더에서 관련 파일을 일일이 찾아 삭제해야 한다 |

---

## 2. Feature-based 아키텍처

### 구조

```
src/
├── features/
│   ├── auth/
│   │   ├── components/
│   │   │   ├── LoginForm.tsx
│   │   │   └── SignupForm.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.ts
│   │   ├── api/
│   │   │   └── authApi.ts
│   │   ├── types.ts
│   │   └── index.ts          ← barrel export
│   │
│   ├── cart/
│   │   ├── components/
│   │   │   ├── CartItem.tsx
│   │   │   └── CartSummary.tsx
│   │   ├── hooks/
│   │   │   └── useCart.ts
│   │   ├── api/
│   │   │   └── cartApi.ts
│   │   ├── types.ts
│   │   └── index.ts
│   │
│   └── product/
│       ├── components/
│       ├── hooks/
│       ├── api/
│       ├── types.ts
│       └── index.ts
│
├── shared/                    ← 공유 모듈
│   ├── components/
│   │   ├── Button.tsx
│   │   └── Modal.tsx
│   ├── hooks/
│   │   └── useDebounce.ts
│   ├── utils/
│   │   └── formatCurrency.ts
│   └── types/
│       └── common.ts
│
├── app/                       ← 앱 설정, 라우팅, 프로바이더
│   ├── routes.tsx
│   ├── providers.tsx
│   └── App.tsx
│
└── pages/                     ← 페이지 (feature 조합)
    ├── HomePage.tsx
    └── CheckoutPage.tsx
```

### 장점

| 장점 | 설명 |
|------|------|
| 높은 응집도 | 기능 관련 코드가 한 폴더에 모여 있어 변경 범위가 명확 |
| 명확한 경계 | feature 간 의존성을 barrel export로 제어 가능 |
| 쉬운 삭제 | 기능 폴더 하나를 삭제하면 관련 코드가 모두 제거됨 |
| 팀 분업 용이 | 팀별로 feature를 담당하여 병렬 개발 가능 |
| 점진적 확장 | 새 기능은 새 폴더를 추가하면 됨 |

### 공유 모듈 (shared/)

feature 간 공통으로 사용하는 코드는 `shared/`에 배치한다.

```typescript
// shared/components/Button.tsx
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'danger';
  children: React.ReactNode;
  onClick?: () => void;
}

export function Button({ variant, children, onClick }: ButtonProps) {
  return <button className={`btn btn-${variant}`} onClick={onClick}>{children}</button>;
}
```

**shared에 넣는 기준:**
- 2개 이상의 feature에서 사용하는가?
- 특정 비즈니스 로직에 종속되지 않는가?
- 범용적인 유틸리티/UI인가?

---

## 3. 관심사 분리: 프레젠테이션 / 비즈니스 / 데이터

### 3계층 분리

```
┌─────────────────────────────┐
│   프레젠테이션 (UI) 계층     │  ← 화면 렌더링, 사용자 입력
├─────────────────────────────┤
│   비즈니스 로직 계층         │  ← 상태 관리, 규칙, 변환
├─────────────────────────────┤
│   데이터 계층               │  ← API 호출, 캐싱, 영속성
└─────────────────────────────┘
```

### 실전 예시: 장바구니 기능

```typescript
// 데이터 계층 — features/cart/api/cartApi.ts
export async function fetchCart(): Promise<CartItem[]> {
  const res = await fetch('/api/cart');
  return res.json();
}

export async function updateCartItem(id: string, quantity: number) {
  return fetch(`/api/cart/${id}`, {
    method: 'PATCH',
    body: JSON.stringify({ quantity }),
  });
}
```

```typescript
// 비즈니스 로직 계층 — features/cart/hooks/useCart.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { fetchCart, updateCartItem } from '../api/cartApi';

export function useCart() {
  const queryClient = useQueryClient();
  const { data: items = [] } = useQuery({ queryKey: ['cart'], queryFn: fetchCart });

  const updateMutation = useMutation({
    mutationFn: ({ id, qty }: { id: string; qty: number }) => updateCartItem(id, qty),
    onSuccess: () => queryClient.invalidateQueries({ queryKey: ['cart'] }),
  });

  const totalPrice = items.reduce((sum, item) => sum + item.price * item.quantity, 0);

  return { items, totalPrice, updateQuantity: updateMutation.mutate };
}
```

```tsx
// 프레젠테이션 계층 — features/cart/components/CartSummary.tsx
import { useCart } from '../hooks/useCart';
import { formatCurrency } from '@/shared/utils/formatCurrency';

export function CartSummary() {
  const { items, totalPrice } = useCart();

  return (
    <div>
      <p>상품 {items.length}개</p>
      <p>합계: {formatCurrency(totalPrice)}</p>
    </div>
  );
}
```

**핵심 원칙:** 각 계층은 자신의 바로 아래 계층만 의존한다. 프레젠테이션은 데이터 계층을 직접 호출하지 않는다.

---

## 4. 디렉토리 규칙

### 의존성 방향 규칙

```
pages → features → shared
         ↓
       (feature 내부에서만 하위 모듈 접근)
```

| 규칙 | 설명 |
|------|------|
| feature → shared ✅ | feature는 shared를 import할 수 있다 |
| feature → feature ❌ | feature 간 직접 import 금지 (필요하면 shared로 올리거나 page에서 조합) |
| shared → feature ❌ | shared는 feature를 알지 못한다 |
| page → feature ✅ | page는 여러 feature를 조합한다 |

### ESLint로 규칙 강제

```javascript
// .eslintrc.js — eslint-plugin-import 활용
module.exports = {
  rules: {
    'import/no-restricted-paths': ['error', {
      zones: [
        { target: './src/shared', from: './src/features', message: 'shared는 features를 import할 수 없습니다.' },
        { target: './src/features/auth', from: './src/features/cart', message: 'feature 간 직접 import는 금지입니다.' },
      ],
    }],
  },
};
```

---

## 5. Barrel Export 장단점

### Barrel Export란?

```typescript
// features/auth/index.ts
export { LoginForm } from './components/LoginForm';
export { useAuth } from './hooks/useAuth';
export type { User } from './types';
```

```typescript
// 사용하는 쪽
import { LoginForm, useAuth } from '@/features/auth';  // 깔끔한 import
```

### 장점

| 장점 | 설명 |
|------|------|
| 캡슐화 | 내부 구조를 숨기고 공개 API만 노출 |
| 리팩토링 용이 | 내부 파일 구조를 변경해도 외부 import 경로 불변 |
| 깔끔한 import | 경로가 짧고 가독성 좋음 |

### 단점

| 단점 | 설명 |
|------|------|
| 트리 셰이킹 방해 | 번들러가 barrel 파일의 모든 export를 분석해야 하므로 빌드 느려질 수 있음 |
| 순환 참조 위험 | 여러 barrel이 서로를 참조하면 순환 의존성 발생 |
| 개발 서버 성능 | Vite 등에서 barrel이 많으면 HMR 속도 저하 |

### 권장 사항

```
✅ feature의 공개 API용 barrel → 사용
✅ shared/components의 barrel → 사용
❌ 깊은 중첩의 re-export barrel → 지양
❌ 모든 하위 폴더마다 barrel → 과도함
```

---

## 6. 심화/선택: 마이크로 프론트엔드 & Module Federation

> ⚠️ 이 섹션은 대규모 조직에서만 필요한 심화 주제입니다.

### 마이크로 프론트엔드란?

독립적으로 배포 가능한 프론트엔드 애플리케이션들을 하나의 페이지에 통합하는 아키텍처.

```
┌──────────────────────────────────────┐
│            Shell (Host App)           │
├──────────┬──────────┬────────────────┤
│  Auth    │ Product  │    Cart        │
│  (팀 A)  │  (팀 B)  │   (팀 C)       │
│  React   │  Vue     │   React        │  ← 독립 배포, 다른 프레임워크 가능
└──────────┴──────────┴────────────────┘
```

### Module Federation (Webpack 5)

```javascript
// cart 앱의 webpack.config.js (Remote)
new ModuleFederationPlugin({
  name: 'cart',
  filename: 'remoteEntry.js',
  exposes: { './CartWidget': './src/CartWidget' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
});
```

```javascript
// shell 앱의 webpack.config.js (Host)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { cart: 'cart@http://localhost:3001/remoteEntry.js' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
});
```

### 도입 판단 기준

| 상황 | 권장 |
|------|------|
| 팀 3개 이하, 단일 레포 | Feature-based 구조로 충분 |
| 팀 5개 이상, 독립 배포 필요 | 마이크로 프론트엔드 고려 |
| 프레임워크 혼용 필요 | 마이크로 프론트엔드 적합 |

---

## 📝 정리

```
레이어 기반: 기술 역할로 분리 → 기능 응집도 낮음 → 소규모에만 적합
Feature-based: 기능 단위로 분리 → 높은 응집도 + 낮은 결합도 → 확장 가능
관심사 분리: UI / 비즈니스 / 데이터 3계층으로 각 feature 내부를 정리
디렉토리 규칙: pages → features → shared (역방향 금지)
Barrel export: 캡슐화에 유용하나 번들 성능 주의
마이크로 FE: 대규모 조직의 독립 배포가 필요할 때만 고려
```

---

## 면접 질문 & 답변

### Q1. Feature-based 구조에서 feature 간 공통 코드가 필요할 때 어떻게 처리하는가?

2개 이상의 feature에서 사용하고 특정 비즈니스 로직에 종속되지 않는 코드는 `shared/` 디렉토리로 올린다. Button, Modal 같은 범용 UI 컴포넌트, `useDebounce` 같은 유틸리티 훅, `formatCurrency` 같은 포맷 함수가 대상이다. feature 간 직접 import는 금지하고, 반드시 shared를 경유하거나 page 레벨에서 조합한다. ESLint의 `import/no-restricted-paths` 규칙으로 이 의존성 방향을 강제할 수 있다.

### Q2. Barrel export의 장단점과 사용 기준은?

Barrel export(`index.ts`)는 feature의 공개 API만 노출하여 내부 구조를 캡슐화하고, 외부에서 깔끔한 import 경로를 사용할 수 있게 한다. 내부 파일 구조를 리팩토링해도 외부 import가 깨지지 않는다. 단점은 번들러가 barrel 파일의 모든 export를 분석해야 하므로 트리 셰이킹이 방해될 수 있고, Vite의 HMR 속도가 저하될 수 있다. feature의 공개 API용과 shared/components용으로만 사용하고, 깊은 중첩의 re-export는 지양한다.

### Q3. 프레젠테이션/비즈니스/데이터 계층 분리의 실질적 이점은?

각 계층이 자신의 바로 아래 계층만 의존하므로 변경 영향 범위가 명확해진다. API 엔드포인트가 바뀌면 데이터 계층만 수정하고, 비즈니스 규칙이 바뀌면 훅만 수정하며, UI 디자인이 바뀌면 컴포넌트만 수정한다. 또한 비즈니스 로직 훅은 UI 없이 `renderHook`으로 단위 테스트할 수 있고, 프레젠테이션 컴포넌트는 props만 전달하면 Storybook에서 독립적으로 개발·문서화할 수 있다.

---

## 핵심 질문에 대한 답변

> **Feature-based 아키텍처가 레이어 기반보다 유리한 이유**

레이어 기반 구조는 `components/`, `hooks/`, `services/` 같은 기술적 역할로 코드를 분류한다. 프로젝트 초기에는 직관적이지만, 규모가 커지면 하나의 기능을 수정하기 위해 4~5개 폴더를 오가야 하고, 각 폴더에 수십 개 파일이 쌓여 관련 파일을 찾기 어려워진다. 기능을 삭제할 때도 여러 폴더에서 관련 파일을 일일이 찾아 제거해야 한다.

Feature-based 구조는 `features/cart/`, `features/auth/`처럼 기능 단위로 관련 코드를 한 폴더에 응집시킨다. 장바구니 기능을 수정할 때 `features/cart/` 폴더만 보면 되고, 기능을 삭제할 때 해당 폴더를 통째로 제거하면 된다.

핵심 이점은 세 가지다. 첫째, **높은 응집도** — 관련 코드가 물리적으로 가까이 있어 변경 범위 파악이 즉각적이다. 둘째, **명확한 경계** — barrel export로 feature의 공개 API만 노출하고, ESLint로 feature 간 직접 import를 금지하여 의존성을 제어한다. 셋째, **팀 확장성** — 팀별로 feature를 담당하여 병렬 개발이 가능하고, 코드 오너십이 명확해진다.

의존성 방향은 `pages → features → shared`로 단방향을 유지하며, 각 feature 내부는 프레젠테이션/비즈니스/데이터 계층으로 관심사를 분리한다.