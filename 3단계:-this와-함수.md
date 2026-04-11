# 3단계: this와 함수
 
> this는 JS에서 가장 헷갈리는 개념 중 하나다.
> 다른 언어에서 this는 "자기 자신"을 가리키는 게 고정되어 있지만,
> JS에서 this는 **함수를 어떻게 호출했느냐**에 따라 달라진다.
> 이 규칙을 정리하면 this는 더 이상 헷갈리지 않는다.
 
---
 
## 1. this란 — 핵심 원리
 
---
 
### 1-1. 다른 언어와 다른 점
 
대부분의 언어에서 this는 "이 메서드를 가진 객체"를 가리킨다. 정의할 때 정해진다.
 
JS에서 this는 **정의할 때가 아니라, 호출할 때 정해진다.** 같은 함수라도 호출 방식에 따라 this가 달라진다.
 
```js
function sayName() {
  console.log(this.name);
}
 
const user1 = { name: "철수", sayName: sayName };
const user2 = { name: "영희", sayName: sayName };
 
user1.sayName(); // "철수" — this가 user1
user2.sayName(); // "영희" — this가 user2
 
// 같은 함수인데 호출 방식에 따라 this가 다르다
```
 
this가 뭘 가리키는지는 **4가지 규칙**으로 판단한다. 하나씩 본다.
 
---
 
## 2. 규칙 1: 기본 바인딩
 
---
 
### 2-1. 그냥 함수를 호출하면
 
아무 조건 없이 함수를 호출하면, this는 **전역 객체(window)**를 가리킨다.
 
```js
function showThis() {
  console.log(this);
}
 
showThis(); // window 객체 (브라우저 환경)
```
 
전역에서 var로 선언한 변수는 window의 프로퍼티가 되므로:
 
```js
var name = "전역이름";
 
function sayName() {
  console.log(this.name);
}
 
sayName(); // "전역이름" — this가 window이고, window.name이 "전역이름"
```
 
---
 
### 2-2. strict mode에서는 undefined
 
```js
"use strict";
 
function showThis() {
  console.log(this);
}
 
showThis(); // undefined — strict mode에서는 window가 아니라 undefined
```
 
ES6 모듈(`import`/`export` 쓰는 파일)은 자동으로 strict mode이므로, 요즘 실무에서는 기본 바인딩 시 this가 undefined인 경우가 더 많다.
 
---
 
### 2-3. 정리
 
```
그냥 함수 호출 → this = window (일반 모드)
그냥 함수 호출 → this = undefined (strict mode)
```
 
---
 
## 3. 규칙 2: 암시적 바인딩
 
---
 
### 3-1. 객체의 메서드로 호출하면
 
함수를 **객체의 메서드로** 호출하면, this는 **그 객체**를 가리킨다.
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
user.greet(); // "철수" — user.으로 호출했으므로 this = user
```
 
핵심은 **점(.) 앞에 있는 객체**가 this가 된다는 것이다.
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
const admin = {
  name: "관리자",
  greet: user.greet  // 같은 함수를 참조
};
 
user.greet();  // "철수"   — 점 앞이 user
admin.greet(); // "관리자" — 점 앞이 admin
```
 
---
 
### 3-2. 암시적 바인딩이 풀리는 경우 — 가장 흔한 실수
 
메서드를 변수에 꺼내거나, 콜백으로 넘기면 **점(.) 호출이 사라지면서 this가 풀린다.**
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
// 메서드를 변수에 꺼냄
const fn = user.greet;
fn(); // undefined (또는 window.name)
      // fn()은 그냥 함수 호출 → 기본 바인딩 적용 → this = window 또는 undefined
