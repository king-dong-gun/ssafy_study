### 1. Props

> 부모 컴포넌트로부터 자식 컴포넌트로 데이터를 전달하는 데 사용되는 사용자 지정 특성이다.
>
- 부모가 어떤 데이터를 전달하느냐에 따라 자식의 내용과 모습을 다르게 설정할 수 있다.
- 이 방식으로 재사용 가능한 컴포넌트를 만들 수 있다.
- 데이터는 부모에서 자식으로 **한 방향으로만** 흐르며, 자식은 전달받은 props를 직접 수정하면 안 된다. (읽기 전용)

#### 같은 데이터, 다른 컴포넌트

1. **같은 데이터가 여러 위치에 출력된다.**
    - 프로필 사진처럼 같은 데이터가 한 화면의 여러 컴포넌트에 반복해서 출력된다.
    - 컴포넌트마다 같은 데이터를 따로 관리하면, 사진을 바꿀 때 모든 컴포넌트에 변경 요청을 해야 한다.
    - 그래서 **공통된 부모 컴포넌트에서 데이터를 관리**한다.
2. **부모와 자식은 서로 소통한다.**
    - 부모는 자식에게 데이터를 전달한다. → **Pass Props**
    - 자식은 자신에게 일어난 일을 부모에게 알린다. → **Emit Event**

