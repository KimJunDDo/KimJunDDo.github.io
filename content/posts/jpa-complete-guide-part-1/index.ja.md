---
title: "JPA完全攻略 Part 1　永続化コンテキスト、関連付け、値型、JPQL"
date: 2026-12-09
lastmod: 2026-12-24
draft: false
description: "Java 25とJakarta Persistence 3.2で会員を登録し、JUnitでSQLの実行を確かめます。永続化コンテキスト、関連付けと値型、N+1問題、Hibernate 7.4のフェッチ結合とページング、JPQLの一括更新を実例で解説します。"
tags: ["JPA", "Jakarta Persistence", "Hibernate", "ORM", "Spring Data JPA", "JPQL", "Java"]
categories: ["Java"]
series: ["JPA完全攻略"]
series_order: 1
showTableOfContents: true
---

会員の名前を変更してから`find()`で読み直すと、新しい名前が返ってきた。ところが、SQLログには`UPDATE`が一行もない。データベースにも変更が反映されたと考えてよいだろうか。

同じ永続化コンテキストで検索すると、たった今書き換えたJavaオブジェクトがそのまま返ってくることがある。ここに`clear()`を一行加えると結果が変わる。この記事では会員を登録する小さなプログラムを作り、JUnitのテストとSQLログでその違いを確かめる。

- 会員を一人登録するとき、IDの採番と`INSERT`はそれぞれいつ行われるのか。
- 移籍した会員が元のチームの一覧に残っている。どちらのオブジェクトを直せばよいのか。
- 注文明細をエンティティ、配送先の住所を値型にするのはなぜか。
- 会員は三人いるのに、チームを取得するSQLが二回しか実行されないのはなぜか。
- 一チームだけを要求したのに、全チームと全会員を読み込むことがあるのはなぜか。

実行環境は**Java 25、Jakarta Persistence 3.2、Hibernate ORM 7.4、H2**。まずはSpringコンテナを起動せずに`EntityManager`を直接使う。最後に同じ処理をSpring Data JPAで実装する。

## JPAとORMが必要になる理由

### SQL中心の開発で繰り返す作業とその限界

JDBCだけで会員を登録するには、オブジェクトから値を取り出して`INSERT`のパラメータに渡し、検索時には`ResultSet`からオブジェクトに値を移す。フィールドを一つ追加するだけでも、登録・検索・更新のSQLとマッピング処理をそれぞれ修正する必要がある。

```java
public class Member {
    private Long id;
    private String name;
    private String phoneNumber; // フィールドを追加すると複数のSQLとマッピングの修正が必要になる。
}
```

```sql
INSERT INTO member (id, name, phone_number) VALUES (?, ?, ?);
SELECT id, name, phone_number FROM member WHERE id = ?;
UPDATE member SET name = ?, phone_number = ? WHERE id = ?;
```

この繰り返しよりも厄介なのが、**オブジェクトモデルとリレーショナルモデルの考え方の違い**だ。

| オブジェクトモデル | リレーショナルデータベース | どこに手間がかかるか |
| --- | --- | --- |
| 参照をたどって別のオブジェクトに移る | 外部キーと結合でテーブルをつなぐ | 参照と外部キーを相互に変換する。 |
| 継承とポリモーフィズム | スーパータイプとサブタイプのテーブル | 保存や検索に複数のテーブルや結合が必要になる。 |
| オブジェクトの同一性 `a == b` | 主キーの値で行を識別する | 同じ行から複数のインスタンスができる場合がある。 |
| コレクションとオブジェクトグラフ | 取得範囲をSQLで事前に決める | 関連オブジェクトを読み込むタイミングを決める。 |
| さまざまな値オブジェクト | SQLで扱えるカラム型は限られる | 値を分解・復元する規則を決める。 |

テーブルに合わせて会員に`teamId`だけを持たせると、SQLは書きやすいが、`member.getTeam()`のようにオブジェクトグラフをたどれない。一方、`Team team`への参照を持たせると、その参照を外部キー`team_id`に変換する仕組みが必要になる。

### ORMとJPAの役割

ORM（Object-Relational Mapping）は、オブジェクトとテーブルをそれぞれに適した形で設計し、両者の間でデータを変換する仕組みだ。JPAはJavaのORMに関する**標準APIと動作の規則**を定め、Hibernate ORMはその標準を実装している。

{{< mermaid >}}
flowchart TD
    APP["Java アプリケーション"]
    EM["EntityManager · JPA 標準API"]
    H["Hibernate ORM<br/>永続化コンテキストの管理とSQLの生成"]
    JDBC["JDBC ドライバ"]
    DB[("リレーショナルデータベース")]

    APP --> EM --> H --> JDBC --> DB
{{< /mermaid >}}

JPAを使うと、次のような処理を任せたり、実装の手間を減らしたりできる。

- `persist`、`find`、`remove`と変更検知によるCRUD操作
- 継承、関連付け、値型といったオブジェクトの構造とテーブルの対応付け
- 方言（Dialect）によるデータベースごとのSQL構文の違いの吸収
- 一次キャッシュ、書き込み遅延、JDBCバッチによる効率化
- エンティティを対象とするJPQL（Java Persistence Query Language）からSQLへの変換と実行

ただし、インデックスの設計や不適切な結合の修正まではJPAに任せられない。複雑な集計、DB固有の機能、大量のバッチ処理には、ネイティブSQLやjOOQ、MyBatis、JDBCを組み合わせたほうがよい場合もある。処理の性質に合わせて使い分けたい。

## Java 25とJakarta Persistence 3.2で始める

### 以前のサンプルから何が変わったか

| 項目 | JPA 2.2の例 | 今回の実習 |
| --- | --- | --- |
| Javaとビルドツール | Java 8、Maven | Java 25、Gradle |
| APIのパッケージ | `javax.persistence` | `jakarta.persistence` |
| 実装 | Hibernate 5.3 | Hibernate ORM 7.4 |
| 設定 | `META-INF/persistence.xml` | `PersistenceConfiguration` |
| トランザクション | `begin()`、`commit()`、`rollback()`を直接呼ぶ | `runInTransaction()`、`callInTransaction()` |
| 動作確認 | `main()`でログを確認 | `main()`から始めてJUnitで検証 |

JPA（Java Persistence API）の現在の正式名称は**Jakarta Persistence**である。3.2の動作にはJava 17以上が必要だ。XMLによる設定も、トランザクションを直接制御するAPIも引き続き使える。既存コードを移行するときは、import文に加えて`javax.persistence.jdbc.url`などの標準プロパティの接頭辞も確認しよう。

### Gradleプロジェクトの構成

