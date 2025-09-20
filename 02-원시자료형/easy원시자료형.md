
# JavaScript 원시 자료형 쉽게 이해하기

## 자료형이란?

자료형은 **데이터의 종류**야.
숫자인지, 글자인지, 참/거짓인지에 따라 컴퓨터가 다르게 다루는 거지.
예를 들어:

* 계산기에는 숫자가 있어야 계산이 가능하고
* 채팅창에는 글자가 있어야 대화가 되고
* 전구 스위치는 켜짐/꺼짐(참/거짓)만 있잖아

이렇게 데이터의 종류에 따라 역할이 달라지는 거야.

---

## 원시 자료형(Primitive Type)

원시 자료형은 **가장 기본적이고 단순한 데이터**야.
한 번 만들어지면 값 자체는 바뀌지 않아. (불변성)
→ 예를 들어 "사과"라는 글자를 만들면, 그 자체는 "배"로 변하지 않아. 새로운 값을 넣어야 바뀌는 거지.

자료형을 확인하고 싶을 때는 `typeof`를 사용해.

```js
console.log(typeof "hello"); // string
console.log(typeof 42); // number
console.log(typeof true); // boolean
```

---

## 기본 자료형

### 1. 문자열 (String)

* 글자 덩어리
* 작은따옴표(`'`), 큰따옴표(`"`), 백틱(\`\`)으로 감싸서 쓸 수 있어.

```js
console.log("안녕하세요"); // 큰따옴표
console.log('반갑습니다'); // 작은따옴표
console.log(`좋은 하루 되세요`); // 백틱
```

---

### 2. 숫자형 (Number)

* 모든 숫자 (정수, 소수, 음수, 0 포함)

```js
console.log(25);   // 정수
console.log(19.99); // 소수
console.log(0);    // 영(0)
console.log(-10);  // 음수
```

---

### 3. 불리언 (Boolean)

* 참(`true`) 또는 거짓(`false`)
* 맞다/틀리다, 켜짐/꺼짐 같은 상황 표현할 때 사용

```js
console.log(true);  // 참
console.log(false); // 거짓
```

---

## 특별한 값

### undefined

* "값이 아직 정해지지 않았다"는 뜻
* 변수를 만들고 값을 안 넣으면 자동으로 붙는 값이야.

```js
let data;
console.log(data); // undefined
```

---

### null

* "비워둔 값"이라는 뜻
* 개발자가 일부러 "여기엔 아무것도 없어!" 하고 표시하는 거야.

```js
let data = null;
console.log(data); // null
```

---

## null vs undefined 비교

| 구분        | null       | undefined    |
| --------- | ---------- | ------------ |
| 의미        | 일부러 비워둠    | 값이 자동으로 없음   |
| 누가 만드나?   | 개발자가 직접 넣음 | 컴퓨터가 자동으로 붙임 |
| typeof 결과 | object     | undefined    |

비유하자면:

* `undefined` = "집은 지었는데 아직 가구를 안 넣은 상태"
* `null` = "가구를 치워서 일부러 텅 빈 상태"

---

## 정리표

| 자료형          | 설명            | 예시                 | typeof 결과 |
| ------------ | ------------- | ------------------ | --------- |
| 문자열(String)  | 글자들           | `"안녕"`, `'Hello'`  | string    |
| 숫자(Number)   | 모든 숫자         | `25`, `19.99`, `0` | number    |
| 불리언(Boolean) | 참/거짓          | `true`, `false`    | boolean   |
| undefined    | 값 없음(자동)      | `undefined`        | undefined |
| null         | 값 없음(개발자가 설정) | `null`             | object    |

---

👉 요약:
원시 자료형은 **작고 단순한 데이터의 기본 단위**야.

* 글자 → 문자열
* 숫자 → 숫자형
* 맞다/틀리다 → 불리언
* 값이 아직 없음 → undefined
* 일부러 비워둠 → null
