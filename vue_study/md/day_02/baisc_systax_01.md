### 1. Template Syntax

> HTML에 Vue만의 문법을 더해, JavaScript 데이터와 화면을 선언적으로 연결하는 구문이다.
>
- 화면이 **어떤 모습이어야 하는지만** 적어 두면, **어떻게 바꿀지는** Vue가 처리한다.

| 종류 | 문법 | 설명 |
| --- | --- | --- |
| Text Interpolation | `{{ msg }}` | 데이터를 텍스트로 출력 |
| Raw HTML | `v-html="rawHtml"` | 문자열을 HTML로 출력 (사용자 입력에는 사용 금지, XSS 위험) |
| Attribute Bindings | `v-bind:id="dynamicId"` | `{{ }}`는 속성 안에서 못 쓰므로 `v-bind` 사용 |
| JavaScript Expressions | `{{ ok ? 'YES' : 'NO' }}` | `{{ }}`와 디렉티브 값 안에서 표현식 사용 가능 |
- 바인딩에는 **하나의 표현식만** 넣을 수 있다. (`return` 뒤에 올 수 있는 코드)

```html
{{ number + 1 }}                  <!-- ⭕ -->
{{ const number = 1 }}            <!-- ❌ 문(statement) -->
{{ if (ok) { return message } }}  <!-- ❌ 삼항 연산자로 써야 함 -->
```

---

### 2. Directive

> `v-` 접두사가 붙은 특수 속성으로, DOM 요소에 반응형 동작을 적용한다.
>
- 값은 단일 JavaScript 표현식이어야 하고, 값이 바뀌면 DOM이 자동으로 업데이트된다.
- `v-if`, `v-for`, `v-show`, `v-bind`, `v-on`, `v-model` 등이 있다.

#### Directive 전체 구문

```html
v-on:submit.prevent="onSubmit"
```

| Name | Argument | Modifiers | Value |
| --- | --- | --- | --- |
| `v-on` | `:submit` | `.prevent` | `"onSubmit"` |
| 어떤 기능인지 | 무엇에 대해 동작할지 | 기본 동작을 바꾸는 접미사 | 연결할 JS 표현식 |

---

### 3. v-bind

> HTML 속성을 Vue 데이터와 동적으로 연결한다.
>
- 약어는 `:` 이다.
- 대괄호(`[ ]`)로 감싸면 속성 이름도 동적으로 지정할 수 있다.

```html
<div id="app">
  <img v-bind:src="imageSrc">
  <a :href="myUrl">Move to url</a>
  <p :[dynamicattr]="dynamicValue">...</p>
</div>

<script src="https://unpkg.com/vue@3/dist/vue.global.js"></script>
<script>
  const { createApp, ref } = Vue

  const app = createApp({
    setup() {
      const imageSrc = ref('https://picsum.photos/200')
      const myUrl = ref('https://www.google.co.kr/')
      const dynamicattr = ref('title')
      const dynamicValue = ref('Hello Vue.js')
      return { imageSrc, myUrl, dynamicattr, dynamicValue }
    }
  })

  app.mount('#app')
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/71a58dca-3a7a-4cfe-bfc2-d18b2599e9b8/image.png)


---

### 4. Class and Style Bindings

> `class`와 `style`도 `v-bind`로 바인딩하며, **객체**나 **배열**로 값을 줄 수 있다.
>
- 객체 `{ 클래스명: 불리언 }` → `true`일 때만 클래스가 붙는다.
- 배열 → 여러 클래스나 스타일을 한 번에 적용한다. 스타일 속성이 겹치면 뒤에 오는 값이 우선이다.

```html
<!--객체로 클래스 바인딩-->
<div class="static" :class="{ active: isActive, 'text-primary': hasInfo }">Text</div>

<!--배열로 클래스 바인딩-->
<div :class="[activeClass, infoClass]">Text</div>

<!--인라인 스타일 바인딩-->
<div :style="{ color: activeColor, fontSize: fontSize + 'px' }">Text</div>
```

```jsx
const isActive = ref(false)
const hasInfo = ref(true)
const activeClass = ref('active')
const infoClass = ref('text-primary')
const activeColor = ref('crimson')
const fontSize = ref(50)
```

```html
<!-- 실제 렌더링 결과 -->
<div class="static text-primary">Text</div>
<div class="active text-primary">Text</div>
<div style="color: crimson; font-size: 50px;">Text</div>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/6db8afac-6ad1-4bd8-91ca-c2d2f4c2ece8/image.png)