```
 
단계별로 보면:
 
```
user.greet()  → 점(.) 호출 → this = user ✅
const fn = user.greet  → fn에 함수만 복사됨 (user와의 연결 끊김)
fn()          → 그냥 호출 → 기본 바인딩 → this = window ❌
```
 
**콜백에서도 같은 문제가 발생한다:**
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
// setTimeout에 콜백으로 넘김
setTimeout(user.greet, 100); // undefined
// setTimeout이 내부적으로 fn()처럼 그냥 호출하므로 this가 풀림
```
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
// 배열 메서드에 콜백으로 넘김
const users = ["영희", "민수"];
users.forEach(user.greet); // this가 user가 아님!
```
 
이 문제를 해결하는 방법은 규칙 3(명시적 바인딩)과 화살표 함수에서 다룬다.
 
---
 
### 3-3. 중첩 객체에서의 this
 
```js
const company = {
  name: "회사",
  department: {
    name: "개발팀",
    getName() {
      console.log(this.name);
    }
  }
};
 
company.department.getName(); // "개발팀"
// 점(.) 바로 앞의 객체가 this → department
// company가 아니라 department다
```
 
규칙: **마지막 점(.) 바로 앞의 객체**가 this다.
 
---
 
## 4. 규칙 3: 명시적 바인딩 — call, apply, bind
 
this가 자동으로 결정되는 게 아니라, **개발자가 직접 지정**하는 방법이다.
 
---
 
### 4-1. call — this를 지정해서 즉시 호출
 
```js
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}
 
const user = { name: "철수" };
 
greet.call(user, "안녕", "!"); // "안녕, 철수!"
//          ↑       ↑     ↑
//        this    인자1  인자2
```
 
`call`은 첫 번째 인자가 this가 되고, 나머지 인자는 함수에 **하나씩** 전달된다. 함수를 즉시 실행한다.
 
---
 
### 4-2. apply — call과 같지만 인자를 배열로
 
```js
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}
 
const user = { name: "철수" };
 
greet.apply(user, ["안녕", "!"]); // "안녕, 철수!"
//           ↑     ↑
//         this   인자를 배열로 전달
```
 
`apply`는 `call`과 완전히 같은데, 인자를 **배열**로 넘긴다는 것만 다르다.
 
**call vs apply 기억법:** **a**pply = **a**rray (배열)
 
```js
// call: 인자를 쉼표로 나열
greet.call(user, "안녕", "!");
 
// apply: 인자를 배열로 묶어서
greet.apply(user, ["안녕", "!"]);
 
// 결과는 동일
```
 
요즘은 spread 연산자가 있어서 apply를 쓸 일이 거의 없다:
 
```js
const args = ["안녕", "!"];
greet.call(user, ...args); // spread로 풀면 call로도 배열을 넘길 수 있음
```
 
---
 
### 4-3. bind — this를 지정한 새 함수를 반환 (즉시 실행하지 않음)
 
```js
function greet() {
  console.log(`안녕, ${this.name}`);
}
 
const user = { name: "철수" };
 
const boundGreet = greet.bind(user); // 실행하지 않고, this가 고정된 새 함수를 반환
boundGreet(); // "안녕, 철수"
boundGreet(); // "안녕, 철수" — 몇 번을 호출해도 this는 항상 user
```
 
`bind`는 `call`/`apply`와 달리 **함수를 실행하지 않는다.** this가 영구적으로 고정된 **새로운 함수**를 만들어서 돌려준다.
 
---
 
### 4-4. bind로 암시적 바인딩 풀림 문제 해결
 
```js
const user = {
  name: "철수",
  greet() {
    console.log(this.name);
  }
};
 
// 문제: 변수에 꺼내면 this가 풀림
const fn = user.greet;
fn(); // undefined ❌
 
// 해결: bind로 this를 고정
const boundFn = user.greet.bind(user);
boundFn(); // "철수" ✅
 
// setTimeout에서도 해결
setTimeout(user.greet.bind(user), 100); // "철수" ✅
```
 
---
 
### 4-5. bind로 인자 미리 고정하기 (부분 적용)
 
```js
function multiply(a, b) {
  return a * b;
}
 
