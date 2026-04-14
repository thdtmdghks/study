# Day 14: TS 타입 시스템 기초, 인터페이스 vs 타입, 유니온/인터섹션

## 핵심 질문

> interface와 type의 차이는 무엇이고 언제 어떤 것을 쓰는가?

---

## 개념 설명

### 1. 타입 시스템 기초

#### 타입 추론 (Type Inference)

TypeScript는 값을 기반으로 타입을 자동 추론한다.

```typescript
let name = '홍길동';     // string으로 추론
const age = 25;          // 25 리터럴 타입으로 추론 (const이므로)
let items = [1, 2, 3];   // number[]로 추론
```

#### 타입 어노테이션 (Type Annotation)

명시적으로 타입을 지정한다.

```typescript
let name: string = '홍길동';
function greet(name: string): string {
  return `안녕, ${name}`;
}
```

#### 리터럴 타입

특정 값만 허용하는 타입이다.

```typescript
type Direction = 'up' | 'down' | 'left' | 'right';
type HttpStatus = 200 | 404 | 500;
```

### 2. 기본 타입들

```typescript
// 원시 타입
let str: string = 'hello';
let num: number = 42;
let bool: boolean = true;
let n: null = null;
let u: undefined = undefined;

// 배열
let arr: number[] = [1, 2, 3];
let arr2: Array<string> = ['a', 'b'];

// 튜플
let tuple: [string, number] = ['age', 25];

// 객체
let obj: { name: string; age: number } = { name: '홍길동', age: 25 };

// any, unknown, never, void
let a: any = '아무거나';       // 타입 검사 비활성화
let b: unknown = '모름';       // 사용 전 타입 검사 필요
function fail(): never { throw new Error(); }  // 절대 반환하지 않음
function log(): void { console.log('hi'); }    // 반환값 없음
```

### 3. interface

객체의 구조를 정의하며, **선언 병합**과 **extends**를 지원한다.

```typescript
interface User {
  name: string;
  age: number;
}

// 선언 병합 - 같은 이름으로 재선언하면 자동 합쳐짐
interface User {
  email: string;
}
// User는 { name, age, email } 모두 포함

// extends로 확장
interface Admin extends User {
  role: 'admin';
}
```

### 4. type alias

유니온, 인터섹션, 매핑 등 다양한 타입 조합이 가능하다.

```typescript
// 유니온 타입
type Status = 'loading' | 'success' | 'error';

// 인터섹션 타입
type Admin = User & { role: 'admin' };

// 매핑된 타입
type ReadonlyUser = { readonly [K in keyof User]: User[K] };
```

### 5. interface vs type 비교표

| 구분 | interface | type |
|------|-----------|------|
| 객체 타입 정의 | ✅ | ✅ |
| 선언 병합 | ✅ 가능 | ❌ 불가 |
| extends | ✅ `extends` | ✅ `&` (인터섹션) |
| 유니온 타입 | ❌ 불가 | ✅ 가능 |
| 원시 타입 별칭 | ❌ 불가 | ✅ 가능 |
| 매핑된 타입 | ❌ 불가 | ✅ 가능 |
| 조건부 타입 | ❌ 불가 | ✅ 가능 |
| implements | ✅ | ✅ |
| 성능 | 캐싱됨 (약간 유리) | 매번 평가 |

### 6. 유니온 타입 (|)

여러 타입 중 하나를 허용한다.

```typescript
type Result = string | number;

function format(value: string | number): string {
  // 공통 연산만 가능, 타입 좁히기 필요
  if (typeof value === 'string') return value.toUpperCase();
  return value.toFixed(2);
}
```

### 7. 인터섹션 타입 (&)

여러 타입을 모두 만족하는 타입을 만든다.

```typescript
type HasName = { name: string };
type HasAge = { age: number };
type Person = HasName & HasAge; // { name: string; age: number }

// 주의: 원시 타입 인터섹션은 never가 될 수 있음
type Impossible = string & number; // never
```

---

## 예시

### interface 선언 병합 실전

```typescript
// 라이브러리가 정의한 타입
interface Window {
  title: string;
}

// 사용자가 확장 (선언 병합)
interface Window {
  myCustomProp: string;
}

// Window는 { title, myCustomProp } 모두 포함
```

