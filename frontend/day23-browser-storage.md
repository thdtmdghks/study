# Day 23: 브라우저 스토리지 — Cookie, LocalStorage, SessionStorage, IndexedDB

## 핵심 질문
> **각 스토리지의 특성과 적합한 사용 사례는?**

---

## 1. Cookie

HTTP 쿠키는 서버와 브라우저 간 상태를 유지하기 위한 가장 오래된 저장 메커니즘이다.

### 1-1. 기본 사용

```js
// 쿠키 설정
document.cookie = "username=kiro; path=/; max-age=3600";

// 쿠키 읽기 (모든 쿠키가 하나의 문자열로 반환)
console.log(document.cookie); // "username=kiro; theme=dark"

// 쿠키 삭제 (만료일을 과거로 설정)
document.cookie = "username=; max-age=0";
```

### 1-2. 주요 속성

| 속성 | 설명 |
|------|------|
| `HttpOnly` | JavaScript에서 접근 불가 (`document.cookie`로 읽기 불가). XSS 방어 |
| `Secure` | HTTPS 연결에서만 전송 |
| `SameSite` | CSRF 방어. `Strict`(같은 사이트만), `Lax`(기본값, 탑레벨 네비게이션 허용), `None`(크로스 사이트, Secure 필수) |
| `Path` | 쿠키가 전송될 URL 경로 |
| `Domain` | 쿠키가 전송될 도메인 (서브도메인 포함 가능) |
| `Expires` / `Max-Age` | 만료 시점. 없으면 세션 쿠키(브라우저 종료 시 삭제) |

### 1-3. 특징

- **크기 제한**: 쿠키당 약 4KB, 도메인당 약 20~50개
- **서버 전송**: 매 HTTP 요청마다 `Cookie` 헤더에 자동 포함 → 불필요한 데이터는 쿠키에 저장하지 말 것
- **용도**: 인증 토큰, 세션 ID, 사용자 설정(서버가 알아야 하는 것)

```
// HTTP 요청 시 자동 전송
GET /api/data HTTP/1.1
Cookie: session_id=abc123; theme=dark
```

---

## 2. LocalStorage

### 2-1. 기본 사용

```js
// 저장
localStorage.setItem("theme", "dark");
localStorage.setItem("user", JSON.stringify({ name: "Kiro" }));

// 읽기
const theme = localStorage.getItem("theme"); // "dark"
const user = JSON.parse(localStorage.getItem("user"));

// 삭제
localStorage.removeItem("theme");

// 전체 삭제
localStorage.clear();
```

### 2-2. 특징

- **용량**: 약 5~10MB (브라우저마다 다름)
- **동기 API**: 메인 스레드를 블로킹한다 → 대용량 데이터에 부적합
- **같은 오리진**: 프로토콜 + 도메인 + 포트가 같은 모든 탭/창에서 공유
- **만료 없음**: 명시적으로 삭제하지 않으면 영구 보존
- **문자열만**: 모든 값은 문자열로 저장 → 객체는 `JSON.stringify()` 필요
- **서버 전송 안 됨**: HTTP 요청에 포함되지 않음

### 2-3. storage 이벤트

같은 오리진의 **다른 탭**에서 변경이 발생하면 이벤트가 발생한다.

```js
window.addEventListener("storage", (e) => {
  console.log(e.key, e.oldValue, e.newValue);
});
```

---

## 3. SessionStorage

### 3-1. 기본 사용

API는 `localStorage`와 동일하다.

```js
sessionStorage.setItem("step", "3");
const step = sessionStorage.getItem("step");
```

### 3-2. 특징

- **탭 단위**: 같은 오리진이라도 탭마다 독립적인 저장소
- **탭 종료 시 삭제**: 탭을 닫으면 데이터 소멸
- **새로고침 유지**: 같은 탭 내에서 새로고침하면 데이터 유지
- **용도**: 폼 입력 임시 저장, 멀티스텝 위저드 상태, 탭별 UI 상태

---

## 4. IndexedDB

브라우저 내장 **비동기 NoSQL 데이터베이스**다.

### 4-1. 기본 사용

```js
// DB 열기
const request = indexedDB.open("MyDB", 1);

request.onupgradeneeded = (e) => {
  const db = e.target.result;
  const store = db.createObjectStore("users", { keyPath: "id" });
  store.createIndex("name", "name", { unique: false });
};

request.onsuccess = (e) => {
  const db = e.target.result;

  // 쓰기
  const tx = db.transaction("users", "readwrite");
  tx.objectStore("users").add({ id: 1, name: "Kiro", age: 25 });

  // 읽기
  const readTx = db.transaction("users", "readonly");
  const getReq = readTx.objectStore("users").get(1);
  getReq.onsuccess = () => console.log(getReq.result);
};
```

