# 정의

자기 고유의 속성과 행동을 1개 이상 취할 수 있는 데이터 저장소.

# 특징

key와 value 쌍으로 이루어져 있으며 key는 속성/행동의 이름이며 value는 속성/행동의 값이다.
* key + 문자열 조합으로 key의 값을 저장하거나, 불러올 수 있다.

# 사용법

```
var person = {
  name: 'kim',
  age: 30
};

console.log(person.name);    // 값 가져오는 방법 1
console.log(person['name']); // 값 가져오는 방법 2
```