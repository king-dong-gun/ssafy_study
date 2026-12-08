## Vue with DRF 01 — CORS & Article CR

#### 1. 프로젝트 개요

> Vue와 DRF를 연결해 요청과 응답을 주고받는 하나의 웹 애플리케이션을 완성하는 프로젝트이다.
>
- 앞으로 진행할 내용은 **Vue와 DRF 간 기본 요청·응답 → 인증 시스템 → User 커스터마이징** 순서다.
- DRF(Django REST Framework)는 Django로 API 서버를 쉽게 만들도록 도와주는 도구다.
- 화려한 프로젝트가 목표가 아니다. 프론트엔드와 백엔드 사이의 요청·응답 과정과 그 과정에서 만나는 개념을 익히는 데 집중한다.

#### 스켈레톤 프로젝트 구성

| 구분 | DRF (`django-pjt`) | Vue (`vue-pjt`) |
| --- | --- | --- |
| 진행 방식 | 제공된 코드의 **주석을 해제**하며 진행 | 스켈레톤 위에 **직접 코드를 작성**하며 진행 |
| 패키지 | `requirements.txt`에 정리됨 | Router, Pinia 선택, `pinia-plugin-persistedstate` 등록됨 (axios는 직접 설치) |
| 주요 구성 | `Article` 모델, `ArticleListSerializer` / `ArticleSerializer`, `article_list` / `article_detail` view | `ArticleView`, `DetailView`, `CreateView`, `SignUpView`, `LogInView`, `ArticleList`, `ArticleListItem` |
| 실행 | `python manage.py runserver` | `npm run dev` |
- DRF 쪽에는 fixtures(`articles.json`)가 있다. migrate 후 `python manage.py loaddata articles.json`으로 초기 데이터를 넣는다.
- 서버를 실행한 뒤 `http://127.0.0.1:8000/api/v1/articles/`에 요청하면 전체 게시글이 JSON으로 응답된다.

