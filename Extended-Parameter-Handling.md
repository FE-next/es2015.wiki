##  Default Parameter Values
함수의 인자에 기본값을 지정할 수 있습니다. || (OR 연산자)를 이용하여 초기화 하는 방식과 흡사합니다.

es 6
```javascript
function f(x, y = 7, z = 42) {
  return x + y + z;
}

f(1);  // 50
```
es5
```javascript
function f(x, y, z) {
  y = y || 7;
  z = z || 42;

  return x + y + z;
}

f(1);  // 50
```

## Rest Parameter
아래의 예제에 정의된 x, y 이외에 파라메터로 넘어오는 나머지 인자들을 하나의 배열로 받을 수 있습니다. <br/>Rest Parameter는 undefind가 될 수 없고, 넘어오지 않을 경우에는 `[]` 빈 배열로 초기화 됩니다. <br/>함수의 인자만 보고 이 함수가 원하는 인자가 몇개인지 예상이 가능하므로 arguments를 사용하는 것 보다 코드의 가독성이 높아질 것으로 생각됩니다.

es6
```javascript
function f(x, y, ...a) {
  return (x + y) * a.length;
}

f(1, 2, 'hello', true, 7);  // 9
```

es5
```javascript
function f(x, y) {
  var a = Array.Prototype.slice.call(arguments, 2);
  return (x + y) * a.length;
}

f(1, 2, 'hello', true, 7);  // 9
```

## Spread Operator
n 길이의 배열은 n개의 인자로, n 길이의 string은 n개의 인자로 변환해 줍니다.

es6
```javascript
var params = ['hello', true, 7];
console.log(...parmas);  // 'hello', true, 7

var str = 'foo';
console.log(...str);  // 'f' ,'o', 'o'
```

Spread Operator는 배열끼리 concat할 경우에 사용하면 됩니다.

es6
```javascript
var params = ['hello', true, 7];
var other = [1, 2, ...params];  // [1, 2, 'hello', true, 7];
```
es5
```javascript
var params = ['hello', true, 7];
var other = [1, 2].concat(params); // [1, 2, 'hello', true, 7];
```

또한, apply의 호출이 필요한 경우 사용하면 됩니다.

es6
```javascript
var params = [1, 2, 3];

function f(x, y, z) {
  return x + y + z;
}

f(...params);  // 6
```
es5
```javascript
var params = [1, 2, 3];

function f(x, y, z) {
  return x + y + z;
}

f.apply(undefind, params);  // 6
```