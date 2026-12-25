---
title: "JPA 완전 정복 Part 2 · 스프링 부트와 JPA로 서점 주문 구현하기"
date: 2026-12-25
draft: false
description: "Java 25와 Spring Boot 4.1.2로 서점 주문 웹 애플리케이션을 만듭니다. 회원 가입부터 상품 수정, 재고 차감과 취소, 주문 검색까지 구현하고 변경 감지와 병합의 차이를 JUnit과 실제 SQL로 확인합니다."
tags: ["JPA", "Spring Boot", "Hibernate", "Spring MVC", "Thymeleaf", "JUnit", "Java"]
categories: ["Java"]
series: ["JPA 완전 정복"]
series_order: 2
showTableOfContents: true
---

박여름 회원이 12,000원짜리 책 《작은 서점》을 두 권 주문했다. 다음 날 서점에서 책 제목을 《작은 서점 개정판》으로 바꾸고 판매가를 15,000원으로 올렸다. 이제 주문 내역에는 어떤 제목과 금액이 보여야 할까?

상품 목록에는 개정판이 15,000원으로, 어제 주문한 내역에는 원래 제목과 **24,000원**이 보여야 한다. 그런데 주문 금액을 `item.getPrice() * count`로 계산하면 과거 주문까지 30,000원으로 바뀐다. 더 까다로운 문제도 있다. 주문 전에 열어 둔 상품 수정 화면에서 가격만 바꿨는데 재고가 8권에서 10권으로 돌아갈 수 있다.

[Part 1에서 살펴본 영속성 컨텍스트와 연관관계](/posts/jpa-complete-guide-part-1/)를 이번에는 웹 요청에 적용해 보자. 어느 시점의 값을 저장할지, 트랜잭션은 어디까지 이어지는지, 화면에는 무엇을 넘길지를 서점 주문 한 건으로 따라간다.

## 완성한 서점에서 먼저 주문해 보기

[모퉁이 서점 예제 프로젝트 내려받기](shop.zip)

압축 파일에는 Gradle Wrapper, 자바 소스, Thymeleaf 화면과 테스트가 들어 있다. 본문은 핵심 코드만 발췌했으므로 전체 클래스는 첨부한 프로젝트에서 확인하자.

JDK 25를 준비하고 압축을 푼 뒤 `shop` 디렉터리에서 실행한다. 처음에는 Gradle과 의존성을 내려받을 인터넷 연결이 필요하다.

```bash
java -version
./gradlew --version
./gradlew test
./gradlew bootRun
```

Windows PowerShell에서는 `./gradlew` 자리에 `.\gradlew.bat`을 쓴다. macOS나 Linux에서 실행 권한 오류가 나면 `chmod +x gradlew`를 한 번 실행한다. 테스트는 자체적으로 데이터를 만들며 서버를 새로 실행하면 빈 서점이 열린다.

브라우저에서 `http://127.0.0.1:8080/`을 열어 다음 순서로 확인한다.

| 화면에서 할 일 | 확인할 결과 |
| --- | --- |
| 회원 등록에서 박여름, 서울, 한강로, 04300 입력 | 회원 목록에 우편번호의 첫 0까지 보인다. |
| 상품 등록에서 작은 서점, 12000, 10, 김작가, 9780000000019 입력 | 도서 재고가 10권이다. |
| 상품 주문에서 박여름과 작은 서점을 고르고 2권 주문 | 주문 금액은 24,000원, 남은 재고는 8권이다. |
| 상품 목록에서 제목과 가격을 작은 서점 개정판, 15000으로 수정 | 새 가격이 보이고 재고는 8권이다. |
| 주문 목록에서 여름을 입력하고 주문 상태로 검색 | 제목은 작은 서점, 단가는 12,000원이다. |
| 주문 취소 후 상품 목록 확인 | 주문 이력은 남고 재고가 10권으로 돌아온다. |

![상품의 판매가를 변경한 뒤에도 박여름 회원의 주문 내역에는 작은 서점 두 권과 주문 금액 24000원이 남아 있다.](orders.png)

로그인과 권한 검사, 결제, 실제 배송 연동은 생략했다. 로컬에서 가상 데이터로 실습한다. `Ctrl+C`로 서버를 종료하면 메모리 DB도 사라진다.

## Part 1의 프로젝트를 웹 애플리케이션으로 바꾸기

### 강의와 다른 버전부터 맞추기

강의 영상은 Spring Boot 2.x, 보충 자료의 `build.gradle`은 3.4.4와 Java 17을 기준으로 한다. Part 1에서는 Boot 4.1.2의 의존성 목록(BOM)을 이용하고 자바 `main()`에서 JPA를 직접 시작했다. 이번에는 **같은 BOM과 Java 25를 유지하고 스프링 부트 애플리케이션을 실행한다.** 강의에서 다룬 회원, 상품, 주문을 새 프로젝트에 구현하므로 Part 1의 소스 파일을 복사할 필요는 없다.

| 구분 | 이전 예제 또는 강의 자료 | 이번 프로젝트 |
| --- | --- | --- |
| 웹 | `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| 영속성 | `javax.persistence`와 `jakarta.persistence` 혼용 | `EntityManager`와 `PersistenceContext` 모두 `jakarta.persistence` |
| 입력 검증 | `javax.validation` | `jakarta.validation`과 Validation 스타터 |
| 테스트 | JUnit 4의 `@RunWith`, 보충 자료의 JUnit 5 | JUnit Jupiter 6.0.3과 `@SpringBootTest` |
| H2 | 별도 서버와 TCP 연결 | H2 2.4.240을 애플리케이션 안에서 실행 |
| 트랜잭션 | Part 1의 `emf.callInTransaction()` | 서비스의 `@Transactional` |

[Boot 4.1 스타터 목록](https://docs.spring.io/spring-boot/4.1/reference/using/build-systems.html)에서 `starter-web`은 사용 중단 예정으로 표시된다. 새 MVC 프로젝트에는 `starter-webmvc`를 사용한다. 강의의 회원 리포지토리 예시처럼 `EntityManager`만 바꾸고 `javax.persistence.PersistenceContext`를 남기면 빌드가 깨진다. 반면 `javax.sql.DataSource`는 자바 표준 라이브러리에 속하므로 그대로 둔다.

### Gradle 구성과 실제 버전 확인

새로 만든다면 Spring Initializr에서 Gradle - Groovy, Java, Spring Web, Thymeleaf, Spring Data JPA, Validation, H2 Database를 고른다. 생성 시점에 따라 버전이 달라질 수 있어 첨부 예제는 아래처럼 고정했다. Lombok 없이 생성자와 메서드를 직접 작성했다.

**build.gradle**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.1.2'
}

repositories { mavenCentral() }

java {
    toolchain { languageVersion = JavaLanguageVersion.of(25) }
}

dependencies {
    implementation platform(org.springframework.boot.gradle.plugin.SpringBootPlugin.BOM_COORDINATES)
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-thymeleaf'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    runtimeOnly 'com.h2database:h2'

    testImplementation 'org.springframework.boot:spring-boot-starter-data-jpa-test'
    testImplementation 'org.springframework.boot:spring-boot-starter-webmvc-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

test { useJUnitPlatform() }
```

플러그인의 `BOM_COORDINATES`를 가져오면 Boot 버전을 한 곳에만 적을 수 있다. Part 1의 `application` 플러그인과 `JpaMain` 실행 설정은 여기서 쓸 일이 없다. Boot 플러그인이 개발용 `bootRun`과 실행 가능한 JAR을 만드는 `bootJar`를 제공한다.

```bash
./gradlew dependencyInsight --dependency hibernate-core --configuration runtimeClasspath
./gradlew dependencyInsight --dependency junit-jupiter-engine --configuration testRuntimeClasspath
```

