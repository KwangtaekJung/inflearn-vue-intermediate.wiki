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
    - ![image](https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/b068ed02-b7d2-4751-8871-99e5e72ffc45)
  - 변경된 구조
    - ![image](https://github.com/KwangtaekJung/inflearn-vue-intermediate/assets/78452555/df642b42-3fb0-448d-8663-9c374f674549)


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
3 강 ∙ 21분
Vuex 소개
미리보기
04:12
Flux와 MVC 패턴 소개 및 Flux 등장 배경
08:27
Vuex가 필요한 이유, Vuex 컨셉, Vuex 구조
09:16

## 섹션 12. Vuex- 주요 기술 요소
10 강 ∙ 1시간 10분
Vuex 설치 및 등록
05:39
state와 getters 소개
05:12
[리팩토링] state 속성 적용
09:44
mutations와 commit() 형식 소개
05:15
[리팩토링&퀴즈] mutations 적용 및 퀴즈 안내
11:47
[리팩토링&퀴즈] mutations 퀴즈 풀이 및 할 일 지우기 기능 구현
08:24
[리팩토링] mutations로 할 일 추가, 완료, 모두 삭제 구현
10:37
왜 mutations로 상태를 변경해야 하는가?
03:42
actions 소개 및 예제
07:35
왜 actions에 비동기 로직을 선언해야 하는가?
02:12

## 섹션 13. Vuex - 헬퍼 함수
8 강 ∙ 50분
헬퍼 함수 및 ES6 Spread 연산자 소개
08:53
mapState, mapGetters 소개 및 ES6 Spread 연산자 쓰는 이유
05:35
[리팩토링] getters와 mapGetters 적용하기
06:52
mapMutations, mapActions 소개 및 헬퍼의 유연한 문법
04:57
[리팩토링 & 퀴즈] mapMutations 적용 및 퀴즈
06:01
[리팩토링 & 퀴즈] mapMutations 퀴즈 풀이
03:24
헬퍼 함수가 주는 간편함
07:11
뷰엑스로 리팩토링한 애플리케이션 구조 분석 및 정리
07:23

## 섹션 14. Vuex - 프로젝트 구조화 및 모듈화
2 강 ∙ 16분
스토어 속성 모듈화 방법
09:09
스토어 모듈화 방법
07:01

