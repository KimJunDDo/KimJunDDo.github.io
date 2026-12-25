---
title: "JPA 완전 정복 Part 1: 영속성 컨텍스트부터 연관관계, 값 타입, JPQL까지"
date: 2026-12-09
lastmod: 2026-12-24
draft: false
description: "Java 25와 Jakarta Persistence 3.2로 회원을 저장하고 JUnit으로 SQL을 확인합니다. 영속성 컨텍스트, 연관관계와 값 타입, N+1, Hibernate 7.4 페치 조인 페이징과 JPQL 벌크 연산을 예제로 살펴봅니다."
tags: ["JPA", "Jakarta Persistence", "Hibernate", "ORM", "Spring Data JPA", "JPQL", "Java"]
categories: ["Java"]
series: ["JPA 완전 정복"]
series_order: 1
showTableOfContents: true
---

회원 이름을 바꾸고 `find()`로 다시 읽었더니 새 이름이 나온다. 그런데 SQL 로그에는 `UPDATE`가 한 줄도 없다. 변경이 데이터베이스에 반영됐다고 봐도 될까?

같은 영속성 컨텍스트에서 조회하면 방금 수정한 자바 객체가 그대로 돌아올 수 있다. 이때 `clear()` 한 줄을 넣으면 결과가 달라진다. 이 글에서는 회원을 저장하는 작은 프로그램을 만든 뒤, 이런 차이를 JUnit 테스트와 SQL 로그로 확인한다.

- 회원 한 명을 저장할 때 식별자 발급과 `INSERT`는 언제 일어나는가?
- 팀을 옮겼는데 예전 팀의 회원 목록에 남아 있다면 어느 쪽을 고쳐야 할까?
- 주문 상품은 엔티티로, 배송지는 값 타입으로 두는 이유가 무엇일까?
- 회원이 세 명인데 팀 조회는 왜 두 번만 실행될까?
- 팀 한 개만 요청했는데 왜 모든 팀과 회원을 읽을 수 있을까?

예제 환경은 **Java 25, Jakarta Persistence 3.2, Hibernate ORM 7.4, H2**다. 먼저 스프링 컨테이너 없이 `EntityManager`를 직접 사용한다. 마지막에 같은 작업을 Spring Data JPA로 옮겨 본다.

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

ORM(Object-Relational Mapping)은 객체와 테이블을 각각의 방식으로 설계하고 그 사이의 변환을 담당한다. JPA는 자바 ORM의 **표준 API와 동작 규칙**이고, Hibernate ORM은 그 표준을 구현한다.

{{< mermaid >}}
flowchart TD
    APP["Java 애플리케이션"]
    EM["EntityManager · JPA 표준 API"]
    H["Hibernate ORM<br/>영속성 컨텍스트 관리 · SQL 생성"]
    JDBC["JDBC 드라이버"]
    DB[("관계형 데이터베이스")]

    APP --> EM --> H --> JDBC --> DB
{{< /mermaid >}}

JPA가 해결하거나 줄여 주는 일은 다음과 같다.

- `persist`, `find`, `remove` 중심의 CRUD와 변경 감지
- 상속, 연관관계, 값 타입 등 객체·관계 패러다임의 차이
- 방언(Dialect)을 통한 DB별 SQL 차이의 일부 추상화
- 1차 캐시, 쓰기 지연, JDBC 배치 같은 최적화 기반
- 엔티티를 대상으로 작성한 JPQL(Java Persistence Query Language)을 SQL로 변환하는 조회 기능

다만 JPA가 인덱스를 설계하거나 잘못된 조인을 자동으로 고쳐 주지는 않는다. 복잡한 통계 쿼리, DB 고유 기능, 대량 배치에는 네이티브 SQL, jOOQ, MyBatis, JDBC를 함께 쓰는 편이 나을 수도 있다. 중요한 것은 한 도구로 모든 문제를 해결하려 하지 않는 것이다.

## Java 25와 Jakarta Persistence 3.2로 시작하기

### 예전 예제와 달라진 점

| 항목 | JPA 2.2 예제 | 이 글의 실습 |
| --- | --- | --- |
| 자바와 빌드 | Java 8, Maven | Java 25, Gradle |
| API 패키지 | `javax.persistence` | `jakarta.persistence` |
| 구현체 | Hibernate 5.3 | Hibernate ORM 7.4 |
| 설정 | `META-INF/persistence.xml` | `PersistenceConfiguration` |
| 트랜잭션 | `begin()`, `commit()`, `rollback()` 직접 호출 | `runInTransaction()`, `callInTransaction()` |
| 동작 확인 | `main()`에서 로그 확인 | `main()`으로 시작해 JUnit으로 검증 |

JPA(Java Persistence API)의 현재 표준 명칭은 **Jakarta Persistence**다. 3.2의 최소 요구사항은 Java 17이다. XML과 직접 트랜잭션을 제어하는 API도 여전히 쓸 수 있다. 기존 코드를 옮긴다면 import뿐만 아니라 `javax.persistence.jdbc.url` 같은 표준 설정 키의 접두사도 확인하자.

### Gradle 프로젝트 구성