![](https://velog.velcdn.com/images/king-dong-gun/post/1af7503a-73fe-4a3b-88da-929f046c13b8/image.png)


#### Props 특징

- 부모의 데이터가 업데이트되면 자식에게 전달되지만, **그 반대는 불가능**하다.
- 부모 컴포넌트가 업데이트될 때마다 자식 컴포넌트의 모든 props가 최신 값으로 업데이트된다.
- 데이터는 부모에서만 변경하고, 이를 받는 자식은 자연스럽게 갱신된다.
- 자식 내부에서 props를 재할당하면 경고와 함께 무시된다.
- 자식이 부모의 값을 바꾸려면 props를 수정하지 않고 **emit**으로 부모에게 알려야 한다.
- 객체·배열 props는 자식에서 내부 값을 바꾸면 부모의 원본도 바뀌므로 매우 주의해야 한다.

#### One-Way Data Flow

> 모든 props는 자식 속성과 부모 속성 사이에 **하향식 단방향 바인딩**(one-way-down binding)을 형성한다.
>
- 하위 컴포넌트가 실수로 상위 컴포넌트의 상태를 바꾸면 앱의 데이터 흐름을 이해하기 어려워진다. (무한 루프, 디버깅 난이도 상승 등)
- 단방향으로 제한해서 데이터 흐름의 **일관성**과 **예측 가능성**을 높인다.

---

### 2. Props 선언

> 부모가 내려보낸 props를 사용하려면 자식 컴포넌트에서 **명시적으로 선언**해야 한다.
>
- `defineProps()`를 사용해 props를 선언한다.
- `defineProps()`와 `defineEmits()`는 import 없이 쓰는 **컴파일러 매크로**이다. (Vue가 빌드할 때 알아서 처리)
- 실습은 `App` → `Parent` → `ParentChild` 컴포넌트 관계로 진행한다.

#### Props 작성

- 부모 컴포넌트에서 자식 컴포넌트 태그에 속성처럼 작성한다.
- `my-msg="message"`에서 `my-msg`는 **props 이름**, `"message"`는 **props 값**이다.

#### 선언 방식

`defineProps()`에 전달하는 인자의 형태에 따라 선언 방식이 나뉜다.

1. **문자열 배열을 사용한 선언**
    - 배열의 문자열 요소가 props 이름이 된다. → `defineProps(['myMsg'])`
2. **객체를 사용한 선언**
    - 객체의 키는 props 이름, 값은 데이터 타입에 맞는 생성자 함수(`String`, `Number` 등)이다. → `defineProps({ myMsg: String })`

> 가급적 **객체 선언 방식**을 권장한다.
>
> - props마다 상세한 규칙(유효성 검사)을 설정해 컴포넌트의 안정성을 높인다.
> - 객체 구문 자체가 컴포넌트의 설명서 역할을 해서 코드로 명확하게 소통할 수 있다.

#### Props 데이터 사용

```html
<!-- Parent.vue -->
<template>
  <div>
    <ParentChild my-msg="message" />
  </div>
</template>
```

```html
<!-- ParentChild.vue -->
<template>
  <div>
    <h2>ParentChild</h2>
    <!-- 템플릿에서는 변수처럼 바로 사용 -->
    <p>{{ myMsg }}</p>
  </div>
</template>

<script setup>
// ① props 객체로 접근
const props = defineProps({ myMsg: String })
console.log(props.myMsg)

// ② 구조분해로 꺼내 쓰기 (반응형 유지)
// const { myMsg } = defineProps({ myMsg: String })
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/fb860c8c-f3f1-4a37-9e3c-02ff97fd531f/image.png)


| 위치 | 사용법 | 예시 |
| --- | --- | --- |
| 템플릿 | 변수처럼 바로 사용 | `{{ myMsg }}` |
| `<script>` 안 | props 객체 또는 구조분해로 접근 | `props.myMsg` |

#### 한 단계 더 props 내려 보내기

- `ParentChild`를 부모로 갖는 `ParentGrandChild` 컴포넌트를 만들고 등록한다.
- `ParentChild`는 `Parent`에게 받은 `myMsg`를 `v-bind`로 다시 `ParentGrandChild`에 전달한다. → `:my-msg="myMsg"`
- `ParentGrandChild`도 `defineProps()`로 `myMsg`를 선언한 뒤 사용한다.
- `Parent`가 값을 바꾸면 이를 전달받는 `ParentChild`, `ParentGrandChild`가 모두 업데이트된다.

![](https://velog.velcdn.com/images/king-dong-gun/post/0b467c5b-942a-46b4-96e0-88338c149ad2/image.png)


---

### 3. Props 세부사항

#### Props Name Casing

> HTML과 JavaScript의 표기 규칙이 달라서, 같은 props라도 작성 위치에 따라 이름 표기가 다르다.
>

| 위치 | 표기법 | 예시 |
| --- | --- | --- |
| 부모 템플릿에서 전달 (HTML 속성) | kebab-case | `my-msg` |
| 자식 스크립트에서 선언 (JavaScript) | camelCase | `myMsg` |

#### Static props & Dynamic props

1. **Static(정적) props**
    - 지금까지 작성한 것처럼 고정된 값을 전달한다.
2. **Dynamic(동적) props**
    - `v-bind`를 사용해 **동적으로 할당된 props**를 사용한다.
    - 고정된 값이 아니라 **바뀌는 데이터를 연결**하는 것이다.
    - 부모의 데이터와 자식의 속성을 실시간으로 연결한다.

```html
<!-- Parent.vue -->
<template>
  <div>
    <ParentChild
      my-msg="message"
      :dynamic-props="name"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
const name = ref('Alice')   // ① 부모의 반응형 데이터
</script>
```

```html
<!-- ParentChild.vue -->
<template>
  <div>
    <p>{{ myMsg }}</p>
    <p>{{ dynamicProps }}</p>   <!-- ③ 출력 -->
  </div>
</template>

<script setup>
defineProps({                    // ② 선언
  myMsg: String,
  dynamicProps: String,
})
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/c6f59770-13c7-4655-8bda-46b187a00e52/image.png)


---

### 4. Props 활용

> `v-for`와 함께 사용하면 반복되는 요소를 props로 전달할 수 있다.
>
- 부모에서 배열 데이터를 정의하고 `v-for`의 반복 요소로 사용한다.
- 각 반복 요소를 **동적 props**로 자식에게 내려보낸다.

