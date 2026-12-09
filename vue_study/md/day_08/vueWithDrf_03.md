### 1. 인증 with Vue

> Vue에서 회원가입·로그인으로 토큰을 발급받아 저장하고, 인증이 필요한 요청마다 그 토큰을 함께 보내는 과정이다.
>
- 서버에 `IsAuthenticated` 권한을 걸자 정상 작동하던 게시글 전체 조회가 작동하지 않게 되었다.
- 콘솔에서 401 status code를 확인할 수 있다.
- 게시글 조회 요청 시 인증에 필요한 수단(token)을 보내지 않고 있기 때문이다.

![](https://velog.velcdn.com/images/king-dong-gun/post/5f40c7e5-78ea-4a67-a590-dbedca78fe51/image.png)


#### 목표

- 회원가입/로그인 과정에서 token을 발급받아 store에 저장한다.
- 인증이 필요한 요청마다 token을 함께 보낸다.
- 401 오류가 해결되고 게시글이 정상적으로 출력되는 것을 확인한다.

#### 인증 흐름

![](https://velog.velcdn.com/images/king-dong-gun/post/9ad20be9-4aef-429b-9caf-dcf0ff7a8f99/image.png)


> 놀이공원에 비유하면 Vue의 store는 손목밴드를 차고 있는 손목이다. 입구(로그인)에서 받은 손목밴드(토큰)를 계속 차고 다니다가, 놀이기구(API)를 탈 때마다 보여 준다. 출구(로그아웃)에서는 손목밴드를 반납한다.
>

로그인 → key를 Pinia에 저장 → 요청마다 헤더에 담아 보냄 → 페이지 이동은 가드가 `isLogin`으로 검사

---

### 2. 회원가입

> 사용자가 입력한 정보를 dj-rest-auth의 회원가입 API로 보내 계정을 만드는 기능이다.
>

#### 구현 과정

1. **SignUpView route 등록**
2. **App 컴포넌트에 SignUpView로 이동하는 `RouterLink` 작성**
3. **회원가입 form 작성 및 입력 데이터와 바인딩될 반응형 변수 작성**
4. **store에 서버로 요청을 보내는 `signUp` 함수 작성**
5. **컴포넌트에서 입력 데이터를 모아 store의 `signUp` 호출**

```jsx
// router/index.js
import SignUpView from '@/views/SignUpView.vue'

const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    ...,
    {
      path: '/signup',
      name: 'SignUpView',
      component: SignUpView
    },
  ]
})
```

```html
<!-- App.vue -->
<template>
  <header>
    <nav>
      <RouterLink :to="{ name: 'ArticleView' }">Articles</RouterLink> |
      <RouterLink :to="{ name: 'SignUpView' }">SignUpPage</RouterLink>
    </nav>
  </header>
  <RouterView />
</template>
```

#### 회원가입 form과 반응형 변수

- 입력값은 `v-model.trim`으로 반응형 변수와 연결한다. `.trim`은 앞뒤 공백을 제거한다.
- form 제출 시 `@submit.prevent`로 새로고침을 막고 `signUp` 함수를 호출한다.

```html
<!-- views/SignUpView.vue -->
<template>
  <div>
    <h1>SignUp Page</h1>
    <form @submit.prevent="signUp">
      <label for="username">username: </label>
      <input type="text" id="username" v-model.trim="username"><br>

      <label for="password1">password: </label>
      <input type="password" id="password1" v-model.trim="password1"><br>

      <label for="password2">password confirmation: </label>
      <input type="password" id="password2" v-model.trim="password2"><br>

      <input type="submit" value="signup">
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useAccountStore } from '@/stores/accounts'

const accountStore = useAccountStore()

const username = ref(null)
const password1 = ref(null)
const password2 = ref(null)

// 입력 데이터를 모아 store의 signUp 호출
const signUp = function () {
  const payload = {
    username: username.value,
    password1: password1.value,
    password2: password2.value,
  }
  accountStore.signUp(payload)
}
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/59cfcac8-571d-4662-aa08-388b84a50594/image.png)


#### store의 signUp 함수

- 사용자 입력 데이터를 받아 서버로 회원가입 요청을 보낸다.
- `API_URL`은 요청을 보낼 Django 서버 주소로, articles store와 같은 값이다.

```jsx
// stores/accounts.js
export const useAccountStore = defineStore('account', () => {
  const API_URL = 'http://127.0.0.1:8000'

  const signUp = function (payload) {
    const { username, password1, password2 } = payload

    axios({
      method: 'post',
      url: `${API_URL}/accounts/signup/`,
      data: {
        username, password1, password2
      }
    })
      .then(res => {
        console.log('회원가입이 완료되었습니다.')
      })
      .catch(err => console.log(err))
  }

  return { signUp }
}, { persist: true })
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/b125bb32-24ae-4365-9336-6429ae0b4956/image.png)


- 회원가입 후 Django DB의 accounts_user 테이블에 새 사용자가 생성된 것을 확인할 수 있다.

![](https://velog.velcdn.com/images/king-dong-gun/post/82f9213f-d93a-4fc8-b126-5cfe0cf3aa4b/image.png)


> Django에서는 `UserCreationForm`이 입력 검증과 저장을 한 번에 처리했다. 이제는 화면(Vue)이 입력을 모아 JSON으로 보내고, 검증과 저장은 서버(dj-rest-auth)가 맡는다.
>

---

### 3. 로그인

> 사용자 정보를 dj-rest-auth의 로그인 API로 보내고, 응답으로 Django가 발급한 토큰을 받는 기능이다.
>
- 구현 과정은 회원가입과 같다. (route 등록 → `RouterLink` → form과 반응형 변수 → store 함수 → 컴포넌트에서 호출)
- 차이는 로그인 요청 후 **응답받은 토큰을 저장**해야 한다는 점이다.

```jsx
// router/index.js
import LogInView from '@/views/LogInView.vue'

{
  path: '/login',
  name: 'LogInView',
  component: LogInView
}
```

```html
<!-- App.vue -->
<RouterLink :to="{ name: 'ArticleView' }">Articles</RouterLink> |
<RouterLink :to="{ name: 'SignUpView' }">SignUpPage</RouterLink> |
<RouterLink :to="{ name: 'LogInView' }">LogInPage</RouterLink>
```

```html
<!-- views/LogInView.vue -->
<template>
  <div>
    <h1>LogIn Page</h1>
    <form @submit.prevent="logIn">
      <label for="username">username: </label>
      <input type="text" id="username" v-model.trim="username"><br>

      <label for="password">password: </label>
      <input type="password" id="password" v-model.trim="password"><br>

      <input type="submit" value="LogIn">
    </form>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useAccountStore } from '@/stores/accounts.js'

const accountStore = useAccountStore()

const username = ref(null)
const password = ref(null)

const logIn = function () {
  const payload = {
    username: username.value,
    password: password.value
  }
  accountStore.logIn(payload)
}
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/a2d00dec-69b4-49e7-a801-07875c54f9c4/image.png)


#### store의 logIn 함수

```jsx
// stores/accounts.js
const logIn = function (payload) {
  const { username, password } = payload

  axios({
    method: 'post',
    url: `${API_URL}/accounts/login/`,
    data: {
      username, password
    }
  })
    .then(res => {
      console.log('로그인이 완료되었습니다.')
      console.log(res.data)
    })
    .catch(err => console.log(err))
}

return { signUp, logIn }
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/c32fad63-d169-4cc5-bc25-b9e493eec9a0/image.png)


- 로그인 후 응답 객체 안에 Django가 발급한 Token(`key`)이 함께 온 것을 확인할 수 있다.
- **이제 Token을 store에 저장하여 인증이 필요한 요청마다 함께 보내야 한다.**

회원가입 → 로그인 요청 → 응답으로 key 수신

---

### 4. 요청과 토큰

> 로그인 응답으로 받은 토큰을 store에 저장하고, 인증이 필요한 요청의 headers에 담아 보내는 과정이다.
>

#### 토큰 저장

- 반응형 변수 `token`을 선언하고, 로그인 성공 시 `res.data.key`를 저장한다.
- `{ persist: true }` 옵션 덕분에 store 상태가 Local Storage에 저장되어 새로고침해도 토큰이 유지된다.
- 로그인 성공 후 `router.push`로 메인 페이지로 자동 이동한다.
- store 안에서도 `useRouter`를 사용할 수 있다. Pinia store도 앱 안에서 만들어지기 때문이다.

```jsx
// stores/accounts.js
import { useRouter } from 'vue-router'

export const useAccountStore = defineStore('account', () => {
  const token = ref(null)
  const router = useRouter()

  const logIn = function (payload) {
    ...
      .then(res => {
        token.value = res.data.key               // 응답받은 토큰 저장
        router.push({ name: 'ArticleView' })     // 메인 페이지로 이동
      })
      .catch(err => console.log(err))
  }

  return { signUp, logIn, token }
}, { persist: true })
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/8ce2112c-9732-443e-b5d0-6058f7b650af/image.png)


- Vue DevTools의 Pinia 탭에서 account store에 `token`이 저장된 것을 확인할 수 있다.

#### 토큰이 필요한 요청

- 게시글 전체 목록 조회
- 게시글 작성
- 게시글 상세 조회(`article_detail`)는 권한 설정이 없어(`AllowAny`) 토큰 없이도 조회된다.
- **토큰이 필요한지는 Django view의 권한 설정이 결정한다.**

#### 게시글 전체 목록 조회 with token

- articles store에서 accountStore를 가져와 `getArticles` 요청 headers에 토큰을 담는다.

```jsx
// stores/articles.js
import { useAccountStore } from './accounts'

export const useArticleStore = defineStore('article', () => {
  const accountStore = useAccountStore()

  const getArticles = function () {
    axios({
      method: 'get',
      url: `${API_URL}/api/v1/articles/`,
      headers: {
        Authorization: `Token ${accountStore.token}`
      }
    })
    ...
  }
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/01c28bbb-83f1-4789-b9e9-8a8ee7d2f627/image.png)


#### 게시글 생성 with token

- `createArticle` 요청에도 같은 방식으로 headers에 토큰을 담는다.

```jsx
// views/CreateView.vue
import { useAccountStore } from '@/stores/accounts'

const accountStore = useAccountStore()

const createArticle = function () {
  axios({
    method: 'post',
    url: `${store.API_URL}/api/v1/articles/`,
    data: { ... },
    headers: {
      Authorization: `Token ${accountStore.token}`
    }
  })
  ...
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/b97ec147-0fb1-4d42-8b8f-01903f097909/image.png)


> 앞에서 Postman의 Headers 탭에 `Authorization: Token 키`를 직접 적었던 작업을, 이제는 axios 요청의 `headers` 옵션이 대신한다.
>

로그인 → `token`에 key 저장 → 요청 headers에 `Token 키` 작성 → 401 해결

---

### 5. 인증 여부 확인

> 토큰 소유 여부로 로그인 상태를 판단하고, 그에 따라 페이지 접근을 제한하는 기능이다.
>

#### 인증 여부에 따른 추가 기능

| 사용자 | 제한 |
| --- | --- |
| 인증되지 않은 사용자 | 메인 페이지 접근 제한 |
| 인증된 사용자 | 회원가입 및 로그인 페이지 접근 제한 |

#### 로그인 상태를 나타낼 isLogin

- token 소유 여부에 따라 로그인 상태를 나타낼 `isLogin` 변수를 작성한다.
- `computed`를 활용해 token 값이 변경될 때만 이 상태를 다시 계산하도록 한다.
- `computed`는 원본 데이터가 바뀔 때만 알아서 다시 계산하는 속성이다.

```jsx
// stores/accounts.js
import { ref, computed } from 'vue'

export const useAccountStore = defineStore('account', () => {
  const isLogin = computed(() => {
    return token.value ? true : false
  })

  return { signUp, logIn, token, isLogin }
}, { persist: true })
```

- `isLogin`은 token이 "있는지"만 확인한다.
- 서버에서 무효가 된 토큰(DB 초기화 등)이 남아 있어도 `isLogin`은 true다. 이때 요청은 401이 된다.

#### 전역 내비게이션 가드 beforeEach

- `beforeEach`는 모든 페이지 이동 직전에 실행되는 함수다.
- 인증되지 않은 사용자가 보호된 페이지(메인 페이지)로 이동하려 하면 로그인 페이지로 Redirect한다.
- 이미 인증된 사용자가 회원가입 또는 로그인 페이지로 이동하려 하면 메인 페이지로 보낸다.

```jsx
// router/index.js
import { useAccountStore } from '@/stores/accounts'

const router = createRouter({ ... })

router.beforeEach((to) => {
  const accountStore = useAccountStore()

  // 인증되지 않은 사용자는 메인 페이지 접근 제한
  if (to.name === 'ArticleView' && !accountStore.isLogin) {
    window.alert('로그인이 필요합니다.')
    return { name: 'LogInView' }
  }

  // 인증된 사용자는 회원가입, 로그인 페이지 접근 제한
  if ((to.name === 'SignUpView' || to.name === 'LogInView') && accountStore.isLogin) {
    window.alert('이미 로그인 되어 있습니다.')
    return { name: 'ArticleView' }
  }
})

export default router
```

> `beforeEach`는 건물 입구의 경비원과 같다. 누가 어느 층으로 가든 입구에서 먼저 출입증(`isLogin`)을 확인하고, 출입증이 없으면 안내 데스크(로그인 페이지)로 돌려보낸다.
>

#### 인증되지 않은 사용자 확인

- 브라우저 개발자 도구 Application 탭 → Local Storage에서 account의 token을 삭제한 뒤 메인 페이지 접속을 시도한다.
- Local Storage는 브라우저를 껐다 켜도 사라지지 않는 저장 공간이다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/bbbaecac-f3d2-4560-a6eb-5e6c95488753/image.png)


#### 인증된 사용자 확인

- 로그인 후 회원가입, 로그인 페이지 접속을 시도한다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/545e0f41-19d9-40ff-8edd-9593b4aad11b/image.png)


#### 주의할 점

- Local Storage는 같은 사이트의 JavaScript가 모두 읽을 수 있다. 다른 사람 PC에서는 반드시 로그아웃한다.
- 실제 서비스는 HttpOnly 쿠키 등 더 안전한 저장 방법도 함께 검토한다.
- 가드는 `to.name`에 작성한 페이지만 검사한다. 로그인하지 않고 /create로 들어가면 페이지는 열리고, 작성 시 401이 된다.
- 로그인이 필요한 페이지(CreateView 등)가 늘어나면 조건에 함께 추가한다.

> Django에서는 view에 `@login_required`를 붙여 서버가 접근을 막았다. Vue에서는 라우터 가드가 화면 이동을 막고, 실제 데이터 보호는 여전히 서버의 권한 설정이 담당한다.
>

페이지 이동 → `beforeEach` 실행 → `isLogin` 확인 → 통과 또는 Redirect

---

### 6. User Customize

> dj-rest-auth를 활용한 회원가입 시 User 모델에 필드를 추가해 함께 저장하는 과정이다.
>
- 예시로 사용자의 나이(age) 정보를 추가한다.
- age는 비워 둘 수 있는 필드(`null=True`)라 기존 DB에 `makemigrations`, `migrate`로 바로 추가할 수 있다.
- DB를 지우면 브라우저에 남은 token도 무효가 되어 로그인 페이지에 들어갈 수 없는 상태가 되므로, DB 초기화 없이 진행한다.

#### User 모델에 필드 추가

- `PositiveIntegerField`는 음수가 될 수 없는 숫자만 저장되는 필드다.

```python
# accounts/models.py
from django.db import models
from django.contrib.auth.models import AbstractUser

class User(AbstractUser):
    age = models.PositiveIntegerField(null=True, blank=True)
```

```bash
python manage.py makemigrations
python manage.py migrate
```

- migrate하면 accounts_user 테이블에 age 컬럼이 추가된다.

![](https://velog.velcdn.com/images/king-dong-gun/post/bb878b0a-5931-40a3-b416-cf18038305ef/image.png)


#### Vue 회원가입 기능 수정

- age 입력을 위한 input과 변수, payload data를 수정한다.
- payload data는 헤더나 메타데이터를 제외한, 전송의 목적이 되는 데이터다.
- `v-model.number`는 입력값을 숫자로 변환한다.

```html
<!-- views/SignUpView.vue -->
<template>
  ...
  <label for="age">age: </label>
  <input type="number" id="age" v-model.number="age"><br>
  ...
</template>

<script setup>
const age = ref(0)

const signUp = function () {
  const payload = {
    ...,
    age: age.value
  }
  accountStore.signUp(payload)
}
</script>
```

```jsx
// stores/accounts.js
const signUp = function (payload) {
  const { username, password1, password2, age } = payload

  axios({
    method: 'post',
    url: `${API_URL}/accounts/signup/`,
    data: {
      username, password1, password2, age
    }
  })
  ...
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/8eb9b68c-ec1a-4bd8-84f1-45075790d6aa/image.png)


#### age가 저장되지 않는 문제

- 회원가입은 성공하고 사용자도 생성되었지만, age는 NULL로 누락되었다.

![](https://velog.velcdn.com/images/king-dong-gun/post/53a662e3-9124-4d67-bb72-958d9b8af4c4/image.png)


- dj-rest-auth의 `RegisterSerializer`에는 username, email, password1, password2 필드만 정의되어 있다.
- `RegisterSerializer`는 모르는 필드(age)를 에러 없이 버린다.
- 저장하려면 Serializer에 age를 알려 줘야 한다.

```python
# dj_rest_auth/registration/serializers.py
class RegisterSerializer(serializers.Serializer):
    username = serializers.CharField(
        max_length=get_username_max_length(),
        min_length=allauth_account_settings.USERNAME_MIN_LENGTH,
        required=_signup_field_required('username'),
    )
    email = serializers.EmailField(required=_signup_field_required('email'))
    password1 = serializers.CharField(write_only=True)
    password2 = serializers.CharField(write_only=True)
```

> 택배 송장에 "나이" 칸이 없는 것과 같다. 보내는 사람이 상자에 나이를 적어 보내도, 송장에 그 칸이 없으면 접수 직원(Serializer)은 그 정보를 그냥 넘겨 버린다.
>

---

### 7. Customize RegisterSerializer

> 기본 `RegisterSerializer`를 상속해 추가 필드를 받고 저장하도록 확장한 Serializer다.
>

#### 구현 과정

1. **`RegisterSerializer`를 상속한 `CustomRegisterSerializer` 작성**
    - age 필드를 추가한다. 필요하다면 first_name 등 기본 제공 필드도 추가할 수 있다.
2. **`save` 함수 오버라이드**
    - 기본 정보를 저장한 뒤 추가 필드(age)도 저장한다.
3. **dj-rest-auth가 `CustomRegisterSerializer`를 사용하도록 settings.py에 설정**

```python
# accounts/serializers.py
from dj_rest_auth.registration.serializers import RegisterSerializer
from rest_framework import serializers

class CustomRegisterSerializer(RegisterSerializer):
    age = serializers.IntegerField(min_value=0)

    def save(self, request):
        user = super().save(request)                    # 기본 정보 저장
        user.age = self.validated_data.get('age')       # 추가 필드 저장
        user.save()
        return user
```

- `min_value=0`이 있으면 음수 age는 Serializer에서 400으로 거절된다.
- 없으면 DB의 `PositiveIntegerField` 제약에서 막혀 500 에러가 난다.
- dj-rest-auth의 `save`는 username, email, password만 저장한다. 그래서 `super().save()`로 기본 저장을 마친 뒤 age를 넣고 다시 저장한다.

![](https://velog.velcdn.com/images/king-dong-gun/post/f3e2a69b-ac1f-4c79-8a54-9aa259dc6e56/image.png)


```python
# my_api/settings.py
REST_AUTH = {
    'REGISTER_SERIALIZER': 'accounts.serializers.CustomRegisterSerializer',
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/6b47be22-04a9-4b6e-9ea8-7155cae213f6/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/d967a0d9-4e12-4be8-9478-32b6dc1e2dc1/image.png)


- 이전과 달리 정상적으로 age 정보가 기입된 것을 확인할 수 있다.

| 구분 | RegisterSerializer | CustomRegisterSerializer |
| --- | --- | --- |
| 받는 필드 | username, email, password1, password2 | 기본 필드 + age |
| age 처리 | 에러 없이 버림 | 검증 후 저장 |
| 음수 age | - | 400으로 거절 |

> Django에서 `UserCreationForm`을 상속해 `CustomUserCreationForm`을 만들고 fields를 늘렸던 것과 같은 방식이다. 이번에는 Form 대신 Serializer를 상속한다.
>

User 모델에 필드 추가 → Vue에서 값 전송 → Custom Serializer로 받기 → settings.py에 등록

---

### 8. 로그아웃

> 서버에 저장된 토큰을 삭제하고, Vue의 store에 저장된 토큰도 비우는 기능이다.
>
- 로그아웃도 토큰을 헤더에 담아 보내야 서버가 그 토큰을 삭제한다.
- 헤더가 없으면 200이 응답되어도 DB에 토큰이 남는다.
- 이미 무효가 된 토큰(401)이어도 catch에서 token을 비우고 로그인 페이지로 이동한다. Vue의 로그아웃이 막히지 않게 하기 위해서다.

```jsx
// stores/accounts.js
const logOut = function () {
  axios({
    method: 'post',
    url: `${API_URL}/accounts/logout/`,
    headers: {
      Authorization: `Token ${token.value}`
    }
  })
    .then(res => {
      token.value = null
      router.push({ name: 'LogInView' })
    })
    .catch(err => {
      // 이미 무효가 된 토큰(401)이어도 Vue의 로그아웃은 진행
      console.log(err)
      token.value = null
      router.push({ name: 'LogInView' })
    })
}

return { signUp, logIn, token, isLogin, logOut }
```

```html
<!-- App.vue -->
<template>
  ...
  <form @submit.prevent="logOut">
    <input type="submit" value="Logout">
  </form>
</template>

<script setup>
import { useAccountStore } from '@/stores/accounts'

const accountStore = useAccountStore()
const logOut = function () {
  accountStore.logOut()
}
</script>
```

> 호텔 체크아웃과 같다. 프런트(서버)에 카드키를 반납해야 그 카드키가 비활성화된다. 반납 없이 방을 나가면 내 손에서는 사라져도 카드키 자체는 여전히 문을 열 수 있다.
>

로그아웃 요청(+ Token) → 서버 토큰 삭제 → store `token`을 null로 → 로그인 페이지 이동

---

### 9. 회원가입 후 자동 로그인

> 회원가입 성공 후 사용자가 다시 로그인하지 않아도 되도록 바로 로그인까지 진행하는 기능이다.
>
- 회원가입 요청이 성공하면 같은 username과 password로 `logIn` 함수를 호출한다.

```jsx
// stores/accounts.js
const signUp = function (payload) {
  ...
    .then(res => {
      const password = password1
      logIn({ username, password })
    })
    .catch(err => console.log(err))
}
```

회원가입 성공 → `logIn` 호출 → 토큰 저장 → 메인 페이지 이동

---

### 10. 환경 변수

> 애플리케이션의 설정이나 동작을 제어하기 위해 사용되는 변수(environment variable)다.
>
- 개발, 테스트 및 프로덕션 환경에서 다르게 설정되어야 하는 설정 값이나 민감한 정보(ex. API key)를 포함한다.
- 환경 변수를 사용하여 애플리케이션의 설정을 관리하면, 다양한 환경에서 일관된 동작을 유지하면서 필요에 따라 변수를 쉽게 변경할 수 있다.
- 보안적인 이슈를 피하고, 애플리케이션을 다양한 환경에 대응하기 쉽게 만들어 준다.

#### Vite에서 환경 변수를 사용하는 법

1. **프로젝트 최상위에 .env.local 파일 생성 및 변수 작성**
2. **코드에서 `import.meta.env`로 사용**

```
# .env.local
VITE_API_URL=http://127.0.0.1:8000
SECRET_KEY=abc123
```

```jsx
const API_URL = import.meta.env.VITE_API_URL
```

#### 주의사항

- 변수명은 반드시 VITE_ 접두어를 작성해야 한다.
- 변수명과 값은 `=`로 연결한다. (`VITE_API_URL=http://...`, 공백 없이 쓰는 것이 관례)

#### 환경 변수 노출 범위

- VITE_ 변수만 클라이언트 코드에 포함된다.
- 빌드 결과에 값이 그대로 들어가 개발자 도구로 누구나 확인할 수 있다.

![](https://velog.velcdn.com/images/king-dong-gun/post/5fa11581-0077-4b68-a0cb-c98dfac50b29/image.png)


| 단계 | 내용 |
| --- | --- |
| .env.local | `VITE_API_URL=http://127.0.0.1:8000`, `SECRET_KEY=abc123` 작성 |
| Vite (`npm run dev` / `build`) | VITE_로 시작하는 변수만 `import.meta.env`에 넣음, `SECRET_KEY`는 제외 |
| 브라우저 | 빌드된 JS 안에 값이 그대로 들어가 누구나 확인 가능 |

- VITE_ 변수에는 공개돼도 되는 값만 작성한다. (API 주소, 공개용 키)
- 비밀 키는 서버(Django)의 환경 변수로 관리한다.

> VITE_ 변수는 가게 앞 게시판에 붙이는 공지와 같다. 영업시간이나 주소처럼 누가 봐도 되는 정보만 붙이고, 금고 비밀번호는 가게 안 사무실(서버)에 둔다.
>

.env.local 작성 → VITE_ 변수만 번들에 포함 → 브라우저에서 노출 → 비밀 값은 서버에서 관리

---

### 11. 설치한 라이브러리 정리

> Vue와 DRF를 연동하면서 사용한 라이브러리 목록이다.
>

| 라이브러리 | 위치 | 역할 |
| --- | --- | --- |
| pinia-plugin-persistedstate | Vue | Pinia의 상태를 브라우저의 localStorage에 자동으로 저장해 주는 플러그인 |
| axios | Vue | Vue가 Django 서버와 데이터를 주고받기 위해 사용하는 HTTP 통신 라이브러리 |
| djangorestframework | Django | Django로 REST API를 구축하기 위한 핵심 프레임워크 |
| django-cors-headers | Django | CORS(교차 출처 리소스 공유) 헤더를 처리해 주는 라이브러리 |
| dj-rest-auth | Django | Django의 기본 인증 시스템을 기반으로 로그인, 로그아웃, 비밀번호 변경 등의 기능을 API 엔드포인트로 제공 |
| dj-rest-auth[with-social] | Django | 기본 dj-rest-auth 기능에 더해 API 구현에 필요한 django-allauth 라이브러리를 함께 설치 |

#### Vue 프로젝트 진행 시 유용한 자료

| 자료 | 설명 | 링크 |
| --- | --- | --- |
| Awesome Vue.js | Vue와 관련하여 엄선된 유용한 자료를 아카이빙 및 관리하는 프로젝트 | https://github.com/vuejs/awesome-vue |
| Vuetify | Vue를 위한 UI 라이브러리 (ex. Bootstrap) | https://vuetifyjs.com/en/ |