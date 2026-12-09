---
title: "JPA 완전 정복 Part 1: 영속성 컨텍스트부터 연관관계, 값 타입, JPQL까지"
date: 2026-12-09
draft: false
description: "JPA와 ORM의 필요성부터 영속성 컨텍스트, 엔티티·연관관계·상속·값 타입 매핑, 프록시와 지연 로딩, N+1 해결, JPQL까지 최신 Jakarta Persistence 3.2와 Hibernate ORM 7.4 기준으로 정리합니다."
tags: ["JPA", "Jakarta Persistence", "Hibernate", "ORM", "Spring Data JPA", "JPQL", "Java"]
categories: ["Java"]
series: ["JPA 완전 정복"]
showTableOfContents: true
---

JPA를 처음 배우면 `@Entity`, `@Id`, `@ManyToOne` 같은 어노테이션부터 외우기 쉽다. 하지만 실무에서 생기는 문제는 대부분 어노테이션 자체보다 **영속성 컨텍스트가 언제 살아 있는지**, **외래 키를 어느 객체가 관리하는지**, **어떤 SQL이 몇 번 실행되는지**를 이해하지 못해서 발생한다.

이 글은 JPA의 문법을 나열하는 대신 다음 질문에 답하는 순서로 구성한다.

- 객체와 관계형 데이터베이스 사이에는 왜 ORM이 필요한가?
- `persist()`를 호출한 뒤 실제 `INSERT`는 언제 실행되는가?
- 양방향 연관관계에서 `mappedBy`는 왜 필요한가?
- `LAZY`인데도 쿼리가 많이 실행되는 N+1 문제는 왜 생기는가?
- 값 타입과 엔티티를 어떤 기준으로 구분해야 하는가?
- JPQL의 페치 조인, DTO 조회, 벌크 연산은 언제 사용해야 하는가?

예제는 **Java 21, Jakarta Persistence 3.2, Hibernate ORM 7.4**를 기준으로 작성했다. 2026년 12월 9일 현재 Hibernate ORM의 최신 안정 계열은 7.4이며, 예전 자료의 `javax.persistence` 패키지는 모두 `jakarta.persistence`로 바꾸었다. JPA라는 익숙한 이름은 계속 사용하지만, 표준의 현재 공식 명칭은 **Jakarta Persistence**다.

{{< conclusion >}}
**먼저 기억할 것:** JPA는 SQL을 없애는 마법이 아니라, 객체 상태와 관계형 데이터 사이의 변환·동기화를 관리하는 표준이다. 객체 모델과 SQL을 모두 이해해야 JPA가 만든 SQL을 예측하고 성능을 제어할 수 있다.
{{< /conclusion >}}

## JPA와 ORM이 필요한 이유

### SQL 중심 개발의 반복과 한계

JDBC만으로 회원을 저장하려면 객체의 값을 꺼내 `INSERT` 파라미터에 넣고, 조회할 때는 `ResultSet`을 다시 객체로 옮겨야 한다. 필드 하나를 추가해도 등록·조회·수정 SQL과 매핑 코드를 함께 바꿔야 한다.

```java
public class Member {
    private Long id;
    private String name;
    private String phoneNumber; // 필드를 추가하면 여러 SQL과 매핑 코드가 함께 바뀐다.
}
```

```sql
INSERT INTO member (id, name, phone_number) VALUES (?, ?, ?);
SELECT id, name, phone_number FROM member WHERE id = ?;
UPDATE member SET name = ?, phone_number = ? WHERE id = ?;
```

단순 반복보다 더 어려운 문제는 **객체 모델과 관계형 모델의 패러다임이 다르다**는 점이다.

| 객체 모델 | 관계형 데이터베이스 | 생기는 문제 |
| --- | --- | --- |
| 참조로 다른 객체를 탐색 | 외래 키와 조인으로 테이블 연결 | 참조와 FK를 서로 변환해야 한다. |
| 상속과 다형성 | 슈퍼타입·서브타입 테이블 | 저장·조회 시 여러 테이블과 조인이 필요하다. |
| 객체 동일성 `a == b` | 기본 키 값으로 행 식별 | 같은 행을 여러 객체로 만들 수 있다. |
| 컬렉션과 객체 그래프 | 조회할 범위를 SQL로 미리 결정 | 필요한 연관 객체를 언제 읽을지 결정해야 한다. |
| 다양한 값 객체 | 제한된 SQL 컬럼 타입 | 값의 분해·조합 규칙이 필요하다. |

객체를 테이블에 맞추어 `teamId`만 들고 있게 만들면 SQL은 편해지지만 `member.getTeam()`처럼 객체 그래프를 탐색할 수 없다. 반대로 객체답게 `Team team`을 참조하면 이 참조를 `team_id` 외래 키로 바꾸는 매핑 계층이 필요하다.

### ORM과 JPA의 역할

ORM(Object-Relational Mapping)은 객체와 테이블을 각각의 방식으로 설계하고 그 사이의 변환을 담당한다. JPA는 자바 ORM의 **표준 API와 동작 규칙**이고, Hibernate ORM은 그 표준을 구현하는 대표적인 구현체다.

{{< mermaid >}}
flowchart LR
    APP["Java 애플리케이션<br/>엔티티와 도메인 로직"]
    EM["EntityManager<br/>Jakarta Persistence API"]
    PC["영속성 컨텍스트<br/>1차 캐시·변경 감지"]
    H["Hibernate ORM<br/>SQL 생성·매핑"]
    JDBC["JDBC 드라이버"]
    DB[("관계형 데이터베이스")]

    APP --> EM
    EM --> PC
    PC --> H
    H --> JDBC
    JDBC --> DB
{{< /mermaid >}}

JPA가 해결하거나 줄여 주는 일은 다음과 같다.

- `persist`, `find`, `remove` 중심의 CRUD와 변경 감지
- 상속, 연관관계, 값 타입 등 객체·관계 패러다임의 차이
- 방언(Dialect)을 통한 DB별 SQL 차이의 일부 추상화
- 1차 캐시, 쓰기 지연, JDBC 배치 같은 최적화 기반
- JPQL을 SQL로 변환하는 객체 중심 조회

다만 JPA가 인덱스를 설계하거나 잘못된 조인을 자동으로 고쳐 주지는 않는다. 복잡한 통계 쿼리, DB 고유 기능, 대량 배치에는 네이티브 SQL, jOOQ, MyBatis, JDBC를 함께 쓰는 편이 나을 수도 있다. 중요한 것은 한 도구로 모든 문제를 해결하려 하지 않는 것이다.

## 2026년 기준으로 시작하는 Jakarta Persistence

### 예전 강의 코드에서 달라진 부분

오래된 JPA 예제를 현재 프로젝트에 그대로 복사하면 패키지와 의존성부터 맞지 않는다.

| 예전 예제 | 현재 기준 |
| --- | --- |
| `javax.persistence.*` | `jakarta.persistence.*` |
| JPA 2.x | Jakarta Persistence 3.2 |
| Hibernate 5의 `hibernate-entitymanager` | `org.hibernate.orm:hibernate-core` 하나로 통합 |
| Java 8 | Jakarta Persistence 3.2 최소 Java 17, 예제는 Java 21 |
| `java.util.Date` + `@Temporal` | `LocalDate`, `LocalDateTime`, `Instant`, `Year` 등 `java.time` 우선 |
| 직접 오래된 방언 클래스 지정 | 특별한 이유가 없으면 Hibernate가 JDBC 메타데이터로 자동 판별 |

Jakarta Persistence 3.2는 임베디드 값 타입에 Java `record`를 사용할 수 있고, `Instant`와 `Year`를 기본 타입으로 지원한다. `getSingleResultOrNull()`, JPQL의 `union`·`intersect`·`except`, 정렬의 null 우선순위 같은 기능도 표준에 추가됐다.

Hibernate ORM 8은 Jakarta Persistence 4.0을 대상으로 개발 중이지만 아직 CR 단계다. 이 글은 운영에 쓸 수 있는 최신 안정판인 Hibernate ORM 7.4를 사용한다.

### Gradle 프로젝트 구성

프레임워크가 영속성 컨텍스트를 대신 관리해 주기 전에, 먼저 순수 JPA 구동 방식을 보면 내부 구조를 이해하기 쉽다.

```kotlin
// build.gradle.kts
plugins {
    java
}

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

dependencies {
    implementation("org.hibernate.orm:hibernate-core:7.4.18.Final")
    runtimeOnly("com.h2database:h2:2.5.252")
    runtimeOnly("org.slf4j:slf4j-simple:2.0.17")
}
```

