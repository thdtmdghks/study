# Day 27: React 제어/비제어 컴포넌트, 폼 처리 패턴

## 핵심 질문
> **제어 컴포넌트와 비제어 컴포넌트는 각각 언제 사용하는가?**

- **제어 컴포넌트**: 입력값을 실시간으로 검증·변환하거나, 다른 UI와 동기화해야 할 때 사용한다. React 상태가 "단일 진실 공급원(single source of truth)"이 된다.
- **비제어 컴포넌트**: 단순한 폼(파일 업로드 등)이나 서드파티 라이브러리 통합 시, 또는 성능이 중요한 대규모 폼에서 사용한다. DOM 자체가 값을 관리한다.

---

## 1. 제어 컴포넌트 (Controlled Component)

React 상태(`value`)와 이벤트 핸들러(`onChange`)로 입력값을 완전히 제어한다.

```jsx
function ControlledForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={e => setEmail(e.target.value)}
      />
      <input
        type="password"
        value={password}
        onChange={e => setPassword(e.target.value)}
      />
      <button type="submit" disabled={!email || !password}>제출</button>
    </form>
  );
}
```

### 장점
- 입력값에 대한 **즉각적인 검증, 변환, 마스킹** 가능
- 조건부 버튼 활성화 등 **UI 동기화** 용이
- 상태를 기반으로 한 **테스트** 용이

### 단점
- 입력 필드마다 상태와 핸들러 필요 → 보일러플레이트 증가
- 매 키 입력마다 리렌더링 발생

---

## 2. 비제어 컴포넌트 (Uncontrolled Component)

`ref`로 DOM에서 직접 값을 읽는다. `defaultValue`로 초기값을 설정한다.

```jsx
function UncontrolledForm() {
  const emailRef = useRef();
  const passwordRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log({
      email: emailRef.current.value,
      password: passwordRef.current.value,
    });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input type="email" ref={emailRef} defaultValue="" />
      <input type="password" ref={passwordRef} defaultValue="" />
      <button type="submit">제출</button>
    </form>
  );
}
```

### 장점
- 코드가 간결하고 **리렌더링이 발생하지 않음**
- 파일 입력(`<input type="file" />`)은 비제어만 가능

### 단점
- 실시간 검증이 어려움
- 값을 React 상태로 추적하지 않으므로 **다른 컴포넌트와 동기화 불편**

---

## 3. 비교표

| 기능 | 제어 컴포넌트 | 비제어 컴포넌트 |
|------|-------------|---------------|
| 값 관리 주체 | React 상태 | DOM |
| 실시간 검증 | ✅ | ❌ (submit 시점에만) |
| 조건부 렌더링 연동 | ✅ | 어려움 |
| 리렌더링 | 매 입력마다 | 없음 |
| 파일 입력 | ❌ | ✅ |
| 코드량 | 많음 | 적음 |
| 추천 상황 | 대부분의 폼 | 단순 폼, 파일 업로드 |

---

## 4. 폼 라이브러리: React Hook Form

React Hook Form은 **비제어 컴포넌트 기반**으로 동작하면서도 제어 컴포넌트의 편의성을 제공한다. 리렌더링을 최소화하여 성능이 우수하다.

```jsx
import { useForm } from 'react-hook-form';

function SignupForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm();

  const onSubmit = (data) => console.log(data);

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register('email', {
          required: '이메일을 입력하세요',
          pattern: {
            value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
            message: '올바른 이메일 형식이 아닙니다',
          },
        })}
      />
      {errors.email && <span>{errors.email.message}</span>}

      <input
        type="password"
        {...register('password', {
          required: '비밀번호를 입력하세요',
          minLength: { value: 8, message: '8자 이상 입력하세요' },
        })}
      />
      {errors.password && <span>{errors.password.message}</span>}

      <button type="submit">가입</button>
    </form>
  );
}
```

**핵심 특징:**
- `register`로 ref를 등록 (비제어 방식)
- 유효성 검사 규칙을 선언적으로 정의
- `formState.errors`로 에러 메시지 접근
- 리렌더링 최소화 (에러 상태 변경 시에만)