예제에서 확인한 조합은 Jakarta Persistence 3.2.0, Hibernate ORM 7.4.13.Final, Spring Data JPA 4.1.2, Thymeleaf 3.1.5.RELEASE다. Java 25로 Gradle을 실행하려면 [Gradle 9.1.0 이상](https://docs.gradle.org/current/userguide/compatibility.html)이 필요하다. 첨부한 Wrapper는 9.9.3이다. IDE에서만 빌드가 실패한다면 프로젝트 SDK와 Gradle JVM을 각각 확인한다.

### 누가 EntityManager를 열고 닫을까?

`src/main/java/blog/shop/ShopApplication.java`가 시작점이다. 나머지 클래스도 `blog.shop` 패키지에 뒀다. 패키지를 나눌 때는 이 클래스 아래에 `domain`, `repository`, `service`, `web`을 두면 기본 스캔 범위에 들어온다.

```java
package blog.shop;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ShopApplication {
    public static void main(String[] args) {
        SpringApplication.run(ShopApplication.class, args);
    }
}
```

Part 1의 `PersistenceConfiguration`, 엔티티 등록 목록, 수동 팩토리 생성 코드는 옮기지 않는다. 부트의 자동 설정이 데이터 소스와 `EntityManagerFactory`, 트랜잭션 매니저를 구성한다. 직접 만든 리포지토리에는 다음 두 타입을 사용한다.

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
```

`@PersistenceContext`로 주입받는 객체는 현재 트랜잭션의 영속성 컨텍스트에 작업을 전달하는 프록시다. 같은 트랜잭션에서 여러 리포지토리를 거쳐도 같은 회원을 같은 객체로 다룰 수 있다. 리포지토리에서 `em.close()`나 `em.getTransaction().begin()`을 직접 호출하지 않는다.

### H2와 SQL 로그 설정

**src/main/resources/application.yml**

```yaml
server:
  address: 127.0.0.1
spring:
  datasource:
    url: jdbc:h2:mem:shop
  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: create-drop
    properties:
      hibernate:
        format_sql: true
logging:
  level:
    org.hibernate.SQL: debug
```

- `jdbc:h2:mem:shop`은 현재 애플리케이션에서 쓸 메모리 DB다. 별도 H2 서버를 먼저 켤 필요가 없다. 서버 방식으로 바꾼다면 강의 영상의 `;MVCC=TRUE` 옵션은 제거한다.
- `create-drop`은 시작할 때 스키마를 만들고 종료 시 삭제한다. 보관할 데이터가 있는 DB에 이 설정을 적용하면 안 된다.
- `org.hibernate.SQL`로 실행문을 보고, 물음표에 들어가는 값까지 확인할 때만 `logging.level.org.hibernate.orm.jdbc.bind`를 `trace`로 설정한다. 이름과 주소도 찍히므로 실습 후 끈다.
- `open-in-view: false`로 설정했다. 서비스가 끝난 뒤 뷰에서 지연 로딩이 일어나는 실수를 목록 조회 단계에서 확인하기 위해서다.

브라우저에서 H2 콘솔을 열고 싶다면 Boot 4에서는 [H2 콘솔 모듈과 활성화 조건](https://docs.spring.io/spring-boot/4.1/reference/data/sql.html)을 확인한다. Gradle에 `runtimeOnly 'org.springframework.boot:spring-boot-h2console'`을 추가하고 로컬 개발 프로필에서만 `spring.h2.console.enabled=true`로 켠 뒤, 실행 중인 앱의 콘솔에 같은 JDBC URL을 입력한다. 다른 프로세스에서 같은 메모리 DB 이름을 입력해도 이 앱의 데이터를 볼 수 없다.

## 도메인 모델을 테이블로 옮기기

강의의 설계에는 도서·음반·영화, 카테고리 계층, 배송이 모두 등장한다. 화면에서 먼저 구현할 기능은 회원 등록과 조회, 도서 등록과 수정, 주문과 검색과 취소다. 회원의 주소는 주문할 때 복사하고 배송 완료는 테스트에서 처리한다.

### 주문 한 건에 여러 책을 담는 방법

한 회원이 여러 번 주문할 수 있고, 한 책도 여러 주문에 등장한다. 주문과 책 사이에 선만 그으면 같은 책을 어제 얼마에 몇 권 샀는지 저장할 자리가 없다. 그래서 주문에 속한 각 줄을 `OrderItem`으로 만든다.

{{< mermaid >}}
erDiagram
    MEMBERS ||--o{ ORDERS : places
    ORDERS ||--|| DELIVERIES : ships
    ORDERS ||--|{ ORDER_ITEMS : contains
    ITEMS ||--o{ ORDER_ITEMS : appears_in
    ORDERS {
        bigint id PK
        bigint member_id FK
        bigint delivery_id FK
        string status
        bigint version
    }
    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        bigint item_id FK
        string item_name
        int order_price
        int count
    }
    ITEMS {
        bigint id PK
        string dtype
        string name
        int price
        int stock_quantity
        bigint version
    }
{{< /mermaid >}}

그림에는 주문에 필요한 주요 컬럼만 표시했다. 자바 클래스는 Part 1의 `PurchaseOrder`를 따르고, 테이블 이름은 SQL의 `ORDER BY`와 혼동되지 않도록 `orders`로 정했다. 강의의 `Order`, `orderItems`는 예제에서 각각 `PurchaseOrder`, `lines`다.

| 외래 키 | 값을 쓰는 필드 | 반대쪽 탐색 |
| --- | --- | --- |
| `orders.member_id` | `PurchaseOrder.member` | 회원별 주문은 쿼리로 찾는다. |
| `orders.delivery_id` | `PurchaseOrder.delivery` | 한 배송을 두 주문이 쓰지 않도록 유일 제약을 둔다. |
| `order_items.order_id` | `OrderItem.order` | `PurchaseOrder.lines`에서 `mappedBy = "order"`를 쓴다. |
| `order_items.item_id` | `OrderItem.item` | 취소할 때 이 참조로 상품 재고를 복구한다. |

강의에서 양방향 연관관계를 설명할 때 쓴 `Member.orders`와 `Delivery.order`는 여기서 생략했다. 한편 주문의 합계를 구하거나 모든 품목을 취소할 때는 `order.getLines()` 방향의 탐색이 꼭 필요하다. 이 관계는 양방향으로 둔다.

카테고리를 추가한다면 부모 카테고리는 같은 테이블의 `parent_id`로 연결할 수 있다. 상품과 카테고리 사이에 진열 순서가 생긴다면 `CategoryItem(category, item, displayOrder)`처럼 연결 엔티티에 담을 수 있다. 이번 예제의 테이블은 그림에 나온 다섯 개다.

### 회원 주소를 배송지에 복사하는 이유

서울에서 주문한 회원이 다음 주에 부산으로 이사를 간다. 상품을 어디로 보냈는지 확인할 때 현재 회원 주소를 읽으면 지난 배송지까지 부산으로 표시된다.

Jakarta Persistence 3.2는 `record`를 임베디드 타입으로 허용한다. 문자열 세 개를 가진 `Address`는 생성한 뒤 바꿀 수 없고, 값 비교도 가능하다. 우편번호는 앞자리 0을 유지하기 위해 문자열로 둔다.

```java
@Embeddable
public record Address(String city, String street, String zipcode) {
    public Address copy() {
        return new Address(city, street, zipcode);
    }
}
```

```java
@Entity
@Table(name = "members")
public class Member {
    @Id @GeneratedValue
    private Long id;
    @Column(nullable = false, unique = true, length = 40)
    private String name;
    @Embedded
    private Address address;

    protected Member() {}

    public Member(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    public void moveTo(Address address) { this.address = address; }
    public Long getId() { return id; }
    public String getName() { return name; }
    public Address getAddress() { return address; }
}
```

배송도 주소를 소유한다. 임베디드 객체는 각 소유자의 상태에 속하므로 같은 인스턴스를 두 엔티티에 넣지 않는다. `Delivery`의 생성자가 주소 값 세 개를 복사한다.

```java
public Delivery(Address address) {
    this.address = address.copy();
    this.status = DeliveryStatus.READY;
}
```

회원이 `moveTo(new Address(...))`를 호출해도 배송 행은 바뀌지 않는다. 두 테이블에 같은 이름의 주소 컬럼이 생기며, 별도의 `address` 테이블이나 주소 ID는 없다.

### 주문이 책임질 객체와 참조만 할 객체

`PurchaseOrder`의 필드부터 살펴보자. 엔티티에는 JPA가 호출할 `protected` 기본 생성자를 두고, 애플리케이션 코드에서는 뒤에서 만들 생성 메서드를 사용한다.

```java
@Id @GeneratedValue
private Long id;
@Version
private Long version;
@ManyToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "member_id")
private Member member;
@OneToOne(fetch = FetchType.LAZY, cascade = CascadeType.PERSIST, optional = false)
@JoinColumn(name = "delivery_id", unique = true)
private Delivery delivery;
@OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST)
@OrderBy("id asc")
private List<OrderItem> lines = new ArrayList<>();
@Enumerated(EnumType.STRING)
private OrderStatus status;
private LocalDateTime orderedAt;