`src/main/resources/META-INF/persistence.xml`에 영속성 단위를 정의한다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="https://jakarta.ee/xml/ns/persistence"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="https://jakarta.ee/xml/ns/persistence
                                 https://jakarta.ee/xml/ns/persistence/persistence_3_2.xsd"
             version="3.2">

    <persistence-unit name="jpa-blog" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>

        <class>blog.jpa.Member</class>
        <class>blog.jpa.Team</class>

        <properties>
            <property name="jakarta.persistence.jdbc.driver" value="org.h2.Driver"/>
            <property name="jakarta.persistence.jdbc.url"
                      value="jdbc:h2:mem:jpa;DB_CLOSE_DELAY=-1"/>
            <property name="jakarta.persistence.jdbc.user" value="sa"/>
            <property name="jakarta.persistence.jdbc.password" value=""/>

            <!-- 학습·테스트 환경에서만 사용한다. -->
            <property name="jakarta.persistence.schema-generation.database.action"
                      value="drop-and-create"/>

            <property name="hibernate.show_sql" value="true"/>
            <property name="hibernate.format_sql" value="true"/>
            <property name="hibernate.highlight_sql" value="true"/>

            <property name="hibernate.jdbc.batch_size" value="50"/>
            <property name="hibernate.order_inserts" value="true"/>
            <property name="hibernate.order_updates" value="true"/>
            <property name="hibernate.default_batch_fetch_size" value="100"/>
        </properties>
    </persistence-unit>
</persistence>
```

실무에서 Spring Boot를 사용하면 데이터소스, `EntityManagerFactory`, 트랜잭션 매니저와 엔티티 탐색을 자동 구성하므로 보통 `persistence.xml`을 직접 만들지 않는다. 그러나 아래 세 원칙은 환경이 바뀌어도 같다.

- `EntityManagerFactory`는 생성 비용이 크고 스레드 안전하므로 애플리케이션에서 하나를 공유한다.
- `EntityManager`는 스레드 안전하지 않다. 요청이나 트랜잭션 단위로 만들고 공유하지 않는다.
- 저장·수정·삭제는 반드시 트랜잭션 안에서 실행한다.

### 가장 작은 저장 예제

```java
package blog.jpa;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    protected Member() {
    }

    public Member(String name) {
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public void changeName(String name) {
        this.name = name;
    }
}
```

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.EntityManagerFactory;
import jakarta.persistence.EntityTransaction;
import jakarta.persistence.Persistence;

public class JpaMain {

    public static void main(String[] args) {
        EntityManagerFactory emf =
                Persistence.createEntityManagerFactory("jpa-blog");

        try (emf; EntityManager em = emf.createEntityManager()) {
            EntityTransaction tx = em.getTransaction();

            try {
                tx.begin();

                Member member = new Member("준석");
                em.persist(member);

                tx.commit();
            } catch (RuntimeException e) {
                if (tx.isActive()) {
                    tx.rollback();
                }
                throw e;
            }
        }
    }
}
```

`persist()`는 객체를 영속성 컨텍스트에 등록한다. `IDENTITY` 전략은 DB에 행을 넣어야 식별자를 알 수 있으므로 `persist()` 시점에 `INSERT`가 실행될 수 있다. 반면 시퀀스 전략은 식별자를 미리 확보한 뒤 SQL을 커밋 시점까지 모을 수 있다. 이 차이가 JPA를 이해하는 첫 번째 중요한 지점이다.

## 영속성 컨텍스트: JPA의 핵심 동작 원리

### 엔티티의 네 가지 상태

영속성 컨텍스트는 **엔티티를 식별하고 상태 변화를 추적하는 논리적 공간**이다. 데이터베이스 캐시 전체가 아니라, 하나의 작업 단위 안에서 엔티티를 관리하는 1차 캐시이자 변경 추적기라고 이해하면 좋다.

{{< mermaid >}}
stateDiagram-v2
    [*] --> 비영속: new
    비영속 --> 영속: persist()
    영속 --> 준영속: detach() / clear() / close()
    준영속 --> 영속: merge()가 반환한 객체
    영속 --> 삭제: remove()
    삭제 --> [*]: flush() 뒤 DELETE
    영속 --> 영속: find() / 변경 감지 / flush()
{{< /mermaid >}}

| 상태 | 의미 | 영속성 컨텍스트 기능 |
| --- | --- | --- |
| 비영속(new/transient) | `new`로 만든 일반 객체 | 없음 |
| 영속(managed) | `persist()`했거나 조회된 객체 | 1차 캐시, 변경 감지, 지연 로딩 |
| 준영속(detached) | 한때 영속이었지만 컨텍스트에서 분리 | 변경 감지·지연 로딩 불가 |
| 삭제(removed) | 삭제 예약된 영속 객체 | 플러시 때 `DELETE` 실행 |

### 1차 캐시와 동일성 보장

영속성 컨텍스트는 엔티티를 대략 `(엔티티 타입, 기본 키)`로 구분해 보관한다.

```java
Member first = em.find(Member.class, 1L);  // DB 조회 후 1차 캐시에 저장
Member second = em.find(Member.class, 1L); // 1차 캐시에서 반환

System.out.println(first == second); // true
```

같은 영속성 컨텍스트에서는 같은 식별자의 엔티티에 대해 같은 자바 인스턴스를 반환한다. 이것이 **동일성 보장**이다. 다만 1차 캐시는 `EntityManager` 범위의 짧은 캐시이므로 애플리케이션 전체 조회 성능을 높이는 용도로 과장해서 이해하면 안 된다.

### 쓰기 지연과 변경 감지

JPA는 영속 엔티티가 처음 관리될 때의 스냅샷을 기억한다. 플러시 시점에 현재 값과 스냅샷을 비교하고, 바뀐 엔티티의 `UPDATE`를 만든다.

```java
tx.begin();

Member member = em.find(Member.class, 1L);
member.changeName("새 이름");

// em.update(member)는 없다.
// 커밋 직전 flush에서 변경을 감지해 UPDATE를 실행한다.
tx.commit();
```

{{< mermaid >}}
sequenceDiagram
    participant A as 애플리케이션
    participant PC as 영속성 컨텍스트
    participant Q as 쓰기 지연 SQL 저장소
    participant DB as 데이터베이스

    A->>PC: find(Member, 1)
    PC->>DB: SELECT
    DB-->>PC: 행 데이터
    PC-->>A: 영속 Member + 스냅샷
    A->>A: member.changeName()
    A->>PC: commit → flush
    PC->>PC: 현재 값과 스냅샷 비교
    PC->>Q: UPDATE SQL 등록
    Q->>DB: UPDATE
    A->>DB: COMMIT
{{< /mermaid >}}

변경 감지는 편리하지만 모든 수정 SQL이 최소 컬럼만 바꾸는 것은 아니다. Hibernate는 기본적으로 엔티티의 여러 컬럼을 포함한 정적 `UPDATE`를 재사용한다. `@DynamicUpdate`로 변경 컬럼만 포함할 수 있지만 SQL 종류가 늘어 문장 캐시 효율이 떨어질 수 있으므로, 큰 엔티티에서 실제 이득을 측정한 뒤 적용한다.

### 플러시와 커밋은 다르다

`flush()`는 영속성 컨텍스트의 변경을 SQL로 DB에 **동기화**한다. 트랜잭션을 끝내거나 1차 캐시를 비우지 않는다.

```java
em.persist(new Member("A"));
em.flush(); // INSERT 전송, 아직 COMMIT은 아니다.

// 같은 트랜잭션이므로 이후 예외가 나면 INSERT도 롤백된다.
```

기본 `FlushModeType.AUTO`에서는 다음 시점에 플러시가 일어날 수 있다.

- 트랜잭션 커밋 직전
- 현재 변경 내용이 쿼리 결과에 영향을 줄 수 있는 JPQL/HQL 실행 전
- `em.flush()` 직접 호출

```java
em.persist(new Member("A"));

// AUTO 모드에서는 방금 저장한 회원이 결과에 포함되도록 먼저 flush할 수 있다.
List<Member> members = em.createQuery(
        "select m from Member m", Member.class
).getResultList();
```

`FlushModeType.COMMIT`은 쿼리 전 플러시를 줄일 수 있지만, 아직 DB에 반영하지 않은 변경이 쿼리 결과에서 보이지 않을 수 있다. 성능 최적화를 명확히 검증한 경우가 아니면 기본값을 유지하는 편이 안전하다.

### 준영속과 `merge()`의 함정

