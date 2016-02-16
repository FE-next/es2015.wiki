# New Built-In Methods

## Object

  
<br>
  
## Array
ES2015 에서 새롭게 추가된 array 메소드들.
* 배열 안의 요소 검색 : `Array.prototype.find()`, `Array.prototype.findIndex()`
* 배열 값 채우기 : `Array.prototype.fill()`
* 배열 만들기 : `Array.from()`

### [find()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find)
* 배열에서 찾고자 하는 조건에 해당하는 *첫번째로* 찾은 요소의 값을 되돌려 주고, 
```javascript
[1, 3, 5, 2, 4].find(x => x > 3);            // 5
```
* 요소가 없을 경우 `undefined` 를 반환한다.
```javascript
[1, 3, 5, 2, 4].find(x => x > 10);           // undefined
```


### [findIndex()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
* 배열 요소 인덱스를 찾을 때는 `findIndex` 를 사용한다.
```javascript
[1, 3, 5, 2, 4].findIndex(x => x > 3);       // 2
```  
* 조건에 맞는 배열 요소의 인덱스를 찾지 못하면 `-1` 를 반환한다.  
```javascript
[1, 3, 5, 2, 4].findindex(x => x > 10);           // -1
```  


### [fill()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
* 배열의 값을 고정 값(static value)으로 채운다.
```javascript
[1,2,3,4,5].fill(0);                // [0, 0, 0, 0, 0]
```

* 옵션으로 배열 인덱스 범위를 지정할 수 있다. 
```javascript
[1,2,3,4,5].fill(0, 2);             // [1, 2, 0, 0, 0]
[1,2,3,4,5].fill(0, 2, 4);          // [1, 2, 0, 0, 5]
```

* 초기화 등 활용 방법이 다양 할 듯
```javascript
[..."안녕하세요"].fill(null);        // [null, null, null, null, null]
[].fill.call({ length: 3 }, 4);     // {0: 4, 1: 4, 2: 4, length: 3}
```


### [from()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)

### [of()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/of)

  
<br>
  
## String
ES2015에서 추가된 문자열 관련 메서드들.
* 문자열 검색 : `String.prototype.startsWith()`, `String.prototype.endsEnd()`, `String.prototype.includes()` 
* 문자열 반복 : `String.prototype.repeat()`

### [startsWith()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/startsWith), [endsWith()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/endsWith)
* 문자열의 시작점, 끝점에서 검색 문자열의 존재 여부 확인한다.
```javascript
 'hello'.startsWith('ello', 1);                      // true
 'hello'.endsWith('hell', 4)                         // true
 
 '안녕하세요.'.startsWith('안녕', 0);                   // true
 '안녕하세요.'.endsWith('안녕', 2);                     // true
```

* 검색 문자열로 시작하는지, 끝나는지 여부를 확인할 때 사용하세요.
(두번째에 넣는 문자열의 검색 포지션은 옵션, 기본값은 0) 
```javascript
'hello world'.startsWith('hello');              // true
'hello world'.endsWith('world');                // true
``` 

* 대소문자를 구분한다.  
```javascript
'Hello world'.startsWith('hello');              // false
``` 
  
  
### [includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/includes)
* 검색하는 문자열의 존재 여부를 확인한다.
* 대소문자를 구분한다.
* 문자열 검색 포지션을 옵션값으로 넣을 수 있다. (`startsWith` 과 동일)
```javascript
'hello world'.includes('hello');                         // true  
'hello world'.includes('hello', 2);                      // false

'Hello world'.includes('hello');                         // false 
```

### [repeat()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/repeat)
* 사용법은 단순하다. `str.repeat(count)` 
* 반복횟수(count)
  * 0 이상부터 사용 가능하다. _An integer between 0 and +∞: [0, +∞)_
  * 0 이하를 넣으면 `RangeError` 발생한다.   
  * `""`, `{}` 등을 넣으면 `""` 반환한다.

```javascript
"안녕".repeat(-1);                // Uncaught RangeError: Invalid count value
"안녕".repeat(0);                  // ""
"안녕".repeat(2);                  // "안녕안녕"

"안녕".repeat("");                 // ""
"안녕".repeat("안녕");             // ""
"안녕".repeat({});                  // ""
```
  
  