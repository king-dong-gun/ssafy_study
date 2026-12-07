# Vue State Management (Pinia)

---

### 1. State Management

> 여러 컴포넌트가 함께 쓰는 상태(데이터)를 일관되게 관리하는 방법이다.
>
- Vue 컴포넌트는 이미 자기만의 상태를 관리하고 있다.
- 컴포넌트가 적을 때는 props와 emit으로 충분하지만, 구조가 깊어지면 데이터 전달이 복잡해진다.

#### 컴포넌트 구조

- 컴포넌트는 **상태(State)**, **뷰(View)**, **기능(Actions)** 세 가지로 구성된다.
- 세 요소는 **단방향 데이터 흐름**으로 상호작용한다.

| 구성 요소 | 역할 |
| --- | --- |
| 상태(State) | 앱 구동에 필요한 기본 데이터 |
| 뷰(View) | 상태를 선언적으로 매핑하여 시각화 |
| 기능(Actions) | 뷰에서 사용자 입력에 반응해 상태를 변경하는 동작 |

```html
<template>
  <!-- 뷰(View) -->
  <div>{{ count }}</div>
</template>

<script setup>
import { ref } from 'vue'

// 상태(State)
const count = ref(0)

// 기능(Actions)
const increment = function () {
  count.value++
}
</script>
```

