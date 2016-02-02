# Classes
> [참고]
> 
> - http://es6-features.org/
> - https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Classes
> - http://www.2ality.com/2015/02/es6-classes-final.html
> 

## Class Definition 클래스 정의
> 더 직관적이고, OOP-스타일이며, 상투적인 문구에서 자유로운 클래스
> 
> 함수를 함수 표현식과 함수 선언식으로 정의 할 수 있듯이, 클래스 문법도 클래스 표현식과 클래스 선언 두가지 방법을 제공

### Class 선언

클래스 선언을 위해선 클래스의 이름 + class 란 키워드를 함께 사용

```javascript
//es6
class Shape {
    constructor (id, x, y) {
        this.id = id
        this.move(x, y)
    }
    move (x, y) {
        this.x = x
        this.y = y
    }
}
```

```javascript
//es5
var Shape = function (id, x, y) {
    this.id = id;
    this.move(x, y);
};
Shape.prototype.move = function (x, y) {
    this.x = x;
    this.y = y;
};
```
> 함수 선언과 클래스 선언의 중요한 차이!
> 
> 함수 선언의 경우 호이스팅이 일어나지만, 클래스 선언의 경우 호이스팅이 일어나지 않음.

> 아래와 같은 경우, 호이스팅이 일어나지 않기 때문에, ReferenceError 발생시킴 

> ```javascript
> var p = new Polygon(); // ReferenceError
> class Polygon {}
> ```

### Class 표현식

이름을 가질 수도 있고, 안가질 수도 있음

이름을 가진 클래스 표현식의 클래스 이름은, 지역 유효범위를 가짐


```javascript
// unnamed
var Polygon = class {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
};
// named
var Polygon = class Polygon {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
};
```

## Class Inheritance 클래스 상속
> 더 직관적이고, OOP-스타일이며, 상투적인 문장으로부터 자유로운 상속
>
> extends 키워드를 사용하여, 클래스 선언이나 클래스 표현식에서 다른 클래스의 자식 클래스를 생성

 
```javascript
//es6
class Rectangle extends Shape {
    constructor (id, x, y, width, height) {
        super(id, x, y)
        this.width  = width
        this.height = height
    }
}
class Circle extends Shape {
    constructor (id, x, y, radius) {
        super(id, x, y)
        this.radius = radius
    }
}
```
```javascript
//es5
var Rectangle = function (id, x, y, width, height) {
    Shape.call(this, id, x, y);
    this.width  = width;
    this.height = height;
};
Rectangle.prototype = Object.create(Shape.prototype);
Rectangle.prototype.constructor = Rectangle;
var Circle = function (id, x, y, radius) {
    Shape.call(this, id, x, y);
    this.radius = radius;
};
Circle.prototype = Object.create(Shape.prototype);
Circle.prototype.constructor = Circle;
```
## Class Inheritance, From Expressions

함수 객체 표현으로부터 extending을 이용한 믹스인-스타일의 상속을 지원