protected PurchaseOrder() {}
```

주문을 저장할 때 새로 만든 배송과 주문 상품에는 `PERSIST`를 전파한다. 이미 등록된 회원과 책에는 전파하지 않는다. 주문을 취소해도 거래 내역을 보관해야 하므로 `remove()`를 호출하거나 목록을 비우지 않는다.

`mappedBy`는 외래 키를 누가 쓰는지 나타낸다. `cascade`는 어떤 영속성 작업을 전파할지 정한다. 두 설정은 서로 독립적이다. `lines`에 담아 저장을 전파해도 `OrderItem.order`에 주문을 넣지 않으면 올바른 `order_id`를 쓸 수 없다.

## 회원 가입에서 트랜잭션 경계 찾기

### 브라우저 요청이 SQL로 이어지는 순서

{{< mermaid >}}
flowchart TD
    A["POST /members/new"] --> B["ShopController<br/>폼 바인딩과 검증"]
    B -->|입력 오류| F["회원 등록 화면"]
    B -->|통과| C["MemberService.join<br/>쓰기 트랜잭션"]
    C --> D["MemberRepository<br/>중복 조회와 persist"]
    D --> E[("H2")]
    C -->|커밋 성공| G["redirect:/members"]
    G --> H["GET /members<br/>새 트랜잭션에서 목록 조회"]
{{< /mermaid >}}

폼에 입력한 내용이 유효하면 컨트롤러가 서비스에 가입을 요청한다. 중복 확인과 저장은 한 서비스 호출 안에 들어간다. 회원 목록은 저장에 성공한 다음 브라우저가 보낸 별도 요청에서 읽는다.

### 리포지토리가 맡는 일

`spring-boot-starter-data-jpa`를 추가하면 Spring Data JPA도 들어온다. 여기서는 Part 1의 `persist()`와 JPQL이 어디서 실행되는지 보려고 `@Repository` 클래스를 직접 작성했다. `existsByName`도 직접 구현한 메서드다.

```java
@Repository
public class MemberRepository {
    @PersistenceContext
    private EntityManager em;

    public boolean existsByName(String name) {
        return !em.createQuery("select m.id from Member m where m.name = :name", Long.class)
                .setParameter("name", name).setMaxResults(1).getResultList().isEmpty();
    }

    public void save(Member member) { em.persist(member); }

    public Member find(Long id) {
        Member member = em.find(Member.class, id);
        if (member == null) throw new ShopException("회원을 찾을 수 없습니다.");
        return member;
    }

    public List<Member> findAll() {
        return em.createQuery("select m from Member m order by m.id", Member.class)
                .getResultList();
    }
}
```

이름이 존재하는지만 알고 싶을 때 회원 전체를 불러오거나 모든 행을 세지 않아도 된다. ID 한 개를 읽으면 충분하다. 반면 주문에서는 배송지를 복사해야 하므로 `find()`로 회원의 실제 정보를 조회한다.

### 서비스가 맡는 일

```java
@Service
@Transactional(readOnly = true)
public class MemberService {
    private final MemberRepository members;

    public MemberService(MemberRepository members) { this.members = members; }

    @Transactional
    public Long join(String name, String city, String street, String zipcode) {
        String key = name.strip();
        if (key.isEmpty()) throw new ShopException("이름을 입력하세요.");
        if (members.existsByName(key)) throw new ShopException("이미 등록된 이름입니다.");
        Member member = new Member(key, new Address(city, street, zipcode));
        members.save(member);
        return member.getId();
    }

    public List<MemberRow> list() {
        return members.findAll().stream().map(MemberRow::from).toList();
    }
}
```

`@Transactional`은 `org.springframework.transaction.annotation.Transactional`을 사용한다. 클래스에는 조회용 기본값을 두고 DB를 바꾸는 `join()`에서 메서드 수준의 설정으로 덮어썼다. `readOnly = true`는 읽기 작업을 알리는 힌트다. 접근 권한 검사나 쓰기 차단을 보장하는 장치로 사용할 수 없다.

기본 프록시 방식에서 컨트롤러가 주입받은 `MemberService`를 호출하면 스프링이 트랜잭션을 시작하거나 기존 트랜잭션에 참여시킨다. 같은 객체 내부에서 `this.join(...)`을 호출하면 그 호출은 프록시를 거치지 않는다. 호출한 쪽에 이미 읽기 전용 트랜잭션이 있다면 메서드에 붙인 쓰기 설정이 새로 적용될 거라고 기대하면 안 된다.

`persist()` 직후 ID를 얻어도 커밋이 끝났다는 뜻은 아니다. 이 예제처럼 호출자가 트랜잭션을 열지 않았다면 서비스 메서드가 결과를 만든 다음 프록시가 커밋을 마쳐야 컨트롤러가 ID를 받는다. 제약 조건 위반이 그때 드러날 수도 있다.

### 같은 이름으로 두 요청이 들어온다면

실습에서는 이름 양끝의 공백을 제거한 뒤 중복을 금지한다. 실제 서비스에서는 동명이인이 있을 수 있으니 로그인 ID처럼 고유해야 하는 값에 적용할 규칙이다.

| 시점 | 요청 A | 요청 B |
| --- | --- | --- |
| 1 | 박여름 없음 | 박여름 없음 |
| 2 | 박여름 저장 후 커밋 | 저장 시도 |
| 3 | 회원 목록으로 이동 | 유일 제약 위반으로 롤백 |

먼저 실행하는 조회는 사용자에게 빠르게 이유를 알려 준다. 동시에 두 요청이 검사를 통과했을 때 마지막으로 중복을 막는 것은 `members.name`의 DB 유일 제약이다. 기존 테이블을 운영 중이라면 스키마 마이그레이션에도 그 제약을 반영해야 한다.

예제는 서비스 밖에서 `DataIntegrityViolationException`을 받아 다시 입력할 수 있게 한다. 모든 무결성 오류가 이름 중복을 뜻하는 것은 아니므로, 이때는 가입 정보 저장 실패로 안내한다.

{{< conclusion >}}
**검증할 시점이 다르다.** 폼은 입력 형식을 보고, 서비스는 가입 규칙을 적용하고, DB는 동시에 들어오는 요청까지 포함해 고유성을 지킨다.
{{< /conclusion >}}

## 상품 등록과 재고 관리

### 도서만 등록하는데 Item을 두는 이유

강의에서는 상품 공통 속성을 `Item`에, 저자와 ISBN을 `Book`에 둔다. 음반과 영화가 추가되더라도 재고를 차감하는 규칙은 같다. 이번에는 단일 테이블 상속을 선택해 한 번의 조회로 도서의 공통 속성과 전용 속성을 가져온다.

```java
@Entity
@Table(name = "items")
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "dtype")
public abstract class Item {
    @Id @GeneratedValue
    private Long id;
    @Version
    private Long version;
    @Column(nullable = false)
    private String name;
    private int price;
    @Column(name = "stock_quantity", nullable = false)
    private int stock;

    protected Item() {}

    protected Item(String name, int price, int stock) {
        if (stock < 0) throw new ShopException("초기 재고는 0 이상이어야 합니다.");
        changeDetails(name, price);
        this.stock = stock;
    }

    // changeDetails, removeStock, addStock과 조회 메서드는 생략했다.
}
```

```java
@Entity
@DiscriminatorValue("BOOK")
public class Book extends Item {
    private String author;
    private String isbn;

    protected Book() {}

    public Book(String name, int price, int stock, String author, String isbn) {
        super(name, price, stock);
        this.author = author;
        this.isbn = isbn;
    }

    public String getAuthor() { return author; }
    public String getIsbn() { return isbn; }
}
```

상품 등록은 `BookService`에서 새 도서를 만든 뒤 `BookRepository.save()`에 전달한다. 이 리포지토리의 `save()`는 `em.persist(book)`만 호출하며 등록에만 쓴다.

```java
@Transactional
public Long register(String name, int price, int stock, String author, String isbn) {
    Book book = new Book(name, price, stock, author, isbn);
    books.save(book);
    return book.getId();
}
```

이 예제의 실행 로그를 보면 `items`의 `dtype`에 `'BOOK'`이 들어간다. 다른 하위 타입을 추가하면 그 타입의 행에는 `author`와 `isbn`이 비어 있을 수 있다. 단일 테이블에 도서 전용 컬럼의 `NOT NULL`을 무조건 걸면 음반도 저자와 ISBN을 채워야 하는 문제가 생긴다.

### 재고가 음수로 내려가지 않으면 충분할까?

재고가 10권일 때 주문 수량이 -2라면 `10 - (-2)`는 12다. 남은 재고가 0 미만인지만 검사하면 오히려 재고가 늘어난다. 먼저 주문 수량의 부호를 확인하고, 현재 재고와 수량을 비교한 다음 빼야 한다.

```java
public void removeStock(int count) {
    if (count <= 0) throw new ShopException("수량은 1 이상이어야 합니다.");
    if (stock < count) throw new ShopException("재고가 부족합니다.");
    stock -= count;
}