[Spring Initializr](https://start.spring.io/)에서 Java 25, Gradle - Groovy, Spring Data JPA, H2 Database를 선택하면 Gradle Wrapper와 의존성을 준비할 수 있다. Java 25로 Gradle을 실행하려면 9.1.0 이상이 필요하다.

아래는 빈 프로젝트에서 그대로 실행할 수 있도록 줄인 `build.gradle`이다. Initializr를 쓴다면 생성된 프로젝트의 Wrapper와 `settings.gradle`을 남기고, 생성된 애플리케이션과 컨텍스트 테스트는 제외한다. 이 실습에서는 `build.gradle`을 다음과 같이 작성한다.

```groovy
plugins {
    id 'application'
}

repositories { mavenCentral() }

java {
    toolchain { languageVersion = JavaLanguageVersion.of(25) }
}

dependencies {
    implementation platform('org.springframework.boot:spring-boot-dependencies:4.1.2')
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    runtimeOnly 'com.h2database:h2'
    testImplementation 'org.springframework.boot:spring-boot-starter-data-jpa-test'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

application { mainClass = 'blog.jpa.JpaMain' }
test { useJUnitPlatform() }
```

Spring Boot의 BOM은 함께 쓸 라이브러리 버전을 정한다. 이 구성에서 확인한 버전은 `jakarta.persistence-api` 3.2.0, `hibernate-core` 7.4.13.Final, H2 2.4.240이다. 스타터로 라이브러리를 가져와도 여기서는 `SpringApplication.run()`을 호출하지 않는다. 실제로 어느 버전이 선택됐는지는 다음 명령으로 확인한다.

```bash
./gradlew dependencies --configuration runtimeClasspath
```

### 회원과 영속성 유닛 만들기

`src/main/java/blog/jpa/` 아래에 `Member.java`, `JpaConfig.java`, `JpaMain.java`를 만든다. 처음에는 회원의 식별자와 이름만 있으면 된다.

```java
package blog.jpa;

import jakarta.persistence.*;

@Entity
@Table(name = "member")
public class Member {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "memberIds")
    @SequenceGenerator(name = "memberIds", sequenceName = "member_seq",
                       allocationSize = 50)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    protected Member() {}

    public Member(String name) { this.name = name; }

    public Long getId() { return id; }
    public String getName() { return name; }
    public void changeName(String name) { this.name = name; }
}
```

`@Entity`가 붙은 클래스가 영속성 관리 대상이다. `@Id`는 기본 키를 지정하고, `@GeneratedValue`는 키 생성을 위임한다. 이 예제에서는 H2 시퀀스에서 번호를 먼저 받아 온다.

`JpaConfig.java`에서 DB 접속 정보와 매핑할 클래스를 하나의 **영속성 유닛**으로 묶는다.

```java
package blog.jpa;

import jakarta.persistence.PersistenceConfiguration;

public class JpaConfig {
    public static PersistenceConfiguration configuration() {
        return new PersistenceConfiguration("jpa-blog")
            .managedClass(Member.class)
            .property("jakarta.persistence.jdbc.driver", "org.h2.Driver")
            .property("jakarta.persistence.jdbc.url", "jdbc:h2:mem:jpa")
            .property("jakarta.persistence.jdbc.user", "sa")
            .property("jakarta.persistence.jdbc.password", "")
            .property("jakarta.persistence.schema-generation.database.action",
                      "drop-and-create")
            .property("hibernate.show_sql", true)
            .property("hibernate.use_sql_comments", true);
    }
}
```

- `managedClass()`로 사용할 엔티티를 등록한다. 이 방식에서는 스프링이 패키지를 스캔해 주지 않는다.
- `jakarta.persistence.*`는 표준 설정이고 `hibernate.*`는 Hibernate 옵션이다. SQL 주석을 켜면 로그에서 어떤 JPQL이 어떤 SQL로 바뀌었는지 찾기 쉽다.
- Hibernate는 JDBC 메타데이터를 읽어 H2 방언을 선택한다. 방언은 시퀀스, 페이징처럼 DB마다 문법이 다른 부분을 처리한다.

**`drop-and-create`는 팩토리를 만들 때 기존 테이블을 지우고 다시 만든다.** 이 예제는 테스트 전용 인메모리 DB를 써서 H2 서버를 따로 띄울 필요가 없다. H2 콘솔과 데이터를 공유하려면 별도 실습 DB를 파일 모드(`jdbc:h2:~/jpabasic`)로 한 번 생성한 뒤 TCP 서버를 띄우고, 콘솔과 애플리케이션 모두 `jdbc:h2:tcp://localhost/~/jpabasic`으로 접속한다. 기존 데이터를 유지해야 한다면 자동 삭제 설정부터 빼야 한다.

### 회원 한 명의 저장부터 삭제까지

`JpaMain.java`에서는 저장, 수정, 삭제를 세 트랜잭션으로 나눈다. 다음 트랜잭션에는 회원의 ID만 넘긴다. 그래야 방금 변경한 객체를 그대로 보고 있는지 헷갈리지 않는다.

```java
package blog.jpa;

public class JpaMain {
    public static void main(String[] args) {
        try (var emf = JpaConfig.configuration().createEntityManagerFactory()) {
            Long id = emf.callInTransaction(em -> {
                Member member = new Member("준석");
                em.persist(member);
                System.out.println("발급된 ID = " + member.getId());
                return member.getId();
            });

            emf.runInTransaction(em -> {
                Member member = em.find(Member.class, id);
                member.changeName("준석2");
            });

            emf.runInTransaction(em -> {
                Member member = em.find(Member.class, id);
                System.out.println("다시 읽은 이름 = " + member.getName());
                em.remove(member);
            });
        }
    }
}
```

```bash
./gradlew run
```

테이블 생성 SQL과 별칭을 생략하면 다음 순서가 보인다.

```sql
-- 첫 번째 트랜잭션
select next value for member_seq;
-- 여기서 자바 콘솔에 발급된 ID가 찍힌다.
insert into member (name, id) values (?, ?);

-- 두 번째 트랜잭션
select id, name from member where id = ?;
update member set name = ? where id = ?;

-- 세 번째 트랜잭션
select id, name from member where id = ?;
delete from member where id = ?;
```

`persist()`를 호출하고 ID를 출력한 뒤에 `INSERT`가 보인다. 두 번째 트랜잭션에서는 `changeName()`만 호출했는데 `UPDATE`가 실행된다. 세 번째 트랜잭션에서 읽은 이름은 `준석2`다. 삭제 후 새 트랜잭션에서 같은 ID로 `find()`를 호출하면 `null`이 돌아온다.

### 트랜잭션 경계 읽기

결과를 돌려받을 때는 `callInTransaction()`, 반환값이 없을 때는 `runInTransaction()`을 쓴다. 위처럼 애플리케이션이 로컬 트랜잭션을 관리하는 환경에서 두 메서드는 호출마다 새 `EntityManager`를 만들고 트랜잭션을 시작한다. 람다가 정상 종료하면 커밋을 시도하고 예외가 나면 롤백한 뒤 예외를 전달한다. 어느 쪽이든 `EntityManager`는 닫힌다.

두 번째 호출에서 일어난 일을 직접 풀어 쓰면 다음과 같다. 두 방식을 한 트랜잭션에 섞어 쓰지 않는다.

```java
try (var em = emf.createEntityManager()) {
    var tx = em.getTransaction();
    try {
        tx.begin();
        Member member = em.find(Member.class, id);
        member.changeName("준석2");
        tx.commit();
    } catch (RuntimeException e) {
        if (tx.isActive()) {
            tx.rollback();
        }
        throw e;
    }
}
```

`EntityManagerFactory`는 매핑 분석 등 초기 비용이 크고 여러 스레드가 공유할 수 있다. 보통 영속성 유닛마다 하나를 만들어 애플리케이션이 끝날 때 닫는다. 직접 만든 `EntityManager`는 스레드 간에 공유하지 않는다. 세 호출 중 마지막 호출이 실패해도 이미 커밋한 앞의 두 작업은 남는다. 모두 함께 성공해야 하는 작업이라면 한 트랜잭션에 묶는다.

## 영속성 컨텍스트의 동작 원리

### 엔티티의 네 가지 상태

영속성 컨텍스트는 **한 작업 안에서 같은 엔티티를 식별하고 변경을 추적하는 공간**이다. `EntityManager`를 통해 이 공간에 접근한다. 예를 들어 `em.contains(member)`로 해당 인스턴스가 지금 관리되고 있는지 확인할 수 있다.

{{< mermaid >}}
stateDiagram-v2
    [*] --> 비영속: new
    비영속 --> 영속: persist()
    영속 --> 준영속: detach()
    영속 --> 삭제: remove()
{{< /mermaid >}}

| 상태 | 의미 | 영속성 컨텍스트 기능 |
| --- | --- | --- |
| 비영속(new/transient) | `new`로 만든 일반 객체 | 없음 |
| 영속(managed) | `persist()`했거나 조회된 객체 | 1차 캐시, 변경 감지, 지연 로딩 |
| 준영속(detached) | 한때 영속이었지만 컨텍스트에서 분리 | 변경 감지·지연 로딩 불가 |
| 삭제(removed) | 삭제를 요청한 객체 | 플러시 때 `DELETE` 실행 |

### 1차 캐시와 동일성 보장

영속성 컨텍스트는 엔티티를 대략 `(엔티티 타입, 기본 키)`로 구분해 보관한다. 아래 예제들은 서로 독립적이다. 앞의 `JpaMain`은 마지막에 회원을 삭제하므로, 조회 예제에서는 ID가 `1L`인 회원을 미리 저장해 두었다고 가정한다.

```java
Member first = em.find(Member.class, 1L);  // DB 조회 후 1차 캐시에 저장
Member second = em.find(Member.class, 1L); // 1차 캐시에서 반환

System.out.println(first == second); // true
```

같은 영속성 컨텍스트 안에서 관리 중인 엔티티를 같은 ID로 찾으면 같은 자바 인스턴스가 돌아온다. 이것이 **동일성 보장**이다. 다른 요청에서 만든 새 영속성 컨텍스트와 1차 캐시를 공유하지 않는다.

`find()` 대신 `select m from Member m where m.id = :id`를 실행하면 어떨까? Hibernate는 보통 JPQL의 조건을 DB에서 평가하므로 `SELECT`가 실행된다. 그래도 결과에 이미 관리 중인 회원이 포함되면 그 인스턴스를 돌려준다. SQL이 실행됐다는 사실만으로 기존 객체가 새 값으로 덮어써졌다고 볼 수 없다.

### 쓰기 지연과 변경 감지

Hibernate는 기본적으로 엔티티를 읽을 때 상태를 스냅샷으로 남긴다. 플러시 시점에 현재 값과 스냅샷을 비교하고, 바뀐 엔티티의 `UPDATE`를 만든다.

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
    PC-->>A: 영속 Member 반환
    A->>A: member.changeName()
    A->>PC: commit → flush
    PC->>PC: 현재 값과 스냅샷 비교
    PC->>Q: UPDATE SQL 등록
    Q->>DB: UPDATE
    A->>DB: COMMIT
{{< /mermaid >}}

변경 감지는 편리하지만 모든 수정 SQL이 최소 컬럼만 바꾸는 것은 아니다. Hibernate는 기본적으로 엔티티의 여러 컬럼을 포함한 정적 `UPDATE`를 재사용한다. `@DynamicUpdate`로 변경 컬럼만 포함할 수 있지만 SQL 종류가 늘어 문장 캐시 효율이 떨어질 수 있으므로, 큰 엔티티에서 실제 이득을 측정한 뒤 적용한다.

### JUnit으로 플러시와 초기화 구분하기

`flush()`는 지금까지의 변경을 DB에 동기화한다. `clear()`는 관리하던 엔티티를 모두 분리한다. 어느 쪽도 트랜잭션을 끝내지 않는다.

`src/test/java/blog/jpa/MemberTest.java`에 다음 테스트를 저장한다. **이름을 바꾼 뒤 플러시하지 않고** 컨텍스트를 비우면 어떤 값이 돌아올까?

```java
package blog.jpa;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class MemberTest {
    @Test
    void flushAndClear() {
        try (var emf = JpaConfig.configuration().createEntityManagerFactory()) {
            emf.runInTransaction(em -> {
                Member original = new Member("민지");
                em.persist(original);
                Long id = original.getId();
                em.flush();
                assertSame(original, em.find(Member.class, id));

                original.changeName("수진");
                em.clear();
                assertFalse(em.contains(original));

                Member reloaded = em.find(Member.class, id);
                assertNotSame(original, reloaded);
                assertEquals("민지", reloaded.getName());
            });
        }
    }
}
```

```bash
./gradlew test --tests blog.jpa.MemberTest
```

첫 번째 `find()`에서는 추가 `SELECT`가 없다. `flush()` 뒤에도 원래 객체가 관리되고 있기 때문이다. 두 번째 `find()`에서는 `SELECT`가 실행된다. `clear()` 직전의 이름 변경은 SQL로 전송되지 않았으므로 DB에는 여전히 ‘민지’가 남아 있다.

이번에는 `em.clear()` 바로 앞에도 `em.flush()`를 넣고 마지막 기대값을 ‘수진’으로 바꿔 보자. `UPDATE` 다음에 `SELECT`가 나온다. 커밋 전에 롤백하면 처음 넣은 행과 이름 변경이 모두 취소된다.

### JPQL을 실행하면 언제 플러시할까?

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

`detach(member)`는 한 객체를 분리하고, `clear()`는 관리 중인 객체를 모두 분리한다. 직접 만든 `EntityManager`를 `close()`하면 해당 영속성 컨텍스트가 종료된다. 이렇게 분리된 엔티티가 준영속 상태다. 값을 바꿔도 변경 감지가 동작하지 않고, 초기화되지 않은 지연 로딩 프록시에 접근하면 `LazyInitializationException`이 발생할 수 있다.

```java
Member detached = em.find(Member.class, 1L);
em.detach(detached);

detached.changeName("반영되지 않는 이름");
```

준영속 객체를 `merge()`에 넘기면 같은 식별자의 **영속 인스턴스에 값을 복사**하고 그 인스턴스를 반환한다. 이미 관리 중인 인스턴스가 있으면 그 객체를 사용한다. 원본은 준영속 상태로 남는다.

```java
Member managed = em.merge(detached);

System.out.println(detached == managed); // false
// 이후에는 반드시 managed를 사용해야 한다.
```

웹 요청 DTO를 엔티티로 바로 만들어 `merge()`하면 요청에 없던 필드가 `null`로 덮일 수 있다. 실무에서는 트랜잭션 안에서 엔티티를 조회하고, 허용한 필드만 명시적으로 변경하는 방식을 우선한다.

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

다른 트랜잭션이 먼저 버전을 올리거나 행을 삭제하면 조건에 맞는 행이 0개가 된다. 이때 플러시나 커밋 과정에서 `OptimisticLockException`이 발생할 수 있다. 충돌이 드문 일반 업무에서는 긴 DB 락보다 낙관적 락이 유리하다. 예외가 발생하면 사용자에게 재시도를 안내하거나, 멱등성을 보장한 범위에서 제한적으로 재시도한다.

## 엔티티와 컬럼 매핑

### `@Entity` 클래스의 기본 규칙

이식성 있는 엔티티는 다음 규칙을 지키는 편이 좋다.

- `@Entity`를 선언하고 상속 계층에 기본 키(`@Id` 또는 `@EmbeddedId`)를 매핑한다.
- `public` 또는 `protected` 기본 생성자를 둔다.
- 프록시 기반 지연 로딩을 고려해 클래스와 영속 메서드를 `final`로 만들지 않는다.
- `enum`, 인터페이스, 비정적 내부 클래스는 엔티티로 사용하지 않는다.
- 엔티티 필드에 `final`을 사용하지 않는다.
- 도메인 상태 변경은 의미 있는 메서드로 제한하고 무분별한 setter를 피한다.

Hibernate의 바이트코드 향상 기능은 일부 제약을 완화하지만, 다른 JPA 구현체로 이동할 수 있는 표준 매핑을 원하면 위 규칙을 유지하는 편이 안전하다.

### 필드 접근과 프로퍼티 접근

매핑 어노테이션을 필드에 두면 필드 접근, getter에 두면 프로퍼티 접근을 기본으로 선택한다. 앞의 `Member`처럼 `@Id`를 포함한 매핑을 필드에 모아 두면 JPA가 필드를 직접 읽고 쓴다.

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

아래는 가입 정보까지 저장하는 회원의 예다. 첫 실습과는 별개로 매핑할 필드만 발췌했다. 이후 JPQL에서 `age`, `email`, `status`를 사용하는 예제는 이 속성이 있는 모델을 가정한다. `MemberStatus`는 `ACTIVE`와 `INACTIVE`를 갖는 enum이다.

```java
@Entity
@Table(
    name = "member",
    indexes = @Index(name = "idx_member_status", columnList = "status"),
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
    private Instant createdAt = Instant.now();

    private Integer age;
    private LocalDate birthday;

    @Lob
    private String biography;

    @Transient
    private String displayLabel;
}
```

- `@Column(nullable = false, length = ...)`는 DDL 생성 정보이면서 스키마 의도를 문서화한다. 실제 운영 제약조건도 마이그레이션에 반드시 반영한다.
- enum은 순서가 바뀌면 기존 데이터 의미가 달라지는 `ORDINAL` 대신 `STRING`을 사용한다.
- 새 코드에서는 `java.util.Date`와 `@Temporal`보다 `java.time` 타입을 사용한다. Jakarta Persistence 3.2는 `Instant`와 `Year`도 기본 타입으로 지원하고 `@Temporal`은 사용 중단을 권고한다.
- 큰 문자열과 바이너리는 `@Lob`으로 매핑할 수 있지만, 실제 DB 컬럼 타입과 지연 로딩 여부를 확인한다.
- `@Transient`는 DB 매핑에서 제외한다. 자바의 `transient`와 목적이 완전히 같지는 않다.

### 자바 필드명과 실제 컬럼명

`createdAt`이라는 필드를 추가하면 DB에 `created_at`이 생길까? 순수 Hibernate의 기본 물리 이름 전략은 주어진 이름을 그대로 사용한다. DB에서 대소문자를 바꿔 표시하더라도 밑줄이 자동으로 생기지는 않는다. 기존 테이블에 맞추려면 `@Column(name = "created_at")`으로 지정한다.

프로젝트 전체에 같은 규칙을 적용하려면 다음 Hibernate 설정을 사용할 수 있다. 이후 예제에서 `configuration`은 `JpaConfig.configuration()`이 반환한 설정 객체다. 속성은 `createEntityManagerFactory()`를 호출하기 전에 추가한다.

```java
var configuration = JpaConfig.configuration();
configuration.property("hibernate.physical_naming_strategy",
    "org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl");
```

물리 이름 전략은 명시한 이름에도 적용된다. 기존 DB에 연결한다면 생성된 SQL에서 테이블명과 컬럼명을 확인한다. JPQL에서는 어느 경우든 자바 속성명인 `m.createdAt`을 쓴다.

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

### 시퀀스 할당과 JDBC 배치 구분하기

첫 예제의 `allocationSize = 50`은 식별자를 확보하는 단위다. Hibernate가 DDL을 만들면 H2에는 `create sequence member_seq start with 1 increment by 50`이 실행된다. 기존 시퀀스를 사용한다면 실제 증가 폭과 매핑이 맞는지 확인한다.

`MemberTest`에 새 `@Test` 메서드를 만들고 다음 코드로 빈 DB에 회원 세 명을 저장해 보자. 이 설정에서 Hibernate는 시퀀스 값 `1`과 `51`을 가져와 첫 회원에게 `1`을, 다음 회원들에게 `2`와 `3`을 할당한다. 처음 세 명을 저장할 때 시퀀스 조회가 두 번 보이는 이유다. 남은 번호를 쓰기 전에 애플리케이션이 종료되면 번호에 빈칸이 생길 수 있다.

```java
try (var emf = JpaConfig.configuration()
        .property("hibernate.jdbc.batch_size", 10)
        .createEntityManagerFactory()) {
    emf.runInTransaction(em -> {
        for (String name : java.util.List.of("민지", "수진", "지호")) {
            em.persist(new Member(name));
        }
    });
}
```

| 설정 | 무엇을 묶는가? |
| --- | --- |
| `@SequenceGenerator(allocationSize = 50)` | ID를 미리 확보해 시퀀스 조회 횟수를 줄인다. |
| `hibernate.jdbc.batch_size = 10` | 같은 모양의 `INSERT`나 `UPDATE`를 JDBC 배치로 실행한다. |
| `hibernate.default_batch_fetch_size = 10` | 여러 프록시나 컬렉션을 후속 `SELECT`로 함께 읽는다. |

쓰기 지연은 SQL을 실행할 시점을 늦춘다. 그 SQL을 실제로 묶어서 보내는 일은 JDBC 배치가 담당한다. `show_sql`에 `INSERT`가 세 줄 보여도 배치 여부는 알 수 없다. Hibernate는 `IDENTITY`로 생성한 키를 각 행에서 받아야 하는 경우 해당 `INSERT`를 배치 처리하지 않는다.

실습에서 배치 처리를 확인하려면 `src/test/resources/logback-test.xml`에 아래 설정을 넣고 `./gradlew test --info`로 해당 테스트를 실행한다. 회원 세 명을 저장한 테스트에서 `Executing JDBC batch (3 / 10)`이 한 번 출력됐다.

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder><pattern>%level %logger %msg%n</pattern></encoder>
    </appender>
    <logger name="org.hibernate.orm.jdbc.batch" level="TRACE"/>
    <root level="WARN"><appender-ref ref="CONSOLE"/></root>
</configuration>
```

### 스키마 자동 생성은 개발·테스트 전용이다

시작 예제의 `jakarta.persistence.schema-generation.database.action`은 표준 속성이다. 표준의 `create`는 생성만 하고 `drop-and-create`가 삭제 후 생성이다. **Hibernate 전용 `hibernate.hbm2ddl.auto`에서는 `create`의 의미가 다르다.**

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

1. 두 객체의 **다중성**은 다대일, 일대다, 일대일, 다대다 중 무엇인가?
2. 객체를 탐색할 **방향**은 한쪽인가, 양쪽인가?
3. 양방향일 때 어느 참조가 외래 키를 관리하는 **주인**인가?

테이블은 외래 키 하나로 양쪽 방향 조인이 가능하다. 객체의 양방향 관계는 실제로 `Member → Team`, `Team → Member`라는 **서로 독립적인 단방향 참조 두 개**다. 그래서 JPA는 둘 중 하나만 외래 키를 변경하도록 주인을 정한다.

### 외래 키 하나에 참조 두 개 매핑하기

첫 실습의 `Member`에 팀을 추가해 보자. 아직 팀이 없는 회원도 허용한다. 회원에서 팀으로만 이동한다면 `Member.team`에 `@ManyToOne`과 `@JoinColumn`을 붙이는 것만으로 충분하다. 여기에 팀별 회원 목록도 필요해졌다고 가정한다.

{{< mermaid >}}
erDiagram
    TEAM |o--o{ MEMBER : "members / team"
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

`Member.java` 안에 다음 필드와 메서드를 추가한다. 회원이 팀을 옮기면 이전 팀의 목록에서 빼고 새 팀의 목록에 넣는다. `changeTeam(null)`은 탈퇴다.

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "team_id")
private Team team;

public Team getTeam() { return team; }

public void changeTeam(Team next) {
    if (team == next) return;
    if (team != null) team.removeInternal(this);
    team = next;
    if (next != null) next.addInternal(this);
}
```

같은 패키지에 `Team.java`를 만든다. 외부에서는 목록을 읽기만 하고, 변경은 `Member.changeTeam()` 한 곳에서 시작하도록 한다.

```java
package blog.jpa;

import jakarta.persistence.*;
import java.util.*;

@Entity
@Table(name = "team")
public class Team {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();

    protected Team() {}
    public Team(String name) { this.name = name; }
    public Long getId() { return id; }
    public String getName() { return name; }
    public List<Member> getMembers() {
        return Collections.unmodifiableList(members);
    }

    void addInternal(Member member) { members.add(member); }
    void removeInternal(Member member) { members.remove(member); }
}
```

마지막으로 `JpaConfig`의 `.managedClass(Member.class)` 다음 줄에 `.managedClass(Team.class)`를 추가한다. 두 엔티티가 같은 영속성 유닛에 속해야 한다.

`mappedBy = "team"`은 `Member`의 **자바 필드명**을 가리킨다. 외래 키 컬럼명은 `team_id`다. `Team.members`를 추가해도 테이블 구조는 바뀌지 않는다. 그럼 두 참조가 서로 다른 팀을 가리키면 어느 쪽이 DB에 저장될까?

### 팀 이동을 메모리와 DB 양쪽에서 검증하기

아래 코드는 비어 있는 DB에서 `emf.runInTransaction`의 람다 안에 넣는다.

```java
Team api = new Team("API");
Team web = new Team("Web");
em.persist(api);
em.persist(web);

Member member = new Member("민지");
member.changeTeam(api);
em.persist(member);
em.flush(); // 최초 소속을 DB에 기록

member.changeTeam(web);
System.out.println(api.getMembers().size()); // 0
System.out.println(web.getMembers().size()); // 1

Long id = member.getId();
em.flush(); // UPDATE member ... team_id = ?
em.clear();
System.out.println(em.find(Member.class, id).getTeam().getName()); // Web
```

| 변경한 곳 | 재조회 전 자바 객체 | 플러시 후 `member.team_id` |
| --- | --- | --- |
| 역방향 목록만 변경 | 목록만 Web으로 이동 | API의 ID |
| `Member.team`만 변경 | 이미 읽은 두 팀의 목록은 그대로 | Web의 ID |
| `changeTeam(web)` 호출 | 양쪽 참조가 일치 | Web의 ID |

**외래 키를 쓰는 주인은 `Member.team`이다.** 재조회만 검사하면 두 번째 경우를 놓치고, 자바 목록만 검사하면 첫 번째 경우를 놓친다. 편의 메서드를 양쪽에서 서로 호출하면 무한 재귀가 생기므로 내부 메서드는 목록만 바꾼다.

이 방법은 목록을 다루는 비용도 있다. 기존 팀의 지연 로딩 컬렉션에서 회원을 지울 때 추가 조회가 생길 수 있다. 회원 수가 많고 목록은 검색 화면에서만 필요하다면 역방향 컬렉션을 생략하고 `where m.team = :team`으로 필요한 페이지만 조회해도 된다.

### 단방향을 우선하고 양방향은 필요할 때 추가한다

양방향 매핑은 양쪽에서 탐색할 때 편리하지만 관리할 참조가 늘어난다.

- JSON 직렬화가 `Member → Team → members → Team`으로 무한 순환한다.
- Lombok `@Data`가 연관관계를 포함한 `toString`, `equals`, `hashCode`를 만들어 지연 로딩과 재귀를 일으킨다.
- 도메인 경계가 흐려지고 어느 쪽에서 관계를 바꿔야 하는지 모호해진다.

엔티티를 API 응답으로 직접 노출하지 말고 DTO로 변환한다. Lombok을 사용하더라도 엔티티에는 `@Data`를 피하고, 필요한 getter와 도메인 메서드만 만든다.

### 일대다 단방향보다 다대일을 선택한다

같은 관계를 `Member.team` 없이 `Team.members` 하나로 매핑해 보자. `@JoinColumn`을 지정하면 외래 키는 여전히 다(N) 쪽 테이블에 있지만, 일(1) 쪽 컬렉션이 그 값을 관리한다. Hibernate가 회원을 먼저 저장한 다음 `team_id`를 채우는 `UPDATE`를 추가로 실행할 수 있다.

```java
// 가능하지만 일반적으로 권장하지 않는다.
@OneToMany
@JoinColumn(name = "team_id")
private List<Member> members = new ArrayList<>();
```

이 단방향 매핑에서 `@JoinColumn`까지 생략하면 기본적으로 별도 조인 테이블을 사용한다. 의도한 스키마가 `member.team_id` 하나라면 `Member.team`을 주인으로 두는 편이 단순하다.

### 일대일 관계

일대일은 외래 키를 어느 테이블에 둘지 먼저 결정한다. 주 객체가 대상 객체를 자주 탐색하고 관계가 미래에도 일대일이라면 주 테이블에 외래 키를 두는 방식이 단순하다.

```java
@OneToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "profile_id", nullable = false, unique = true)
private Profile profile;
```

`member.profile_id`에 `UNIQUE`를 두면 두 회원이 같은 프로필을 참조할 수 없다. 반대로 `profile.member_id`에 외래 키를 뒀다면 `Profile.member`가 주인이다. 이때 회원에서 프로필을 탐색하려면 `Member.profile`에 `@OneToOne(mappedBy = "member", fetch = FetchType.LAZY)`를 지정한다.

대상 테이블에 외래 키가 있는 역방향 일대일은 프록시만으로 존재 여부를 알기 어려워 구현체가 즉시 조회할 수 있다. 지연 로딩이 중요한 관계라면 SQL을 확인하고, 필요하면 공유 기본 키 `@MapsId`나 모델 변경도 검토한다.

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

    @Column(name = "order_price", nullable = false, precision = 19, scale = 2)
    private BigDecimal orderPrice;

    void assignOrder(PurchaseOrder order) { this.order = order; }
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

주문 가격은 주문 시점의 상품 가격을 복사해 보관한다. 나중에 상품의 판매가가 올라도 과거 주문 금액은 바뀌면 안 된다. 위의 복합 유니크 제약은 주문 한 건에 같은 상품을 한 줄로 합치는 규칙이다. 옵션별로 나눠 담는다면 제약에 옵션도 반영해야 한다.

### 영속성 전이와 고아 객체 제거

`PurchaseOrder`가 주문 항목의 생명주기를 관리한다고 하자. 외래 키 `order_item.order_id`를 쓰는 쪽은 여전히 `OrderItem.order`다.

```java
// PurchaseOrder 내부
@OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST,
           orphanRemoval = true)
private List<OrderItem> orderItems = new ArrayList<>();

public void addItem(OrderItem item) {
    orderItems.add(item);
    item.assignOrder(this);
}

public void removeItem(OrderItem item) {
    if (orderItems.remove(item)) {
        item.assignOrder(null);
    }
}
```

| 동작 | 적용되는 규칙 |
| --- | --- |
| 새 주문에 항목을 넣고 `persist(order)` | `PERSIST`가 새 항목까지 저장한다. |
| 이미 저장된 주문에서 관리 중인 항목 한 개를 제거 | `orphanRemoval`이 플러시 때 해당 항목을 삭제한다. |
| `remove(order)`로 주문 자체를 삭제 | `orphanRemoval = true`이면 자식 삭제도 전파된다. `REMOVE`를 따로 붙일 필요가 없다. |
| 주문 상태만 `CANCELED`로 변경 | 상태를 바꿔도 항목은 그대로 남는다. |

`cascade = REMOVE`만 쓰면 부모를 삭제할 때만 삭제가 전파된다. 목록에서 항목만 빼는 작업에는 적용되지 않는다. `orphanRemoval`은 `@OneToOne`과 `@OneToMany`에서 한 부모에게만 속하는 자식에 사용한다. 다른 주문도 참조하는 `Product`까지 연쇄 삭제하면 안 된다.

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

    public String getAuthor() { return author; }
}
```

책 한 권을 저장하면 공통 정보와 책 전용 정보가 같은 ID로 나뉘어 들어간다. `@DiscriminatorColumn`은 상품 종류를 적을 컬럼을, `@DiscriminatorValue`는 책에 쓸 값을 정한다. 매핑에 따른 SQL을 단순화하면 다음과 같다.

```sql
insert into product (id, name, price, product_type) values (10, 'JPA 입문', 20000, 'BOOK');
insert into book (id, author, isbn) values (10, '김작가', '1234');
```

`Book`을 조회할 때는 `product.id = book.id`로 두 테이블을 조인한다. 부모 타입으로 조회하면 Hibernate는 하위 타입에 맞는 객체를 만든다.

```java
Product product = em.find(Product.class, productId);