`detach`, `clear`, `close` 뒤의 엔티티는 준영속 상태다. 값을 바꿔도 변경 감지가 동작하지 않고, 초기화되지 않은 지연 로딩 프록시에 접근하면 `LazyInitializationException`이 발생할 수 있다.

```java
Member detached = em.find(Member.class, 1L);
em.detach(detached);

detached.changeName("반영되지 않는 이름");
```

`merge()`는 전달받은 객체를 다시 영속 상태로 바꾸는 메서드가 아니다. 전달 객체의 값을 복사한 **새로운 영속 인스턴스**를 반환한다.

```java
Member managed = em.merge(detached);

System.out.println(detached == managed); // false
// 이후에는 반드시 managed를 사용해야 한다.
```

특히 웹 요청 DTO를 엔티티로 바로 만들어 `merge()`하면 요청에 없던 필드가 `null`로 덮일 수 있다. 실무에서는 트랜잭션 안에서 엔티티를 조회하고, 허용한 필드만 명시적으로 변경하는 방식을 우선한다.

```java
@Transactional
public void changeMemberName(Long memberId, String newName) {
    Member member = entityManager.find(Member.class, memberId);
    member.changeName(newName);
}
```

### 동시 수정은 `@Version`으로 감지한다

1차 캐시는 같은 영속성 컨텍스트 안에서만 동일성을 보장한다. 서로 다른 요청이 같은 행을 동시에 수정하는 문제는 낙관적 락으로 감지할 수 있다.

```java
@Version
private long version;
```

Hibernate는 다음과 비슷한 SQL을 실행한다.

```sql
UPDATE member
SET name = ?, version = version + 1
WHERE id = ? AND version = ?;
```

수정된 행이 0개면 다른 트랜잭션이 먼저 버전을 올린 것이므로 `OptimisticLockException`이 발생한다. 충돌이 드문 일반 업무에서는 긴 DB 락보다 낙관적 락이 유리하다. 예외가 발생하면 사용자에게 재시도를 안내하거나, 멱등성을 보장한 범위에서 제한적으로 재시도한다.

## 엔티티와 컬럼 매핑

### `@Entity` 클래스의 기본 규칙

이식성 있는 엔티티는 다음 규칙을 지키는 편이 좋다.

- `@Entity`와 기본 키 `@Id`가 있어야 한다.
- `public` 또는 `protected` 기본 생성자를 둔다.
- 프록시 기반 지연 로딩을 고려해 클래스와 영속 메서드를 `final`로 만들지 않는다.
- `enum`, 인터페이스, 비정적 내부 클래스는 엔티티로 사용하지 않는다.
- 엔티티 필드에 `final`을 사용하지 않는다.
- 도메인 상태 변경은 의미 있는 메서드로 제한하고 무분별한 setter를 피한다.

Hibernate의 바이트코드 향상 기능은 일부 제약을 완화하지만, 다른 JPA 구현체로 이동할 수 있는 표준 매핑을 원하면 위 규칙을 유지하는 편이 안전하다.

### 필드 접근과 프로퍼티 접근

JPA는 `@Id`가 필드에 있으면 필드 접근, getter에 있으면 프로퍼티 접근을 기본으로 선택한다.

```java
@Id // 필드 접근
private Long id;
```

```java
@Id // 프로퍼티 접근
public Long getId() {
    return id;
}
```

한 엔티티 계층에서 두 방식을 이유 없이 섞으면 동작이 정의되지 않을 수 있다. 특정 속성만 다르게 접근해야 한다면 `@Access(AccessType.FIELD)` 또는 `@Access(AccessType.PROPERTY)`로 의도를 명시한다.

### 자주 쓰는 필드 매핑

```java
@Entity
@Table(
    name = "member",
    indexes = @Index(name = "idx_member_email", columnList = "email"),
    uniqueConstraints = @UniqueConstraint(
        name = "uk_member_email",
        columnNames = "email"
    )
)
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE,
                    generator = "member_seq")
    @SequenceGenerator(
        name = "member_seq",
        sequenceName = "member_seq",
        allocationSize = 50
    )
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, length = 200)
    private String email;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private MemberStatus status;

    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    private LocalDate birthday;

    @Lob
    private String biography;

    @Transient
    private String displayLabel;
}
```

- `@Column(nullable = false, length = ...)`는 DDL 생성 정보이면서 스키마 의도를 문서화한다. 실제 운영 제약조건도 마이그레이션에 반드시 반영한다.
- enum은 순서가 바뀌면 기존 데이터 의미가 달라지는 `ORDINAL` 대신 `STRING`을 사용한다.
- 새 코드에서는 `java.util.Date`와 `@Temporal`보다 `java.time` 타입을 사용한다.
- 큰 문자열과 바이너리는 `@Lob`으로 매핑할 수 있지만, 실제 DB 컬럼 타입과 지연 로딩 여부를 확인한다.
- `@Transient`는 DB 매핑에서 제외한다. 자바의 `transient`와 목적이 완전히 같지는 않다.

### 속성 변환기 `AttributeConverter`

값 하나를 컬럼 하나로 변환해야 할 때는 `AttributeConverter`를 사용할 수 있다. 예를 들어 전화번호 형식을 값 객체로 감싼다.

```java
public record PhoneNumber(String value) {
    public PhoneNumber {
        if (value == null || !value.matches("[0-9-]+")) {
            throw new IllegalArgumentException("잘못된 전화번호 형식");
        }
    }
}
```

```java
import jakarta.persistence.AttributeConverter;
import jakarta.persistence.Converter;

@Converter(autoApply = true)
public class PhoneNumberConverter
        implements AttributeConverter<PhoneNumber, String> {

    @Override
    public String convertToDatabaseColumn(PhoneNumber attribute) {
        return attribute == null ? null : attribute.value();
    }

    @Override
    public PhoneNumber convertToEntityAttribute(String dbData) {
        return dbData == null ? null : new PhoneNumber(dbData);
    }
}
```

암호화, 압축, 코드 변환에도 쓸 수 있지만 컬럼 값이 변형되면 인덱스와 검색 조건 사용이 제한될 수 있다. 특히 비결정적 암호화 값에는 일반 동등 검색 인덱스를 그대로 기대하면 안 된다.

### 기본 키 생성 전략

| 전략 | 동작 | 주의점 |
| --- | --- | --- |
| `IDENTITY` | DB identity/auto increment 사용 | `persist()` 때 즉시 `INSERT`가 필요해 쓰기 지연 배치에 불리할 수 있다. |
| `SEQUENCE` | DB 시퀀스로 식별자 블록 확보 | PostgreSQL·Oracle 등에서 배치와 잘 맞는다. `allocationSize`를 DB와 맞춘다. |
| `TABLE` | 별도 키 테이블로 시퀀스 흉내 | 락 경합과 추가 SQL 때문에 보통 피한다. |
| `UUID` | 표준 UUID 식별자 생성 | 분산 생성에 편하지만 인덱스 크기와 삽입 지역성을 고려한다. |
| `AUTO` | 구현체가 타입·DB에 맞춰 선택 | 생성 방식이 명확해야 하는 운영 시스템에서는 의도를 직접 지정하는 편이 낫다. |

Jakarta Persistence 3.1부터 UUID 생성이 표준화됐다.