[참고: 물론, 일반적인 집약 관계 함수는 다음 (https://github.com/rse/aggregation) 과 같은 라이브러리를 통해 지원됨]

> Association의 두 가지 

> 1. aggregation **집약 관계** (예를 들자면 컴퓨터의 부품과의 관계로써 컴퓨터의 부품중에 마우스가 없어도 
컴퓨터라고 말할수 있습니다.)

> 2. compositon **포함 관계** (예를 들면 사람의 몸으로 볼때 , 팔 ,다리, 머리 등 머하나가 없으면 안되는 경우 강한 관계를 말합니다.) 

```javascript
var aggregation = (baseClass, ...mixins) => {
    let base = class _Combined extends baseClass {
        constructor (...args) {
            super(...args)
            mixins.forEach((mixin) => {
                mixin.prototype.initializer.call(this)
            })
        }
    }
    let copyProps = (target, source) => {
        Object.getOwnPropertyNames(source)
            .concat(Object.getOwnPropertySymbols(source))
            .forEach((prop) => {
            if (prop.match(/^(?:constructor|prototype|arguments|caller|name|bind|call|apply|toString|length)$/))
                return
            Object.defineProperty(target, prop, Object.getOwnPropertyDescriptor(source, prop))
        })
    }
    mixins.forEach((mixin) => {
        copyProps(base.prototype, mixin.prototype)
        copyProps(base, mixin)
    })
    return base
}

class Colored {
    initializer ()     { this._color = "white" }
    get color ()       { return this._color }
    set color (v)      { this._color = v }
}

class ZCoord {
    initializer ()     { this._z = 0 }
    get z ()           { return this._z }
    set z (v)          { this._z = v }
}

class Shape {
    constructor (x, y) { this._x = x; this._y = y }
    get x ()           { return this._x }
    set x (v)          { this._x = v }
    get y ()           { return this._y }
    set y (v)          { this._y = v }
}

class Rectangle extends aggregation(Shape, Colored, ZCoord) {}

var rect = new Rectangle(7, 42)
rect.z     = 1000
rect.color = "red"
console.log(rect.x, rect.y, rect.z, rect.color)
```

## Base Class Access
직관적으로 부모 클래스의 생성자와 메소드에 접근할 수 있음

**constructor**메소드는 class 로 생성된 객체를 생성하고 초기화하기 위한 특수한 메소드

"constructor" 라는 이름을 가진 메소드는 클래스 안에 한 개만 존재할 수 있음

만약 클래스가 한 개를 초과하는 constructor 메소드를 포함하면 SyntaxError 가 발생

constructor는 부모 클래스의 constructor를 호출하기 위해 *super* 키워드를 사용할 수 있음

> *기본 생성자* 
>
> 만약 생성자를 지정하지 않을 경우 기본 생성자 메소드가 사용. 
>
> 기본적인 클래스의 기본 생성자 메소드는 :
>
> ```javascript
> constructor() {}
> ```
>
> 파생 클래스의 경우, 기본 생성자는 :

> ```javascript
> constructor(...args) {
>  super(...args);
> }
> ```

**super** 키워드는 객체의 부모가 가지고 있는 함수들을 호출하기 위해 사용

프로토타입 기반으로 동작하므로 메서드명이 동일하다면 부모의 메서드를 덮어씀



```javascript
// es6
class Shape {
    …
    toString () {
        return `Shape(${this.id})`
    }
}
class Rectangle extends Shape {
    constructor (id, x, y, width, height) {
        super(id, x, y) // 부모 생성자 호출
        …
    }
    toString () {
        return "Rectangle > " + super.toString()
    }
}
class Circle extends Shape {
    constructor (id, x, y, radius) {
        super(id, x, y) // 부모 생성자 호출
        …
    }
    toString () {
        return "Circle > " + super.toString()
    }
}
```
```javascript
// es5
var Shape = function (id, x, y) {
    …
};
Shape.prototype.toString = function (x, y) {
    return "Shape(" + this.id + ")"
};
var Rectangle = function (id, x, y, width, height) {
    Shape.call(this, id, x, y);
    …
};
Rectangle.prototype.toString = function () {
    return "Rectangle > " + Shape.prototype.toString.call(this);
};
var Circle = function (id, x, y, radius) {
    Shape.call(this, id, x, y);
    …
};
Circle.prototype.toString = function () {
    return "Circle > " + Shape.prototype.toString.call(this);
};
```


## Static Members

static 키워드는 클래스의 정적(static) 메소드를 정의함

정적 메소드는 클래스의 인스턴스화(instantiating) 없이 불리며, 클래스가 인스턴스화 되었다면 부를 수 없음!

(error: r.defaultRectangle is not a function)

정적 메소드는 어플리케이션(application)을 위한 유틸리티(utility) 함수를 생성하는데 주로 사용된다.

```javascript
// es6
class Rectangle extends Shape {
    …
    static defaultRectangle () {
        return new Rectangle("default", 0, 0, 100, 100)
    }
}
class Circle extends Shape {
    …
    static defaultCircle () {
        return new Circle("default", 0, 0, 100)
    }
}
var defRectangle = Rectangle.defaultRectangle()
var defCircle    = Circle.defaultCircle()
```

```javascript
// es5
var Rectangle = function (id, x, y, width, height) {
    …
};
Rectangle.defaultRectangle = function () {
    return new Rectangle("default", 0, 0, 100, 100);
};
var Circle = function (id, x, y, width, height) {
    …
};
Circle.defaultCircle = function () {
    return new Circle("default", 0, 0, 100);
};
var defRectangle = Rectangle.defaultRectangle();
var defCircle    = Circle.defaultCircle();
```

> **참고** 객체 리터럴의 super.prop 사용하기
> 
> 객체 리터럴로 아래와 같이 메소드를 선언한 경우, Object.setPrototypeOf()를 이용하면,
>
> super.부모 클래스의 메소드()처럼 사용 가능

>
> ```javascript
> // es6
> var obj1 = {
>   method1() {
>    console.log("method 1");
>   } 
> }
> var obj2 = {
>   method2() {
>    super.method1();
>  	}
> }
> Object.setPrototypeOf(obj2, obj1);
> obj2.method2(); // logs "method 1"
> ```

> ```
> Object{}
> - method2: function()...
> - __proto__: Object
> -- method1: function() ...
> --- __proto__: Object
> ```


## Getter/Setter

클래스에도 Getter / Setter 포함되었음 (es5에서 오브젝트에 대한 getter/setter 추가)

**get/set** 키워드를 사용하여 객체의 프로퍼티를 function에 바인드 시키고, 그 속성이 조회될 때, 사용하게 됨


```javascript
// es6
class Rectangle {
    constructor (width, height) {
        this._width  = width
        this._height = height
    }
    set width  (width)  { this._width = width               }
    get width  ()       { return this._width                }
    set height (height) { this._height = height             }
    get height ()       { return this._height               }
    get area   ()       { return this._width * this._height }
}
var r = new Rectangle(50, 20)
r.area === 1000
```
```javascript
// es5
var Rectangle = function (width, height) {
    this._width  = width;
    this._height = height;
};
Rectangle.prototype = {
    set width  (width)  { this._width = width;               },
    get width  ()       { return this._width;                },
    set height (height) { this._height = height;             },
    get height ()       { return this._height;               },
    get area   ()       { return this._width * this._height; }
};
var r = new Rectangle(50, 20);
r.area === 1000;
```

객체의 defineProperty 메소드를 이용하여 이미 존재하는 객체의 getter정의하기!

클래스는 하나의 Object임으로, 내부적으로 아래와 같이 동작

> **Object.defineProperty() 메소드** 는 
>
> 객체에 새로운 프로퍼티를 정의하거나, 객체의 프로퍼티를 수정하고, 그 객체를 반환받음

```javascript
var o = { a:0 }
Object.defineProperty(o, "b", { get: function () { return this.a + 1; } });
console.log(o.b) // Runs the getter, which yields a + 1 (which is 1)
```


> [참고]
> 
> * https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Object_initializer
>
> * https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty
>