public void addStock(int count) {
    if (count <= 0) throw new ShopException("수량은 1 이상이어야 합니다.");
    stock = Math.addExact(stock, count);
}
```

등록 시점에는 품절 도서를 허용해 재고 0을 받을 수 있다. 반면 주문과 복구는 수량이 양수여야 한다. 이 차이 때문에 수정 화면이 임의의 숫자로 재고를 덮어쓰게 두지 않았다. 재고를 바꿀 수 있는 작업은 주문과 취소다.

## 주문과 재고를 한 번에 처리하기

### 주문할 때 고정할 값

주문 요청은 회원 ID, 도서 ID, 수량만 받는다. 브라우저가 보낸 값으로 단가를 정하면 요청을 바꿔 가격을 조작할 수 있다. `OrderService`가 DB에서 회원과 도서를 조회하고 `PurchaseOrder.create()`에 전달한다.

```java
@Transactional
public Long order(Long memberId, Long itemId, int count) {
    Member member = members.find(memberId);
    Book book = books.find(itemId);
    PurchaseOrder order = PurchaseOrder.create(member, book, count);
    orders.save(order);
    return order.getId();
}
```

`PurchaseOrder`는 배송을 준비하고 첫 줄을 만든다. 이 예제에서는 주문 한 건에 적어도 한 품목이 있어야 한다.

```java
public static PurchaseOrder create(Member member, Item item, int count) {
    PurchaseOrder order = new PurchaseOrder();
    order.member = member;
    order.delivery = new Delivery(member.getAddress());
    order.status = OrderStatus.ORDER;
    order.orderedAt = LocalDateTime.now();
    order.addItem(item, count);
    return order;
}

void addItem(Item item, int count) {
    lines.add(new OrderItem(this, item, count));
}
```

`new OrderItem(this, item, count)`에 주문 자신을 넘긴 덕분에 생성자는 외래 키를 관리하는 `order` 필드를 채울 수 있다. 반환한 항목을 `lines`에도 추가하므로 같은 트랜잭션에서 합계를 구해도 결과가 맞는다.

```java
OrderItem(PurchaseOrder order, Item item, int count) {
    item.removeStock(count);
    this.order = order;
    this.item = item;
    this.itemName = item.getName();
    this.orderPrice = item.getPrice();
    this.count = count;
}

void restoreStock() { item.addStock(count); }
public long amount() { return (long) orderPrice * count; }
```

여기서 `item`과 `itemName`은 서로 다른 질문에 답한다.

- 취소할 때 **어느 상품에 재고를 돌려줄까?** `item` 참조로 현재 상품을 찾는다.
- 당시 **무슨 책을 얼마에 팔았을까?** `itemName`과 `orderPrice`를 읽는다.

가격은 원 단위 정수로 받았다. 두 `int`를 먼저 곱하면 큰 값에서 오버플로가 날 수 있어 곱하기 전에 `long`으로 변환한다. `PurchaseOrder.total()`은 `lines.stream().mapToLong(OrderItem::amount).sum()`으로 각 줄의 금액을 더한다.

### save를 한 번 호출했는데 테이블 네 개가 바뀐다

도서 두 권을 주문할 때 애플리케이션 로그에 찍힌 쓰기 SQL이다. 조회와 시퀀스 발급 부분을 빼고 줄바꿈을 정리했다.

```sql
insert into deliveries (city, street, zipcode, status, id)
values (?, ?, ?, ?, ?);

insert into orders (delivery_id, member_id, ordered_at, status, version, id)
values (?, ?, ?, ?, ?, ?);

insert into order_items (count, item_id, item_name, order_id, order_price, id)
values (?, ?, ?, ?, ?, ?);

