# const?
상수 선언(const)은, 값에 대한 읽기 전용의 참조를 생성합니다.  
  이는 값이 불변이라는 것을 의미하지는 않습니다.  
 단지 해당하는 변수가,  재할당(reassign)이 불가능하다는 것을 의미합니다.  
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
object의 속성(attr) 대한 re-assign은 가능했습니다.  이를 봤을 때 값이 불변(Immutable) 하지는 않습니다.  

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


# 문법
```javascript
// 주의: 상수는 대소문자 구분 없이 선언 가능합니다.
 // 그렇지만 컨벤션을 따르자면 상수는 대문자를 이용해 선언해주었습니다.
 const MY_FAV = 7;

// 상수는 초기값이 반드시 필요합니다.
 const FOO;   // SyntaxError: missing = in const declaration

// 상수는 오브젝트에도 유효하게 적용 가능합니다.
 const MY_OBJECT = {"key": "value"};

// 오브젝트를 재선언하려고 하면 실패할 겁니다.
 // (파이어 폭스와 크롬에선 그렇지만 사파리에서는 재할당이 될 겁니다.) 
MY_OBJECT = {"OTHER_KEY": "value"};

// 그렇지만, 오브젝트의 속성(attribute)은 상수 규칙에 의해 보호받지 못합니다.
 // 따라서 다음과 같은 식의 구문은 아무런 문제 없이 수행됩니다. 
MY_OBJECT.key = "otherValue";
```


# 올바른 사용법은?

참조되고, 로직상에 변경될 일이 없는 경우에만 사용됩니다. (예를 들어 PI)  
Babel 변환을 하더라도 var로 치환되기 때문에  로직상으로는 조작이 가능합니다.  
의식적으로 용법에 맞게 사용하려고 해야 합니다.