# 2021/6/29 
***

# 프로젝트 생성
https//start.spring.io ->spring initializr을 이용해서 프로젝트를 만든다.  
> 기본 셋업
![](https://ifh.cc/g/wBXcYj.png)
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


***

 
# 스프링 웹 개발 기초
* 정적 컨텐츠(서버에서 하는것이 아니라 파일을 그대로  웹브라우저에서 바로 전해주는것 )  
* MVC와 템플릿 엔진(서버에서 html을 바꿔서 웹브라우저에 전달해주는 방식 요즘 이패턴으로 개발함)
* API (json 파일방식, 서버끼리 통신할때 사용한다는듯?)

## 정적 컨텐츠(Static Content)
* 스프링 부트는 정적인 컨텐츠를 기본적으로 제공함
![](https://ifh.cc/g/FDaXXe.png) 
1. 스프링 컨테이너에서 controller가 우선순위를 가지므로 hello-static 관련 컨트롤러 검색 -> 정적 컨텐츠에없음
2. sources안에서 찾아봄 있으면 반환

***
## MVC와 템플릿 엔진
MVC:Model,View,Controller  
요즘은 View 와 Controller를 쪼개서 개발을 함 
thymeleaf 엔진의 장점 경로를 주소에 입력해도 코드를 볼수있다. 
MVC,템플릿 엔진 예제)  
![](https://ifh.cc/g/7VYtqU.png)  
1. 위에서 만들었던 컨틀롤러에 새로운 컨트롤러를 추가 기입해준다.(경로:src\main\java\hello\hellospring\controller\HelloController.java)  
2. return "hello-template"이기 때문에 template으로 가서 템플릿을 새로 만들어 준다.  
![](https://ifh.cc/g/XQBCRu.png)  
3. 실행을 시키면 화면 오류가 뜬다 이유)name이라는 키에 값을 주지 않았기때문임
4.localhost:8080/hello-mvc?name=spring!!을 하면 name에 spring!!이 저장되고 화면에도 출력이된다.  
![](https://ifh.cc/g/nEF3Zi.png)  
> 내부동작  
![](https://ifh.cc/g/1AYKAF.png)

***
# API
API 컨트롤러 추가를 해준다  
API 컨트롤러는 html에 결과값이 들어가는것이나라 return 값 자체가 들어가게 된다.(json형식(key,value)로 이뤄진 파일들이 출력이된다)  
![](https://ifh.cc/g/10jEbL.png)  
![](https://ifh.cc/g/i086wr.png)  
html은 무거운 방식의 코드->최근에는 json으로 반환하는게 트랜드임  
> @ResponseBody 사용원리  
![](https://ifh.cc/g/9WX4Sv.png)  
* @RsponseBody를 사용
  - HTTP의 BODY에 문자 내용을 직접 반환
  - viewResolver 대신에 HttpMessageConverter가 동작
  - 기본 문자처리: StringHttpMessageConverter
  - **기본 객체처리**: MappingJackson2HttpMessageConverter 
  - byte 처리 등등 기타 여러 HttpMessageConverter가 기본으로 등록되어 있다.
1. localhost:8080/hello-api를 입력-<내장 톰캣 서버를 통해서 컨트롤러를 찾는다
2. @ResponseBody로 인해서 HttpMessageConverter로 전송하는데 객체이기때문에 객체는 json 형태로 변환 한다
3. 웹브라우저에 json형태로 객체를 반환함 

결론: ** API 방식 객체를 반환하는 방식 **


***

# 회원 관리 예제-백엔드 개발
* 비지니스 요구사항 정리
* 회원 도메인과 리포지토리 만들기
* 회원 리포지토리 테스트 케이스 작성
* 회원 서비스 개발
* 회원 서비스 테스트

## 비지니스 요구사항 정리
* 데이터:회원ID, 이름
* 기능: 회원 등록, 조회
* 아직 데이터 저장소가 선정되지 않음(가상의 시나리오)-DB가선정이 안됨, 그래서 가상의 시나리오로 작성   
![](https://ifh.cc/g/wyGaYw.png)  
![](https://ifh.cc/g/wFRTUw.png) 
###회원 도메인과 리포지토리 만들기
1. 회원 도메인 만들기 
![](https://ifh.cc/g/063qzZ.png)  
2. 회원 리포지토리 인터페이스
![](https://ifh.cc/g/1NROHS.png)  
3. 회원 리포지토리 메모리 구현체
![](https://ifh.cc/g/H2423y.png)  

***



