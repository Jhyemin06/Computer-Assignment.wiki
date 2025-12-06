# 실습 결과
> SQLite 공식 홈페이지 접속 후 Window 환경 맞춤 sqlite 파일 다운 후 실행

## sqlite3.exe 실행 화면
  + 실행 직후 화면에 ```Connected to a transient in-memory database.``` 메시지가 표시
<img width="750" height="374" alt="sqlite3 exe_실행화면 결과" src="https://github.com/user-attachments/assets/0dcf994f-c686-4a95-a24f-c78a428d35e2" />

## CREATE TABLE 실행 및 .table 확인 화면
  + 명령어
```
CREATE TABLE department (
    departid INT NOT NULL,
    name VARCHAR(32) NOT NULL,
    numstudent INT NULL,
    PRIMARY KEY (departid)
);
```
 입력으로 테이블 생성 및  ```.table``` 입력으로 테이블 생성 
  + 결과: ```department``` 출력 확인
<img width="766" height="328" alt="CREATE TABLE table 확인 결과" src="https://github.com/user-attachments/assets/43668d97-5d17-49ee-b356-fd63f5f50c63" />

## INSERT 실행 및 SELECT 조회 결과 화면 (오류 메시지 포함)
  + 명령어: ```INSERT INTO department VALUES (1, '컴퓨터정보공학과', 40);```, ```SELECT * FROM department;```, 
 ```INSERT INTO department VALUES (1, '컴퓨터시스템공학과', 80);```
  + 결과: ```Error: UNIQUE constraint failed: department.departid``` 오류 메시지가 출력
  + 추가 명령어: ```INSERT INTO department VALUES (2, '컴퓨터시스템공학과', 80);
INSERT INTO department VALUES (3, '컴퓨터정보통신공학과', 120);``` 입력

<img width="887" height="627" alt="INSERT 실행(오류 메세지 포함) 및 SELECT 조회 화면 결과" src="https://github.com/user-attachments/assets/5277fa2f-cb53-46f0-8c66-706b5eccb7c9" />

## .save 및 .open 실행 화면
  + 명령어: ```.save univ```, ```.open univ```, ```.tables```
  + 결과: ```department``` 출력 확인
<img width="898" height="732" alt="SAVE 및 OPEN 실행 화면" src="https://github.com/user-attachments/assets/3491d757-2156-4362-8008-8176f0364c9a" />

---

# 실습 소감

SQLite를 사용하여 SQL 명령어를 직접 실행해본 경험으로 DB의 기본 동작 원리의 구조와 실습 방법을 알게 되어 다시 활용하여 해볼 수 있을 거 같다.