---

## 5. 유효성 검사 패턴

### 5-1. 직접 구현 (제어 컴포넌트)

```jsx
function ValidatedInput() {
  const [email, setEmail] = useState('');
  const [error, setError] = useState('');

  const validate = (value) => {
    if (!value) return '이메일을 입력하세요';
    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value)) return '올바른 형식이 아닙니다';
    return '';
  };

  const handleChange = (e) => {
    setEmail(e.target.value);
    setError(validate(e.target.value));
  };

  return (
    <>
      <input value={email} onChange={handleChange} />
      {error && <span role="alert">{error}</span>}
    </>
  );
}
```

### 5-2. 검사 시점 전략

| 시점 | 방법 | 적합한 경우 |
|------|------|-----------|
| onChange | 매 입력마다 검증 | 실시간 피드백 필요 시 |
| onBlur | 포커스 이탈 시 검증 | 입력 중 방해하지 않으려 할 때 |
| onSubmit | 제출 시 일괄 검증 | 단순한 폼 |

> **실무 팁:** 처음에는 onSubmit으로 검증하고, 에러가 발생한 필드는 이후 onChange로 실시간 검증하는 **하이브리드 전략**이 UX에 좋다.

---

## 6. 폼 테스트 맛보기 (React Testing Library)

React Testing Library는 **사용자 관점**에서 컴포넌트를 테스트한다.

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('빈 이메일로 제출 시 에러 메시지 표시', async () => {
  render(<SignupForm />);

  // 비밀번호만 입력하고 제출
  await userEvent.type(screen.getByLabelText('비밀번호'), 'test1234');
  await userEvent.click(screen.getByRole('button', { name: '가입' }));

  // 에러 메시지 확인
  expect(screen.getByText('이메일을 입력하세요')).toBeInTheDocument();
});

