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


