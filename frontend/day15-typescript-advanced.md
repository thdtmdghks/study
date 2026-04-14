# Day 15: TS 제네릭, 유틸리티 타입, 조건부 타입, 타입 추론

## 핵심 질문

> 제네릭은 어떤 문제를 해결하고 언제 사용해야 하는가?

---

## 개념 설명

### 1. 제네릭 (Generics)

타입을 매개변수화하여 **재사용 가능한 타입 안전 코드**를 작성하는 기법이다. `any`를 쓰면 타입 안전성을 잃지만, 제네릭은 타입 정보를 보존한다.

#### 제네릭 함수

```typescript
// any 사용 - 타입 정보 소실
function first(arr: any[]): any { return arr[0]; }

// 제네릭 - 타입 정보 보존
function first<T>(arr: T[]): T { return arr[0]; }

first([1, 2, 3]);       // T = number로 추론, 반환 타입 number
first(['a', 'b']);       // T = string으로 추론, 반환 타입 string
```

#### 제네릭 인터페이스

```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

type UserResponse = ApiResponse<{ name: string; age: number }>;
```

#### 제네릭 클래스

```typescript
class Stack<T> {
  private items: T[] = [];
  push(item: T) { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}

const numStack = new Stack<number>();
numStack.push(1);
```

#### 제약 조건 (extends)

제네릭 타입에 제약을 걸어 특정 속성 접근을 보장한다.

```typescript
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

getLength('hello');    // ✅ string은 length 있음
getLength([1, 2]);     // ✅ 배열은 length 있음
getLength(123);        // ❌ number에는 length 없음
```

#### 제네릭 기본값

```typescript
interface PaginatedResponse<T = unknown> {
  items: T[];
  total: number;
  page: number;
}

// T를 지정하지 않으면 unknown
const res: PaginatedResponse = { items: [], total: 0, page: 1 };
```

### 2. 유틸리티 타입

TypeScript 내장 유틸리티 타입으로 기존 타입을 변환한다.

```typescript
interface User {
  name: string;
  age: number;
  email: string;
}
```

#### Partial\<T\> — 모든 속성을 선택적으로

```typescript
type UpdateUser = Partial<User>;
// { name?: string; age?: number; email?: string }
```

#### Required\<T\> — 모든 속성을 필수로

```typescript
type StrictUser = Required<Partial<User>>;
// 다시 모든 속성 필수
```

#### Pick\<T, K\> — 특정 속성만 선택

```typescript
type UserPreview = Pick<User, 'name' | 'age'>;
// { name: string; age: number }
```

#### Omit\<T, K\> — 특정 속성 제외

```typescript
type UserWithoutEmail = Omit<User, 'email'>;
// { name: string; age: number }
```

#### Record\<K, V\> — 키-값 매핑 객체

```typescript
type RolePermissions = Record<'admin' | 'user', string[]>;
// { admin: string[]; user: string[] }
```

#### Readonly\<T\> — 모든 속성을 읽기 전용으로

```typescript
type FrozenUser = Readonly<User>;
// 모든 속성에 readonly 적용
```

#### ReturnType\<T\> — 함수 반환 타입 추출

```typescript
function createUser() { return { name: '홍길동', age: 25 }; }
type NewUser = ReturnType<typeof createUser>;
// { name: string; age: number }
```

#### Parameters\<T\> — 함수 매개변수 타입 추출

```typescript
function update(id: number, data: Partial<User>) {}
type UpdateParams = Parameters<typeof update>;
// [id: number, data: Partial<User>]
```

### 3. 조건부 타입 (Conditional Types)

`extends`를 삼항 연산자처럼 사용하여 조건에 따라 타입을 결정한다.

```typescript
type IsString<T> = T extends string ? 'yes' : 'no';

type A = IsString<string>;  // 'yes'
type B = IsString<number>;  // 'no'
```

#### 분배적 조건부 타입 (Distributive)

유니온 타입이 조건부 타입에 전달되면 각 멤버에 개별 적용된다.

```typescript
type ToArray<T> = T extends any ? T[] : never;

type Result = ToArray<string | number>;
// string[] | number[]  (분배됨)
// (string | number)[] 가 아님!

// 분배 방지: 대괄호로 감싸기
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type Result2 = ToArrayNonDist<string | number>;
// (string | number)[]
```

### 4. 타입 추론 심화

#### 제네릭에서의 추론

```typescript
function merge<T, U>(a: T, b: U): T & U {
  return { ...a, ...b };
}
// T와 U가 인자로부터 자동 추론됨
const result = merge({ name: '홍길동' }, { age: 25 });
// { name: string } & { age: number }
```

#### 조건부 타입에서 infer (→ Day 16 상세)

