## Set Data-Structure
**Set**은 데이터를 중복 없이 저장할 수 있습니다.  
데이터의 타입은 기본 타입, 객체 타입 모두 저장 가능 합니다.  
### 데이터 추가
[iterable object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...of)를 넘기면 생성과 동시에 데이터를 추가 할 수 있고  
또한, 객체를 초기화 한 후 `add()` 메소드를 이용하여 데이터를 추가 할 수 있습니다.
```javascript
// 1)
var s = new Set([1, 'hello', null, undefined]);

// 2)
var s = new Set();
s.add(1);
s.add('hello');
s.add(null);
s.add(undefined);
```
Set데이터는 중복으로 추가가 불가능 합니다. `0, -0, +0`도 모두 동일한 값으로 인식합니다.
```javascript
// 1)
var s = new Set();
s.add("hello").add("goodbye").add("hello");

console.log(s.size);   // 2

// 2)
var s = new Set();
s.add(0);
s.add(-0);
s.add(+0);

console.log(s.size);   // 1
```  
### 데이터 삭제
`delete(value)`, `clear()` 메소드를 이용하여 데이터를 삭제 할 수 있습니다.
```javascript
// 1) delete : 요소 하나만 삭제
var s = new Set(['foo', 'bar']);

s.delete('bar');

s.has('bar');   // false
s.has('foo');   // true

// 2) clear : 요소 모두 삭제
var s = new Set(['foo', 'bar']);

s.clear();

s.has('bar');   // false
s.has('foo');   // false
```
### 데이터 순회
1) `forEach`를 이용하여 데이터 순회가 가능합니다.  
데이터를 넣은 순서대로 순회합니다.
```javascript
var s = new Set(['foo', 'bar']);

s.forEach(function(value){
  console.log('value: ' + value);
});

// 결과
// value: foo
// value: bar
```
2) `for-of`를 이용하여 순회가 가능합니다.
```javascript
var s = new Set(['foo', 'bar']);

for(let value of s) {
  console.log('value: ' + value);
}

// 결과
// value: foo
// value: bar
```
### Iterator Object
`entries()`, `values()`, `keys()`, `[Symbol.iterator]`를 이용하여 Iterator 객체를 얻을 수 있습니다. (참고 : [Symbol.iterator](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Symbol/iterator))  
Iterator 객체이므로 `for-of`를 이용하여 순회가 가능합니다.
```javascript
// 1) entries
// [key, value] 형태로 리턴됩니다.
var s = new Set(['foo', 'bar', 1]);

var iterator = s.entries();

console.log(iterator.next().value);  // ["foo","foo"]
console.log(iterator.next().value);  // ["bar","bar"]
console.log(iterator.next().value);  // [1,1]

// 2) values
// 오직 key 값만 리턴됩니다.
var s = new Set(['foo', 'bar', 1]);

var iterator = s.values();   // or s.keys(); or s[Symbol.iterator]();

console.log(iterator.next().value);  // foo
console.log(iterator.next().value);  // bar
console.log(iterator.next().value);  // 1
```
### 이외의.. 사용 방법들
1) Spread Opeartor를 이용하여 Set 객체를 배열로 변경 할 수 있습니다.
```javascript
let set = new Set(['red', 'green', 'blue']);
let arr = [...set]; // ['red', 'green', 'blue']
```
2) Spread Opeartor를 이용하여 배열의 중복 값을 제거할 수 있습니다.
```javascript
let arr = [3, 5, 2, 2, 5, 5];
let unique = [...new Set(arr)]; // [3, 5, 2]
```
## Map Data-Structure
**Map**은 다들 아시겠지만 데이터가 key/value로 이루어져 있습니다.  
key, value는 기본 데이터 타입, 객체 타입 모두 사용가능합니다.


## Weak-Link Data-Structures