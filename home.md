## 프로젝트 설명 ##
SubjectManager는 이수 교과목을 학기별, 이수 구분별로 조회할 수 있는 기능과 수강 신청, 조회, 삭제 기능이 있는 웹 프로젝트 입니다.

DBMS 연결 설정 수정은 */src/main/webapp/WEB-INF/prop/jdbc.properties* 파일을 수정하시면 됩니다.

프로젝트에서 사용하는 데이터는 [/SQL/subjectManager_DB_DUMP.sql](https://github.com/MingyuBae/Spring-HW2-subjectManager/blob/master/SQL/subjectManager_DB_DUMP.sql)에서 받으실 수 있습니다.

* 사용 언어 및 라이브러리: Java, Spring 4, mysql-connector-java, hivernate-validator, JSP, JSTL
* 빌드 스크립트: Maven
* 개발 환경: Windows 10, STS 3.7.3 (Eclipse Mars.2), JDK 1.8.0, Tomcat 8.5, MySQL 5.7.16


## 프로젝트 디렉토리 구조 ##
* 빈 설정 파일: */src/main/webapp/WEB-INF/spring/*
* 프로퍼티 파일: */src/main/webapp/WEB-INF/prop/*
* 뷰 (JSP): */src/main/webapp/WEB-INF/views/*
* 자바 소스 파일: */src/main/java/kr/ac/hansung/mingyu/spring/subjectManager/*
