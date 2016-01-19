이번 주제는 증가된 객체 프로퍼티 선언 방식입니다.

##Property Shorthand
종종 변수를 이용하여 객체를 정의하는 경우가 있습니다.

es5
```javascript
var a = 'foo',
    b = 42,
    c = {};

var obj = {a : a, b: b, c: c};
```

아래의 예제와 같이 es6 문법을 이용하여 짧게 정의할 수있습니다.

es6
```javascript
var a = 'foo',
    b = 42,
    c = {};

var obj = {a, b, c};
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
객체의 메소드를 짧은 표기법을 이용하여 작성할 수 있습니다.

es6
```javascript
var obj = {
  foo (a, b) {},
  bar (x, y) {},
  property([parameters]) {},   // Destructuring Assignment - Parameter Context Matching
  get property() {},           // Classes - getter, setter
  set property(value) {},      // Classes - getter, setter
  *quux (x, y) {}              // Generators - Generator Function
}
```

es5
```javascript
var obj = {
  foo: function (a, b) {
  },
  bar: function (x, y) {
  },
  ....
};
```
`property([parameters]) {}` 는 Parameter Context Matching,  
`get property() {}`, `set property(value) {}` 는 Class의 getter, setter,  
`*quuz (x, y) {}` 는 generator function을 만드는 문법인데,  
다음 주제에서 다뤄지므로 패스하도록 하겠습니다.  

generator function은 new 연산자를 사용할 수 없다는 것이 특징입니다.

es6
```javascript
var obj = { 
  test() {},
  * g() {} 
};

console.log(new obj.test().constructor);   // function test() {}
console.log(new obj.g().constructor);      // function u() {}  ?????
```


##babel에선 어떻게 변환 시켜줄까요?
증감연산자를 이용하여 프로퍼티를 생성하는 코드에 대해서 babel로 변환해 보았습니다.

```javascript
'use strict';

var _a;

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

var i = 0;
var a = (_a = {}, 
         _defineProperty(_a, 'foo' + ++i, i), 
         _defineProperty(_a, 'foo' + ++i, i), 
         _defineProperty(_a, 'foo' + ++i, i), 
         _a);

console.log(a); // { 'foo1': 1,'foo2': 2,'foo3': 3 }
```