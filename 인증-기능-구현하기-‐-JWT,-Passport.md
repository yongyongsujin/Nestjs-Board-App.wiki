# JWT(Json Web Token)
- 당사자간에 정보를 JSON 개체로 안전하게 전송하기 위한 컴팩트하고 독립적인 방식을 정의하는 개방형 표준(RFC 7519).<br>
- 이 정보는 디지털 서명이 되어있으므로 확인하고 신회 가능함.<br>
- 즉, 정보를 안전하게 전할 때 혹은 유저의 권한 같은 것을 체크하기 위해 사용하는데 유용한 모듈.<br>
- 로그인 시, 고유 유저를 위한 토큰 생성에 사용됨.<br>

### JWT 의 구조
- Header : 토큰에 대한 메타 데이터 포함함 (타입, 해싱 알고리즘, SHA256, RSA 등...)<br>
- Payload : 유저정보, 만료정보, 주제 등...<br>
- Verify Signature(by Secret Text) : 토큰이 보낸 사람에 의해 서명되었으며, 어떤 식으로든 변경되지 않았는지 확인하는데 사용되는 서명.<br>
<img width="1330" height="826" alt="image" src="https://github.com/user-attachments/assets/978e7174-f8bf-4114-ba2f-0151d2db68ac" /><br>


### JWT 사용 흐름 예시
1. 유저 로그인
2. 토큰생성(Payload 에 있는 정보와 Verify Signature 에 있는 Secret Text 를 header 에 표시한 해싱 알고리즘 방식으로 토큰 생성)
3. 토큰보관
4. 유저가 Admin 만 볼 수 있는 게시물 접근 요청 - Admin 유저 요청 or Admin 이 아닌 유저 요청
5. 요청 전송 시, 보관 중인 Token 을 Header 에 넣어서 같이 전송.
6. 서버에서 JWT 를 이용해 Token 다시 생성해, 두 값을 비교.
7. 이때 통과되면 게시물 열람 가능. 불통 시, 게시물 열람 불가능.
<img width="557" height="169" alt="image" src="https://github.com/user-attachments/assets/b6512eaf-bf70-4add-9d94-303727ec491f" />


### JWT 모듈을 통한 토큰 생성하기
`npm install @nestjs/jwt @nestjs/passport passport passport-jwt --save`

- 애플리케이션에 JWT, Passport 모듈 등록하기
  > auth 모듈의 imports 에 모듈 넣어주기<br>
  > <img width="534" height="370" alt="image" src="https://github.com/user-attachments/assets/ccacf6fc-c090-42ab-bebe-008598813a8a" />

- 로그인 성공 시 JWT를 이용해 토큰 생성해주기
  > Service 에서 SignIn 메소드에서 생성<br>
  > (auth 모듈에 JWT 를 등록해줘서 Service 에서 JWT 사용 가능)<br>
  > <img width="539" height="314" alt="image" src="https://github.com/user-attachments/assets/ab406da6-6e97-4e01-9935-89b2294b6ec9" />
  > <img width="793" height="324" alt="image" src="https://github.com/user-attachments/assets/005f784d-a8ee-46b4-a553-a550a06eaa3d" />

  > Controller 의 return 값도 맞춰서 수정<br>
  > <img width="863" height="144" alt="image" src="https://github.com/user-attachments/assets/16494fb8-933e-4322-b92c-74585ad0644e" />

  > postman 테스트<br>
  > <img width="954" height="418" alt="image" src="https://github.com/user-attachments/assets/b6be0706-eb02-48d6-8eeb-32aad1d308c9" />
  > <img width="1331" height="797" alt="image" src="https://github.com/user-attachments/assets/de2d6472-95b3-4c92-b8c8-3eb081be599b" />


# Passport
- 토큰을 갖고 요청 보낼 때, 서버에서 그 토큰이 유효한 것인지 체크한 후 <br>
-> 유효하다면 payload  안에 들어있는 username 을 이용해 DB 에 있는 유저인지 체크 <br>
-> 있는 유저라면 DB 에서 가져오고, 없는 유저라면 Error 반환. <br>
<img width="589" height="222" alt="image" src="https://github.com/user-attachments/assets/b249a04c-797e-4ff2-88dc-a0d12b2fa63c" />

1. passport-jwt 모듈 설치
`npm install @types/passport-jwt --save`
2. nestjs_board_app/src/auth/jwt.strategy.ts 생성