```java
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

숫자 대리 키는 `Long` 래퍼 타입을 권장한다. 영속화 전 `null`을 자연스럽게 표현할 수 있고, 비즈니스 값이 바뀌어도 식별자는 유지된다. 주민번호, 이메일처럼 정책이나 값이 바뀔 수 있는 자연 키를 기본 키로 삼지 않는다.

레거시 스키마처럼 여러 컬럼이 함께 기본 키를 이룬다면 `@EmbeddedId` 또는 `@IdClass`를 사용할 수 있다. 복합 키 클래스는 DB의 값 동등성과 일치하는 `equals()`와 `hashCode()`를 반드시 구현해야 한다. 새로 설계할 수 있는 시스템에서는 연관관계와 캐시 키가 단순해지는 단일 대리 키를 우선하고, 업무상 유일성은 별도 `UNIQUE` 제약조건으로 보장하는 편이 관리하기 쉽다.

### 스키마 자동 생성은 개발·테스트 전용이다

대표적인 Hibernate `hbm2ddl` 동작은 다음과 같다.

| 값 | 동작 | 사용 범위 |
| --- | --- | --- |
| `create` | 기존 테이블 삭제 후 생성 | 로컬 개발 |
| `create-drop` | 시작 시 생성, 종료 시 삭제 | 격리된 테스트 |
| `update` | 가능한 변경을 자동 반영 | 운영 사용 금지, 로컬에서도 주의 |
| `validate` | 엔티티와 스키마의 호환성 확인 | 스테이징·운영 보조 검증 |
| `none` | 자동 DDL 비활성화 | 운영 기본값 |

운영에서는 Flyway나 Liquibase 같은 마이그레이션 도구로 변경 이력을 코드 리뷰하고, 백업·락·롤백 계획과 함께 배포한다. `update`는 컬럼 이름 변경을 삭제+추가가 아닌 새 컬럼으로 오해하거나, 데이터 보존에 필요한 복잡한 변환을 알 수 없다.

## 연관관계 매핑과 주인

### 세 가지를 먼저 결정한다

연관관계를 매핑하기 전에 다음 순서로 생각한다.

1. **다중성:** 다대일, 일대다, 일대일, 다대다 중 무엇인가?
2. **방향:** 어느 객체에서 어느 객체로 탐색해야 하는가?
3. **주인:** 양방향 객체 관계 중 어느 참조가 외래 키를 쓸 것인가?

테이블은 외래 키 하나로 양쪽 방향 조인이 가능하다. 객체의 양방향 관계는 실제로 `Member → Team`, `Team → Member`라는 **서로 독립적인 단방향 참조 두 개**다. 그래서 JPA는 둘 중 하나만 외래 키를 변경하도록 주인을 정한다.

### 다대일 단방향이 출발점이다

여러 회원이 한 팀에 속하므로 회원 쪽이 다(N), 팀 쪽이 일(1)이다. 외래 키 `member.team_id`가 있는 `Member.team`이 연관관계의 주인이다.

```java
@Entity
@Table(name = "member")
public class Member {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "team_id", nullable = false)
    private Team team;

    protected Member() {
    }

    public Member(String name, Team team) {
        this.name = name;
        this.team = team;
    }

    void assignTeam(Team team) {
        this.team = team;
    }
}
```

{{< mermaid >}}
erDiagram
    TEAM ||--o{ MEMBER : "members / team"
    TEAM {
        bigint id PK
        varchar name
    }
    MEMBER {
        bigint id PK
        bigint team_id FK
        varchar name
    }
{{< /mermaid >}}

이 매핑만으로 저장과 `member.getTeam()` 탐색은 끝난다. 팀에서 회원 목록을 탐색해야 할 때만 반대 방향을 추가한다.

```java
@Entity
@Table(name = "team")
public class Team {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();

    protected Team() {
    }

    public Team(String name) {
        this.name = name;
    }

    public void addMember(Member member) {
        members.add(member);
        member.assignTeam(this); // 주인 쪽도 반드시 바꾼다.
    }
}
```

`mappedBy = "team"`의 `team`은 컬럼명이 아니라 `Member`의 필드명이다. `Team.members`는 읽기용 역방향이고, 외래 키를 변경하는 SQL은 주인인 `Member.team`의 값으로 결정된다.

```java
Team team = new Team("Backend");
em.persist(team);

Member member = new Member("준석", team);
team.addMember(member); // 메모리의 양쪽 그래프도 일치시킨다.
em.persist(member);
```

역방향 컬렉션에만 추가하면 DB 외래 키는 바뀌지 않는다. 반대로 주인만 설정하면 DB는 맞지만, 아직 플러시·재조회하지 않은 현재 메모리에서 `team.getMembers()`가 비어 있을 수 있다. 그래서 연관관계 편의 메서드에서 양쪽을 함께 맞춘다.

### 단방향을 우선하고 양방향은 필요할 때 추가한다

양방향 매핑은 조회 편의 기능이지 더 고급스러운 설계의 증거가 아니다. 양쪽 참조가 많아지면 다음 문제가 커진다.

- JSON 직렬화가 `Member → Team → members → Team`으로 무한 순환한다.
- Lombok `@Data`가 연관관계를 포함한 `toString`, `equals`, `hashCode`를 만들어 지연 로딩과 재귀를 일으킨다.
- 도메인 경계가 흐려지고 어느 쪽에서 관계를 바꿔야 하는지 모호해진다.

엔티티를 API 응답으로 직접 노출하지 말고 DTO로 변환한다. Lombok을 사용하더라도 엔티티에는 `@Data`를 피하고, 필요한 getter와 도메인 메서드만 만든다.

### 일대다 단방향보다 다대일을 선택한다

외래 키는 항상 다(N) 쪽 테이블에 있다. 그런데 일(1) 쪽 컬렉션만 주인으로 두면 한 객체가 다른 테이블의 외래 키를 관리하게 되어 추가 `UPDATE`가 발생하고 SQL을 이해하기 어려워진다.

```java
// 가능하지만 일반적으로 권장하지 않는다.
@OneToMany
@JoinColumn(name = "team_id")
private List<Member> members = new ArrayList<>();
```

대부분은 `Member.team`을 주인으로 하는 다대일 단방향 또는 다대일 양방향이 더 자연스럽다.

### 일대일 관계

일대일은 외래 키를 어느 테이블에 둘지 먼저 결정한다. 주 객체가 대상 객체를 자주 탐색하고 관계가 미래에도 일대일이라면 주 테이블에 외래 키를 두는 방식이 단순하다.

```java
@OneToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "profile_id", nullable = false, unique = true)
private Profile profile;
```

DB의 `UNIQUE` 제약조건이 실제 일대일을 보장한다. 대상 테이블에 외래 키가 있는 역방향 일대일은 프록시만으로 존재 여부를 알기 어려워 구현체가 즉시 조회할 수 있다. 지연 로딩이 중요한 관계라면 SQL을 확인하고, 필요하면 공유 기본 키 `@MapsId`나 모델 변경도 검토한다.

### 다대다는 연결 엔티티로 푼다

`@ManyToMany`는 연결 테이블에 추가 컬럼을 매핑하기 어렵다. 실무의 연결 관계에는 수량, 주문 가격, 생성 시각, 상태 같은 속성이 거의 항상 생긴다. 연결 행을 엔티티로 승격해 두 개의 다대일로 푼다.

```java
@Entity
@Table(
    name = "order_item",
    uniqueConstraints = @UniqueConstraint(
        name = "uk_order_item_order_product",
        columnNames = {"order_id", "product_id"}
    )
)
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private PurchaseOrder order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(nullable = false)
    private int quantity;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal orderPrice;
}
```

{{< mermaid >}}
erDiagram
    PURCHASE_ORDER ||--o{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : ordered_as
    PURCHASE_ORDER {
        bigint id PK
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal order_price
    }
    PRODUCT {
        bigint id PK
        varchar name
    }
{{< /mermaid >}}

### `cascade`와 `orphanRemoval`은 소유 관계에만 쓴다

영속성 전이는 연관관계 주인과 별개의 기능이다. 부모를 저장하거나 삭제할 때 자식의 생명주기 작업도 함께 전달할 뿐이다.

```java
@OneToMany(
    mappedBy = "order",
    cascade = CascadeType.ALL,
    orphanRemoval = true
)
private List<OrderItem> orderItems = new ArrayList<>();
```

- `cascade = PERSIST`: 주문을 저장할 때 새 주문 항목도 저장한다.
- `cascade = REMOVE`: 주문을 삭제할 때 주문 항목도 삭제한다.
- `orphanRemoval = true`: 컬렉션에서 제거되어 부모와 관계가 끊긴 항목을 삭제한다.

이 조합은 자식이 부모 한 곳에서만 소유되고 독립적으로 공유되지 않는 **애그리거트 내부**에서 유용하다. 여러 부모가 공유하는 `Product`, `Category`, `Member`까지 `CascadeType.REMOVE`로 연결하면 예상치 못한 연쇄 삭제가 발생한다.

## 상속 관계와 공통 매핑

관계형 데이터베이스에는 객체 상속이 없다. 대신 슈퍼타입·서브타입 논리 모델을 다음 세 가지 전략으로 물리 테이블에 옮길 수 있다.

| 전략 | 테이블 구조 | 장점 | 단점 |
| --- | --- | --- | --- |
| `JOINED` | 부모와 자식 테이블을 각각 두고 PK로 조인 | 정규화, 제약조건과 저장 공간 효율 | 조회 조인 증가, 저장 시 여러 `INSERT` |
| `SINGLE_TABLE` | 한 테이블에 모든 자식 컬럼 저장 | 조회가 단순하고 조인이 없음 | 자식 전용 컬럼의 `NULL`, 테이블 비대화 |
| `TABLE_PER_CLASS` | 구체 클래스마다 완전한 테이블 | 자식별 제약조건이 명확 | 다형성 조회에 `UNION`, 통합 조회와 FK가 어려움 |

### 조인 전략

도메인 다형성과 정규화가 중요하면 조인 전략이 읽기 쉽다.

```java
@Entity
@Table(name = "product")
@Inheritance(strategy = InheritanceType.JOINED)
@DiscriminatorColumn(name = "product_type")
public abstract class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal price;
}
```

```java
@Entity
@Table(name = "book")
@DiscriminatorValue("BOOK")
public class Book extends Product {

