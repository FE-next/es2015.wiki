ES6의 철학은 이유가 없다면 새로운 요소를 추가하지 않는 것입니다.  
ES6에 새로 추가된 대부분의 요소들은 다른 랭귀지에서 유용성이 검증된 것들입니다.  


### 배열을 루프로 순회하기 위해 어떤 방법을 사용하나요?

```javascript
for (var index = 0; index < myArray.length; index++) {
  console.log(myArray[index]);
}
```

### ES5에서는? forEach!!
```javascript
myArray.forEach(function (value) {
  console.log(value);
});
```

### forEach의 단점?
- break나 return으로 벗어날수가 없습니다. (끝까지 뱅뱅뱅)

### 그렇다면, for-in은?
- 안티 패턴입니다. 배열 말고도 확장 속성들을 접근할 수 있기 때문.

### 배열을 간단히 iterator 로 만들기

```myObject[Symbol.iterator]()``` 메소드를 추가하면 JS는 해당 객체를 어떻게 순회(loop)해야 하는지 알아냅니다.  
문법이 생소할 수 있지만, 단순히 특정 객체안에 들어있는 함수를 실행한다라고 생각하면 쉽습니다.

### 문법이 이상한데요?
[Symbol.iterator] 이 구문은 어떤 뜻일까요?  
이 구문에서 중요한 것은 메소드의 이름입니다. 표준화 위원회가 이 메소드를 .iterator() 메소드라고 명명해도 좋았을 것입니다.  
하지만 기존에 작성된 코드의 어떤 객체가 이미 .iterator()라는 메소드를 갖고 있다면 문제가 무척 복잡해집니다.  
그래서 표준화 위원회는 평범한 문자열로 메소드 이름을 정하는 대신 symbol을 사용하기로 결정했습니다.  


```javascript
var iter = myObject.Iterator(); // will return iterator
```

iterator가 되는 녀석이 있고, 되지 않는 녀석이 있습니다.
```javascript
// 가능
new Map()[Symbol.iterator]()
new Set()[Symbol.iterator]()
[][Symbol.iterator]()
```


for-of는 일반 object가 되지 않습니다.
속성을 순회하고 싶다면, Object.keys 메서드를 사용합니다.
```javascript
// 불가능
{}[Symbol.iterator]()
new WeakMap()[Symbol.iterator]()
// 불가능
{}[Symbol.iterator]()


// 객체 순회
// 객체의 모든 속성을 콘솔에 출력합니다
for (var key of Object.keys(someObject)) {
  console.log(key + ": " + someObject[key]);
}
```

```javascript
var nums = [1,2,3];
var iter = nums[Symbol.iterator]();
console.log(iter.next());
```

### for-of
이미 이터레이터가 내재가 되어 있습니다. 조금 더 간편한거 같습니다.

```javascript
// AS-IS
var map = new Map();

map.set(0, '123');
map.set(2, '123');
map.set(3, '123');

var itr = map[Symbol.iterator]();

while(1){
    var result = itr.next();
    console.log(result.value);
    if(result.done === true){
       break;
    }
}


// TO-BE

var map = new Map();

map.set(0, '123');
map.set(2, '123');
map.set(3, '123');

for(var n of map){
  console.log(n);
}


```


- 코드를 작성하다보면 반복적으로 어떤 일을 수행해야 될 일이 많습니다.
- 그때 잘 활용하면 매우 좋을꺼 같네요.