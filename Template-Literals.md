# String Interpolation?

back-tick (\` \`)를 이용해 템플릿을 생성합니다.  
한줄 입력 또는 여러줄 입력이 가능합니다.
 
- `\n` 대신 'enter'로 입력
- 문자열 사이에 변수를 입력할 때는 `+ 변수 +`대신 `${변수}`로 입력

**** 주의!!  작은따옴표가 아닙니다. '' (X) \`\`(O) 

[결과]
```
안녕하세요?
프론트엔드개발팀 박상현입니다.
```
[es6]
```javascript
var name = '박상현';
var team = '프론트엔드개발';
var message = 
   `안녕하세요?
    ${team}팀 ${name}입니다.`;
console.log(message);
```

[es5]
```javascript
var name = '박상현';
var team = '프론트엔드개발';
var message = 
    '안녕하세요?\n' + team + '팀 ' + name + '입니다.';
console.log(message);
```

#Custom Interpolation

템플릿은 문자 array와 변수 arguments형태로 전달된다.
(전달되는 매개변수를 이용해 메소드를 만들면 됨!)

[es6]
```
var firstName = 'julia';
var lastName = 'park';

function tag(strings, ...values){
  console.log(strings[0]); //Hello 
  console.log(strings[2]); //!
  console.log(values[0]);  //julia
  console.log(values[1]);  //park
  
}

tag `Hello ${firstName} ${lastName}!`;
```

[es5]
```
tag(['Hello ', ' ', '!'], firstName, lastName)
```

# Raw String Access

템플릿의 \(backslashe)를 포함한 문자열에 접근할 수 있다.
특수문자를 노출하기 위해 `\`를 입력하는데 `String.raw`로 입력 그대로의 값을 접근할 수 있다.

**** 주의!!  \(backslashe)를 포함한 특수문자를 입력해야 raw값을 얻을 수 있습니다.

[입력]
```javascript
function tag(strings) {
  console.log(strings[0]);
  console.log(strings.raw[0]); 
}
tag `안녕하세요?\n\n`;
````
 
[결과]
 - strings[0]
```
안녕하세요?


```
 - strings.raw[0]
```
안녕하세요?\n\n
```

# 좋은점?

변수와 문자열을 연결하기 위해 귀찮게 `+`를 사용하지 않아도 됨.
특수문자를 그대로 입력가능.
변수와 문자열을 매개변수로 받을 수 있어 로직처리가 간편함.