    @Column(nullable = false)
    private String author;

    private String isbn;
}
```

부모 타입으로 조회하면 Hibernate가 자식 테이블을 조인해 실제 하위 타입을 만든다.

```java
Product product = em.find(Product.class, productId);

if (product instanceof Book book) {
    System.out.println(book.getAuthor());
}
```

상속 계층이 작고 조회가 압도적으로 많으면 단일 테이블 전략이 더 나을 수 있다. 전략은 어노테이션의 취향 문제가 아니라 실제 데이터 분포, 쿼리 패턴, 무결성 조건을 기준으로 선택한다. 구현 클래스별 테이블 전략은 부모 타입 FK와 다형성 조회가 어려워 일반적인 업무 시스템에서는 거의 선택하지 않는다.

### `@MappedSuperclass`는 상속 매핑이 아니다

등록 시각, 수정 시각처럼 여러 엔티티가 공유하는 **매핑 정보만 상속**할 때 사용한다. `BaseEntity` 자체는 엔티티가 아니며 조회할 수 없다.

```java
@MappedSuperclass
public abstract class BaseEntity {

    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    @Column(nullable = false)
    private Instant updatedAt;

    @PrePersist
    void onCreate() {
        Instant now = Instant.now();
        createdAt = now;
        updatedAt = now;
    }

    @PreUpdate
    void onUpdate() {
        updatedAt = Instant.now();
    }
}
```

Spring Data JPA를 사용한다면 `@CreatedDate`, `@LastModifiedDate`와 auditing 기능을 사용할 수도 있다. 어떤 방식을 쓰든 DB 기본값, 애플리케이션 시간대, 배치·네이티브 SQL이 생성한 데이터까지 같은 규칙을 따르는지 결정해야 한다.

## 값 타입을 안전하게 설계하기

### 엔티티와 값 타입의 차이

엔티티는 식별자로 계속 추적하는 대상이고, 값 타입은 값 자체가 의미다.

| 구분 | 엔티티 | 값 타입 |
| --- | --- | --- |
| 식별자 | 있음 | 없음 |
| 생명주기 | 독립적 또는 다른 엔티티가 관리 | 소유 엔티티에 완전히 의존 |
| 공유 | 여러 객체가 같은 엔티티를 참조 가능 | 공유하지 않고 복사하는 것이 안전 |
| 변경 | 같은 식별자의 상태가 변함 | 새 값으로 교체하는 것이 자연스러움 |
| 예 | 회원, 주문, 상품 | 주소, 기간, 금액, 좌표 |

“지속해서 추적해야 하는가?”, “다른 객체도 같은 대상을 공유하는가?”, “독립적으로 조회·수정할 필요가 있는가?”에 하나라도 그렇다고 답하면 엔티티일 가능성이 높다.

### 임베디드 타입

주소의 도시·도로명·우편번호를 `Member`에 납작하게 흩어 놓는 대신 하나의 값으로 묶으면 응집도가 높아진다. 테이블 컬럼 수는 같지만 객체 모델은 더 의미 있어진다.

Jakarta Persistence 3.2부터 임베디드 타입에 Java `record`를 표준으로 사용할 수 있다.

```java
@Embeddable
public record Address(
    @Column(name = "city", nullable = false, length = 100)
    String city,

    @Column(name = "street", nullable = false, length = 200)
    String street,

    @Column(name = "zipcode", nullable = false, length = 20)
    String zipcode
) {
    public Address {
        if (city == null || street == null || zipcode == null) {
            throw new IllegalArgumentException("주소 값은 null일 수 없습니다.");
        }
    }
}
```

```java
@Embedded
private Address homeAddress;

public void moveTo(Address newAddress) {
    this.homeAddress = newAddress;
}
```

`record`는 생성 이후 상태를 바꿀 수 없고 값 기반 `equals()`와 `hashCode()`를 제공하므로 값 타입에 잘 맞는다. 일반 클래스로 만든다면 모든 필드를 생성자에서 받고 setter를 제거하며 `equals()`와 `hashCode()`를 값 기준으로 구현한다.

같은 값 타입을 한 엔티티에서 두 번 사용하면 컬럼 이름이 겹친다. `@AttributeOverride`로 재정의한다.

```java
@Embedded
@AttributeOverrides({
    @AttributeOverride(
        name = "city",
        column = @Column(name = "work_city")
    ),
    @AttributeOverride(
        name = "street",
        column = @Column(name = "work_street")
    ),
    @AttributeOverride(
        name = "zipcode",
        column = @Column(name = "work_zipcode")
    )
})
private Address workAddress;
```

### 값 타입은 불변으로 만든다

가변 `Address` 인스턴스를 두 회원이 공유하면 한 회원의 주소 변경이 다른 회원에게도 전파되는 부작용이 생긴다.

```java
// 피해야 할 구조
Address shared = new Address("서울", "테헤란로", "00000");
memberA.setAddress(shared);
memberB.setAddress(shared);

shared.setCity("부산"); // 두 회원의 주소가 함께 바뀔 수 있다.
```

값 타입은 수정하지 말고 새 값으로 교체한다.

```java
Address oldAddress = member.getHomeAddress();
member.moveTo(new Address(
        "부산",
        oldAddress.street(),
        oldAddress.zipcode()
));
```

불변성이라는 작은 제약이 공유 참조, 변경 감지 누락, 컬렉션 해시 변경 같은 큰 문제를 막는다.

### 값 타입 컬렉션의 한계

```java
@ElementCollection(fetch = FetchType.LAZY)
@CollectionTable(
    name = "member_tag",
    joinColumns = @JoinColumn(name = "member_id")
)
@Column(name = "tag", nullable = false)
private Set<String> tags = new HashSet<>();
```

`@ElementCollection`은 별도 식별자가 없는 값들의 모음이다. 작은 태그나 권한 코드처럼 부모에 완전히 종속되고 개수가 제한적이면 편리하다. 그러나 복합 값 컬렉션은 특정 행을 식별하기 어려워, 구현체가 변경 시 부모와 연결된 행을 모두 지우고 다시 넣을 수 있다.

다음 중 하나라면 값 컬렉션 대신 별도 엔티티와 `@OneToMany`를 고려한다.

- 컬렉션 원소가 많다.
- 원소 하나를 자주 수정하거나 독립적으로 검색한다.
- 원소의 변경 이력이나 생성 시각을 추적한다.
- 다른 엔티티가 같은 원소를 참조한다.
- 고유 식별자와 낙관적 락이 필요하다.

## 프록시, 지연 로딩과 조회 성능

### `find()`와 `getReference()`

`find()`는 1차 캐시에 없으면 DB에서 실제 상태를 조회한다. `getReference()`는 식별자만 알고 있는 프록시 참조를 반환하고, 식별자 외의 상태가 필요할 때 초기화할 수 있다.

```java
Member member = em.getReference(Member.class, memberId);

