# 고급 데이터베이스 프로그래밍

- Java와 JDBC로 MySQL의 학생 데이터를 다루기
- JSP로 로그인과 회원가입 폼을 처리한 실습 기록
- 웹 프로젝트 자료와 Python 데이터 시각화 연습도 함께 정리해 둠

## 날짜별 실습 목차


| 날짜 | 목차 | 주요 작업 |
| --- | --- | --- |
| 2024.12.09 | [CH02 스크립트 태그](CH02_스크립트_태그/) · [CH03 디렉티브 태그](CH03_디렉티브태그/) | 변수 선언과 반복문 출력, 현재 날짜 표시, 공통 헤더와 푸터 분리 |
| 2024.12.10 | [CH04 액션 태그](CH04_액션태그/) | 같은 날짜 페이지를 이용해 요청 전달과 결과 포함 방식 비교 |
| 2024.12.11 | [PPT 05 JDBC](PPT05강_JDBCProgramming/) · [CH02](CH02_스크립트_태그/) · [PPT 08 내장 객체](PPT08강_내장객체/) | 학생 정보 조회·변경 예제 작성, CH02 폴더 정리와 표현문 추가, 로그인 요청 정보 확인 |
| 2024.12.12 | [PPT 08 요청과 응답](PPT08강_내장객체/) | HTTP 헤더 조회, 로그인 결과별 페이지 이동, 5초 간격 새로고침 |
| 2024.12.14 | [PPT 08 오류와 출력](PPT08강_내장객체/) · [PPT 09 폼 태그](PPT09강_폼태그/) | 404 오류 응답, 로그인 입력값 출력, 회원가입 폼과 처리 페이지 작성 |
| 2024.12.15 | [PPT 09 · form04](PPT09강_폼태그/form04.jsp) | 회원가입 항목을 개별 파라미터로 읽어 출력하는 예제 추가 |
| 2024.12.16 | [PPT 09 · form06](PPT09강_폼태그/form06.jsp) | 요청에 포함된 파라미터 이름을 순회해 이름과 값을 표로 출력 |
| 2024.12.19 | [JSP Book Market](jspBookMarket_Task/) | 도서 쇼핑몰 과제 백업 파일 업로드 |
| 2024.12.21 | [WebDB 프로젝트](WebDB_Project/) | 카페 메뉴 이미지 6개와 Tomcat 10.1 서버 설정 파일 추가 |
| 2024.12.28 | [PPT 10 DB 연동 및 활용](PPT10강_DB연동및활용/) | JSP에서 MySQL의 `JSPBookDB`에 연결하는 코드 작성 |
| 2025.04.14 | [CH05 시각화 라이브러리 2](week05_CH05_시각화_라이브러리2/CH05_연습문제.ipynb) | 건강 관련 변수의 분포와 상관관계를 그래프로 비교 |

## 주제별 실습 내용

### 1. JSP 페이지 구성과 요청 전달

- **CH02** · [선언문](CH02_스크립트_태그/declaration01.jsp)으로 정수 변수를 선언하고 [스크립틀릿](CH02_스크립트_태그/scriptlet02.jsp)에서 반복문으로 0부터 10까지 출력. [표현문](CH02_스크립트_태그/expression01.jsp)으로 현재 날짜와 시간 표시
- **CH03** · [page 지시자](CH03_디렉티브태그/page_import.jsp)로 `Date` 클래스 불러오기. [include 지시자](CH03_디렉티브태그/include02.jsp)로 헤더와 푸터를 본문에 합치고 헤더에 방문 횟수 표시
- **CH04** · [jsp:forward](CH04_액션태그/forward.jsp)로 날짜 페이지에 요청 전달. [jsp:include](CH04_액션태그/include.jsp)로 날짜 페이지의 출력 결과를 현재 페이지에 삽입

### 2. Java와 JSP에서 MySQL 연결

