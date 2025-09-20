# 자바스크립트 배열(Array)
## 0) 한 줄 정의

배열 = **번호가 붙은 칸막이 상자**. 여러 값을 **순서대로** 넣고, 번호(인덱스)로 꺼냄. 인덱스는 **0부터 시작**.

---

## 1) 왜 배열을 쓰나

* 변수 100개 대신 배열 1개로 정리
* 순서 보존, 묶어서 이동/가공 편함

```js
// X: 변수 남발
let s1="철수", s2="영희", s3="민수";

// O: 배열 하나
let students = ["철수", "영희", "민수"];
```

---

## 2) 만들기 (리터럴이 기본)

```js
let empty = [];                   // 빈 배열
let nums  = [1, 2, 3];           // 숫자
let mix   = ["a", 10, true];     // 타입 섞기 가능
```

> `new Array(3)` 같은 생성자 방식은 헷갈릴 수 있음. **`[]` 리터럴**로 시작.

---

## 3) 꺼내기 / 바꾸기

```js
let fruits = ["사과", "바나나", "포도"];

fruits[0];        // "사과"
fruits[1] = "딸기"; // 값 수정
fruits[9];        // undefined (없는 칸)
```

* 마지막 값 꺼내기: `fruits[fruits.length - 1]`
* **주의**: 음수 인덱스는 안 됨. (`fruits[-1]` X)


---

## 4) 길이 `.length`

```js
let a = [10, 20, 30];
a.length;              // 3
a[a.length - 1];       // 30 (마지막)
```

---

## 5) 추가/삭제 핵심 4총사

| 메서드          | 어디서 | 동작 | 반환    |
| ------------ | --- | -- | ----- |
| `push(x)`    | 뒤   | 추가 | 새 길이  |
| `pop()`      | 뒤   | 제거 | 제거된 값 |
| `unshift(x)` | 앞   | 추가 | 새 길이  |
| `shift()`    | 앞   | 제거 | 제거된 값 |

```js
let q = ["A", "B"];
q.push("C");   // ["A","B","C"]
q.pop();       // ["A","B"], 반환: "C"
q.unshift("Z");// ["Z","A","B"]
q.shift();     // ["A","B"], 반환: "Z"
```

---

## 6) 잘라서 복사: `slice` (원본 보존)

```js
let n = [1,2,3,4,5];
let part = n.slice(1, 4);  // [2,3,4]
n;                         // [1,2,3,4,5] (원본 그대로)
```

> 시작 포함, 끝 **직전**까지. (1 ≤ idx < 4)

### `slice` vs `splice` (헷갈림 주의!)

* `slice(start, end)` → **복사**, 원본 유지
* `splice(start, count, ...넣을값)` → **수정**, 원본 변화

```js
let a = [1,2,3,4];
a.splice(1, 2, 99); // 1번부터 2개 삭제하고 99 넣기
// a -> [1,99,4]
```

처음엔 **slice만** 익히고, splice는 “원본 바꿔야 할 때”만 사용.

---

## 7) 배열 돌리기(반복)

### (1) 전통 for

```js
let arr = ["A","B","C"];
for (let i = 0; i < arr.length; i++) {
  console.log(i, arr[i]);
}
```

### (2) `for...of` (값 위주, 가장 간단)

```js
for (let v of arr) {
  console.log(v);
}
```

### (3) `forEach` (함수형 스타일)

```js
arr.forEach((v, i) => {
  console.log(i, v);
});
```

> **주의**: `for...in`은 객체용. 배열에 쓰면 인덱스 말고 **키** 순회 + 예상치 못한 순서 이슈. 배열엔 `for/for...of/forEach`.

---

## 8) 자주 쓰는 유틸 메서드 (입문 필수 4개)

### (1) `includes` — 값 포함 여부

```js
["사과","바나나"].includes("바나나"); // true
```

### (2) `indexOf` — 위치 찾기

```js
let idx = ["A","B","C"].indexOf("B"); // 1, 없으면 -1
```

### (3) `map` — 모양 바꾸기(새 배열)

