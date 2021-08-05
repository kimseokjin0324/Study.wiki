# 스프링 웹 MVC
## 웹 서버, 웹 애플리케이션 서버 
웹-HTTP 기반으로 통신을 함

### 모든것이 HTTP(HTTP 메세지에 모든 것을 전송)
* HTML,TEXT
* IMAGE,음성,영상,파일
* JSON, XML(API)
* 거의 모든 형태의 데이터 전송 가능
* 서버간에 데이터를 주고 받을 때도 대부분 HTTP 사용
* 지금은 HTTP 시대

## 웹 서버(Web Server)
* HTTP 기반으로 동작 
* 정적 리소스 제공, 기타 부가기능
* 정적(파일) HTML, CSS, JS, 이미지, 영상

## 웹 애플리케이션 서버(WAS-Web Application Server)
* HTTP 기반으로 동작
* 웹 서버 기능 포함 + (정적 리소스 제공 가능)
* 프로그램 코드를 실행해서 애플리케이션 로직 수행 (사용자에 따라서 다른화면을 보여줄수 있음)
   - 동적 HTML, HTTP API(JSON)=REST API
   - 서블릿, JSP,스프링 MVC
* 예) 톰캣(Tomcat) Jetty,Undertow

## 웹서버, 웹 애플리케이션 서버 차이
* 웹 서버= 정적 리소스(파일), WAS는 애플리케이션 로직
* 사실은 둘의 용어,경계 모호
  - 웹 서버도 프로그램을 실행하는 기능을 포함하기도 함
  - 웹 애플리케이션 서버도 웹 서버의 기능을 제공함
* 자바는 서블릿 컨테이너 기능을 제공하면 WAS
  - 서블릿 없이 자바코드를 실행하는 서버 프레임워크도 있음
* WAS는 애플리케이션 코드를 실행하는데 더 특화

## 웹 시스템 구성-WAS,DB
* WAS,DB만으로 시스템 구성 가능
* WAS는 정적 리소스, 애플리케이션 로직 모두 제공 가능
![](https://ifh.cc/g/wu1Hwl.png)  
* WAS가 너무 많은 역할을 담당-> 서버 과부하 우려
* 가장 비싼 애플리케이션 로직이 정적 리소스 때문에 수행이 어려울수 있음
* WAS 장애시 오류 화면도 노출 불가능..

### 웹 시스템 구성 -WEB,WAS,DB
* 정적 리소스를 웹 서버가 처리
* 웹서버는 애플리케이션 로직같은 동적인 처리가 필요하면 WAS에 요청을 위임
* WAS는 중요한 애플리케이션 로직 처리 전담
![](https://ifh.cc/g/8vlfSm.png)  
* 효율적인 리소스 관리
  - 정적 리소스가 많이 사용되면 Web 서버 증설
  - 애플리케이션 리소스가 많이 사용되면 WAS 증설
![](https://ifh.cc/g/IlYXcv.png)  
* 정적 리소스만 제공하는 웹 서버는 잘 죽지않음(파일만 읽어서 클라이언트에만 제공하므로)
* 애플리케이션 로직이 동작하는 WAS 서버는 잘죽음
-> WAS,DB 장애시 WEB서버가 오류 화면(HTML) 제공 가능  


***
# 서블릿
![](https://ifh.cc/g/6tQCwS.png)  
![](https://ifh.cc/g/Kg3TuL.png)  
![](https://ifh.cc/g/2hav16.png)  
서블릿은 초록색박스를 제외한 부분들을 모두 지원해줌  
## 서블릿
특징  
![](https://ifh.cc/g/nrdjVw.png)  
* urlPatterns(/hello)의 URL이 호출되면 서블릿 코드가 실행
* HTTP 요청 정보를 편리하게 사용할 수 있는 HttpServeletRequest
* HTTP 응답 정보를 편리하게 제공할 수 있는 HttpServeletResponse
* -> 개발자는 HTTP 스펙을 매우 편리하게 사용