const double = multiply.bind(null, 2); // a=2로 고정, this는 필요없으니 null
console.log(double(5));  // 10 — multiply(2, 5)
console.log(double(10)); // 20 — multiply(2, 10)
 
const triple = multiply.bind(null, 3); // a=3으로 고정
console.log(triple(5));  // 15 — multiply(3, 5)
```
 
2단계에서 배운 커링과 비슷한 효과를 bind로도 낼 수 있다.
 
---
 
### 4-6. 세 메서드 정리
 
| | this 지정 | 인자 전달 | 실행 시점 |
|---|---|---|---|
| `call` | O | 하나씩 나열 | **즉시** 실행 |
| `apply` | O | 배열로 묶어서 | **즉시** 실행 |
| `bind` | O | 하나씩 나열 (선택) | 실행 안 함, **새 함수 반환** |
 
---
 
## 5. 규칙 4: new 바인딩
 
---
 
### 5-1. new로 함수를 호출하면
 
`new` 키워드로 함수를 호출하면, this는 **새로 만들어지는 빈 객체**를 가리킨다.
 
```js
function User(name, age) {
  // new로 호출하면 여기서 this = {} (새 빈 객체)
  this.name = name;
  this.age = age;
  // return this; ← 자동으로 이 객체를 반환 (생략되어 있음)
}
 
const user = new User("철수", 25);
console.log(user); // { name: "철수", age: 25 }
```
 
`new`가 내부적으로 하는 일을 풀어쓰면:
 
```js
function User(name, age) {
  this.name = name;
  this.age = age;
}
 
// new User("철수", 25)는 내부적으로 이런 과정을 거친다:
// 1. 빈 객체를 만든다:             const obj = {}
// 2. obj의 프로토타입을 연결한다:    obj.__proto__ = User.prototype
// 3. this를 obj로 바인딩해서 실행:   User.call(obj, "철수", 25)
// 4. obj를 반환한다:                return obj
```
 
---
 
### 5-2. new 없이 호출하면
 
```js
function User(name) {
  this.name = name;
}
 
// new 없이 호출
const user = User("철수"); // this = window (기본 바인딩)
console.log(user);         // undefined — return이 없으므로
console.log(window.name);  // "철수" — window에 name이 추가됨!
```
 
new를 빼먹으면 this가 window가 되어서 전역을 오염시킨다. 이것을 방지하기 위해 ES6에서 `class` 문법이 나왔다 (class는 new 없이 호출하면 에러가 난다).
 
---
 
## 6. 4가지 규칙의 우선순위
 
같은 함수에 여러 규칙이 겹칠 수 있다. 이때 **우선순위**가 있다:
 
```
new 바인딩 > 명시적 바인딩(call/apply/bind) > 암시적 바인딩(점 호출) > 기본 바인딩
```
 
```js
function foo() {
  console.log(this.name);
}
 
const obj = { name: "obj" };
 
// 암시적 vs 명시적 → 명시적 승리
const bound = foo.bind({ name: "bound" });
const obj2 = { name: "obj2", foo: bound };
obj2.foo(); // "bound" — bind가 점 호출보다 우선
 
// 명시적 vs new → new 승리
function Bar(name) {
  this.name = name;
}
 
const BoundBar = Bar.bind({ name: "bound" });
const instance = new BoundBar("new");
console.log(instance.name); // "new" — new가 bind보다 우선
```
 
실무에서 우선순위를 복잡하게 따질 일은 거의 없다. "new > bind/call/apply > 점 호출 > 그냥 호출" 순서만 기억하면 된다.
 
---
 
## 7. this 판별 순서 — 실전 체크리스트
 
this가 뭔지 모르겠을 때 이 순서로 확인한다:
 
```
1. new로 호출했나?         → this = 새로 만든 객체
2. call/apply/bind인가?    → this = 첫 번째 인자로 지정한 객체
3. 점(.)으로 호출했나?      → this = 점 앞의 객체
4. 위 셋 다 아니면?         → this = window (strict mode면 undefined)
5. 화살표 함수인가?         → this 규칙 무시, 아래 섹션에서 설명
```
 
예제로 연습:
 
```js
const obj = {
  name: "obj",
  foo() { console.log(this.name); }
};
 