[Spring Initializr](https://start.spring.io/)でJava 25、Gradle - Groovy、Spring Data JPA、H2 Databaseを選ぶと、Gradle Wrapperと依存関係を用意できる。Java 25でGradleを実行するにはGradle 9.1.0以上が必要だ。

空のプロジェクトからでも実行できるように`build.gradle`を簡略化した。Initializrを使う場合は、生成されたWrapperと`settings.gradle`を残し、アプリケーションクラスとコンテキストの起動テストは実習の対象から外す。`build.gradle`を次のように書く。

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

Spring BootのBOMが、組み合わせて使うライブラリのバージョンを管理する。この構成で確認したのは`jakarta.persistence-api` 3.2.0、`hibernate-core` 7.4.13.Final、H2 2.4.240だ。スターターからライブラリを取得するが、ここでは`SpringApplication.run()`を呼び出さない。実際に選ばれたバージョンは次のコマンドで確認できる。

```bash
./gradlew dependencies --configuration runtimeClasspath
```

### 会員エンティティと永続化ユニットを作る

`src/main/java/blog/jpa/`に`Member.java`、`JpaConfig.java`、`JpaMain.java`を作る。最初に必要なのは会員のIDと名前だけだ。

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

`@Entity`を付けたクラスが永続化の対象になる。`@Id`で主キーを指定し、`@GeneratedValue`で採番を委ねる。この例では、まずH2のシーケンスから番号を取得する。

`JpaConfig.java`では、DBの接続情報とマッピングするクラスを一つの**永続化ユニット**にまとめる。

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

- `managedClass()`で使用するエンティティを登録する。この構成ではSpringによるパッケージのスキャンは行われない。
- `jakarta.persistence.*`は標準プロパティ、`hibernate.*`はHibernate固有のオプションだ。SQLコメントを有効にしておくと、JPQLと生成されたSQLをログで照合しやすい。
- HibernateはJDBCのメタデータを読み、H2用の方言を選択する。シーケンスやページングなど、DBによって構文が異なる部分を方言が処理する。

**`drop-and-create`を指定すると、ファクトリの生成時に既存のテーブルが削除され、再作成される。** この例ではテスト専用のインメモリDBを使うため、H2サーバーを別途起動する必要はない。H2コンソールとデータを共有する場合は、実習専用のDBをファイルモード（`jdbc:h2:~/jpabasic`）で一度作成し、TCPサーバーを起動する。コンソールとアプリケーションの両方から`jdbc:h2:tcp://localhost/~/jpabasic`に接続する。既存のデータを残す必要がある場合は、接続前に自動削除の設定を外しておこう。

### 会員一人の登録から削除まで

`JpaMain.java`では登録・更新・削除を三つのトランザクションに分ける。次のトランザクションに渡すのは会員IDだけだ。こうすれば、直前に変更したインスタンスをそのまま見ている可能性を排除できる。

```java
package blog.jpa;

public class JpaMain {
    public static void main(String[] args) {
        try (var emf = JpaConfig.configuration().createEntityManagerFactory()) {
            Long id = emf.callInTransaction(em -> {
                Member member = new Member("ジュンソク");
                em.persist(member);
                System.out.println("採番されたID = " + member.getId());
                return member.getId();
            });

            emf.runInTransaction(em -> {
                Member member = em.find(Member.class, id);
                member.changeName("ジュンソク2");
            });

            emf.runInTransaction(em -> {
                Member member = em.find(Member.class, id);
                System.out.println("再取得した名前 = " + member.getName());
                em.remove(member);
            });
        }
    }
}
```

```bash
./gradlew run
```

テーブル作成用のSQLと別名を省くと、次の順序が見えてくる。

```sql
-- 一つ目のトランザクション
select next value for member_seq;
-- ここで採番されたIDがコンソールに表示される。
insert into member (name, id) values (?, ?);

-- 二つ目のトランザクション
select id, name from member where id = ?;
update member set name = ? where id = ?;

-- 三つ目のトランザクション
select id, name from member where id = ?;
delete from member where id = ?;
```

`persist()`を呼んでIDを表示した後に`INSERT`が出てくる。二つ目のトランザクションでは`changeName()`を呼んだだけで`UPDATE`が実行され、三つ目で読み取った名前は`ジュンソク2`になっている。削除後に新しいトランザクションで同じIDを`find()`に渡すと、`null`が返る。

### トランザクションの境界を読み取る

結果を受け取るときは`callInTransaction()`、戻り値が不要なときは`runInTransaction()`を使う。今回のようにアプリケーションがローカルトランザクションを管理する場合、いずれも呼び出すたびに新しい`EntityManager`を作り、トランザクションを開始する。ラムダ式の処理が正常に終わるとコミットを試み、例外が発生するとロールバックして例外を呼び出し元に伝える。どちらの場合も`EntityManager`は閉じられる。

二つ目の呼び出しで行われる処理を手動で書くと次のようになる。同じトランザクションの中で二つの管理方法を混在させないようにする。

```java
try (var em = emf.createEntityManager()) {
    var tx = em.getTransaction();
    try {
        tx.begin();
        Member member = em.find(Member.class, id);
        member.changeName("ジュンソク2");
        tx.commit();
    } catch (RuntimeException e) {
        if (tx.isActive()) {
            tx.rollback();
        }
        throw e;
    }
}
```

`EntityManagerFactory`はマッピングの解析などに初期コストがかかるが、複数のスレッドで共有できる。通常は永続化ユニットごとに一つ作り、アプリケーションの終了時に閉じる。自分で作った`EntityManager`はスレッド間で共有しない。先ほどの三つの処理は、最後の処理が失敗しても、すでにコミットした二つの結果が残る。すべてをまとめて成功させる必要があるなら、一つのトランザクションに収める。

## 永続化コンテキストの仕組み

### エンティティの四つの状態

永続化コンテキストは、**一連の処理の中で同じエンティティを識別し、変更を追跡する場所**だ。`EntityManager`を通じてアクセスする。たとえば`em.contains(member)`を使えば、そのインスタンスが現在管理下にあるかどうかを確認できる。

{{< mermaid >}}
stateDiagram-v2
    [*] --> 新規: new
    新規 --> 管理: persist()
    管理 --> 分離: detach()
    管理 --> 削除: remove()
{{< /mermaid >}}

| 状態 | 意味 | 永続化コンテキストの働き |
| --- | --- | --- |
| 新規（new/transient） | `new`で生成した通常のオブジェクト | なし |
| 管理（managed） | `persist()`した、または検索で取得したオブジェクト | 一次キャッシュ、変更検知、遅延ロード |
| 分離（detached） | 以前は管理されていたが、コンテキストから切り離された状態 | 変更検知や未初期化の関連の遅延ロードは利用できない |
| 削除（removed） | 削除を要求したオブジェクト | フラッシュ時に`DELETE`を実行 |

### 一次キャッシュと同一性の保証

永続化コンテキストでは、おおむね`(エンティティの型, 主キー)`の組でエンティティを識別する。以降の各サンプルは独立している。先ほどの`JpaMain`では最後に会員を削除したので、検索の例ではIDが`1L`の会員をあらかじめ登録しておく。

```java
Member first = em.find(Member.class, 1L);  // DBから取得して一次キャッシュに格納
Member second = em.find(Member.class, 1L); // 一次キャッシュから返す

System.out.println(first == second); // true
```

同じ永続化コンテキストで管理中のエンティティを同じIDで検索すると、同じJavaインスタンスが返る。これが**同一性の保証**だ。別のリクエストで作られた新しい永続化コンテキストとは一次キャッシュを共有しない。

`find()`の代わりに`select m from Member m where m.id = :id`を実行するとどうなるだろう。Hibernateは通常、JPQLの条件をDBで評価するために`SELECT`を実行する。それでも、結果に管理中の会員が含まれていれば、そのインスタンスを返す。SQLが実行されたからといって、既存のオブジェクトが新しい値で上書きされたとは限らない。

### 書き込み遅延と変更検知

Hibernateは通常、エンティティを読み込んだときの状態をスナップショットとして保持する。フラッシュ時に現在の値とスナップショットを比較し、変更されたエンティティの`UPDATE`を生成する。

```java
tx.begin();

Member member = em.find(Member.class, 1L);
member.changeName("新しい名前");

// em.update(member)というメソッドはない。
// コミット直前のフラッシュで変更を検知し、UPDATEを実行する。
tx.commit();
```

{{< mermaid >}}
sequenceDiagram
    participant A as アプリケーション
    participant PC as 永続化コンテキスト
    participant Q as SQLの実行待ちキュー
    participant DB as データベース

    A->>PC: find(Member, 1)
    PC->>DB: SELECT
    DB-->>PC: 行データ
    PC-->>A: 管理中のMemberを返す
    A->>A: member.changeName()
    A->>PC: commit → flush
    PC->>PC: 現在の値とスナップショットを比較
    PC->>Q: UPDATEを登録
    Q->>DB: UPDATE
    A->>DB: COMMIT
{{< /mermaid >}}

変更検知が働いても、更新対象のカラムが最小限に絞られるとは限らない。Hibernateはデフォルトで、複数のカラムを含む同じ形の`UPDATE`を再利用する。`@DynamicUpdate`を付ければ変更したカラムだけに絞れるが、SQLの種類が増えるとステートメントキャッシュの効率が落ちることもある。カラム数の多いエンティティで効果を測ってから採用しよう。

### JUnitでフラッシュとクリアの違いを確かめる

`flush()`はそれまでの変更をDBに同期する。`clear()`は管理していたエンティティをすべて切り離す。どちらの操作もトランザクションを終了させない。

`src/test/java/blog/jpa/MemberTest.java`に次のテストを保存する。**名前を変更した後、フラッシュせずに**コンテキストをクリアすると、どちらの名前が返ってくるだろうか。

```java
package blog.jpa;

import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class MemberTest {
    @Test
    void flushAndClear() {
        try (var emf = JpaConfig.configuration().createEntityManagerFactory()) {
            emf.runInTransaction(em -> {
                Member original = new Member("美咲");
                em.persist(original);
                Long id = original.getId();
                em.flush();
                assertSame(original, em.find(Member.class, id));

                original.changeName("真琴");
                em.clear();
                assertFalse(em.contains(original));

                Member reloaded = em.find(Member.class, id);
                assertNotSame(original, reloaded);
                assertEquals("美咲", reloaded.getName());
            });
        }
    }
}
```

```bash
./gradlew test --tests blog.jpa.MemberTest
```

最初の`find()`では追加の`SELECT`は発行されない。`flush()`の後も元のオブジェクトを管理しているからだ。二回目の`find()`では`SELECT`が実行される。`clear()`の直前の名前変更はSQLとして送信されていないため、DBには「美咲」が残っている。

今度は`em.clear()`の直前にも`em.flush()`を入れ、最後の期待値を「真琴」に変えてみよう。`UPDATE`の後に`SELECT`が現れる。コミット前にロールバックすると、最初の行の追加も名前の変更も取り消される。

### JPQL実行時のフラッシュはいつ起こるか

デフォルトの`FlushModeType.AUTO`では、次のタイミングでフラッシュが発生し得る。

- トランザクションのコミット直前
- 現在の変更が結果に影響する可能性のあるJPQLやHQLの実行前
- `em.flush()`を明示的に呼んだとき

```java
em.persist(new Member("A"));

// AUTOでは登録した会員が結果に含まれるように実行前にフラッシュされることがある。
List<Member> members = em.createQuery(
        "select m from Member m", Member.class
).getResultList();
```

`FlushModeType.COMMIT`を使うとクエリ実行前のフラッシュを減らせるが、まだDBに反映していない変更が検索結果に現れないことがある。性能の改善を確認できていない段階では、デフォルトのままにしておくほうが安全だ。

### 分離状態と`merge()`の落とし穴

`detach(member)`は指定したオブジェクトを、`clear()`は管理中のすべてのオブジェクトを切り離す。自分で作った`EntityManager`を`close()`すると、その永続化コンテキストは終了する。切り離されたエンティティは分離状態になる。値を変えても変更は検知されず、未初期化のプロキシにアクセスすると`LazyInitializationException`が発生することがある。

```java
Member detached = em.find(Member.class, 1L);
em.detach(detached);

detached.changeName("反映されない名前");
```

分離状態のオブジェクトを`merge()`に渡すと、同じ識別子を持つ**管理状態のインスタンスに値をコピー**し、そのインスタンスを返す。すでに管理中のインスタンスがあればそれを使う。渡した元のオブジェクトは分離状態のままだ。

```java
Member managed = em.merge(detached);

System.out.println(detached == managed); // false
// 以降の変更にはmanagedを使う。
```

WebリクエストのDTOから直接エンティティを作って`merge()`すると、リクエストに含まれていなかったフィールドが`null`で上書きされることがある。実務ではトランザクションの中でエンティティを取得し、更新を許可したフィールドだけを明示的に変更する方法を優先したい。

```java
@Transactional
public void changeMemberName(Long memberId, String newName) {
    Member member = entityManager.find(Member.class, memberId);
    member.changeName(newName);
}
```

### `@Version`で同時更新を検知する

一次キャッシュが同一性を保証するのは同じ永続化コンテキストの中だけだ。別々のリクエストが同じ行を同時に更新する問題は、楽観ロックで検知できる。

```java
@Version
private long version;
```

Hibernateは次のようなSQLを実行する。

```sql
UPDATE member
SET name = ?, version = version + 1
WHERE id = ? AND version = ?;
```

別のトランザクションが先にバージョンを上げたり行を削除したりすると、条件に一致する行がゼロになる。フラッシュやコミットの際に`OptimisticLockException`が発生することがある。競合の少ない業務では長時間DBをロックするより楽観ロックが向いている。競合時は利用者に再試行を促すか、冪等性を保証できる範囲で回数を限って再試行する。

## エンティティとカラムのマッピング

### `@Entity`クラスの基本ルール

特定のJPA実装に依存しないエンティティを作るには、次の点を押さえておきたい。

- `@Entity`を宣言し、継承階層に主キー（`@Id`または`@EmbeddedId`）をマッピングする。
- `public`または`protected`の引数なしコンストラクタを用意する。
- プロキシによる遅延ロードを考慮し、クラスや永続化に関わるメソッドを`final`にしない。
- `enum`、インターフェース、非staticな内部クラスをエンティティとして使わない。
- エンティティの永続化対象のフィールドに`final`を付けない。
- 状態を変更する操作には業務上の意味が伝わるメソッドを用意し、むやみにsetterを公開しない。

Hibernateのバイトコード拡張を使えば制約の一部を緩和できる。他のJPA実装への移行も考えるなら、上記のルールを守っておくほうが安全だ。

### フィールドアクセスとプロパティアクセス

マッピング用のアノテーションをフィールドに置くと、デフォルトはフィールドアクセス、getterに置くとプロパティアクセスになる。先ほどの`Member`のように`@Id`を含むマッピングをフィールドにまとめると、JPAはフィールドを直接読み書きする。

```java
@Id // フィールドアクセス
private Long id;
```

```java
@Id // プロパティアクセス
public Long getId() {
    return id;
}
```

一つの継承階層で二つの方式を明示せずに混在させると、動作が未定義になることがある。特定の属性だけアクセス方法を変えたい場合は、`@Access(AccessType.FIELD)`または`@Access(AccessType.PROPERTY)`を指定する。

### よく使うフィールドのマッピング

次は登録情報も保存する会員の例だ。最初の実習とは別の例として、マッピングするフィールドだけを抜粋した。後のJPQLで`age`、`email`、`status`を使う例は、これらの属性があるモデルを想定している。`MemberStatus`は`ACTIVE`と`INACTIVE`を持つ列挙型だ。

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

- `@Column(nullable = false, length = ...)`はDDLの生成に使われ、スキーマの意図も伝える。本番DBに必要な制約はマイグレーションにも反映する。
- 列挙型には`STRING`を使う。`ORDINAL`では定数の順序を変えると既存データの意味が変わる。
- 新しいコードでは`java.util.Date`と`@Temporal`の組み合わせよりも`java.time`の型を優先する。Jakarta Persistence 3.2では`Instant`と`Year`も基本型として使え、`@Temporal`は非推奨になった。
- 長い文字列やバイナリは`@Lob`でマッピングできる。実際のカラム型と遅延ロードの有無は確認しておく。
- `@Transient`を付けた属性はDBへのマッピングから除外される。Javaの`transient`とは目的が異なる。

### Javaのフィールド名と実際のカラム名

`createdAt`というフィールドを追加すると、DBに`created_at`というカラムができるだろうか。Hibernate単体のデフォルトの物理命名戦略は、指定された名前をそのまま使う。DB側で大文字と小文字が変わって見えても、アンダースコアは自動で入らない。既存テーブルに合わせるには`@Column(name = "created_at")`と指定する。

プロジェクト全体に同じ規則を適用するには、次のHibernateの設定を使える。以降の例で`configuration`は`JpaConfig.configuration()`の戻り値を指す。プロパティは`createEntityManagerFactory()`を呼ぶ前に追加する。

```java
var configuration = JpaConfig.configuration();
configuration.property("hibernate.physical_naming_strategy",
    "org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl");
```

物理命名戦略は明示した名前にも適用される。既存のDBに接続するときは、生成されたSQLでテーブル名とカラム名を確認する。JPQLではどちらの場合もJavaの属性名である`m.createdAt`を使う。

### `AttributeConverter`による属性の変換

一つの値を一つのカラムに変換するには`AttributeConverter`が使える。ここでは電話番号を値オブジェクトにまとめる。

```java
public record PhoneNumber(String value) {
    public PhoneNumber {
        if (value == null || !value.matches("[0-9-]+")) {
            throw new IllegalArgumentException("電話番号の形式が正しくありません");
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

暗号化、圧縮、コード変換にも利用できるが、カラムに保存される値が変わると、使える検索条件やインデックスが限られることがある。特に、同じ値から毎回異なる暗号文が生成される場合、通常の等価検索用インデックスをそのまま利用できるとは限らない。

### 主キーの生成戦略

| 戦略 | 仕組み | 注意点 |
| --- | --- | --- |
| `IDENTITY` | DBのidentityやauto incrementを利用 | `persist()`時に即座に`INSERT`が必要になり、バッチ処理には不利になることがある。 |
| `SEQUENCE` | DBのシーケンスからIDをまとめて確保 | PostgreSQLやOracleなどでバッチ処理と相性がよい。`allocationSize`をDBに合わせる。 |
| `TABLE` | 採番テーブルでシーケンスを再現 | ロック競合や追加SQLが発生するため、通常は避ける。 |
| `UUID` | 標準のUUIDを生成 | 分散環境で採番しやすい。インデックスのサイズや挿入時の局所性を考慮する。 |
| `AUTO` | 型やDBに応じて実装が選択 | 本番で採番方法を固定したい場合は戦略を明示する。 |

UUIDの生成はJakarta Persistence 3.1で標準化された。

```java
@Id
@GeneratedValue(strategy = GenerationType.UUID)
private UUID id;
```

数値の代理キーにはラッパー型の`Long`が使いやすい。永続化する前の未採番状態を`null`で表せる。業務上の値が変わっても識別子は変わらない。制度や値が変わる可能性のある個人識別番号やメールアドレスは主キーにしない。

既存のスキーマなどで複数のカラムが主キーを構成する場合は、`@EmbeddedId`または`@IdClass`を使える。複合キーのクラスには、DBでの値の等価性と一致する`equals()`と`hashCode()`が必要だ。新規設計なら、単一の代理キーで関連付けとキャッシュキーを単純にし、業務上の一意性は別途`UNIQUE`制約で保証すると管理しやすい。

### シーケンスの割り当てとJDBCバッチの違い

最初の例の`allocationSize = 50`は、IDを確保する単位を表す。HibernateにDDLを生成させると、H2では`create sequence member_seq start with 1 increment by 50`が実行される。既存のシーケンスを使うなら、実際の増分とマッピングが一致しているか確認する。

`MemberTest`に新しい`@Test`メソッドを作り、次のコードで空のDBに会員を三人登録してみよう。この設定ではHibernateはシーケンスから`1`と`51`を取得し、一人目に`1`、続く二人に`2`と`3`を割り当てる。最初の三人を保存するときにシーケンスの取得が二回ログに現れるのはこのためだ。確保した番号を使い切る前にアプリケーションが終了すれば、欠番が生じることもある。

```java
try (var emf = JpaConfig.configuration()
        .property("hibernate.jdbc.batch_size", 10)
        .createEntityManagerFactory()) {
    emf.runInTransaction(em -> {
        for (String name : java.util.List.of("美咲", "真琴", "悠斗")) {
            em.persist(new Member(name));
        }
    });
}
```

| 設定 | 何をまとめるのか |
| --- | --- |
| `@SequenceGenerator(allocationSize = 50)` | IDを先に確保し、シーケンスにアクセスする回数を減らす。 |
| `hibernate.jdbc.batch_size = 10` | 同じ形の`INSERT`や`UPDATE`をJDBCバッチで実行する。 |
| `hibernate.default_batch_fetch_size = 10` | 複数のプロキシやコレクションを後続の`SELECT`でまとめて取得する。 |

書き込み遅延はSQLを実行するタイミングを遅らせる。実際にSQLをまとめて送るのはJDBCバッチの役割だ。`show_sql`に`INSERT`が三行並んでも、バッチが使われたかどうかは分からない。`IDENTITY`で生成したキーを行ごとに受け取る必要がある場合、Hibernateはその`INSERT`をバッチ処理しない。

バッチ処理を確認するには、`src/test/resources/logback-test.xml`に以下を記述し、`./gradlew test --info`でテストを実行する。会員を三人登録したテストでは、`Executing JDBC batch (3 / 10)`が一度だけ出力された。

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder><pattern>%level %logger %msg%n</pattern></encoder>
    </appender>
    <logger name="org.hibernate.orm.jdbc.batch" level="TRACE"/>
    <root level="WARN"><appender-ref ref="CONSOLE"/></root>
</configuration>
```

### スキーマの自動生成は開発・テスト環境で使う

最初の例の`jakarta.persistence.schema-generation.database.action`は標準プロパティだ。標準の`create`は作成のみ、`drop-and-create`は削除してから作成する。**Hibernate固有の`hibernate.hbm2ddl.auto`では`create`の意味が異なる。**

| 値 | 動作 | 利用場面 |
| --- | --- | --- |
| `create` | 既存のテーブルを削除してから作成 | ローカル開発 |
| `create-drop` | 起動時に作成し、終了時に削除 | 他と分離したテスト |
| `update` | 対応できる変更を自動で反映 | 本番では使わず、ローカルでも注意する |
| `validate` | エンティティとスキーマの互換性を確認 | ステージング・本番での補助的な検証 |
| `none` | 自動DDLを無効化 | 本番での基本設定 |

本番ではFlywayやLiquibaseなどでマイグレーションを管理し、変更内容をコードレビューする。バックアップ、ロックの影響、ロールバックの手順を確認してから適用する。`update`ではカラム名の変更を新規カラムの追加と判断することがあり、既存データを保つための複雑な変換まで推測することはできない。

## 関連のマッピングと所有側

### 最初に決める三つのこと

関連をマッピングする前に、次の順序で考える。

1. 二つのオブジェクトの**多重度**は、多対一、一対多、一対一、多対多のどれか。
2. オブジェクトをたどる**方向**は片方向か、双方向か。
3. 双方向の場合、どちらの参照が外部キーを管理する**所有側**になるか。

テーブル間では一つの外部キーを使ってどちらの方向にも結合できる。オブジェクトの双方向の関連は、実際には`Member → Team`と`Team → Member`という**独立した二つの片方向の参照**から成る。JPAでは外部キーを変更する参照を一つに決め、それを所有側とする。

### 一つの外部キーに二つの参照を対応付ける

最初の実習の`Member`に所属チームを追加する。まだチームに所属していない会員も認める。会員からチームをたどるだけなら`Member.team`に`@ManyToOne`と`@JoinColumn`を付ければ十分だ。ここではチームごとの会員一覧も必要になったとしよう。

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

`Member.java`に次のフィールドとメソッドを追加する。移籍時には元のチームの一覧から会員を外し、新しいチームの一覧に加える。`changeTeam(null)`はチームからの脱退を表す。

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

同じパッケージに`Team.java`を作る。外部に公開する一覧は読み取り専用とし、所属変更の入り口を`Member.changeTeam()`に一本化する。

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

最後に、`JpaConfig`の`.managedClass(Member.class)`の次の行に`.managedClass(Team.class)`を追加する。両方のエンティティが同じ永続化ユニットに属している必要がある。

`mappedBy = "team"`が指すのは`Member`の**Javaのフィールド名**だ。外部キーのカラム名は`team_id`である。`Team.members`を追加してもテーブル構造は変わらない。では、二つの参照が食い違ったら、どちらの所属がDBに保存されるのだろうか。

### 移籍の結果をメモリとDBの両方で検証する

空のDBを用意し、次のコードを`emf.runInTransaction`のラムダ式の中に入れる。

```java
Team api = new Team("API");
Team web = new Team("Web");
em.persist(api);
em.persist(web);

Member member = new Member("美咲");
member.changeTeam(api);
em.persist(member);
em.flush(); // 最初の所属をDBに記録

member.changeTeam(web);
System.out.println(api.getMembers().size()); // 0
System.out.println(web.getMembers().size()); // 1

Long id = member.getId();
em.flush(); // UPDATE member ... team_id = ?
em.clear();
System.out.println(em.find(Member.class, id).getTeam().getName()); // Web
```

| 変更箇所 | 再取得前のJavaオブジェクト | フラッシュ後の`member.team_id` |
| --- | --- | --- |
| 逆側の一覧だけを変更 | 一覧上でのみWebに移籍 | APIのID |
| `Member.team`だけを変更 | 読み込み済みの両チームの一覧は変わらない | WebのID |
| `changeTeam(web)`を呼ぶ | 両方の参照が一致 | WebのID |

**外部キーを書き込む所有側は`Member.team`だ。** DBから再取得した結果だけを確認すると表の二番目の問題を見逃し、Javaの一覧だけを確認すると一番目の問題を見逃す。双方のメソッドが互いを呼び続けると無限再帰になるため、チーム側の内部メソッドでは一覧だけを変更している。

ただし、一覧を維持するコストもある。元のチームの遅延ロード対象のコレクションから会員を削除するときに追加のSQLが発行されることがある。会員数が多く、一覧が必要なのが検索画面だけなら、逆側のコレクションを持たずに`where m.team = :team`で必要なページだけを取得してもよい。

### 片方向から始め、必要になったら双方向にする

双方向のマッピングはどちらからもたどれて便利だが、管理する参照が増える。

- JSONへのシリアライズ時に`Member → Team → members → Team`と循環し続けることがある。
- Lombokの`@Data`が関連を含む`toString`、`equals`、`hashCode`を生成すると、意図しない遅延ロードや再帰が起こり得る。
- ドメインの境界が曖昧になり、どちらで関連を変更すべきか判断しづらくなる。

APIのレスポンスにはエンティティを直接渡さず、DTOに変換して返す。Lombokを使う場合もエンティティへの`@Data`は避け、必要なgetterと業務上の操作を表すメソッドだけを用意する。

### 一対多の片方向より多対一を選ぶ理由

同じ関連を`Member.team`なしで`Team.members`だけにマッピングしてみよう。`@JoinColumn`を指定すると、外部キーは多側のテーブルにあるが、その値を管理するのは一側のコレクションだ。Hibernateは会員を登録した後、`team_id`を設定するために追加の`UPDATE`を実行することがある。

```java
// 利用できるが、通常は推奨しない。
@OneToMany
@JoinColumn(name = "team_id")
private List<Member> members = new ArrayList<>();
```

この片方向マッピングで`@JoinColumn`も省略すると、デフォルトでは別途結合テーブルが使われる。`member.team_id`だけで関連を表現したいなら、`Member.team`を所有側にするほうがシンプルだ。

### 一対一の関連

一対一では最初に外部キーをどちらのテーブルに置くかを決める。主となるオブジェクトから相手を頻繁に参照し、将来も一対一のままなら、主テーブルに外部キーを置くと扱いやすい。

```java
@OneToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "profile_id", nullable = false, unique = true)
private Profile profile;
```

`member.profile_id`に`UNIQUE`制約を付けると、二人の会員が同じプロフィールを参照することはできない。逆に`profile.member_id`を外部キーにした場合は`Profile.member`が所有側になる。その場合、会員からプロフィールをたどるには`Member.profile`に`@OneToOne(mappedBy = "member", fetch = FetchType.LAZY)`を指定する。

相手のテーブルに外部キーがあると、一対一の逆側からはプロキシだけで相手の存在を判断しにくく、実装によってはすぐに検索が走る。遅延ロードが重要な場合はSQLを確認し、必要に応じて`@MapsId`による主キーの共有やモデルの見直しを検討する。

### 多対多を中間エンティティで表現する

`@ManyToMany`では中間テーブルの追加カラムを扱いにくい。実務では関連そのものに数量、注文時の価格、作成日時、状態などの属性が必要になることが多い。そこで中間テーブルの一行をエンティティにし、多対一の関連二つに分ける。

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

注文時点の販売価格をコピーして注文単価として保存する。後から商品が値上がりしても過去の注文金額が変わってはいけない。上の複合ユニーク制約は、一つの注文では同じ商品を一行にまとめるというルールを表している。オプションごとに別の明細にする場合は、制約にオプションも含める必要がある。

### 永続化操作の伝播と孤児の削除

`PurchaseOrder`が注文明細のライフサイクルを管理するとしよう。外部キー`order_item.order_id`を書き込むのは引き続き`OrderItem.order`だ。

```java
// PurchaseOrderの中に記述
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

| 操作 | 適用されるルール |
| --- | --- |
| 新しい注文に明細を追加して`persist(order)` | `PERSIST`の伝播により新しい明細も保存される。 |
| 保存済みの注文から管理中の明細を一件外す | `orphanRemoval`によりフラッシュ時にその明細が削除される。 |
| `remove(order)`で注文自体を削除 | `orphanRemoval = true`なら子の削除も伝播する。別途`REMOVE`を指定する必要はない。 |
| 注文の状態だけを`CANCELED`に変更 | 状態を変えても明細は残る。 |

`cascade = REMOVE`だけを指定した場合、削除が伝播するのは親を削除したときだ。一覧から明細を外すだけでは適用されない。`orphanRemoval`は`@OneToOne`と`@OneToMany`で、一つの親だけに属する子に使う。他の注文も参照する`Product`にまで削除を伝播させてはいけない。

## 継承関係と共通マッピング

リレーショナルデータベースでは、オブジェクトの継承関係をそのまま扱うことはできない。スーパータイプとサブタイプからなる論理モデルを物理テーブルに落とし込む方法として、次の三つがある。

| 戦略 | テーブル構造 | 利点 | 欠点 |
| --- | --- | --- | --- |
| `JOINED` | 親と子のテーブルを主キーで結合 | 正規化でき、制約と記憶領域を効率よく使える | 検索時の結合が増え、保存時に複数の`INSERT`が必要 |
| `SINGLE_TABLE` | すべての子のカラムを一つのテーブルに格納 | 検索が単純で結合が不要 | 子固有のカラムに`NULL`が入り、テーブルが大きくなる |
| `TABLE_PER_CLASS` | 具象クラスごとに全カラムを持つ | 子ごとの制約が明確 | 多態的な検索に`UNION`が必要で、横断検索や外部キーの設定が難しい |

### 結合戦略

ドメインのポリモーフィズムと正規化を重視するなら、結合戦略が分かりやすい。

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

本を一冊登録すると、共通情報と本固有の情報が同じIDで別々のテーブルに入る。`@DiscriminatorColumn`で商品種別を記録するカラムを、`@DiscriminatorValue`で本を表す値を指定する。生成されるSQLを簡略化すると次のようになる。

```sql
insert into product (id, name, price, product_type) values (10, 'JPA入門', 20000, 'BOOK');
insert into book (id, author, isbn) values (10, 'キム', '1234');
```

`Book`を取得するときは`product.id = book.id`で両テーブルを結合する。親の型で検索すると、Hibernateは実際のサブタイプに応じたオブジェクトを生成する。

```java
Product product = em.find(Product.class, productId);

if (product instanceof Book book) {
    System.out.println(book.getAuthor());
}
```

継承階層が小さく、読み取りが圧倒的に多いなら単一テーブル戦略が適していることもある。実際のデータ分布、クエリの傾向、整合性の要件で判断する。具象クラスごとにテーブルを作る戦略は、親の型を参照する外部キーの設定や多態的な検索が難しく、一般的な業務システムで採用する機会は少ない。

### `@MappedSuperclass`で共通カラムを共有する

作成日時や更新日時など、複数のエンティティに共通する**マッピング情報だけを継承する**ときに使う。`BaseEntity`自体はエンティティではないため、検索の対象にはできない。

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

`Member extends BaseEntity`と`Team extends BaseEntity`を宣言すると、各テーブルに作成日時と更新日時のカラムができる。先ほど`Member`に直接宣言した`createdAt`は重複するため取り除く。`select p from Product p`は実行できるが、`select b from BaseEntity b`は実行できない。

Spring Data JPAを使う場合は、`@CreatedDate`、`@LastModifiedDate`と監査機能（Auditing）も利用できる。どの方法でも、DBのデフォルト値、アプリケーションのタイムゾーン、バッチやネイティブSQLで作成したデータに同じ規則を適用するか決めておく。

## 安全な値型の設計

### エンティティと値型の違い

エンティティは識別子を使って追跡し続ける対象だ。値型では値そのものに意味がある。

| 観点 | エンティティ | 値型 |
| --- | --- | --- |
| 識別子 | あり | なし |
| ライフサイクル | 独立、または他のエンティティが管理 | 所有するエンティティに完全に依存 |
| 共有 | 複数のオブジェクトから同じエンティティを参照できる | 可変なら共有せずコピーするほうが安全 |
| 変更 | 同じ識別子のまま状態が変わる | 新しい値に置き換えるのが自然 |
| 例 | 会員、注文、商品 | 住所、期間、金額、座標 |

「変更後も同じ対象として追跡するか」「他のオブジェクトも同じ対象を参照するか」「単独で検索・更新する必要があるか」。一つでも当てはまるならエンティティが適している可能性が高い。

### 埋め込み型

住所を構成する市区町村、町名、郵便番号を`Member`の個別フィールドとして並べるよりも、一つの値にまとめるほうが凝集度は高くなる。テーブルのカラム数は変わらなくても、オブジェクトモデルから住所というまとまりを読み取れる。

Jakarta Persistence 3.2からは、標準仕様でJavaの`record`を埋め込み型に使える。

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
            throw new IllegalArgumentException("住所の各項目にnullは指定できません");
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

`record`は各コンポーネントの参照を固定し、値に基づく`equals()`と`hashCode()`を提供する。ここではすべての要素が不変の`String`なので、住所全体も不変になる。可変のリストを持たせる場合は防御的コピーも必要だ。通常のクラスで実装するなら、すべてのフィールドをコンストラクタで受け取り、setterを設けず、値に基づいて`equals()`と`hashCode()`を実装する。

同じエンティティに同じ値型を二回埋め込むとカラム名が重複する。`@AttributeOverride`でカラム名を変更しよう。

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

### 発送時の住所をどう残すか

会員が引っ越しても、発送済みの注文の配送先は変わってはいけない。会員と配送情報で可変の住所オブジェクトを共有すると、`setCity()`を一度呼んだだけで両方の住所が変わってしまう。上の不変な`Address`を使えば、配送先には注文時の値を残したまま、会員の住所だけを置き換えられる。

```java
Address home = new Address("ソウル", "漢江路", "04300");
Address shippedTo = new Address("ソウル", "漢江路", "04300");
System.out.println(home == shippedTo);      // false
System.out.println(home.equals(shippedTo)); // true

member.moveTo(home);
member.moveTo(new Address("釜山", "中央大路", "48000"));
System.out.println(member.getHomeAddress().city()); // 釜山
System.out.println(shippedTo.city());               // ソウル
```

同じ住所かどうかは`equals()`で判定する。`HashSet`で同じ値を持つ要素を検索・削除するには、`hashCode()`も同じ基準で計算する必要がある。一方、注文明細は数量が変わっても同じ明細だ。このように変更前後を通じて一つの対象を追跡する場合に、識別子が必要になる。

### 値型のコレクションの限界

```java
@ElementCollection(fetch = FetchType.LAZY)
@CollectionTable(
    name = "member_tag",
    joinColumns = @JoinColumn(name = "member_id")
)
@Column(name = "tag", nullable = false)
private Set<String> tags = new HashSet<>();
```

`@ElementCollection`は個別の識別子を持たない値の集まりを表す。タグや権限コードのように、親に完全に従属し件数が限られる場合に便利だ。ただし複数の属性からなる値のコレクションでは特定の行を識別しにくい。変更時に、実装が親にひも付く行をすべて削除してから再登録することがある。

たとえば会員のタグを一つ変更するには、`tags.remove("入門")`と`tags.add("実践")`を呼ぶ。`Set<String>`なら会員IDとタグで一行を識別できる。一方、順序を表すカラムがなく、同じ住所が重複し得る`List<Address>`では、どの行が変わったか分かりにくい。`@ElementCollection`のデフォルトは`LAZY`であり、個別に`persist()`しなくても所有者と一緒に保存・削除される。

配送先履歴のうち「先月登録した住所一件」だけを修正したいなら、`AddressHistory`にIDと登録日を持たせ、その中に`Address`を埋め込む。住所という値と履歴一件のライフサイクルを分けられる。

次のいずれかに当てはまるなら、独立したエンティティと`@OneToMany`の組み合わせを検討する。

- コレクションの要素が多い。
- 一つの要素を頻繁に変更したり、個別に検索したりする。
- 要素の変更履歴や作成日時を追跡する。
- 他のエンティティからも同じ要素を参照する。
- 固有の識別子と楽観ロックが必要になる。

## プロキシ、遅延ロードと検索性能

### `find()`と`getReference()`

`find()`はエンティティの状態を取得し、該当する行がなければ`null`を返す。`getReference()`は識別子から参照を得る。現在のコンテキストにそのエンティティがあれば、すでに管理しているオブジェクトが返ることもある。なければHibernateは通常プロキシを作り、状態が必要になった時点で検索する。

登録済みの会員のIDを使い、新しい永続化コンテキストで試してみよう。`PersistenceUnitUtil`の`isLoaded()`で初期化済みか確認し、Jakarta Persistence 3.2で追加された`load()`で明示的に初期化できる。

```java
var util = emf.getPersistenceUnitUtil();
Member ref = em.getReference(Member.class, memberId);
System.out.println(util.isLoaded(ref));                 // この環境ではfalse
util.load(ref);                                         // SELECT
System.out.println(util.isLoaded(ref));                 // true
System.out.println(util.getClass(ref) == Member.class); // true
System.out.println(util.isInstance(ref, Member.class)); // true
System.out.println(ref == em.find(Member.class, memberId)); // true
```

初期化後も最初に受け取った参照は変わらない。`ref.getClass()`が返すのはプロキシの実装クラスかもしれない。実際のエンティティの型を調べる`util.getClass()`と`util.isInstance()`は、継承関係などによっては初期化を伴うことがある。ロード済みかどうかは`isLoaded()`で別途確認する。

`load()`を明示的に呼ばずに、初めて`getName()`を呼んだときも同様の処理が行われる。

{{< mermaid >}}
sequenceDiagram
    participant A as アプリケーション
    participant P as Memberのプロキシ
    participant PC as 永続化コンテキスト
    participant DB as データベース
    participant M as 実体のMember

    A->>P: getName()
    P->>PC: 初期化を要求
    PC->>DB: SELECT member WHERE id = ?
    DB-->>PC: 行データ
    PC->>M: エンティティを復元
    P->>M: getName()を委譲
    M-->>A: 名前
{{< /mermaid >}}

エンティティクラスの継承やバイトコード拡張を利用して遅延ロードを実現しているため、次の点に注意する。

- 型の比較に安易に`getClass() ==`を使わない。
- エンティティクラスや遅延ロードに関わるメソッドを`final`にしない。
- プロキシの初期化には開いている永続化コンテキストが必要になる。
- プロキシかどうかを判定するコードをあちこちの業務ロジックに書かない。
- エンティティの`equals`と`hashCode`を実装するときは、プロキシ、永続化前の`null`のID、コレクションでの使い方を考慮する。

エンティティの等価性に唯一の正解はない。可変フィールドやすべての関連をLombokで自動的に比較対象に含めるのは特に危険だ。DBが付与するIDだけでは採番前のエンティティを区別できない。業務上のキーで比較するなら、その値が本当に変わらないかを確認する必要がある。

### 外部キーだけが必要な場合

注文する商品のIDが分かっていて、商品の状態を読み込む必要がなければ、`Product product = em.getReference(Product.class, productId)`のように参照を得て外部キーを設定できる。多態的なマッピングや関連を設定するメソッドの中で商品の状態を参照すると、実際に検索が走る場合もある。

`getReference()`は存在確認には向いていない。存在しないIDを渡すと、状態を読み取る時点で`EntityNotFoundException`が発生したり、保存時に外部キー制約に違反したりすることがある。注文前に販売可能かどうかを確認するなら、商品を取得して検証するほうがよい。

### 関連をロードするタイミングのデフォルト

Jakarta Persistence 3.2では`EAGER`は即時ロードを要求し、`LAZY`は実装に対するヒントとして扱われる。即時ロードを指定しても、結合一回で取得できる保証はない。

| 関連 | 標準のデフォルト | 実務での初期設定の目安 |
| --- | --- | --- |
| `@ManyToOne` | `EAGER` | `LAZY`を明示 |
| `@OneToOne` | `EAGER` | `LAZY`を明示し、SQLを確認 |
| `@OneToMany` | `LAZY` | `LAZY`のまま |
| `@ManyToMany` | `LAZY` | 中間エンティティを使ったマッピングを検討 |

```java
@ManyToOne(fetch = FetchType.LAZY)
private Team team;
```

特にJPQLで会員を検索し、チームを即時ロードする場合、会員一覧を取得した後にチームを別のSQLで取得することがある。関連は遅延ロードでマッピングしておき、どこまで読み込むかを画面ごとに決めてみよう。

### N+1問題を再現するテスト

APIチームに二人、Webチームに一人、QAチームにゼロ人の会員がいる。三人分の所属チーム名を表示するとき、`SELECT`は何回実行されるだろうか。`MemberTest`と同じディレクトリに`TeamQueryTest.java`を作る。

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
            for (String name : List.of("美咲", "真琴", "悠斗")) {
                Member m = new Member(name);
                m.changeTeam(name.equals("悠斗") ? web : api);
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

ポイントは`@BeforeEach`とテスト本体で別々の`EntityManager`を使うことだ。データを登録したコンテキストを再利用すると、チームがすでに一次キャッシュにあり、追加の検索が見えないことがある。バッチフェッチを設定していないこの例で、データの準備後に実行されたSQLを簡略化して示す。

```sql
select id, name, team_id from member order by id;
select id, name from team where id = ?; -- API
select id, name from team where id = ?; -- Web
```

**合計三回**だ。一人目の会員でAPIチームを読み込むと、二人目では同じチームのインスタンスを再利用する。QAチームを参照する会員はいないので、QAは読み込まれない。この条件では、追加の検索回数は新たに参照したチームの種類数に等しい。会員ごとに所属が違えば最大`1 + N`回になる。

### 解決策1　フェッチ結合

テストのJPQLを一行だけ書き換えて、もう一度実行する。

```jpql
select m from Member m left join fetch m.team order by m.id
```

```sql
select m.id, m.name, t.id, t.name
from member m left join team t on t.id = m.team_id
order by m.id;
```

同じ三人分のチーム名を取得するのに、今度は`SELECT`が一回で済む。`left join`ならチームに所属していない会員も結果に残る。そのような会員もテストデータに含める場合は、`getName()`を呼ぶ前に`getTeam()`が`null`かどうかを確認する。

逆にチームから会員一覧をフェッチすると、結果の行数が増える。

```jpql
select t from Team t left join fetch t.members order by t.id
```

| SQLの結果に現れるチーム | 会員 | 返されるチームの会員数 |
| --- | --- | --- |
| API | 美咲 | 2 |
| API | 真琴 | 上と同じチーム |
| Web | 悠斗 | 1 |
| QA | `NULL` | 0 |

DBから四行返ってきても、Hibernate 6以降ではフェッチ結合によるルートエンティティの重複が結果リストから取り除かれ、三チームが返る。この重複を除くために`distinct`を追加する必要はない。一方、チーム名というスカラー値の重複を除く`select distinct t.name`には引き続き意味がある。

複数のコレクションを並行してフェッチすると、たとえば一チームの会員十人とお知らせ五件の組み合わせで最大五十行に膨らむ。Hibernateで順序を示すインデックスのない二つのbagコレクションを同時にフェッチすると、`MultipleBagFetchException`が発生することもある。`Set`に変えてもSQLの行数は減らない。

### 解決策2　エンティティグラフ

JPQLを変えずに、特定の検索でどの関連を読み込むか指定できる。

```java
EntityGraph<Member> graph = em.createEntityGraph(Member.class);
graph.addAttributeNodes("team");

List<Member> members = em.createQuery(
        "select m from Member m order by m.id", Member.class
    )
    .setHint("jakarta.persistence.fetchgraph", graph)
    .getResultList();
```

`@NamedEntityGraph`で静的に定義して再利用することもできる。グラフを指定しても一度の結合で取得できるとは限らない。実際のSQLとクエリの回数をテストで確認しよう。

### 解決策3　バッチフェッチ

結合すると結果の行数が増えすぎる場合は、複数のコレクションやプロキシのIDをまとめて後続のクエリで取得できる。

```java
// JpaConfigでファクトリを作る前に追加
configuration.property("hibernate.default_batch_fetch_size", 100);
```

```sql
SELECT ... FROM team WHERE id IN (?, ?, ?, ...);
```

`100`は一度に読み込む対象の件数の上限だ。Hibernateは同じコンテキスト内で初期化を待っている同種のプロキシやコレクションをまとめて検索する。特定のコレクションだけを調整するなら、`Team.members`フィールドにHibernateの`@BatchSize(size = 100)`を付けられる。DBの方言によっては実際のSQLに`IN`の代わりに配列パラメータを使うこともある。

### コレクションのフェッチ結合とページング

「一チームとその会員全員」を表示する画面を考えてみよう。先ほどのSQLの結果四行にそのまま`limit 1`を適用すると、APIチームの会員が一人欠けてしまう。**どのチームをページに含めるかを先に決める**必要がある。

Jakarta Persistence 3.2では、コレクションのフェッチ結合に`setFirstResult()`や`setMaxResults()`を適用した結果は定義されていない。Hibernate 7.4では、DBがサブクエリ内の行数制限をサポートし、ルートエンティティを先にページングできる場合、次のように処理する。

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

H2で実行されたSQLの別名とカラムを整理した。サブクエリでAPIチーム一件を選び、外側の結合でそのチームの会員二人を両方とも取得している。

```sql
select t.id, t.name, m.id, m.name
from (
    select id, name from team
    order by id offset ? rows fetch first ? rows only
) t
left join member m on m.team_id = t.id
order by t.id;
```

#### 会員名で並べ替えるとどうなるか

次は違いを再現するための**Hibernate固有のHQL**だ。標準JPQLではフェッチ結合の対象に別名を付けることはできない。上の例のクエリ文字列だけを変更し、同じように`setMaxResults(1)`を適用する。

```jpql
select t from Team t left join fetch t.members m order by m.name
```

会員名が分からないと並べ替えができないため、チームテーブルだけでは順序が決まらない。同じH2とHibernate 7.4.13.Finalの組み合わせで、次の差が出た。

| 並べ替えの基準 | SQLの行数制限 | 一チームを返すために読み込んだ行 |
| --- | --- | --- |
| `order by t.id` | チームのサブクエリに適用 | APIチームの二行 |
| `order by m.name` | なし | 全四行 |

二つ目のクエリでは`HHH90003004`という警告が出て、全件を読み込んだ後にメモリ上でページを切り出していた。**戻り値のリストのサイズだけを検証すると、この違いを見逃す。** テストでこれを例外として検知するには、ファクトリを作る前に次のオプションを有効にする。

```java
configuration.property(
    "hibernate.query.fail_on_pagination_over_collection_fetch", true);
```

#### 何を単位にページを区切るか

会員一覧を表示するなら、`Member`をルートにして`m.team`をフェッチし、ページングする。チーム一覧なら、チームだけをページングしてから会員をバッチフェッチする方法がある。次のように、チームIDの取得とコレクションの取得を分けてもよい。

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

空のページでは二つ目のクエリを省略する。`IN`は渡したIDの順序を保証しないため、両方のクエリで同じ並べ替え条件を指定した。チームを会員名順に並べたい場合は、「チーム内で先頭に来る名前」などチームごとに一つの値が決まる基準を定義し、最初のクエリで`min(m.name)`とチームIDを使って順序を決める。会員がいないチームの表示位置も決めておこう。

### トランザクション外の遅延ロードとOSIV

永続化コンテキストを閉じた後で、コントローラやJSONシリアライザが未初期化の関連にアクセスすると、Hibernateの`LazyInitializationException`が発生することがある。これを避けるためにOpen Session in View（OSIV）を有効にすると、画面のレンダリング中にもDB接続が必要になったり、想定外のSQLが発行されたりする。

次の流れを基本にすると、どこでデータを取得するのかが明確になる。

1. サービスのトランザクション内で必要なデータを取得する。
2. フェッチ結合、エンティティグラフ、DTOプロジェクションで取得範囲を明示する。
3. トランザクション内でレスポンス用のDTOに変換する。
4. Web層にはDTOを返す。

## JPQLでオブジェクトモデルを検索する

### 目的に合った検索方法を選ぶ

主キーで会員を一人探す場合と、チーム別の会員統計を出す場合では、適した手段が異なる。HibernateのHQL（Hibernate Query Language）は、標準JPQLに独自の構文を加えたクエリ言語だ。

| 方法 | 適した場面 | 注意点 |
| --- | --- | --- |
| `find()`とオブジェクトグラフの探索 | 主キーでの一件取得、読み込み済みの関連へのアクセス | 一覧で無計画に関連をたどるとN+1問題が起きる。 |
| JPQL/HQL | エンティティ中心の静的なクエリ、フェッチ結合 | 文字列で書くためリファクタリング時に見落としが生じやすい。HQL拡張の移植性も確認する。 |
| Criteria API | 標準APIだけで動的クエリを組み立てる場合 | 型安全に書けるが、コードが長くなりがちだ。 |
| QueryDSL | 複雑な動的条件を型安全に記述する場合 | 依存関係の追加とQクラスの生成設定が必要になる。 |
| ネイティブSQL | DB固有の関数、CTE、ウィンドウ関数、チューニング済みのSQL | DBへの依存と結果のマッピング作業が生じる。 |
| JDBC・jOOQ・MyBatis | 大量のバッチ処理、SQL中心の帳票、DB固有の高度な機能 | JPAと併用するときはフラッシュのタイミングと同じトランザクションに参加しているかを確認する。 |

### 同じトランザクションのJDBCから新規会員が見えない理由

`em.createNativeQuery()`ではSQLを自分で書いても、実行を管理するのはJPAだ。一方、JDBCに直接渡したSQLがどのテーブルを読むか、Hibernateには分からない。Jakarta Persistence 3.2の`runWithConnection()`で同じトランザクションの接続を使い、結果を確認しよう。

```java
Member member = new Member("美月");
em.persist(member);
// 二回目はここでem.flush()を呼ぶ。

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

最初の実習のシーケンスを使ったマッピングでは、フラッシュ前は`0`、フラッシュ後は`1`になった。すでにIDがあっても`INSERT`はまだ実行されていなかったからだ。`IDENTITY`のように保存時点で`INSERT`が実行済みなら結果は変わる。

自分で作ったステートメントと結果セットだけを閉じ、渡された接続のクローズやコミットはJPAに任せる。逆に、JDBCで変更した値も管理中のオブジェクトには自動で反映されない。残したい変更を先にフラッシュし、JDBCの処理後に`refresh()`で対象を読み直すか、`clear()`の後に再取得する。

### JPQLとSQLの違い

JPQLでは**エンティティ名と属性名**を使う。実行時にHibernateがDBの方言に合わせたSQLに変換する。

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

- `Member`はエンティティ名を指す。テーブル名と同じとは限らない。
- `m.age`と`m.name`はエンティティの属性を指す。カラム名とは区別する。
- エンティティ名と属性名は大文字と小文字を区別する。
- 値を文字列として連結せず、`:name`のようにパラメータをバインドする。

`?1`のような位置パラメータも使える。名前付きパラメータのほうが読みやすく、修正時に順序を取り違えにくい。

### 結果を取得するAPI

`em.createQuery(jpql, Member.class)`の戻り値の型は`TypedQuery<Member>`だ。第二引数を省略すると`Query`が返るので、結果の型を自分で確認する必要がある。

| メソッド | 0件 | 1件 | 複数件 |
| --- | --- | --- | --- |
| `getResultList()` | 空のリスト | 要素が一つのリスト | 結果のリスト |
| `getSingleResult()` | `NoResultException` | 一件の結果 | `NonUniqueResultException` |
| `getSingleResultOrNull()` | `null` | 一件の結果 | `NonUniqueResultException` |

Jakarta Persistence 3.2では、該当データがない場合も想定した一件検索に`getSingleResultOrNull()`を使える。

```java
Member member = em.createQuery("""
        select m
        from Member m
        where m.email = :email
        """, Member.class)
    .setParameter("email", email)
    .getSingleResultOrNull();
```

二件以上の結果があれば引き続き例外になる。一件に限ることが業務上の前提なら、DBにもユニーク制約を設けて保証する。

### プロジェクションとDTOの取得

`select`に何を指定するかで結果が変わる。次の各クエリを同じトランザクション内で実行するとしよう。

| 選択した値 | 結果 | 変更検知 |
| --- | --- | --- |
| `select m from Member m` | 会員エンティティ | 対象になる |
| `select m.homeAddress from Member m` | 埋め込み型の住所 | 取得結果自体は管理されない |
| `select m.name from Member m` | 文字列 | 対象外 |
| `select m.id, m.name from Member m` | デフォルトでは一行ごとに`Object[]` | 二つのスカラー値はいずれも対象外 |

一覧にID、会員名、チーム名だけが必要なら、その三つの値でDTOを作る。次のレコードは`blog.jpa`パッケージに置く。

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

標準JPQLのコンストラクタ式ではDTOの完全修飾クラス名を指定し、引数の順序と型をコンストラクタに合わせる。Hibernateでは`select m.id, m.name, t.name`と結果の型`MemberSummary.class`だけを指定しても、対応するコンストラクタを呼び出せる。こちらは実装固有の拡張だ。どちらの書き方でも、内部結合を使うとチームのない会員は除外される。

### 結合を明示する

単一値の関連をドットでたどり、さらにその属性を参照すると、暗黙の内部結合が発生する。

```jpql
select m.team.name
from Member m
```

次のように結合を明示するとSQLの構造や別名が分かりやすくなり、外部結合にするかどうかも指定できる。

```jpql
select t.name
from Member m
join m.team t
```

コレクションを表すパスから、そのまま要素の属性をたどることはできない。

```jpql
-- 誤った例
select t.members.name
from Team t
```

コレクションを結合し、要素に別名を付けて参照する。

```jpql
select m.name
from Team t
join t.members m
```

### 会員がゼロ人のチームも集計する

先ほどの三チームで、名前が「琴」で終わる会員を数えてみよう。一人もいない場合は0と表示したい。

```java
var rows = em.createQuery("""
        select t.name, count(m)
        from Team t left join t.members m on m.name like :pattern
        group by t.id, t.name
        order by t.id
        """, Object[].class)
    .setParameter("pattern", "%琴")
    .getResultList();
```

| チーム | 名前の条件を`ON`に書いた場合 | 同じ条件を`WHERE`に移した場合 |
| --- | --- | --- |
| API | 1（真琴） | 1 |
| Web | 0 | 結果から除外 |
| QA | 0 | 結果から除外 |

`ON`はどの会員を結び付けるかを決める。`LEFT JOIN`は左側のチームを残し、`count(m)`は結合できた会員だけを数える。`WHERE`は結合後の行を絞るため、名前の条件に一致する会員がいないチームは消える。集計後に会員が一人以上いるグループだけを残すなら、`group by`の後に`having count(m) >= 1`を指定する。`count`の結果は`Long`だ。

Jakarta Persistence 3.2からは、マッピングされたパスを使わずにエンティティを直接結合する`left join Member m on m.team = t`も標準構文になった。`Team.members`がなくても使える。

### エンティティをパラメータに渡すとどんなSQLになるか

```java
Team team = em.getReference(Team.class, teamId);
Long count = em.createQuery(
        "select count(m) from Member m where m.team = :team", Long.class)
    .setParameter("team", team)
    .getSingleResult();
```

チーム全体を比較しているように見えても、SQLでは`where member.team_id = ?`に変換される。このマッピングでは`m.team.id`だけを参照する場合も会員テーブルの外部キーを使える。一方、`m.team.name`はチームテーブルにある値なので結合が必要だ。

### 条件に合うチームの会員全員を取得する

「美咲がいるチームと、そのチームの**会員全員**」を取得したいとする。HQLでフェッチ結合の対象に別名を付けて`where m.name = :name`で絞ると、APIチームの会員一覧に美咲だけが入り、真琴が抜け落ちる場合がある。一部しか読み込んでいないコレクションが初期化済みと扱われることが問題だ。

```jpql
select t from Team t
left join fetch t.members
where exists (
    select m.id from Member m
    where m.team = t and m.name = :name
)
```

`exists`で対象チームを選び、外側のフェッチ結合でそのチームの会員全員を取得する。先ほどのテストで`:name`に「美咲」を渡すと、APIチーム一件と会員二人が返る。名前の一致する会員の行だけが必要なら、通常の結合とDTOによる取得が適している。

### 通常の結合とフェッチ結合の違い

```jpql
select m from Member m join m.team t where t.name = :teamName
```

通常の結合は、チーム名で会員を絞り込むために使っている。このクエリだけでは`m.team`が初期化済みとは限らない。同じ条件でチームまで読み込みたいならフェッチ結合を使う。

```jpql
select m from Member m join fetch m.team where m.team.name = :teamName
```

### ページング

JPAのAPIは、DBによる`LIMIT`、`OFFSET`、`ROWNUM`、`FETCH FIRST`などの構文の違いを吸収する。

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

`setFirstResult()`は0から数える。このコードは先頭の40件を飛ばして最大20件を取得する。H2では`offset ? rows fetch first ? rows only`のようなSQLに変換される。

並べ替えの基準が一意に決まらないと、ページをまたいで重複や抜けが生じることがある。`order by createdAt desc, id desc`のように最後に一意なキーを含める。後ろのページほど遅くなるオフセット方式に代えて、前のページで最後に取得したキーを条件に渡すキーセットページング（keyset pagination）も検討したい。

### 条件式と関数で画面の表示値を作る

チームに所属していない会員と、所属チームの名前が空文字列の会員をどちらも「未割り当て」と表示してみよう。チームに所属していない会員も結果に残すには`left join`が必要だ。

```jpql
select m.name,
       coalesce(nullif(t.name, ''), '未割り当て'),
       case when t.id is null then 'チームを選択' else 'チームを変更' end
from Member m left join m.team t
order by m.id
```

`nullif`は二つの値が同じなら`null`を返す。`coalesce`は先頭から順に見て、最初に`null`以外の値を選ぶ。名前が空でも実際にチームがひも付いていれば、`case`の結果は「チームを変更」になる。表示名と所属の有無を別々に判定するのはこのためだ。

会員一覧をすべて読み込まずにチームごとの人数だけを知りたいなら、`select t.name, size(t.members) from Team t`も使える。期間や状態で絞る場合は、先ほどの`left join ... on`と`group by`で集計するほうが分かりやすい。

### サブクエリとJakarta Persistence 3.2のJPQL

標準JPQLでサブクエリを使えるのは`WHERE`句と`HAVING`句だ。次のクエリは全体の平均年齢より年上の会員を検索する。

```jpql
select m
from Member m
where m.age > (
    select avg(m2.age)
    from Member m2
)
```

HibernateのHQLでは`FROM`句のサブクエリやCTEなど、標準JPQLの範囲を超える構文も使える。便利だが、他の実装に移行する可能性があるなら、HQLの拡張を使った箇所がコードから分かるようにしておく。

Jakarta Persistence 3.2では次のクエリ機能が追加された。

- `union`、`intersect`、`except`の集合演算
- `cast`、`left`、`right`、`replace`関数
- 文字列の連結演算子`||`
- `id()`、`version()`関数
- `ORDER BY ... NULLS FIRST/LAST`

```jpql
select m.name from Member m
union
select t.name from Team t
```

`union`は会員名とチーム名を合わせた結果から重複を除く。重複も残すには`union all`を使う。各クエリの結果の列数と、各位置に対応する型が一致する必要がある。

日付から年を取り出す`extract(year from m.createdAt)`のように、まず標準関数で実現できるか確認する。DB固有の関数が必要なら`function('関数名', ...)`を使う。戻り値の型や変換規則もHibernateに伝える必要があれば、`FunctionContributor`で登録できる。

### ポリモーフィッククエリ

先ほどの`Product`に`Book`や`Movie`などのサブタイプがあるとしよう。`type()`で検索対象を限定し、`treat()`でサブタイプ固有の属性にアクセスできる。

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

生成されるSQLは継承戦略に大きく左右される。`TABLE_PER_CLASS`では複数テーブルの`UNION`、`JOINED`では結合が発生し得る。親の型を使った横断検索が多いなら、必ず実行計画を確認する。

### Named Query

静的なJPQLをアプリケーションの起動時に検証し、名前を付けて再利用できる。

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

Spring Data JPAのメソッド名から生成するクエリや`@Query`、QueryDSLを使うプロジェクトでは、Named Queryを直接使う機会は少ないかもしれない。それでも起動時に検証できる利点は残る。

### 一括更新の直後に古い値が見える理由

複数の会員名をまとめて変更する場合、エンティティを一件ずつ検索せずに`update Member m set ... where ...`を実行できる。動作の違いを分かりやすくするため、先ほどの`TeamQueryTest`で「美咲」一人だけを対象に試してみよう。

```java
Member before = em.createQuery(
        "select m from Member m where m.name = :name", Member.class)
    .setParameter("name", "美咲")
    .getSingleResult();
Long id = before.getId();

em.flush(); // ここまでの変更をDBに反映する。
int changed = em.createQuery("""
        update Member m set m.name = :name where m.id = :id
        """)
    .setParameter("name", "美月")
    .setParameter("id", id)
    .executeUpdate();

System.out.println(changed);                            // 1
System.out.println(em.find(Member.class, id).getName()); // 美咲
em.clear();
System.out.println(em.find(Member.class, id).getName()); // 美月
```

`executeUpdate()`は影響を受けたエンティティの数を返す。条件に合う行が一件でも、一括更新ではDBを直接書き換える。最初の`find()`は管理中の`before`を返すので、古い名前が残っている。`clear()`を呼んでも元のオブジェクトの値は変わらない。新しい名前を確認するには、**再取得したオブジェクト**を見る必要がある。

一括操作では個々のエンティティの変更検知やコールバックを経由しない。標準JPQLでは`@Version`の検査やインクリメントも自動では行われない。バージョンの競合を検知するなら、更新前のバージョンを条件に含め、更新時にバージョンも上げて、影響を受けた件数を確認する。一括操作を別のトランザクションで先に済ませるか、それまでの変更をフラッシュした後に一括操作と`clear()`をまとめて実行する。

## Spring Data JPAではどう動くか

最後に、Springがトランザクションを管理する別のアプリケーションでの例を見てみよう。登録情報と所属チームをマッピングした`Member`を使う。会員の更新にはエンティティが必要だが、読み取り専用の一覧には先ほどの`MemberSummary`があればよい。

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

最初の実習で`emf.runInTransaction()`の中に書いた名前変更の処理をサービスメソッドに移す。Springの`@Transactional`を付け、外部からサービスのBeanを介して呼び出す。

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

`findById()`で取得した会員は、サービスのトランザクション内で引き続き管理される。正常にコミットするときに変更検知が働くので、ここでもう一度`save()`を呼ぶ必要はない。取得と変更が別々のトランザクションに分かれ、その間にオブジェクトが分離されていれば、同じ結果は期待できない。

`save()`はエンティティが新規かどうかを判定し、`persist()`または`merge()`を呼び出す。デフォルトでは、プリミティブ型以外のバージョンフィールドがあれば、その値が`null`かどうかを調べる。そのようなフィールドがなければIDが`null`かどうかで判断する。IDを手動で割り当て、バージョンがプリミティブ型のモデルでは、新しいオブジェクトにもすでにIDがある。この場合は`Persistable.isNew()`の実装を検討する。

### SQLログから原因を絞り込む

| 症状 | 最初に確認すること |
| --- | --- |
| 名前を変えたのに`UPDATE`が出ない | トランザクション境界、`em.contains()`、最後のフラッシュ前に`clear()`を呼んでいないか |
| 再取得したら元のチームに戻った | `Member.team`を変更したか、`UPDATE`に`team_id`が含まれるか |
| テストでは一回なのにAPIではクエリが増える | データの準備と検索で同じコンテキストを使っていないか、シリアライズ時に関連を遅延ロードしていないか |
| 一ページの取得でメモリ使用量が急増する | SQLの行数制限、`HHH90003004`、複数のコレクションの結合 |
| 一括更新が成功したのに古い値が見える | 管理中のオブジェクトをそのまま読み直していないか |

## 本番運用前のチェックリスト

### モデリング

- 識別子、ライフサイクル、共有の有無でエンティティと値型を区別したか。
- 各外部キーに必要なDB制約とインデックスがあるか。
- 多対多を中間エンティティで表現したか。
- 逆方向にもたどる必要がある場合だけ双方向の関連を追加したか。
- `cascade`や`orphanRemoval`が集約の境界を越えていないか。

### トランザクションと並行処理

- サービスのユースケースごとにトランザクション境界が明確か。
- `EntityManager`やエンティティを複数のスレッドで共有していないか。
- 同時更新による変更の消失を防ぎたいエンティティに`@Version`があるか。
- DBのロックを保持したまま外部APIの応答を長時間待っていないか。
- 一括操作の後に一次キャッシュをクリアしているか。

### 検索と性能

- 一覧を取得する際のクエリ数を統合テストで確認したか。
- すべての多対一・一対一の関連に`LAZY`を明示したか。
- フェッチ結合、エンティティグラフ、バッチフェッチ、DTOを目的に応じて使い分けているか。
- 複数のコレクションを並行してフェッチした結果、直積が発生していないか。
- ページングの並べ替え条件に一意なキーを含めたか。
- 本番DBの実際の実行計画とインデックスを確認したか。

### スキーマと運用

- 本番のDDLはFlywayやLiquibaseなどでバージョン管理して適用しているか。
- SQLやバインド値のログ出力を開発・テスト環境に限り、安全に設定したか。
- パスワードや個人情報がログに出ていないか。
- DBの方言を変える際にページング、関数、ロック、ID生成戦略を再検証しているか。
- ORMのバージョンを上げる際に移行ガイドを確認し、生成されるSQLの回帰テストを行っているか。

{{< conclusion >}}
最初の問いに戻ろう。`find()`で新しい名前が見えたというだけでは、`UPDATE`が実行されたかは分からない。**同じインスタンスかどうかは`assertSame()`で、DBに送った値は`flush()`と`clear()`の後の再取得で、コミットの結果は新しいトランザクションで確認する。** 関連付けやJPQLでも、Javaオブジェクト、SQL、再取得した結果を並べてみると、どこで想定と違ったのかを見つけやすい。
{{< /conclusion >}}

## 参考資料

- キム・ヨンハン『Java ORM標準JPAプログラミング』改訂版講義資料、第2〜13章
- [Jakarta Persistence 3.2の変更点](https://jakarta.ee/specifications/persistence/3.2/)と[仕様書](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html)
- [Hibernate ORM 7.4 ユーザーガイド](https://docs.hibernate.org/orm/7.4/userguide/html_single/)
- [Hibernate ORM 7.4 クエリ言語ガイド](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/)
- [Hibernate ORM 7.4のフェッチ結合とページングの変更点](https://docs.hibernate.org/orm/7.4/whats-new/)
- [Spring BootのGradle依存関係管理](https://docs.spring.io/spring-boot/gradle-plugin/managing-dependencies.html)
- [Spring Data JPAのエンティティの保存と新規判定](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [GradleとJavaの互換性一覧](https://docs.gradle.org/current/userguide/compatibility.html)
- [H2データベースの接続方式](https://www.h2database.com/html/features.html)