```js
[1,2,3].map(x => x * 2); // [2,4,6]
```

### (4) `filter` — 골라내기(새 배열)

```js
[1,2,3,4,5].filter(x => x % 2 === 0); // [2,4]
```

> `map/filter`는 **원본 유지**, 결과 새 배열 반환 → 안전하고 예측 가능.

---

## 9) “참조 타입” 포인트 (중요하지만 쉽게)

배열은 **참조**. 복사 실수 많음.

```js
let a = [1,2];
let b = a;       // 같은 배열을 가리킴(얕은 복사 X, 공유)
b.push(3);
a; // [1,2,3]  ← a도 변함
```

**안전한 복사**

```js
let a = [1,2];
let b = a.slice();   // 또는 [...a]
b.push(3);
a; // [1,2]   (안 변함)
b; // [1,2,3]
```

**비교도 주의**

```js
[1,2] === [1,2]; // false (내용 같아도 다른 배열)
let x = [1,2];
let y = x;
x === y;         // true (같은 참조)
```

**const와 배열**

```js
const arr = [1,2];
// arr = [9];   // X: 참조 자체 재할당 불가
arr.push(3);     // O: 내부 값 변경은 가능
```

---

## 10) “출석부”로 감 잡기 (작고 확실한 예시)

```js
let students = ["철수", "영희"];

// 1) 새 학생 추가
students.push("민수");        // ["철수","영희","민수"]

// 2) 특정 학생 있는지 확인
if (students.includes("영희")) {
  console.log("영희 있음");
}

// 3) "영희" 위치 찾아서 다른 이름으로 바꾸기
let i = students.indexOf("영희");
if (i !== -1) {
  students[i] = "영희(전학)";
}

// 4) 앞자리 배치표(맨 앞 2명)만 복사
let frontRow = students.slice(0, 2);

// 5) 전체 호출 (for...of)
for (let name of students) {
  console.log("호명:", name);
}
```

---

## 11) 흔한 실수 5가지 (바로잡기)

1. **오탈자**: `student` vs `students` → `ReferenceError`
2. **인덱스 범위**: 마지막은 `length - 1`
3. **for...in 남용**: 배열엔 `for...of/forEach`
4. **slice/splice 혼동**:

   * 복사 = `slice` (원본 유지)
   * 수정 = `splice` (원본 변경)
5. **복사**: `b = a`는 복사 아님(같은 걸 가리킴). **`slice()`/`[...]`** 사용.


---

## 12) 5분 연습 (정답 포함)

### Q1. 마지막 과일만 꺼내서 출력

```js
let fruits = ["사과","바나나","포도"];
console.log( /* 여기에 코드 */ );
```

**A**

```js
console.log(fruits[fruits.length - 1]); // "포도"
```

### Q2. 짝수만 남긴 새 배열 만들기

```js
let nums = [1,2,3,4,5,6];
// result = ?
```

**A**

```js
let result = nums.filter(n => n % 2 === 0); // [2,4,6]
```

### Q3. 모든 점수 5점 가산 (원본 유지)

```js
let scores = [70, 80, 90];
// boosted = ?
```

**A**

```js
let boosted = scores.map(s => s + 5); // [75,85,95]
```

### Q4. "민수"가 있으면 삭제 (원본 변경 OK)

```js
let names = ["철수","영희","민수"];
// ?
```

**A**

```js
let i = names.indexOf("민수");
if (i !== -1) names.splice(i, 1); // ["철수","영희"]
```

### Q5. 앞의 3개만 복사해서 새 배열 만들기

```js
let big = [1,2,3,4,5];
// small = ?
```

**A**

```js
let small = big.slice(0, 3); // [1,2,3]
```

---

## 마지막 요약(암기 포인트)

* 인덱스 0부터
* 길이 `length`
* 추가/삭제: `push/pop`, `unshift/shift`
* 복사: `slice`, 스프레드 `[...]`
* 반복: `for`, `for...of`, `forEach`
* 가공: `map`, `filter`
* 찾기: `includes`, `indexOf`
* **slice ≠ splice**, **참조 주의**