### 유니온 + 타입 좁히기

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rect'; width: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle': return Math.PI * shape.radius ** 2;
    case 'rect': return shape.width * shape.height;
  }
}
```

### 인터섹션으로 믹스인 패턴

```typescript
type Timestamped = { createdAt: Date; updatedAt: Date };
type SoftDeletable = { deletedAt: Date | null };

type BaseEntity = Timestamped & SoftDeletable;
type User = BaseEntity & { name: string; email: string };
```

---

## 실무 활용

- **객체 구조 정의**: `interface`를 기본으로 사용 (선언 병합, 에러 메시지 가독성)
- **유니온/인터섹션/매핑 필요 시**: `type` 사용
- **API 응답 타입**: `interface`로 정의하여 확장 가능하게
  ```typescript
  interface ApiResponse<T> {
    data: T;
    status: number;
  }
  ```
- **컴포넌트 Props**: `interface`로 정의 (React 커뮤니티 컨벤션)
  ```typescript
  interface ButtonProps {
    label: string;
    onClick: () => void;
    disabled?: boolean;
  }
  ```
- **상태 관리**: 유니온 타입으로 상태 모델링
  ```typescript
  type AsyncState<T> =
    | { status: 'idle' }
    | { status: 'loading' }
    | { status: 'success'; data: T }
    | { status: 'error'; error: Error };
  ```

---

## 면접 질문 & 답변

### Q1. interface와 type 중 어떤 것을 사용해야 하나요?

객체 구조를 정의할 때는 `interface`를 기본으로 사용합니다. 선언 병합이 가능하여 라이브러리 타입 확장에 유리하고, 에러 메시지가 더 읽기 쉬우며, 컴파일러 내부적으로 캐싱되어 약간의 성능 이점이 있습니다. 유니온 타입, 인터섹션 조합, 매핑된 타입, 조건부 타입 등 `interface`로 표현할 수 없는 경우에 `type`을 사용합니다. 팀 컨벤션에 따라 일관성 있게 사용하는 것이 가장 중요합니다.

### Q2. 유니온 타입과 인터섹션 타입의 차이를 설명해주세요.

유니온(`|`)은 "A 또는 B" 중 하나의 타입을 허용합니다. `string | number`는 문자열이거나 숫자입니다. 사용 시 공통 속성만 접근 가능하며, 타입 좁히기를 통해 특정 타입의 속성에 접근합니다. 인터섹션(`&`)은 "A 그리고 B" 모든 타입을 동시에 만족해야 합니다. `HasName & HasAge`는 name과 age 속성을 모두 가져야 합니다. 객체 타입에서는 속성을 합치는 효과이고, 원시 타입끼리 인터섹션하면 `never`가 됩니다.

### Q3. 선언 병합(Declaration Merging)이란 무엇이고 언제 유용한가요?

같은 이름의 `interface`를 여러 번 선언하면 TypeScript가 자동으로 하나로 합쳐주는 기능입니다. 외부 라이브러리의 타입을 확장할 때 유용합니다. 예를 들어 Express의 `Request` 객체에 커스텀 속성을 추가하거나, `Window` 객체에 전역 변수 타입을 추가할 때 사용합니다. `type`은 같은 이름으로 재선언하면 에러가 발생하므로 선언 병합이 불가능합니다.

---

## 핵심 질문 답변

> **interface와 type의 차이는 무엇이고 언제 어떤 것을 쓰는가?**

`interface`는 객체 구조 정의에 특화되어 있으며, **선언 병합**이 가능하고 `extends`로 확장한다. 컴파일러가 캐싱하여 성능이 약간 유리하다.

`type`은 더 범용적으로, **유니온/인터섹션/매핑/조건부 타입** 등 복잡한 타입 조합이 가능하다. 원시 타입 별칭도 만들 수 있다.

실무 가이드라인:
- **기본은 `interface`**: 객체 구조, API 응답, 컴포넌트 Props
- **`type` 사용**: 유니온 타입, 복잡한 타입 조합, 유틸리티 타입 활용 시
- **팀 컨벤션 우선**: 일관성이 가장 중요
