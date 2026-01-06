## 빌트인 파이프를 이용한 유효성 체크 
### 필요한 모듈
1. class-validator 
2. class-transformer

### 파이프 사용하기
<img width="509" height="240" alt="image" src="https://github.com/user-attachments/assets/56fa270b-5a2e-466a-b3fe-181c8ad9502e" />


## 커스텀 파이프를 이용한 유효성 체크
### 구현방법
PipeTransform 이란 인터페이스를 새롭게 만들 커스텀 파이프에 구현해줘야함.<br>
이 인터페이스는 모든 파이프에서 구현해줘야 함.<br>
그리고 이것과 함께 모든 파이프는 transform() 메소드를 필요로 함.<br>
이 메소드는 NestJS 가 인자를 처리하기 위해 사용됨.<br>
<img width="686" height="192" alt="image" src="https://github.com/user-attachments/assets/e6e6c345-4352-46ff-99e2-81676a3238bf" />

### transform(arg1, arg2) 메소드
`arg1 : 처리가 된 인자의 값(value)`<br>
`arg2 : 인자에 대한 메타 데이터를 포함한 객체`

transform 메소드에서 return 된 값은 route 핸들러로 전해짐.
만약 예외(Exception)가 발생하면 클라이언트에 바로 전해짐.

### 구현하기
<img width="667" height="199" alt="image" src="https://github.com/user-attachments/assets/3189c8bd-b118-4e31-97c0-e2f657991746" />

<img width="707" height="444" alt="image" src="https://github.com/user-attachments/assets/81a5c108-f70b-4131-9810-45847aadbc52" />


