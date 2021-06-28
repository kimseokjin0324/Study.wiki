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

> <JPA 내부동작>
1. 엔티티의 매핑 정보를 바탕으로 적절한 SELECT SQL을 생성
2. JDBC API를 사용하여 SQL을 DB에 날림
3. DB로부터 결과를 받아옴
4. 결과(ResultSet)를 객체에 모두 매핑

* 쿼리를 JPA가 만들어 주기 때문에 Object와 RDB 간의 패러다임 불일치를 해결할 수 있다.

`<JPA를 써야하는 이유>`
1. SQL을 직접 작성하지 않으므로 생산성이 향상됨
2. SQL을 관리하지 않으므로 유지보수가 용이
3. JPA가 하나의 추상 계층 역할을 하므로 JPA만 관리하면 되므로 패러다임 불일치를 해소 

***
실제 JPA가 내부적으로 어떻게 동작하는지 이해하려면 **영속성 컨텍스트**에 대해 공부를 해야함
### 엔티티 매니저 팩토리/엔티티 매니저
웹 어플리케이션에서 **엔티티 매니저 팩토리**(EndtityManagerFactory)가 고객의 요청이 올 때마다 **엔티티 메니저**(EntityManager)를 생성한다
엔티티 매니저는 내부적으로 DB커넥션을 사용해서 DB를 사용한다
> 엔티티 매니저 펙토리(EntityManagerFactory)란?
* 엔티티매니저를 관리함
* 엔티티 매니저는 엔티티를 저장하고, 수정하고, 삭제하고, 조회하는 등 엔티티와 관련된 모든 일을 처리한다.
* 애플리케이션에서 바라보는 DB가 한 개라면 엔티티 매니저 팩토리도 한 개이다.
* 여러 스레드가 동시에 접근해도 안전하다
* `EntityManagerFactory emf = Persistence.createEntitiyManagerFactory("name");`

> 엔티티 매니저(EntityManager)란? 
* 특정 작업을 위해 데이터베이스에 액세스(Access)하는 역할을 가진 것
* 엔티티를 데이터 베이스에 등록,수정,삭제,조회 할 수 있다.
* 엔티티와 관련된 모든 일을 처리하기에 이름 그대로 엔티티를 관리하는 관리자
* 여러 스레드가 동시에 접근하면 동시성 문제가 발생, 따라서 스레드 간에는 공유는 안됨
* `EntityManager em= emf.createEntityManager();`
***
### 영속성 컨텍스트란?
> 엔티티를 영구 저장하는 환경(EntityManager.persist(entity);)
* 엔티티를 DB에 저장하는것이 아니라 영속성 컨텍스트에 저장한다는것
* 애플리케이션과 데이터베이스 사이에서 객체를 보관하는 가상의 데이터베이스 같은 역할을 한다  
* 영속성 컨텍스트는 논리적인 개념으로, 눈에 보이지 않는다. 엔티티 매니저를 통해서 영속성 컨텍스트에 접근한다.

`영속성 컨텍스트의 특징`
* 엔티티 매니저를 생성할 때 하나 만들어짐
* 엔티티 매니저를 통해서 영속성 컨텍스트에 접근하고 관리할 수 있다. 

### 엔티티의 생명주기
* 비영속(new/transient): 영속성 컨텍스트와 전혀 관계가 없는상태
* 영속(managed): 영속성 컨텍스트에 저장된 상태
* 준영속(detached): 영속성 컨텍스트에 저장되었다가 분리된 상태
* 삭제(removed): 삭제된 상태

