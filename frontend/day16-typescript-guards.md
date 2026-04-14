# Day 16: TS 타입 가드, 타입 좁히기, 판별 유니온, infer

## 핵심 질문

> TypeScript에서 런타임 안전성을 보장하는 타입 좁히기 패턴은?

---

## 개념 설명

### 1. 타입 가드 (Type Guards)

런타임 검사를 통해 특정 스코프 내에서 타입을 좁히는 표현식이다.

#### typeof 가드

원시 타입을 구분한다.

```typescript
function format(value: string | number): string {
  if (typeof value === 'string') {
    return value.toUpperCase(); // string으로 좁혀짐
  }
  return value.toFixed(2); // number로 좁혀짐
}
```

#### instanceof 가드

클래스 인스턴스를 구분한다.

```typescript
function handleError(error: Error | string) {
  if (error instanceof Error) {
    console.log(error.message); // Error로 좁혀짐
  } else {
    console.log(error); // string으로 좁혀짐
  }
}
```

#### in 가드

객체에 특정 속성이 존재하는지 확인한다.

```typescript
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird) {
  if ('swim' in animal) {
    animal.swim(); // Fish로 좁혀짐
  } else {
    animal.fly();  // Bird로 좁혀짐
  }
}
```

#### 커스텀 타입 가드 (is)

`is` 키워드로 반환 타입을 타입 술어(type predicate)로 지정한다.

```typescript
interface Cat { meow: () => void }
interface Dog { bark: () => void }

function isCat(animal: Cat | Dog): animal is Cat {
  return 'meow' in animal;
}

function handle(animal: Cat | Dog) {
  if (isCat(animal)) {
    animal.meow(); // Cat으로 좁혀짐
  } else {
    animal.bark(); // Dog로 좁혀짐
  }
}
```

### 2. 타입 좁히기 (Narrowing) — Control Flow Analysis

TypeScript 컴파일러는 제어 흐름을 분석하여 자동으로 타입을 좁힌다.

```typescript
function process(value: string | null | undefined) {
  if (value == null) return; // null | undefined 제거

  // 여기서 value는 string
  console.log(value.toUpperCase());
}
```

#### 다양한 좁히기 패턴

```typescript
// truthiness 검사
function greet(name?: string) {
  if (name) {
    console.log(name.toUpperCase()); // string (falsy 값 제거)
  }
}

// 동등성 검사
function example(x: string | number, y: string | boolean) {
  if (x === y) {
    // x, y 모두 string (공통 타입)
    x.toUpperCase();
  }
}

// 할당에 의한 좁히기
let value: string | number;
value = 'hello';
value.toUpperCase(); // string으로 좁혀짐
```

### 3. 판별 유니온 (Discriminated Union)

공통 리터럴 속성(판별자)으로 유니온 멤버를 구분하는 패턴이다.

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rect'; width: number; height: number }
  | { kind: 'triangle'; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rect':
      return shape.width * shape.height;
    case 'triangle':
      return (shape.base * shape.height) / 2;
  }
}
```

#### Exhaustive Check with never

모든 케이스를 처리했는지 컴파일 타임에 검증한다.

```typescript
function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rect':
      return shape.width * shape.height;
    case 'triangle':
      return (shape.base * shape.height) / 2;
    default:
      // 모든 케이스를 처리했다면 shape는 never
      const _exhaustive: never = shape;
      return _exhaustive;
  }
}

// 새로운 Shape 멤버를 추가하면 default에서 컴파일 에러 발생
// → 처리하지 않은 케이스를 빠뜨리지 않게 보장
```

### 4. infer 키워드

조건부 타입 내에서 타입을 **추출(추론)**한다.

```typescript
// 배열 요소 타입 추출
type ElementOf<T> = T extends (infer U)[] ? U : never;

type A = ElementOf<string[]>;  // string
type B = ElementOf<number[]>;  // number
```

#### 함수 반환 타입 추출 (ReturnType 구현)

```typescript
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

type R1 = MyReturnType<() => string>;           // string
type R2 = MyReturnType<(x: number) => boolean>; // boolean
```

#### 함수 매개변수 타입 추출

```typescript
type MyParameters<T> = T extends (...args: infer P) => any ? P : never;

type P1 = MyParameters<(a: string, b: number) => void>;
// [a: string, b: number]
```

#### Promise 내부 타입 추출

```typescript
type Awaited<T> = T extends Promise<infer U> ? Awaited<U> : T;

type A = Awaited<Promise<string>>;            // string
type B = Awaited<Promise<Promise<number>>>;   // number (재귀)
```

### 5. Assertion Functions

함수가 예외를 던지지 않으면 타입이 좁혀지는 패턴이다.

```typescript
function assertIsString(value: unknown): asserts value is string {
  if (typeof value !== 'string') {
    throw new Error(`Expected string, got ${typeof value}`);
  }
}

