# 엔티티 > 레포지토리 > 서비스 > 컨트롤러

## ID 를 이용해서 특정 게시물 가져오기 | getBoardById(id) `findOneBy`
- Service 에서 getBoardById 메소드 생성하기
> typeORM 에서 제공하는 findOne 메소드 사용하기<br>
> async await 을 이용해 데이터베이스 작업이 끝난 후 결과값을 받을 수 있게 해주기

1. 엔티티
<img width="620" height="333" alt="image" src="https://github.com/user-attachments/assets/a90aa572-dd49-49b7-a80c-2477ccefe54d" />

2. 레포지토리
<img width="481" height="246" alt="image" src="https://github.com/user-attachments/assets/599455ad-06cd-480e-8f56-81338517f56c" />

3. 서비스
<img width="634" height="457" alt="image" src="https://github.com/user-attachments/assets/6d6527af-ac70-4394-b5d6-60581718f0cb" />

4. 컨트롤러
<img width="513" height="258" alt="image" src="https://github.com/user-attachments/assets/b05a68a1-9751-47c5-b56b-a2ef0347dbbb" />


## 게시물 생성하기 | createBoard() `create`
`ts 0.3 이상에서는 Repository 직접 주입해줘야해서 repository 파일을 삭제하고 service 에서 직접 주입함`
<br>
1. 서비스 
<img width="765" height="691" alt="image" src="https://github.com/user-attachments/assets/f4434f02-aece-495a-a122-6fabe676ca95" />

2. 컨트롤러
<img width="859" height="441" alt="image" src="https://github.com/user-attachments/assets/e3c2c036-bdd9-4c2a-b57d-23f403efb1ca" />


## 게시물 삭제하기 | deleteBoard(id) `delete`
`remove(id) vs delete(id)`
- remove : 무조건 존재하는 아이템을 지워줌. 존재하지 않는 대상으로 시도 시 404 error 발생.<br>
- delete : 아이템의 존재여부 확인 후, 존재 시에만 아이템을 지워줌. 때문에 DB에 2번 접근해야하는 remove 가 아닌 delete 사용 권장.

1. 서비스 
<img width="853" height="265" alt="image" src="https://github.com/user-attachments/assets/a8c4e95d-6311-4a84-bcb5-71a52e6a9b3a" />

2. 컨트롤러
<img width="601" height="208" alt="image" src="https://github.com/user-attachments/assets/67876634-b7fe-4f31-9985-4d591e64b476" />


## 게시물 상태 업데이트하기 | updateBoardStatus(id, status) `findOneBy, save`
1. 서비스
<img width="627" height="266" alt="image" src="https://github.com/user-attachments/assets/9bd76d99-87b0-4a2c-8791-b2b445b6ccb2" />

2. 컨트롤러
<img width="684" height="322" alt="image" src="https://github.com/user-attachments/assets/341621dd-96d2-4401-810e-80fefc1a8a45" />


## 모든 게시물 가져오기 | getAllBoards() `find`
1. 서비스
<img width="583" height="153" alt="image" src="https://github.com/user-attachments/assets/e7ee8fb1-60e2-41fa-a58a-b3952b1c1b4a" />

2. 컨트롤러
<img width="502" height="189" alt="image" src="https://github.com/user-attachments/assets/c828e4e8-c54f-4b8f-af97-855b1433ed1c" />
