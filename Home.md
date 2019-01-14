### 1. let
let은 지역변수

```javascript
let a = 10
console.log(a)
```
### 2. const
const는 상수
```javascript
const a = 10
console.log(a)
```
---
### 3. spread
spred 풀어버립니다. 풀어서 값이 입력되므로 깊은 복사처럼 주소복사가 아니라 모든 값이 전달됩니다.

```javascript
const a = {
  name:"종",
  age:20,
  gender:'male'
}
const b = {...a} // a를 전부 풀어서 b에 전달되므로 b변동시에 값 변화가 생기지 않음
console.log(a)
```
```javascript
const a = [10,20,30,40,50]
const b = [...a] //요렇게 하면 깊은 복사로 리스트가 전달됨
```
```javascript
const [a,b] = [10,20,30] //이러면 10은 a로 20은 b로 전달이 됩니다.
```
```javascript
const a = {
  name:"종",
  age:20,
  gender:'male'
}
const {name, age} = a //val이라는 클래스에서 name과 age이 전달됨
```
```javascript
const a = [10,20,30]
const b = a.map( (v)=>{  //맵핑으로 통해서 v에는 10,20,30이 들어가게 됩니다.
  console.log(v)
  return v               //return값이 b에 들어가게 됩니다.
})
console.log(b)
```
```javascript
console.log( 10 == '10')  //자바스크립트는 True라고 판단함
console.log( 10 === '10') //자바스크립트에서는 형이 다름을 판단하기 위해서는 ===으로 
                          //구분해주면 false가 나옴.