### 4-2. 특징

- **비동기**: 메인 스레드를 블로킹하지 않음
- **대용량**: 수백 MB ~ 디스크 용량의 일정 비율까지
- **트랜잭션 기반**: 데이터 무결성 보장
- **구조화된 데이터**: 객체를 직접 저장 (JSON.stringify 불필요)
- **인덱스**: 특정 필드로 빠른 검색 가능
- **용도**: 오프라인 앱 데이터, 대용량 캐시, 파일/Blob 저장

---

## 5. 비교표

| 특성 | Cookie | LocalStorage | SessionStorage | IndexedDB |
|------|--------|-------------|----------------|-----------|
| 용량 | ~4KB | ~5-10MB | ~5-10MB | 수백 MB+ |
| 만료 | 설정 가능 | 영구 | 탭 종료 시 | 영구 |
| 서버 전송 | 자동 전송 | X | X | X |
| API | 문자열 조작 | 동기 | 동기 | 비동기 |
| 범위 | 도메인+경로 | 오리진 | 오리진+탭 | 오리진 |
| 데이터 타입 | 문자열 | 문자열 | 문자열 | 구조화된 객체 |
| Web Worker 접근 | X | X | X | O |

---

## 6. 보안 고려사항

### 6-1. XSS 공격

```
⚠️ LocalStorage, SessionStorage, Cookie(HttpOnly 아닌 경우)는
   XSS 공격으로 JavaScript를 통해 탈취될 수 있다.
```

- **인증 토큰**: `HttpOnly` + `Secure` + `SameSite` 쿠키에 저장
- **민감하지 않은 데이터**: LocalStorage 사용 가능 (테마, 언어 설정 등)

### 6-2. 저장소별 보안 권장사항

| 데이터 | 권장 저장소 | 이유 |
|--------|------------|------|
| 세션/인증 토큰 | HttpOnly Cookie | JS 접근 불가, XSS 방어 |
| CSRF 토큰 | 메타 태그 또는 JS 변수 | 요청 시 헤더에 포함 |
| 사용자 설정 (테마 등) | LocalStorage | 영구 보존, 서버 전송 불필요 |
| 폼 임시 데이터 | SessionStorage | 탭 종료 시 자동 삭제 |
| 오프라인 앱 데이터 | IndexedDB | 대용량, 구조화된 데이터 |

### 6-3. 주의사항

```js
// ❌ 절대 하지 말 것
localStorage.setItem("token", "eyJhbGciOiJIUzI1NiIs...");

// ✅ 인증 토큰은 HttpOnly 쿠키로 (서버에서 설정)
// Set-Cookie: token=eyJ...; HttpOnly; Secure; SameSite=Strict
```

---

## 핵심 정리

| 개념 | 요약 |
|------|------|
| Cookie | 서버 전송 O, 4KB, HttpOnly/Secure/SameSite로 보안 강화 |
| LocalStorage | 영구, 동기, 5MB, 같은 오리진 공유 |
| SessionStorage | 탭 단위, 탭 종료 시 삭제 |
| IndexedDB | 비동기, 대용량, 트랜잭션, 구조화된 데이터 |
| 보안 원칙 | 인증 토큰은 HttpOnly 쿠키, 민감 데이터는 클라이언트에 저장하지 않기 |

---

## 실습 과제

1. LocalStorage로 다크모드 설정을 저장/복원하는 토글 구현하기
2. IndexedDB에 할 일 목록을 CRUD하는 간단한 앱 만들기
3. `storage` 이벤트를 활용해 탭 간 데이터 동기화 구현하기

---

## 면접 질문 & 답변

### Q1. Cookie와 localStorage의 차이점을 설명해주세요.

가장 큰 차이는 **서버 전송 여부**입니다. Cookie는 매 HTTP 요청마다 `Cookie` 헤더에 자동으로 포함되어 서버로 전송되지만, localStorage는 클라이언트에서만 접근 가능하고 서버로 전송되지 않습니다. 용량도 다른데, Cookie는 약 4KB로 제한되고 localStorage는 약 5~10MB입니다. Cookie는 `Expires`/`Max-Age`로 만료를 설정할 수 있지만, localStorage는 명시적으로 삭제하지 않으면 영구 보존됩니다. 따라서 서버가 알아야 하는 데이터(세션 ID, 인증 토큰)는 Cookie에, 클라이언트에서만 필요한 데이터(테마, 언어 설정)는 localStorage에 저장합니다.

