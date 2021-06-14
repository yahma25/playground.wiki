# 정의

자기 고유의 속성과 행동을 1개 이상 취할 수 있는 데이터 저장소.

# 특징

key와 value 쌍으로 이루어져 있으며, key=이름 value=값이다.

### 객체 생성 방법

```
// 중괄호
var person = {
  name: 'kim',
  age: 30
};

// new 생성자
var person = new Object();
```

### 값 가져오는 방법
```
var person = {
  name: 'kim',
  age: 30
};

console.log(person.name);    // 속성 접근자('.' = dot) 사용
console.log(person['name']); // 중괄호에 key 이름 문자열 삽입
```