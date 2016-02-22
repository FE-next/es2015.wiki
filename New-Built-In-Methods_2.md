# New Built In Methods (2)

## Number
### Number Type Checking

> NaN(not a number) 
 
**isNaN() vs Number.isNaN()**  
전역의 isNaN()은 숫자가 아닌지에 대한 boolean값을 반환한다.  
하지만 Number형의 isNaN()은 NaN인지 판단한 후에,  
입력받은 값을 숫자형으로 변환하여 한번 더 숫자가 아닌지에 대한 boolean값으로 반환한다.

**isInfinte()**  
NaN, 양의 무한대, 음의 무한대를 제외한 모든 숫자는 true를 반환  

```javascript
isNaN(123) === false
isNaN("abcd") === true

Number.isNaN(123) === false
Number.isNaN("abcd") === fasle

Number.isFinite(Infinity) === false
Number.isFinite(-Infinity) === false
Number.isFinite(NaN) === false
Number.isFinite(123) === true
```

### Number Safety Checking
> Number.MAX_SAFE_INTEGER = 9007199254740991 //(2의 53승 -1),  
Number.MIN_SAFE_INTEGER = -9007199254740991 //-(2의 53승 -1)

MAX_SAFE_INTEGER값과 MIN_SAFE_INTEGER값 사이의 안전한 값인지 확인  
javascript는 [배정 밀도 부동 소수점 형식 번호](https://en.wikipedia.org/wiki/Double-precision_floating-point_format) 에 지정된 [IEEE 754 ](https://en.wikipedia.org/wiki/IEEE_floating_point)만 안전하게 숫자를 나타낼 수 있다.  

```javascript
Number.isSafeInteger(Math.pow(2, 53));      // false
Number.isSafeInteger(Math.pow(2, 53) - 1);  // true
```

### Number Comparison
숫자형에 정의된 property 상수  
계산, 정의, 변경할 수 없다.  

**Number.EPSILON**     
JavaScript로 나타낼 수 있는 가장 작은 수   
```javasciprt
Number.EPSILON    //2.220446049250313e-16
```

**Number.MAX_SAFE_INTEGER**  
JavaScript로 안전하게 나타낼 수 있는 가장 큰 수  
```javasciprt
Number.EPSILON    //9007199254740991
```

**Number.MAX_VALUE**  
JavaScript로 나타낼 수 있는 가장 큰 수  
```javasciprt
Number.EPSILON    //1.79E+308
```
**Number.MIN_SAFE_INTEGER**  
JavaScript로 안전하게 나타낼 수 있는 가장 작은 수  
```javasciprt
Number.MIN_SAFE_INTEGER    //−9007199254740991
```

**Number.MIN_VALUE**  
JavaScript로 나타낼 수 있는 0에 가장 가까운 수  
```javasciprt
Number.MIN_VALUE    //5.00E-324
```

**Number.NaN**  
숫자가 아닌 값  
```javasciprt
Number.NaN    //NaN
```

**Number.NEGATIVE_INFINITY**  
JavaScript로 나타낼 수 있는 가장 큰 음수보다 작은 값  
```javasciprt
Number.NEGATIVE_INFINITY    //-Infinity
```

**Number.POSITIVE_INFINITY**  
JavaScript로 나타낼 수 있는 가장 큰 양수보다 큰은 값  
```javasciprt
Number.POSITIVE_INFINITY    //Infinity
```


### Number Truncation
정수를 반환하는 함수  
양수, 음수와 관계없이 소수점을 버림한 값을 반환한다.  
매개변수는 숫자형태로 반환하여 실행한다.   

```javascript
//es6
Math.trunc(42.7) // 42
Math.trunc( 0.1) // 0
Math.trunc(-0.1) // -0
Math.trunc('-1.123'); // -1
Math.trunc(NaN);      // NaN

//es5
function mathTrunc (x) {
    return (x < 0 ? Math.ceil(x) : Math.floor(x));
}
```

### Number Sign Determination

전달받은 매개변수가 어느 종류 숫자에 속하는지 판단
> return values - 1, -1, 0, -0, NaN  

```javascript
//es6
Math.sign(7)  // 1
Math.sign(0)   // 0
Math.sign(-0) // -0
Math.sign(-7)  // -1
Math.sign(NaN) // NaN

//es5
function mathSign (x) {
    return ((x === 0 || isNaN(x)) ? x : (x > 0 ? 1 : -1));
}
```

## Tip
Math, Number의 정의된 상수나 함수를 사용하기 위해 변수로 할당하지 않아도 static property값으로 접근가능하다.  
단순히 비교하거나 값을 사용하기 위해 new Number, new Math를 선언할 필요는 없다.  

## 참고
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc  
https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Math/sign