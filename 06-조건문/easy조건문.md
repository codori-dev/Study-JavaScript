<br>

# JavaScript 조건문

<br>

## 개요

조건문은 프로그램이 **상황에 따라 다른 동작**을 하도록 제어하는 문법.
이 문서를 통해 다음을 학습할 수 있다:

* 조건문의 종류와 기본 구조
* 각 조건문의 특징
* 조건문이 왜 중요한지, 어디에 쓰이는지

**사전 학습**

* JavaScript 연산자
* JavaScript 변수

---

## 조건문(Conditional Statement)

* 조건식의 평가 결과(`true`, `false`)에 따라 실행 흐름을 제어하는 **제어문**
* 데이터와 비교/논리 연산자를 조합해 조건식을 작성
* 현실 세계의 "만약 \~라면" 규칙을 코드로 표현

👉 비유: 조건문은 **교차로 신호등** 같아요.
신호등이 빨간불이면 정지, 초록불이면 출발, 노란불이면 주의처럼 코드도 상황에 따라 다른 길로 갈라짐

### 조건문을 배우는 이유

조건문은 프로그램을 똑똑하게 만드는 핵심 기능.

* **사용자 맞춤 동작**: 로그인 상태/비로그인 상태 구분
* **데이터 처리 분기**: 짝수/홀수, 합격/불합격 등
* **현실 규칙 반영**: 게임 오버, 할인 조건, 응답 처리

조건문이 없다면 프로그램은 항상 같은 동작만 반복해 상황에 맞는 반응 X

---

## 조건문의 종류

* `if ~ else if ~ else`
* 삼항 연산자
* `switch`

<br><br><br>
---

## if \~ else if \~ else 문

### 기본 구조

```js
if (조건식) {
  // 조건이 참일 때 실행
} else if (조건식) {
  // 위 조건이 거짓이고, 이 조건이 참일 때 실행
} else {
  // 모든 조건이 거짓일 때 실행
}
```

### 예시

```js
let x = 1;

if (x >= 5) {
  console.log(`${x}는 5 이상`);
} else if (x >= 3) {
  console.log(`${x}는 3 이상`);
} else {
  console.log(`${x}는 3 미만`);
}
```

### 중첩 조건문

조건문 안에 조건문을 넣어 복잡한 상황을 처리 가능

```js
let age = 25;
let isStudent = true;

if (age >= 20) {
  if (isStudent) {
    console.log("성인 학생");
  } else {
    console.log("성인");
  }
} else {
  if (isStudent) {
    console.log("미성년 학생");
  } else {
    console.log("미성년");
  }
}
```

<br><br><br>

---


## 삼항 연산자

간단한 조건일 때는 삼항 연산자를 사용해 한 줄로 표현

**구조**

```js
조건식 ? 참일 때 값 : 거짓일 때 값
```

**예시**

```js
let x = 7;
let result = x % 2 === 0 ? "짝수" : "홀수";
console.log(`${x}는 ${result}`);
```

---

## switch 문

특정 값에 따라 여러 경우를 분기할 때 사용

**기본 구조**

```js
switch (표현식) {
  case 값1:
    // 코드
    break;
  case 값2:
    // 코드
    break;
  default:
    // 기본 실행 코드
}
```

<br><br><br><br><br><br><br><br><br><br><br>

**예시**

```js
let day = "월";
let dayName = "";

switch (day) {
  case "월":
    dayName = "월요일";
    break;
  case "화":
    dayName = "화요일";
    break;
  case "수":
    dayName = "수요일";
    break;
  default:
    dayName = "주말 또는 잘못된 요일";
}

console.log(dayName); // "월요일"
```

---

## 정리

- 조건문은 프로그램이 단순한 계산을 넘어서 **상황에 맞게 반응**하도록 만드는 핵심 기능.
- 현실에서 신호등이 교통 흐름을 제어하듯 조건문은 코드의 흐름을 제어.

👉 앞으로 코드를 짤 때 "이 상황에서는 어떻게 동작해야 하지?"라는 질문이 떠오른다면, 바로 조건문을 떠올리면 됨