if (product instanceof Book book) {
    System.out.println(book.getAuthor());
}
```

상속 계층이 작고 조회가 압도적으로 많으면 단일 테이블 전략이 더 나을 수 있다. 실제 데이터 분포, 쿼리 패턴, 무결성 조건을 기준으로 선택한다. 구현 클래스별 테이블 전략은 부모 타입 FK와 다형성 조회가 어려워 일반적인 업무 시스템에서는 거의 선택하지 않는다.

### `@MappedSuperclass`로 공통 컬럼 공유하기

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

`Member extends BaseEntity`와 `Team extends BaseEntity`로 선언하면 각 테이블에 등록·수정 시각 컬럼이 생긴다. 앞에서 `Member`에 직접 선언한 `createdAt`은 중복되므로 제거한다. `select p from Product p`는 가능하지만 `select b from BaseEntity b`는 실행할 수 없다.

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

public Address getHomeAddress() { return homeAddress; }
```

`record`는 각 구성 요소의 참조를 고정하고 값 기반 `equals()`와 `hashCode()`를 제공한다. 여기서는 구성 요소가 모두 불변인 `String`이라 주소 전체도 불변이다. 가변 리스트를 담는다면 방어적 복사도 필요하다. 일반 클래스로 만든다면 모든 필드를 생성자에서 받고 setter를 제거하며 `equals()`와 `hashCode()`를 값 기준으로 구현한다.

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

