# JavaScript 기본기 학습 로드맵
 
> FE 개발자를 위한 JavaScript 근본을 다지기 프로젝트

 
## 목차:
 - [1단계: 언어의 뼈대](https://github.com/burningddol/JS-Study---/wiki/1%EB%8B%A8%EA%B3%84:-%EC%96%B8%EC%96%B4%EC%9D%98-%EB%BC%88%EB%8C%80)
 - [2단계: 실행 컨텍스트와 클로저](https://github.com/burningddol/JS-Study---/wiki/2%EB%8B%A8%EA%B3%84:-%EC%8B%A4%ED%96%89-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8%EC%99%80-%ED%81%B4%EB%A1%9C%EC%A0%80)
 - [3단계: this와 함수](https://github.com/burningddol/JS-Study---/wiki/3%EB%8B%A8%EA%B3%84:-this%EC%99%80-%ED%95%A8%EC%88%98)
 - [4단계: 프로토타입과 객체](https://github.com/burningddol/JS-Study---/wiki/4%EB%8B%A8%EA%B3%84:-%ED%94%84%EB%A1%9C%ED%86%A0%ED%83%80%EC%9E%85%EA%B3%BC-%EA%B0%9D%EC%B2%B4)
 - [5단계: 비동기](https://github.com/burningddol/JS-Study---/wiki/5%EB%8B%A8%EA%B3%84:-%EB%B9%84%EB%8F%99%EA%B8%B0)
 - [6단계: 배열/객체 심화와 이터레이션](https://github.com/burningddol/JS-Study---/wiki/6%EB%8B%A8%EA%B3%84:-%EB%B0%B0%EC%97%B4-%EA%B0%9D%EC%B2%B4-%EC%8B%AC%ED%99%94%EC%99%80-%EC%9D%B4%ED%84%B0%EB%A0%88%EC%9D%B4%EC%85%98)
 - 7단계: 모듈 시스템
 - 8단계: DOM과 이벤트

---
 
## 1단계: 언어의 뼈대 (1~2주)
 
### 변수 선언
- `var`, `let`, `const`의 차이
- 호이스팅과 TDZ(Temporal Dead Zone)
 
### 스코프
- 함수 스코프 vs 블록 스코프
- 스코프 체인
- 렉시컬 스코프(정적 스코프)
 
### 데이터 타입
- 원시 타입 7가지 (`Number`, `String`, `Boolean`, `undefined`, `null`, `Symbol`, `BigInt`)
- 참조 타입 (`Object`, `Array`, `Function`)
- 값에 의한 전달 vs 참조에 의한 전달
- `typeof` 연산자와 함정 (`typeof null === "object"`)
 
### 타입 변환
- 암묵적 변환 (Implicit Coercion)
  - `+` 연산자의 문자열 변환
  - `-`, `*`, `/`의 숫자 변환
  - Falsy 값 7가지
- 명시적 변환 (Explicit Coercion)
  - `Number()`, `String()`, `Boolean()`
  - `parseInt()`, `parseFloat()`
  - 단항 `+` 연산자, `!!` 이중 NOT
 
### 동등 연산자
- `==` vs `===`
- `null == undefined`이 true인 이유
 
### 최신 문법 필수
- 옵셔널 체이닝 (`?.`)
- 널 병합 연산자 (`??`)
- `??` vs `||`의 차이 (falsy vs nullish)
 
> **핵심**: JS 엔진이 코드를 어떤 순서로 읽는지(생성 단계 → 실행 단계) 감을 잡는 것
 
---
 
## 2단계: 실행 컨텍스트와 클로저 (2~3주)
 
### 실행 컨텍스트
- 실행 컨텍스트의 생성과 소멸 과정
- 전역 실행 컨텍스트 vs 함수 실행 컨텍스트
- 실행 컨텍스트 스택 (Call Stack)
 
### 렉시컬 환경
- Lexical Environment 구조
- Environment Record
- Outer Lexical Environment Reference
 
### 변수 환경
- Variable Environment
- Lexical Environment와의 차이
 
### 클로저
- 클로저의 정의와 동작 원리
- 클로저가 만들어지는 조건
 
### 실습 포인트
- 반복문에서의 클로저 문제 (var vs let)
- 데이터 은닉 (private 변수) 구현
- 커링(Currying) 함수 구현
- 메모이제이션 패턴 구현
 
> **핵심**: JS의 가장 중요한 기반 개념 — 시간을 아끼지 말 것
 
---
 
## 3단계: this와 함수 (1~2주)
 
### this 바인딩 규칙 4가지
1. 기본 바인딩 (전역 or undefined)
2. 암시적 바인딩 (객체 메서드 호출)
3. 명시적 바인딩 (`call`, `apply`, `bind`)
4. new 바인딩 (생성자 함수)
 
### 화살표 함수
- 렉시컬 this — 자신만의 this를 갖지 않는 이유
- 화살표 함수를 쓰면 안 되는 경우
 
### call, apply, bind
- 세 메서드의 차이
- 직접 구현해보기 (폴리필)
 
### 실습 포인트
- 콜백에서 this가 꼬이는 상황 일부러 만들어보기
- 이벤트 핸들러에서의 this 문제 해결
 
---
 
## 4단계: 프로토타입과 객체 (1~1.5주)
 
### 프로토타입 체인
- 프로퍼티 탐색 과정
- `__proto__` vs `prototype` vs `Object.getPrototypeOf()`
 
### 객체 생성 패턴
- `Object.create()` 동작 원리
- 생성자 함수 패턴
- ES6 `class`가 프로토타입의 문법적 설탕임을 확인
 
### 실습 포인트
- class 없이 상속 구현해보기
- `instanceof` 연산자의 동작 원리 이해
 
> **참고**: 요즘 실무에서는 class 문법이 표준이므로, 프로토타입은 동작 원리를 이해하는 수준이면 충분. 깊이 파기보다 5단계 비동기에 시간을 더 투자할 것
 
---
 
## 5단계: 비동기 (2~3주)
 
### 비동기 동작 원리
- 콜 스택 (Call Stack)
- Web APIs
- 태스크 큐 (Macrotask Queue)
- 마이크로태스크 큐 (Microtask Queue)
- 이벤트 루프 (Event Loop)
- 태스크 큐 vs 마이크로태스크 큐 실행 순서
 
### 학습 순서
1. **콜백 패턴** — 비동기의 기본 형태 이해
2. **콜백 헬 경험** — 왜 Promise가 필요한지 체감
3. **Promise**
   - Promise의 3가지 상태 (pending, fulfilled, rejected)
   - then 체이닝
   - `Promise.all` / `Promise.race` / `Promise.allSettled` / `Promise.any`
4. **async/await**
   - Promise를 어떻게 감싸는지 이해
   - 순차 실행 vs 병렬 실행 (`await` 남용 주의)
 
### 에러 핸들링 (비동기 통합)
- `try-catch` 기본 동작
- Promise에서의 에러 전파 (`.catch()`, unhandled rejection)
- async/await에서의 `try-catch`
- 커스텀 에러 클래스 만들기
- 에러 전파 방향 이해 (throw → 호출 스택 거슬러 올라감)
 
### 체크 포인트
- `setTimeout(fn, 0)`이 즉시 실행되지 않는 이유를 설명할 수 있어야 함
- Promise.reject()를 catch하지 않으면 어떻게 되는지 설명할 수 있어야 함
- `Promise.all` vs `Promise.allSettled`의 차이를 설명할 수 있어야 함
 
---
 
## 6단계: 배열/객체 심화와 이터레이션 (1~2주)
 
### 배열 메서드 심화
- `map`, `filter`, `reduce`, `forEach`의 동작 원리
- `reduce`로 `map`과 `filter` 직접 구현
- `find`, `some`, `every`, `flatMap`
 
### 구조 분해와 스프레드
- 구조 분해 할당 (배열, 객체, 중첩, 기본값)
- 스프레드 연산자 (`...`)
- Rest 파라미터
 
### 복사
- 얕은 복사 vs 깊은 복사
- `structuredClone()` — 깊은 복사의 현대적 방법
- `JSON.parse(JSON.stringify())`의 한계
 
### 실용 패턴
- 디바운스(debounce) 직접 구현
- 스로틀(throttle) 직접 구현
 
### 심화 (선택)
- 이터러블 / 이터레이터 프로토콜
- 제너레이터 함수
 
---
 
## 7단계: 모듈 시스템 (1주)
 
### ES Modules
- `import` / `export` / `export default`
- Named export vs Default export
- 동적 import (`import()`)
 
### CommonJS
- `require` / `module.exports`
- ES Modules와의 차이
 
### 실무 연결
- 순환 참조(Circular Dependency) 문제
- 트리 쉐이킹(Tree Shaking) 개념
- 번들러(Webpack, Vite)가 모듈을 처리하는 방식 개요
 
> **핵심**: 프레임워크나 빌드 도구를 쓰기 전에 모듈 시스템을 이해해야 막히지 않음
 
---
 
## 8단계: DOM과 이벤트 (1주)
 
### DOM 조작
- DOM 트리 구조 이해
- 요소 선택 (`querySelector`, `getElementById` 등)
- 요소 생성, 추가, 삭제
 
### 이벤트 흐름
- 캡처링 → 타겟 → 버블링
- 이벤트 위임 패턴 (Event Delegation)
- `preventDefault` vs `stopPropagation`
 
### 실습 프로젝트
- 바닐라 JS로 투두 앱 만들기
- 바닐라 JS로 탭 UI 만들기
 
> **참고**: React/Vue에서도 이벤트 버블링과 위임 개념은 계속 나오므로 확실히 이해할 것. 단, DOM 직접 조작에 오래 머무르지 말고 프레임워크 학습으로 넘어갈 것
 
---
 
## 보너스: 기본기 위에 쌓으면 좋은 것들
 
기본 커리큘럼을 마친 후 여유가 있다면 아래 주제를 추가로 학습하세요.
 
- **메모리와 성능**: 가비지 컬렉션 원리, 메모리 누수 패턴 (클로저 남용, 이벤트 리스너 미해제, 타이머 미정리), `WeakMap` / `WeakRef`
- **실전 패턴 구현**: `Promise.all` 직접 구현, 옵저버 패턴 구현, `Array.prototype.map` 폴리필
- **TypeScript 기초**: JS 기본기가 탄탄하면 TS 전환이 훨씬 수월함 — 실무에서는 TS가 사실상 필수
 
---
 
## 추천 학습 자료
 
| 자료 | 용도 |
|------|------|
| [모던 JavaScript 튜토리얼 (ko.javascript.info)](https://ko.javascript.info/) | 메인 교재 — 한국어, 무료, 체계적 |
| You Don't Know JS 시리즈 | 깊이 파고 싶을 때 참고 |
| [JavaScript Visualizer 9000](https://www.jsv9000.app/) | 이벤트 루프 시각적 이해 |
| 브라우저 개발자 도구 콘솔 | 모든 코드를 직접 쳐보는 용도 |
 
---
 
## 학습 원칙
 
1. **읽기만 하지 말 것** — 모든 코드는 콘솔에서 직접 실행
2. **결과를 먼저 예측할 것** — 코드를 보고 출력을 종이에 적은 후 확인
3. **설명할 수 있어야 이해한 것** — 남에게 말로 설명 못 하면 아직 부족한 것
4. **완벽하게 끝내고 넘어갈 것** — 각 단계 체크포인트를 통과하기 전에 다음으로 가지 않기
 