### 1. Computed

> 반응형 데이터를 기반으로 **계산된 속성**을 정의하는 함수이다.
>
- 템플릿의 복잡한 표현식을 단순하게 만들고, 반복 계산을 줄여 준다.
- 계산 결과는 **캐싱**되어, 의존하는 데이터가 바뀌기 전까지 다시 계산하지 않는다.
- 결과는 ref처럼 `.value`로 접근한다. (템플릿에서는 `.value` 생략)

```html
<h2>남은 할 일</h2>
<p>{{ restOfTodos }}</p>
```

```jsx
const { createApp, ref, computed } = Vue

const todos = ref([
  { text: 'Vue 실습' },
  { text: '자격증 공부' },
  { text: 'TIL 작성' }
])

const restOfTodos = computed(() => {
  return todos.value.length > 0 ? '아직 남았다' : '퇴근!'
})
```

- `restOfTodos`는 `todos`에 의존하므로, `todos`가 바뀔 때만 다시 계산된다.

#### Computed vs. Methods

- 같은 로직을 method로도 만들 수 있지만, **언제 실행되는지**가 다르다.

```html
<button @click="count++">+1</button>
<button @click="todos = []">할 일 다 끝내기</button>
<p>count: {{ count }}</p>
<p>{{ restOfTodos }}</p>
<p>{{ getRestOfTodos() }}</p>
```

```jsx
const count = ref(0)

const restOfTodos = computed(() => {
  console.log('computed 실행')
  return todos.value.length > 0 ? '아직 남았다' : '퇴근!'
})

const getRestOfTodos = function () {
  console.log('method 실행')
  return todos.value.length > 0 ? '아직 남았다' : '퇴근!'
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/e4af05ec-ce1a-4847-88ee-e536822d5268/image.png)


![](https://velog.velcdn.com/images/king-dong-gun/post/45a70099-0dc8-430c-b2a7-6667a8345c3e/image.png)


- `+1`을 눌러 화면이 다시 그려질 때마다 `method 실행`은 계속 찍히지만, `computed 실행`은 처음 한 번만 찍힌다.
- `할 일 다 끝내기`로 `todos`를 비우면, 의존 데이터가 바뀌었으므로 `computed 실행`이 다시 찍히고 결과가 `퇴근!`으로 바뀐다.

| 구분 | computed | method |
| --- | --- | --- |
| 실행 시점 | 의존 데이터가 **바뀔 때만** 재계산 | **호출할 때마다** 실행 |
| 캐싱 | ⭕ | ❌ |
| 템플릿 호출 | 괄호 없이 `{{ restOfTodos }}` | 괄호 붙여 `{{ getRestOfTodos() }}` |
| 사용처 | 계산 결과를 **보여줄 때** | 인자가 필요하거나 **동작을 실행할 때** |

> **캐시(Cache)** : 자주 꺼내 쓰는 식재료를 넣어 두는 냉장고와 같다. 매번 마트(원본 데이터)에 가지 않고, 냉장고에서 바로 꺼내 시간을 아낀다.
>

---

### 2. Conditional Rendering

#### v-if

> 표현식 값이 `true`일 때만 요소를 렌더링한다.
>
- `false`이면 요소가 DOM에서 **완전히 제거**된다.
- `v-else`, `v-else-if`로 조건 블록을 이어 쓸 수 있다.

```html
<p v-if="isSeen">true일때 보여요</p>
<p v-else>false일때 보여요</p>
<button @click="toggle">토글</button>

<input v-model="name" @input="logName">
<div v-if="name === 'Alice'">Alice입니다</div>
<div v-else-if="name === 'Bella'">Bella입니다</div>
<div v-else-if="name === 'Cathy'">Cathy입니다</div>
<div v-else>아무도 아닙니다.</div>
```

```jsx
const isSeen = ref(true)
const name = ref('Cathy')

const toggle = function () {
  isSeen.value = !isSeen.value
  console.log('isSeen:', isSeen.value)
}