### 배송 당시의 주소를 어떻게 보존할까?

회원이 이사해도 이미 발송한 주문의 배송지가 바뀌면 안 된다. 회원과 배송이 가변 주소 객체 하나를 공유하면 `setCity()` 호출 한 번에 양쪽 도시가 바뀐다. 위의 불변 `Address`를 쓰면 배송지에는 주문 당시의 값을 남겨 두고 회원의 주소만 교체할 수 있다.

```java
Address home = new Address("서울", "한강로", "04300");
Address shippedTo = new Address("서울", "한강로", "04300");
System.out.println(home == shippedTo);      // false
System.out.println(home.equals(shippedTo)); // true

member.moveTo(home);
member.moveTo(new Address("부산", "중앙대로", "48000"));
System.out.println(member.getHomeAddress().city()); // 부산
System.out.println(shippedTo.city());               // 서울
```

같은 주소인지 비교할 때는 `equals()`를 쓴다. `HashSet`에서 같은 값으로 원소를 찾거나 삭제하려면 `hashCode()`도 같은 기준을 따라야 한다. 반면 주문 항목의 수량이 바뀌어도 그 항목은 같은 주문 항목이다. 이처럼 변경 전후를 한 대상으로 추적해야 할 때 식별자가 필요하다.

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

예를 들어 회원의 태그 하나를 바꾸려면 `tags.remove("입문")`과 `tags.add("실전")`을 호출한다. `Set<String>`에서는 회원 ID와 태그로 한 행을 구별할 수 있다. 반면 순서 컬럼 없이 같은 주소가 중복될 수 있는 `List<Address>`에서는 어느 행이 바뀌었는지 구별하기 어렵다. `@ElementCollection`의 기본 로딩은 `LAZY`이며, 별도의 `persist()` 없이 소유자와 함께 저장·삭제된다.