obj.foo();              // 체크: 점 호출 → this = obj → "obj"
obj.foo.call({name:"X"});// 체크: call → this = {name:"X"} → "X"
 
const fn = obj.foo;
fn();                   // 체크: 그냥 호출 → 기본 바인딩 → undefined 또는 window.name
 
new obj.foo();          // 체크: new → this = 새 객체 → undefined (새 객체에 name 없음)
```
 
---
 
## 8. 화살표 함수의 this
 
---
 
### 8-1. 화살표 함수는 자기만의 this가 없다
 
지금까지 배운 4가지 규칙은 **일반 함수**에만 적용된다. 화살표 함수는 this 규칙이 완전히 다르다.
 
**화살표 함수는 자기만의 this를 만들지 않는다.** 대신 자신이 **정의된 위치**의 this를 그대로 쓴다. 이것을 **렉시컬 this**라고 부른다.
 
2단계에서 배운 렉시컬 스코프와 같은 원리다. 변수를 자기 스코프에서 못 찾으면 바깥 스코프에서 찾듯이, 화살표 함수는 this를 자기한테 없으니까 바깥에서 가져다 쓴다.
 
```js
const user = {
  name: "철수",
 
  // 일반 함수 — 호출 방식에 따라 this가 정해짐
  normalGreet: function() {
    console.log(this.name);
  },
 
  // 화살표 함수 — 정의된 위치의 this를 그대로 씀
  arrowGreet: () => {
    console.log(this.name);
  }
};
 
user.normalGreet(); // "철수" — 점 호출, this = user
user.arrowGreet();  // undefined — 화살표 함수는 점 호출 무시, 바깥(전역)의 this를 씀
```
 
화살표 함수 `arrowGreet`이 정의된 위치는 **객체 리터럴 `{}`** 안이다. 객체 리터럴은 스코프를 만들지 않으므로, 바깥은 전역이다. 따라서 this = window(또는 undefined).
 
---
 
### 8-2. 화살표 함수가 유용한 경우 — 콜백
 
일반 함수에서 가장 흔한 this 문제가 콜백에서 this가 풀리는 것이었다. 화살표 함수로 해결할 수 있다.
 
```js
const user = {
  name: "철수",
  friends: ["영희", "민수", "지연"],
 
  // 문제: 일반 함수 콜백
  showFriendsBroken() {
    this.friends.forEach(function(friend) {
      console.log(`${this.name}의 친구: ${friend}`);
      // this.name = undefined ❌
      // forEach의 콜백은 "그냥 호출"이므로 기본 바인딩 적용
    });
  },
 
  // 해결: 화살표 함수 콜백
  showFriendsFixed() {
    this.friends.forEach((friend) => {
      console.log(`${this.name}의 친구: ${friend}`);
      // this.name = "철수" ✅
      // 화살표 함수는 자기 this가 없으므로 showFriendsFixed의 this를 그대로 사용
      // showFriendsFixed는 점 호출이므로 this = user
    });
  }
};
 
user.showFriendsBroken();
// undefined의 친구: 영희
// undefined의 친구: 민수
// undefined의 친구: 지연
 
user.showFriendsFixed();
// 철수의 친구: 영희
// 철수의 친구: 민수
// 철수의 친구: 지연
```
 
화살표 함수 이전에는 이 문제를 이렇게 해결했다:
 
```js
// 방법 1: this를 변수에 미리 저장
showFriends() {
  const self = this;  // this를 self에 저장
  this.friends.forEach(function(friend) {
    console.log(`${self.name}의 친구: ${friend}`); // self 사용
  });
}
 