![](https://media.vlpt.us/images/neptunes032/post/ecd3b113-862f-4158-a208-e1eeec92d61d/image.png)

`비영속(new/transient)`
* 엔티티 객체를 생성했지만 아직 영속성 컨텍스트에 저장하지 않은 상태
> Member member = new Member();

`영속(managed)`
* 엔티티 매니저를 통해서 엔티티를 영속성 컨텍스트에 저장한 상태를 말하면 영속성 컨텍스트에 의해 관리된다는 듯
> em.persist(member);

`준영속(detached)`
* 영속성 컨텍스트가 관리하던 영속 상태의 엔티티를 더이상 관리하지 않으면 준영속 상태가 됨, 특정 엔티티를 준영속 상태로 만드려면 em.detach()를 호출하면 된다.
>   em.detach(member);  //엔티티를 영속성 컨텍스트에서 분리해 준영속 상태로 만든다

>   em.clear();     //영속성 컨텍스트를 비워도 관리되던 엔티티는 준영속상태가 된다.

>   em.close();    //영속성 컨텍스트를 종료해도 관리되던 엔티티는 준영속 상태가 된다.

`준영속 상태의 특징`
* 1차 캐시,쓰기지연,변경 감지,지연 로딩을 포함한 영속성 컨텍스트가 제공하는 어떠한 기능도 동작하지 않는다.
* 식별자 값을 가지고 있다

`삭제`
* 엔티티를 영속성 컨텍스트와 데이터베이스에서 삭제한다
> em.remove(member);

***
### 영속성 컨텍스트의 특징
* 영속성 컨텍스트의 식별자 값

영속성 컨텍스트는 엔티티를 식별자 값으로 구분함. 따라서 영속 상태는 식별자 값이 반드시 있어야함

* 영속성 컨텍스트와 데이터베이스 저장

JPA는 보통 트랜잭션을 커밋하는 순간 영속성 컨텍스트에 새로 저장된 엔티티를 데이터 베이스에 반영하는데 이를 `flush`라 함 

`영속성 컨텍스트가 엔티티를 관리하면 생기는 장점`
1. 1차 캐시
2. 동일성 보장
3. 트랜잭션을 지원하는 쓰기 지연
4. 변경 감지 
5. 지연 로딩 

### <1차 캐시>
영속성 컨텍스트 내부에 캐시가 있고 (id,instance)의 맵 형태를 갖고 엔티티가 저장이 된다. 이를 1차 캐시`데이터나 값을 미리 복사해 놓는 임시 장소`라고 한다. 영속 상태의 엔티티를 이곳에 저장한다. 1차 캐시의 키는 식별자값(데이터베이스의 기본 키 )이고 값은 엔티티 인스턴스이다.

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FblsBzW%2FbtqFcN1dVRK%2FEYpjNc8R8tnJSpRtIC6Fj1%2Fimg.png)

<조회하는 방법>
> Member member=em.find(Member.class,"member1"); //em.find(엔티티 클래스 타입, 식별자 값);

<조회의 흐름>
1. 1차 캐시에서 엔티티를 찾는다.
2. 있으면 메모리에 있는 1차 캐시에서 엔티티를 조회한다
3. 없으면 데이터베이스에서 조회한다.
4. 조회한 데이터로 엔티티를 생성해 1차 캐시에 저장한다(엔티티를 영속상태로 만든다.)
5. 조회한 엔티티를 반환한다. 

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbgRAP6%2FbtqFbB1uCQG%2F6yRnxmE2SevKVNMWMsLAK1%2Fimg.png)

1. em.persist(member)로 member가 영속성 컨텍스트에 영속되면, 1차 캐시는 이를 담는다.
2. 이후 조회 시 DB에 접근해서 member1을 탐색하는것이 아니라 1차 캐시를 먼저 훝어 member1을 바로 찾을 수 있고
3. 캐시에 없다면 DB에서 검색 후 해당 객체를 1차 캐시에 저장하고 반환한다. 
* 이런 1차 캐시를 거친 조회로 엔티티의 동일성 보장이 가능하다.


### <영속 엔티티의 동일성 보장>
영속성 컨텍스트는 엔티티의 동일성을 보장한다.
> Member a = em.find(Member.class,"member1");  
Member b= em.find(Member.class,"member2");  
System.out.print(a==b); //true

