# minto

스터디 파트3에서 진행하는 프로젝트 "민토"입니다.

## 기술 스택

- **Backend**: Spring Framework 4.0.3
- **ORM**: MyBatis 3.2.3
- **Database**: MySQL
- **View**: Tiles 3, JSP, JSTL
- **Cache**: EhCache
- **Build**: Maven
- **Language**: Java 1.8

## 주요 기능

- Spring MVC 기반 웹 애플리케이션
- MyBatis를 이용한 데이터베이스 연동
- Tiles를 이용한 레이아웃 관리
- EhCache를 이용한 캐싱

## 프로젝트 구조

```
minto/
├── src/main/java/          # Java 소스 코드
├── src/main/resources/     # 설정 파일 (MyBatis, Log4j)
├── src/main/webapp/        # 웹 리소스 (JSP, 설정)
└── pom.xml                 # Maven 설정
```

## 실행 방법

1. MySQL 데이터베이스 설정
2. Maven 의존성 설치: `mvn install`
3. 웹 서버(Tomcat 등)에 배포
