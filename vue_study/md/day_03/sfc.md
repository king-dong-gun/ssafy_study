### 1. Component

> 웹 페이지를 구성하는 **재사용 가능한 UI 코드 블록**이다.
>
- UI를 독립적이고 재사용 가능한 부분으로 나눠 각각 따로 다룰 수 있다.
- 애플리케이션은 자연스럽게 **중첩된 컴포넌트의 트리** 형태로 구성된다.

```
        <Root>
   ┌──────┼──────┐
<Header> <Main> <Aside>
          │       │
   <Article>x2  <Item>x3
```

> 애플리케이션 만들기는 **집 짓기**와 같다. 모든 가구를 한 방에 몰아넣지 않고, 용도에 맞게 설계한 방(컴포넌트)을 조립해 하나의 집(앱)을 완성한다.
>

---

### 2. Single-File Components (SFC)

> 컴포넌트의 템플릿, 로직, 스타일을 **하나의 파일(*.vue)로 묶은** 특수한 파일 형식이다.
>
- 구조는 `<template>`, 로직은 `<script>`, 스타일은 `<style>`이 담당한다.
- 파일 **유형**(HTML/CSS/JS)이 아니라 **사용 목적**(컴포넌트) 단위로 코드를 묶는다.

```html
<!-- MyComponent.vue -->
<template>
  <div class="greeting">{{ msg }}</div>
</template>

<script setup>
import { ref } from 'vue'
const msg = ref('Hello World!')
</script>

<style scoped>
.greeting {
  color: red;
}
</style>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/1c36c5bd-e8f2-474b-8c5e-4c4ddbcee14e/image.png)


- 세 블록의 작성 순서는 상관없지만, 보통 **template → script → style** 순서로 쓴다.

#### SFC 구성요소

| 블록 | 규칙 | 역할 |
| --- | --- | --- |
| `<template>` | 파일당 **하나만** | 컴포넌트의 HTML 구조 |
| `<script setup>` | 파일당 **하나만** | 컴포넌트의 로직. 선언한 변수·함수를 템플릿에서 바로 사용 |
| `<style scoped>` | **여러 개** 작성 가능 | scoped가 있으면 CSS가 현재 컴포넌트에만 적용 |

#### CDN 방식 vs. `<script setup>`

| 구분 | CDN 방식 (지난 시간) | `<script setup>` (오늘부터) |
| --- | --- | --- |
| 불러오기 | `const { createApp, ref } = Vue` | `import { ref } from 'vue'` |
| 코드 위치 | `setup() { ... }` 안 | `<script setup>` 바로 아래 |
| 템플릿에 넘기기 | `return { msg }` **필수** | 선언만 하면 **자동으로** 사용 |
| 마운트 | 같은 파일에서 `createApp().mount()` | main.js가 담당 |

> `<script setup>`은 주방에서 만든 요리를 **전부 자동으로 서빙대에 올려 주는** 방식이다. return을 빼먹는 실수가 사라진다.
>

#### SFC는 바로 실행할 수 없다

- .vue 파일은 브라우저가 이해하지 못하므로, **빌드(build)** 해서 일반 JS/CSS로 바꾼 뒤에 실행해야 한다.
- 실제 프로젝트에서는 Vite 같은 공식 빌드 도구를 쓴다.

---

### 3. SFC build tool

#### Vite

> 빠른 개발 환경을 위한 **프론트엔드 빌드 도구이자 개발 서버**이다.
>
- 개발 서버가 매우 빨리 시작되고, 코드를 고치면 거의 즉시 화면에 반영된다.
- 배포할 때는 파일을 최적화해 **묶어 준다(번들링)**.

#### NPM (Node Package Manager)

> **Node.js의 기본 패키지 관리자**이다.
>
- JavaScript 패키지 저장소이자, 패키지를 내려받고 관리하는 명령어 도구이다.
- 사용한 패키지 목록과 버전을 package.json에 기록해, 다른 환경에서도 같은 개발 환경을 만들 수 있다.

#### Node.js

- 브라우저 밖에서 JavaScript를 실행하게 해 주는 환경이다.
- 우리 수업에서는 서버가 아니라 **개발 도구(Vite, npm)를 실행하는 용도**이다. 서버는 계속 Django가 맡는다.

```bash
node -v   # 22.18 이상 또는 24.12 이상이어야 한다 (낮으면 npm run dev에서 에러)
```

---

### 4. Vue Project 만들기

#### 1) 프로젝트 생성

```bash
$ npm create vue@latest
```

- $로 시작하는 코드는 **터미널에 입력하는 명령어**라는 뜻이다. ($는 입력하지 않는다)

#### 2) 생성 시 질문

- **Project name** : 프로젝트 폴더 이름이다. enter만 치면 vue-project로 정해진다.
- **Use TypeScript?** : TypeScript를 쓸지 묻는다.
    - 실수로 TypeScript를 선택했다면 **폴더를 지우고 다시 만드는 것**이 가장 빠르다.
- **Select features to include** : Router, Pinia 같은 추가 기능을 넣을지 묻는다.
- **Select experimental features** : 실험 중인 기능을 넣을지 묻는다.
- **Skip all example code and start with a blank Vue project?** : 예시 코드를 빼고 빈 프로젝트로 시작할지 묻는다.

#### 3) 폴더 이동 → 패키지 설치 → 서버 실행

```bash
$ cd vue-project
$ npm install
$ npm run dev
```

- `npm install`은 **반드시 package.json이 있는 프로젝트 루트**에서 실행한다.
- `npm run dev` 후 **http://localhost:5173/**에 접속하면 기본 화면이 뜬다.

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/0d5aeda7-3c2c-4361-a1fe-1b3fb5307277/image.png)


---

### 5. 모듈과 번들러

#### Module

> 프로그램을 구성하는 **독립적인 코드 블록** (*.js 파일 하나가 모듈 하나)이다.
>
- 앱이 커질수록 모듈 수가 크게 늘고, 모듈 간 **의존성**이 깊어져 문제가 어디서 났는지 찾기 어려워진다.
- 이 문제를 해결하는 도구가 **Bundler**이다.

#### Bundler

> 여러 모듈과 파일을 하나(혹은 여러 개)의 번들로 **묶어** 최적화하는 도구이다.
>
- Vite는 **Rolldown**이라는 번들러를 쓰고, 설정을 미리 다 해 두어서 개발자가 따로 신경 쓸 필요가 없다.

```
[ 모듈 ]
App.vue · components/*.vue · main.js · utils.js · node_modules/vue
                         │
                         ▼
[ 번들러 (Vite) ]  npm run build
의존성 그래프 작성 → .vue를 JS로 변환 → 안 쓰는 코드 제거 → 압축
                         │
                         ▼
[ 번들 (dist/) ]
index.html · assets/index-xxxx.js · assets/index-xxxx.css
```

- 번들링의 핵심 목표는 파일을 묶어 **HTTP 요청 수를 줄이는 것**이다.
- import하지 않은 코드는 **트리 쉐이킹(Tree Shaking)** 으로 최종 번들에서 자동으로 빠진다.
- 개발 중(npm run dev)에는 묶지 않고 바로 제공하므로 서버가 빨리 뜬다.

> 모듈은 **낱개 부품**, 번들러는 **조립 공장**, 번들은 **포장된 완제품**이다.
>

---

### 6. Vue Project 구조

![](https://velog.velcdn.com/images/king-dong-gun/post/315a5cd1-0906-455c-8e28-699806d01938/image.png)


| 폴더/파일 | 역할 |
| --- | --- |
| public/ | import하지 않는 정적 파일 (favicon.ico, robots.txt). `/icon.png`처럼 절대 경로로 참조 |
| src/ | 실제로 작업할 소스 코드 대부분이 있는 곳 |
| src/assets/ | 컴포넌트에서 import해서 쓰는 정적 자원(이미지, 폰트, CSS) |
| src/components/ | 재사용할 하위 컴포넌트(.vue)를 모아 두는 폴더 |
| src/App.vue | 앱의 **Root 컴포넌트**. 하위 컴포넌트를 포함하고 전체 레이아웃을 정의 |
| src/main.js | 앱을 초기화하고 App.vue를 DOM에 **마운트하는 시작점** |
| index.html | 브라우저가 처음 받는 유일한 HTML. public/이 아니라 **프로젝트 최상위**에 있음 |
| jsconfig.json | VS Code가 @/ **경로 별칭(alias)** 을 이해하도록 돕는 편집기 설정 |
| vite.config.js | Vite 설정 파일. @를 src로 바꿔 주는 alias 설정도 여기에 있음 |

#### public/ vs. src/assets/

| 구분 | public/ | src/assets/ |
| --- | --- | --- |
| 빌드 시 | 그대로 복사 | 최적화 + 파일명에 해시 추가 |
| 사용법 | /favicon.ico (절대 경로) | `import logo from '@/assets/logo.svg'` |
| 예시 | 파비콘, robots.txt | 컴포넌트에서 쓰는 이미지, CSS |

> public은 택배를 **뜯지 않고 그대로** 전달하고, assets는 물류센터에서 **재포장(압축·이름표 부착)** 한 뒤 전달한다.
>

#### 앱 마운트 흐름

```html
<!-- index.html -->
<div id="app"></div>
<script type="module" src="/src/main.js"></script>
```

```jsx
// main.js
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

1. 브라우저가 index.html을 연다.
2. main.js가 실행되어 앱을 만들고 #app에 장착한다.
3. 루트 컴포넌트 App.vue가 하위 컴포넌트를 모아 #app 안을 채운다.
- 페이지 하나(#app) 안에서 내용만 바꿔 가며 보여 주므로 Vue 앱은 **SPA(Single Page Application)** 이다.

> index.html은 **빈 액자**, main.js는 **액자에 거는 사람**, App.vue는 **그림**이다.
>

---

### 7. 패키지 관리

#### package.json

> 프로젝트의 기본 정보와 패키지 의존성을 정의하는 **"설계도"** 파일이다.
>
- 어떤 패키지를 쓰는지, 어떤 **버전 범위**를 허용하는지 기록한다.
- `npm install` 할 때 이 파일을 보고 무엇을 설치할지 정한다.

```json
"vue": "^3.5.42"
```

- `^3.5.42`는 3.x.x 중 3.5.42 이상이라는 뜻이다. (3.6.0 ⭕, 4.0.0 ❌)
- 설치 시점마다 실제 버전이 달라질 수 있으므로, 실제 버전을 고정하는 파일이 따로 필요하다. → package-lock.json

#### package-lock.json

> package.json을 바탕으로 실제 설치된 패키지의 **"정확한 버전 정보"** 를 기록하는 파일이다.
>
- 협업이나 배포 환경에서도 모든 개발자가 **같은 버전**을 쓰게 한다.
- `npm install` 결과가 반영되어 자동으로 업데이트된다.

#### node_modules

> **실제로 설치된 모든 패키지**가 저장되는 곳이다.
>
- 직접 수정하지 않고, 필요하면 `npm install`로 언제든 다시 만들 수 있다.
- 용량이 매우 커서 Git으로 추적하지 않는다. (.gitignore에 포함)
- 과제를 zip으로 제출하거나 공유할 때는 node_modules를 **빼고** 압축한다. (용량 수백 MB → 수십 KB)

| 파일 | 한 줄 정리 | 비유 |
| --- | --- | --- |
| package.json | 필요한 패키지와 허용 버전 범위 | 집 짓기 전 **재료 목록과 건축 계획서** |
| package-lock.json | 실제로 설치된 정확한 버전 | 물건의 브랜드·생산일이 적힌 **구매 내역서** |
| node_modules | 실제 패키지 파일 | 실제 자재가 쌓여 있는 **자재 창고** |

#### 패키지 관리 주의사항

- package.json과 package-lock.json은 직접 편집하지 말고, `npm install 패키지명`으로 자동 업데이트한다.
- 버전 충돌이나 이상 동작이 의심되면 node_modules를 지우고 다시 npm install한다.

---

### 8. Vue Component 활용

- 컴포넌트는 **① 사전 준비 → ② 파일 생성 → ③ 등록(import)** 3단계로 쓴다.

#### 1) 사전 준비

- 초기에 생성된 컴포넌트를 모두 지우고(App.vue 제외), App.vue 코드를 비운다.

```html
<!-- App.vue -->
<template>
  <h1>App.vue</h1>
</template>

<script setup>
</script>
```

#### 2) 컴포넌트 파일 생성

```html
<!-- components/MyComponent.vue -->
<template>
  <div>
    <h2>MyComponent</h2>
  </div>
</template>

<script setup>
</script>
```

#### 3) 컴포넌트 등록

- App(부모) - MyComponent(자식) 관계가 만들어진다.
- @는 src/ 경로를 뜻하는 약어이다.

```html
<!-- App.vue -->
<template>
  <h1>App.vue</h1>
  <MyComponent />
</template>

<script setup>
import MyComponent from '@/components/MyComponent.vue'
// import MyComponent from './components/MyComponent.vue'  ← 상대 경로로 써도 같다
</script>
```

#### 결과 확인 : Vue DevTools

- 브라우저 확장 : Chrome 웹 스토어에서 Vue.js devtools 설치 → 개발자 도구(F12)의 Vue 탭
- 프로젝트 내장 : `npm run dev` 화면 하단 Vue 로고 버튼 또는 Alt + Shift + D

![](https://velog.velcdn.com/images/king-dong-gun/post/10d7b93f-f1d1-41a8-aeff-9f5d30456f2b/image.png)


#### 하위 컴포넌트 재사용

- MyComponentItem.vue를 만들어 MyComponent의 자식으로 등록한다.
- 한 번 만든 컴포넌트를 여러 번 쓸 수 있다. → **컴포넌트의 재사용성**

```html
<!-- MyComponentItem.vue -->
<template>
  <p>MyComponentItem</p>
</template>
```

```html
<!-- MyComponent.vue -->
<template>
  <div>
    <h2>MyComponent</h2>
    <MyComponentItem />
    <MyComponentItem />
    <MyComponentItem />
  </div>
</template>

<script setup>
import MyComponentItem from '@/components/MyComponentItem.vue'
</script>
```

#### 출력

![](https://velog.velcdn.com/images/king-dong-gun/post/4790082b-2bf4-4b48-9645-d1f88413c90c/image.png)


---

### 9. Virtual DOM

> 가상의 DOM을 메모리에 저장하고, 실제 DOM과 **동기화**하는 프로그래밍 개념이다.
>
- 데이터가 바뀌면 실제 DOM을 바로 건드리지 않고, 가상 DOM에서 먼저 바뀐 점을 계산한다.
- 계산된 **최소한의 변경 사항만** 실제 DOM에 한 번 적용해 불필요한 렌더링을 줄인다.

#### 내부 렌더링 과정

```
템플릿 ─①컴파일→ 렌더 함수 코드 ─②결과 반환→ 가상 DOM 트리 ─③마운트/패치→ 실제 DOM
                     ↑                          │
                     └──── ④ 컴포넌트 반응형 상태 ┘ (종속성 추적 → 다시 렌더 실행)
```

1. 템플릿을 **렌더 함수 코드**로 변환한다.
2. 렌더 함수로 **가상 DOM**을 만든다.
3. 가상 DOM을 **실제 DOM에 마운트**한다.
4. 반응형 상태가 바뀌면 새 가상 DOM을 만들어 이전과 비교하고, **바뀐 부분만** 실제 DOM에 반영한다.

#### 주의사항 : 실제 DOM에 직접 접근하지 않는다

- `querySelector`, `createElement`, `addEventListener` 같은 DOM 접근 메서드를 쓰지 않는다.
- 직접 건드리면 데이터와 화면이 어긋나고(상태 불일치), 렌더링을 예측할 수 없게 된다.
- 꼭 접근해야 하면 `ref` 속성과 `useTemplateRef()`로 참조한다. (Vue 3.5+)

```html
<!-- TemplateRefInput.vue -->
<template>
  <input ref="my-input" placeholder="새로고침하면 자동으로 포커스">
</template>

<script setup>
import { useTemplateRef, onMounted } from 'vue'

// 템플릿의 ref 이름(문자열)과 연결
const input = useTemplateRef('my-input')

onMounted(() => {
  console.log(input.value) // <input>
})
</script>
```

- DOM은 마운트된 뒤에 생기므로 `onMounted` 안에서 접근한다.

---

### 10. Composition API & Options API

| 구분 | Composition API | Options API |
| --- | --- | --- |
| 방식 | import한 API 함수로 컴포넌트 로직 정의 | data, methods, mounted 같은 객체로 로직 정의 |
| 버전 | **Vue 3 권장 방식** | Vue 2 방식 (Vue 3에서도 지원) |
| 값 접근 | .value | this |

```html
<!-- Composition API -->
<template>
  <button @click="increment">{{ count }}</button>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const count = ref(0)
const increment = function () { count.value++ }

onMounted(() => {
  console.log(`숫자 세기의 초기값은 ${count.value}`)
})
</script>
```

```html
<!-- Options API -->
<template>
  <button @click="increment">{{ count }}</button>
</template>

<script>
export default {
  data() { return { count: 0 } },
  methods: {
    increment() { this.count++ }
  },
  mounted() {
    console.log(`숫자 세기의 초기값은 ${this.count}`)
  }
}
</script>
```

---

### 11. 참고

#### Single Root Element

- 모든 컴포넌트에는 **최상단 HTML 요소** 하나를 두는 것이 권장된다. (Vue 3는 여러 루트도 허용)
- 루트가 하나여야 부모의 scoped 스타일이 붙을 위치가 분명하다.

```html
<!-- ❌ bad -->
<template>
  <h2>Heading</h2>
  <p>Paragraph</p>
</template>
```

```html
<!-- ⭕ good -->
<template>
  <div>
    <h2>Heading</h2>
    <p>Paragraph</p>
  </div>
</template>
```

#### CSS scoped

- `<style scoped>`를 쓰면 스타일이 **현재 컴포넌트 내부 요소에만** 적용된다.
- scoped를 빼면 스타일이 **전역**에 적용되어, 다른 컴포넌트의 div에도 같은 스타일이 붙는다.

**부모-자식 관계에서의 스타일 전파**

- 원칙적으로 부모의 scoped 스타일은 자식에게 영향을 주지 않는다.
- 단, **자식 컴포넌트의 최상위 요소(root element)** 는 부모의 scoped 스타일도 받는다.
- 부모가 자식의 바깥 크기나 마진을 조정해 **레이아웃**을 잡을 수 있도록 일부러 그렇게 설계되었다.

```html
<!-- App.vue -->
<template>
  <h1>App.vue</h1>
  <MyComponent />
</template>

<style scoped>
div {
  color: red;
}
</style>
```

```html
<!-- MyComponent.vue -->
<template>
  <div>
    <h2>MyComponent</h2>
  </div>
</template>
```

#### 출력

!image.png

- MyComponent의 최상위 div는 부모의 CSS 영향을 받으므로 빨간색이 된다.
- scoped를 붙이면 Vue가 요소에 data-v-xxxx 속성을 붙이고 선택자를 `div[data-v-xxxx]`로 바꾼다. 개발자 도구 Elements 탭에서 확인할 수 있다.
- App 컴포넌트를 제외한 **나머지 컴포넌트는 모두 scoped 스타일을 쓰는 것**을 권장한다.

#### Scaffolding (스캐폴딩)

- 새 프로젝트를 시작할 때 **초기 구조와 코드를 자동으로 만들어 주는** 기능이다.
- `npm create vue@latest`가 바로 스캐폴딩이다.