배송지 이력에서 ‘지난달 등록한 주소 한 건’만 수정하고 싶다면 `AddressHistory`에 ID와 등록일을 두고 그 안에 `Address`를 임베드한다. 주소라는 값과 이력 한 건의 생명주기를 분리할 수 있다.

다음 중 하나라면 값 컬렉션 대신 별도 엔티티와 `@OneToMany`를 고려한다.

- 컬렉션 원소가 많다.
- 원소 하나를 자주 수정하거나 독립적으로 검색한다.
- 원소의 변경 이력이나 생성 시각을 추적한다.
- 다른 엔티티가 같은 원소를 참조한다.
- 고유 식별자와 낙관적 락이 필요하다.

## 프록시, 지연 로딩과 조회 성능

### `find()`와 `getReference()`

`find()`는 엔티티의 상태를 조회하고 행이 없으면 `null`을 반환한다. `getReference()`는 식별자로 참조를 얻는다. 현재 컨텍스트에 해당 엔티티가 있으면 이미 관리 중인 객체를 돌려줄 수 있다. 없으면 Hibernate는 보통 프록시를 만들고 상태가 필요할 때 조회한다.

저장해 둔 회원의 ID로 새 영속성 컨텍스트에서 실행해 보자. `PersistenceUnitUtil`의 `isLoaded()`로 초기화 여부를 확인하고 Jakarta Persistence 3.2의 `load()`로 직접 초기화할 수 있다.

```java
var util = emf.getPersistenceUnitUtil();
Member ref = em.getReference(Member.class, memberId);
System.out.println(util.isLoaded(ref));                 // 이 환경에서는 false
util.load(ref);                                         // SELECT
System.out.println(util.isLoaded(ref));                 // true
System.out.println(util.getClass(ref) == Member.class); // true
System.out.println(util.isInstance(ref, Member.class)); // true
System.out.println(ref == em.find(Member.class, memberId)); // true
```

초기화 후에도 처음 받은 참조는 그대로다. `ref.getClass()`는 프록시 구현 클래스를 반환할 수 있다. 실제 엔티티 타입을 판단하는 `util.getClass()`와 `util.isInstance()`는 상속 관계 등에 따라 초기화를 유발할 수 있으므로 로딩 여부는 `isLoaded()`로 따로 확인한다.

직접 `load()`를 호출하지 않고 `getName()`을 처음 호출했을 때도 비슷한 과정이 일어난다.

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

### 외래 키만 필요한 경우

주문한 상품 ID를 이미 알고 있고 상품 상태를 읽을 필요가 없다면 `Product product = em.getReference(Product.class, productId)`처럼 참조를 얻어 외래 키를 설정할 수 있다. 다형성 매핑이나 연관관계 편의 메서드가 상품 상태를 읽으면 실제 조회가 발생할 수 있다.

`getReference()`는 존재 여부를 확인하는 용도로 쓰기 어렵다. 없는 ID일 때 실제 상태를 읽는 순간 `EntityNotFoundException`이 나거나 저장 시 외래 키 제약이 실패할 수 있다. 주문 전에 판매 가능 여부를 검사한다면 상품을 조회해 검증하는 편이 맞다.

### 연관관계의 기본 로딩 시점

Jakarta Persistence 3.2에서 `EAGER`는 즉시 로딩 요구사항이고 `LAZY`는 구현체에 주는 힌트다. 즉시 로딩을 지정해도 조인 한 번으로 가져온다는 보장은 없다.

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

특히 JPQL로 회원을 조회하고 팀을 즉시 로딩하면 회원 목록을 가져온 뒤 팀을 별도 SQL로 채울 수 있다. 지연 로딩으로 매핑하고 각 화면에서 어디까지 읽어야 하는지 정해 보자.

### N+1을 재현하는 테스트

API 팀에 두 명, Web 팀에 한 명, QA 팀에 0명이 있다. 회원 세 명의 팀 이름을 출력할 때 `SELECT`는 몇 번 실행될까? `MemberTest`와 같은 폴더에 `TeamQueryTest.java`를 만든다.

```java
package blog.jpa;

import jakarta.persistence.EntityManagerFactory;
import org.junit.jupiter.api.*;
import java.util.List;
import static org.junit.jupiter.api.Assertions.*;

class TeamQueryTest {
    EntityManagerFactory emf;

    @BeforeEach
    void setUp() {
        emf = JpaConfig.configuration().createEntityManagerFactory();
        emf.runInTransaction(em -> {
            Team api = new Team("API");
            Team web = new Team("Web");
            em.persist(api);
            em.persist(web);
            em.persist(new Team("QA"));
            for (String name : List.of("민지", "수진", "지호")) {
                Member m = new Member(name);
                m.changeTeam(name.equals("지호") ? web : api);
                em.persist(m);
            }
        });
    }

    @AfterEach
    void close() { emf.close(); }

    @Test
    void teamNames() {
        emf.runInTransaction(em -> {
            var members = em.createQuery(
                "select m from Member m order by m.id", Member.class
            ).getResultList();
            var names = members.stream().map(m -> m.getTeam().getName()).toList();
            assertEquals(List.of("API", "API", "Web"), names);
        });
    }
}
```