![](https://velog.velcdn.com/images/king-dong-gun/post/0b75435e-1caa-40b1-9723-a6f04f3eb20f/image.png)


#### 단방향 데이터 흐름이 무너지는 시점

- 여러 컴포넌트가 상태를 공유할 때 단순한 구조가 깨진다.
1. **여러 뷰가 동일한 상태에 종속되는 경우**
    - 공유 상태를 공통 조상 컴포넌트로 끌어올린 뒤 props로 내려보내야 한다.
    - 계층이 깊어질수록 중간 컴포넌트가 쓰지도 않는 데이터를 계속 전달해야 한다. (Props drilling)
2. **서로 다른 뷰의 기능이 동일한 상태를 변경해야 하는 경우**
    - emit 이벤트로 상태의 여러 복사본을 변경하고 동기화해야 한다.
    - 멀리 떨어진 컴포넌트끼리 통신하려면 수많은 emit이 생겨 유지보수가 어려워진다.

![](https://velog.velcdn.com/images/king-dong-gun/post/cb06048a-1e6c-4c50-9d0f-be6a607039df/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/229c8efe-7f8f-4007-9530-a82168558daa/image.png)


#### 해결책

- 각 컴포넌트의 공유 상태를 꺼내서, 전역에서 참조할 수 있는 **중앙 저장소(store)** 에서 관리한다.
- 이 저장소 역할을 하는 것이 **Pinia**다.
- 컴포넌트 트리는 하나의 큰 View가 되고, 모든 컴포넌트는 계층 구조와 상관없이 상태에 접근하고 기능을 사용한다.

> props·emit은 **쪽지 돌리기**와 같다. 끝자리 친구에게 쪽지를 전하려면 중간 친구들이 모두 받아서 넘겨줘야 한다.
Pinia는 **교실 게시판**과 같다. 누구든 직접 가서 보고, 정해진 방법(actions)으로만 내용을 고친다.
>

![](https://velog.velcdn.com/images/king-dong-gun/post/85da3f26-08d0-4ab9-86d3-c10cf065fa97/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/aafd8d9e-a32e-4c81-894a-4ac06bea8c32/image.png)


---

### 2. Pinia

> Vue의 공식 상태 관리 라이브러리다.
>
- 여러 컴포넌트가 함께 사용해야 하는 공통 데이터를 중앙 저장소에서 통합 관리하도록 돕는다.
- props나 emit으로 복잡하게 전달할 필요 없이, 어떤 컴포넌트든 중앙 저장소에 직접 접근해 데이터를 읽거나 수정한다.

#### 설치

- `npm create vue@latest`로 프로젝트를 생성할 때 Pinia를 추가한다.
- 기능 선택(Select features)에서 **Pinia는 space로 체크해야 선택된다.** (enter만 누르면 Pinia 없이 생성)
- 마지막 질문(Skip all example code)은 Yes로 해도 `stores/counter.js` 예시는 그대로 남는다.

![](https://velog.velcdn.com/images/king-dong-gun/post/60ee7be2-39b2-481e-9231-9d0d92633ed6/image.png)


#### 설치 후 프로젝트 구조

- `src` 아래에 `stores` 폴더와 `counter.js`가 새로 생긴다.

![](https://velog.velcdn.com/images/king-dong-gun/post/9e0254fc-2ed0-46fc-9011-31a3eb1b4dd8/image.png)


---

### 3. Pinia 구성 요소

> store, state, getters, actions, 반환 값, plugin으로 구성된다.
>
- 새로운 문법이 아니라 **이미 배운 Composition API 문법과 1:1로 대응**된다.
- 반환(return)한 것만 컴포넌트에서 사용할 수 있다.

| Pinia | 대응하는 Vue 문법 | 역할 |
| --- | --- | --- |
| state | `ref()` | 반응형 데이터 |
| getters | `computed()` | 계산된 값 |
| actions | function (methods) | state 변경 |
| 반환 값 | return | 공개할 대상 지정 |

```jsx
// stores/counter.js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'

export const useCounterStore = defineStore('counter', () => {
  const count = ref(0)                                      // ① state
  const doubleCount = computed(() => count.value * 2)       // ② getters
  const increment = function () {                           // ③ actions
    count.value++
  }
  return { count, doubleCount, increment }                  // ④ 반환 값
})
```

#### store

- 공통 데이터를 관리하는 중앙 저장소다.
- 모든 컴포넌트가 공유하는 상태와 기능이 작성된다.
- `defineStore()`의 반환 값(store를 꺼내는 함수)을 담는 변수 이름은 **use...Store 패턴**을 권장한다. (예: `useCounterStore`)
- `defineStore()`의 첫 번째 인자는 애플리케이션 전체에서 사용하는 **store의 고유 ID**다.
- function 선언문과 `const increment = function () {}` 함수 표현식은 동작이 같으며, 수업에서는 const 방식을 사용한다.

#### state

- 중앙 저장소에 저장되는 반응형 상태(데이터)다.
- 값(`count`)을 변경하면 이 데이터를 사용하는 모든 컴포넌트의 화면이 알아서 업데이트된다.
- `ref()`와 같은 역할을 한다.

#### getters

- state를 기반으로 파생된 값을 정의한다.
- `computed()`와 똑같은 역할을 한다.

#### actions

- state를 변경하는 역할을 한다.
- methods와 같은 역할을 한다.

#### 반환 값

- Pinia의 상태들을 사용하려면 **반드시 반환해야 한다.**
- 반환하지 않은 ref는 Pinia의 state가 아니다. (DevTools 표시·persist 저장 대상에서 빠진다)

#### plugin

- 애플리케이션의 상태 관리에 필요한 추가 기능을 제공하거나 확장하는 도구나 모듈이다.
- 패키지 매니저로 설치한 뒤 별도 설정을 통해 추가된다.
- 대표적으로 모든 store의 상태를 localStorage에 자동으로 저장하고 복원하는 플러그인이 있다. (11번에서 다룸)

---

### 4. Pinia 구성 요소 활용

> 컴포넌트에서 `useCounterStore()`로 store 인스턴스를 받아 state, getters, actions에 직접 접근한다.
>
- 사전 준비: `src/components/CounterExample.vue`를 만들고 `App.vue`에 등록한 뒤, 이후 코드는 모두 `CounterExample.vue`에 작성한다.

#### state

- 컴포넌트 깊이에 상관없이 store 인스턴스로 state에 접근해 직접 읽고 쓸 수 있다.
- store에 state를 정의하지 않았다면 컴포넌트에서 새로 추가할 수 없다.

#### getters

- store의 모든 getters도 state처럼 직접 접근할 수 있다.

#### actions

- store의 모든 actions도 직접 접근하고 호출할 수 있다.
- getters와 달리 state 조작, 비동기, API 호출 같은 로직을 진행할 수 있다.
- 이후에는 actions 안에서 axios로 Django 서버에 요청하고, 응답을 state에 저장하는 방식으로 사용한다.

```html
<!-- CounterExample.vue -->
<template>
  <div>
    <p>state : {{ store.count }}</p>              <!-- ① state 참조 -->
    <p>getters : {{ store.doubleCount }}</p>      <!-- ② getters 참조 -->
    <button @click="store.increment()">+++</button> <!-- ③ actions 호출 -->
  </div>
</template>

<script setup>
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()

console.log(store.count)
store.count++   // state 직접 변경도 가능
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/d365823c-4a3a-414f-b974-4e7c2168a29e/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/22296634-a661-4c30-811b-54f10c48c4c4/image.png)


#### storeToRefs

- store를 그냥 구조분해하면 값만 복사되어 **반응형이 끊긴다.** (원본이 바뀌어도 화면은 그대로)
- 구조분해하려면 `storeToRefs()`로 꺼낸다.
- actions(함수)는 그냥 구조분해해도 된다.
- Router에서 route 값을 꺼내 쓸 때와 같은 원리로, 반응형 객체에서 값을 꺼내 복사하면 연결이 끊긴다.

```jsx
import { storeToRefs } from 'pinia'
import { useCounterStore } from '@/stores/counter'

const store = useCounterStore()

const { count, doubleCount } = store               // ❌ 값만 복사됨 → 화면 그대로
const { count, doubleCount } = storeToRefs(store)  // ⭕ 반응형 유지
const { increment } = store                        // ⭕ actions는 그냥 구조분해
```

#### devtools로 Pinia 구성 요소 확인

- 개발자 도구의 Vue 탭 → Pinia에서 store의 state와 getters 값을 확인할 수 있다.

![](https://velog.velcdn.com/images/king-dong-gun/post/d134a44e-aa78-4ad5-aba1-b0cb37bcb296/image.png)


#### store.count vs. storeToRefs

- 두 방식 모두 반응형이 유지되며, 어느 쪽이 더 좋은 것이 아니라 쓰임새가 다르다.

| 구분 | `store.count` | `storeToRefs(store)` |
| --- | --- | --- |
| 출처 | 바로 보임 (공유 state임이 명확) | count만 보여 지역 변수와 헷갈릴 수 있음 |
| 템플릿 | `{{ store.count }}` | `{{ count }}` (짧음) |
| 스크립트 | `store.count++` (.value 없음) | `count.value++` (.value 필요) |
| 준비 코드 | 없음 | import + 구조분해 한 줄 |
| store 여러 개 | `todoStore.todos`처럼 구분이 쉬움 | 이름이 겹치면 별칭 필요 |
| 어울리는 상황 | 대부분의 컴포넌트 | 같은 store 값을 여러 번 쓸 때 |
- `storeToRefs`로 꺼낸 값은 ref이므로 스크립트에서 `.value`가 필요하다. (`store.count`는 Pinia가 풀어 주므로 `.value`가 없다)
- 수업 실습은 `store.`으로 접근하고, 구조분해하고 싶을 때만 `storeToRefs`를 사용한다.

---

### 5. Pinia 실습 - Todo 프로젝트

> Pinia를 활용해 Todo CRUD와 완료된 Todo 개수 계산을 구현한다.
>
- 컴포넌트 구조는 App → TodoForm, TodoList → TodoListItem이다.

![](https://velog.velcdn.com/images/king-dong-gun/post/b5c7fc69-4c26-4d9f-8363-5806c2cda06c/image.png)


#### 사전 준비

1. **`TodoListItem`, `TodoList` 컴포넌트 작성**
    - `TodoListItem`을 `TodoList`에 등록한다.
2. **`TodoForm` 컴포넌트 작성**
    - `App`에 `TodoList`, `TodoForm`을 등록한다.
3. **devtools로 컴포넌트 구성 확인**

![](https://velog.velcdn.com/images/king-dong-gun/post/716f2f41-c3e1-4da8-a12c-03b6fe91605e/image.png)


#### Todo 조회 (Read)

- `stores` 폴더에 `todo.js`를 만들고 임시 todos 목록 state를 정의한다.
- `counter.js`는 구성 요소 학습용 예시이고, Todo는 `todo.js` / `useTodoStore`로 새로 작성한다.
- `TodoList`에서 store의 `todos`를 참조하고, `TodoListItem`을 v-for로 반복하며 개별 todo를 props로 전달한다.

```jsx
// stores/todo.js
export const useTodoStore = defineStore('todo', () => {
  const todos = ref([
    { id: 1, text: '할 일 1', isDone: false },
    { id: 2, text: '할 일 2', isDone: false }
  ])
  return { todos }
})
```

```html
<!-- TodoList.vue -->
<TodoListItem
  v-for="todo in store.todos"
  :key="todo.id"
  :todo="todo"
/>

<!-- TodoListItem.vue -->
<input type="checkbox" :id="`todo-${todo.id}`">
<label :for="`todo-${todo.id}`">{{ todo.text }}</label>
<button>삭제</button>
```

- label의 for는 체크박스의 id를 가리킨다. todo마다 다른 id를 만들어 label을 눌러도 체크되도록 한다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/d0c7ad70-1115-4932-b037-0e8d92eacc95/image.png)


---

### 6. Todo 생성 (Create)

> store에 `addTodo` 액션을 정의하고, `TodoForm`에서 입력값을 전달해 호출한다.
>

#### 작동 원리

1. **store에 `addTodo` 액션 정의**
    - id는 `Date.now()`(현재 시각, 밀리초)로 만들어 새로고침해도 겹치지 않게 한다.
    - `let id = 0` 방식은 새로고침하면 0부터 다시 시작해 Local Storage에 저장된 todo와 id가 겹친다.
2. **`TodoForm`에서 입력값을 v-model로 양방향 바인딩**
3. **submit 이벤트가 발생하면 `todoText.value`를 store의 `addTodo`에 전달**
4. **추가 후 `todoText`를 빈 문자열로 초기화**
    - 데이터를 비우면 v-model이 input 화면도 함께 비운다.

```jsx
// stores/todo.js
const addTodo = function (todoText) {
  todos.value.push({
    id: Date.now(),
    text: todoText,
    isDone: false
  })
}
return { todos, addTodo }
```

```html
<!-- TodoForm.vue -->
<template>
  <form @submit.prevent="createTodo">
    <input type="text" v-model="todoText">
    <input type="submit">
  </form>
</template>

<script setup>
import { ref } from 'vue'
import { useTodoStore } from '@/stores/todo'

const store = useTodoStore()
const todoText = ref('')

const createTodo = function () {
  if (todoText.value.trim() === '') return  // ① 호출 전: 빈 입력 막기
  store.addTodo(todoText.value)             // ② store의 action 호출
  todoText.value = ''                       // ③ 호출 후: 입력창 비우기
}
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/42040cae-69c2-4370-a19c-ca679c4872c9/image.png)

![](https://velog.velcdn.com/images/king-dong-gun/post/de30d9fd-84a0-437f-938b-90029e27fc28/image.png)


#### createTodo를 따로 만드는 이유

- 템플릿에서 `@submit.prevent="store.addTodo(todoText)"`처럼 store의 액션을 직접 호출해도 된다.
- 하지만 `createTodo`를 거치면 **`addTodo` 호출 전후로 추가 로직을 작성**할 수 있다. (빈 입력 검사, 입력창 초기화 등)

---

### 7. Todo 삭제 (Delete)

> store에 `deleteTodo` 액션을 정의하고, 삭제 버튼을 누르면 선택된 todo의 id를 전달한다.
>
- `TodoListItem`의 삭제 버튼 클릭 → 컴포넌트의 `deleteTodo(todo.id)` → store의 `deleteTodo(selectedId)` 순서로 호출된다.

```html
<!-- TodoListItem.vue -->
<button @click="deleteTodo(todo.id)">삭제</button>

<script setup>
const store = useTodoStore()
const deleteTodo = function (selectedId) {
  store.deleteTodo(selectedId)
}
</script>
```

#### 삭제 방법

| 방법 | 함수 | 동작 |
| --- | --- | --- |
| 방법 1 | `findIndex` | 인덱스를 찾은 뒤 해당 위치에서 1개만 제거 |
| 방법 2 | `filter` | 삭제하지 않아도 되는 것들만 모아서 배열 재생성 |

```jsx
// stores/todo.js
const deleteTodo = function (selectedId) {
  // 방법 1: 하나만 찾아서 삭제
  const index = todos.value.findIndex((todo) => todo.id === selectedId)
  todos.value.splice(index, 1)

  // 방법 2: 남길 것만 모아서 재생성
  // todos.value = todos.value.filter((todo) => todo.id !== selectedId)
}
return { todos, addTodo, deleteTodo }
```

---

### 8. Todo 수정 (Update)

> 각 todo의 `isDone` 속성을 변경해 완료 여부를 처리하고, 완료된 todo에는 취소선을 적용한다.
>
- 체크박스 클릭(change) → `updateTodo(todo.id)` → `store.updateTodo` 호출 순서다.
- 삭제 버튼과 같은 패턴으로, 이벤트가 발생하면 store의 action을 호출한다.

```html
<!-- TodoListItem.vue -->
<input
  type="checkbox"
  :id="`todo-${todo.id}`"
  :checked="todo.isDone"
  @change="updateTodo(todo.id)"
>
```

#### 체크박스에 v-model을 쓰지 않는 이유

- todo는 부모에게 받은 props이므로 자식에서 직접 바꾸면 안 된다. (읽기 전용)
- 객체 props라서 `v-model="todo.isDone"`도 경고 없이 동작하지만, store의 원본을 컴포넌트가 몰래 바꾸는 셈이 된다.
- **보여 주기는 `:checked`, 변경은 store의 action**으로 나눠 체크 상태를 store 한 곳에서만 관리한다.
- Component State Flow에서 배운 "객체 props는 내부 값을 바꾸면 부모 원본도 바뀐다"와 같은 원리다.

```html
<!-- ❌ props 객체를 컴포넌트에서 직접 변경 -->
<input type="checkbox" v-model="todo.isDone">

<!-- ⭕ 보여 주기는 :checked, 변경은 action -->
<input type="checkbox" :checked="todo.isDone" @change="updateTodo(todo.id)">
```

#### 수정 방법

| 방법 | 함수 | 동작 |
| --- | --- | --- |
| 방법 1 | `forEach` | 순회 도중 일치 항목을 찾으면 속성을 직접 변경 |
| 방법 2 | `map` | 새 배열을 만들고, 수정할 항목은 전개 구문(`...`)으로 새 객체를 만들어 리턴 |

```jsx
// stores/todo.js
const updateTodo = function (selectedId) {
  // 방법 1: 하나만 찾아서 직접 수정
  todos.value.forEach((todo) => {
    if (todo.id === selectedId) {
      todo.isDone = !todo.isDone
    }
  })

  // 방법 2: 새 배열 + 새 객체
  // todos.value = todos.value.map((todo) => {
  //   if (todo.id === selectedId) {
  //     return { ...todo, isDone: !todo.isDone }
  //   }
  //   return todo
  // })
}
```

#### 취소선 스타일 적용

- `isDone` 값에 따라 클래스를 바인딩한다.

```html
<!-- TodoListItem.vue -->
<label
  :for="`todo-${todo.id}`"
  :class="{ 'is-done': todo.isDone }"
>{{ todo.text }}</label>

<style scoped>
.is-done {
  text-decoration: line-through;
}
</style>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/cfe01770-127e-45dd-a21e-d8afb95de0b0/image.png)


---

### 9. 수정과 삭제 구현 방식

> 수정과 삭제는 in-place 방식과 전체 배열 재생성 방식, 두 가지 관점으로 구현할 수 있다.
>

| 구분 | in-place 방식 | 전체 배열 재생성 방식 |
| --- | --- | --- |
| 동작 | 배열 전체 재생성 없이 필요한 항목만 바로 수정 또는 제거 | 배열을 순회하며 조건에 맞지 않으면 빼거나 변경 사항만 반영해 새 배열을 만든 뒤 기존 배열과 교체 |
| 삭제 | `findIndex` + `splice` | `filter` |
| 수정 | `forEach` | `map` |
- 두 방식 모두 성능과 가독성 면에서 큰 차이가 없는 경우가 많지만, 프로젝트나 팀 컨벤션에 따라 달라질 수 있다.
- 중요한 것은 무엇을 의도하는지(단일 항목 수정/삭제 vs. 전체 재생성)를 **명확히 알고 선택**하는 것이다.

---

### 10. Todo 카운팅

> 완료된 todo의 개수를 getter(`computed`)로 계산한다.
>
- store에 `doneTodosCount` getter를 작성하고, `App`에서 참조한다.
- todos가 바뀌면 개수도 알아서 다시 계산된다.

```jsx
// stores/todo.js
const doneTodosCount = computed(() => {
  const doneTodos = todos.value.filter((todo) => todo.isDone)
  return doneTodos.length
})
return { todos, addTodo, deleteTodo, updateTodo, doneTodosCount }
```

```html
<!-- App.vue -->
<h1>Todo Project</h1>
<h2>완료된 Todo 개수 : {{ store.doneTodosCount }}</h2>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/911fc535-0e78-4135-ab5a-fafe8846390d/image.png)


---

### 11. Local Storage

> 브라우저 내에 key-value 쌍을 저장하는 웹 스토리지 객체다.
>
- 웹 브라우저에 데이터를 영구적으로 저장할 수 있는 '개인 하드디스크' 같은 공간이다.
- 사용자가 직접 삭제하지 않는 한, 브라우저를 껐다 켜거나 컴퓨터를 재부팅해도 데이터가 남아 있다.
- 주로 다크 모드, 언어 같은 사용자 설정처럼 서버와 상관없이 브라우저에만 기억해 두면 되는 정보를 저장한다.

#### 특징

- 페이지를 새로고침하고 브라우저를 다시 실행해도 데이터가 유지된다.
- 쿠키와 다르게 네트워크 요청 시 서버로 전송되지 않는다.
    - Django에서 다룬 쿠키는 요청마다 서버로 함께 전송되는 정보였다는 점과 다르다.
- 여러 탭이나 창 간에 데이터를 공유할 수 있다.
- 같은 사이트의 JavaScript라면 누구나 읽을 수 있으므로 **비밀번호 같은 민감 정보는 저장하지 않는다.**

#### 사용 목적

- 사용자 설정, 상태 정보, 캐시 데이터 등을 클라이언트 측에 보관해 웹사이트의 성능을 높이고 사용자 경험을 개선하기 위함이다.

---

### 12. pinia-plugin-persistedstate

> Pinia의 상태를 브라우저의 local storage나 session storage에 영구적으로 저장하고 복원하는 플러그인이다.
>
- Pinia의 상태는 기본적으로 메모리에 저장되므로 새로고침하면 초기화된다.
- 이 플러그인을 쓰면 state가 바뀔 때마다 자동으로 Local Storage에 저장되어 새로고침해도 유지된다.

![](https://velog.velcdn.com/images/king-dong-gun/post/523196f4-6952-4dce-9c43-446975a40c99/image.png)


#### 설정

1. **설치 및 등록**
    - `npm i pinia-plugin-persistedstate`로 설치한다.
    - `main.js`에서 pinia 인스턴스를 만들고 플러그인을 등록한 뒤 앱에 연결한다.
2. **`defineStore()`의 세 번째 인자로 `{ persist: true }` 추가**
3. **결과 확인**
    - 개발자 도구 → Application → Local Storage에서 저장된 todos state를 확인한다.

```jsx
// main.js
import piniaPluginPersistedstate from 'pinia-plugin-persistedstate'

const app = createApp(App)
const pinia = createPinia()          // ① pinia 인스턴스 생성

pinia.use(piniaPluginPersistedstate) // ② 플러그인 등록

// app.use(createPinia())            // ❌ 기존 코드
app.use(pinia)                       // ⭕ 플러그인이 등록된 pinia 사용

app.mount('#app')
```

```jsx
// stores/todo.js
export const useTodoStore = defineStore('todo', () => {
  ...
  return { todos, addTodo, deleteTodo, updateTodo, doneTodosCount }
}, { persist: true })   // ③ 세 번째 인자
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/aca91a9a-adf0-43a8-a59a-bc61d8f2a4a3/image.png)


#### persist 동작 흐름

1. **state 변경** (`addTodo` 등으로 todos 값 변경)
2. **자동 저장**
    - 플러그인이 `{ persist: true }`인 store만 JSON 문자열로 바꿔 Local Storage에 저장한다. (key: store ID)
3. **새로고침**
    - 메모리의 state는 초기값으로 다시 생성된다.
4. **복원**
    - store가 생성될 때 플러그인이 Local Storage 값을 읽어 state에 다시 채운다. → 화면 유지

> 새로고침은 **이사**와 같다. 메모리에 있던 짐(state)은 이사할 때마다 빈 집으로 돌아가지만, 창고(Local Storage)에 맡겨 둔 짐은 새 집이 준비되는 순간 다시 배송되어 원래 모습 그대로 채워진다.
>
- state 변경 → 자동 저장 → 새로고침 → store 생성 시 복원 → 화면 유지

---

### 13. Pinia 활용 시점

> Pinia는 공유 상태가 많은 중대형 규모의 앱에서 쓸 때 효용이 가장 크다.
>

#### 모든 데이터를 store에서 관리하지 않는다

- Pinia를 사용한다고 해서 모든 데이터를 state에 넣어야 하는 것은 아니다.
- 컴포넌트 내부에서만 쓰는 데이터까지 Pinia로 관리하면 **코드가 불필요하게 복잡해진다.**
- pass props, emit event를 함께 사용해 애플리케이션을 구성해야 한다.
    - 단순한 부모-자식 데이터 전달은 Pinia보다 props가 더 간단하고 직관적이다.

#### 사용 시점

- Pinia는 공유된 상태를 관리하는 데 유용하지만, 구조적인 개념을 이해하고 시작하는 비용이 크다.
- 애플리케이션이 **단순하다면 Pinia가 없는 것**이 더 효율적일 수 있다.
- 중대형 규모의 SPA를 구축하는 경우 Pinia는 자연스럽게 선택하게 되는 단계가 온다.
- 결과적으로 적절한 상황에서 활용했을 때 Pinia의 효용을 극대화할 수 있다.

| 상황 | 적절한 방법 |
| --- | --- |
| 컴포넌트 내부에서만 쓰는 데이터 | 컴포넌트의 `ref` |
| 단순한 부모-자식 데이터 전달 | props / emit |
| 여러 컴포넌트가 공유하는 데이터 | Pinia store |
| 새로고침해도 유지해야 하는 공유 데이터 | Pinia store + `{ persist: true }` |
- 공유 상태 추출 → store 정의(state·getters·actions) → 컴포넌트에서 store 호출 → action으로 state 변경 → 화면 자동 갱신 → persist로 저장·복원