![](https://velog.velcdn.com/images/king-dong-gun/post/f05197ed-4d95-43e5-970a-e09716159436/image.png)


---

#### 2. 게시글 목록 출력

> 서버 연결 전에 store의 임시 데이터로 게시글 목록 화면을 먼저 구성하는 단계다.
>
- 진행 순서는 다음과 같다.
    1. **router 등록**: `router/index.js`에서 `ArticleView`의 route(`path: '/'`) 주석을 해제한다.
    2. **RouterLink 작성**: `App.vue`에 `ArticleView`로 이동하는 링크를 추가한다.
    3. **컴포넌트 등록**: `ArticleView`에 `ArticleList` 컴포넌트를 등록한다.
    4. **임시 데이터 작성**: store에 `articles` 배열을 임시로 만든다.
    5. **목록 출력**: `ArticleList`에서 store의 `articles`를 참조하고, `v-for`로 순회하며 게시글 하나씩 props로 넘긴다.
    6. **props 정의**: `ArticleListItem`은 받은 `article` props를 정의해 화면에 출력한다.

```html
<!-- components/ArticleList.vue -->
<template>
  <div>
    <h3>Article List</h3>
    <!-- ① store의 articles 순회 → ② 단일 article을 props로 전달 -->
    <ArticleListItem
      v-for="article in store.articles"
      :key="article.id"
      :article="article"
    />
  </div>
</template>

<script setup>
import { useArticleStore } from '@/stores/articles'
import ArticleListItem from '@/components/ArticleListItem.vue'

const store = useArticleStore()
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/478f3a4e-06f3-47f5-a66a-e6fac4f674bd/image.png)


- 컴포넌트 구조는 `App → RouterView → ArticleView → ArticleList → ArticleListItem` 순서로 내려간다.

---

#### 3. DRF와의 요청과 응답

> store의 임시 데이터를 DRF 서버에서 받아온 실제 데이터로 바꾸는 단계다.
>

#### 게시글 목록이 화면에 나타나기까지

| 단계 | 위치 | 하는 일 |
| --- | --- | --- |
| ① | ArticleView | `onMounted`에서 `store.getArticles()` 호출 |
| ② | Pinia action | axios로 `GET /api/v1/articles/` 요청 |
| ③ | → | DRF 서버로 요청 전달 |
| ④ | Django (DRF) | ORM 조회 → Serializer → JSON 응답 + CORS 헤더 |
| ⑤ | 브라우저 | CORS 검사: 허용 출처 헤더가 있으면 통과, 없으면 **JS가 응답을 못 읽음** |
| ⑥ | store.articles | `articles.value = res.data` (persist로 Local Storage에도 저장) |
| ⑦ | ArticleList / Item | `v-for` + props로 렌더링 |
|  |  |  |

![](https://velog.velcdn.com/images/king-dong-gun/post/794040c2-e723-4069-b0f1-5a9ab45dedef/image.png)


#### Axios

- **Axios**는 Promise 기반 HTTP 클라이언트 라이브러리다.
- **Promise**는 JavaScript에서 비동기 작업의 결과를 나타내는 객체다.
- `npm install axios`로 설치한다. 설치할 때는 Vue 서버 종료 → 설치 → 서버 재실행 순서를 지킨다.

#### getArticles 작성

```jsx
// stores/articles.js
import axios from 'axios'

export const useArticleStore = defineStore('article', () => {
  const articles = ref([])                    // 임시 데이터 → 빈 배열
  const API_URL = 'http://127.0.0.1:8000'

  // ① DRF 서버에 요청 → ② 응답 데이터 확인
  const getArticles = function () {
    axios({
      method: 'get',
      url: `${API_URL}/api/v1/articles/`
    })
      .then(res => {
        console.log(res)
        console.log(res.data)
      })
      .catch(err => console.log(err))
  }
  return { articles, API_URL, getArticles }
}, { persist: true })
```

- `ArticleView`가 마운트될 때 `onMounted`에서 `store.getArticles()`를 실행한다.
- 컴포넌트가 렌더링될 때마다 최신 게시글 목록을 불러오기 위해서다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/fe262d5a-9dc2-4a97-a2db-ec868097b3fa/image.png)


#### 에러 발생 — CORS policy

- Vue와 DRF 서버를 모두 실행하고 확인하면 콘솔에 에러가 뜬다.
    - `localhost:5173`에서 `127.0.0.1:8000/api/v1/articles/`로 보낸 XMLHttpRequest 접근이 **CORS policy**에 의해 차단된다.
- 그런데 DRF 서버 로그에는 **200 OK**가 찍혀 있다. 서버는 정상적으로 응답했고, **브라우저**가 응답을 거절한 것이다.
- CORS는 브라우저 안의 JavaScript 요청에만 적용되는 규칙이다. 그래서 주소창에 직접 입력하거나 Postman으로 요청하면 문제 없이 조회된다.

#### CORS 차단 흐름

1. **요청 전송**: Vue(axios, `localhost:5173`)가 보낸 GET 요청이 서버에 도착한다.
2. **정상 응답**: DRF(`127.0.0.1:8000`)가 200 OK와 JSON을 응답한다. 단, CORS 헤더는 아직 붙이지 않은 상태다.
3. **브라우저 차단**: 브라우저가 응답 헤더에서 `Access-Control-Allow-Origin`을 찾지 못해 JavaScript에 응답을 넘겨주지 않는다.

![](https://velog.velcdn.com/images/king-dong-gun/post/bd174f2e-0a49-4734-9348-8cd620635fd4/image.png)


- 따라서 해결은 Vue가 아니라 **서버(Django)가 "읽어도 된다"는 CORS 헤더를 붙여 응답하는 것**이다.

---

#### 4. SOP (Same-origin policy, 동일 출처 정책)

> 같은 출처에서만 리소스를 자유롭게 공유할 수 있게 하는, 웹 브라우저의 가장 기본적인 보안 규칙이다.
>
- 어떤 출처(Origin)에서 불러온 문서나 스크립트가 다른 출처의 리소스와 상호작용하는 것을 제한한다.
- 한마디로 "다른 곳에서 가져온 자료는 일단 못 읽게 막는다."
- 다른 출처의 응답을 스크립트가 읽는 것만 차단한다. **요청 자체는 서버에 도착한다.**

#### SOP가 필요한 이유

- 한 출처에서 실행된 스크립트가 다른 출처의 데이터를 마음대로 읽어오지 못하게 막는다.
- 악의적인 사이트가 사용자의 개인 정보를 탈취하는 것을 방지한다.
- 잠재적으로 해로운 문서를 분리해 공격받을 수 있는 경로를 줄인다.

---

#### 5. Origin (출처)

> URL의 Protocol, Host, Port를 모두 합친 것이다.
>
- **세 영역이 모두 일치할 때만** 동일 출처(Same-origin)로 인정한다.
- Path는 출처 판단에 들어가지 않는다.

![](https://velog.velcdn.com/images/king-dong-gun/post/a388b6f5-78e6-4394-86cf-1a8884b1c460/image.png)


#### 동일 출처 비교 (`http://localhost:3000/articles/3/` 기준)

| URL | 결과 | 이유 |
| --- | --- | --- |
| `http://localhost:3000/articles/` | 성공 | Path만 다름 |
| `http://localhost:3000/comments/3/` | 성공 | Path만 다름 |
| `https://localhost:3000/articles/3/` | 실패 | Protocol 다름 |
| `http://localhost:80/articles/3/` | 실패 | Port 다름 |
| `http://yahuua:3000/articles/3/` | 실패 | Host 다름 |
- 이번 프로젝트에서 Vue는 `localhost:5173`, Django는 `127.0.0.1:8000`이다. Host와 Port가 모두 달라서 다른 출처가 된다.

---

#### 6. CORS (Cross-Origin Resource Sharing, 교차 출처 리소스 공유)

> 다른 출처끼리 리소스를 공유할 수 있도록 서버가 발급하는 '허가증' 같은 정책이다.
>
- 현대 웹 애플리케이션은 여러 출처에 리소스를 요청하는 경우가 많다. 그래서 SOP를 안전하게 완화할 방법으로 CORS가 필요해졌다.
- 서버는 응답에 "이 출처에서 온 요청은 내 데이터를 읽어가도 좋아"라는 정보를 담아 브라우저에게 알린다.
- 이렇게 SOP를 안전하게 우회해서 서로 다른 서버 간 통신을 가능하게 만든다.

#### CORS Policy

- 다른 출처에서 온 리소스를 공유하는 것에 대한 정책이다.
- **서버에서 설정**하고, 브라우저는 그 정책을 확인해서 응답을 읽어도 되는지 결정한다.
- 다른 출처의 리소스를 불러오려면 그 출처의 서버가 **올바른 CORS header를 포함한 응답을 반환**해야 한다.

#### 작동 원리

1. **Server(도메인 B)**: HTTP 응답 헤더에 `Access-Control-Allow-Origin: 도메인A`를 포함한다.
2. **Browser(도메인 A)**: 서버에 등록된 출처이므로 서버(도메인 B)의 데이터를 안전하게 사용할 수 있다.

> 택배(응답)는 아파트(브라우저)에 도착했지만, 경비실은 "이 집에서 받아도 된다"는 서명(`Access-Control-Allow-Origin`)이 없으면 집(JavaScript)까지 올려 보내지 않는다. 서명은 보내는 쪽(서버)이 붙여야 한다.
>

![](https://velog.velcdn.com/images/king-dong-gun/post/bd0c1a5c-a05f-4b49-aa0f-966e99c91c52/image.png)


#### SOP vs. CORS

| 구분 | SOP | CORS |
| --- | --- | --- |
| 역할 | 다른 출처의 응답 읽기를 **차단** | 서버가 허용한 출처에 한해 **허용** |
| 설정 위치 | 브라우저 기본 정책 | 서버 (응답 헤더) |
| 예시 | 다른 출처 API 응답 읽기 차단 | Django corsheaders 설정 |

---

#### 7. CORS Headers 설정

> Django에서는 `django-cors-headers` 라이브러리로 응답 객체에 CORS header를 간편하게 추가한다.
>
- `pip install django-cors-headers`로 설치한다. 이 프로젝트는 `requirements.txt`로 이미 설치되어 있다.

#### 설정 방법

1. **앱 등록**: `INSTALLED_APPS`의 `'corsheaders'` 주석을 해제한다.
2. **미들웨어 등록**: `MIDDLEWARE`의 `'corsheaders.middleware.CorsMiddleware'` 주석을 해제한다.
    - `CommonMiddleware`보다 **위에** 둔다. 응답이 나가기 전에 CORS 헤더를 붙여야 하므로 가능한 한 위쪽에 둔다.
3. **허용 출처 등록**: `CORS_ALLOWED_ORIGINS`에 Vue 프로젝트의 도메인을 등록한다.

```python
# settings.py
CORS_ALLOWED_ORIGINS = [
    'http://127.0.0.1:5173',
    'http://localhost:5173',
]
```

> CORS 에러가 다시 나면 먼저 Vue 주소창의 포트를 확인한다. Vue 서버를 두 번 실행하면 5174 같은 다른 포트로 뜬다. 등록한 출처와 프로토콜·호스트·포트가 모두 같아야 한다.
>

#### 출력

- 메인 페이지를 다시 확인하면 `console.log(res)`에는 응답 객체 전체가, `console.log(res.data)`에는 게시글 배열이 찍힌다.

![](https://velog.velcdn.com/images/king-dong-gun/post/24fc22c2-45de-4ae2-83cb-6c66c1d900ec/image.png)


- 개발자도구 → Network → Fetch/XHR → `articles/` → Headers에서 응답 헤더에 `Access-Control-Allow-Origin: http://localhost:5173`이 추가된 것을 확인할 수 있다.

![](https://velog.velcdn.com/images/king-dong-gun/post/f75416cf-32ca-48bb-adbe-f8bc1d5535cb/image.png)


---

#### 8. 전체 게시글 조회

> DRF 응답 데이터를 store에 저장하고, 저장된 목록을 화면에 출력하는 단계다.
>
- 응답 데이터 속 게시글 하나는 `id`, `title`, `content`로 구성된다. `ArticleListSerializer`의 fields와 같다.
- `then`에서 콘솔 출력 대신 응답 데이터를 store에 저장한다.

```jsx
// stores/articles.js
.then(res => {
  articles.value = res.data   // ⭕ 서버 응답으로 store 갱신
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/4fcfa792-3e0b-461d-b477-370ff249b0d7/image.png)


- `pinia-plugin-persistedstate` 덕분에 store 데이터가 브라우저 **Local Storage**에도 저장된다 (개발자도구 → Application → Local storage).
- 새로고침하면 Local Storage의 목록이 먼저 보이고, 이어서 `onMounted` 요청이 서버의 최신 목록으로 교체한다. 기준은 항상 **서버**다.

---

#### 9. 단일 게시글 조회

> 동적 경로로 상세 페이지에 이동한 뒤, URL의 id로 DRF에 게시글 하나를 요청하는 단계다.
>

#### 진행 순서

1. **동적 라우팅**: `router/index.js`에 `DetailView` route(`path: '/articles/:id'`)를 등록한다.
2. **페이지 이동**: `ArticleListItem`에 게시글 id를 담은 RouterLink를 만든다.
3. **데이터 조회**: `DetailView`가 마운트되면 `useRoute()`로 URL의 id를 꺼내 DRF에 요청한다.
4. **저장 후 출력**: 응답 데이터를 `article`에 저장하고 화면에 렌더링한다.

```html
<!-- components/ArticleListItem.vue -->
<RouterLink :to="{ name: 'DetailView', params: { id: article.id } }">
  [DETAIL]
</RouterLink>
```

```jsx
// views/DetailView.vue
const store = useArticleStore()
const route = useRoute()
const article = ref(null)   // ① 응답 전에는 null

onMounted(() => {
  axios({
    method: 'get',
    url: `${store.API_URL}/api/v1/articles/${route.params.id}/`,  // ② URL의 id 사용
  })
    .then((res) => {
      article.value = res.data   // ③ 응답 데이터 저장
    })
    .catch(err => console.log(err))
})
```

- 템플릿은 `v-if="article"`로 감싼다. 데이터가 도착한 뒤에만 글 번호, 제목, 내용, 작성시간, 수정시간을 출력한다.
- 상세 조회는 `ArticleSerializer`(`fields = '__all__'`)를 쓰기 때문에 `created_at`, `updated_at`까지 함께 응답된다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/e41f6860-273f-4d5f-b1ea-61d9e89a6a44/image.png)


#### useRoute vs. useRouter

| 구분 | `useRoute()` | `useRouter()` |
| --- | --- | --- |
| 역할 | 현재 경로 정보 조회 | 페이지 이동 |
| 사용 예 | `route.params.id` | `router.push({ name: 'ArticleView' })` |

---

#### 10. 게시글 작성

> `v-model`로 입력값을 받고, axios POST 요청으로 DRF 서버에 새 게시글을 생성하는 단계다.
>

#### 진행 순서

1. **router 등록**: `CreateView` route(`path: '/create'`) 주석을 해제한다.
2. **링크 작성**: `ArticleView`에 `CreateView`로 가는 `[CREATE]` RouterLink를 추가한다.
3. **폼 작성**: `v-model`로 입력 데이터를 양방향 바인딩한다.
    - `.trim` 수식어로 입력값 앞뒤 공백을 제거한다.
4. **함수 작성**: `createArticle` 함수로 POST 요청을 보내고, 성공하면 `ArticleView`로 이동시킨다.
5. **이벤트 연결**: `@submit.prevent`로 submit 기본 동작을 취소하고 `createArticle`을 호출한다.

```html
<!-- views/CreateView.vue -->
<form @submit.prevent="createArticle">
  <label for="title">제목 : </label>
  <input type="text" id="title" v-model.trim="title"><br>
  <label for="content">내용 : </label>
  <textarea id="content" v-model.trim="content"></textarea><br>
  <input type="submit">
</form>
```

```jsx
// views/CreateView.vue
const createArticle = function () {
  axios({
    method: 'post',
    url: `${store.API_URL}/api/v1/articles/`,
    data: {
      title: title.value,
      content: content.value
    },
  })
    .then(() => {
      router.push({ name: 'ArticleView' })   // ⭕ 성공 시 목록으로 이동
    })
    .catch(err => console.log(err.response.data))   // ❌ 실패 이유 확인
}
```

- `err.response.data`에는 실패 이유가 담긴다. 예를 들어 제목을 비우고 제출하면 `{"title": ["This field may not be null."], ...}`가 온다.
- Django Form에서 `form.errors`가 하던 역할을 여기서는 DRF 응답 데이터가 맡는다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/d3917369-aada-463e-9953-47e77e6ed4d3/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/1a84fc7c-6576-4235-89af-5a237c63bc16/image.png)



- Vue DevTools에서 `title`, `content`에 입력값이 바인딩되는 것을 확인할 수 있다. 생성 후에는 Pinia store와 DB에 새 게시글이 추가된다.

#### Preflight 요청

> 본 요청을 보내기 전에 브라우저가 서버에 "이 요청을 보내도 되나요?"를 OPTIONS로 먼저 묻는 사전 확인 요청이다.
>
- 게시글을 작성하면 Network 탭에 `articles/` 요청이 **두 번**(OPTIONS → POST) 보인다.
- JSON을 보내는 POST는 OPTIONS로 허용 여부를 먼저 확인한 뒤 실제 요청을 보낸다.

| 순서 | 방향 | 내용 |
| --- | --- | --- |
| ① | 브라우저 → Django | `OPTIONS /api/v1/articles/` — "POST, JSON 보내도 되나요?" |
| ② | Django → 브라우저 | 200 + `Access-Control-Allow-...` (허용된 출처·메서드·헤더) |
| ③ | 브라우저 → Django | 실제 POST (게시글 데이터) |
| ④ | Django → 브라우저 | 201 Created + CORS 헤더 |

!image.png

- ①의 OPTIONS 요청은 view까지 가지 않는다. `django-cors-headers`가 자동으로 응답한다. ③만 view에서 처리한다.
- 단순한 GET은 Preflight 없이 바로 요청한다. 그래서 목록 조회 때는 요청이 한 번만 보였다.

---

#### 정리

| 개념 | 설명 | 예시 |
| --- | --- | --- |
| CORS | 다른 출처의 리소스 공유를 허용 | Django corsheaders 설정 |
| SOP | 동일 출처의 응답만 스크립트가 읽도록 허용 | 다른 출처 API 응답 읽기 차단 |
| Response | DRF view에서 데이터를 응답 | `Response(serializer.data)` |
| Axios | Promise 기반 HTTP 요청 라이브러리 | `axios({ method: 'get', url })` |
| onMounted | 컴포넌트가 화면에 그려진 뒤 실행 | `onMounted(() => store.getArticles())` |
| Pinia action | Axios로 DRF 서버에 데이터 요청 | `store.getArticles()` |
| 동적 세그먼트 | `useRoute`로 URL 파라미터 조회 | `route.params.id` |

→ Vue에서 **Axios**로 요청 → **CORS** 확인 → DRF가 **JSON**으로 응답 → **Pinia** store에 저장 → 컴포넌트 렌더링