---

5. v-on

> DOM 요소에 이벤트 리스너를 연결한다.
>
- 약어는 `@` 이다.
- **Inline handler** : 간단한 코드를 직접 작성한다. (`@click="count++"`)
- **Method handler** : `setup`에 정의한 메서드 이름을 연결한다. 괄호 없이 쓰면 **event 객체**가 자동으로 넘어온다.
- 인자와 event 객체를 함께 넘기려면 `$event`를 사용한다.

```html
<button @click="count++">Add 1</button>
<button @click="increase">Hello</button>
<button @click="warning('경고입니다', $event)">Warning</button>
<p>Count: {{ count }}</p>
```

```jsx
const count = ref(0)

const increase = function (event) {
  count.value += 1
  console.log(event.currentTarget)
}

const warning = function (message, event) {
  console.log(message)
  console.log(event)
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/8a6a72bb-bccc-48f1-92bf-d48557ba944f/image.png)


---

### 6. Modifiers

> 디렉티브 뒤에 `.`으로 붙여 이벤트 동작을 제어하는 접미사이다.
>
- 메서드는 데이터 처리에만 집중하고, 이벤트 제어는 템플릿에서 처리하기 위함이다.
- 수식어는 이어 붙일 수 있고, **작성한 순서대로** 실행된다.

| 수식어 | 실제 동작 | 효과 |
| --- | --- | --- |
| `.stop` | `event.stopPropagation()` | 부모로 이벤트 전파(버블링) 차단 |
| `.prevent` | `event.preventDefault()` | 새로고침, 링크 이동 같은 기본 동작 취소 |
| `.enter` 등 키 수식어 | - | 특정 키를 눌렀을 때만 실행 |

```html
<div @click="detectBubble">
  <a @click.stop.prevent="onLink" href="https://www.google.com/">onLink</a>
</div>

<form @submit.prevent="onSubmit">...</form>
<input @keyup.enter="onSubmit">
```

a 태그를 클릭하면 `onLink`만 실행된다. 부모의 `detectBubble`은 실행되지 않고, 페이지 이동도 없다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/2e05f188-aa13-4a47-ab9f-d206cb83547d/image.png)


---

### 7. Form Input Bindings

> 사용자 입력값과 JavaScript 데이터를 실시간으로 동기화하는 **양방향 바인딩**이다.
>
- `v-bind`(데이터 → 화면)와 `v-on`(화면 → 데이터)을 함께 써도 되지만, 이 둘을 합친 축약형이 **`v-model`** 이다.

```html
<p>{{ inputText1 }}</p>
<input :value="inputText1" @input="onInput">

<!-- 위와 같은 동작 -->
<p>{{ inputText2 }}</p>
<input v-model="inputText2">
```

```jsx
const inputText1 = ref('')
const inputText2 = ref('')

const onInput = function (event) {
  inputText1.value = event.currentTarget.value
}
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/0309238b-5722-46ae-bd22-b8ad514de3d4/image.png)


#### 다양한 입력 방식

```html
<!-- 단일 체크박스 → true / false -->
<input type="checkbox" id="checkbox" v-model="checked">
<label for="checkbox">{{ checked }}</label>

<!-- 여러 체크박스 → 배열에 선택한 value가 담김 -->
<div>Checked names: {{ checkedNames }}</div>
<input type="checkbox" value="Alice" v-model="checkedNames">
<input type="checkbox" value="Bella" v-model="checkedNames">

<!-- select → 선택한 option 값이 담김 -->
<div>Selected: {{ selected }}</div>
<select v-model="selected">
  <option disabled value="">Please select one</option>
  <option>Alice</option>
  <option>Bella</option>
</select>
```

```jsx
const checked = ref(false)
const checkedNames = ref([])
const selected = ref('')
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/775f434b-0f77-415d-9ca6-0c78be6219c3/image.png)


#### v-model 수식어

| 수식어 | 동작 |
| --- | --- |
| `.lazy` | 입력을 마치고 포커스를 옮길 때 반영 |
| `.number` | 입력값을 숫자로 변환 |
| `.trim` | 앞뒤 공백 제거 |****