update items
set name=?, price=?, stock_quantity=?, version=?, author=?, isbn=?
where id=? and version=?;
```

주문 리포지토리가 호출한 메서드는 `em.persist(order)` 한 번이다. 새 배송과 주문 상품은 영속성 전이로 등록된다. 도서는 같은 트랜잭션에서 조회한 영속 엔티티이므로 재고 변경을 감지해 `UPDATE`가 실행된다. 회원은 조회만 했으므로 수정할 내용이 없다.

재고만 바꿨는데 `SET`에 저자와 ISBN이 보인다. **변경 감지는 업데이트할 엔티티를 찾는 과정이다.** 기본 설정에서 Hibernate가 만드는 SQL에는 바뀌지 않은 컬럼도 포함될 수 있다. 이때 데이터가 유지되는 이유는 관리 중인 도서가 기존 저자와 ISBN을 알고 있기 때문이다. 뒤에서 수정 폼을 통째로 병합할 때와 비교해 보자.

### 재고가 부족할 때와 저장 후 실패할 때

재고가 10권인데 11권을 주문하면 `removeStock()`이 값을 바꾸기 전에 예외를 던진다. 재고가 그대로인 것만 보고 롤백이 잘됐다고 볼 수 있을까? 아직 데이터베이스에 변경을 보낸 적이 없으므로 이 테스트만으로는 판단할 수 없다.

이번에는 바깥에서 `TransactionTemplate`으로 트랜잭션을 열고, 주문을 저장한 뒤 의도적으로 실패시킨다. `PersistenceTest`에서 `tx`는 스프링이 주입한 `TransactionTemplate`이고 `em`은 `@PersistenceContext`로 받은 엔티티 매니저다. `book(...)`은 재고 10권짜리 책을 등록해 ID를 반환한다.

```java
@Test
void 플러시한_주문도_뒤에서_실패하면_재고와_함께_롤백된다() {
    Long memberId = members.join("서유리", "서울", "동백로", "01234");
    Long bookId = book("트랜잭션");
    assertThrows(ShopException.class, () -> tx.executeWithoutResult(status -> {
        Long id = orders.order(memberId, bookId, 2);
        em.flush();
        em.clear();
        assertNotNull(em.find(PurchaseOrder.class, id));
        assertEquals(8, em.find(Book.class, bookId).getStock());
        throw new ShopException("주문 후 실패");
    }));
    assertEquals(10, books.find(bookId).stock());
    assertTrue(orders.search("서유리", null).isEmpty());
}
```

1. `orders.order()`는 기본 전파 방식인 `REQUIRED`로 바깥 트랜잭션에 참여한다.
2. `flush()`로 SQL을 실행하고 `clear()`로 1차 캐시를 비운다. 같은 트랜잭션 안에서 다시 읽으면 새 주문과 재고 8권이 보인다.
3. `RuntimeException`을 상속한 `ShopException`이 밖으로 전파되면 `TransactionTemplate`이 롤백한다.
4. 트랜잭션 밖에서 서비스를 다시 호출하면 주문은 없고 재고는 10권이다.

{{< conclusion >}}
**`flush()`는 커밋과 구별해야 한다.** 같은 트랜잭션에서 DB를 다시 읽는 실험과 트랜잭션이 끝난 뒤 다른 요청으로 결과를 확인하는 실험을 나눠 보자.
{{< /conclusion >}}

### 취소 버튼을 두 번 누르면

`OrderService.cancel()`은 쓰기 트랜잭션에서 주문을 찾고 `cancel()`을 호출한다.

```java
@Transactional
public void cancel(Long id) {
    orders.find(id).cancel();
}
```

강의 예제의 배송 완료 검사에 한 가지 조건을 더했다. 취소한 주문을 다시 처리하면 두 권이 한 번 더 복구돼 12권이 되므로, 상태를 먼저 확인한다.

```java
public void cancel() {
    if (status == OrderStatus.CANCEL) throw new ShopException("이미 취소한 주문입니다.");
    if (delivery.getStatus() == DeliveryStatus.COMP) {
        throw new ShopException("배송이 완료된 주문입니다.");
    }
    status = OrderStatus.CANCEL;
    lines.forEach(OrderItem::restoreStock);
}
```

| 요청 직전의 상태 | 요청 | 결과 |
| --- | --- | --- |
| 주문 전, 재고 10 | 2권 주문 | `ORDER`, 재고 8 |
| `ORDER`, 배송 준비 | 취소 | `CANCEL`, 재고 10 |
| `CANCEL` | 재취소 | 예외, 재고 10 유지 |
| 별도 주문의 `ORDER`, 배송 완료 | 취소 | 예외, 그 주문의 차감 상태 유지 |

버튼을 숨기면 사용자가 실수로 다시 누를 가능성은 줄어든다. 이미 열려 있는 다른 탭이나 재전송된 요청도 있으므로 취소 가능 여부는 주문 자체가 판단한다. 상태를 변경한 뒤 품목 하나라도 복구에 실패하면 같은 트랜잭션에서 전체 변경을 되돌린다.

### 마지막 한 권을 두 사람이 동시에 주문한다면

중복 취소를 막는 조건문만으로 동시 요청을 처리할 수는 없다. 두 트랜잭션이 모두 재고 1권을 먼저 읽으면 양쪽 모두 수량 검사를 통과한다. 그래서 상품과 주문에 `@Version Long version`을 뒀다.

{{< mermaid >}}
sequenceDiagram
    participant A as 주문 A
    participant DB as 상품 테이블
    participant B as 주문 B
    A->>DB: 재고 조회
    DB-->>A: 재고 1, 버전 3
    B->>DB: 재고 조회
    DB-->>B: 재고 1, 버전 3
    A->>DB: 버전 3이면 재고 0, 버전 4로 변경
    DB-->>A: 1행 수정 후 커밋
    B->>DB: 버전 3이면 재고 0, 버전 4로 변경
    DB-->>B: 0행 수정
    Note over B: 버전 충돌로 주문 B 롤백
{{< /mermaid >}}

앞에서 본 `where id=? and version=?`가 이 검사다. 예제는 충돌한 요청에 최신 재고와 가격을 다시 확인하도록 안내한다. 충돌을 잡은 뒤 이미 실패한 트랜잭션 안에서 계속 저장을 시도하지 않는다.

이 장치에도 범위가 있다. 재고가 충분할 때 같은 주문 요청을 순차적으로 두 번 보내면 둘 다 유효한 주문이 된다. 한 번의 결제 의도를 한 주문으로 제한해야 한다면 요청별 고유 키와 DB 제약을 별도로 설계해야 한다. 실제 배송 처리까지 추가한다면 배송 완료와 취소도 동일한 주문 버전을 확인하도록 묶어야 한다. 현재 예제에서 배송 완료는 테스트가 설정한 상태다.

## 상품 수정에서 변경 감지와 병합 비교하기

### 수정 폼을 열었을 때와 저장할 때는 요청이 다르다

첫 요청인 `GET /items/1/edit`에서 서비스를 호출해 `BookRow`를 얻는다. 화면에는 변경할 제목·가격과 조회 당시 버전만 담는다. 사용자가 저장을 누르는 `POST /items/1/edit`는 새로운 요청이다. 폼을 열어 둔 몇 분 동안 DB 트랜잭션을 유지하지 않는다.

```java
public record EditForm(
        @NotBlank(message = "책 제목을 입력하세요.") @Size(max = 255, message = "255자까지 입력하세요.") String name,
        @NotNull(message = "가격을 입력하세요.") @Positive(message = "가격은 양수여야 합니다.") Integer price,
        @NotNull(message = "수정 화면을 다시 여세요.") Long version
) {}
```

수정 대상을 찾는 키는 URL의 `{id}`다. 폼은 새 제목과 가격, 사용자가 확인했던 버전을 담는다. 등록 화면의 `BookForm`과 달리 `stock`, `author`, `isbn`을 받지 않는다.

```java
@PostMapping("/items/{id}/edit")
public String edit(@PathVariable Long id, @Valid @ModelAttribute("form") EditForm form,
                   BindingResult errors, Model model) {
    model.addAttribute("id", id);
    if (errors.hasErrors()) return "edit-form";
    try {
        books.edit(id, form.name(), form.price(), form.version());
        return "redirect:/items";
    } catch (ShopException e) {
        errors.reject("invalid", e.getMessage());
    } catch (OptimisticLockingFailureException e) {
        errors.reject("conflict", "수정 중 재고나 가격이 바뀌었습니다. 목록에서 다시 열어 주세요.");
    }
    return "edit-form";
}
```

### 트랜잭션 안에서 다시 조회해 바꾸기

```java
@Transactional
public void edit(Long id, String name, int price, Long version) {
    Book book = books.find(id);
    if (!Objects.equals(book.getVersion(), version)) {
        throw new ShopException("상품이 변경됐습니다. 목록에서 다시 열어 주세요.");
    }
    book.changeDetails(name, price);
}
```

`books.find(id)`에서 반환한 엔티티는 현재 영속성 컨텍스트의 관리 대상이다. `changeDetails()`는 제목과 가격만 변경한다. 서비스에서 `save()`나 `merge()`를 추가로 호출하지 않아도 정상 커밋 때 변경 내용이 반영된다.

```java
public void changeDetails(String name, int price) {
    if (name == null || name.isBlank() || price <= 0) {
        throw new ShopException("상품명과 양수 가격을 입력하세요.");
    }
    this.name = name.strip();
    this.price = price;
}
```

폼에 넣은 버전과 `@Version`은 검사하는 구간이 다르다.

| 언제 다른 요청이 끼어들었나 | 어떻게 발견할까? |
| --- | --- |
| GET으로 열어 둔 뒤 POST가 시작되기 전 | 폼의 버전과 다시 조회한 `book.getVersion()`을 비교한다. |
| POST에서 조회한 뒤 플러시하기 전 | Hibernate가 `UPDATE` 조건에 조회한 버전을 넣는다. |

첫 검사가 없으면 POST에서 이미 최신 버전을 읽었으므로, 과거 화면에서 보낸 가격을 그대로 저장할 수 있다. 반대로 자바에서 한 번 비교해도 그 직후에 다른 요청이 커밋할 수 있다. 그래서 두 시점 모두 확인한다. 숨은 필드에 적힌 ID나 버전은 수정 권한을 증명하지 않는다.

### merge가 빠진 필드를 알아서 채워 주지 않는 이유

Part 1에서 다룬 준영속 상태를 떠올려 보자. 실제로 영속성 컨텍스트에서 조회했다가 분리된 도서라면 다음과 같은 코드가 가능하다. 두 번째 트랜잭션에서 사용하는 `detached`는 첫 번째 트랜잭션이 끝나면서 분리된 객체다.

```java
Book detached = tx.execute(status -> em.find(Book.class, id));
detached.changeDetails("작은 서점 개정판", 15_000);

