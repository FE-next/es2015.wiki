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
리턴된 객체는 Iterator 객체이므로 `for-of`를 이용하여 순회가 가능합니다.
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
대부분 Set과 동일한 메소드를 제공합니다.  
그러나 하나 다른점이 있다면, Set은 데이터를 추가할 때 `add(value)`메소드를 사용하지만 Map은 `set(key, value)` 메소드를 사용합니다.

## Weak-Link Data-Structures
WeakMap은 Map보다 약간 제한적입니다.  
Map에 제공되는 interable 메소드가 제공되지 않습니다.  
즉, `entries()`, `keys()`, `values()`, `forEach()`, `clear()` 메소드를 사용할 수 없습니다.  
```javascript
var weakMap = new WeakMap();
weakMap.entries();            // error: weakMap.entries is not a function
```
또한, WeekMap의 key값은 **객체 타입**이여만 합니다.  
기본타입(string, number, boolean, null, undefined, symbol)은 key값이 될 수 없습니다.
```javascript
var weakMap = new WeakMap();
weakMap.set('key', 'hello');  // error: Invalid value used as weak map key
```
WeakMap은 해당 key 객체가 제거가 되었을 때 Map안에 있는 데이터가 garbage collector에 의해서 제거됩니다.  
그렇기 때문에, **메모리 누수**의 걱정이 없는 객체 타입입니다.
```javascript
// 1) WeakMap 일 경우.
var weakMap = new WeakMap();
var objectKey = {};

weakMap.set(objectKey, 'hello');

console.log(weakMap.has(objectKey));  // true

objectKey = null;

console.log(weakMap.has(objectKey));  // false

// 2) Map 일 경우.
var map = new Map();
var objectKey = {};

map.set(objectKey, 'hello');

console.log(map.has(objectKey));      // true

objectKey = null;

console.log(map.has(objectKey));      // false
console.log(map.size);                // 그러나.. objectKey가 null임에도 불구하고 size는 1
map.forEach(function(value){
  console.log(value);                 // 결과 : hello
});
```
※ WeakSet도 동일하게 일반 객체 타입은 추가 불가능 합니다.  
  이외의 기능은 비슷하므로 생략하겠습니다.