```bash
./gradlew test --tests blog.jpa.TeamQueryTest --info
```

`@BeforeEach`와 테스트가 서로 다른 `EntityManager`를 쓴다는 점이 중요하다. 데이터를 넣은 컨텍스트를 재사용하면 팀이 이미 1차 캐시에 있어서 추가 조회가 보이지 않을 수 있다. 배치 페치를 설정하지 않은 위 예제에서 데이터 준비가 끝난 뒤 나온 SQL을 간추리면 다음과 같다.

```sql
select id, name, team_id from member order by id;
select id, name from team where id = ?; -- API
select id, name from team where id = ?; -- Web
```

**총 세 번**이다. 첫 회원이 API 팀을 읽으면 두 번째 회원은 같은 팀 인스턴스를 재사용한다. QA 팀을 참조하는 회원은 없으니 QA는 읽지 않는다. 이 조건에서 추가 조회 횟수는 처음 접근한 서로 다른 팀 수다. 회원마다 팀이 다르면 최대 `1 + N`번이 된다.

### 해결 1. 페치 조인

테스트의 JPQL 한 줄만 바꿔서 다시 실행한다.

```jpql
select m from Member m left join fetch m.team order by m.id
```

```sql
select m.id, m.name, t.id, t.name
from member m left join team t on t.id = m.team_id
order by m.id;
```

같은 세 이름을 얻는데 이번에는 `SELECT`가 한 번이다. `left join`은 팀이 없는 회원도 남긴다. 그런 데이터까지 넣어 테스트한다면 `getName()`을 호출하기 전에 `getTeam()`이 `null`인지 확인한다.

반대로 팀에서 회원 목록을 페치하면 행 수가 늘어난다.

```jpql
select t from Team t left join fetch t.members order by t.id
```

| SQL 결과 행 | 회원 | 반환되는 팀의 회원 수 |
| --- | --- | --- |
| API | 민지 | 2 |
| API | 수진 | 위와 같은 팀 |
| Web | 지호 | 1 |
| QA | `NULL` | 0 |

DB가 네 행을 보내도 Hibernate 6 이상에서는 페치 조인으로 중복된 루트 엔티티를 결과 목록에서 정리해 팀 세 개를 돌려준다. 이 중복을 없애기 위해 `distinct`를 추가할 필요는 없다. 스칼라 값인 팀 이름의 중복을 없애는 `select distinct t.name`은 여전히 의미가 있다.

여러 컬렉션을 병렬로 페치하면 한 팀의 회원 10명과 공지 5건이 최대 50행으로 부풀 수 있다. Hibernate에서 순서 인덱스가 없는 두 bag 컬렉션을 동시에 페치하면 `MultipleBagFetchException`도 발생할 수 있다. `Set`으로 바꿔도 행 수는 줄지 않는다.

### 해결 2. 엔티티 그래프

JPQL을 바꾸지 않고 특정 조회의 로딩 그래프를 지정할 수 있다.

```java
EntityGraph<Member> graph = em.createEntityGraph(Member.class);
graph.addAttributeNodes("team");

List<Member> members = em.createQuery(
        "select m from Member m order by m.id", Member.class
    )
    .setHint("jakarta.persistence.fetchgraph", graph)
    .getResultList();
```

정적 `@NamedEntityGraph`로 재사용할 수도 있다. 그래프가 SQL 조인 한 번을 반드시 보장하는 것은 아니므로 실제 SQL과 쿼리 수를 테스트한다.

### 해결 3. 배치 페치

조인으로 결과 행이 지나치게 늘어나는 컬렉션이나 프록시는 ID를 묶어 후속 조회할 수 있다.

```java
// JpaConfig에서 팩토리를 만들기 전에 추가
configuration.property("hibernate.default_batch_fetch_size", 100);
```

```sql
SELECT ... FROM team WHERE id IN (?, ?, ?, ...);
```

`100`은 한 번에 읽을 대상 수의 상한이다. Hibernate는 같은 컨텍스트에서 초기화를 기다리는 같은 종류의 프록시나 컬렉션을 모아 조회한다. 특정 컬렉션만 조정하려면 `Team.members` 필드에 Hibernate의 `@BatchSize(size = 100)`을 붙일 수 있다. DB 방언에 따라 실제 SQL은 `IN` 대신 배열 파라미터를 쓰기도 한다.

### 컬렉션 페치 조인과 페이징

‘팀 한 개와 소속 회원 전원’을 보여 주는 화면을 생각해 보자. 앞에서 본 네 행의 SQL 결과에 그대로 `limit 1`을 걸면 API 팀의 회원 한 명이 누락된다. **어떤 팀을 한 페이지에 넣을지 먼저 결정**해야 한다.

Jakarta Persistence 3.2는 컬렉션 페치 조인에 `setFirstResult()`나 `setMaxResults()`를 적용한 결과를 정의하지 않는다. Hibernate 7.4는 DB가 서브쿼리 안에서 행 수 제한을 지원하고 루트 엔티티를 먼저 페이징할 수 있으면 다음처럼 처리한다.

```java
var page = em.createQuery("""
        select t from Team t
        left join fetch t.members
        order by t.id
        """, Team.class)
    .setFirstResult(0)
    .setMaxResults(1)
    .getResultList();

System.out.println(page.size());                         // 1
System.out.println(page.getFirst().getMembers().size()); // 2
```

H2에서 나온 SQL의 별칭과 컬럼을 정리했다. 서브쿼리가 API 팀 한 건을 고르고, 바깥 조인이 그 팀의 회원 두 명을 모두 읽는다.

```sql
select t.id, t.name, m.id, m.name
from (
    select id, name from team
    order by id offset ? rows fetch first ? rows only
) t
left join member m on m.team_id = t.id
order by t.id;
```

#### 회원 이름으로 정렬하면 어떻게 될까?

아래는 차이를 재현하기 위한 **Hibernate 전용 HQL**이다. 표준 JPQL의 페치 조인 대상에는 별칭을 줄 수 없다. 위 예제의 쿼리 문자열만 바꾸고 동일하게 `setMaxResults(1)`을 적용한다.

```jpql
select t from Team t left join fetch t.members m order by m.name
```

회원 이름을 알아야 정렬할 수 있으므로 팀 테이블만 읽어서 순서를 정할 수 없다. 같은 H2와 Hibernate 7.4.13.Final에서 다음 차이가 났다.

| 정렬 기준 | SQL의 행 수 제한 | 한 팀을 반환하기 위해 읽은 행 |
| --- | --- | --- |
| `order by t.id` | 팀 서브쿼리에 적용 | API 팀의 두 행 |
| `order by m.name` | 없음 | 전체 네 행 |

두 번째 쿼리는 `HHH90003004` 경고와 함께 전체 결과를 읽어 메모리에서 잘랐다. **반환된 리스트의 크기만 검사하면 이 차이를 놓친다.** 테스트에서 이를 예외로 감지하려면 팩토리를 만들기 전에 다음 옵션을 켠다.

```java
configuration.property(
    "hibernate.query.fail_on_pagination_over_collection_fetch", true);
```

#### 페이지 단위를 먼저 정한다

회원 목록이 목적이면 `Member`를 루트로 삼아 `m.team`을 페치하고 페이징한다. 팀 목록이라면 팀만 페이징한 뒤 배치 페치로 회원을 읽거나, 아래처럼 팀 ID 조회와 컬렉션 조회를 분리할 수 있다.

```java
List<Long> ids = em.createQuery(
        "select t.id from Team t order by t.id", Long.class)
    .setFirstResult(0)
    .setMaxResults(20)
    .getResultList();

List<Team> teams = ids.isEmpty() ? List.of() : em.createQuery("""
        select distinct t from Team t
        left join fetch t.members
        where t.id in :ids
        order by t.id
        """, Team.class)
    .setParameter("ids", ids)
    .getResultList();
```

빈 페이지에서는 두 번째 쿼리를 건너뛴다. `IN`은 전달한 ID의 순서를 보장하지 않으므로 양쪽에 같은 정렬 기준을 사용했다. 팀을 회원 이름순으로 보여 줘야 한다면 ‘팀별 첫 번째 이름’처럼 팀당 하나의 기준을 먼저 정의하고, 첫 쿼리에서 `min(m.name)`과 팀 ID로 순서를 결정한다. 회원이 없는 팀의 위치도 함께 정한다.

### 트랜잭션 밖 지연 로딩과 OSIV

영속성 컨텍스트가 닫힌 뒤 컨트롤러나 JSON 직렬화기가 아직 초기화하지 않은 연관관계에 접근하면 Hibernate의 `LazyInitializationException`이 발생할 수 있다. 이를 숨기려고 Open Session in View(OSIV)를 켜 두면 화면 렌더링 중에도 DB 커넥션과 예측하기 어려운 SQL이 발생할 수 있다.