tx.executeWithoutResult(status -> {
    Book managed = em.merge(detached);
    assertNotSame(detached, managed);
    assertFalse(em.contains(detached));
    assertTrue(em.contains(managed));
});
```

`merge()`는 전달한 객체의 상태를 관리 대상에 복사하고 그 **관리 객체를 반환**한다. 전달한 객체는 계속 분리된 상태다.

웹 폼에서 `new Book()`을 만들고 ID를 넣은 상황은 조금 다르다. 이 객체가 실제로 영속 상태였던 적은 없다. ID만 보고 언제나 준영속이라거나 항상 `UPDATE`가 된다고 단정할 수 없다. 다음 차이를 구분하자.

- **기존 도서의 상태를 병합할 때** 복사 대상인 일반 속성에 `null`이나 기본값 0이 들어 있으면 기존 값이 덮일 수 있다. JPA가 아직 읽지 않은 것으로 관리하는 `LAZY` 속성은 병합에서 제외한다. 폼에서 빠진 필드를 아직 읽지 않은 속성으로 자동 해석해 주지는 않는다.
- **Spring Data JPA의 `save()`를 쓸 때** 기본 신규 판정은 먼저 비원시 타입 `@Version`을 살핀다. 이 예제처럼 `Long version`이 있으면 `null`인지를 먼저 본다. 그런 버전 필드가 없으면 ID를 확인한다. 직접 작성한 `if (id == null)` 분기와 결과가 달라질 수 있다.
- **분리된 도서가 그 사이 삭제됐을 때** [Hibernate 6.6부터 적용되는 병합 규칙](https://docs.hibernate.org/orm/6.6/migration-guide/)이 중요하다. 생성 ID나 비원시 타입 버전으로 준영속임을 확실히 판단할 수 있는데 행이 없으면 `OptimisticLockException`이 발생한다. 예제의 Hibernate 7.4에서도 같은 결과를 확인했다.

삭제된 행을 다시 만드는지 궁금하다면 `PersistenceTest`의 다음 테스트를 실행해 보자.

```java
@Test
void 삭제된_행을_병합해도_되살아나지_않는다() {
    Long id = book("품절");
    Book detached = tx.execute(status -> em.find(Book.class, id));
    tx.executeWithoutResult(status -> em.remove(em.find(Book.class, id)));
    assertThrows(OptimisticLockException.class, () -> tx.executeWithoutResult(status -> {
        em.merge(detached);
        em.flush();
    }));
    assertThrows(ShopException.class, () -> books.find(id));
}
```

{{< conclusion >}}
사용자가 바꿀 수 있는 속성은 수정 폼과 도메인 메서드에서 드러나야 한다. 이 서점에서는 **제목과 가격은 수정 화면에서, 재고는 주문과 취소에서** 변경한다.
{{< /conclusion >}}

## 주문 검색에서 지연 로딩과 N+1 피하기

### 이름과 상태가 선택 조건일 때

주문 목록은 이름과 상태 중 어느 쪽도 필수가 아니다. 이름 칸에 `여름`을 입력하면 `박여름`이 검색되어야 한다. 강의의 문자열 JPQL은 `like :name`에 입력값을 그대로 넘기고 Criteria 예제는 앞뒤에 `%`를 붙인다. 같은 값을 넣어도 결과가 달라지는 지점이다.

이번 검색은 입력한 문자를 그대로 포함하는 회원을 찾기로 했다. `locate(:name, m.name)`은 문자열을 발견한 첫 위치를 1부터 세고, 없으면 0을 반환한다. `100%`로 검색하면 `100%진심`은 포함하고 `100점진심`은 제외한다.

```java
public List<PurchaseOrder> search(String name, OrderStatus status) {
    boolean byName = name != null && !name.isBlank();
    String jpql = "select o.id from PurchaseOrder o join o.member m where 1 = 1";
    if (byName) jpql += " and locate(:name, m.name) > 0";
    if (status != null) jpql += " and o.status = :status";
    jpql += " order by o.orderedAt desc, o.id desc";

    var query = em.createQuery(jpql, Long.class);
    if (byName) query.setParameter("name", name.strip());
    if (status != null) query.setParameter("status", status);
    List<Long> ids = query.setMaxResults(50).getResultList();
    if (ids.isEmpty()) return List.of();

    return em.createQuery("""
            select o from PurchaseOrder o
            join fetch o.member
            join fetch o.delivery
            join fetch o.lines
            where o.id in :ids
            order by o.orderedAt desc, o.id desc
            """, PurchaseOrder.class)
            .setParameter("ids", ids)
            .getResultList();
}
```

`where 1 = 1`부터 시작해 조건이 있을 때만 `and`를 붙였다. 덧붙이는 문자열은 개발자가 정한 JPQL 조각뿐이다. 사용자가 쓴 값은 `setParameter()`로 바인딩한다. `:name`의 콜론은 쿼리 안에서만 사용한다.

| 입력 | 적용할 조건 |
| --- | --- |
| 이름 공백, 상태 전체 | 최신 주문 50건 |
| 여름, 상태 전체 | 회원 이름에 여름 포함 |
| 이름 공백, 취소 | `o.status = CANCEL` |
| 여름, 주문 | 이름에 여름을 포함하고 `ORDER`인 주문 |

조건이 늘면 Criteria API에서 `List<Predicate>`에 조건을 모아 한 번에 `where`에 전달할 수도 있다. 이때도 같은 검색 결과를 내려면 이름 비교 규칙을 맞춘다.

```java
CriteriaBuilder cb = em.getCriteriaBuilder();
CriteriaQuery<Long> cq = cb.createQuery(Long.class);
Root<PurchaseOrder> o = cq.from(PurchaseOrder.class);
Join<PurchaseOrder, Member> m = o.join("member");
List<Predicate> filters = new ArrayList<>();

if (name != null && !name.isBlank()) {
    filters.add(cb.gt(cb.locate(m.<String>get("name"), name.strip()), 0));
}
if (status != null) {
    filters.add(cb.equal(o.get("status"), status));
}
cq.select(o.get("id"))
  .where(filters.toArray(Predicate[]::new))
  .orderBy(cb.desc(o.get("orderedAt")), cb.desc(o.get("id")));

List<Long> ids = em.createQuery(cq).setMaxResults(50).getResultList();
```

이 코드는 첫 번째 ID 조회를 바꾸는 대안이다. 첨부한 프로젝트는 위의 JPQL을 사용한다. `CriteriaBuilder.locate`는 대상 문자열을 먼저 받고 JPQL의 `locate`는 찾을 문자열을 먼저 쓴다는 차이도 눈여겨보자.

### 목록을 두 번에 나눠 읽는 이유

주문 1번에는 책 두 종류가 있고 2번에는 책 한 종류가 있다. 한 번에 조인하면 DB 결과는 세 행이다. 그 세 행의 맨 앞 두 행을 가져온다고 해서 서로 다른 두 주문을 읽었다는 보장은 없다.

| 주문 ID | 도서 | 수량 |
| --- | --- | --- |
| 1 | 첫 권 | 2 |
| 1 | 둘째 권 | 3 |
| 2 | 첫 권 | 1 |

Part 1에서는 Hibernate 7.4가 쿼리 형태에 따라 부모 엔티티의 개수 제한을 서브쿼리로 옮길 수 있음을 봤다. 정렬 조건과 DB 방언에 따라 SQL이 달라질 수 있다. 이번 실습은 **먼저 주문을 몇 건 읽을지 정하고 나서 해당 주문의 모든 줄을 읽는다.**

1. 이름과 상태로 주문 ID를 최대 50개 찾는다. 주문 시각이 같으면 큰 ID를 먼저 둔다.
2. ID가 없으면 빈 목록을 반환한다. 하나라도 있으면 `in :ids`로 범위를 제한하고 회원, 배송과 주문 상품을 페치 조인한다.
3. `IN`에는 순서 보장이 없으므로 두 번째 조회도 같은 규칙으로 정렬한다. Hibernate가 컬렉션 페치 조인에서 생기는 루트 엔티티 중복을 제거해 준다.

주문 하나의 줄이 50개여도 주문은 한 건이다. 두 번째 쿼리는 해당 주문의 모든 줄을 읽는다. 이 화면은 최근 50건까지 보여 주며, 다음 페이지가 필요하면 첫 번째 쿼리에만 페이지 조건을 추가한다. 두 쿼리 사이의 변경을 동일한 시점으로 읽어야 하는 요구사항이 있다면 DB 격리 수준도 따져야 한다.

### Thymeleaf에 넘기기 전에 DTO로 변환하기

일반 `join o.member m`만으로 회원을 읽어 두었다고 가정하면 안 된다. 조건에 회원 이름을 쓸 수 있다는 것과 `o.getMember().getName()`을 추가 조회 없이 실행할 수 있다는 것은 별개다. 주문별로 회원과 주문 상품을 뒤늦게 읽으면 N+1이 생길 수 있다.

`OrderService.search()`는 읽기 전용 트랜잭션 안에서 결과를 `OrderRow`로 바꾼다.

```java
public List<OrderRow> search(String name, OrderStatus status) {
    return orders.search(name, status).stream().map(OrderRow::from).toList();
}
```

```java
public record OrderRow(Long id, String memberName, String status, LocalDateTime orderedAt,
                       String city, long total, List<LineRow> lines) {
    static OrderRow from(PurchaseOrder order) {
        var lines = order.getLines().stream()
                .map(it -> new LineRow(it.getItemName(), it.getOrderPrice(), it.getCount()))
                .toList();
        return new OrderRow(order.getId(), order.getMember().getName(),
                order.getStatus().name(), order.getOrderedAt(),
                order.getDelivery().getAddress().city(), order.total(), lines);
    }
}
```

`LineRow`에는 책 제목과 주문 단가, 수량만 있다. 이 데이터는 전부 `OrderItem`에 저장돼 있다. 목록에 현재 상품 가격이 필요 없으므로 `line.getItem()`을 따라갈 이유도 없다. 이렇게 만들면 뷰에서 엔티티 프록시를 초기화할 일이 없다.

`PersistenceTest`에서는 한 회원이 주문 두 건에 각각 두 품목과 한 품목을 담게 했다. 검색 직전 Hibernate 통계를 초기화하고 DTO 변환이 끝난 직후 `getPrepareStatementCount()`로 확인했다.

| 검색 결과 | 준비한 SQL 문 수 | 검증한 내용 |
| --- | --- | --- |
| 주문 2건, 총 3줄 | 2 | 여러 품목이 든 주문의 두 줄과 합계 60,000원이 유지된다. |
| 주문 0건 | 1 | 빈 목록을 반환하고 두 번째 조회를 건너뛴다. |

측정 범위는 `OrderService.search()` 한 번이다. 주문 폼의 선택지를 채우는 조회나 취소할 때 재고 복구를 위해 상품을 읽는 조회까지 포함한 숫자는 아니다.

## Spring MVC와 Thymeleaf로 화면 연결하기

### 경로와 템플릿 정하기

컨트롤러는 `@Controller`를 붙이고 뷰 이름을 반환한다. 예제의 `return "home"`은 `src/main/resources/templates/home.html`로 연결된다. CSS는 `src/main/resources/static/shop.css`에 두고 `/shop.css`로 요청한다.

| 경로 | GET | POST |
| --- | --- | --- |
| `/` | 홈 | — |
| `/members/new` | 회원 등록 폼 | 가입 후 `/members`로 이동 |
| `/members` | 회원 목록 | — |
| `/items/new` | 도서 등록 폼 | 등록 후 `/items`로 이동 |
| `/items` | 상품 목록 | — |
| `/items/{id}/edit` | 제목·가격·버전 조회 | 변경 후 `/items`로 이동 |
| `/order` | 회원과 도서 선택 | 주문 후 `/orders`로 이동 |
| `/orders` | 이름·상태 검색 | — |
| `/orders/{id}/cancel` | — | 취소 후 `/orders`로 이동 |

`fragments.html`에 제목과 스타일시트를 정의한 `head(title)`, 공통 메뉴를 담은 `nav`를 두었다. 각 뷰는 Thymeleaf 3.1의 `~{...}` 표현식으로 이 조각을 불러온다.

```html
<head th:replace="~{fragments :: head('회원 등록')}"></head>
<body>
    <header th:replace="~{fragments :: nav}"></header>
    <main><!-- 페이지별 내용 --></main>
