# 프로젝트 생성
https//start.spring.io ->spring initializr을 이용해서 프로젝트를 만든다.  
> 기본 셋업
![](https://ifh.cc/g/wBXcYj.png)
C:\Users\김석진\Desktop\hello-spring (1)\hello-spring\src\main\java\hello\hellospring\HelloSpringApplication.java
C:\Users\김석진\Desktop\hello-spring (1)\hello-spring\.gradle\7.0.2\dependencies-accessors\dependencies-accessors.lock
***

> VSCODE 내에서
![](https://ifh.cc/g/W3PSl5.png)  
요즘은 src/main, src/test이렇게 나눠져있음  
src/test에는 테스트 코드가 들어가있음(요즘은 test가 매우 중요함!)  
resorces는 java파일을 제외한 나머지   
main코드를 실행 시키면 
![](https://ifh.cc/g/xp7rpS.png)  
이렇게  Tomcat이라는 스프링에 내재된 라이브러리로 포트번호 8080인 웹서버가 만들어진다  
서버를 접속을 하면  
![](https://ifh.cc/g/q5ulAS.png)  
아무것도 코드를 짠 상태가 아니기때문에 이런 화면이 나오게된다.  
이렇게 환경설정은 끝났다. 
# 라이브러리 살펴보기
핵심 라이브러리
 * spring boot-starter-web
    -  spring-boot-starter-tomcat:톰캣(웹서버)  
    -  spring-webmvc:스프링 웹 MVC
 * spring-boot-starter-thymeleaf:타임리프 템플릿 엔진(view)
 * spring-boot-starter(공통):스프링부트+스프링코어+로깅
# View 환경설정
## Welcome Page 만들기(정적페이지)
`src/main/resources/static'폴더안에 index.html이라는 파일을 만들어준다=> 화면의 기본 페이지 설정  
설정후 다시 실행을 누르면 아래와 같은 실행화면이 나온다. 
![](https://ifh.cc/g/GUJrQg.png)
Spring boot는 실행될때 먼저 index.html을 찾게됨->만약에 못찾으면 index template을 찾는 동작을 함 
##동적페이지 만들기(template engine을 사용하면)
thymeleaf라는 템플릿을 사용할것임  
웹 진입점에서 첫번째 진입점이 controller임  
src\main\java\hello\hellospring에 controller라는 패키지를 만들고  
src\main\java\hello\hellospring\controller 패키지안에 HelloController.java라는 임의의 컨트롤러를 만들어줌  
![](https://ifh.cc/g/kIpcNp.png)  
model.addattribute(data,value)형식이다. data에 value값이 들어간다
resources/templates/hello.html라는 파일을 만들어주고
실행을 돌려주면 다음과 같은 결과가 나온다  
![](https://ifh.cc/g/UpbJ8i.png)

![](https://ifh.cc/g/wNbGhK.png)
 


 