### Q2. 인증 토큰을 localStorage에 저장하면 안 되는 이유는 무엇인가요?

localStorage는 JavaScript로 자유롭게 접근할 수 있기 때문에 **XSS(Cross-Site Scripting) 공격에 취약**합니다. 공격자가 악성 스크립트를 주입하면 `localStorage.getItem('token')`으로 토큰을 탈취할 수 있습니다. 대신 인증 토큰은 `HttpOnly` + `Secure` + `SameSite` 속성이 설정된 Cookie에 저장해야 합니다. `HttpOnly`는 JavaScript에서 `document.cookie`로 접근하는 것을 차단하고, `Secure`는 HTTPS에서만 전송되게 하며, `SameSite`는 CSRF 공격을 방어합니다.

### Q3. sessionStorage와 localStorage의 차이점과 각각의 적합한 사용 사례를 말씀해주세요.

두 API의 사용법은 동일하지만 **범위와 수명**이 다릅니다. localStorage는 같은 오리진의 모든 탭/창에서 공유되고 영구 보존되지만, sessionStorage는 **탭 단위로 독립적**이며 탭을 닫으면 삭제됩니다(같은 탭 내 새로고침은 유지). localStorage는 다크모드 설정, 언어 선호 등 영구적으로 유지해야 하는 사용자 설정에 적합합니다. sessionStorage는 멀티스텝 폼의 임시 데이터, 탭별 UI 상태처럼 탭 종료 시 자동으로 사라져야 하는 데이터에 적합합니다.

---

## 핵심 질문에 대한 답변

> **각 스토리지의 특성과 적합한 사용 사례**

브라우저에는 Cookie, localStorage, sessionStorage, IndexedDB 네 가지 주요 저장소가 있으며, 각각 고유한 특성과 적합한 사용 사례가 있습니다.

**Cookie**는 유일하게 매 HTTP 요청마다 서버로 자동 전송되는 저장소입니다. 약 4KB의 작은 용량 제한이 있지만, `HttpOnly`, `Secure`, `SameSite` 등 보안 속성을 통해 XSS와 CSRF 공격을 방어할 수 있습니다. 적합한 사용 사례는 세션 ID, 인증 토큰 등 서버가 매 요청마다 확인해야 하는 데이터입니다. 불필요한 데이터를 Cookie에 저장하면 매 요청의 헤더 크기가 증가하므로 주의해야 합니다.

**localStorage**는 약 5~10MB 용량으로, 같은 오리진(프로토콜+도메인+포트)의 모든 탭에서 공유되며 명시적으로 삭제하지 않으면 영구 보존됩니다. 동기 API이므로 대용량 데이터 읽기/쓰기 시 메인 스레드를 블로킹할 수 있습니다. 적합한 사용 사례는 테마 설정, 언어 선호, 장바구니 등 영구적이고 서버 전송이 불필요한 클라이언트 데이터입니다. `storage` 이벤트를 통해 다른 탭에서의 변경을 감지할 수 있어 탭 간 동기화에도 활용됩니다.

**sessionStorage**는 localStorage와 동일한 API를 가지지만, **탭 단위로 독립적**이고 탭을 닫으면 데이터가 삭제됩니다. 같은 탭 내에서 새로고침하면 데이터가 유지됩니다. 적합한 사용 사례는 멀티스텝 위저드의 진행 상태, 폼 입력 임시 저장, 탭별 필터/정렬 상태 등 탭 종료 시 자연스럽게 사라져야 하는 데이터입니다.

**IndexedDB**는 브라우저 내장 비동기 NoSQL 데이터베이스로, 수백 MB 이상의 대용량 구조화된 데이터를 저장할 수 있습니다. 트랜잭션 기반으로 데이터 무결성을 보장하고, 인덱스를 통한 빠른 검색이 가능하며, Web Worker에서도 접근할 수 있습니다. 적합한 사용 사례는 오프라인 앱 데이터, 대용량 캐시, 파일/Blob 저장 등입니다.

선택 기준을 정리하면: 서버가 알아야 하는 인증 정보는 **HttpOnly Cookie**, 영구적인 클라이언트 설정은 **localStorage**, 탭 단위 임시 데이터는 **sessionStorage**, 대용량 구조화 데이터는 **IndexedDB**를 사용합니다. 보안 원칙으로, 민감한 데이터는 클라이언트 저장소에 평문으로 저장하지 않아야 합니다.