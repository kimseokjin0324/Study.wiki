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
#2021/6/30
##회원 서비스 개발
회원 서비스는 회원 리포지토리,도메인을 활용해서 실제 비지니스 로직을 작성하는 과정  
1. src/main/java/.. 에 service 패키지를 만들고 클래스를 만든다.  
![](https://ifh.cc/g/RqBQ16.png)  
* 회원 가입 코드는 간단하다 memberRepository에 member객체를 저장만하면된다  
  -memberRepository.save(member);  
   return member.getId();
* 비지니스 로직을 만들때 같은 이름이 있는 중복회원 안된다 했음.  
* ifPresent라는 함수를 쓰는데 현재 존재한다면이라는 조건로직을 실행함(result가 Optional로 감싸져있기 때문에 ifPresent를 사용할수있다)  
* vscode에서는 ctrl+R -> ctrl->M을 해서 메소드를 추출 


***
## 회원서비스 테스트
`<src/test/java/hello/hellospring/>`    
1. 위에서 만든 회원서비스를 테스트하기위해 위 경로에 service폴더를 만들고 MemberServiceTest.java파일을 만든다.
2. 회원가입이 제대로 되는지 테스트를 진행하여 같은 값을 비교한다. 
![](https://ifh.cc/g/eCypmQ.png)  

`회원가입 테스트 예외상황`  
![](https://ifh.cc/g/Xlauf6.png)  
* 테스트를 진행을 할때는 예외인 상황을 생각하자
> 테스트를 진행할때는 //given //when //then이 구조를 생각하면서 하면 편하다
1. member1과 member2에 spring이라는 똑같은 값을 주었다.
2. 똑같은 값이 나오면 즉 중복일시 이미존재하는 회원임을 나타난다.  

![](https://ifh.cc/g/aLztyJ.png)
* 위에서 사용했던 try~catch문을 대체한 코드
> 이때 또 발생할수 있는 문제점이 있다. 작성한 테스트 코드를 전부다 돌릴시 만약 테스트내 똑같은 값으로 각각의 테스트를 진행할경우 오류가 발생할수있다는 문제점이 있다.

![](https://ifh.cc/g/bEyp4o.png)  
*같은 값으로 각각의 테스트를 진행할경우 같은값이DB에 저장되므로 clear를 시켜줘야한다.

> MemberService레파지토리랑 테스트케이스 레파지토리랑 다름, 그래서 다른인스턴스값을 가질수있다.  
해결방법_
![](https://ifh.cc/g/K98RcA.png)  
![](https://ifh.cc/g/jRqE9Y.png)  
위와 같이 test코드와 MemberService 코드를 수정해주면 문제점을 해결할수있다. 

***
# 스프링 빈과 의존관계
## 스프링 빈?
Spring IOC 컨테이너가 관리하는 자바 객체를 빈(bean)이라고 함  
## IOC?
- IoC(제어권의 역전): 객체의 생성, 생명주기의 관리까지 모든 객체에 대한 제어권이 바뀌었다는 것을 의미
 - 컴퓨넌트 의존관계 결정(Coponent dependency resolution),설정(configuration)및 생명주기(lifecycle)를 해결하기 위한 디자인 패턴(Design Pattern)  
## 스프링 빈을 등록하고 의존관계 설정하기 
* 회원 컨트롤러가 회원서비스와 회원 리포지토리를 사용할 수 있게 **의존관계**를 준비해야함 
1. membercontroller 작성  
`src/main/java/.../controller 안에 membercontroller를 작성`
* 회원 컨트롤러에 의존관계 추가
![](https://ifh.cc/g/C3oZJ4.png)  
* 생성자에 @Autowired가 있으면 스프링이 연관된 객체를 스프링 컨테이너에 찾아서 넣어준다  
이렇게 객체 의존관계를 외부에서 넣어주는것을 DI(Dependaency Interface;의존성 주입)이라고 함
* 이전 테스트에서는 개발자가 직접 주입, 이 예제에서는 @Autowired에 의해 스프링이 주입해준다.  
![](https://ifh.cc/g/9vnL8I.png)  
> helloController는 스프링이 제공하는 컨트롤러여서 스프링 빈으로 자동 등록  
+ @Controller 어노테이션을 하면 스프링빈으로 자동 등록 된다.

### 스프링 빈을 등록하는 2가지 방법
1. 컴포넌트 스캔과 자동 의존관계 설정 (위에서 한 예제)
2. 자바 코드로 직접 스프링 빈 등록하기  

### 컴포넌트 스캔 원리
* @Component 에노테이션이 있으면 스프링 빈으로 자동등록
* @Controller 컨트롤러가 스프링 빈으로 자동 등록된 이유는 어노테이션안에 @Component가  
있음
* @Component를 포함하는 다음 애노테이션도 스프링 빈으로 자동 등록  
  - @Controller
  - @Service
  - @Repository
>  회원 서비스 스프링 빈 등록  
![](https://ifh.cc/g/HeRmdL.png)  
참고: 생성자에 @Autowired를 사용하면 객체 생성 시점에서 스프링 컨테이너에서 해당 스프링 빈을 찾아서 주입한다. 생성자가 1개만 있으면 @Autowired는 생략할수있다.

>회원 리포지토리 스프링빈 등록  
![](https://ifh.cc/g/N1Rvnz.png)

  
![](https://ifh.cc/g/qwU0fT.png)  

## 자바 코드로 직접 스프링 빈 등록하기 (스프링 빈 등록 하는거 알아보기)
- 회원 서비스와 회원 리포지토리의 @Service, @Repository, @Autowired를 지우고 시작  
* /src/main/java 폴더 안에 SpringConfig.java를 만듬  
![](https://ifh.cc/g/dgBDSn.png)  
* 향후 메모리 리포지토리를 다른 리포지토리로 변경할 예정임-> 컴포넌트 스캔방식 대신 자바코드로 스프링빈을 설정  
> XML로 설정하는 방식 있지만 최근에는 잘사용하지 않는다.  
DI에는 필드 주입,setter 주입, 생성자 주입 이렇게 3가지 방법이있다. 의존관계가 실행중 동적으로 변경되는 경우가  
거의없기 때문에 생성자 주입을 권장(우리가 위에서 코드 만든부분)  
> 실무에서는 주로 정형화된 컨트롤러, 서비스 ,리포지토리 같은 코드는 컴포넌트 스캔 사용  
  정형화 되지 않거나, 상황에 따라 구현 클래스를 변경해야하면 설정을 통해 스프링 빈으로 등록  
> 주의: @Autowired를 통한 DI는 helloController,memberService등과 같이 스프링이 관리하는  
객체에서만 동작한다. 스프링 빈으로 등록하지않고 내가 직접 생성한 객체에서는 동작하지 않는다.  

# 회원 관리 예제-웹 MVC 개발
* 회원 웹 기능:홈 화면 추가
* 회원 웹 기능: 등록
* 회원 웹 기능: 조회  
## 회원 웹 기능- 홈 화면 추가 
### 홈 컨트롤러 추가
![](https://ifh.cc/g/6B0VkC.png)  
### 회원 관리용 홈 추가 
* src/main/resources/templates에 home.html 추가하기  
![](https://ifh.cc/g/KMD4IZ.png)  
* 성공한 사진  
![](https://ifh.cc/g/VUoxgt.png)  
![](https://ifh.cc/g/cZ3fHC.png)  
![](https://ifh.cc/g/rFwvWt.png)  
홈화면 추가한 사진들이다 다음은 회원 웹 기능중 등록에 대해서 추가하겠다.

## 회원 웹 기능: 등록  
![](https://ifh.cc/g/z3gMO2.png)  
MemberController에 등록 폼이 나오도록 코드를 짠다(껍데기는 만듬)
![](https://ifh.cc/g/dmJhZw.png)  
<form></form>은 입력을 할수있는 html코드이다.  
![](https://ifh.cc/g/5HMh1W.png)  
 
@GetMapping은 데이터를 조회할때 주로 쓰임  
![](https://ifh.cc/g/1W4X1s.png)  
*  MemberController 클래스 안 @GetMapping을 보면  
return "members/createMemberForm" 이므로 아까만든 createMemberForm.html 파일로 접근한다.
* <form></form>코드 사이 <input ~~>안의 name="name"은 서버로 넘어올때 key가 된다.
* createMemberForm.html 코드안에서 <form action="/members/new" method="post"> 방법이 post이므로 MemberController에서 @PostMapping()을 찾는다.@PostMapping은 데이터를 form형태에 넣어서 전달할때 주로 쓰임(등록시)
![](https://ifh.cc/g/g1wnB0.png)  
* @PostMapping에서 MemberForm form 변수를 사용하므로 아까 만든 MemberForm형태를 살펴보면 name을 get하고 set하는 코드가 등록이 되어있다. 
## 회원 웹기능 -조회
* MemberController.java에 회원 조회하는 기능을 추가한다. 
![](https://ifh.cc/g/zqdMJ5.png)  
* memberList.html 파일을 추가한다.  
![](https://ifh.cc/g/qjMQeX.png)  
* 현재 우리가 등록한 객체값들은 메모리에 있기때문에 다시 껐다키면 회원데이터가 다 사라진다.-> 데이터들을 파일이나 DB에 저장해야한다. 

***

## H2 데이터 베이스 설치
### 테이블 생성  
* H2 데이터베이스 설치
* 순수JDBC 
* 스프링 JDBCTemplate
* JPA 
* 스프링 데이터 JPA

H2 데이터베이스는 교육용으로 좋음
1. H2 데이터베이스를 다운받은후
2. cmd를 켜서 cd h2폴더명/bin 을한후 h2.bat(윈도우) 실행한다.  
![](https://ifh.cc/g/76Uvuv.png)
3. ![](https://ifh.cc/g/XJex00.png)
4. ![](https://ifh.cc/g/c9mFnI.png)  
연결을 누르면 이런화면이 뜨고 home에 test.mv.db파일 있는지 확인  
![](https://ifh.cc/g/ud1SRI.png)
5. 이후부터는 jdbc:h2:tcp://localhost/~/test 이렇게 접속  
6. 테이블 만들기  
![](https://ifh.cc/g/CMdUDD.png)  
 generated by default as identity: id에다가 값을 세팅하지않고 실행하면 DB가 자동으로 채워줌  
*** 
### 순수 JDBC(20년전 방식) 이거는 스프링입문 pdf 파일참조
* 환경 설정 : build.gradle 파일에 jdbc,h2데이터베이스 관련 라이브러리 추가 
![](https://ifh.cc/g/loT0c0.png)  
![](https://ifh.cc/g/BEqm3d.png)  
![](https://ifh.cc/g/XCPIXp.png)  
![](https://ifh.cc/g/GXM4E1.png)  
![](https://ifh.cc/g/H2iUr1.png)  
그 이후 H2데이터베이스에 데이터가 잘저장되는지 확인  
![](https://ifh.cc/g/I5nlf3.png)

## 스프링 JdbcTemplate 
* 순수 Jdbc와 동일한 환경설정을 하면됨
* 스프링 JdbcTemplate과 MyBatis 같은 라이브러리는 JDBC API에서본 반복 코드들을 대부분 제거해주면됨 but SQL은 직접 작성
* JdbcTemplate은 실무에서도 많이 사용  

## JPA 
* JPA는 기존의 반복 코드는 물론, 기본적인 SQL도 JPA가 직접 만들어 실행해준다
* JPA를 사용하면, SQL과 데이터 중심의 설계에서 객체중심의 설계로 패러다임을 전환할수 있다.
* JPA를 사용하면 개발 생산성을 크게 늘릴수있다.
* 
> build,gradle 파일에 JPA,h2 데이터베이스 관련 라이브러리 추가해준다.
*** 

## AOP
### AOP가 필요한상황
* 모든 메소드의 호출 시간을 측정하고 싶다면?
* 공통 관심사항 vs 핵심 관심 사항
* 회원 가입 시간, 회원 조회 시간을 측정하고 싶다면 
### 문제 
* 회원가입,회원조회 시간측정 기능은 핵심관심 사항이아니다.
* 시간을 측정하는 로직은 공통 관심 사항이다.
* 시간을 측정하는 로직과 핵심비지니스 로직이 섞여서 유지보수가 어렵다. 