> 동일성 비교: 실제 인스턴스가 같다 `==`을 사용해 비교한다  
동등성 비교: 실제 인스턴스는 다를 수 있지만 인스턴스가 가지고 있는 값이 같다. `equals()`메소드를 구현해서 비교한다.

### 트랜잭션을 지원하는 쓰기 지연(transactional write-behind)
`em.find(member)`를 사용해 member를 저장해도 바로 INSERT SQL이 DB에 보내지는것이 아님  
엔티티 매니저는 트랜잭션을 커밋하기 직전까지 내부 쿼리 저장소에 INSERT SQL을 모아둔다.  
트랜잭션을 커밋` 관계형 데이터베이스 관리 시스템(RDBMS)에서 트랜잭션을 종료하고 다른 사용자에게 변경된 모든 사항을 보이도록 만드는 문`할 때 모아둔 쿼리를 DB에 보낸다.  
이것을 트랜잭션을 지원하는 쓰기 지연이라고 한다. 
> transaction.begin();  
em.persist(memberA);  
em.persist(memberB);  
//----1------  
em.flush();  
//----2-----  
transaction.commit();

* SQL 쿼리를 바로 전송할수도, 나중으로 지연시킬수도 있다.  
-> 쿼리를 쓰기 지연SQL버퍼에 쿼리를 담아 뒀다가,영속성 컨텍스트의 명령에 따라 DB에 전송되기 때문이다. 
1.memberA가 컨텍스트에 영속되면, 우선 1차 캐시로 들어가고 쿼리는 SQL 버퍼에 넣어진다.
2.memberB가 다음으로 컨텍스트에 영속되면, 1차캐시로 들어가고 쿼리는 SQL버퍼에 넣어진다. 

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbgRAP6%2FbtqFbB1uCQG%2F6yRnxmE2SevKVNMWMsLAK1%2Fimg.png)  
3.transaction을 commit하거나,컨텍스트에 버퍼를 비우도록 명령하면(flush)  
->버퍼의 쿼리가 DB로 넘어간다.  
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fedxd3C%2FbtqFct9Mvcy%2FYKyatg5I4lQKlQfJV0yo01%2Fimg.png)


### 변경 감지
JPA로 엔티티를 수정할 때는 단순히 엔티티를 조회해서 데이터를 변경하면 된다.  

`변경감지의 흐름`
1. 트랜잭션을 커밋하면 엔티티 매니저 내부에 먼저 플러시가 호출된다.
2. 엔티티와 스냅샷`(특정 시간에 저장 장치의 상태를 나타냄)`을 비교하여 변경된 엔티티를 찾는다. 
3. 변경된 엔티티가 있으면 수정 쿼리를 생성해서 쓰기 지연 SQL 저장소에 저장됨
4. 쓰기 지연 저장소의 SQL을 플러시 한다.
5. 데이터베이스 트랜잭션을 커밋한다. 
> 변경 감지는 영속성 컨텍스트가 관리하는 영속 상태의 엔티티만 적용됨

`사용 예`
> EntityManager em= emf.createEntityManager();  
EntityTransaction transaction = em.getTransaction();  
transaction.begin();  
Member member=em.find(Member.class,"member1');  
member.setName("뇨영삼");  
transaction.commit();

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdG1iTX%2FbtqFa7GzKP5%2FtCELwKVoc1dz9DgjNN58CK%2Fimg.png)  
* SQL이 flush 되기전,SQL 버퍼에 저장될 당시의 객체 값(스냅샷값)과 엔티티의 현재 값을 비교하여 수정이 있을 경우 SQL을 일괄 변경하여 DB에 업데이트 하는 것이다.  
=> 이때 해당 객체만 변경하는 것이 아니라, 모든 객체의 SQL을 전부 변경한다. 

### 플러시 
플러시는 영속성 컨텍스트의 변경 내용을 데이터베이스에 반영한다.  
영속성 컨텍스트의 엔티티를 지우는게 아니라 변경 내용을 데이터베이스에 동기화 시키는것.

