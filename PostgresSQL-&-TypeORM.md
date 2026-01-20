## PostgresSQL 설치하기
1. PostgresSQL
- https://postgresapp.com/downloads.html
2. pgAdmin
- https://www.postgresql.org/ftp/pgadmin/pgadmin4/v9.11/macos/


## TypeORM
### ORM (Object Relationshop Mapping)
- 객체와 관계형 DB 의 데이터를 자동으로 변형 및 연결하는 작업. <br>
- ORM을 이용한 개발은 객체와 DB 의 변형에 유연하게 사용 가능함.

### TypeORM
- nodejs 에서 실행되고 TypeScript 로 작성된 객체 관계형 매핑 라이브러리.<br>
- MySQL, PostgresQL, MariaDB, MS SQL Server, Oracle, SAP Hana 및 WebSQL 과 같은 여러 DB를 지원함.<br>
- 특징과 이점
> 모델 기반으로 DB 테이블 체계를 자동으로 생성<br>
> DB 에서 객체를 쉽게 삽입, 업데이트 및 삭제 가능<br>
> 테이블 간의 매핑(일대일 일대 다 및 다 대다) 가능<br>
> 간단한 CLI 명령 제공
<img width="738" height="288" alt="image" src="https://github.com/user-attachments/assets/6bad729c-cc42-4e03-8130-4b32f03e2827" /> 

### TypeORM 애플리케이션 이용하기
`npm install pg typeorm @nestjs/typeorm --save`

<img width="526" height="280" alt="image" src="https://github.com/user-attachments/assets/38722cad-f5e6-43ba-996e-3e5c45601d2f" />


## 게시물을 위한 엔티티(Entity) 생성하기
### Entity 생성 이유
TypeORM 사용 시, DB 테이블로 변환 되는 Class 이기 때문에 CREATE TABLE... 처럼 쿼리로 생성하지 않고 <br>
클래스를 생성한 후 그 안에 컬럼을 정의해준다.

- @Entity()
> Entity 데코레이터 클래스는 Board 클래스가 엔티티임을 나타내는 데 사용됨<br>
> CREATE TABLE board 부분임

- @PrimaryGenerateColumn()
> id 열이 Board 엔터티의 기본 키 열임을 나타내는 데 사용됨

- @Column()
> Board 엔터티의 title 및 description 과 같은 다른 열을 나타내는 데 사용됨

<img width="605" height="321" alt="image" src="https://github.com/user-attachments/assets/ca3cbc78-7b0e-4e4d-b774-ec9eae48e750" />


## Repository 생성하기
`Repository 는 엔터티 개체와 함꼐 작동하며 엔터티 찾기, 삽입, 업데이트, 삭제 등을 처리함`

- 데이터베이스에 관련 된 일은 서비스에서 하는 게 아닌 Repository 에서 해줌. 이것을 Repository Pattern 이라고 부름. <br>
ex) INSERT, FIND, DELETE 등등
<img width="594" height="396" alt="image" src="https://github.com/user-attachments/assets/74c25af1-96ed-41f1-8e20-a9f208591935" />

- @EntityRepository() 
> 클래스를 사용자 정의(CUSTOM) 저장소로 선언하는 데 사용됨.<br>
> 사용자 지정 저장소는 일부 특정 엔터티를 관리하거나 일반 저장소 일 수 있음.

<img width="495" height="284" alt="image" src="https://github.com/user-attachments/assets/8a0ad0bd-06c0-4e7a-9eb1-e1cc9ce79b0d" />
<img width="538" height="156" alt="image" src="https://github.com/user-attachments/assets/111c6407-079c-4bbd-8328-3914e3e33673" />



