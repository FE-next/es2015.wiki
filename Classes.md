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
> Class는 사실 함수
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