</body>
```

### 회원 가입에 실패하면 입력값 남기기

회원 엔티티를 바로 바인딩하면 요청에서 어떤 필드를 바꿀 수 있는지 파악하기 어렵다. `MemberForm`은 이름과 주소만 받는다. 이름은 공백을 허용하지 않고 최대 40자, 주소의 세 항목은 각 80자까지 허용한다.

```java
@GetMapping("/members/new")
public String memberForm(Model model) {
    model.addAttribute("form", new MemberForm("", "", "", ""));
    return "member-form";
}

@PostMapping("/members/new")
public String join(@Valid @ModelAttribute("form") MemberForm form, BindingResult errors) {
    if (errors.hasErrors()) return "member-form";
    try {
        members.join(form.name(), form.city(), form.street(), form.zipcode());
        return "redirect:/members";
    } catch (ShopException e) {
        errors.rejectValue("name", "duplicate", e.getMessage());
    } catch (DataIntegrityViolationException e) {
        errors.reject("conflict", "회원 정보를 저장하지 못했습니다. 이름을 다시 확인하세요.");
    }
    return "member-form";
}
```

`@Valid`는 `jakarta.validation.Valid`다. 검증할 폼 바로 뒤에 `BindingResult`를 두어 해당 객체의 바인딩과 검증 오류를 처리한다. 실패하면 같은 뷰 이름을 바로 반환한다. 새 폼으로 바꾸거나 리다이렉트하면 입력하던 내용과 오류를 잃기 쉽다.

회원 등록 화면에서 이름 필드 부분만 떼어 보자. 실제 템플릿은 같은 방식으로 도시, 주소, 우편번호도 받는다.

```html
<form method="post" th:action="@{/members/new}" th:object="${form}">
    <p role="alert" th:errors="*{global}"></p>
    <label for="name">이름</label>
    <input th:field="*{name}" type="text" maxlength="40" required>
    <small th:errors="*{name}"></small>
    <!-- 주소 입력 필드 세 개 -->
    <button type="submit">등록</button>
</form>
```

`th:object`는 모델에서 `form`을 선택한다. `th:field`는 해당 속성에 맞는 `id`, `name`, `value`를 만들고, `th:errors`는 오류 메시지를 표시한다. 등록에 성공했을 때만 `redirect:/members`를 반환한다. 브라우저가 새로 고침해도 마지막 요청은 목록을 읽는 GET이다. 이 패턴을 PRG(Post/Redirect/Get)라고 한다.

### 주문 수량 오류와 재고 부족을 구별하기

재고가 10권일 때 `0`과 `11`은 모두 주문할 수 없지만 걸러지는 위치가 다르다.

```java
public record OrderForm(
        @NotNull(message = "회원을 선택하세요.") Long memberId,
        @NotNull(message = "도서를 선택하세요.") Long itemId,
        @NotNull(message = "수량을 입력하세요.")
        @Positive(message = "수량은 1 이상이어야 합니다.") Integer count
) {}
```

- 빈 수량과 `0`은 `@NotNull`, `@Positive`로 검증한다. 빈 값과 0을 구분하려고 `Integer`를 사용했다.
- `11`은 양수라서 폼 검증을 통과한다. 주문을 처리하는 시점의 재고를 확인한 `Item.removeStock()`이 예외를 던진다.

```java
private String choices(Model model) {
    model.addAttribute("members", members.list());
    model.addAttribute("items", books.list());
    return "order-form";
}

@GetMapping("/order")
public String orderForm(Model model) {
    model.addAttribute("form", new OrderForm(null, null, 1));
    return choices(model);
}

@PostMapping("/order")
public String order(@Valid @ModelAttribute("form") OrderForm form,
                    BindingResult errors, Model model) {
    if (errors.hasErrors()) return choices(model);
    try {
        orders.order(form.memberId(), form.itemId(), form.count());
        return "redirect:/orders";
    } catch (ShopException e) {
        errors.reject("invalid", e.getMessage());
    } catch (OptimisticLockingFailureException e) {
        errors.reject("conflict", "재고나 가격이 바뀌었습니다. 다시 확인하세요.");
    }
    return choices(model);
}
```

`choices(model)`이 왜 POST에도 필요할까? GET에서 모델에 담았던 회원 목록과 도서 목록은 POST의 모델로 자동 복사되지 않는다. 에러 메시지를 보여 줄 때 선택지를 다시 읽지 않으면 사용자가 주문을 수정하려 해도 빈 드롭다운만 남는다. 입력값은 같은 `form`에 남겨 두고 선택지만 다시 채운다.

### 주문 목록의 모든 줄 표시하기

컨트롤러는 이름과 상태를 받아 조회 결과와 검색 조건을 모델에 넣는다. 상태를 선택하지 않으면 `null`이어서 상태 조건 없이 검색한다.

```java
@GetMapping("/orders")
public String orderList(@RequestParam(defaultValue = "") String name,
                        @RequestParam(required = false) OrderStatus status, Model model) {
    model.addAttribute("name", name);
    model.addAttribute("status", status == null ? "" : status.name());
    model.addAttribute("orders", orders.search(name, status));
    return "orders";
}
```

`orders.html`의 핵심은 반복문 두 개다. 첫 번째는 주문을, 두 번째는 한 주문의 모든 줄을 순회한다. `lines[0]`을 쓰면 한 종류만 주문하는 화면에서는 문제를 발견하기 어렵다.

```html
<article th:each="order : ${orders}">
    <h2 th:text="${order.memberName}"></h2>
    <ul>
        <li th:each="line : ${order.lines}">
            <span th:text="${line.itemName}"></span>
            <span th:text="|${line.orderPrice}원 × ${line.count}권|"></span>
        </li>
    </ul>
    <strong th:text="|주문 금액 ${order.total}원|"></strong>
    <form th:if="${order.status == 'ORDER'}" method="post"
          th:action="@{/orders/{id}/cancel(id=${order.id})}">
        <button type="submit">주문 취소</button>
    </form>
</article>
```

취소는 상태를 바꾸는 동작이므로 POST로만 받는다. 서비스가 취소를 거부하면 다음 요청에서 이유를 보여 주도록 `RedirectAttributes.addFlashAttribute()`에 메시지를 넣는다.

```java
@PostMapping("/orders/{id}/cancel")
public String cancel(@PathVariable Long id, RedirectAttributes flash) {
    try {
        orders.cancel(id);
    } catch (ShopException e) {
        flash.addFlashAttribute("message", e.getMessage());
    } catch (OptimisticLockingFailureException e) {
        flash.addFlashAttribute("message", "주문이나 상품이 변경됐습니다. 다시 확인하세요.");
    }
    return "redirect:/orders";
}
```

이 예제는 로그인 없는 단일 사용자 실습이다. 외부에 서비스를 제공하려면 요청자가 해당 주문을 취소할 권한이 있는지 서버에서 확인하고, 세션 인증을 쓴다면 CSRF 방어도 적용해야 한다.

## JUnit과 MockMvc로 동작 확인하기

### 테스트에서 트랜잭션을 어디에 둘까?

영속성 컨텍스트 안에서 엔티티를 직접 검사하고 싶을 때는 테스트 메서드에 `@Transactional`을 붙이기 편하다. 스프링이 관리하는 테스트 트랜잭션은 기본적으로 끝날 때 롤백된다. 중간에 `flush()`와 `clear()`를 해야 쓰기 SQL과 재조회를 확인할 수 있는 경우도 있다.

하지만 웹 요청이 서비스 종료 후에도 지연 로딩에 의존하는지 보려면 테스트 전체를 트랜잭션으로 감싸지 않는 편이 낫다. MockMvc가 같은 스레드의 테스트 트랜잭션에 참여하면 실제 요청에서 이미 닫혔을 영속성 컨텍스트가 테스트에서는 살아 있을 수 있다. 예제에서는 실제 서비스 호출마다 트랜잭션이 끝나도록 두고, 트랜잭션 범위 자체를 실험하는 경우에만 `TransactionTemplate`을 썼다.

```java
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.test.web.servlet.MockMvc;

