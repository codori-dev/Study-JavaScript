# JavaScript 함수

<br>

## 함수란?

* **함수(Function)** = 미리 만들어둔 **작은 기계**
* 입력(재료, parameter)을 넣으면 → 정해진 과정을 거쳐 → 결과(return value)를 내놓음
* 결과가 없는 함수도 존재
* 목적: **코드 재사용, 가독성 향상, 유지보수 편리함**

📌 비유

* **요리 레시피**: 김치찌개 끓이는 방법을 기록해두면, 매번 그대로 따라 만들 수 있음
* **세탁기**: 빨래 넣고 버튼만 누르면 같은 과정이 반복 실행됨

---


## 함수 기본 구조

```js
function 함수이름(매개변수) {
  // 실행할 코드
  return 반환값;
}
```

* **함수 이름**: 불러올 때 사용
* **매개변수(Parameter)**: 함수가 받는 입력값
* **함수 몸체(Body)**: 실행할 코드 블록
* **return**: 결과를 돌려주는 키워드
* **반환값(Return Value)**: 함수가 내놓는 값


### 이걸 **요리 레시피**에 비유 🍲

* **함수 이름** → 레시피 이름
  → “김치찌개 만들기”

* **매개변수(Parameter)** → 재료
  → `김치`, `돼지고기` 같은 것

* **함수 몸체(Body)** → 레시피 내용 (끓이는 과정)
  → “김치를 볶고, 물을 붓고, 돼지고기를 넣고 끓인다”

* **return (반환값)** → 완성된 음식
  → “김치찌개 완성!”

 <br><br><br>

---

## 코드 예시 1: 요리

```js
function makeStew(ingredient) {
  return ingredient + "찌개 완성!";
}

console.log(makeStew("김치")); // 김치찌개 완성!
console.log(makeStew("된장")); // 된장찌개 완성!
```

👉 `makeStew` = 요리 레시피
👉 `ingredient` = 재료(매개변수)
👉 `return` = 최종 결과물

---

## 코드 예시 2: 계산기

```js
function add(a, b) {
  return a + b;
}

console.log(add(2, 3)); // 5
console.log(add(10, 20)); // 30
```

👉 `add` = “더하기 계산기”
👉 `a`, `b` = 넣는 숫자(매개변수)
👉 `return` = 계산 결과(출력값)

---

📌 **정리**

* 함수 이름: “이 기계의 이름”
* 매개변수(Parameter): “기계에 넣는 입력값(재료)”
* 함수 몸체: “작동 방식(코드)”
* return: “기계가 내놓는 결과물”


---

## 함수 호출(Call)

* 함수 실행 = 함수 이름 + 괄호 `()`
* 괄호 안에 넣는 값 = **인자(Argument)**

```js
function greet(name) {
  return `안녕하세요, ${name}님!`;
}

console.log(greet("철수")); // 안녕하세요, 철수님!
```

---

## 함수 정의 방식

### 1) 함수 선언식 (Function Declaration)

```js
console.log(add(2, 3)); // 5  ← 선언 전에 호출 가능 (호이스팅)

function add(a, b) {
  return a + b;
}
```

### 2) 함수 표현식 (Function Expression)

```js
const multiply = function (a, b) {
  return a * b;
};

console.log(multiply(2, 3)); // 6
```

### 3) 화살표 함수 (Arrow Function)

```js
const add = (a, b) => a + b;

console.log(add(5, 7)); // 12
```

---

## 실생활 웹사이트 예시

### 로그인 – 비밀번호 확인

```js
function checkPassword(inputPassword) {
  const correctPassword = "1234";
  return inputPassword === correctPassword;
}
```

### 쇼핑몰 – 할인율 계산

```js
function calculateDiscount(price, rate) {
  return price - (price * rate);
}
```

### 블로그 – 댓글 글자 수 제한

```js
function validateComment(comment) {
  if (comment.length > 200) {
    return "댓글은 200자 이하로 입력해주세요.";
  }
  return "댓글 등록 가능!";
}
```

### 지도 서비스 – 거리 계산

```js
function calculateDistance(x1, y1, x2, y2) {
  const dx = x2 - x1;
  const dy = y2 - y1;
  return Math.sqrt(dx * dx + dy * dy);
}
```

---

## 핵심 정리

* 함수는 **코드를 묶어 이름 붙여둔 재사용 가능한 도구**
* 반복되는 코드를 줄이고, 읽기 쉽게 하고, 유지보수를 편리하게 함
* 실생활 웹사이트에서도 로그인, 할인 계산, 댓글 제한, 거리 계산 등 모든 곳에 사용됨
* 결국 함수는 **“내가 자주 할 일을 대신 처리해주는 작은 기계”**
