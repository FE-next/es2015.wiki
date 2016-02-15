# New Built-In Methods

## Object

### Object Property Assignment

  
  


## Array
ES2015 에서 새롭게 추가된 array 메소드들.

### Array Element Finding
배열 안의 요소를 찾는 새로운 메소드들 `find`, `findIndex` 이 추가되었다.  

#### Array.prototype.find()
배열에서 찾고자 하는 조건에 해당하는 *첫번째로* 찾은 요소를 되돌려 주고, 요소가 없을 경우 `undefined` 를 반환한다.

* **ES2015**
```javascript
var arr = [1, 3, 5, 2, 4];

// 3보다 큰 배열 요소 찾기
arr.find(x => x > 3);            // 5
arr.findIndex(x => x > 3);       // 2

// 배열에 없는 값을 찾을 때 undefined 반환 
arr.find(x => x > 10);           // undefined
```

* **ES5**
```javascript
// ES5 (IE9 이상 가능) 
[ 1, 3, 4, 2 ].filter(function (x) { return x > 3; })[0];

// Babel 변환
arr.find(function (x) {
    return x > 3;
});
```
 

#### Array.prototype.findIndex()
배열 요소 인덱스를 찾을 때는 `findIndex` 를 사용한다.
조건에 맞는 배열 요소의 인덱스를 찾지 못하면 `-1` 를 반환한다.  

* **ES2015**
```javascript
var arr = [1, 3, 5, 2, 4];

// 3보다 큰 배열 요소 찾기
arr.findIndex(x => x > 3);       // 2

// 배열에 없는 인덱스를 찾을 때 -1 반환 
arr.find(x => x > 10);           // -1
```  

#### 참고
  * http://www.2ality.com/2014/05/es6-array-methods.html
  * https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Array#명세
  * https://ponyfoo.com/articles/es6-array-extensions-in-depth


## String
### String Repeating

### String Searching

  
  