// 방법 2: bind
showFriends() {
  this.friends.forEach(function(friend) {
    console.log(`${this.name}의 친구: ${friend}`);
  }.bind(this)); // this를 bind로 고정
}
```
 
화살표 함수가 나온 뒤로는 콜백에서 this 문제가 거의 사라졌다.
 
---
 
### 8-3. 화살표 함수의 this는 바꿀 수 없다
 
화살표 함수는 자기만의 this가 없으므로, call/apply/bind로 this를 바꾸려 해도 무시된다.
 
```js
const arrow = () => {
  console.log(this);
};
 
arrow.call({ name: "강제" });  // window — call 무시됨
arrow.apply({ name: "강제" }); // window — apply 무시됨
 
const bound = arrow.bind({ name: "강제" });
bound(); // window — bind도 무시됨
```
 
---
 
### 8-4. 화살표 함수를 쓰면 안 되는 경우
 
**1) 객체 메서드**
 
```js
// ❌ 화살표 함수로 메서드 정의
const user = {
  name: "철수",
  greet: () => {
    console.log(this.name); // undefined — 전역의 this를 가져옴
  }
};
 
// ✅ 일반 함수(축약 문법)로 메서드 정의
const user = {
  name: "철수",
  greet() {
    console.log(this.name); // "철수" — 점 호출로 this = user
  }
};
```
 
**2) 생성자 함수**
 
```js
// ❌ 화살표 함수는 new로 호출 불가
const User = (name) => {
  this.name = name;
};
 
new User("철수"); // TypeError: User is not a constructor
```
 
**3) addEventListener의 콜백에서 this로 요소에 접근하고 싶을 때**
 
```js
const button = document.querySelector("button");
 
// ❌ 화살표 함수 — this가 button이 아님
button.addEventListener("click", () => {
  console.log(this); // window — 바깥 스코프의 this
});
 
// ✅ 일반 함수 — this가 클릭된 요소
button.addEventListener("click", function() {
  console.log(this); // button 요소
});
```
 
단, 이벤트 핸들러에서도 화살표 함수를 쓰고 `event.target`이나 `event.currentTarget`으로 요소에 접근하는 방식이 요즘은 더 흔하다. 특히 React에서는 화살표 함수를 쓰는 게 일반적이다.
 
---
 
### 8-5. 정리: 일반 함수 vs 화살표 함수
 
| | 일반 함수 | 화살표 함수 |
|---|---|---|
| this | 호출 방식에 따라 결정 | 정의 위치의 this를 그대로 사용 |
| call/apply/bind | this 변경 가능 | this 변경 불가 |
| new | 사용 가능 | 사용 불가 |
| arguments 객체 | 있음 | 없음 |
| 적합한 용도 | 객체 메서드, 생성자 | 콜백, 짧은 함수 |
 
---
 
## 9. call, apply, bind 직접 구현 (폴리필)
 
직접 구현해보면 this 바인딩의 원리가 확실히 잡힌다.
 
---
 
### 9-1. call 구현
 
```js
Function.prototype.myCall = function(thisArg, ...args) {
  // this는 여기서 호출한 함수 자체를 가리킨다
  // 예: greet.myCall(user) → this = greet 함수
 
  // thisArg가 null이나 undefined면 window로
  thisArg = thisArg ?? window;
 
  // 객체에 임시로 메서드를 추가해서 점(.) 호출로 만든다
  // 점 호출이면 암시적 바인딩에 의해 this = thisArg가 된다
  const tempKey = Symbol(); // 기존 프로퍼티와 겹치지 않게 Symbol 사용
  thisArg[tempKey] = this;  // thisArg.tempKey = 원래 함수
 
  const result = thisArg[tempKey](...args); // 점(.) 호출 → this = thisArg
 
  delete thisArg[tempKey]; // 임시 메서드 삭제
  return result;
};
```
 
```js
// 테스트
function greet(greeting) {
  console.log(`${greeting}, ${this.name}`);
}
 