System.out.println(member.getId());   // 보통 초기화 없이 알 수 있다.
System.out.println(member.getName()); // 상태가 필요해 SELECT가 실행될 수 있다.
```

{{< mermaid >}}
sequenceDiagram
    participant A as 애플리케이션
    participant P as Member 프록시
    participant PC as 영속성 컨텍스트
    participant DB as 데이터베이스
    participant M as 실제 Member

    A->>P: getName()
    P->>PC: 초기화 요청
    PC->>DB: SELECT member WHERE id = ?
    DB-->>PC: 행 데이터
    PC->>M: 실제 상태 생성
    P->>M: getName() 위임
    M-->>A: 이름
{{< /mermaid >}}

프록시는 실제 엔티티 클래스를 상속하거나 바이트코드 향상으로 동작하므로 다음을 주의한다.

- 타입 비교에 `getClass() ==`를 무심코 사용하지 않는다.
- 엔티티 클래스와 지연 로딩 대상 메서드를 `final`로 만들지 않는다.
- 프록시 초기화에는 살아 있는 영속성 컨텍스트가 필요하다.
- 프록시인지 확인하는 코드를 비즈니스 로직에 퍼뜨리지 않는다.
- 엔티티 `equals`와 `hashCode`에는 프록시, 영속화 전 `null` 식별자, 컬렉션 사용을 함께 고려한다.

엔티티의 동등성 구현은 한 가지 정답이 없다. 변경 가능한 필드나 연관관계 전체를 Lombok으로 자동 포함하는 방식은 특히 위험하다. DB가 부여한 ID만 비교하면 영속화 전 엔티티끼리는 비교할 수 없고, 비즈니스 키를 비교하면 그 키가 정말 불변인지 확인해야 한다.

### 모든 연관관계는 지연 로딩을 기본으로 생각한다

JPA 표준 기본값은 다음처럼 서로 다르다.

| 연관관계 | 표준 기본값 | 실무 권장 시작점 |
| --- | --- | --- |
| `@ManyToOne` | `EAGER` | 명시적으로 `LAZY` |
| `@OneToOne` | `EAGER` | 명시적으로 `LAZY`, 실제 SQL 확인 |
| `@OneToMany` | `LAZY` | `LAZY` 유지 |
| `@ManyToMany` | `LAZY` | 매핑 자체를 연결 엔티티로 대체 |

```java
@ManyToOne(fetch = FetchType.LAZY)
private Team team;
```

매핑의 `EAGER`는 모든 조회에서 연관 객체를 필요로 한다고 전역 선언하는 것과 비슷하다. JPQL, 엔티티 그래프, 구현체의 로딩 방식에 따라 예상하지 못한 추가 SQL이 생긴다. 기본 매핑은 지연으로 두고, **각 유스케이스가 필요한 데이터만 쿼리에서 명시적으로 가져오는 방식**이 예측하기 쉽다.

여기서 “지연 로딩을 기본으로 한다”는 말은 무계획하게 프록시를 계속 따라가라는 뜻이 아니다. 트랜잭션 안에서 필요한 객체 그래프를 미리 정하고 페치 조인, 엔티티 그래프, DTO 조회로 로딩 계획을 표현해야 한다.

### N+1 문제는 왜 생기는가

회원 N명을 한 번에 조회한 뒤 각 회원의 팀을 처음 사용할 때, 팀 조회가 회원 수만큼 추가될 수 있다.

```java
List<Member> members = em.createQuery(
        "select m from Member m", Member.class
).getResultList(); // 회원 조회 1번

for (Member member : members) {
    System.out.println(member.getTeam().getName()); // 팀 조회 최대 N번
}
```

```text
SELECT ... FROM member;                  -- 1번
SELECT ... FROM team WHERE id = ?;       -- 최대 N번
SELECT ... FROM team WHERE id = ?;
...
```

팀이 1차 캐시에 있거나 여러 회원이 같은 팀을 공유하면 실제 쿼리 수는 줄 수 있지만, 데이터 분포에 기대어 문제를 숨기면 안 된다.

### 해결 1: 페치 조인

필요한 연관 객체를 같은 SQL로 조회한다.

```java
List<Member> members = em.createQuery("""
        select m
        from Member m
        join fetch m.team
        where m.status = :status
        """, Member.class)
    .setParameter("status", MemberStatus.ACTIVE)
    .getResultList();
```

```sql
SELECT m.*, t.*
FROM member m
JOIN team t ON t.id = m.team_id
WHERE m.status = ?;
```

일대다 컬렉션 페치 조인은 SQL 행 수를 늘린다. 팀 하나에 회원 세 명이 있으면 팀 행도 세 번 반복된다. Hibernate는 같은 식별자의 루트 엔티티를 정리해 반환하지만, DB가 전송하는 행 수와 메모리 비용은 사라지지 않는다.

```java
List<Team> teams = em.createQuery("""
        select t
        from Team t
        left join fetch t.members
        """, Team.class)
    .getResultList();
```

여러 to-many 컬렉션을 한 쿼리에서 동시에 페치하면 카테시안 곱이 생겨 결과 행이 폭증한다. to-one 관계 여러 개는 비교적 안전하지만, 병렬 컬렉션 페치는 피하고 한 컬렉션만 조인한 뒤 나머지는 배치나 별도 쿼리로 가져온다.

### 해결 2: 엔티티 그래프

JPQL을 바꾸지 않고 특정 조회의 로딩 그래프를 지정할 수 있다.

```java
EntityGraph<Member> graph = em.createEntityGraph(Member.class);
graph.addAttributeNodes("team");

List<Member> members = em.createQuery(
        "select m from Member m where m.status = :status",
        Member.class
    )
    .setParameter("status", MemberStatus.ACTIVE)
    .setHint("jakarta.persistence.fetchgraph", graph)
    .getResultList();
```

정적 `@NamedEntityGraph`로 재사용할 수도 있다. 그래프가 SQL 조인 한 번을 반드시 보장하는 것은 아니므로 실제 SQL과 쿼리 수를 테스트한다.

### 해결 3: 배치 페치

조인으로 결과 행이 지나치게 늘어나는 컬렉션이나 프록시는 ID를 묶어 후속 조회할 수 있다.

```xml
<property name="hibernate.default_batch_fetch_size" value="100"/>
```

```sql
SELECT ... FROM team WHERE id IN (?, ?, ?, ...);
```

배치 페치는 N번을 몇 번의 `IN` 쿼리로 줄이는 완충 장치다. 필요한 데이터 구조를 처음부터 DTO로 조회할 수 있다면 그 편이 더 명확할 때도 많다.

### 컬렉션 페치 조인과 페이징의 최신 변화

과거 Hibernate는 컬렉션 페치 조인에 `setMaxResults()`를 함께 쓰면 전체 결과를 읽어 메모리에서 페이징했다. 대용량 데이터에서 매우 위험했기 때문에 “컬렉션 페치 조인과 페이징을 함께 쓰지 말라”는 규칙이 널리 알려졌다.

Hibernate ORM **7.4부터**는 서브쿼리 내부의 limit/offset을 지원하는 DB에서 컬렉션 `join fetch`와 `setMaxResults()`를 안전하게 조합하도록 개선됐다. Sybase ASE를 제외한 지원 DB가 대상이다.

```java
List<Team> page = em.createQuery("""
        select t
        from Team t
        left join fetch t.members
        order by t.id
        """, Team.class)
    .setFirstResult(0)
    .setMaxResults(20)
    .getResultList();
```

하지만 이것은 Hibernate 7.4 구현체 기능이지 Jakarta Persistence의 이식성 보장은 아니다. 다음 상황에서는 여전히 두 단계 조회가 더 명확하다.

1. 먼저 루트 엔티티 ID만 안정적인 정렬로 페이징한다.
2. `where id in :ids`와 페치 조인으로 필요한 그래프를 조회한다.
3. 또는 목록 화면 전용 DTO를 바로 조회한다.

프레임워크나 Hibernate 버전을 올리기 전에는 기존 쿼리가 메모리 페이징으로 돌아가지 않는지 로그와 실행 계획으로 확인한다.

### 트랜잭션 밖 지연 로딩과 OSIV

서비스 트랜잭션이 끝난 뒤 컨트롤러나 JSON 직렬화기가 지연 연관관계에 접근하면 `LazyInitializationException`이 발생한다. 이를 숨기려고 Open Session in View(OSIV)를 켜 두면 화면 렌더링 중에도 DB 커넥션과 예측하기 어려운 SQL이 발생할 수 있다.

권장 흐름은 다음과 같다.

1. 서비스 트랜잭션 안에서 필요한 데이터를 조회한다.
2. 페치 조인, 엔티티 그래프 또는 DTO 프로젝션으로 로딩 범위를 명시한다.
3. 트랜잭션 안에서 응답 DTO로 변환한다.
4. 웹 계층에는 엔티티가 아니라 DTO를 반환한다.

## JPQL: 객체 모델을 대상으로 조회하기

### 조회 기술을 목적에 맞게 고른다

JPA 생태계에는 한 가지 조회 방법만 있는 것이 아니다.

| 방법 | 적합한 상황 | 주의점 |
| --- | --- | --- |
| `find()`와 객체 그래프 탐색 | 기본 키 단건 조회, 이미 로딩된 연관 객체 탐색 | 목록에서 무계획하게 탐색하면 N+1이 생긴다. |
| JPQL/HQL | 엔티티 중심의 정적 쿼리, 페치 조인 | 문자열 쿼리의 리팩터링 안전성이 낮다. HQL 확장은 이식성을 확인한다. |
| Criteria API | 표준 API만으로 동적 쿼리를 조립해야 할 때 | 타입 안전하지만 코드가 장황해지기 쉽다. |
| QueryDSL | 복잡한 동적 조건과 타입 안전 쿼리 | 별도 의존성과 Q 타입 생성 설정이 필요하다. |
| 네이티브 SQL | DB 고유 함수, CTE, 윈도 함수, 튜닝된 SQL | DB 종속성과 결과 매핑 비용이 생긴다. |
| JDBC·jOOQ·MyBatis | 대량 배치, SQL 중심 리포트, 정교한 DB 기능 | JPA와 함께 쓸 때 flush와 트랜잭션 연결을 맞춘다. |

JPA를 우회해 JDBC나 네이티브 SQL로 같은 테이블을 읽기 전에, 영속성 컨텍스트에 아직 SQL로 전송되지 않은 변경이 있다면 `flush()`가 필요할 수 있다. 반대로 외부 SQL이 DB를 바꾼 뒤에는 1차 캐시의 엔티티가 오래된 상태일 수 있으므로 `clear()` 또는 `refresh()` 전략을 정한다.

### JPQL과 SQL의 차이

JPQL은 테이블과 컬럼이 아니라 **엔티티 이름과 속성 이름**을 사용한다. 실행 시 Hibernate가 DB 방언에 맞는 SQL로 변환한다.

```java
List<Member> adults = em.createQuery("""
        select m
        from Member m
        where m.age >= :age
        order by m.name asc
        """, Member.class)
    .setParameter("age", 18)
    .getResultList();