```typescript
type UnpackArray<T> = T extends (infer U)[] ? U : T;

type A = UnpackArray<string[]>;  // string
type B = UnpackArray<number>;    // number
```

---

## 예시

### 제네릭으로 타입 안전한 이벤트 시스템

```typescript
type EventMap = {
  login: { userId: string };
  logout: undefined;
  error: { message: string };
};

function emit<K extends keyof EventMap>(
  event: K,
  payload: EventMap[K]
) { /* ... */ }

emit('login', { userId: '123' }); // ✅
emit('login', { wrong: true });   // ❌ 타입 에러
```

### 유틸리티 타입 조합

```typescript
interface Post {
  id: number;
  title: string;
  content: string;
  authorId: number;
  createdAt: Date;
}

// 생성 시: id, createdAt 제외 + 나머지 필수
type CreatePost = Omit<Post, 'id' | 'createdAt'>;

// 수정 시: id 필수 + 나머지 선택
type UpdatePost = Pick<Post, 'id'> & Partial<Omit<Post, 'id'>>;
```

---

## 실무 활용

- **API 클라이언트**: 제네릭으로 응답 타입 지정
  ```typescript
  async function fetchApi<T>(url: string): Promise<ApiResponse<T>> {
    const res = await fetch(url);
    return res.json();
  }
  const users = await fetchApi<User[]>('/api/users');
  ```
- **폼 처리**: `Partial<T>`로 부분 업데이트 타입 정의
- **상태 관리**: `Record`로 정규화된 상태 구조 정의
  ```typescript
  type NormalizedState<T> = Record<string, T>;
  ```
- **HOC/훅**: 제네릭으로 래핑된 컴포넌트/훅의 타입 전달
- **조건부 타입**: 라이브러리 API에서 입력에 따라 반환 타입 변경

---

## 면접 질문 & 답변

### Q1. 제네릭을 사용하는 이유와 any와의 차이점은 무엇인가요?

제네릭은 타입을 매개변수화하여 재사용 가능하면서도 타입 안전한 코드를 작성하게 합니다. `any`는 타입 검사를 완전히 비활성화하여 입력과 출력의 타입 관계가 끊어집니다. 예를 들어 `function first(arr: any[]): any`는 반환값의 타입을 알 수 없지만, `function first<T>(arr: T[]): T`는 입력 배열의 요소 타입이 반환 타입으로 보존됩니다. 제네릭은 타입 정보를 유지하면서 유연성을 제공합니다.

### Q2. Partial, Pick, Omit의 차이와 사용 사례를 설명해주세요.

`Partial<T>`는 모든 속성을 선택적(`?`)으로 만들어 부분 업데이트에 사용합니다. `Pick<T, K>`는 특정 속성만 선택하여 부분 집합 타입을 만들고, `Omit<T, K>`는 특정 속성을 제외합니다. 실무에서 엔티티의 생성 타입은 `Omit<Entity, 'id' | 'createdAt'>`으로, 수정 타입은 `Partial<Omit<Entity, 'id'>>`로 정의하는 패턴이 일반적입니다.

### Q3. 분배적 조건부 타입(Distributive Conditional Type)이란 무엇인가요?

유니온 타입이 조건부 타입의 타입 매개변수로 전달되면, 유니온의 각 멤버에 조건부 타입이 개별 적용되는 것입니다. `ToArray<string | number>`는 `ToArray<string> | ToArray<number>` 즉 `string[] | number[]`가 됩니다. 분배를 방지하려면 `[T] extends [any]`처럼 대괄호로 감싸면 됩니다. 이 특성은 유니온에서 특정 타입을 필터링하는 `Exclude`, `Extract` 같은 유틸리티 타입의 기반입니다.

---

## 핵심 질문 답변

> **제네릭은 어떤 문제를 해결하고 언제 사용해야 하는가?**

제네릭은 **"타입 안전성과 재사용성 사이의 트레이드오프"** 문제를 해결한다.

`any`를 쓰면 재사용은 가능하지만 타입 안전성을 잃고, 구체적 타입을 쓰면 안전하지만 재사용이 불가능하다. 제네릭은 **타입을 매개변수화**하여 두 가지를 모두 달성한다.

사용해야 하는 경우:
- **입력과 출력의 타입 관계**가 있을 때 (`T → T`)
- **여러 타입에 동일한 로직**을 적용할 때 (컬렉션, API 래퍼)
- **타입 제약이 필요**할 때 (`T extends HasLength`)

사용하지 않아야 하는 경우:
- 타입 매개변수가 한 곳에서만 사용될 때 (불필요한 복잡성)
- 구체적 타입으로 충분할 때