const user = { name: "철수" };
greet.myCall(user, "안녕"); // "안녕, 철수"
```
 
핵심 아이디어: **암시적 바인딩(점 호출)을 이용해서 명시적 바인딩을 구현한다.** 객체에 함수를 임시로 넣고, `thisArg.함수()` 형태로 호출하면 this가 thisArg가 된다.
 
---
 
### 9-2. apply 구현
 
call과 거의 같다. 인자를 배열로 받는 것만 다르다.
 
```js
Function.prototype.myApply = function(thisArg, argsArray = []) {
  thisArg = thisArg ?? window;
 
  const tempKey = Symbol();
  thisArg[tempKey] = this;
 
  const result = thisArg[tempKey](...argsArray); // 배열을 spread로 풀어서 전달
 
  delete thisArg[tempKey];
  return result;
};
```
 
```js
// 테스트
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}
 
const user = { name: "철수" };
greet.myApply(user, ["안녕", "!"]); // "안녕, 철수!"
```
 
---
 
### 9-3. bind 구현
 
bind는 실행하지 않고 새 함수를 반환한다.
 
```js
Function.prototype.myBind = function(thisArg, ...boundArgs) {
  const originalFn = this; // 원래 함수를 저장
 
  return function(...calledArgs) {
    // 클로저로 thisArg와 boundArgs를 기억하고 있다!
    return originalFn.call(thisArg, ...boundArgs, ...calledArgs);
  };
};
```
 
```js
// 테스트
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}
 
const user = { name: "철수" };
const boundGreet = greet.myBind(user, "안녕");
boundGreet("!"); // "안녕, 철수!"
boundGreet("?"); // "안녕, 철수?"
```
 
bind 구현에서 2단계에서 배운 **클로저**가 쓰인다. 반환된 함수가 `thisArg`와 `boundArgs`를 클로저로 기억하고 있으므로, 나중에 호출해도 this와 고정 인자에 접근할 수 있다.
 
---
 
## 10. 실습 — 콜백에서 this가 꼬이는 상황 만들고 해결하기
 
---
 
### 10-1. 문제 상황
 
```js
const timer = {
  seconds: 0,
 
  start() {
    setInterval(function() {
      this.seconds++;
      console.log(this.seconds);
    }, 1000);
  }
};
 
timer.start();
// NaN
// NaN
// NaN
// setInterval의 콜백은 그냥 호출이므로 this = window
// window.seconds는 undefined → undefined + 1 = NaN
```
 
---
 
### 10-2. 해결법 1: 화살표 함수
 
```js
const timer = {
  seconds: 0,
 
  start() {
    setInterval(() => {
      this.seconds++;          // 화살표 함수 → start의 this를 그대로 사용
      console.log(this.seconds);
    }, 1000);
  }
};
 
timer.start(); // 1, 2, 3, 4, ...  ✅
```
 
---
 
### 10-3. 해결법 2: bind
 
```js
const timer = {
  seconds: 0,
 
  start() {
    setInterval(function() {
      this.seconds++;
      console.log(this.seconds);
    }.bind(this), 1000);       // this를 bind로 고정
  }
};
 
timer.start(); // 1, 2, 3, 4, ...  ✅
```
 
---
 
### 10-4. 해결법 3: self 패턴 (오래된 방법)
 
```js
const timer = {
  seconds: 0,
 
  start() {
    const self = this;          // this를 변수에 저장
    setInterval(function() {
      self.seconds++;           // self 사용
      console.log(self.seconds);
    }, 1000);
  }
};
 
timer.start(); // 1, 2, 3, 4, ...  ✅
```
 
세 방법 모두 결과는 같다. 요즘은 **화살표 함수**를 쓰는 게 가장 간결하고 일반적이다.
 
---
 
### 10-5. 이벤트 핸들러에서의 this
 
```js
const buttonHandler = {
  count: 0,
 
  // ❌ 문제: 일반 함수를 이벤트 핸들러로 등록하면 this가 요소를 가리킴
  handleClick() {
    this.count++; // this = 클릭된 버튼 요소 (buttonHandler가 아님!)
    console.log(this.count); // NaN
  }
};
 