```

- `Member`는 테이블명이 아니라 엔티티 이름이다.
- `m.age`, `m.name`은 컬럼명이 아니라 엔티티 속성이다.
- 엔티티와 속성 이름은 대소문자를 구분한다.
- 파라미터는 문자열 이어 붙이기 대신 `:name`으로 바인딩한다.

위치 기반 `?1`도 가능하지만 이름 기반 파라미터가 수정에 안전하고 읽기 쉽다.

### 결과 조회 API

```java
List<Member> members = query.getResultList();
// 결과가 없으면 빈 리스트
```

```java
Member member = query.getSingleResult();
// 0건이면 NoResultException, 2건 이상이면 NonUniqueResultException
```

Jakarta Persistence 3.2에서는 결과가 없을 수 있는 단건 조회에 `getSingleResultOrNull()`을 사용할 수 있다.

```java
Member member = em.createQuery("""
        select m
        from Member m
        where m.email = :email
        """, Member.class)
    .setParameter("email", email)
    .getSingleResultOrNull();
```

2건 이상이면 여전히 예외가 발생한다. 애플리케이션이 단건을 기대한다면 DB에도 유니크 제약조건을 두어 가정을 보장한다.

### 프로젝션과 DTO 조회

엔티티 전체가 필요하지 않은 목록·통계 화면은 필요한 컬럼만 DTO로 조회한다.

```java
public record MemberSummary(
    Long id,
    String name,
    String teamName
) {
}
```

```java
List<MemberSummary> summaries = em.createQuery("""
        select new blog.jpa.MemberSummary(m.id, m.name, t.name)
        from Member m
        join m.team t
        where m.status = :status
        order by m.id desc
        """, MemberSummary.class)
    .setParameter("status", MemberStatus.ACTIVE)
    .setMaxResults(50)
    .getResultList();
```

JPQL 생성자 표현식은 DTO의 전체 패키지명과 정확한 생성자 타입·순서가 필요하다. 쿼리가 많고 동적 조건이 복잡하면 QueryDSL 같은 타입 안전 쿼리 빌더를 검토한다.

### 명시적 조인을 사용한다

단일 연관관계 경로를 점으로 계속 탐색하면 묵시적 내부 조인이 생긴다.

```jpql
select m.team.name
from Member m
```

다음처럼 명시적 조인을 사용하면 SQL 구조와 별칭이 눈에 보이고 외부 조인 여부를 제어할 수 있다.

```jpql
select t.name
from Member m
join m.team t
```

컬렉션 경로는 바로 다음 속성으로 탐색할 수 없다.

```jpql
-- 잘못된 예
select t.members.name
from Team t
```

컬렉션을 조인하고 원소 별칭을 얻는다.

```jpql
select m.name
from Team t
join t.members m
```

`ON` 절로 조인 대상을 필터링할 수도 있다.

```jpql
select m, t
from Member m
left join m.team t on t.name = :teamName
```

연관관계가 없는 엔티티도 조건으로 조인할 수 있지만 Hibernate 지원 범위와 생성 SQL을 확인한다.

### 페치 조인은 결과 모양이 아니라 로딩 전략을 바꾼다

일반 조인은 조인 조건을 쿼리에 사용할 뿐, 연관 엔티티를 영속 상태로 함께 채운다고 보장하지 않는다.

```jpql
select m
from Member m
join m.team t
where t.name = :teamName
```

페치 조인은 반환할 루트 엔티티의 객체 그래프를 한 번에 초기화한다.

```jpql
select m
from Member m
join fetch m.team
where m.status = :status
```

여러 테이블을 조합해 엔티티와 전혀 다른 보고서 모양을 만들 목적이라면 페치 조인보다 일반 조인과 DTO 프로젝션이 적합하다.

### 페이징

JPA는 DB별 `LIMIT`, `OFFSET`, `ROWNUM`, `FETCH FIRST` 차이를 API로 추상화한다.

```java
List<Member> page = em.createQuery("""
        select m
        from Member m
        order by m.id desc
        """, Member.class)
    .setFirstResult(40)
    .setMaxResults(20)
    .getResultList();
```

정렬 기준이 유일하지 않으면 페이지 사이에 중복·누락이 생길 수 있다. `order by createdAt desc, id desc`처럼 마지막에 고유 키를 포함한다. 뒤 페이지로 갈수록 느려지는 offset 방식 대신 마지막 조회 키를 조건으로 넘기는 keyset pagination도 고려한다.

### 서브쿼리와 최신 JPQL 기능

표준 JPQL 서브쿼리는 주로 `WHERE`와 `HAVING`에서 사용한다.

```jpql
select m
from Member m
where m.age > (
    select avg(m2.age)
    from Member m2
)
```

Hibernate HQL은 `FROM` 절 서브쿼리와 CTE 등 표준 JPQL보다 넓은 문법을 제공한다. 편리하지만 다른 구현체로 이동할 가능성이 있으면 HQL 확장 사용을 코드에서 분명히 구분한다.

Jakarta Persistence 3.2에는 다음 쿼리 기능이 추가됐다.

- `union`, `intersect`, `except` 집합 연산
- `cast`, `left`, `right`, `replace` 함수
- `||` 문자열 연결 연산자
- `id()`, `version()` 함수
- `ORDER BY ... NULLS FIRST/LAST`

```jpql
select b.name from Book b
union
select m.name from Movie m
```

운영 DB와 구현체가 해당 문법을 어떻게 변환하는지 통합 테스트에서 확인한다. 특정 DB 함수가 필요하면 표준 `function('함수명', ...)` 호출이나 Hibernate 함수 등록을 사용할 수 있다.

### 다형성 쿼리

상속 매핑에서는 `type()`으로 조회 대상을 제한하고 `treat()`으로 하위 타입 속성에 접근할 수 있다.

```jpql
select p
from Product p
where type(p) in (Book, Movie)
```

```jpql
select p
from Product p
where treat(p as Book).author = :author
```

생성 SQL은 상속 전략에 크게 영향을 받는다. `TABLE_PER_CLASS`에서는 여러 테이블의 `UNION`, `JOINED`에서는 조인이 생길 수 있으므로 다형성 조회가 잦다면 실행 계획을 반드시 확인한다.

### Named Query

정적 JPQL을 애플리케이션 시작 시 검증하고 이름으로 재사용할 수 있다.

```java
@Entity
@NamedQuery(
    name = "Member.findByEmail",
    query = "select m from Member m where m.email = :email"
)
public class Member {
    // ...
}
```

```java
Member member = em.createNamedQuery("Member.findByEmail", Member.class)
        .setParameter("email", email)
        .getSingleResultOrNull();
```

Spring Data JPA의 메서드 이름 쿼리와 `@Query`, QueryDSL을 쓰는 프로젝트에서는 직접 Named Query를 사용할 일이 줄 수 있다. 그래도 시작 시점 검증이라는 장점은 여전히 유효하다.

### 벌크 연산은 영속성 컨텍스트를 우회한다

```java
int updated = em.createQuery("""
        update Product p
        set p.price = p.price * :rate
        where p.stockQuantity < :stock
        """)
    .setParameter("rate", new BigDecimal("1.10"))
    .setParameter("stock", 10)
    .executeUpdate();
