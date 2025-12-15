## Module
* @ Module () 데코레이터로 주석이 달린 클래스로 <br>
@ Module () 데코레이터는 Nest 가 애플리케이샨 구조를 구성하는 데 사용하는 메타 데이터를 제공함
* 각 응용 프로그램에는 하나 이상의 모듈(루트 모듈)이 있으며, 루트 모듈은 Nest가 사용하는 시작점임
#### 모듈 생성
`nest g module 모듈명`
> src 폴더 내에 모듈 폴더 및 모듈 파일이 자동으로 생성됨
<img width="702" height="317" alt="image" src="https://github.com/user-attachments/assets/8e1e7257-02b9-4953-b79f-269efafcf8f0" />


## Controller
* 들어오는 요청을 처리하고 클라이언트에 응답을 반환
* 컨트롤러는 @ Controller 데코레이터로 클래스를 데코레이션하여 정의함
<img width="285" height="77" alt="스크린샷 2025-12-15 오후 2 55 46" src="https://github.com/user-attachments/assets/a915e6ca-1486-4e8d-a2f1-efb292943bb5" />

* 데코레이터를 인자를 Controller 에 의해서 처리되는 '경로'로 받음
#### 컨트롤러 생성
`nest g controller 모듈명 --no-spec`
> cli 는 '모듈명' 폴더를 찾아 그 안에 컨트롤러 파일 생성 및 모듈 파일 내에 컨트롤러를 자동으로 넣어줌
<img width="779" height="334" alt="image" src="https://github.com/user-attachments/assets/2cadbacf-025b-46dc-ac05-b34000f67ef6" />


## Providers
* Nest 의 기본개념
* 주요 특징 : 종속성을 주입할 수 있다는 것


## Service
* @Injectable 데코레이터로 감싸져서 모듈에 제공되며, 이 서비스 인스턴스는 애플리케이션 전체에서 사용 가능
* 서비스는 컨트롤러에서 데이터의 유효성 체크를 하거나 DB에 아이템을 생성하는 등의 작업을 하는 부분을 처리함
#### 서비스 생성
`nest g service 모듈명 --no-spec`
> cli 는 '모듈명' 폴더를 찾아 그 안에 서비스 파일 생성 및 모듈 파일 내에 프로바이더를 자동으로 넣어줌
<img width="746" height="363" alt="image" src="https://github.com/user-attachments/assets/11addeaf-2566-47f1-b9c3-993e601cc3da" />

#### 컨트롤러에서 서비스 생성
<img width="983" height="288" alt="image" src="https://github.com/user-attachments/assets/f7cbdc81-d8bd-4401-937e-c60d040b4750" />