function process(value: unknown) {
  assertIsString(value);
  // 여기서 value는 string으로 좁혀짐
  console.log(value.toUpperCase());
}
```

```typescript
// null 체크 assertion
function assertDefined<T>(value: T | null | undefined): asserts value is T {
  if (value == null) throw new Error('Value is null or undefined');
}
```

---

## 예시

### 판별 유니온으로 API 상태 관리

```typescript
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function renderState<T>(state: AsyncState<T>): string {
  switch (state.status) {
    case 'idle':    return '대기 중';
    case 'loading': return '로딩 중...';
    case 'success': return `데이터: ${state.data}`;
    case 'error':   return `에러: ${state.error.message}`;
  }
}
```

### 커스텀 타입 가드 + 배열 필터링

```typescript
type Result<T> = { ok: true; value: T } | { ok: false; error: string };

function isOk<T>(result: Result<T>): result is { ok: true; value: T } {
  return result.ok;
}

const results: Result<number>[] = [
  { ok: true, value: 1 },
  { ok: false, error: 'fail' },
  { ok: true, value: 3 },
];

// filter + 타입 가드로 타입 안전한 필터링
const values = results.filter(isOk).map(r => r.value);
// number[] 타입으로 추론됨
```

### infer로 복잡한 타입 추출

```typescript
// 객체의 모든 메서드 반환 타입 추출
type MethodReturnTypes<T> = {
  [K in keyof T]: T[K] extends (...args: any[]) => infer R ? R : never;
};

interface Service {
  getUser(): User;
  getPost(): Post;
  count: number;
}

type Returns = MethodReturnTypes<Service>;
// { getUser: User; getPost: Post; count: never }
```

---

## 실무 활용

- **API 응답 처리**: 판별 유니온으로 성공/실패 분기
  ```typescript
  type ApiResult<T> =
    | { success: true; data: T }
    | { success: false; error: string };
  ```
- **이벤트 핸들링**: 판별 유니온으로 이벤트 타입별 페이로드 타입 보장
- **폼 검증**: assertion function으로 검증 후 타입 좁히기
- **배열 필터링**: 커스텀 타입 가드로 `filter()` 후 타입 안전성 유지
- **라이브러리 타입**: `infer`로 기존 타입에서 내부 타입 추출

---

## 면접 질문 & 답변

### Q1. 커스텀 타입 가드(is)는 왜 필요한가요? 일반 boolean 반환과 차이는?

일반 함수가 `boolean`을 반환하면 TypeScript는 그 결과로 타입을 좁히지 못합니다. `animal is Cat`처럼 타입 술어를 반환 타입으로 지정하면, 해당 함수가 `true`를 반환할 때 컴파일러가 인자의 타입을 `Cat`으로 좁힙니다. 특히 `Array.filter()`에서 유용한데, 타입 가드 없이 필터링하면 반환 배열의 타입이 좁혀지지 않지만, 타입 가드를 사용하면 필터링된 배열이 정확한 타입을 가집니다.

### Q2. 판별 유니온에서 exhaustive check가 중요한 이유는?

판별 유니온에 새로운 멤버를 추가했을 때, 해당 멤버를 처리하지 않은 모든 switch문에서 컴파일 에러가 발생하도록 보장합니다. `default` 케이스에서 `never` 타입에 할당하면, 모든 케이스가 처리되지 않았을 때 컴파일 에러가 납니다. 이는 대규모 코드베이스에서 새로운 상태나 이벤트 타입을 추가할 때 누락된 처리를 빌드 타임에 잡아주어 런타임 버그를 방지합니다.

### Q3. infer 키워드는 어떤 상황에서 사용하나요?

`infer`는 조건부 타입 내에서 타입 변수를 선언하여 타입의 일부를 추출할 때 사용합니다. 대표적으로 함수의 반환 타입(`ReturnType`), 매개변수 타입(`Parameters`), Promise 내부 타입(`Awaited`), 배열 요소 타입 추출 등에 활용됩니다. 라이브러리 개발 시 사용자가 전달한 함수나 객체에서 내부 타입을 자동으로 추출하여 타입 안전한 API를 제공할 때 핵심적인 도구입니다.

---

## 핵심 질문 답변

> **TypeScript에서 런타임 안전성을 보장하는 타입 좁히기 패턴은?**

TypeScript의 타입은 컴파일 타임에만 존재하므로, **런타임 검사와 컴파일 타임 타입을 연결**하는 것이 핵심이다.

주요 패턴:
1. **typeof/instanceof/in 가드**: 내장 연산자로 원시 타입, 클래스, 속성 존재 여부 검사
2. **커스텀 타입 가드 (is)**: 복잡한 조건을 함수로 캡슐화하여 타입 좁히기
3. **판별 유니온 + exhaustive check**: 공통 리터럴 속성으로 분기하고, `never`로 누락 방지
4. **Assertion functions (asserts)**: 검증 실패 시 예외를 던져 이후 코드에서 타입 보장

이 패턴들을 조합하면 TypeScript의 타입 시스템이 제어 흐름을 분석(Control Flow Analysis)하여 각 분기에서 정확한 타입을 추론하고, 런타임 안전성과 컴파일 타임 타입 안전성을 동시에 확보할 수 있다.