| 실습 파일 | 구현 내용 |
| --- | --- |
| [JDBC_Ex1.java](PPT05강_JDBCProgramming/JDBC_Ex1.java) | JDBC 드라이버를 로드하고 `sampledb`에 연결. 드라이버 로드 오류와 DB 연결 오류를 나눠서 처리 |
| [JDBC_Ex2.java](PPT05강_JDBCProgramming/JDBC_Ex2.java) | `student` 테이블 전체 조회 및 이름으로 검색. `ResultSet.next()`로 각 행을 읽고 이름, 학번, 학과 출력 |
| [JDBC_Ex3.java](PPT05강_JDBCProgramming/JDBC_Ex3.java) | `executeUpdate()`로 학생 추가 → 학번 수정 → 해당 학생 삭제 |
| [dbconn.jsp](PPT10강_DB연동및활용/dbconn.jsp) | JSP에서 `DriverManager.getConnection()`에 접속 URL과 계정 정보를 넘겨 연결 객체 생성 |

> **다음에 실행하기 전에 고칠 것**
> - `JDBC_Ex3.java`에서 테이블명 `sudent` → `student`로 수정
> - `INSERT` 문에서 열 목록 뒤에 닫는 괄호 `)` 추가

### 3. JSP 내장 객체와 폼 처리

| 내장 객체 | 실습 내용 |
| --- | --- |
| `request` | [로그인 요청](PPT08강_내장객체/request01_process.jsp)에서 전송 방식, URI, 서버 이름과 포트를 확인하고 [HTTP 헤더](PPT08강_내장객체/request02.jsp)의 이름과 값을 하나씩 출력 |
| `response` | [로그인 처리](PPT08강_내장객체/response01_process.jsp)에서 입력값에 따라 성공·실패 페이지로 이동. [자동 새로고침](PPT08강_내장객체/response02.jsp)과 [404 오류 응답](PPT08강_내장객체/response03.jsp)도 실습 |
| `out` | [입력 폼](PPT08강_내장객체/out02.jsp)에서 전송한 값을 [처리 페이지](PPT08강_내장객체/out02_process.jsp)에서 `out.println()`으로 출력 |

**회원가입 폼에서 입력값을 읽는 두 가지 방법**

- **항목별로 읽기** · [form01](PPT09강_폼태그/form01_process.jsp)과 [form04](PPT09강_폼태그/form04_process.jsp)에서 `getParameter()`로 이름, 성별, 취미 등을 하나씩 읽기
  - 연락처는 `getIntHeader()`로 읽고 있어서 폼 값 대신 HTTP 헤더를 조회함. `getParameter()`로 바꾸기
- **전체 항목 순회하기** · [form06](PPT09강_폼태그/form06_process.jsp)에서 `getParameterNames()`로 항목 이름을 가져와 반복문으로 이름과 값을 HTML 표에 출력

### 4. 프로젝트 자료

- **JSP Book Market** · [도서 쇼핑몰 과제 백업 ZIP](jspBookMarket_Task/jspBookMarket_backup.zip)
- **WebDB** · [음료와 디저트 이미지](WebDB_Project/image/) · [Tomcat 10.1 설정 파일](WebDB_Project/server/Servers/)

### 5. Python 데이터 시각화

[Google Colab 실습 노트북](week05_CH05_시각화_라이브러리2/CH05_연습문제.ipynb)에서 pandas로 분석할 변수를 선택하고 Matplotlib과 Seaborn으로 시각화

| 연습문제 | 그래프 | 비교한 내용 |
| --- | --- | --- |
| 3~4번 | 막대그래프 | 성별에 따른 흡연 상태와 음주 여부별 인원수 |
| 5~6번 | 상자그림, 바이올린 플롯 | 음주 여부와 성별에 따른 허리둘레 분포, 성별과 흡연 상태에 따른 체중 분포 |
| 7~8번 | 히트맵, PairGrid | 변수 간 상관계수, 성별로 구분한 변수별 히스토그램과 변수 쌍별 산점도 |