const logName = function () {
  console.log(`name: ${name.value}`)
  console.log(`  Alice? ${name.value === 'Alice'}`)
  console.log(`  Bella? ${name.value === 'Bella'}`)
  console.log(`  Cathy? ${name.value === 'Cathy'}`)
}
```

#### 출력

토글 버튼을 두 번 누른 결과

![](https://velog.velcdn.com/images/king-dong-gun/post/03035178-427e-435d-b67a-8059a54b1b46/image.png)


입력창에 `KIM`과 `Cathy`를 차례로 입력한 결과

![](https://velog.velcdn.com/images/king-dong-gun/post/644940f0-6d2b-4dbe-8610-adca449d98b4/image.png)


- 여러 요소를 한 번에 묶으려면 `<template v-if>`를 쓴다. `<template>`은 화면에 그려지지 않는 보이지 않는 wrapper이다.

```html
<template v-if="name === 'Cathy'">
  <div>Cathy입니다</div>
  <div>나이는 30살입니다</div>
</template>
```

#### v-show

> 표현식 값에 따라 요소의 **가시성만** 전환한다.
>
- 요소는 항상 DOM에 렌더링되고, CSS `display: none`으로만 숨긴다.

```html
<div v-show="isShow">v-show</div>
```

```jsx
const isShow = ref(false)
```

```html
<!-- 실제 렌더링 결과 -->
<div style="display: none;">v-show</div>
```

#### v-if vs. v-show

| 구분 | v-if | v-show |
| --- | --- | --- |
| 동작 | DOM에서 **제거** | `display: none`으로 **숨김** |
| 초기 비용 | 낮음 (false면 아무것도 안 그림) | 높음 (항상 렌더링) |
| 토글 비용 | 높음 (매번 새로 생성) | 낮음 (CSS만 변경) |
| 사용처 | 조건이 거의 안 바뀔 때 (로그인 여부에 따른 메뉴) | 자주 켜고 끌 때 (탭, 드롭다운) |
- `v-show`는 `<template>`에 쓸 수 없고, `v-else`와 함께 쓸 수 없다.

> v-if는 가구를 **창고로 치우기**, v-show는 가구에 **천 덮어 두기**이다.
>

---

### 3. List Rendering

#### v-for

> 소스 데이터(배열, 객체, 숫자 등)를 기반으로 요소를 반복 렌더링한다.
>
- `alias in expression` 형식으로 작성한다.

```html
<!-- 숫자 : 1부터 시작 -->
<div v-for="number in 5">{{ number }}</div>

<!-- 배열 : (값, 인덱스) -->
<div v-for="(item, index) in myArr">{{ index }} / {{ item.name }}</div>

<!-- 객체 : (값, 키, 인덱스) -->
<div v-for="(value, key, index) in myObj">{{ index }} / {{ key }} / {{ value }}</div>
```

```jsx
const myArr = ref([
  { name: 'Alice', age: 20 },
  { name: 'Bella', age: 21 }
])