`플러시의 흐름`
1. 변경 감지가 동작해서 스냅샷과 비교해서 수정된 엔티티를 찾는다.
2. 수정된 엔티티에 대해서 수정 쿼리를 만들고 SQL 저장소에 등록
3. 쓰기 지연 SQL 저장소의 쿼리를 데이터베이스에 전송함

`플러시하는 방법`
1. `em.flush(); //직접호출(직접 쓸 일 거의X, 보통 테스트 용으로 쓰임)`
2. 트랜잭션 커밋시 자동 호출
3. JPQL 쿼리 실행시 자동 호출 

***

`<JPA의 구현체>`
JPA의 대표적인 구현체로는 **Hibernate**, EclipseLink, DataNucleus, OpenJPA, TopLink Essentials 등이 있다

->이 구현체들을 ORM Framework라고 부름 
`Framework:하나의 애플리케이션을 구축할때 모든 애플리케이션의 공통적인 개발환경을 제공해 주는것 `
***
## Hibernate
* 자바 기반의 ORM, JPA 구현체 중 하나 
* DB서버에 있는 관계형 DB table과 java객체를 매핑(연결)시켜 사용하는 프레임워크
* Hibernate와 관련된 계층은 Data Access layer == Persistence(영속성) layer
* Hibernate는 SQL을 직접 사용하지 않는다
* Repository 계층을 관리함으로 객체 지향적으로 데이터를 관리, 개발자가 비지니스 로직에 집중할 수 있는 환경을 제공함

### Hibernate Architecture
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbxUFbZ%2FbtqCTxF9HGH%2Frvhbovd7sUcJUE6BDSW7rk%2Fimg.png)
1. Configuration(설정):일반적으로 hybernate.properties 또는 hibernate.cfg.xml 파일로 작성한다  
Java 환경에서는 @Configuration으로 주석을 단 클래스 Configuration이다.  
Session Factory에서 Java Application 및 Database와 함께 작업할 때 사용한다.
2. Session Factory: 사용자 어플리케이션에서 Session Factory에 Session 객체를 요청하면 Session Factory는 Configuration 정보를 사용하여 Session Object를 인스턴스화 한다.
3. Session: 응용 프로그램과 데이터베이스 간의 상호작용을 나타낸다.  
세션의 인스턴스는 SessionFactory Bean으로 부터 발생
4. Query: 응용프로그램이 하나 이상의 저장된 객체(Persistence Object)에 대해 데이터베이스를 쿼리할수 있게 한다.
5. First-level cache: 데이터베이스와 상호작용 하는 동안 Hibernate Session 객체가 사용하는 기본 캐시를 나타냄  
Session cache라고도 하며, 현재 세션 내에서 객체를 현재 Session에 저장함, Session에 저장된 객체에서 DB에 하는 모든 요청은 Session cache를 거친다.  
Session 객체가 활성중일 때만 Session cache를 사용할수 있다.
6. Transaction: 데이터의 영속성을 달성시키고 예기치못한 상황이 발생할 경우 롤백 할수있게한다.
7. Persistent objects: 관계형 데이터베이스의 한 필드로서 유지도니느 평범한 오래된 Java객들(POJOs)이다.  
구성 파일(hibernate.cfg.xml 또는 hybernate.properties)에서 구성하거나 @Entity 어노테이션으로 선언할수있다.
8. Second-level-cache: 여러 세션에 걸쳐 세션을 저장하는 데 사용됨(application 단위의 cache).  
Second-level-cache는 명시적으로 사용되며,해당 캐시에 대한 캐시공급자를 제공해야 한다.  
일반적인 Second-level-cache 공급자 중 하나로 EhCache가 있다. 


***
## Spring JPA

pring Data JPA는 Spring에서 제공하는 모듈 중 하나로, JPA를 더 쉽고 편하게 사용할 수 있도록 도와줍니다. JPA를 한단계 추상화 시킨 Repository 인터페이스를 제공합니다.
