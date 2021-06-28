# JPA(Java Persistence API)에 대해서
***
## 3계층 구조 
1. Presentation Layer( == UI Layer)(View 와 Controller)

2. Business Logic Layer( == Service Layer)(Service)

3. Data Access Layer( == Persistence Layer)(Repository)

![](https://blog.kakaocdn.net/dn/r3xr1/btqCNFNdpxV/S2mxPbvbv8z7Z4A3K7HLKk/img.png)
1. 프레젠테이션(클라이언트) 계층

프레젠테이션 계층은 응용 프로그램의 최상위에 위치하고 있는데 이는 서로 다른 층에 있는 데이터 등과 커뮤니케이션을 한다.

- 사용자 인터페이스를 지원한다. (인터넷 브라우저의 정적인 데이터를 제공한다.)    

- 이 계층은 GUI, 또는front-end도 불린다.

- 비즈니스로직이나 데이터관리코드를 포함해서는 안된다.

- 주로 웹서버를 뜻한다(물리적 : WEB서버)

ex) HTML, javascript, CSS, image

    

2. 애플리케이션 계층

이 계층은 비즈니스 로직 계층 또는 트랜잭션 계층이라고도 하는데, 비즈니스 로직은 워크스테이션으로부터의 클라이언트 요청에 대해 마치 서버처럼 행동한다. 차례로 어떤 데이터가 필요한지를 결정하고, 메인프레임 컴퓨터 상에 위치하고 있을 세 번째 계층의 프로그램에 대해서는 마치 클라이언트처럼 행동한다.

- 정보처리의 규칙을 가지고 있다.(동적인 데이터를 제공한다)

- middleware 또는 back-end로 불린다.

- 프레젠테이션코드나 데이터관리 코드를 포함해서는 안된다.

-주로 어플리케이션 서버를 뜻한다(물리적 : WAS서버)

ex) Java EE, ASP.NET, PHP

    

3. **데이터 계층**

데이터 계층은 데이터베이스와 그것에 액세스해서 읽거나 쓰는 것을 관리하는 프로그램을 포함한다. 애플리케이션의 조직은 이것보다 더욱 복잡해질 수 있지만, 3계층 관점은 대규모 프로그램에서 일부분에 관해 생각하기에 편리한 방법이다.

-데이터베이스를 주로 뜻한다.

-DB 또는 File System를 접근 및 관리한다.

-back-end라고도 불린다.

-주로 DB서버를 뜻한다(물리적 : DB서버)

ex) MySQL DB, Oracle DB
-프로그램의 아키텍처에서, 데이터에 영속성을 부여해주는 계층을 말한다.
-JDBC를 이용하여 직접 구현할 수 있지만 Persistence framework를 이용한 개발이 많이 이루어진다.

***

## ORM(object Relational Mapping; 객체-관계매핑)

* 객체와 관계형 데이터베이스의 데이터를 자동으로 매핑(연결)해주는 것을 말함
* 데이터베이스 데이터<---매핑--->Object필드 (객체를 통해서 간접적으로 데이터베이스 데이터를 다룬다)
* 객체 지향 프로그래밍은 **클래스**를 사용하고, 관계형 데이터베이스는 **테이블**을 사용한다.=> 객체 모델과 관계형 모델간의 불일치가 존재 
->ORM을 통해 객체 간의 관계를 바탕으로 SQL을 자동으로 생성하여 불일치를 해결
> 예를 들어 ORM프레임워크를 사용하면 객체를 데이터베이스에 저장할때 SQL문을 직접 작성하는것이아니라 객체를 자바 컬렉션에 저장하듯이 ORM프레임워크에 저장함-> ORM프레임 워크가 적절한 INSERT SQL문을 생성해서 데이터베이스 객체에 저장해준다