```

벌크 `UPDATE`와 `DELETE`는 변경 감지를 사용하지 않고 DB 행을 직접 바꾼다. 같은 영속성 컨텍스트에 이미 로딩된 엔티티는 이전 값을 계속 들고 있을 수 있다.

```java
em.flush(); // 앞선 엔티티 변경을 먼저 DB에 보낸다.

int updated = em.createQuery(/* bulk JPQL */)
        .executeUpdate();

em.clear(); // 오래된 1차 캐시를 버린다.
```

가능하면 벌크 연산을 트랜잭션의 앞부분에서 실행하거나, 실행 직후 `clear()`하고 필요한 엔티티를 다시 조회한다. 벌크 연산은 엔티티 콜백, 개별 변경 감지, 메모리의 연관관계 편의 로직을 거치지 않는다는 점도 기억한다.

## Spring Data JPA에서 이 원리가 어떻게 보이는가

Spring Data JPA는 JPA 위에 저장소 추상화를 얹는다. 다음 메서드는 편리하지만 영속성 컨텍스트와 SQL 동작이 사라지는 것은 아니다.

```java
public interface MemberRepository extends JpaRepository<Member, Long> {

    Optional<Member> findByEmail(String email);

    @EntityGraph(attributePaths = "team")
    List<Member> findByStatus(MemberStatus status);

    @Query("""
        select new blog.jpa.MemberSummary(m.id, m.name, t.name)
        from Member m
        join m.team t
        where m.status = :status
        """)
    List<MemberSummary> findSummaries(MemberStatus status);
}
```

- `save()`는 새 엔티티면 보통 `persist`, 기존 엔티티로 판단하면 `merge`를 사용한다. 무조건 `save()`를 호출해야 변경이 반영되는 것은 아니다.
- 조회 메서드 이름이 간단해도 연관관계 접근에서 N+1이 생길 수 있다.
- `@Transactional(readOnly = true)`는 읽기 의도를 전달하고 프레임워크·드라이버 최적화에 도움을 줄 수 있지만, 인덱스나 쿼리 자체를 자동 최적화하지 않는다.
- 웹 계층까지 엔티티를 반환하면 지연 로딩, 순환 참조, 의도치 않은 필드 노출 문제가 생긴다.

## 실무에서 자주 틀리는 지점

### `EAGER`로 N+1을 해결하려 한다

즉시 로딩은 N+1을 없애는 보장이 아니다. JPQL이 루트 엔티티만 조회한 뒤 EAGER 관계를 별도 SQL로 채우면 여전히 추가 쿼리가 생긴다. 매핑은 `LAZY`, 조회는 페치 조인·엔티티 그래프·DTO로 명시한다.

### 엔티티에 `@Data`를 붙인다

자동 생성된 `toString`, `equals`, `hashCode`가 지연 관계를 초기화하거나 양방향 그래프를 무한 순환할 수 있다. 엔티티에는 식별자와 도메인에 맞는 메서드를 직접 설계한다.

### 양방향 관계의 역방향만 수정한다

`mappedBy` 쪽은 외래 키를 쓰지 않는다. 주인을 반드시 바꾸고, 편의 메서드로 메모리 양쪽도 일치시킨다.

### 트랜잭션 밖에서 엔티티 그래프를 탐색한다

지연 로딩 예외를 만들거나 OSIV에 의존하게 된다. 서비스 트랜잭션 안에서 필요한 범위를 조회하고 DTO로 반환한다.

### `flush()`를 커밋으로 오해한다

플러시는 SQL을 전송하지만 트랜잭션은 계속된다. 락 보유 시간과 후속 SQL 순서를 확인한다.

### 운영에서 `ddl-auto=update`를 사용한다

자동 변경은 데이터 이관, 컬럼 이름 변경, 락 영향, 롤백 전략을 알 수 없다. 스키마 마이그레이션 파일을 리뷰하고 단계적으로 배포한다.

### 쿼리 수만 보고 성능을 판단한다

한 번의 거대한 조인이 수십 번의 작은 조회보다 느릴 수도 있다. 쿼리 횟수와 함께 반환 행 수, 네트워크 전송량, 실행 계획, 인덱스, 락, 메모리 사용량을 측정한다.

## 프로덕션 체크리스트

### 모델링

- 엔티티와 값 타입을 식별자·생명주기·공유 여부로 구분했는가?
- 모든 FK에 필요한 DB 제약조건과 인덱스가 있는가?
- 다대다는 연결 엔티티로 풀었는가?
- 양방향은 실제 역방향 탐색이 필요할 때만 추가했는가?
- `cascade`와 `orphanRemoval`이 애그리거트 경계를 넘지 않는가?

### 트랜잭션과 동시성

- 서비스 유스케이스 단위로 트랜잭션 경계가 명확한가?
- `EntityManager`나 엔티티를 여러 스레드에서 공유하지 않는가?
- 동시 수정 손실이 중요한 엔티티에 `@Version`이 있는가?
- 외부 API 호출을 DB 락을 잡은 채 오래 수행하지 않는가?
- 벌크 연산 뒤 1차 캐시를 정리하는가?

### 조회와 성능

- 목록 조회의 쿼리 수를 통합 테스트로 확인했는가?
- 모든 to-one 관계에 `LAZY`를 명시했는가?
- 페치 조인, 엔티티 그래프, 배치 페치, DTO 중 목적에 맞는 방식을 선택했는가?
- 여러 컬렉션의 병렬 페치로 카테시안 곱이 생기지 않는가?
- 페이징 정렬에 고유 키가 포함되는가?
- 운영 DB의 실제 실행 계획과 인덱스를 확인했는가?

### 스키마와 운영

- 운영 DDL은 Flyway/Liquibase 등 버전 관리 도구로 배포하는가?
- SQL과 바인딩 값 로깅이 개발·테스트에만 안전하게 설정됐는가?
- 비밀번호와 개인정보가 로그에 노출되지 않는가?
- DB 방언 변경 시 페이징, 함수, 락, ID 생성 전략을 다시 검증하는가?
- ORM 버전 업그레이드 때 마이그레이션 가이드와 생성 SQL 회귀 테스트를 확인하는가?

## 2026년 최신 변경점 요약

| 항목 | 현재 알아둘 내용 |
| --- | --- |
| 패키지 | 새 프로젝트는 `jakarta.persistence`를 사용한다. |
| Jakarta Persistence 3.2 | 최소 Java 17, record 임베디드, `Instant`·`Year`, `getSingleResultOrNull()`, JPQL 집합 연산 등이 추가됐다. |
| ID 생성 | `GenerationType.UUID`를 표준으로 사용할 수 있다. |
| Hibernate ORM 7.4 | 2026-12-09 기준 최신 안정 계열은 7.4.18.Final이다. |
| 컬렉션 페치 조인 페이징 | Hibernate 7.4는 지원 DB에서 limit/offset과 함께 안전하게 처리하도록 개선됐다. 표준 이식성은 별도 고려한다. |
| Hibernate ORM 8 | Jakarta Persistence 4.0 대상 개발 버전이므로 안정판이 필요한 운영 프로젝트에는 아직 선택하지 않는다. |

최신 기능은 편리하지만 JPA의 핵심 원리는 바뀌지 않았다. 영속성 컨텍스트의 수명, 연관관계 주인, 로딩 계획, 트랜잭션 경계를 이해하면 버전이 바뀌어도 생성 SQL을 추론할 수 있다.

{{< conclusion >}}
**결론:** JPA를 잘 쓴다는 것은 엔티티에 어노테이션을 많이 붙이는 일이 아니다. **한 트랜잭션 안에서 어떤 엔티티가 관리되고, 어느 참조가 FK를 쓰며, 필요한 객체 그래프를 몇 번의 SQL로 읽을지** 명확히 설계하는 일이다. 기본 매핑은 단순하고 지연되게 유지하고, 조회 시점에는 페치 조인·엔티티 그래프·DTO로 로딩 계획을 드러내자.
{{< /conclusion >}}

## 참고 자료

- [Jakarta Persistence 3.2 사양 페이지](https://jakarta.ee/specifications/persistence/3.2/)
- [Jakarta Persistence 3.2 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html)
- [Hibernate ORM 릴리스와 호환성 표](https://hibernate.org/orm/releases/)
- [Hibernate ORM 7.4 시작 가이드](https://docs.hibernate.org/stable/orm/introduction/html_single/)
- [Hibernate ORM 7.4 Query Language Guide](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/)
- [Hibernate ORM 7.4의 새로운 기능](https://docs.hibernate.org/orm/current/whats-new/)
- [H2 Database Engine](https://www.h2database.com/html/main.html)