test('올바른 입력 시 제출 성공', async () => {
  const onSubmit = jest.fn();
  render(<SignupForm onSubmit={onSubmit} />);

  await userEvent.type(screen.getByLabelText('이메일'), 'user@example.com');
  await userEvent.type(screen.getByLabelText('비밀번호'), 'test1234');
  await userEvent.click(screen.getByRole('button', { name: '가입' }));

  expect(onSubmit).toHaveBeenCalledWith({
    email: 'user@example.com',
    password: 'test1234',
  });
});
```

**테스트 핵심 원칙:**
- `getByRole`, `getByLabelText` 등 **접근성 기반 쿼리** 우선 사용
- `userEvent`로 실제 사용자 행동 시뮬레이션
- 구현 세부사항(상태, ref)이 아닌 **화면에 보이는 결과**를 검증

---

## 체크리스트

- [ ] 제어/비제어 컴포넌트의 차이와 각각의 사용 시점을 설명할 수 있는가?
- [ ] `value` + `onChange` 없이 `value`만 설정하면 어떤 문제가 생기는지 아는가?
- [ ] React Hook Form의 동작 원리(비제어 기반)를 이해하는가?
- [ ] 유효성 검사 시점(onChange/onBlur/onSubmit)별 장단점을 구분하는가?
- [ ] React Testing Library로 폼을 테스트하는 기본 패턴을 알고 있는가?

---

## 면접 질문 & 답변

### Q1. 제어 컴포넌트와 비제어 컴포넌트의 차이점과 각각의 사용 시점을 설명해주세요.

**제어 컴포넌트**는 React 상태(`value` + `onChange`)가 입력값의 단일 진실 공급원이 됩니다. 매 입력마다 상태가 업데이트되고 리렌더링이 발생합니다. **비제어 컴포넌트**는 DOM 자체가 값을 관리하며, `ref`로 필요할 때 값을 읽습니다. 제어 컴포넌트는 실시간 검증, 입력값 변환(전화번호 포맷팅 등), 조건부 버튼 활성화 등 입력값에 즉각 반응해야 할 때 사용합니다. 비제어 컴포넌트는 파일 업로드(`<input type="file">`은 비제어만 가능), 단순한 폼, 또는 서드파티 라이브러리 통합 시 사용합니다. 대부분의 경우 제어 컴포넌트가 권장됩니다.

### Q2. React Hook Form은 어떤 원리로 동작하고, 왜 성능이 좋은가요?

React Hook Form은 **비제어 컴포넌트 기반**으로 동작합니다. `register` 함수가 `ref`를 등록하여 DOM에서 직접 값을 읽으므로, 매 키 입력마다 리렌더링이 발생하지 않습니다. 리렌더링은 에러 상태가 변경될 때 등 필요한 시점에만 발생합니다. 반면 제어 컴포넌트 방식의 폼 라이브러리(예: Formik)는 매 입력마다 상태를 업데이트하므로 필드가 많은 폼에서 성능 차이가 큽니다. React Hook Form은 비제어의 성능 이점을 유지하면서도 선언적 유효성 검사, 에러 메시지 관리 등 제어 컴포넌트의 편의성을 제공합니다.

### Q3. 폼 유효성 검사 시점(onChange, onBlur, onSubmit)별 장단점은 무엇인가요?

**onChange**(매 입력마다 검증)는 즉각적인 피드백을 제공하지만, 사용자가 아직 입력 중인데 에러를 표시하면 UX가 나빠질 수 있습니다. **onBlur**(포커스 이탈 시 검증)는 입력을 방해하지 않으면서 필드 단위로 피드백을 주지만, 제출 전까지 에러를 모르는 필드가 있을 수 있습니다. **onSubmit**(제출 시 일괄 검증)은 구현이 간단하지만, 사용자가 모든 필드를 채운 후에야 에러를 알게 됩니다. 실무에서는 **하이브리드 전략**이 가장 좋습니다: 처음에는 onSubmit으로 검증하고, 에러가 발생한 필드는 이후 onChange로 실시간 검증하여 수정 즉시 에러가 사라지게 합니다.

---

## 핵심 질문에 대한 답변

> **제어 vs 비제어 컴포넌트 선택 기준**

제어 컴포넌트와 비제어 컴포넌트의 선택은 **"React가 입력값을 알아야 하는가"**라는 질문으로 판단합니다.

**제어 컴포넌트를 선택하는 경우:**
- **실시간 검증이 필요할 때**: 이메일 형식 검사, 비밀번호 강도 표시 등 매 입력마다 피드백을 줘야 하는 경우입니다. React 상태에 값이 있으므로 즉시 검증 로직을 실행할 수 있습니다.
- **입력값 변환/마스킹이 필요할 때**: 전화번호 자동 포맷팅(`010-1234-5678`), 금액에 콤마 삽입, 대문자 강제 변환 등 입력값을 가공해야 하는 경우입니다.
- **다른 UI와 동기화해야 할 때**: 검색 입력과 필터링된 결과 목록, 입력 미리보기 등 입력값이 다른 컴포넌트에 즉시 반영되어야 하는 경우입니다.
- **조건부 UI 제어가 필요할 때**: 필수 필드가 모두 채워져야 제출 버튼이 활성화되는 등의 경우입니다.

**비제어 컴포넌트를 선택하는 경우:**
- **파일 업로드**: `<input type="file">`은 보안상 프로그래밍적으로 값을 설정할 수 없어 비제어만 가능합니다.
- **단순한 폼**: 제출 시점에만 값이 필요하고 실시간 검증이 불필요한 경우, 비제어가 코드가 간결합니다.
- **성능이 중요한 대규모 폼**: 수십 개의 필드가 있는 폼에서 매 키 입력마다 리렌더링이 발생하면 성능 문제가 생길 수 있습니다. 비제어 방식은 리렌더링이 없습니다.
- **서드파티 라이브러리 통합**: React 외부의 DOM 조작 라이브러리와 통합할 때 `ref`로 직접 접근하는 것이 자연스럽습니다.

**실무 권장사항**: 대부분의 폼은 제어 컴포넌트로 시작하되, 필드가 많아 성능이 문제되면 React Hook Form 같은 비제어 기반 라이브러리를 도입합니다. React Hook Form은 비제어의 성능과 제어의 편의성을 모두 제공하므로 실무에서 가장 많이 사용됩니다.