```html
<!-- Parent.vue -->
<template>
  <div>
    <ParentItem
      v-for="item in items"
      :key="item.id"
      :my-prop="item"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ParentItem from '@/components/ParentItem.vue'

const items = ref([
  { id: 1, name: '사과' },
  { id: 2, name: '바나나' },
  { id: 3, name: '딸기' },
])
</script>
```

```html
<!-- ParentItem.vue -->
<template>
  <div>
    <p>{{ myProp.id }}</p>
    <p>{{ myProp.name }}</p>
  </div>
</template>

<script setup>
defineProps({
  myProp: Object
})
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/4f784504-ecc0-4b74-96a8-923c21f9a152/image.png)


---

### 5. Emit

> 자식 컴포넌트가 이벤트를 발생시켜 부모 컴포넌트로 데이터를 전달하는 역할을 하는 메서드이다.
>
- 자식이 부모에게 **특정 이벤트가 발생했음을 알리고** 데이터를 전달한다.
- **내려가는** 데이터 흐름인 Props와 반대로 **올라가는** 이벤트를 만들어, 컴포넌트 간의 완전한 상호작용을 가능하게 한다.

> **택배와 전화**
>
> - Props = 부모가 보낸 **택배**
    >     - 열어서 쓸 수만 있고, 내용을 바꾸려면 보낸 사람(부모)에게 요청해야 한다.
> - Emit = 자식이 부모에게 거는 **전화**
    >     - "이름 바꿔 주세요"라고 요청만 하고, 실제로 바꾸는 건 부모이다.

#### `$emit()` 메서드

`$emit(event, ...args)`

- `event` : 커스텀 이벤트 이름
- `args` : 추가 인자

> **`$` 표기**
>
> - Vue가 템플릿에 미리 넣어 둔 내장 속성·메서드를 가리킨다.
> - Basic Syntax에서 쓴 `$event`, 이번에 배우는 `$emit`, 다음에 배울 `$route`가 있다.

---

### 6. 이벤트 발신 및 수신

> 자식은 `$emit`으로 사용자 정의 이벤트를 **발신**하고, 부모는 `v-on`(또는 `@`)으로 이벤트를 **수신**한다.
>

#### 이벤트 발신 및 수신 작동 순서

1. **자식이 이벤트를 발신한다**
    - `ParentChild`에서 버튼을 클릭하면 `$emit('someEvent')`로 `someEvent` 이벤트를 발신한다.
2. **부모가 이벤트를 수신한다**
    - `Parent`는 `@some-event`로 발신된 이벤트를 수신한다.
3. **부모가 콜백함수를 실행한다**
    - 수신 후 처리할 콜백함수 `someCallback`을 호출한다.

---

### 7. emit 이벤트 선언

> `defineEmits()`를 사용해 발신할 이벤트를 선언한다.
>
- props와 마찬가지로 `defineEmits()`에 작성하는 인자의 데이터 타입에 따라 선언 방식이 나뉜다.
    - 배열 (기본)
    - 객체 (이벤트 인자를 검사하고 싶을 때)
- `defineEmits()`는 `<script setup>` 안에서 이벤트를 발신하기 위한 **`emit` 함수를 반환**한다.
    - 템플릿의 `$emit`은 `<script setup>`에서 직접 접근할 수 없기 때문이다.

```html
<!-- ParentChild.vue -->
<template>
  <div>
    <button @click="buttonClick">클릭</button>
  </div>
</template>

<script setup>
// ① emit 이벤트 선언 (배열 방식)
const emit = defineEmits(['someEvent'])

// ② 버튼 클릭 시 이벤트 발신
const buttonClick = function () {
  emit('someEvent')
}
</script>
```

```html
<!-- Parent.vue -->
<template>
  <div>
    <!-- ③ 이벤트 수신 -->
    <ParentChild @some-event="someCallback" />
  </div>
</template>

<script setup>
// ④ 수신 후 콜백함수 실행
const someCallback = function () {
  console.log('ParentChild가 발신한 이벤트를 수신했어요.')
}
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/8613bc8a-87e6-4088-9320-0284e52b401a/image.png)