// button.addEventListener("click", buttonHandler.handleClick);
// handleClick이 변수에 꺼내져서 전달됨 → 암시적 바인딩 풀림
// addEventListener가 내부적으로 this를 요소로 설정함
 
// ✅ 해결: bind
// button.addEventListener("click", buttonHandler.handleClick.bind(buttonHandler));
 
// ✅ 해결: 화살표 함수로 감싸기
// button.addEventListener("click", () => buttonHandler.handleClick());
// 화살표 함수 안에서 점(.) 호출이므로 this = buttonHandler
```
 
---
 
## 11. 연습 문제
 
---
 
### 문제 1: 기본 바인딩
 
```js
var name = "전역";
 
function sayName() {
  console.log(this.name);
}
 
sayName();
```
 
### 문제 2: 암시적 바인딩
 
```js
const obj = {
  name: "obj",
  inner: {
    name: "inner",
    getName() {
      return this.name;
    }
  }
};
 
console.log(obj.inner.getName()); // ?
 
const fn = obj.inner.getName;
console.log(fn()); // ?
```
 
### 문제 3: call/apply/bind
 
```js
function introduce(job, hobby) {
  console.log(`${this.name}, ${job}, ${hobby}`);
}
 
const person = { name: "철수" };
 
introduce.call(person, "개발자", "게임");   // ?
introduce.apply(person, ["디자이너", "독서"]); // ?
 
const bound = introduce.bind(person, "개발자");
bound("운동"); // ?
```
 
### 문제 4: 화살표 함수 vs 일반 함수
 
```js
const obj = {
  value: 42,
 
  normalFn: function() {
    return this.value;
  },
 
  arrowFn: () => {
    return this.value;
  },
 
  nested: function() {
    const inner = () => {
      return this.value;
    };
    return inner();
  }
};
 
console.log(obj.normalFn()); // ?
console.log(obj.arrowFn());  // ?
console.log(obj.nested());   // ?
```
 
### 문제 5: 콜백에서의 this
 
```js
const counter = {
  count: 0,
  increment() {
    this.count++;
  }
};
 
[1, 2, 3].forEach(counter.increment);
console.log(counter.count); // ?
```
 
이걸 고쳐서 counter.count가 3이 되게 하라. 두 가지 방법으로 해결할 것.
 
### 문제 6: new 바인딩
 
```js
function Person(name) {
  this.name = name;
  this.greet = function() {
    console.log(`안녕, ${this.name}`);
  };
}
 
const p1 = new Person("철수");
const p2 = new Person("영희");
 
p1.greet(); // ?
p2.greet(); // ?
 
const greetFn = p1.greet;
greetFn(); // ?
```
 
### 문제 7: 우선순위
 
```js
function foo() {
  console.log(this.name);
}
 
const obj1 = { name: "obj1", foo };
const obj2 = { name: "obj2" };
 
obj1.foo();               // ?
obj1.foo.call(obj2);      // ?
 
const boundFoo = foo.bind(obj1);
boundFoo.call(obj2);      // ?
```
 
### 문제 8: 종합
 
```js
const app = {
  data: [1, 2, 3],
  multiplier: 10,
 
  process() {
    return this.data.map(function(item) {
      return item * this.multiplier;
    });
  },
 
  processFixed() {
    return this.data.map((item) => {
      return item * this.multiplier;
    });
  }
};
 
