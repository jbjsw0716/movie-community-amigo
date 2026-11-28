# 영화 커뮤니티 AMIGO

영화 정보를 찾아보고 영화에 대한 이야기를 나누는 웹 서비스입니다. 한국정보교육원 Java 교육 과정의 최종 팀 프로젝트로, 영화 데이터 조회와 커뮤니티 게시판을 한 서비스에 구성했습니다.

| 구분 | 내용 |
| --- | --- |
| 교육기관 | 한국정보교육원 |
| 유형 | 최종 팀 프로젝트 |
| 기간 | 2024년 |
| 팀 구성 | 4인 |
| 기술 | Java 11, Spring Boot, Spring Security, Spring Data JPA, Querydsl, MySQL, Thymeleaf |

## 주요 기능

- 영화 목록에서 작품을 둘러보고 상세 정보를 조회합니다.
- 커뮤니티 게시판에서 게시글 목록과 상세 내용을 볼 수 있습니다.

## 팀에서 맡은 일

- 팀장으로 협업을 조율하고 요구사항 분석을 맡았습니다.
- 영화 정보를 저장하고 조회하기 위한 데이터 구조를 설계하고 영화 데이터베이스를 관리했습니다.

## 코드 살펴보기

- 영화 목록·상세 요청 — [MovieController.java](src/main/java/com/keduit/board/controller/MovieController.java)
- 영화와 감독·장르·제작 국가 데이터 구조 — [JPA 엔티티](src/main/java/com/keduit/board/entity)
- 커뮤니티 목록·상세 요청 — [ArticleController.java](src/main/java/com/keduit/board/controller/ArticleController.java)

로컬 실행에는 Java 11, MySQL 접속 설정, 조회에 사용할 영화 데이터가 필요합니다. 프로젝트의 빌드 설정과 의존성은 [pom.xml](pom.xml)에서 확인할 수 있습니다.

[프로젝트 시연 영상](https://youtu.be/dT4tVgNpvo4)