권장 흐름은 다음과 같다.

1. 서비스 트랜잭션 안에서 필요한 데이터를 조회한다.
2. 페치 조인, 엔티티 그래프 또는 DTO 프로젝션으로 로딩 범위를 명시한다.
3. 트랜잭션 안에서 응답 DTO로 변환한다.
4. 웹 계층에는 엔티티가 아니라 DTO를 반환한다.

## JPQL로 객체 모델 조회하기

### 조회 기술을 목적에 맞게 고른다

기본 키로 회원을 찾을 때와 팀별 회원 통계를 낼 때는 필요한 도구가 다르다. Hibernate의 HQL(Hibernate Query Language)은 표준 JPQL에 구현체 전용 문법을 더한 쿼리 언어다.

| 방법 | 적합한 상황 | 주의점 |
| --- | --- | --- |
| `find()`와 객체 그래프 탐색 | 기본 키 단건 조회, 이미 로딩된 연관 객체 탐색 | 목록에서 무계획하게 탐색하면 N+1이 생긴다. |
| JPQL/HQL | 엔티티 중심의 정적 쿼리, 페치 조인 | 문자열 쿼리의 리팩터링 안전성이 낮다. HQL 확장은 이식성을 확인한다. |
| Criteria API | 표준 API만으로 동적 쿼리를 조립해야 할 때 | 타입 안전하지만 코드가 장황해지기 쉽다. |
| QueryDSL | 복잡한 동적 조건과 타입 안전 쿼리 | 별도 의존성과 Q 타입 생성 설정이 필요하다. |
| 네이티브 SQL | DB 고유 함수, CTE, 윈도 함수, 튜닝된 SQL | DB 종속성과 결과 매핑 비용이 생긴다. |
| JDBC·jOOQ·MyBatis | 대량 배치, SQL 중심 리포트, 정교한 DB 기능 | JPA와 함께 쓸 때 flush와 트랜잭션 연결을 맞춘다. |

### 같은 트랜잭션에서 JDBC가 새 회원을 못 찾는 이유

`em.createNativeQuery()`는 SQL을 직접 쓰더라도 JPA가 실행을 관리한다. 반면 JDBC에 직접 전달한 SQL은 Hibernate가 어떤 테이블을 읽는지 알 수 없다. Jakarta Persistence 3.2의 `runWithConnection()`으로 같은 트랜잭션의 커넥션을 사용해 확인해 보자.

```java
Member member = new Member("지민");
em.persist(member);
// 두 번째 실행에서는 여기서 em.flush()를 호출한다.

em.runWithConnection((java.sql.Connection connection) -> {
    try (var ps = connection.prepareStatement(
            "select count(*) from member where id = ?")) {
        ps.setLong(1, member.getId());
        try (var rs = ps.executeQuery()) {
            rs.next();
            System.out.println(rs.getInt(1));
        }
    }
});
```

첫 실습의 시퀀스 매핑에서 결과는 플러시 전 `0`, 플러시 후 `1`이었다. ID가 있어도 `INSERT`가 아직 실행되지 않았기 때문이다. `IDENTITY`처럼 저장 시점에 이미 `INSERT`가 실행된 경우에는 결과가 달라진다.

직접 만든 문장과 결과 집합만 닫고, 전달받은 커넥션의 종료와 커밋은 JPA에 맡긴다. 반대로 JDBC로 변경한 값은 기존 영속 객체에 자동 반영되지 않는다. 보존할 변경을 먼저 플러시하고, JDBC 작업 후 `refresh()`로 특정 객체를 다시 읽거나 `clear()` 후 재조회한다.

### JPQL과 SQL의 차이

JPQL에는 **엔티티 이름과 속성 이름**을 쓴다. 실행 시 Hibernate가 DB 방언에 맞는 SQL로 변환한다.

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

`em.createQuery(jpql, Member.class)`의 반환 타입은 `TypedQuery<Member>`다. 두 번째 인자를 생략하면 `Query`를 반환하므로 결과 타입을 직접 확인해야 한다.

| 메서드 | 0건 | 1건 | 여러 건 |
| --- | --- | --- | --- |
| `getResultList()` | 빈 리스트 | 원소 한 개의 리스트 | 전체 리스트 |
| `getSingleResult()` | `NoResultException` | 결과 한 개 | `NonUniqueResultException` |
| `getSingleResultOrNull()` | `null` | 결과 한 개 | `NonUniqueResultException` |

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

`select`에 무엇을 쓰느냐에 따라 결과가 달라진다. 예를 들어 다음 조회를 같은 트랜잭션 안에서 실행한다고 하자.

| 선택한 값 | 결과 | 변경 감지 |
| --- | --- | --- |
| `select m from Member m` | 회원 엔티티 | 적용 |
| `select m.homeAddress from Member m` | 임베디드 주소 | 결과 자체는 관리하지 않음 |
| `select m.name from Member m` | 문자열 | 적용되지 않음 |
| `select m.id, m.name from Member m` | 기본적으로 행마다 `Object[]` | 두 스칼라 값 모두 관리하지 않음 |

목록에 ID, 회원 이름, 팀 이름만 필요하면 이 세 값으로 DTO를 만든다. 아래 레코드는 `blog.jpa` 패키지에 둔다.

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

표준 JPQL 생성자 표현식은 DTO의 전체 패키지명과 생성자 인자 순서·타입이 필요하다. Hibernate에서는 `select m.id, m.name, t.name`과 결과 타입 `MemberSummary.class`만 지정해도 맞는 생성자를 호출할 수 있다. 이 방식은 구현체 확장이다. 어느 쪽이든 내부 조인을 쓰면 팀이 없는 회원은 제외된다.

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

### 회원이 0명인 팀도 집계하기

앞의 세 팀에서 이름이 ‘진’으로 끝나는 회원 수를 세어 보자. 한 명도 없으면 0을 표시해야 한다.

```java
var rows = em.createQuery("""
        select t.name, count(m)
        from Team t left join t.members m on m.name like :pattern
        group by t.id, t.name
        order by t.id
        """, Object[].class)
    .setParameter("pattern", "%진")
    .getResultList();
```

| 팀 | 이름 조건을 `ON`에 둔 경우 | 같은 조건을 `WHERE`로 옮긴 경우 |
| --- | --- | --- |
| API | 1 (수진) | 1 |
| Web | 0 | 결과에서 제외 |
| QA | 0 | 결과에서 제외 |

`ON`은 어떤 회원을 연결할지 정한다. `LEFT JOIN`이 왼쪽 팀을 보존하고 `count(m)`은 연결된 회원만 센다. `WHERE`는 조인이 끝난 행을 거르므로 이름 조건을 만족하지 않는 팀이 사라진다. 집계 이후 회원 수가 한 명 이상인 그룹만 남기려면 `group by` 뒤에 `having count(m) >= 1`을 둔다. `count`의 결과는 `Long`이다.

Jakarta Persistence 3.2부터는 매핑된 경로 대신 엔티티를 직접 조인하는 `left join Member m on m.team = t`도 표준 문법이다. `Team.members`가 없어도 쓸 수 있다.

### 엔티티를 파라미터로 넘기면 어떤 SQL이 나올까?

```java
Team team = em.getReference(Team.class, teamId);
Long count = em.createQuery(
        "select count(m) from Member m where m.team = :team", Long.class)
    .setParameter("team", team)
    .getSingleResult();
```

팀을 통째로 비교하는 것처럼 보여도 SQL은 `where member.team_id = ?`로 번역된다. 이 매핑에서는 `m.team.id`만 읽어도 회원 테이블의 외래 키를 사용할 수 있다. 반면 `m.team.name`은 팀 테이블에 있는 값이라 조인이 필요하다.

### 조건에 맞는 팀의 회원 전체 불러오기

‘민지가 있는 팀과 그 팀의 **모든 회원**’을 조회한다고 해 보자. HQL에서 페치 조인 대상에 별칭을 붙여 `where m.name = :name`으로 거르면, API 팀의 회원 목록에 민지만 들어가고 수진은 빠질 수 있다. 일부만 읽은 컬렉션이 초기화된 것으로 처리되는 것이 문제다.

```jpql
select t from Team t
left join fetch t.members
where exists (
    select m.id from Member m
    where m.team = t and m.name = :name
)
```

`exists`는 팀을 선택하고 바깥쪽 페치 조인은 그 팀의 회원 전체를 채운다. 위 테스트에서 `:name`에 ‘민지’를 넣으면 API 팀 한 개와 회원 두 명이 나온다. 이름이 일치하는 회원 행만 필요할 때는 일반 조인과 DTO 조회가 적합하다.

### 일반 조인과 페치 조인 구별하기

```jpql
select m from Member m join m.team t where t.name = :teamName
```

일반 조인은 팀 이름으로 회원을 고르는 데 쓰였다. 이 조회만으로는 `m.team`이 초기화됐다고 보장할 수 없다. 같은 조건에서 팀도 함께 읽어야 한다면 페치 조인을 사용한다.

```jpql
select m from Member m join fetch m.team where m.team.name = :teamName
```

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

