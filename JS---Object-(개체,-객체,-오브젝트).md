# 정의

자기 고유의 속성과 행동을 1개 이상 취할 수 있는 데이터 저장소.

<br>

# 특징

key와 value 쌍으로 이루어져 있으며, key=이름 value=값이다.

<br>

### 객체 생성 방법

```
// 객체 리터럴
var person = {
  name: 'kim',
  age: 30
};

// new 생성자
var person = new Object();
```
객체 리터럴
* 2개 이상의 서로 다른 타입의 데이터를 한 번에 초기화 가능

new 생성자
* 하나의 데이터(첫 번째 파라미터)만 취급하며, 파라미터로 전달 받은 데이터의 타입에 맞는 객체를 생성함
  * ex) undefined/null=빈 객체({}), 문자열=String 객체, 숫자=Number 객체, 함수=function 객체, 배열=object 객체

<br>

### 값 가져오는 방법(속성 접근자)
```
var person = {
  name: 'kim',
  age: 30
};

console.log(person.name);    // 점 표기법('.' = dot) 사용
console.log(person['name']); // 대괄호에 key 이름 문자열 삽입
```

<br>

#### 대괄호 특징
* 문자열을 key 이름으로 사용하기 때문에 점 표기법에 비해 제한이 없는 편
* 어떠한 문자열도 사용 가능하며, key 이름을 변수로 설정해서 사용도 가능

```
var person = {};
person['34r5$T%TG56yhf4 34r3 errt'] = 123;
console.log(person['34r5$T%TG56yhf4 34r3 errt']); // 123

var stringKey = '34r5$T%TG56yhf4 34r3 errt';
console.log(person[stringKey]); // 123
```
<br>

함수를 사용하면 파라미터 이름이 곧 key가 됨
```
function createPerson(name, age) {
	return { name, age }; // 단축 구문
}

var person = createPerson('kim', 10);
console.log(person.name, person.age); // 'kim', 10
```

<br>

### 속성의 존재여부 확인 방법
```
var person = {
  name: 'kim',
  job: 'developer'
};
console.log(person.age === undefined); // true
console.log('name' in person); // true

const career = 'job';
console.log(career in person); // true. 변수의 값을 key 이름으로 확인
```