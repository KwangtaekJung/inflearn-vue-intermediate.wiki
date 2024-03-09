## [Wiki Home](https://github.com/KwangtaekJung/KwangtaekJung.github.io/wiki)
## 섹션 0. 강의 오리엔테이션
- 강의 소개
- 개발 환경 설정 및 깃헙 리포지토리 클론
  - https://github.com/joshua1988/vue-intermediate

## 섹션 1. Todo App - 프로젝트 소개 및 구성
- 뷰 CLI로 프로젝트 생성하기
  - vue upgrade
    - `npm install -g @vue/cli` or `yarn global add @vue/cli`
  - 프로젝트 생성
    - 방법1)
      ```
      vue create vue-todo
      cd vue-todo
      npm run serve
      ```
    - 방법2)
      ```
      vue init webpack-simple vue-todo
      cd vue-todo
      npm i
      npm run dev
      ```
   
- 프로젝트 소개 및 컴포넌트 설계 방법


## 섹션 2. Todo App - 프로젝트 구현
- 컴포넌트 생성 및 등록하기

- 파비콘, 아이콘, 폰트, 반응형 태그 설정하기
  - mata viewport
  - [파비콘 생성 사이트](https://www.favicon-generator.org/)
  - Font Awesome
  - Google Font Ubuntu
    ```
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    ```

- TodoHeader 컴포넌트 구현

- TodoInput 컴포넌트의 할 일 저장 기능 구현

- TodoInput 컴포넌트 코드 정리 및 UI 스타일링

- TodoList 컴포넌트의 할 일 목록 표시 기능 구현

- TodoList 컴포넌트 UI 스타일링

- TodoList 컴포넌트 할 일 삭제 기능 구현

- TodoList 컴포넌트의 할 일 완료 기능 구현

- TodoFooter 컴포넌트 구현

- 깃헙 브랜치 안내


## 섹션 3. Todo App - 애플리케이션 구조 개선하기
- 현재 앱 구조의 문제점 진단 및 개선된 앱 구조 소개
  - 기존 개선
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/b068ed02-b7d2-4751-8871-99e5e72ffc45" width=500>
  - 변경된 구조
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/df642b42-3fb0-448d-8663-9c374f674549" width=500>


- [리팩토링] 할 일 목록 표시 기능

- [리팩토링] 할 일 추가 기능

- [리팩토링] 할 일 삭제 기능

- [리팩토링] 할 일 완료 기능

- [리팩토링] 할 일 모두 삭제 기능

- 리팩토링이 완료된 애플리케이션 정리


## 섹션 4. Todo App - 사용자 경험 개선
- 모달 컴포넌트 등록
  - [모달 코드 안내 링크](https://v2.vuejs.org/v2/examples/modal.html)

- [퀴즈] 모달 컴포넌트의 slot 소개 및 퀴즈 안내

- [퀴즈] slot 퀴즈 풀이 및 모달 컴포넌트 기능 구현

- 트렌지션 소개 및 구현
  - https://v2.vuejs.org/v2/guide/transitions

## 섹션 5. 강의 중간 정리
- 강의 중간 정리


## 섹션 6. ES6 for Vue.js - 오리엔테이션
- ES6 강의 개요 및 목표 소개
  - ES6의 여러가지 문법 중 Vue.js 코딩을 간편하게 해주는 문법 학습

- ES6 배경과 Babel 소개
  - ES6
    - ECMAScript 2015와 동일한 용어
    - 최신 Front-End Framwork 인 React, Angular, Vue에서 권고하는 언어 형식
    - ES5에 비해 문법이 간결해져서 익숙해지면 코딩이 편해짐.
  - Babel
    - 구 버전 브라우저 중에서는 ES6의 기능을 지원하지 않는 브라우저가 있으므로 transpilling이 필요함.
    - ES6 문법을 각 브라우저의 호환 가능한 ES5로 변환하는 컴파일러
    - https://babeljs.io

## 섹션 7. ES6 for Vue.js - const & let

- const & let 소개
  - 새로운 변수 선언 방식
  - 블록 단위 {}로 변수의 범위가 제한되었음.
  - const: 한번 선언한 값에 대해서는 `변경`할 수 없음 (상수 개념)
  - let: 한번 선언한 값에 대해서 다시 `선언`할 수 없음

- [ES5의 주요 특징]변수 스코프와 호이스팅
  - 변수의 Scope
    - 기존 자바스크립트(ES5)는 {}에 상관없이 스코프가 설정됨.
  - Hoisting
    - Hoisting 이란 선언한 함수와 변수를 해석기가 가장 상단에 있는 것처럼 인식한다.
    - js 해석기는 코드의 라인 순서와 관계없이 `함수 선언식`과 `변수`를 위한 메모리 공간을 먼저 확보한다.
      - 함수 선언식 vs 함수 표현식 ==> 함수 표현식은 해당 사항 없음에 주의할 것!!
        ```
        function sum() {         ==> 함수 선언식(function statement)
            return 10 + 20;
        }
        ```
        ```
        var sum = function() {    ==> 함수 표현식(function expression)
            return 10 + 20;
        }
        ```
    - 따라서, function a()과 var는 코드의 최상단으로 끌어 올려진 것(hoisted)처럼 보인다.

- const와 let 추가 설명 및 정리
  - ES6의 const, let은 {} 단위로 변수의 범위가 제한됨.
  - const로 지정한 값은 변경이 불가능하나, 객체나 배열의 내부는 변경할 수 있다.
    ```
    const a = {};
    a.num = 10;
    const b = [];
    b.push(200);
    ```

- [리팩토링] const와 let


## 섹션 8. ES6 for Vue.js - 화살표 함수

- 화살표 함수 소개 및 설명
  - 함수를 정의할 때 `function`이라는 키워드를 사용하지 않고 `=>`로 대체한다.
  - 흔히 사용하는 콜백 함수의 문법을 간결화할 수 있다.
    ```
    // ES5 함수 표현식
    var sum = function(a, b) {
      return a + b;
    };

    // ES6의 함수 표현식
    var sum = (a, b) => {
      return a + b;
    }
    ```
  - 화살표 함수 사용 예시
    ```
    // ES5
    var arr = ["a", "b", "c"];
    arr.forEach(function(value) {
      console.log(value);
    });

    // ES6
    var arr = ["a", "b", "c"];
    arr.forEach(value => console.log(value));
    ```
- 화살표 함수 실습


## 섹션 9. ES6 for Vue.js - Enhanced Object Literals

- 속성 메서드의 축약 특징 설명
  ```
  // ES5
  var dictionary = {
    lookup: function() {
      console.log('found sth');
    }
  }
  // ES6
  var dictionary = {
    lookup() {
      console.log('found sth');
    }
  }
  ```
- [리팩토링] 속성 메서드의 축약 특징 리팩토링

- 속성명의 축약 특징 설명
  - 객체의 `속성명`과 `값`이 동일할 때 축약 가능
  ```
  var figures = 10;
  var dictionary = {
    // figures: firures
    figures
  };
  ```

- [리팩토링] 속성명의 축약 특징 리팩토링


## 섹션 10. ES6 for Vue.js - Modules
- Modules
  - 자바 스크립트 모듈화 방법
  - 자바 스크립트 모듈 로더 라이브러리(AMD, Commons JS) 기능을 js 언어 자체에서 지원
  - 호출되기 전까지는 코드 실행과 동작을 하지 않는 특징이 있음.
    ```
    // libs/math.js
    export function sum(x, y) {
      return x + y;
    }
    export var pi = 3.141593;

    // main.js
    import {sum} from 'libs/math.js'
    sum(1, 2);
    ```
  - Vue.js에서 마주칠 `default` export
    ```
    // util.js
    export default function(x) {
      return console.log(x);
    }

    // main.js
    import util from 'util.js';
    console.log(util);
    util("hi");

    // app.js
    import log from 'util.js';
    console.log(log);
    log("hi");
    ```

## 섹션 11. Vuex - 소개

- Vuex 소개
  - 상태 관리 라이브러리
  - 복잡한 애플리케이션의 컴포넌트들을 효율적으로 관리하기 위한 라이브러리
  - 데이터를 Store라는 곳을 통해서 관리하고 프로젝트에 존재하는 모든 컴포넌트들이 이 Store를 사용하는 방식이다.

- Flux와 MVC 패턴 소개 및 Flux 등장 배경
  - Vuex란?
    - 무수히 많은 컴포넌트의 데이터를 관리하기 위한 상태 관리 패턴이자 라이브러리
    - React의 Flux 패턴에서 기인함.
    - Vue.js 중고급 개발자로 성장하기 위한 필수 관문
  - Flux란?
    - MVC 패턴의 복잡한 데이터 흐름 문제를 해결하는 개발 패턴 - Undirectional data flow
    - Action -> Dispatcher -> Model -> View
      1. action: 화면에서 발생하는 이벤트 또는 사용자의 입력
      2. dispatcher: 데이터를 변경하는 방법, 메서드
      3. model: 화면에 표시할 데이터
      4. view: 사용자에게 비춰지는 화면
  - MVC 패턴과 Flux 패턴 비교
    - MVC 패턴
      - Controller -> Model <-> View
    - Flux 패턴
      - Action -> Dispatcher -> Model -> View
    - MVC 패턴의 문제점
      - 기능 추가 및 변경에 따라 생기는 문제점을 예측할 수 없음. 예) 페이스북 채팅 화면
      - 앱이 복잡해지면서 생기는 업데이트 루프
      - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/fab65eac-6c1d-4d15-88e8-4e506dccd130" width=600>
    - Flux 패턴의 단방향 데이터 흐름
      - 데이터의 흐름이 여러 갈래로 나뉘지 않고 단방향으로만 처리
      - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/c56b98fa-d0c9-4d5e-80a6-38d3ce848f4e" width=600>

- Vuex가 필요한 이유, Vuex 컨셉, Vuex 구조
  - Vuex가 왜 필요할까?
    - 복잡한 애플리케이션에서 컴포넌트의 개수가 많아지면 컴포넌트 간에 데이터 전달이 어려워진다.
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/c0f19425-8fdf-4d03-975e-bae07456ec57" width=500>
  - 이벤트 버스로 해결?
    - 어디서 이벤트를 보냈는지 혹은 어디서 이벤트를 받았는지 알기 어려움
      ```
      // Login.vue
      eventBus.$emit('fetch', loginInfo);
      // List.vue
      eventBus.$on('display', data => this.displayOnScreen(data));
      // Chart.vue
      eventBus.$emit('refreshData', charData);
      ```
    - 컴포넌트 간 데이터 전달이 명시적이지 않음.
  - Vuex로 해결할 수 있는 문제
    - MVC 패턴에서 발생하는 구조적 오류
    - 컴포넌트 간 데이터 전달 명시
    - 여러 개의 컴퍼넌트에서 같은 데이터를 업데이트 할 때 동기화 문제
  - Vuex 컨셉
    - State: 컨포넌트 간에 공유하는 데이터 `data()`
    - View: 데이터를 표시하는 화면 `template`
    - Action: 사용자의 입력에 따라 데이터를 변경하는 `methods`
  - Vuex 구조
    - 컴포넌트 -> 비동기 로직(Actions) -> 동기 로직(Mutations) -> 상태(State)
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/7dbcd697-84ae-43c0-b8f9-b6141c44e952" width=600>

  - 참고
    - [자바스크립트 비동기 처리와 콜백 함수 글 링크(클릭)](https://joshua1988.github.io/web-development/javascript/javascript-asynchronous-operation/) [자바스크립트 Promise 쉽게 이해하기 글 링크(클릭)](https://joshua1988.github.io/web-development/javascript/promise-for-beginners/)

## 섹션 12. Vuex- 주요 기술 요소

- Vuex 설치 및 등록
  - Vuex 설치하기
    - Vuex는 싱글 파일 컴포넌트 체계에서 NPM 방식으로 라이브러리를 설치하는게 좋다.
      - `npm install vuex --save`
    - ES6와 함께 사용해야 더 많은 기능과 이점을 제공받을 수 있음.
    - 참고
      - 2022년 2월 7일부터 Vuex 라이브러리를 설치할 때 아래와 같이 라이브러리 버전을 명시해 주셔야 합니다 :)
        - `npm i vuex@3.6.2`
      - 위 변화와 관련하여 간단하게 글을 정리했습니다. 궁금하신 분들은 참고해 주세요 :)
      - [라이브러리 버전과 공식 문서 주소 변경](https://joshua1988.github.io/web-development/vuejs/vue3-as-default/)

- state와 getters 소개
  - Vuex 기술 요소
    - state: 여러 컴포넌트에 공유되는 데이터 `data`
      ```
      // Vue
      data: {
        message: 'Hello Vue.js'
      }
      // Vuex
      state: {
        message: 'Hello Vue.js'
      }
      ```
      ```
      <!-- Vue -->
      <p>{{ message }}</p>
      <!-- Vuex -->
      <p>{{ this.$store.state.message }}</p>
      ```
    - getters: 연산된 state 값을 접근하는 속성, `computed`처럼 미리 연산된 값을 접근하는 속성
    - mutations: state 값을 변경하는 이벤트 로직, 메서드 `methods`
    - actions: 비동기 처리 로직을 선언하는 메서드 async `methods`

- [리팩토링] state 속성 적용

- mutations와 commit() 형식 소개
  - `state`의 값을 변경할 수 있는 유일한 방법이자 메서드
  - `mutations`은 commit()으로 동작시킨다.
    ```
    // store.js
    state: { num: 10 },
    mutations: {
      printNumbers(state) {
        return state.num
      },
      sumNumbers(state, anotherNum) {
        return state.num + anotherNum;
      }
    }

    // App.vue
    this.$store.commit('printNumbers');
    this.$store.commit('sumNumbers', 20);
    ```
  - state를 변경하기 위해 mutations을 동작시킬 때 인자(payload)를 전달할 수 있음.
    - 통상적으로 payload라는 파라미터 이름을 사용한다.

- [리팩토링&퀴즈] mutations 적용 및 퀴즈 안내

- [리팩토링&퀴즈] mutations 퀴즈 풀이 및 할 일 지우기 기능 구현

- [리팩토링] mutations로 할 일 추가, 완료, 모두 삭제 구현

- 왜 mutations로 상태를 변경해야 하는가?
  - 여러 개의 컴포넌트에서 아래와 같이 state 값을 변경하는 경우 어느 컴포넌트에서 해당 state를 변경했는지 추적하기가 어렵다.
    ```
    methods: {
      increaseCounter() { this.$store.state.counter++; }
    }
    ```
  - 특정 시점에 어떤 컨포넌트가 state를 접근하여 변경한 건지 확인하기 어렵기 때문
  - 따라서, 뷰의 반응성을 거스르지 않게 명시적으로 상태 변화를 수행.

- actions 소개 및 예제
  - actions란?
    - 비동기 처리 로직을 선언하는  메서드. 비동기 로직을 담당하는 mutations
    - 데이터 요청, Promise, ES6 async와 같은 비동기 처리는 모두 actions에 선언
    ```
    // store.js
    state: { num: 10 },
    mutations: {
      doubleNumber(state) {
        state.num * 2;
      }
    },
    actions: {
      delayDoubleNumber(context) {
        context.commit('doubleNumber');
      }
    }
    // App.vue
    this.$store.dispatch('delayDoubleNumber');
    ```
  - actions 비동기 코드 예제1
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/baab6ea1-63c6-45e1-aa96-56c0b0879d38" width=650>
  - actions 비동기 코드 예제2
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/bc74d1ac-e4e8-4ff1-9b57-fe17eb508e2a" width=650>

- 왜 actions에 비동기 로직을 선언해야 하는가?
  - 언제 어느 컴포넌트에서 해당 state를 호출하고, 변경했는지 확인하기가 어려움.
  - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/01c8f3ff-5432-4949-bb1c-fc6bbd000efb" width=550>
    - 여러 개의 컴포넌트에서 mutations로 시간 차를 두고 state를 변경하는 경우
    - state 값의 변화를 추적하기 어렵기 때문에 mutatons 속성에는 동기 처리 로직만 넣어야 한다.

## 섹션 13. Vuex - 헬퍼 함수

- 헬퍼 함수 및 ES6 Spread 연산자 소개
  - 각 속성들을 더 쉽게 사용하는 방법 - Helper
    - Store에 있는 아래 4가지 속성들을 간편하게 코딩하는 방법
      - state -> mapState
      - getters -> mapGetters
      - mutations -> mapMutations
      - actions -> mapActions
  - 헬퍼의 사용법
    - 헬퍼를 사용하고자 하는 vue 파일에서 아래와 같이 해당 헬퍼를 로딩
    - <img src="https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/551ab04c-2802-4ed4-8bdb-fbb9fbd6bb85" width=600>
      - Object Spread Operator
        ```
        let josh = {
          field: 'web',
          language: 'js'
        };
        let developer = {
          nation: 'korea',
          ...josh
        };
        ```
- mapState, mapGetters 소개 및 ES6 Spread 연산자 쓰는 이유
  - mapState
    - Vuex에 선언한 state 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼
      ```
      // App.vue
      import { mapState } from 'vuex'
      computed() {
        ...mapState(['num'])  // ==> num() { return this.$store.state.num; }
      }
      // store.js
      state: {
        num: 10
      }
      ```
      ```
      <!-- <p>{{ this.$store.state.num }}</p> -->
      <p>{{ this.num }}</p>
      ```
  - mapGetters
    - Vuex에 선언한 getters 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼
      ```
      // App.vue
      import { mapGetters } from 'vuex'
      // 예시 헬퍼 미사용) computed() { todoItems() { return this.$store.getters.storedTodoItems; } }
      // 예시 헬퍼 사용1)  computed() { ...mapGetters({ todoItems: 'storedTodoItems' }) }
      // 예시 헬퍼 사용2)  computed() { ...mapGetters(['storedTodoItems']) }  
      computed() { ...mapGetters(['reverseMessage']) }  
      
      // store.js
      getters: {
        reverseMessage(state) {
          return state.msg.split('').reverse().join('');
        }
      }
      ```
      ```
      <!-- <p>{{ this.$store.getters.reverseMessage }}</p> -->
      <p>{{ this.reverseMessage }}</p>
      ```

- [리팩토링] getters와 mapGetters 적용하기

- mapMutations, mapActions 소개 및 헬퍼의 유연한 문법
  - Vuex에 선헌한 mutations 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼
    ```
    // App.vue
    import { mapMutations } from 'vuex'

    methods: {
      ...mapMutations(['clickBtn']),
      authLogin() {},
      displayTable() {}
    }
    // store.js
    mutatinos: {
      clickBtn(state) {
        alret(state.msg);
      }
    }
    ```
  - Vuex에 선헌한 actions 속성을 뷰 컴포넌트에 더 쉽게 연결해주는 헬퍼
  - 헬퍼의 유연한 문법
    - Vuex에 선언한 속석을 그대로 컴포넌트에 연결하는 문법
      ```
      // 배열 리터럴
      ...mapMutations([
        'clickBtn',  // 'clickBtn': clickBtn
        'addNumber'  // addNumber(인자)
      ])
      ```
    - Vuex에 선언한 속석을 컴포넌트의 특정 메서드에다가 연결하는 문법
      ```
      // 객체 리터럴
      ...mapMutations({
        popupMsg: 'clickBtn'  // 컴포넌트 메서드 명: Store의 뮤테이션 명
      })
      ```

- [리팩토링 & 퀴즈] mapMutations 적용 및 퀴즈
- [리팩토링 & 퀴즈] mapMutations 퀴즈 풀이

- 헬퍼 함수가 주는 간편함

- 뷰엑스로 리팩토링한 애플리케이션 구조 분석 및 정리


## 섹션 14. Vuex - 프로젝트 구조화 및 모듈화

- 스토어 속성 모듈화 방법
  - 프로젝트 구조화와 모듈화 방법1
    - Vuex.store({})의 속성을 모듈로 연결한다.
    - ES6의 Import & Export를 이용하여 속성별로 모듈화한다. 

- 스토어 모듈화 방법
  - 프로젝트 구조화와 모듈화 방법2
    - 앱이 비대해져서 1개의 store로는 관리가 힘들 때 modules 속성 사용
      ```
      // store.js
      import Vue from 'vue'
      import Vuex from 'vuex'
      import todo from 'modules/todo.js'
      
      export const store = new Vuex.Store({
        modules: {
          moduleA: todo,  // 모듈 명칭: 모듈 파일명
          todo            // todo: todo
        }
      });

      // todo.js
      const state = {}
      const getters = {}
      const mutations = {}
      const actions = {}
      ```