`setFirstResult()`는 0부터 센다. 위 코드는 앞의 40건을 건너뛰고 최대 20건을 받는다. H2에서는 `offset ? rows fetch first ? rows only`처럼 번역된다.

정렬 기준이 유일하지 않으면 페이지 사이에 중복·누락이 생길 수 있다. `order by createdAt desc, id desc`처럼 마지막에 고유 키를 포함한다. 뒤 페이지로 갈수록 느려지는 offset 방식 대신 마지막 조회 키를 조건으로 넘기는 keyset pagination도 고려한다.

### 조건식과 함수로 화면에 표시할 값 만들기

팀이 없는 회원과 팀 이름이 빈 문자열인 회원을 모두 ‘미배정’으로 표시해 보자. `left join`을 써야 팀이 없는 회원도 결과에 남는다.

```jpql
select m.name,
       coalesce(nullif(t.name, ''), '미배정'),
       case when t.id is null then '팀 선택' else '팀 변경' end
from Member m left join m.team t
order by m.id
```

`nullif`는 두 값이 같으면 `null`을 반환한다. `coalesce`는 앞에서부터 첫 번째로 `null`이 아닌 값을 선택한다. 이름이 비어 있어도 실제 팀이 연결돼 있다면 `case`의 결과는 ‘팀 변경’이다. 표시 이름과 소속 여부를 따로 판단해야 하는 이유다.

회원 목록을 전부 읽지 않고 팀별 회원 수만 보고 싶다면 `select t.name, size(t.members) from Team t`도 가능하다. 기간별·상태별 조건이 필요하다면 앞의 `left join ... on`과 `group by`로 집계하는 편이 명확하다.

### 서브쿼리와 Jakarta Persistence 3.2의 JPQL

표준 JPQL에서 서브쿼리를 쓸 수 있는 절은 `WHERE`와 `HAVING`이다. 다음 쿼리는 전체 평균 나이보다 나이가 많은 회원을 찾는다.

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
select m.name from Member m
union
select t.name from Team t
```

`union`은 회원 이름과 팀 이름을 합친 뒤 중복을 제거한다. 중복까지 보존하려면 `union all`을 쓴다. 각 쿼리의 결과 열 수와 해당 위치의 타입이 맞아야 한다.

날짜에서 연도를 꺼내는 `extract(year from m.createdAt)`처럼 표준 함수로 해결되는지 먼저 확인한다. DB 고유 함수가 필요하면 `function('함수명', ...)`을 사용하고 Hibernate에 반환 타입이나 변환 규칙까지 알려야 한다면 `FunctionContributor`로 등록할 수 있다.

### 다형성 쿼리

앞의 `Product`에 `Book`과 `Movie` 등 여러 하위 타입이 있다고 하자. `type()`으로 조회 대상을 제한하고 `treat()`으로 하위 타입 속성에 접근할 수 있다.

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

### 벌크 연산 직후 예전 값이 보이는 이유

여러 회원의 이름을 한꺼번에 바꾸려면 건마다 엔티티를 조회하는 대신 `update Member m set ... where ...`를 실행할 수 있다. 동작 차이를 분명히 보려고 앞의 `TeamQueryTest`에서 ‘민지’ 한 명만 대상으로 실험해 보자.

```java
Member before = em.createQuery(
        "select m from Member m where m.name = :name", Member.class)
    .setParameter("name", "민지")
    .getSingleResult();
Long id = before.getId();

em.flush(); // 이 시점까지의 변경을 보존한다.
int changed = em.createQuery("""
        update Member m set m.name = :name where m.id = :id
        """)
    .setParameter("name", "지민")
    .setParameter("id", id)
    .executeUpdate();

System.out.println(changed);                            // 1
System.out.println(em.find(Member.class, id).getName()); // 민지
em.clear();
System.out.println(em.find(Member.class, id).getName()); // 지민
```

`executeUpdate()`는 영향받은 엔티티 수를 반환한다. 조건에 맞는 행이 한 건이라도 벌크 연산은 DB를 직접 수정한다. `find()`는 이미 관리 중인 `before`를 돌려주므로 첫 조회에는 예전 이름이 남아 있다. `clear()`는 원본 객체를 고치지 않는다. **다시 조회한 객체**에서 새 이름을 확인해야 한다.

벌크 연산은 개별 엔티티의 변경 감지와 콜백을 거치지 않고 표준 JPQL에서는 `@Version` 검사와 증가도 자동으로 해 주지 않는다. 버전 충돌을 감지해야 한다면 조건에 기존 버전을 넣고 버전을 함께 올린 뒤 영향받은 건수를 검사한다. 벌크 연산을 별도 트랜잭션에서 먼저 수행하거나, 앞선 변경을 플러시한 뒤 벌크 연산과 `clear()`를 한 단위로 처리한다.

## Spring Data JPA에서 이 원리가 어떻게 보이는가

마지막은 스프링이 트랜잭션을 관리하는 별도 애플리케이션에서의 예다. 앞의 가입 정보와 팀 매핑을 적용한 `Member`를 사용한다. 회원을 수정할 때는 엔티티가 필요하고, 읽기 전용 목록에는 앞의 `MemberSummary`만 필요하다.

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
    List<MemberSummary> findSummaries(@Param("status") MemberStatus status);
}
```

첫 실습에서 `emf.runInTransaction()`으로 감쌌던 이름 변경을 서비스 메서드로 옮기면 다음과 같다. 스프링의 `@Transactional`을 적용하고 외부에서 서비스 빈을 통해 호출한다.

```java
@Service
public class MemberService {
    private final MemberRepository members;

    public MemberService(MemberRepository members) {
        this.members = members;
    }

    @Transactional
    public void rename(Long id, String name) {
        Member member = members.findById(id).orElseThrow();
        member.changeName(name);
    }
}
```

`findById()`로 읽은 회원은 서비스 트랜잭션 안에서 계속 관리된다. 정상적으로 커밋할 때 변경 감지가 동작하므로 여기서 `save()`를 또 호출할 필요는 없다. 반대로 두 메서드를 별도 트랜잭션에서 호출하고 그 사이에 객체가 분리된다면 같은 결과를 기대할 수 없다.

`save()`는 엔티티가 새것인지 판단해 `persist()` 또는 `merge()`를 호출한다. 기본적으로 원시 타입이 아닌 버전 필드가 있으면 그 값이 `null`인지 먼저 확인하고, 그렇지 않으면 ID가 `null`인지 본다. 직접 할당하는 ID와 원시 타입 버전을 쓰는 모델은 새 객체도 이미 ID가 있을 수 있으니 `Persistable.isNew()` 구현을 검토한다.

### SQL 로그로 원인 좁히기

| 증상 | 먼저 확인할 것 |
| --- | --- |
| 이름을 바꿨는데 `UPDATE`가 없다 | 트랜잭션 경계, `em.contains()`, 마지막 플러시 전 `clear()` 호출 |
| 팀 변경이 재조회 후 사라진다 | `Member.team`이 바뀌었는지, `UPDATE`에 `team_id`가 있는지 |
| 테스트에서는 한 번인데 API에서는 쿼리가 늘어난다 | 준비 데이터와 조회가 같은 컨텍스트인지, 직렬화가 지연 관계를 읽는지 |
| 한 페이지를 조회하는데 메모리가 급증한다 | SQL의 행 수 제한, `HHH90003004`, 복수 컬렉션 조인 |
| 벌크 연산 성공 후 예전 값이 보인다 | 이미 관리 중인 객체를 다시 읽었는지 |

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

{{< conclusion >}}
처음 질문으로 돌아가 보자. `find()`에서 새 이름이 보였다는 사실만으로는 `UPDATE` 실행 여부를 알 수 없다. **같은 객체를 확인하려면 `assertSame()`을, DB에 보낸 값을 확인하려면 `flush()`와 `clear()` 후 재조회를, 커밋 결과를 확인하려면 새 트랜잭션을** 사용한다. 연관관계와 JPQL도 같은 방식으로 자바 객체, SQL, 재조회 결과를 나란히 확인하면 어디에서 기대와 달라졌는지 알 수 있다.
{{< /conclusion >}}

## 참고 자료

- 김영한, 《자바 ORM 표준 JPA 프로그래밍》 개정 강의 자료 2~13장
- [Jakarta Persistence 3.2 변경 사항](https://jakarta.ee/specifications/persistence/3.2/)과 [표준 명세](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html)
- [Hibernate ORM 7.4 사용자 가이드](https://docs.hibernate.org/orm/7.4/userguide/html_single/)
- [Hibernate ORM 7.4 쿼리 언어 가이드](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/)
- [Hibernate ORM 7.4의 페치 조인과 페이징 변경 사항](https://docs.hibernate.org/orm/7.4/whats-new/)
- [Spring Boot의 Gradle 의존성 관리](https://docs.spring.io/spring-boot/gradle-plugin/managing-dependencies.html)
- [Spring Data JPA의 엔티티 저장과 신규 여부 판단](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [Gradle과 Java 호환성 표](https://docs.gradle.org/current/userguide/compatibility.html)
- [H2 데이터베이스 연결 방식](https://www.h2database.com/html/features.html)