@SpringBootTest
@AutoConfigureMockMvc
class ShopFlowTest {
    @Autowired MockMvc mvc;
    @Autowired MemberService members;
    @Autowired BookService books;
    @Autowired OrderService orders;

    // 테스트 메서드와 준비 코드
}
```

JUnit 4의 `@RunWith(SpringRunner.class)`와 `@Test(expected = ...)`를 가져오지 않는다. Jupiter에서는 `assertThrows(예외타입.class, 실행할_코드)`로 어떤 호출이 실패해야 하는지 좁혀 쓴다. `assertEquals`는 기대값, 실제값, 선택적인 실패 메시지 순서다. Boot 4의 `@AutoConfigureMockMvc` 패키지에도 `webmvc.test.autoconfigure`가 들어간다.

### 과거 주문이 바뀌지 않았다는 증거

`ShopFlowTest`의 `join()`은 회원을, `register()`는 12,000원짜리 도서 10권을 등록한다. 첫 질문을 자동화하면 다음과 같다.

```java
@Test
void 판매가를_바꿔도_기존_주문은_주문_당시의_단가로_계산한다() {
    Long memberId = join("박여름");
    Long bookId = register("작은 서점", "9780000000019");
    Long orderId = orders.order(memberId, bookId, 2);
    var before = books.find(bookId);
    assertEquals(8, before.stock());

    books.edit(bookId, "작은 서점 개정판", 15_000, before.version());

    var after = books.find(bookId);
    assertEquals("작은 서점 개정판", after.name());
    assertEquals(15_000, after.price());
    assertEquals(8, after.stock());
    assertEquals("9780000000019", after.isbn());
    var order = orders.search("박여름", OrderStatus.ORDER).getFirst();
    assertEquals(orderId, order.id());
    assertEquals(24_000L, order.total());
    assertEquals(1, order.lines().size());
    assertEquals("작은 서점", order.lines().getFirst().itemName());
    assertEquals(12_000, order.lines().getFirst().orderPrice());
    assertEquals(2, order.lines().getFirst().count());
}
```

가격을 수정한 다음 **상품을 다시 읽는 검증과 주문을 다시 읽는 검증**을 따로 했다. 상품만 확인하면 과거 주문의 가격이 바뀌는 결함을 놓친다. 합계만 확인해도 책 제목이나 단가가 바뀌었는지 알 수 없다.

### 폼 오류가 발생해도 다시 주문할 수 있을까?

검증할 내용이 HTTP 상태 코드에만 있지는 않다. 재고가 부족하면 같은 주문 폼을 다시 보여 주기 때문에 정상적인 응답 코드는 `200`이다. 모델에 오류가 있고 응답 HTML에 회원과 도서가 다시 보이는지까지 검사한다.

```java
@Test
void 재고_부족_화면은_오류와_선택지를_함께_보여준다() throws Exception {
    Long memberId = join("최해솔");
    Long bookId = register("파도 소리", "9780000000101");
    mvc.perform(post("/order").param("memberId", memberId.toString())
            .param("itemId", bookId.toString()).param("count", "11"))
        .andExpect(status().isOk()).andExpect(model().attributeHasErrors("form"))
        .andExpect(content().string(containsString("재고가 부족합니다.")))
        .andExpect(content().string(containsString("최해솔")))
        .andExpect(content().string(containsString("파도 소리")));
    assertTrue(orders.search("최해솔", null).isEmpty());
}
```

### 테스트 실행 결과

```bash
./gradlew test --tests 'blog.shop.ShopFlowTest'
./gradlew test --tests 'blog.shop.PersistenceTest'
./gradlew clean test
```

첨부한 ZIP을 새 디렉터리에 풀고 Java 25, H2에서 실행한 결과다. 전체 실행 리포트는 `build/reports/tests/test/index.html`에서 확인할 수 있다.

| 테스트 클래스 | 통과 | 확인한 주요 동작 |
| --- | --- | --- |
| `ShopFlowTest` | 10개 | 중복 가입, 주문 금액 유지, 재취소, 수량 오류, 오래된 수정 폼, 부분 검색, MVC 요청과 응답 |
| `PersistenceTest` | 5개 | 플러시 후 롤백, 배송지와 배송 완료, 여러 품목 조회 수, 버전 충돌, 삭제 후 병합 |

버전 충돌 테스트는 바깥 트랜잭션이 도서를 읽어 둔 사이에 `REQUIRES_NEW`로 별도 트랜잭션을 열어 먼저 재고를 변경하고 커밋한다. 그 뒤 바깥 트랜잭션에서 예전 버전으로 수정해 예외를 확인한다. 실행 순서를 고정한 실험이며 실제 운영 DB에서 여러 사용자의 요청을 동시에 보내는 부하 테스트와는 범위가 다르다.

## 실습이 막힐 때 확인할 곳

| 증상 | 먼저 확인할 부분 |
| --- | --- |
| `PersistenceContext`를 찾지 못한다 | 회원 리포지토리에 `javax.persistence` import가 남아 있는지 확인한다. |
| 테스트가 한 건도 실행되지 않는다 | `org.junit.jupiter.api.Test`와 `useJUnitPlatform()`, 런처 의존성을 확인한다. |
| 홈 화면 대신 `home`이라는 글자만 보인다 | 뷰 컨트롤러에 `@RestController`나 `@ResponseBody`를 붙였는지 확인한다. |
| `@NotBlank`가 동작하지 않는다 | Validation 스타터, `jakarta.validation.Valid`와 폼 인자 위치를 확인한다. |
| 주문 실패 뒤 선택지가 사라진다 | POST 오류 경로에서 회원과 도서 목록을 다시 담았는지 확인한다. |
| 주문 목록에서 `LazyInitializationException`이 난다 | 뷰에 엔티티가 넘어갔는지, DTO를 트랜잭션 안에서 만들었는지 확인한다. |
| 판매가만 고쳤는데 재고가 바뀐다 | 수정 폼이 재고까지 받고 있는지, 일부 필드만 채운 객체를 병합했는지 확인한다. |
| 취소 후 재고가 12권이 된다 | 이미 취소한 주문의 재고를 다시 복구했는지 확인한다. |

{{< conclusion >}}
《작은 서점》 두 권을 주문한 뒤 판매가를 바꿔도 어제의 주문은 24,000원이다. **주문 시점의 제목과 단가는 주문 상품에 남기고, 현재 재고는 상품에서 관리한다.** 두 값이 함께 바뀌어야 하는 주문과 취소는 하나의 트랜잭션에서 처리한다.
{{< /conclusion >}}

## 참고 자료

- 김영한, 《실전! 스프링 부트와 JPA 활용1 - 웹 애플리케이션 개발》 강의 자료 1~7장. 프로젝트 환경설정, 도메인 분석과 설계, 구현 준비, 회원·상품·주문 도메인, 웹 계층 개발
- [JPA 완전 정복 Part 1 · 영속성 컨텍스트부터 연관관계, 값 타입, JPQL까지](/posts/jpa-complete-guide-part-1/)
- [Spring Boot 4.1의 Gradle 의존성 관리](https://docs.spring.io/spring-boot/4.1/gradle-plugin/managing-dependencies.html)와 [스타터 목록](https://docs.spring.io/spring-boot/4.1/reference/using/build-systems.html)
- [Gradle과 Java 호환성 표](https://docs.gradle.org/current/userguide/compatibility.html)
- [Spring Boot의 SQL 데이터베이스와 Open EntityManager in View 설정](https://docs.spring.io/spring-boot/4.1/reference/data/sql.html)
- [Jakarta Persistence 3.2 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html)와 [CriteriaBuilder API](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/criteria/criteriabuilder)
- [Spring Framework의 선언적 트랜잭션](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)과 [테스트 트랜잭션](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html)
- [Hibernate 6.6의 병합 동작 변경](https://docs.hibernate.org/orm/6.6/migration-guide/)과 [Hibernate 7.4의 페치 조인](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/)
- [Spring Data JPA의 신규 엔티티 판정](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [Spring MVC의 폼 바인딩](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/modelattrib-method-args.html)과 [Thymeleaf의 스프링 폼 처리](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html)
- [Spring Boot 4.1의 애플리케이션 테스트](https://docs.spring.io/spring-boot/4.1/reference/testing/spring-boot-applications.html)
- [Spring Security의 메서드 권한 검사](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)와 [CSRF 방어](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