| 위치 | 발신 방법 | 예시 |
| --- | --- | --- |
| 템플릿 | `$emit` 바로 사용 | `$emit('someEvent')` |
| `<script setup>` 안 | `defineEmits()`가 반환한 `emit` 사용 | `emit('someEvent')` |

---

### 8. 이벤트 전달

#### Event Arguments

> 이벤트를 발신할 때 이벤트 이름 뒤에 **추가 인자**를 함께 전달할 수 있다.
>
- 첫 번째 인자는 이벤트 이름, 두 번째부터는 전달할 데이터이다.
- 부모는 핸들러 함수의 매개변수로 데이터를 받는다.

```html
<!-- ParentChild.vue -->
<script setup>
const emit = defineEmits(['emitArgs'])

const emitArgs = function () {
  emit('emitArgs', 1, 2, 3)   // 이벤트 이름 + 추가 인자
}
</script>
```

```html
<!-- Parent.vue -->
<template>
  <div>
    <ParentChild @emit-args="getNumbers" />
  </div>
</template>

<script setup>
const getNumbers = function (...args) {
  console.log(args)   // [1, 2, 3]
  console.log(`ParentChild가 전달한 추가인자 ${args}를 수신했어요.`)
}
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/e147e43b-3027-4974-a54e-1a8ec830c11b/image.png)


#### Event Name Casing

| 위치 | 표기법 | 예시 |
| --- | --- | --- |
| 자식에서 선언 및 발신 | camelCase | `someEvent` |
| 부모에서 수신 | kebab-case | `@some-event` |

---

### 9. emit 이벤트 활용

> 최하단 컴포넌트 `ParentGrandChild`에서 `Parent`의 `name` 변경을 요청한다.
>

#### 이벤트 실습 흐름

1. **`ParentGrandChild`가 이벤트를 발신한다**
    - 버튼을 클릭하면 `updateName` 이벤트를 발신한다.
2. **`ParentChild`가 이벤트를 받아 다시 발신한다**
    - `@update-name`으로 수신한 뒤, 자신도 `updateName` 이벤트를 부모에게 발신한다.
    - `ParentChild`는 이벤트를 직접 쓰지 않고 위로 전달만 한다. (릴레이)
3. **`Parent`가 이벤트를 받아 값을 바꾼다**
    - `@update-name`으로 수신한 뒤 `name.value = 'Bella'`로 변경한다.
4. **화면이 자동으로 바뀐다**
    - `name`을 props로 받는 모든 곳이 자동으로 업데이트된다.

→ 자식 발신 → 중간 컴포넌트 릴레이 → 부모 수신 → 부모가 데이터 변경 → props로 자식들 갱신

![](https://velog.velcdn.com/images/king-dong-gun/post/3bb20402-97c2-4979-940d-9dec06c344af/image.png)


- 컴포넌트 관계가 깊어질수록 이 릴레이가 늘어나는데, 이 문제는 State Management(Pinia)에서 해결한다.

---

### 10. 정적 & 동적 props 주의사항

> 정적 props는 항상 **문자열**을 전달하고, 동적 props는 **실제 데이터 타입**을 전달한다.
>

```html
<!-- 1: 문자열 "1" -->
<SomeComponent num-props="1" />

<!-- 2: 숫자 1 -->
<SomeComponent :num-props="1" />

<!-- 3: 문자열 "false" (참으로 취급) -->
<SomeComponent is-done="false" />

