# const?
상수 선언(const)은, 값에 대한 읽기 전용의 참조를 생성합니다. 
  이는 값이 불변이라는 것을 의미하지는 않습니다.  단지 해당하는 변수가,  재할당(reassign)이 불가능하다는 것을 의미합니다.
js의 적합한 표현이면 무엇이든 할당 가능합니다.

es6
```javascript
const PI = 3.141593;
```

es5
```javascript
var PI = 3.141593;
```

# Re-assign const
const 로 정의된 값을 변경하려고 하면 에러를 냅니다.
babel transform에도 read-only 라고 노출되며 변환 실패


# Assign Object
object의 속성(attr) 대한 re-assign은 가능했습니다. 이를 봤을 때 값이 불변(Immutable) 하지는 않습니다.

es6
```javascript
const PI = {
    test: 123
};
```

es5
```javascript
var PI = {
    test: 123
};
PI.test = 321;
```
