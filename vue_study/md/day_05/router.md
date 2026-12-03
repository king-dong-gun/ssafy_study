### 1. Routing

> 네트워크에서 경로를 선택하는 프로세스이다.
>
- 사용자가 접속한 URL 주소에 따라 알맞은 페이지(컴포넌트)를 보여준다.
- `/` 주소는 Home 컴포넌트로, `/about` 주소는 About 컴포넌트로 연결하는 식으로 미리 정해 둔 경로에 따라 보여줄 내용을 결정한다.

#### SSR에서의 Routing

- 라우팅을 **서버**가 수행한다.
- 서버는 사용자가 방문한 URL 경로를 보고 응답을 보낸다.
- 링크를 클릭하면 브라우저가 서버로부터 HTML을 받아 **페이지 전체를 다시 로드**한다.
- Django에서 `urls.py`에 경로를 작성하고 경로마다 view 함수를 연결했던 방식이 바로 SSR 라우팅이다.

![](https://velog.velcdn.com/images/king-dong-gun/post/f7159716-a703-4cf1-8a94-d7de3659565d/image.png)


#### CSR에서의 Routing

- 라우팅을 **클라이언트(브라우저)**가 수행한다.
- 클라이언트 측 JavaScript가 새 데이터를 동적으로 가져오며, 페이지 전체를 다시 로드하지 않는다.
- 최초 요청 때만 HTML을 받고, 이후에는 Ajax로 JSON 데이터만 주고받는다.

![](https://velog.velcdn.com/images/king-dong-gun/post/52d74588-8339-4cfa-91ff-9b39309a6553/image.png)


#### SPA에 Routing이 없을 때 생기는 문제

- 페이지는 하나이므로 URL로 페이지 변화를 감지할 수 없다.
- 페이지가 지금 무엇을 렌더링하고 있는지 상태를 알 수 없다.
    - URL이 1개라 새로고침하면 처음 페이지로 돌아간다.
    - 링크를 공유해도 첫 페이지만 공유된다.
- 브라우저의 뒤로 가기 기능을 쓸 수 없다.
- 그래서 페이지는 1개여도 **주소에 따라 여러 컴포넌트를 새로 렌더링**해서 **여러 페이지를 쓰는 것처럼** 보여야 한다.

| 구분 | SSR (Django) | CSR (Vue) |
| --- | --- | --- |
| 라우팅 위치 | 서버 | 클라이언트(브라우저) |
| 페이지 이동 시 | 새 HTML로 전체 페이지 다시 로드 | 필요한 컴포넌트만 교체 |
| 경로 설정 파일 | `urls.py` | `router/index.js` |

---

### 2. Vue Router

> Vue.js의 공식 라우팅 라이브러리이다.
>
- Vue로 만든 SPA에서 페이지 이동 기능을 구현할 때 사용한다.
- URL 경로마다 보여줄 컴포넌트를 정의해 두면 Vue Router가 둘을 연결한다.
- 핵심 컴포넌트는 두 가지다.
    1. **RouterLink**: 새로고침 없이 페이지를 이동하는 링크
    2. **RouterView**: 현재 URL에 맞는 컴포넌트가 그려지는 자리

#### 프로젝트 생성 시 Router 추가

- `npm create vue@latest`로 프로젝트를 만들 때 기능 선택(Select features)에서 Router를 space로 체크한다.
    - enter만 누르면 Router 없이 생성된다.
- 마지막 질문(Skip all example code)은 No를 선택한다.
    - 생성된 라우터 예시 코드를 분석하기 위해서다.

![](https://velog.velcdn.com/images/king-dong-gun/post/365760ac-2391-449e-90b8-9977f9233c0e/image.png)


#### Router 추가 후 프로젝트 구조 변화

1. **`App.vue` 코드 변화**
2. **`router` 폴더 생성**
3. **`views` 폴더 생성**
4. **`main.js` 변화**
    - `app.use(router)`로 앱에 라우터 플러그인을 등록한다.

![](https://velog.velcdn.com/images/king-dong-gun/post/0fa5f0b9-8093-497a-81f0-ec2de397f0ba/image.png)


#### RouterLink

- 페이지를 다시 로드하지 않고 URL을 바꾸며, URL 생성과 관련 로직을 처리한다.
- HTML의 `<a>` 태그로 렌더링된다.

#### RouterView

- RouterLink URL에 해당하는 컴포넌트를 표시한다.
- 원하는 곳에 배치해서 컴포넌트를 레이아웃에 표시할 수 있다.

```html
<!-- App.vue -->
<template>
  <header>
    <nav>
      <!-- ① 이동 링크 -->
      <RouterLink to="/">Home</RouterLink>
      <RouterLink to="/about">About</RouterLink>
    </nav>
  </header>

  <!-- ② 현재 주소에 맞는 컴포넌트가 그려지는 자리 -->
  <RouterView />
</template>
```

> RouterView는 **TV 화면**, RouterLink는 **리모컨 채널 버튼**이다.
버튼을 누르면 TV를 새로 사지 않고 화면 속 프로그램(컴포넌트)만 바뀐다.
>

![](https://velog.velcdn.com/images/king-dong-gun/post/1b784925-1912-41ae-b6ab-02e9ec8f4cf5/image.png)


#### router/index.js

- 라우팅 관련 정보와 설정을 작성하는 곳이다.
- 사이트 여러 페이지의 주소 목록(`/`, `/home`, ...)을 작성한다.
- 특정 주소로 접속했을 때 어떤 컴포넌트(페이지 화면)를 보여줄지 연결한다.
- TV 채널 편성표처럼 각 채널(주소)에 어떤 프로그램(컴포넌트)을 띄울지 정해 둔 목록이다.
- 규모가 작으면 `index.js` 하나로 충분하고, 규모가 커지면 기능별로 경로를 나눠 관리한 뒤 `index.js`에서 합친다.

#### views

- RouterView 위치에 렌더링할 컴포넌트를 두는 폴더다.
- 기능은 `components` 폴더와 다르지 않고, **분류의 의미**로 나눈 것이다.
- 일반 컴포넌트와 구분하기 위해 이름을 `View`로 끝내는 것을 권장한다. (`HomeView`, `AboutView`)

| 폴더 | 들어가는 컴포넌트 |
| --- | --- |
| `views` | 주소와 연결되어 RouterView에 렌더링되는 페이지 |
| `components` | 페이지 안에서 쓰이는 재사용 컴포넌트 |

---

### 3. Basic Routing

> `index.js`에 정의한 경로와 RouterLink, RouterView를 연결하는 가장 기본적인 라우팅이다.
>

#### 작동 원리

1. **`index.js`에 라우터 설정 작성** (주소, 이름, 컴포넌트)
2. **RouterLink의 `to` 속성에 `index.js`에서 정의한 주소 값 작성**
3. **RouterLink를 클릭하면 경로와 일치하는 컴포넌트가 RouterView에 렌더링**

```jsx
// index.js
const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    {
      path: '/',          // 주소
      name: 'home',       // 이름
      component: HomeView // 보여줄 컴포넌트
    },
  ]
})
```

#### createWebHistory

- `/about`처럼 `#` 없이 깔끔한 주소를 사용한다. (HTML5 History API)
- 개발 서버(Vite)는 알아서 처리하지만, 실제 배포 서버에서는 `/about`에서 새로고침하면 404가 날 수 있다.
    - 서버에서 모든 경로를 `index.html`로 보내는 설정이 필요하다.

#### 활성 링크 클래스

- RouterLink는 현재 주소와 맞으면 클래스를 자동으로 붙인다.
    - `router-link-active`: 현재 경로를 포함할 때
    - `router-link-exact-active`: 정확히 일치할 때
- `App.vue` `<style>`의 `nav a.router-link-exact-active`가 현재 메뉴를 강조하는 원리다.

**흐름 요약**: `index.js`에 경로 등록 → RouterLink 클릭 → 경로와 일치하는 컴포넌트 탐색 → RouterView에 렌더링

---

### 4. Named Routes

> 경로 대신 이름으로 라우트를 연결하는 방식이다.
>
- 기존 방식은 `index.js`의 path를 RouterLink에 그대로 쓴다.
    - URL 경로를 바꾸면 그 경로를 쓴 모든 파일을 일일이 찾아 고쳐야 해서 유지보수가 어렵다.
- `index.js`의 `name` 속성에 경로 이름을 지정한다.
- RouterLink에 `v-bind`(`:`)로 `to` props 객체를 넘겨 이름으로 연결한다.
- URL을 하드 코딩하지 않아도 되고 오타도 막을 수 있다.
- Django에서 `{% url 'articles:index' %}`처럼 URL 이름으로 링크를 걸었던 것과 같은 개념이다.

```html
<!-- App.vue -->
<!-- ❌ 경로 직접 사용 -->
<RouterLink to="/about">About</RouterLink>

<!-- ⭕ 이름 사용 -->
<RouterLink :to="{ name: 'about' }">About</RouterLink>
```

| 구분 | 경로 사용 | 이름 사용 |
| --- | --- | --- |
| 작성 | `to="/about"` | `:to="{ name: 'about' }"` |
| 경로 변경 시 | 사용한 곳 전부 수정 | `index.js`의 path만 수정 |

---

### 5. Dynamic Route Matching

> URL의 일부를 변수로 사용해 경로를 동적으로 매칭하는 기능이다.
>
- `/user/1`, `/user/2`처럼 패턴은 같고 ID만 다른 여러 URL을 하나의 라우트로 처리한다.
- 수백 개의 상품 상세 페이지나 사용자 프로필 페이지를 각각 만들 필요 없이 컴포넌트 하나를 재사용한다.
- Django의 `<int:pk>` 같은 Variable Routing과 같은 역할이다.

#### 작동 원리

1. **`views` 폴더에 UserView 컴포넌트 작성**
2. **`index.js`에 매개변수를 콜론(`:`)으로 표기해 라우트 등록**
3. **RouterLink의 `params` 객체로 값 전달**
    - `params` 객체의 key 이름과 `index.js`에서 지정한 매개변수 이름이 같아야 한다.
4. **컴포넌트에서 `$route.params`로 값 참조**

```jsx
// index.js
{
  path: '/user/:id', // ① 콜론으로 매개변수 표기
  name: 'user',
  component: UserView
}
```

```html
<!-- App.vue -->
<script setup>
import { ref } from 'vue'
const userId = ref(1)
</script>

<!-- ② key 이름(id)이 index.js의 :id와 같아야 함 -->
<RouterLink :to="{ name: 'user', params: { id: userId } }">User</RouterLink>
```

#### 매개변수 사용 위치

| 위치 | 사용법 |
| --- | --- |
| 템플릿 | `{{ $route.params.id }}` |
| 스크립트 | `useRoute()`로 `route` 객체를 가져와 `route.params.id` |

```html
<!-- UserView.vue -->
<script setup>
import { ref } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const userId = ref(route.params.id)
</script>

<template>
  <h2>{{ userId }}번 User 페이지</h2>
</template>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/5f61273d-6137-4c64-bb4e-e65f3db3ca38/image.png)


- `ref()`에 넣으면 지금 값만 복사되므로 URL이 바뀌어도 값이 그대로 남는다. (In-component Guard에서 해결)

---

### 6. Nested Routes

> 특정 페이지(부모)의 레이아웃은 유지한 채 안쪽 일부 영역만 다른 내용으로 교체하는 라우팅이다.
>
- 애플리케이션 UI는 여러 레벨로 중첩된 컴포넌트로 구성되기도 한다.
- 이때 URL도 중첩된 컴포넌트 구조에 맞춰 표현할 수 있다.
- '사용자' 페이지의 사이드바는 그대로 두고, 본문 영역만 '프로필', '게시글 목록' 등으로 바꾸는 대시보드형 UI에 유용하다.

> 연극 무대(User)는 그대로 두고 무대 위 소품(Profile, Posts)만 바꿔 다는 것과 같다.
>

![](https://velog.velcdn.com/images/king-dong-gun/post/04b71446-87d3-41a2-8645-7609cf7d22b9/image.png)


#### 작동 원리

1. **중첩으로 쓸 컴포넌트 작성** (`UserProfile`, `UserPosts`)
2. **`children` 옵션으로 중첩 라우트 등록**
    - `children`은 배열이라 필요한 만큼 중첩 관계를 표현할 수 있다.
3. **부모 컴포넌트(UserView)에 RouterLink와 RouterView 작성**
    - params를 생략하면 현재 route의 params(`:id`)를 그대로 사용한다.

```jsx
// index.js
{
  path: '/user/:id',
  component: UserView,
  children: [
    // ① 빈 경로: /user/:id 접속 시 바로 UserProfile 표시
    { path: '', name: 'user', component: UserProfile },
    // ② UserView의 <RouterView> 안에 렌더링
    { path: 'profile', name: 'userProfile', component: UserProfile },
    { path: 'posts', name: 'userPosts', component: UserPosts }
  ]
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/7da5d15e-4742-4ae2-9a0c-3b7eb8e25152/image.png)


#### 주의사항

- 중첩된 Named Routes는 일반적으로 **하위 경로에만 이름을 지정**한다.
    - 상위 경로에 이름을 두면 그 이름으로 이동했을 때 빈 경로(`''`) 자식이 렌더링되지 않는다.
- 컴포넌트 간 부모-자식 관계가 아니라 **URL의 중첩 관계를 표현**하는 관점으로 본다.
- 자식 라우트의 path는 `/` 없이 작성해야 부모 경로 뒤에 자동으로 붙는다.
- 부모 라우트의 파라미터(`:id`)는 자식 컴포넌트에서도 바로 쓸 수 있다.

---

### 7. Programmatic Navigation

> RouterLink 대신 JavaScript 코드로 페이지를 이동시키는 기능이다.
>
- router 인스턴스 메서드로 RouterLink가 `<a>` 태그를 만드는 것과 같은 내비게이션 작업을 코드로 수행한다.
- 버튼 클릭 후 로직 처리, 로그인 성공 후 이동처럼 링크로는 표현하기 어려운 상황에 사용한다.
- Django view 함수에서 `redirect()`로 다른 페이지로 보냈던 것과 비슷하다.

#### router.push()

- 다른 URL로 이동하는 메서드다.
- 새 항목을 history stack에 push하므로 뒤로 가기를 누르면 이전 URL로 돌아간다.
- RouterLink를 클릭하면 내부적으로 `router.push()`가 호출된다.

```html
<!-- UserView.vue -->
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
const goHome = function () {
  router.push({ name: 'home' })
}
</script>

<template>
  <button @click="goHome">홈으로!</button>
</template>
```

#### router.push()의 인자

```jsx
router.push('/user/1')                                // 문자열 경로
router.push({ path: '/user/1' })                      // path를 담은 객체
router.push({ name: 'user', params: { id: 1 } })      // 이름 + params
router.push({ name: 'about', query: { tab: 'info' } }) // query → /about?tab=info
```

#### router.replace()

- 현재 위치를 바꾸는 메서드다.
- history stack에 새 항목을 쌓지 않고 현재 기록을 교체한다.
- 이동 전 URL로 뒤로 갈 수 없다.
- 로그인 성공 후 이동, 결제 완료 페이지처럼 "다시 돌아오면 안 되는" 페이지에 사용한다.

| 선언적 표현 | 프로그래밍적 표현 |
| --- | --- |
| `<RouterLink :to="...">` | `router.push(...)` |
| `<RouterLink :to="..." replace>` | `router.replace(...)` |

#### push vs. replace

| 구분 | `push({ name: 'home' })` | `replace({ name: 'home' })` |
| --- | --- | --- |
| history | `/home` 기록을 새로 쌓음 | `/user/1` 자리를 `/home`으로 교체 |
| `/user/1`에서 이동 후 뒤로 가기 | `/user/1` | `/` (그 이전 페이지) |

![](https://velog.velcdn.com/images/king-dong-gun/post/dce031d3-cb4b-48d6-b629-323ce003626f/image.png)


---

### 8. route와 router

> route는 현재 경로 정보를 읽는 객체, router는 라우팅 전체를 제어하는 객체이다.
>

#### useRoute()와 route 객체

- 현재 활성화된 경로 정보를 담은 route 객체를 반환한다.
- 컴포넌트의 `setup` 함수나 `<script setup>` 최상단에서만 호출해야 한다.
- 현재 URL 상태를 보여주기만 하고, route 객체로 페이지 이동을 제어할 수는 없다.
- 읽기 전용이며 현재 URL, 파라미터, 쿼리, name, matched 된 라우트 정보 등을 담고 있다.
    - `route.params`, `route.query`, `route.name`으로 현재 페이지 상태를 확인한다.
- 반응형이라 URL이 바뀌면 route 객체도 자동으로 바뀐다.
    - 템플릿에서 `route.params.id`를 참조하면 URL의 id가 바뀔 때 값이 자동으로 반영된다.

#### useRouter()와 router 객체

- 라우터 인스턴스인 router 객체를 반환한다.
- 애플리케이션 전체 라우팅 로직을 제어하는 핵심 객체다.
- `router.push()`, `router.replace()`로 라우트를 프로그래밍적으로 바꾼다.
- 내비게이션 가드 등록, 히스토리 제어 같은 기능도 사용한다.

> route는 **식당 테이블 번호표**, router는 **식당 직원**이다.
번호표를 보면 지금 몇 번 테이블인지 알 수 있지만 번호표가 손님을 옮겨 주지는 않는다. 자리 이동은 직원이 담당한다.
>

| 구분 | `useRoute()`로 얻은 route | `useRouter()`로 얻은 router |
| --- | --- | --- |
| 개념 | 현재 경로(페이지) 정보 읽기용 | 전체 라우팅 관리용 인스턴스 |
| 역할 | 현재 상태 확인 | 경로 변경, 이동 |
| 주용도 | params, query, name 등 확인 | push, replace 등으로 라우트 변경 |
| 예제 | `route.params.id` 확인 | `router.push('/home')`로 이동 |

---

### 9. Navigation Guard

> Vue Router로 특정 URL에 접근할 때 다른 URL로 redirect하거나 이동을 취소해 내비게이션을 보호하는 기능이다.
>
- 특정 URL로 이동하기 전이나 후에 실행된다.
- 라우트 전환 전후에 자동으로 실행되어 로그인 상태나 권한을 확인하고, 이동을 허용·취소하거나 다른 페이지로 보낸다.
- 로그인하지 않은 사용자가 '마이페이지'에 들어오려 하면 로그인 페이지로 보내는 식의 인증 로직에 쓴다.
- Django에서 `@login_required` 데코레이터로 view 접근을 막았던 것과 같은 역할을 클라이언트에서 한다.

#### 가드 종류

| 종류 | 적용 범위 | 작성 위치 |
| --- | --- | --- |
| Globally (전역 가드) | 애플리케이션 전역의 모든 라우트 전환 | `index.js` |
| Per-route (라우터 가드) | 특정 라우트 | `index.js`의 각 routes |
| In-component (컴포넌트 가드) | 특정 컴포넌트 내부 | 각 컴포넌트의 `<script>` |

#### 9-1. Globally Guard

> 애플리케이션 전역에서 동작하는 가드이다.
>
- 종류: `beforeEach()`, `beforeResolve()`, `afterEach()`

#### beforeEach()

- 다른 URL로 이동하기 직전에 실행되는 함수다. (Global Before Guards)
- 콜백 함수는 2개의 인자를 받는다.
    - `to`: 이동할 URL 정보가 담긴 Route 객체
    - `from`: 현재 URL 정보가 담긴 Route 객체
- 선택적으로 다음 값 중 하나를 반환한다.
    1. **`false`**
        - 현재 내비게이션을 취소한다.
        - 브라우저 URL이 바뀐 경우(직접 입력하거나 뒤로 가기) `from` 경로의 URL로 되돌린다.
    2. **Route Location**
        - `router.push()`처럼 경로 위치를 넘겨 다른 위치로 redirect한다.
    - `return`이 없으면 자동으로 `to` 객체로 이동한다.

```jsx
// index.js
router.beforeEach((to, from) => {
  const isAuthenticated = false

  // ① 로그인 안 됨 + ② 이동할 곳이 login이 아니면 → login으로 redirect
  if (!isAuthenticated && to.name !== 'login') {
    console.log('로그인이 필요합니다.')
    return { name: 'login' }
  }
})
```

- ②번 조건이 없으면 login으로 가는 이동도 다시 막혀 무한 redirect가 되고, Vue Router가 경고 후 이동을 중단한다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/c972ff49-e798-4dae-a5c2-59d01a65f622/image.png)


#### beforeResolve()

- `beforeEach`와 모든 컴포넌트 가드가 실행된 뒤, 내비게이션이 확정되기 직전에 호출된다.
- 비동기 컴포넌트가 로드되고 모든 가드를 통과한 상태에서 마지막으로 확인할 때 쓴다.
- 페이지 진입 전에 사용자 권한 관련 데이터를 미리 가져오는 작업 등에 사용한다.
- 사용 빈도는 `beforeEach`보다 낮다.

#### afterEach()

- 내비게이션이 **확정된 직후** 호출된다. (화면 갱신은 그 다음)
- 이동이 이미 끝난 상태라 내비게이션을 중단하거나 바꿀 수 없다.
- 페이지 이동 기록 로깅, 페이지에 맞춰 `document.title`을 바꾸는 등의 **후처리 작업**에 적합하다.

#### 9-2. Per-route Guard

> 특정 라우트에 진입할 때만 실행되도록 라우트 설정 객체에 직접 정의하는 가드이다.
>
- 주로 `beforeEnter` 가드를 쓴다.
- URL의 매개변수나 쿼리 값만 바뀔 때는 실행되지 않고, **다른 URL에서 들어올 때만** 실행된다.

```jsx
// index.js
const isAuthenticated = true

{
  path: '/login',
  name: 'login',
  component: LoginView,
  // 이미 로그인한 상태면 LoginView 진입을 막고 home으로
  beforeEnter: (to, from) => {
    if (isAuthenticated === true) {
      console.log('이미 로그인 상태입니다.')
      return { name: 'home' }
    }
  }
}
```

- 지금은 `isAuthenticated`를 상수로 두었지만, 실제로는 Pinia store에 저장된 토큰 유무로 판단한다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/0206e4f3-06ed-4c06-a8ec-2e8ed6059291/image.png)


#### 9-3. In-component Guard

> 특정 컴포넌트 안에서만 동작하는 가드이다.
>

| 가드 | 실행 시점 | 용도 |
| --- | --- | --- |
| `onBeforeRouteLeave()` | 현재 라우트에서 다른 라우트로 이동하기 전 | 페이지를 떠나는 동작 처리 |
| `onBeforeRouteUpdate()` | 렌더링된 컴포넌트가 같은 라우트 안에서 업데이트되기 전 | 라우트 업데이트 시 추가 로직 처리 |

#### onBeforeRouteLeave()

```html
<!-- UserView.vue -->
<script setup>
import { onBeforeRouteLeave } from 'vue-router'

onBeforeRouteLeave((to, from) => {
  const answer = window.confirm('정말 떠나실 건가요?')
  if (answer === false) {
    return false // 취소 누르면 이동 중단
  }
})
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/2750b8e3-feec-4204-81a2-bc75cbe14d4e/image.png)


#### onBeforeRouteUpdate()

- `/user/1` → `/user/100`처럼 같은 라우트 안에서 바뀌는 경우에 사용한다.
- 같은 라우트 안에서 이동하면 컴포넌트를 새로 만들지 않고 **재사용**한다.
    - `setup` 코드가 다시 실행되지 않아 처음에 복사해 둔 `userId`는 그대로 1로 남는다.

```jsx
// UserView.vue
import { onBeforeRouteUpdate } from 'vue-router'

const routeUpdate = function () {
  router.push({ name: 'user', params: { id: 100 } })
}

// ⭕ 업데이트 직전에 userId를 새 값으로 갱신
onBeforeRouteUpdate((to, from) => {
  userId.value = to.params.id
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/e5c6f89f-b468-4861-8d01-68bd57f3b4ae/image.png)


#### 바뀌는 route 값을 쓰는 3가지 방법

| 작성 방법 | `/user/1` → `/user/100` 이동 시 | 비고 |
| --- | --- | --- |
| `const userId = ref(route.params.id)` | 갱신 안 됨 (1 그대로) | 처음 값만 복사 → `onBeforeRouteUpdate`로 갱신 |
| 템플릿에서 `{{ route.params.id }}` | 자동 갱신 (100) | `route` 객체 자체가 반응형 |
| `const userId = computed(() => route.params.id)` | 자동 갱신 (100) | 스크립트에서 계산이 필요할 때 |
- `route` 객체는 반응형이지만, 값을 꺼내 다른 변수에 복사하는 순간 연결이 끊긴다.

#### Navigation Guard 실행 순서

`/user/1`에서 `/login`으로 이동할 때 순서는 다음과 같다.

1. **`onBeforeRouteLeave`** – 떠나는 컴포넌트
2. **`beforeEach`** – 전역
3. **`beforeEnter`** – 들어갈 route
4. **`beforeResolve`** – 전역, 확정 직전
5. **`afterEach`** – 이동 확정 후, 취소 불가
6. **화면 갱신(DOM)** – 새 컴포넌트 렌더링
- 1~4단계에서는 `return false`(취소)나 route 위치 반환(redirect)이 가능하다.
- 같은 route에서 params만 바뀌면 `beforeEnter` 대신 `onBeforeRouteUpdate`가 실행된다.

> 공연장 입장 과정과 같다.
객석을 떠날 때 직원이 확인하고(Leave) → 건물 정문 보안 검색(beforeEach) → 해당 공연장 입구 검표(beforeEnter) → 입장 직전 최종 확인(beforeResolve) → 입장 기록 작성(afterEach) → 자리에 앉아 공연 시작(화면 갱신)
>

**흐름 요약**: 떠나는 컴포넌트 가드 → 전역 → 라우트 → 확정 직전 → `afterEach` → 화면 갱신

---

### 10. 참고: Lazy Loading Routes

> 앱을 처음 열 때 모든 페이지 코드를 한 번에 받지 않고, 해당 경로에 처음 방문할 때 그 컴포넌트를 내려받는 방식이다.
>
- 모든 페이지를 처음부터 내려받으면 페이지가 많을수록 첫 화면이 늦게 뜬다.
- `component`를 `() => import()` 형태로 작성하면 해당 경로에 처음 방문할 때 별도 파일을 내려받는다.

```jsx
// index.js
{
  path: '/about',
  name: 'about',
  // 이 경로에 처음 방문할 때 AboutView 파일을 내려받음 (빌드 시 별도 파일로 분리)
  component: () => import('../views/AboutView.vue')
}
```

| 구분 | 일반 import | Lazy Loading |
| --- | --- | --- |
| 작성 | `import AboutView from '../views/AboutView.vue'` | `component: () => import('../views/AboutView.vue')` |
| 첫 접속 | 모든 페이지를 한 번에 다운로드 (`index.js` = Home + About + User + ...) | `index.js`(Home만) |
| `/about` 첫 방문 | 추가 다운로드 없음 | `AboutView-xxxx.js` 추가 다운로드 |
| 결과 | 페이지가 많을수록 첫 화면이 늦게 뜸 | 첫 화면이 가벼워짐 (이후 방문은 다시 받지 않음) |

> 이사할 때 가구를 한꺼번에 들이지 않고, 방을 처음 쓰는 날 그 방 가구만 배송받는 것과 같다.
>

![업로드중..](blob:https://velog.io/e3b95058-15ae-4a59-811a-f9291dec2d11)
