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

## Map Data-Structure

## Weak-Link Data-Structures