console.log(app.process());      // ?
console.log(app.processFixed()); // ?
```
 
---
 
## 12. 연습 문제 정답
 
---
 
### 문제 1 정답
 
```
"전역"
```
 
그냥 함수 호출 → 기본 바인딩 → this = window. `var name = "전역"`은 window.name이 되므로 "전역" 출력.
 
---
 
### 문제 2 정답
 
```
"inner"
undefined (또는 "" — 브라우저에서 window.name은 빈 문자열인 경우가 있음)
```
 
첫 번째: `obj.inner.getName()` — 마지막 점 앞의 객체는 inner → this = inner → "inner"
 
두 번째: `fn()` — 그냥 호출 → 기본 바인딩 → this = window
 
---
 
### 문제 3 정답
 
```
"철수, 개발자, 게임"
"철수, 디자이너, 독서"
"철수, 개발자, 운동"
```
 
call: this = person, 인자 하나씩.
apply: this = person, 인자 배열로.
bind: this = person, 첫 인자 "개발자" 고정. 호출 시 "운동"이 두 번째 인자로 들어감.
 
---
 
### 문제 4 정답
 
```
42
undefined
42
```
 
`normalFn`: 점 호출 → this = obj → 42
 
`arrowFn`: 화살표 함수 → 정의 위치(전역)의 this → window → window.value = undefined
 
`nested`: 일반 함수 → 점 호출 → this = obj. 그 안의 화살표 함수 inner는 자기 this가 없으므로 nested의 this(= obj)를 사용 → 42
 
---
 
### 문제 5 정답
 
```
0
```
 
`counter.increment`를 콜백으로 넘기면 점 호출이 풀린다. forEach가 내부적으로 그냥 호출하므로 this = window. window.count가 증가될 뿐 counter.count는 그대로 0.
 
해결법 1 — bind:
```js
[1, 2, 3].forEach(counter.increment.bind(counter));
```
 
해결법 2 — 화살표 함수로 감싸기:
```js
[1, 2, 3].forEach(() => counter.increment());
```
 
---
 
### 문제 6 정답
 
```
"안녕, 철수"
"안녕, 영희"
undefined (또는 "안녕, " — window.name에 따라)
```
 
p1.greet(): 점 호출 → this = p1 → "철수"
p2.greet(): 점 호출 → this = p2 → "영희"
greetFn(): 변수에 꺼내서 그냥 호출 → 기본 바인딩 → this = window
 
---
 
### 문제 7 정답
 
```
"obj1"
"obj2"
"obj1"
```
 
`obj1.foo()`: 점 호출 → this = obj1
`obj1.foo.call(obj2)`: call → 명시적 바인딩이 암시적보다 우선 → this = obj2
`boundFoo.call(obj2)`: bind가 call보다 우선 → this = obj1 (bind로 고정된 건 call로 못 바꿈)
 
---
 
### 문제 8 정답
 
```
[NaN, NaN, NaN]
[10, 20, 30]
```
 
`process()`: map의 콜백이 일반 함수 → 그냥 호출 → this = window → `window.multiplier`는 undefined → `item * undefined` = NaN
 
`processFixed()`: map의 콜백이 화살표 함수 → process의 this를 그대로 사용 → this = app → `app.multiplier` = 10 → [1*10, 2*10, 3*10]
 
---
 
## 13. 체크리스트: 이 단계를 졸업했는지 확인
 
아래 질문에 전부 답할 수 있으면 4단계로 넘어간다.
 
- [ ] JS에서 this가 다른 언어와 다른 점을 설명할 수 있다
- [ ] 기본 바인딩이 무엇이고 strict mode에서 어떻게 달라지는지 설명할 수 있다
- [ ] 암시적 바인딩이 무엇이고 "풀리는" 상황을 코드로 보여줄 수 있다
- [ ] call, apply, bind의 차이를 설명하고 각각 사용할 수 있다
- [ ] new 바인딩이 내부적으로 어떤 과정을 거치는지 설명할 수 있다
- [ ] 4가지 바인딩 규칙의 우선순위를 알고 있다
- [ ] 화살표 함수의 this가 일반 함수와 어떻게 다른지 설명할 수 있다
- [ ] 화살표 함수를 쓰면 안 되는 경우 3가지를 알고 있다
- [ ] 콜백에서 this가 풀리는 문제를 3가지 방법으로 해결할 수 있다
- [ ] call 또는 bind를 직접 구현할 수 있다