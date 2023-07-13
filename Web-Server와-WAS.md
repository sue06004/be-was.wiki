## Web Server
#### Web Server의 개념
- 소프트웨어와 하드웨어로 구분된다.
- 하드웨어: Web 서버가 설치되어 있는 컴퓨터
- 소프트웨어: 웹 브라우저 클라이언트로부터 HTTP 요청을 받아 정적인 컨텐츠(.html .jpeg. css등)를 제공하는 컴퓨터 프로그램

#### Web Server의 기능
**HTTP 프로토콜을 기반으로 하여 클라이언트(웹 브라우저 또는 웹 크롤러)의 요청을 서비스 하는 기능을 담당한다.**
- 기능1)
  - 정적인 컨텐츠 제공
  - WAS를 거치지 않고 바로 자원을 제공
- 기능2)
  - 동적인 컨텐츠 제공을 위한 요청 전달
  - 클라이언트의 요청(Request)을 WAS에 보내고, WAS가 처리한 결과를 클라이언트에게 전달(응답, Response)

#### Web Server가 필요한 이유
Web Server에서는 정적 컨테츠만 처리하도록 하여 Application Server의 부담을 줄일 수 있다.  

#### Web Server의 예
- Apache Server, Nginx, IIS(Windows 전용 Web 서버) 등

## WAS(Web Application Server)
#### WAS의 개념
- DB조회나 다양한 로직 처리를 요구하는 동적인 컨텐츠를 제공하기 위해 만들어진 Application Server
- HTTP를 통해 컴퓨터나 장치에 애플리케이션을 수행하는 미들웨어(소프트웨어 엔진)이다.
- 웹 컨테이너 혹은 서블릿 컨테이너라고도 불린다.
- Container란 JSP, Servlet을 실행시킬 수 있는 소프트웨어를 말한다. 즉, WAS는 JSP, Servlet 구동 환경을 제공한다.

#### WAS의 역할
**WAs = Web Server + Web Container**
- Web Server 기능들을 구조적으로 분리하여 처리하고자 하는 목적으로 제시되었다.

#### WAS의 주요 기능
- 프로그램 실행 환경과 DB 접속 기능 제공
- 여러 개의 트랜잭션 관리 기능
- 업무를 처리하는 비즈니스 로직 수행

#### WAS가 필요한 이유
Web Serve만을 이용한다면 동적 컨텐츠의 결과값을 미리 다 만들어 놓아야 하지만 그러기엔 자원이 부족하다.
따라서 WAS를 통해 요청에 맞는 데이터를 DB에서 가져와서 결과를 만들어서 제공함으로써 자원을 효율적으로 사용할 수 잇다.

#### WAS의 예
- Tomcat, JBoss, Jeus, Web Sphere 등

## Web Service Architecture
![image](https://github.com/sue06004/be-was/assets/64758888/0da4c14c-855b-4d44-b9d2-5c11f53a7d0c)


## Reference
https://gmlwjd9405.github.io/2018/10/27/webserver-vs-was.html