<!-- 4: boolean false -->
<SomeComponent :is-done="false" />
```

- boolean도 마찬가지로, 문자열 "false"는 비어 있지 않은 문자열이라 `if`문에서 참(true)이 된다.
- 숫자·boolean·배열·객체를 넘길 때는 반드시 `:`(`v-bind`)를 사용한다.
- Boolean 타입으로 선언한 props는 `<SomeComponent is-done />`처럼 값 없이 쓰면 true가 된다.

---

### 11. Props & Emit 객체 선언 문법

#### props 선언 시 객체 선언 문법을 권장하는 이유

- 컴포넌트의 의도를 명확히 해서 가독성을 높인다.
- 다른 개발자가 잘못된 타입의 데이터를 전달하면 경고를 출력해 실수를 방지한다.
- props에 대한 **유효성 검사**로 활용할 수 있다.

```jsx
defineProps({
  // 여러 타입 허용
  propB: [String, Number],
  // 문자열 필수
  propC: {
    type: String,
    required: true
  },
  // 기본 값을 가지는 숫자형
  propD: {
    type: Number,
    default: 10
  },
})
```

#### emit 이벤트도 객체 선언 문법으로 작성 가능

- 이벤트를 객체 구문으로 선언하면 유효성을 검사할 수 있다.

```jsx
const emit = defineEmits({
  // 유효성 검사 없음
  click: null,
  // submit 이벤트 유효성 검사
  submit: ({ email, password }) => {
    if (email && password) {
      return true
    } else {
      console.warn('submit 이벤트가 옳지 않음')
      return false
    }
  }
})

const submitForm = function (email, password) {
  emit('submit', { email, password })
}
```

---

### 12. 컴포넌트 v-model

> 컴포넌트에도 `v-model`을 사용할 수 있으며, 자식은 `defineModel()`로 부모의 값과 바로 연결된다.
>
- 자식에서 `model` 값이 바뀌면 부모의 `searchText`도 변경된다. (양방향)
- `defineModel()`도 import 없이 쓰는 매크로이다.

```html
<!-- Parent.vue -->
<template>
  <div>
    <p>Parent : {{ searchText }}</p>
    <ParentInput v-model="searchText" />
  </div>
</template>

<script setup>
import { ref } from 'vue'
import ParentInput from '@/components/ParentInput.vue'

const searchText = ref('')
</script>
```

```html
<!-- ParentInput.vue -->
<template>
  <div>
    <p>ParentInput : {{ model }}</p>
    <input v-model="model">
  </div>
</template>

<script setup>
// 부모의 v-model과 연결된 ref
const model = defineModel()
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/3b6c0d3f-8188-472f-9ead-393f2dca2b7d/image.png)


#### 컴포넌트 v-model의 원리

> 컴포넌트 `v-model`은 **props(아래로) + emit(위로)** 를 한 번에 연결하는 축약형이다.
>

| 위치 | 작성하는 코드 | 실제로 하는 일 |
| --- | --- | --- |
| 부모 | `v-model="searchText"` | `:model-value="searchText"`(props 내려 주기) + `@update:model-value="..."`(emit 받기) |
| 자식 | `const model = defineModel()` | `modelValue` props 선언 + `update:modelValue` emit 선언을 한 줄로 처리 |
- Basic Syntax의 "`v-model` = `v-bind` + `v-on`"과 같은 원리이다. (컴포넌트에서는 props + emit)

#### 컴포넌트 v-model 데이터 흐름

1. **부모 → 자식은 props**
    - `Parent`의 `searchText`가 `modelValue` props로 `ParentInput`에 전달된다.
2. **자식에서 입력이 일어난다**
    - `<input>`에 입력하면 `model` 값이 바뀐다.
3. **자식 → 부모는 emit**
    - `update:modelValue` 이벤트로 부모에게 알린다.
4. **부모의 값이 바뀐다**
    - `searchText`가 새 값으로 바뀌고 화면이 갱신된다.

![](https://velog.velcdn.com/images/king-dong-gun/post/0f4d26e1-f99b-4985-ab33-61eddcb3ec25/image.png)


| 구분 | Basic Syntax | 컴포넌트 |
| --- | --- | --- |
| `v-model`의 정체 | `:value` + `@input` | `:model-value` + `@update:model-value` |

→ 부모가 props로 전달 → 자식에서 입력 → emit으로 부모에게 알림 → 부모 데이터 변경 → 화면 갱신