* Persistent API라고도함 Ex)JPA,Hibernate 등
### 객체-관계 간의 불일치
* 세분성(Granularity):경우에 때라서 데이터베이스에 있는 테이블수보다 더많은 클래스가 생길수있다.
* 상속성(Inheritance):RDBMS는 객체지향 프로그래밍언어의 특징인 상속의 개념이 없다.
> 상속(inheritance)은 객체들 간의 관계를 구축하는 방법
* 일치(Identity): RDBMS는 기본키(PK)를 이용하여 동일성을 정의, but 자바는 객체식별(a==b)과 객체 동일성(a.equals(b))을 모두 정의
* 연관성(Associations): 객체지향 언어는 방향성이 있는 객체의 참조(reference)를 사용하여 연관성을 나타내지만 RDBMS는 방향성이 없는 외래키(foreign key)를 이용해서 나타낸다.
* 탐색(Navigation): 자바와 RDBMS에서 객체를 접근하는 방법이 근본적으로 다름, 자바는 그래프 형태로 하나의 연결에서 다른 연결로 이동하여 탐색, RDBMS에서는 일반적으로 SQL문을 최소화하고 JOIN을 통해 여러 엔티티를 로드하고 대상 엔티티를 선택하는 방법으로 탐색
![](https://ifh.cc/g/IOQkbY.png)`

### SQL Mapper
* SQL<--mapping-->Object필드
* SQl문으로 직접 디비를 조작한다
* Mybatis,jdbcTemplate        
***
## JPA란?

**JPA**(Java Persistence API;자바 지속성 API)는 JAVA ORM 기술에 대한 API 표준 명세(구현이 없다), 
**Java**에서 제공하는 API이며, 자바 어플리케이션에서 관계형 데이터베이스를 사용하는 방식을 정의한 인터페이스이다(라이브러리가 아님)
 ORM 프레임워크中 하나
> 과거 엔터프라이즈 자바 빈즈(EJB)기술 표준이 있었는데 EJB에는 엔티티 빈(Entity Bean)이라는 ORM기술 이 존재했다. EJB는 자바 엔터프라이즈(J2EE)환경에서만 동작하는 한계가 있고 사용하기에 복잡하고 어려운 문제가 발생->JPA탄생
* 장점: CRUD 쿼리를 자동으로 생성해준다 `CRUD:CREATE(SQL:INSERT),READ(SQL:SELECT),UPDATE(SQL:UPDATE),DELETE(SQL:DELETE)`

`지속성/영속성(Persistent): -  데이터를 생성한 프로그램이 종료되더라도 사라지지 않는 데이터의 특성을 말한다.
                               영속성을 갖지 않는 데이터는 단지 메모리에서만 존재하기 때문에 프로그램을 종료하면 모두 잃어버리게 된다.`
### JPA  동작 과정
* JPA는 애플리케이션과 JDBC사이에서 동작함 `JDBC는 자바에서 데이터베이스에 접속할수있도록하는 API`
* 개발자가 JPA를 사용하면, JPA 내부에서 JDBC API를 사용하여 SQL을 호출하여 DB와 통신한다.
`<JPA 구성요소>`
1. javax.persistance 패키지로 정의된 API 그자체
2. JPQL(Java Persistence Query Language;객체지향 쿼리 언어) `JPQL은 관계형 데이터베이스의 엔티티에 대한 쿼리를 만드는데 사용`
3. 객체/관계 메타데이터

`<JPA를 사용하는이유>`
- SQL 중심적인 개발에서 객체 중심으로 개발
- 개발 생산성 향상
- 유지보수 편의
- 패러다임의 불일치 해결
- 성능 향상
- 데이터 접근 추상화와 벤더 독립성
- 자바 ORM 표준 기술


`<JPA 저장>`
![](https://blog.kakaocdn.net/dn/dFs2LR/btqyG7GAg7V/a2WeG1kC4F0MYCZOQFGEo0/img.png)
* MemberDAO에서 객체를 저장하고 싶을때 개발자는 JPA에 Member 객체를 넘긴다
`<JPA 내부동작>`
1. Member 엔티티를 분석
2. INSERT SQL을 생성
3. JDBC API를 사용하여 SQL을 DB에 전송

`<JPA 조회>`
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fbo4b2f%2FbtqyHfK7gJQ%2FKsQeBXPFWxC9e8imPsRsU1%2Fimg.png)
* 개발자는 member의 pk(기본키)값을 JPA에게 넘김

`<JPA 내부동작>`
1. 엔티티의 매핑 정보를 바탕으로 적절한 SELECT SQL을 생성
2. JDBC API를 사용하여 SQL을 DB에 날림
3. DB로부터 결과를 받아옴
4. 결과(ResultSet)를 객체에 모두 매핑

* 쿼리를 JPA가 만들어 주기 때문에 Object와 RDB 간의 패러다임 불일치를 해결할 수 있다.

`<JPA를 써야하는 이유>`
1. SQL을 직접 작성하지 않으므로 생산성이 향상됨
2. SQL을 관리하지 않으므로 유지보수가 용이
3. JPA가 하나의 추상 계층 역할을 하므로 JPA만 관리하면 되므로 패러다임 불일치를 해소 \

`<JPA의 구현체>`
JPA의 대표적인 구현체로는 **Hibernate**, EclipseLink, DataNucleus, OpenJPA, TopLink Essentials 등이 있다

->이 구현체들을 ORM Framework라고 부름 
`Framework:하나의 애플리케이션을 구축할때 모든 애플리케이션의 공통적인 개발환경을 제공해 주는것 `
***
## Hibernate
자바 기반의 ORM, JPA 구현체 중 하나 

DB서버에 있는 관계형 DB table과 java객체를 매핑(연결)시켜 사용하는 프레임워크

Hibernate와 관련된 계층은 Data Access layer == Persistence(영속성) layer

## Spring Data JPA