const myObj = ref({
  name: 'Cathy',
  age: 30
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/396f77d1-9d4b-47d6-91bc-651878b6b963/image.png)


- `<template v-for>`로 여러 요소를 묶어 반복할 수 있다.
- `v-for` 안에 `v-for`를 중첩하면, 안쪽에서 바깥쪽 변수(`item`)에 접근할 수 있다.

```html
<ul v-for="item in myInfo">
  <li v-for="friend in item.friends">
    {{ item.name }} - {{ friend }}
  </li>
</ul>
```

#### v-for with key

- `v-for`에는 **반드시 `key`를 함께** 쓴다.
- key는 각 항목을 구분하는 고유한 문자열이나 숫자여야 한다.
- Vue가 목록이 바뀔 때 어떤 항목이 어떤 데이터인지 알아보고, 필요한 부분만 정확히 업데이트할 수 있다.

```html
<div v-for="item in items" :key="item.id">
  {{ item.name }}
</div>
```

```jsx
let id = 0

const items = ref([
  { id: id++, name: 'Alice' },
  { id: id++, name: 'Bella' }
])
```

| 권장 key | 피해야 할 key |
| --- | --- |
| DB의 고유 ID, UUID | 배열 인덱스(index), 객체 자체 |
- **index를 key로 쓰면** 항목을 추가하거나 삭제할 때 번호가 밀려서, 체크 상태나 입력값이 엉뚱한 항목에 붙는다.

> index는 **좌석 번호**, id는 **학번**이다. 앞사람이 나가 한 칸씩 당겨 앉으면 좌석 번호로는 누가 누군지 알 수 없다.
>

#### v-for with v-if

- 같은 요소에 `v-for`와 `v-if`를 **함께 쓰지 않는다.**
- Vue 3에서는 `v-if`가 우선순위가 더 높아서, `v-if` 조건에서 `v-for`의 변수(`todo`)를 쓸 수 없다. (Vue 2는 반대였으니 레거시 코드에 주의)

**예시 데이터** : 완료하지 않은 할 일만 출력하기

```html
<!-- ❌ 에러 : todo가 아직 없음 -->
<li v-for="todo in todos" v-if="!todo.isCompleted" :key="todo.id">
  {{ todo.name }}
</li>
```

```html
<div v-for="todo in todos" :key="todo.id">
  <input type="checkbox" v-model="todo.isCompleted">
  {{ todo.name }}
</div>
```

```jsx
let id = 0

const todos = ref([
  { id: id++, name: '복습', isCompleted: true },
  { id: id++, name: '예습', isCompleted: false },
  { id: id++, name: '저녁식사', isCompleted: true },
  { id: id++, name: 'PC방', isCompleted: false }
])
```

**해결법 1. computed로 미리 거르기**

```html
<li v-for="todo in incompleteTodos" :key="todo.id">
  {{ todo.name }}
</li>
```

```jsx
const incompleteTodos = computed(() => {
  return todos.value.filter((todo) => !todo.isCompleted)
})
```

**해결법 2. `<template>`으로 v-if 위치 옮기기**

```html
<template v-for="todo in todos" :key="todo.id">
  <li v-if="!todo.isCompleted">{{ todo.name }}</li>
</template>
```

#### 출력

처음에는 완료하지 않은 `예습`, `PC방`만 보인다.

![](https://velog.velcdn.com/images/king-dong-gun/post/d9a694ec-9a1e-4275-ab34-87b01549d304/image.png)


`예습`을 체크하면 두 방법 모두 목록에서 바로 빠진다. 두 해결법의 결과는 같다.

![](https://velog.velcdn.com/images/king-dong-gun/post/0a5da112-a200-47fc-9a06-33d28dd13d98/image.png)


---

### 4. Watchers

> 반응형 데이터를 감시하다가, 값이 바뀌면 **콜백 함수를 실행**한다.
>
- 새 값을 계산하는 computed와 달리, watch는 데이터가 바뀔 때 **특정 행동(Side Effect)**을 하기 위해 쓴다.

```jsx
watch(source, (newValue, oldValue) => {
  // do something
})
```

| 인자 | 설명 |
| --- | --- |
| `source` | 감시할 대상 (반응형 변수, 값을 반환하는 함수 등) |
| `newValue` | 변화된 값 |
| `oldValue` | 변화 전 값 (생략 가능) |

```html
<button @click="count++">Add 1</button>
<p>Count: {{ count }}</p>

<input v-model="message">
<p>Message length: {{ messageLength }}</p>
```

```jsx
const { createApp, ref, watch } = Vue

const count = ref(0)
const message = ref('')
const messageLength = ref(0)

watch(count, (newValue, oldValue) => {
  console.log(`newValue: ${newValue}, oldValue: ${oldValue}`)
})

watch(message, (newValue) => {
  messageLength.value = newValue.length
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/d2959cdc-c206-4df7-9e48-9a22b68ddcf9/image.png)


- 여러 대상을 감시할 때는 배열로 넘긴다. `watch([foo, bar], ([newFoo, newBar], [prevFoo, prevBar]) => {})`
- 배열이나 객체 내부 변경(push, 속성 변경)까지 감시하려면 `{ deep: true }` 옵션을 준다.

#### computed vs. watch

| 구분 | computed | watch |
| --- | --- | --- |
| 동작 | 의존 데이터로 **계산된 값을 반환** | 데이터 변화를 감지해 **작업을 수행** |
| 목적 | 계산 결과 캐싱, 중복 계산 방지 | 데이터 변화에 따른 특정 작업 |
| 예시 | 필터링된 목록, 길이 계산 | API 요청, localStorage 저장, 로그 기록 |

> computed는 값을 **만들고**, watch는 변화에 **반응해 행동**한다.
>

---

### 5. Lifecycle Hooks

> 컴포넌트가 생성되고, DOM에 마운트되고, 업데이트되고, 소멸되는 각 단계에서 실행되는 함수이다.
>
- 개발자가 컴포넌트의 특정 시점에 원하는 로직을 실행할 수 있다.
- 주로 `onMounted`, `onUpdated`, `onUnmounted`를 사용한다.

| Hook | 실행 시점 |
| --- | --- |
| `onMounted` | 초기 렌더링과 DOM 생성이 끝난 후 |
| `onUpdated` | 반응형 데이터 변경으로 DOM이 갱신된 직후 |
| `onUnmounted` | 컴포넌트가 제거된 후 |

```html
<button @click="count++">Add 1</button>
<p>Count: {{ count }}</p>
```

```jsx
const { createApp, ref, onMounted, onUpdated } = Vue

const count = ref(0)

onMounted(() => {
  console.log('mounted')
})

onUpdated(() => {
  console.log('updated! count:', count.value)
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/ce3f7eba-bfb8-46f8-959d-a88efde31028/image.png)


- `onUpdated` 안에서 반응형 데이터를 바꾸면 '변경 → 업데이트 → 변경'이 무한 반복될 수 있다. 데이터 변화에 반응하려면 `watch`를 쓴다.

#### 활용 : 마운트 시점에 API 요청하기

- 화면이 뜨자마자 고양이 사진 API를 호출해 이미지를 보여준다.

```html
<button @click="getCatImage('버튼 클릭')">냥냥펀치</button>
<div v-if="imgUrl">
  <img :src="imgUrl" alt="랜덤 고양이 이미지" width="300">
</div>
```

```jsx
const API_URL = 'https://api.thecatapi.com/v1/images/search'

const imgUrl = ref(null)

const getCatImage = function (from) {
  console.log(`[${from}] 고양이 요청 보냄`)
  axios({
    method: 'get',
    url: API_URL
  })
    .then((response) => {
      imgUrl.value = response.data[0].url
      console.log('응답 받음:', imgUrl.value)
    })
    .catch((error) => {
      console.log('실패했다옹', error)
    })
}

onMounted(() => {
  console.log('mounted')
  getCatImage('onMounted')
})
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/9866314f-3bf3-4b85-a07f-8afb69a53a1b/image.png)


---

### 6. Vue Style Guide

> Vue 코드 작성 규칙을 우선순위에 따라 4가지로 나눈 공식 가이드이다.
>

| 우선순위 | 의미 |
| --- | --- |
| A : 필수 (Essential) | 오류를 막아 주므로 어떤 경우에도 지킨다 |
| B : 적극 권장 (Strongly Recommended) | 가독성과 개발 경험을 높인다 |
| C : 권장 (Recommended) | 일관성을 위해 하나를 골라 통일한다 |
| D : 주의 필요 (Use with Caution) | 잠재적 위험이 있어 신중히 쓴다 |
- 오늘 배운 내용 중 **우선순위 A**
    - `v-for`에는 `key`를 작성한다.
    - 같은 요소에 `v-if`와 `v-for`를 함께 쓰지 않는다.