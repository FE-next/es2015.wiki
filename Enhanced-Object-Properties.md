##Property Shorthand
객체 리터럴을 짧은 표기법을 이용하여 정의할 수 있습니다.

es6
```javascript
var a = 'foo',
    b = 42,
    c = {};

var obj = {a, b, c};
```

es5
```javascript
var a = 'foo',
    b = 42,
    c = {};

var obj = {a : a, b: b, c: c};
```

##Computed Property Names
`[]` 대괄호를 이용하여 객체의 프로퍼티 네임을 동적으로 생성할 수 있습니다.  

es6
```javascript
var obj = {
  foo: 'bar',
  ['property' + foo()]: 42
}

function foo() {
  return 'Test';
}

```

es5
```javascript
var obj = {
  foo: 'bar',
  propertyTest: 42
}
```
bable에서는 내부적으로 선언한 _defineProperty 메소드를 이용하여 객체를 변환 해주고 있습니다.
```javascript
function _defineProperty(obj, key, value) { 
  if (key in obj) { 
    Object.defineProperty(obj, key, { 
      value: value, 
      enumerable: true, 
      configurable: true, 
      writable: true 
    }); 
  } else { 
    obj[key] = value; 
  } 	
  return obj; 
}

var obj = _defineProperty({
  foo: 'bar'
}, 'property' + foo(), 42);

function foo() {
  return 'Test';
}
```
동적으로 변수를 생성하는 방식은 여러가지 방법으로 응용할 수 있습니다.
```javascript
var i = 0;
var a = {
  ['foo' + ++i]: i,
  ['foo' + ++i]: i,
  ['foo' + ++i]: i,
};

console.log(a);   // { 'foo1': 1,'foo2': 2,'foo3': 3 }


var param = 'size';
var config = {
  [param]: 12,
  ["mobile" + param.charAt(0).toUpperCase() + param.slice(1)]: 4
};

console.log(config); // { size: 12, mobileSize: 4 }
```

##Method Properties