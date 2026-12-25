---
title: "JPA完全攻略 Part 2　Spring BootとJPAで書店の注文機能を実装する"
date: 2026-12-25
draft: false
description: "Java 25とSpring Boot 4.1.2で書店の注文を扱うWebアプリケーションを作ります。会員登録、商品編集、在庫の引き当て、注文検索、キャンセルを実装し、変更検知とマージの違いをJUnitと実際のSQLで確かめます。"
tags: ["JPA", "Spring Boot", "Hibernate", "Spring MVC", "Thymeleaf", "JUnit", "Java"]
categories: ["Java"]
series: ["JPA完全攻略"]
series_order: 2
showTableOfContents: true
---

会員の佐藤夏美さんが、1冊12,000円の『小さな書店』を2冊注文した。翌日、書店は商品名を『小さな書店 改訂版』に変更し、販売価格を15,000円に引き上げた。さて、夏美さんの注文履歴には、どの書名と金額を表示すればよいだろうか。

商品一覧には改訂版が15,000円で並び、昨日の注文履歴には元の書名と**24,000円**が残るはずだ。ところが、注文金額を`item.getPrice() * count`で計算すると、過去の注文まで30,000円に変わってしまう。もっと気づきにくい問題もある。注文前に開いておいた商品編集画面で価格だけを変更したつもりが、在庫が8冊から10冊に戻ってしまうことがある。

今回は[Part 1で学んだ永続化コンテキストと関連付け](/ja/posts/jpa-complete-guide-part-1/)をWebアプリケーションで使ってみよう。書店の注文を1件追いながら、どの時点の値を保存するか、どこまでを一つのトランザクションにまとめるか、画面に何を渡すかを考える。

## 完成した書店で注文してみる

[街角書店のサンプルプロジェクトをダウンロード](shop-ja.zip)

ZIPファイルにはGradle Wrapper、Javaのソースコード、Thymeleafのテンプレート、テストが入っている。本文では要点を抜粋しているので、各クラスの全体はサンプルプロジェクトで確認してほしい。

JDK 25を用意してZIPファイルを展開し、`shop`ディレクトリで次のコマンドを実行する。初回はGradleと依存ライブラリをダウンロードするため、インターネット接続が必要だ。

```bash
java -version
./gradlew --version
./gradlew test
./gradlew bootRun
```

Windows PowerShellでは`./gradlew`の代わりに`.\gradlew.bat`を使う。macOSやLinuxで実行権限のエラーが出たら、`chmod +x gradlew`を一度実行する。テスト用のデータはテスト内で作成する。サーバーを起動すると、会員も商品も未登録の状態で書店が開く。

ブラウザで`http://127.0.0.1:8080/`を開き、順番に試してみよう。

| 画面での操作 | 確認すること |
| --- | --- |
| 「会員登録」で佐藤夏美、札幌市、中央区北一条西1丁目、0600001を入力 | 会員一覧で郵便番号の先頭の0が表示される。 |
| 「商品登録」で小さな書店、12000、10、山田文、9780000000019を入力 | 初期在庫は10冊。 |
| 「商品注文」で佐藤夏美と小さな書店を選んで2冊注文 | 注文金額は24,000円、残りの在庫は8冊。 |
| 商品一覧から書名を小さな書店 改訂版、価格を15000に変更 | 新しい価格が表示され、在庫は8冊のまま。 |
| 注文一覧で会員名に「夏美」と入力し、注文状況を「注文」にして検索 | 書名は小さな書店、単価は12,000円。 |
| 「注文をキャンセル」を押して商品一覧を確認 | 注文履歴は残り、在庫は10冊に戻る。 |

![販売価格の変更後も、佐藤夏美さんの注文には『小さな書店』2冊と注文金額24,000円が記録されている。](orders-ja.png)

ログイン、権限チェック、決済、実際の配送システムとの連携は省略した。ローカル環境で架空のデータを使って試そう。`Ctrl+C`でサーバーを停止するとインメモリDBのデータも消える。

## Part 1の構成をWebアプリケーションに移す

### 講義とサンプルのバージョンの違い

講義の動画はSpring Boot 2.x、補足資料の`build.gradle`は3.4.4とJava 17を前提にしている。Part 1ではBoot 4.1.2のBOMで依存ライブラリのバージョンをそろえ、Javaの`main()`でJPAを直接起動した。今回は**同じBOMとJava 25を使ってSpring Bootアプリケーションを起動する。** 会員、商品、注文の機能は新しいプロジェクトに実装するので、Part 1のソースをコピーする必要はない。

| 項目 | 以前のサンプルや講義資料 | 今回のプロジェクト |
| --- | --- | --- |
| Web | `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| 永続化 | `javax.persistence`と`jakarta.persistence`が混在 | `EntityManager`も`PersistenceContext`も`jakarta.persistence` |
| 入力検証 | `javax.validation` | `jakarta.validation`とValidationスターター |
| テスト | JUnit 4の`@RunWith`、補足資料ではJUnit 5 | JUnit Jupiter 6.0.3と`@SpringBootTest` |
| H2 | 別のサーバーにTCPで接続 | アプリケーション内でH2 2.4.240を実行 |
| トランザクション | Part 1の`emf.callInTransaction()` | サービスの`@Transactional` |

[Boot 4.1のスターター一覧](https://docs.spring.io/spring-boot/4.1/reference/using/build-systems.html)では`starter-web`が非推奨になっている。新しいMVCプロジェクトには`starter-webmvc`を使う。また、講義の会員リポジトリの例のように`EntityManager`だけを変更し、`javax.persistence.PersistenceContext`を残すとビルドに失敗する。一方、`javax.sql.DataSource`はJava標準ライブラリに含まれるのでそのまま使う。

### Gradleの設定と実際のバージョンを確認する

Spring Initializrから作成する場合はGradle - Groovy、Java、Spring Web、Thymeleaf、Spring Data JPA、Validation、H2 Databaseを選ぶ。生成時期によってバージョンが変わるため、サンプルでは次のように固定した。Lombokは使わず、コンストラクタとメソッドを自分で書いている。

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

プラグインの`BOM_COORDINATES`を参照すると、Bootのバージョンを一か所にまとめられる。Part 1で使った`application`プラグインと`JpaMain`の実行設定は不要だ。Bootプラグインが開発用の`bootRun`と実行可能なJARを作る`bootJar`を提供する。

```bash
./gradlew dependencyInsight --dependency hibernate-core --configuration runtimeClasspath
./gradlew dependencyInsight --dependency junit-jupiter-engine --configuration testRuntimeClasspath
```

サンプルで確認した組み合わせはJakarta Persistence 3.2.0、Hibernate ORM 7.4.13.Final、Spring Data JPA 4.1.2、Thymeleaf 3.1.5.RELEASEだ。Java 25でGradleを実行するには[Gradle 9.1.0以降](https://docs.gradle.org/current/userguide/compatibility.html)が必要になる。付属のWrapperは9.9.3を使う。IDEでだけビルドに失敗する場合は、プロジェクトのSDKとGradle JVMをそれぞれ確認しよう。

### EntityManagerを開いて閉じるのは誰か

起点は`src/main/java/blog/shop/ShopApplication.java`だ。他のクラスも`blog.shop`パッケージに置いた。パッケージを分ける場合は、`blog.shop`の下に`domain`、`repository`、`service`、`web`を置くとデフォルトのスキャン対象に入る。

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

Part 1の`PersistenceConfiguration`やエンティティの登録一覧、ファクトリを手動で生成するコードは移さなくてよい。Bootの自動構成がデータソース、`EntityManagerFactory`、トランザクションマネージャーを用意する。自作のリポジトリでは次の二つの型を使う。

```java
import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;
```

`@PersistenceContext`で注入されるのは、現在のトランザクションにひも付く永続化コンテキストに処理を委譲するプロキシだ。同じトランザクション内なら、複数のリポジトリを経由しても同じ会員を同じインスタンスとして扱える。リポジトリで`em.close()`や`em.getTransaction().begin()`を直接呼び出す必要はない。

### H2とSQLログの設定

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

- `jdbc:h2:mem:shop`はこのアプリケーション用のインメモリDBだ。別途H2サーバーを起動する必要はない。サーバーモードに切り替える場合は、講義動画にある`;MVCC=TRUE`オプションを外す。
- `create-drop`は起動時にスキーマを作成し、終了時に削除する。保存しておきたいデータが入っているDBには使わない。
- `org.hibernate.SQL`で実行したSQLを確認する。プレースホルダーの`?`に入る値も見たいときだけ`logging.level.org.hibernate.orm.jdbc.bind`を`trace`に設定する。氏名や住所も出力されるため、実習後は無効にしておこう。
- `open-in-view: false`に設定した。サービスの処理が終わった後、ビューで遅延ロードに頼っている箇所があれば、一覧を表示する段階で気づけるようにするためだ。

ブラウザでH2コンソールを使いたい場合は、Boot 4の[H2コンソールのモジュールと有効化の条件](https://docs.spring.io/spring-boot/4.1/reference/data/sql.html)を確認しよう。Gradleに`runtimeOnly 'org.springframework.boot:spring-boot-h2console'`を追加し、ローカル開発用のプロファイルでだけ`spring.h2.console.enabled=true`を設定する。実行中のアプリのコンソールに同じJDBC URLを入力する。別プロセスで同名のインメモリDBに接続しても、このアプリのデータは見えない。

## ドメインモデルをテーブルに落とし込む

講義の設計には書籍、音楽アルバム、映画に加え、カテゴリの階層や配送も登場する。今回、画面から操作できるのは会員の登録と一覧表示、書籍の登録と編集、注文の作成・検索・キャンセルだ。注文時に会員の住所を配送先にコピーし、配送完了の処理はテストで扱う。

### 一つの注文に複数の書籍を含めるには

一人の会員が何度も注文でき、同じ本が複数の注文に登場することもある。注文と本を直接結び付けるだけでは、昨日その本をいくらで何冊買ったのかを記録する場所がない。そこで注文の明細を1行ずつ`OrderItem`として表現する。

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

図には注文処理に関係する主なカラムだけを示した。Javaのクラス名はPart 1と同じ`PurchaseOrder`とし、テーブル名はSQLの予約語`ORDER`を避けて`orders`にした。講義の`Order`と`orderItems`は、サンプルの`PurchaseOrder`と`lines`にそれぞれ対応する。

| 外部キー | 値を書き込むフィールド | 関連のたどり方と制約 |
| --- | --- | --- |
| `orders.member_id` | `PurchaseOrder.member` | 会員ごとの注文はクエリで検索する。 |
| `orders.delivery_id` | `PurchaseOrder.delivery` | 同じ配送情報を二つの注文が参照しないように一意制約を設ける。 |
| `order_items.order_id` | `OrderItem.order` | `PurchaseOrder.lines`で`mappedBy = "order"`を指定する。 |
| `order_items.item_id` | `OrderItem.item` | キャンセル時にこの参照をたどって在庫を戻す。 |

講義で双方向の関連付けを説明するために用いた`Member.orders`と`Delivery.order`は省略した。一方、注文の合計金額を求めたり、全品目をキャンセルしたりするには、`order.getLines()`で注文から明細をたどる必要がある。この関連は双方向にしておく。

カテゴリを追加するなら、同じテーブルの`parent_id`で親カテゴリを参照できる。カテゴリごとに商品の表示順を指定したいなら、`CategoryItem(category, item, displayOrder)`のような中間エンティティに持たせるとよい。今回使うテーブルは図の五つだ。

### 会員の住所を配送先にコピーする理由

札幌市で本を注文した会員が翌週、横浜市に引っ越したとする。商品をどこに送ったか調べるときに会員の現住所を参照すると、以前の配送先まで横浜市と表示されてしまう。

Jakarta Persistence 3.2では埋め込み型に`record`を使える。三つの文字列を持つ`Address`は作成後に値を書き換えられず、値に基づいて比較できる。郵便番号は先頭の0を残すため文字列で扱う。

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

配送情報も住所を持つ。埋め込みオブジェクトは所有するエンティティの状態の一部なので、一つのインスタンスを二つのエンティティで共有しない。`Delivery`のコンストラクタで住所の三つの値をコピーする。

```java
public Delivery(Address address) {
    this.address = address.copy();
    this.status = DeliveryStatus.READY;
}
```

会員が`moveTo(new Address(...))`で住所を変更しても、配送テーブルの行は変わらない。二つのテーブルにそれぞれ同名の住所カラムが作られる。独立した`address`テーブルや住所IDは存在しない。

### 注文と一緒に保存するものと参照だけするもの

`PurchaseOrder`のフィールドから見ていこう。エンティティにはJPAが呼び出す`protected`の引数なしコンストラクタを用意し、アプリケーションからは後で定義するファクトリメソッドを使う。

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

注文を保存するとき、新しく作成した配送情報と注文明細には`PERSIST`を伝播させる。登録済みの会員と書籍には伝播させない。キャンセル後も取引履歴を残すため、`remove()`を呼んだり明細を空にしたりすることはない。

`mappedBy`はどちらが外部キーを書き込むかを示し、`cascade`はどの永続化操作を伝播させるかを決める。この二つは独立した設定だ。`lines`に明細を追加して保存を伝播させても、`OrderItem.order`に注文を設定しなければ、正しい`order_id`を書き込めない。

## 会員登録の流れからトランザクションの境界を考える

### ブラウザのリクエストからSQLの実行まで

{{< mermaid >}}
flowchart TD
    A["POST /members/new"] --> B["ShopController<br/>フォームのバインドと検証"]
    B -->|入力エラー| F["会員登録画面"]
    B -->|検証成功| C["MemberService.join<br/>書き込みトランザクション"]
    C --> D["MemberRepository<br/>重複チェックとpersist"]
    D --> E[("H2")]
    C -->|コミット成功| G["redirect:/members"]
    G --> H["GET /members<br/>新しいトランザクションで一覧を取得"]
{{< /mermaid >}}

フォームの入力内容が正しければ、コントローラーがサービスに会員登録を依頼する。重複チェックと保存は一度のサービス呼び出しの中で行う。保存に成功した後、ブラウザが改めて送るリクエストで会員一覧を取得する。

### リポジトリの役割

`spring-boot-starter-data-jpa`を追加するとSpring Data JPAも利用できる。ここではPart 1で扱った`persist()`やJPQLがどこで実行されるかを追えるように、`@Repository`を付けたクラスを自分で作った。`existsByName`も自分で実装している。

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
        if (member == null) throw new ShopException("会員が見つかりません。");
        return member;
    }

    public List<Member> findAll() {
        return em.createQuery("select m from Member m order by m.id", Member.class)
                .getResultList();
    }
}
```

同じ名前の会員が存在するかだけを調べるなら、会員情報をすべて取得したり、該当する行を数えたりする必要はない。IDを1件取得できれば十分だ。一方、注文時には住所を配送先にコピーするため、`find()`で会員の情報を取得する。

### サービスの役割

```java
@Service
@Transactional(readOnly = true)
public class MemberService {
    private final MemberRepository members;

    public MemberService(MemberRepository members) { this.members = members; }

    @Transactional
    public Long join(String name, String city, String street, String zipcode) {
        String key = name.strip();
        if (key.isEmpty()) throw new ShopException("氏名を入力してください。");
        if (members.existsByName(key)) throw new ShopException("この氏名はすでに登録されています。");
        Member member = new Member(key, new Address(city, street, zipcode));
        members.save(member);
        return member.getId();
    }

    public List<MemberRow> list() {
        return members.findAll().stream().map(MemberRow::from).toList();
    }
}
```

`@Transactional`には`org.springframework.transaction.annotation.Transactional`を使う。クラス全体をデフォルトで読み取り専用にし、DBに書き込む`join()`でこの設定を上書きした。`readOnly = true`は読み取り処理であることを伝えるヒントだ。アクセス権限の検査や書き込みの禁止を保証する仕組みとしては使えない。

デフォルトのプロキシ方式では、コントローラーが注入された`MemberService`を呼び出すと、Springが新しいトランザクションを開始するか、既存のトランザクションに参加する。同じオブジェクトの中から`this.join(...)`と呼び出すと、プロキシを経由しない。呼び出し元ですでに読み取り専用のトランザクションが始まっていれば、`join()`に付けた書き込み用の設定はその呼び出しでは適用されない。

`persist()`の直後にIDを取得できても、コミットが済んだとは限らない。この例のように呼び出し元がトランザクションを開始していない場合、サービスメソッドが戻り値を用意した後、プロキシがコミットを終えて初めてコントローラーにIDが返る。この段階で制約違反が判明することもある。

### 同じ氏名で二つの登録リクエストが届いたら

実習では氏名の前後の空白を取り除き、同じ名前での登録を禁止する。実際のサービスには同姓同名の人もいるので、ログインIDなど一意であるべき値に適用したいルールだ。

| 時点 | リクエストA | リクエストB |
| --- | --- | --- |
| 1 | 佐藤夏美は未登録 | 佐藤夏美は未登録 |
| 2 | 佐藤夏美を保存してコミット | 保存を試みる |
| 3 | 会員一覧に移動 | 一意制約違反でロールバック |

事前の検索は、登録できない理由を利用者に早く伝えるために役立つ。二つのリクエストが同時にチェックを通過したとき、最後に重複を防ぐのは`members.name`に設定したDBの一意制約だ。既存のテーブルを運用している場合は、スキーマのマイグレーションにもこの制約を盛り込む必要がある。

サンプルではサービスの外側で`DataIntegrityViolationException`を捕捉し、入力し直せるようにしている。整合性違反の原因が必ずしも氏名の重複とは限らないため、この場合は会員情報の保存に失敗したことを伝える。

{{< conclusion >}}
**検証するタイミングはそれぞれ異なる。** フォームで入力形式を確認し、サービスで登録ルールを適用する。DBの制約は、リクエストが同時に届いても一意性を守る。
{{< /conclusion >}}

## 商品登録と在庫管理

### 書籍しか登録しないのにItemを用意する理由

講義では、商品の共通属性を`Item`に、著者とISBNを`Book`に持たせている。音楽アルバムや映画が加わっても、在庫を減らすルールは共通だ。今回は単一テーブル継承を選び、一度の検索で書籍の共通属性と固有の属性を取得できるようにする。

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
        if (stock < 0) throw new ShopException("初期在庫は0以上で入力してください。");
        changeDetails(name, price);
        this.stock = stock;
    }

    // changeDetails、removeStock、addStock、各種ゲッターは省略。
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

商品登録では`BookService`が新しい書籍を作り、`BookRepository.save()`に渡す。このリポジトリの`save()`は`em.persist(book)`を呼ぶだけで、新規登録にだけ使う。

```java
@Transactional
public Long register(String name, int price, int stock, String author, String isbn) {
    Book book = new Book(name, price, stock, author, isbn);
    books.save(book);
    return book.getId();
}
```

実行ログを見ると、`items`の`dtype`には`'BOOK'`が入っている。別のサブタイプを追加すると、その行では`author`や`isbn`に値が入らないことがある。単一テーブルで書籍専用のカラムに一律に`NOT NULL`を付けると、音楽アルバムにも著者やISBNが必要になってしまう。

### 在庫がマイナスにならなければ十分か

在庫が10冊で注文数が-2冊なら、`10 - (-2)`は12になる。残りの在庫が0を下回るかどうかだけを調べると、かえって在庫が増えてしまう。まず注文数が正であることを確認し、次に現在の在庫と比較してから差し引く。

```java
public void removeStock(int count) {
    if (count <= 0) throw new ShopException("数量は1以上で入力してください。");
    if (stock < count) throw new ShopException("在庫が不足しています。");
    stock -= count;
}

public void addStock(int count) {
    if (count <= 0) throw new ShopException("数量は1以上で入力してください。");
    stock = Math.addExact(stock, count);
}
```

商品登録時には在庫切れの本も登録できるよう、在庫数に0を許可する。一方、注文で引き当てる数量も、キャンセルで戻す数量も正でなければならない。この違いがあるため、編集画面から任意の値で在庫を上書きできないようにした。登録後に在庫が変わるのは注文とキャンセルのときだけだ。

## 注文処理と在庫更新を一つのトランザクションにまとめる

### 注文時に確定する値

注文リクエストで受け取るのは会員ID、書籍ID、数量の三つだけだ。ブラウザから送られてきた値を単価に使うと、リクエストを書き換えるだけで価格を操作できてしまう。`OrderService`で会員と書籍をDBから取得し、`PurchaseOrder.create()`に渡す。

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

`PurchaseOrder`は配送情報を用意し、最初の注文明細を作る。この例では、一件の注文に少なくとも一つの品目が必要だ。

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

`new OrderItem(this, item, count)`に注文自身を渡すことで、コンストラクタで外部キーを管理する`order`フィールドを設定できる。作成した注文明細を`lines`にも追加するので、同じトランザクション内で合計を計算しても正しい金額になる。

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

ここで、`item`と`itemName`はそれぞれ異なる問いに答える。

- キャンセル時に**どの商品の在庫を戻すのか。** `item`の参照をたどって現在の商品を取得する。
- 注文時に**どの本をいくらで売ったのか。** `itemName`と`orderPrice`を読む。

価格は円単位の整数で扱う。`int`同士を先に掛けると、値が大きい場合にオーバーフローするおそれがある。そこで、掛け算の前に片方を`long`に変換する。`PurchaseOrder.total()`では`lines.stream().mapToLong(OrderItem::amount).sum()`で明細ごとの金額を合計する。

### saveを一度呼ぶと四つのテーブルが変わる

同じ本を2冊注文したときにアプリケーションのログに出た書き込み用のSQLを見てみよう。検索とシーケンスによる採番は省き、改行を整えた。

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

注文リポジトリが呼んだのは`em.persist(order)`の一回だけだ。新しい配送情報と注文明細は、永続化操作のカスケードによって登録される。書籍は同じトランザクションで取得した管理状態のエンティティなので、在庫の変更を検知して`UPDATE`が実行される。会員は読み込んだだけで、更新する内容がない。

在庫しか変えていないのに、`SET`句に著者とISBNが含まれている。**変更検知は、更新が必要なエンティティを見つける処理だ。** デフォルトの設定では、Hibernateが生成するSQLに変更していないカラムも含まれることがある。ここで著者とISBNがそのまま残るのは、管理中の書籍が元の値を保持しているからだ。後で編集フォームの内容を丸ごとマージする場合と比べてみよう。

### 在庫不足で注文できない場合と保存後に失敗する場合

在庫が10冊のときに11冊注文すると、`removeStock()`は在庫を書き換える前に例外を投げる。在庫が変わっていなければ、ロールバックが正しく動いたと言えるだろうか。まだデータベースに変更を送っていないので、このテストだけでは判断できない。

今度は呼び出し側で`TransactionTemplate`を使ってトランザクションを開始し、注文を保存してから意図的に処理を失敗させる。`PersistenceTest`の`tx`はSpringが注入した`TransactionTemplate`、`em`は`@PersistenceContext`で注入したエンティティマネージャーだ。`book(...)`は在庫10冊の書籍を登録し、そのIDを返す。

```java
@Test
void フラッシュ後に失敗すると注文と在庫の変更が両方ともロールバックされる() {
    Long memberId = members.join("高橋優里", "札幌市", "中央区北一条西1丁目", "0600001");
    Long bookId = book("トランザクション");
    assertThrows(ShopException.class, () -> tx.executeWithoutResult(status -> {
        Long id = orders.order(memberId, bookId, 2);
        em.flush();
        em.clear();
        assertNotNull(em.find(PurchaseOrder.class, id));
        assertEquals(8, em.find(Book.class, bookId).getStock());
        throw new ShopException("注文後にエラー");
    }));
    assertEquals(10, books.find(bookId).stock());
    assertTrue(orders.search("高橋優里", null).isEmpty());
}
```

1. `orders.order()`はデフォルトの伝播方式`REQUIRED`に従い、呼び出し側のトランザクションに参加する。
2. `flush()`でSQLを実行し、`clear()`で一次キャッシュを空にする。同じトランザクション内で読み直すと、新しい注文があり、在庫は8冊になっている。
3. `RuntimeException`を継承した`ShopException`がコールバックの外に伝わると、`TransactionTemplate`がロールバックする。
4. トランザクションが終わってからサービスを再び呼び出すと、注文は残っておらず、在庫は10冊に戻っている。

{{< conclusion >}}
**`flush()`とコミットは区別しよう。** 同じトランザクションでDBを読み直す実験と、トランザクションの終了後に別のリクエストで結果を確かめる実験に分けてみよう。
{{< /conclusion >}}

### キャンセルボタンを二度押すとどうなるか

`OrderService.cancel()`は書き込み用のトランザクションで注文を取得し、`cancel()`を呼ぶ。

```java
@Transactional
public void cancel(Long id) {
    orders.find(id).cancel();
}
```

講義の例にある配送完了のチェックに、もう一つ条件を加えた。キャンセル済みの注文をもう一度処理すると、さらに2冊が在庫に戻って12冊になってしまう。そこで、まず注文の状態を確認する。

```java
public void cancel() {
    if (status == OrderStatus.CANCEL) throw new ShopException("すでにキャンセルされた注文です。");
    if (delivery.getStatus() == DeliveryStatus.COMP) {
        throw new ShopException("配達済みの注文はキャンセルできません。");
    }
    status = OrderStatus.CANCEL;
    lines.forEach(OrderItem::restoreStock);
}
```

| リクエスト直前の状態 | 操作 | 結果 |
| --- | --- | --- |
| 注文前、在庫10冊 | 2冊注文 | `ORDER`、在庫8冊 |
| `ORDER`、配送準備中 | キャンセル | `CANCEL`、在庫10冊 |
| `CANCEL` | 再度キャンセル | 例外が発生し、在庫は10冊のまま |
| 別の注文が`ORDER`、配送完了 | キャンセル | 例外が発生し、その注文で減った在庫は戻らない |

ボタンを隠せば、誤ってもう一度押す可能性は下がる。ただし、別のタブで画面を開いたままにしている場合や、リクエストが再送される場合もある。そこで、キャンセルできるかどうかは注文自身が判断する。状態を変更した後、一つでも在庫を戻せない品目があれば、同じトランザクション内の変更をすべて取り消す。

### 最後の1冊を二人が同時に注文したら

二重キャンセルを防ぐ条件分岐だけでは、同時に届くリクエストに対応できない。二つのトランザクションがどちらも在庫を1冊と読み取れば、両方とも数量のチェックを通過する。そこで商品と注文に`@Version Long version`を持たせ、楽観ロックを使う。

{{< mermaid >}}
sequenceDiagram
    participant A as 注文A
    participant DB as 商品テーブル
    participant B as 注文B
    A->>DB: 在庫を取得
    DB-->>A: 在庫1冊、バージョン3
    B->>DB: 在庫を取得
    DB-->>B: 在庫1冊、バージョン3
    A->>DB: バージョン3なら在庫0冊、バージョン4に更新
    DB-->>A: 1行更新してコミット
    B->>DB: バージョン3なら在庫0冊、バージョン4に更新
    DB-->>B: 更新件数は0件
    Note over B: バージョンの競合で注文Bをロールバック
{{< /mermaid >}}

先ほどの`where id=? and version=?`がこのチェックを担う。例では競合が起きた場合、最新の在庫と価格を確認するよう利用者に案内する。競合を検知した後、すでに失敗したトランザクション内で保存を繰り返すことはしない。

楽観ロックで防げる問題には限りがある。在庫が十分にあるときに同じ注文リクエストを順に二回送れば、どちらの注文も成立する。利用者が一度だけ決済するつもりで出した注文を一件に抑えるには、リクエストごとの一意なキーとDB制約を別途設計する必要がある。実際の配送処理を加えるなら、配送完了とキャンセルの両方で同じ注文のバージョンを検査するようにする。この例で配送完了の状態を設定するのはテストだけだ。

## 商品の編集で変更検知とマージを比較する

### 編集フォームを開くときと保存するときは別のリクエスト

最初のリクエスト`GET /items/1/edit`でサービスを呼び出し、`BookRow`を取得する。フォームには編集する書名と価格、それに取得時点のバージョンだけを入れる。利用者が保存ボタンを押して送る`POST /items/1/edit`は別のリクエストだ。フォームを開いている数分間、DBトランザクションを維持するわけではない。

```java
public record EditForm(
        @NotBlank(message = "書名を入力してください。") @Size(max = 255, message = "255文字以内で入力してください。") String name,
        @NotNull(message = "販売価格を入力してください。") @Positive(message = "販売価格は1円以上で入力してください。") Integer price,
        @NotNull(message = "編集画面を開き直してください。") Long version
) {}
```

編集対象を特定するキーはURLの`{id}`だ。フォームに入るのは新しい書名と価格、利用者が画面を開いた時点のバージョンだ。登録画面の`BookForm`と違い、`stock`、`author`、`isbn`は受け取らない。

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
        errors.reject("conflict", "編集中に在庫または価格が変わりました。一覧から編集画面を開き直してください。");
    }
    return "edit-form";
}
```

### トランザクション内で再取得してから変更する

```java
@Transactional
public void edit(Long id, String name, int price, Long version) {
    Book book = books.find(id);
    if (!Objects.equals(book.getVersion(), version)) {
        throw new ShopException("商品情報が更新されました。一覧から編集画面を開き直してください。");
    }
    book.changeDetails(name, price);
}
```

`books.find(id)`が返すエンティティは、現在の永続化コンテキストの管理下にある。`changeDetails()`が変更するのは書名と価格だけだ。サービスで`save()`や`merge()`を追加で呼ばなくても、正常にコミットするときに変更が反映される。

```java
public void changeDetails(String name, int price) {
    if (name == null || name.isBlank() || price <= 0) {
        throw new ShopException("商品名を入力し、価格を1円以上に設定してください。");
    }
    this.name = name.strip();
    this.price = price;
}
```

フォームに入れたバージョンと`@Version`では、競合を検知する期間が異なる。

| 別のリクエストがいつ更新したか | どう検知するか |
| --- | --- |
| GETで画面を開いてからPOSTが始まるまで | フォームのバージョンと、再取得した書籍の`book.getVersion()`を比較する。 |
| POSTで書籍を取得してからフラッシュするまで | Hibernateが取得時のバージョンを`UPDATE`の条件に含める。 |

最初のチェックを省くと、POSTで読み込んだ書籍はすでに最新のバージョンを持っているため、古い画面から送られた価格をそのまま保存できてしまう。一方、Java側で一度比較しても、その直後に別のリクエストがコミットする可能性がある。だから両方の時点で確認する。なお、隠しフィールドにあるIDやバージョンは、編集権限の証明にはならない。

### mergeでフォームにない項目を自動補完できない理由

Part 1で扱った分離状態を思い出そう。永続化コンテキストで実際に取得し、その後に切り離された書籍なら、次のように書ける。二つ目のトランザクションで使う`detached`は、一つ目のトランザクションが終了したときに分離状態になったオブジェクトだ。

```java
Book detached = tx.execute(status -> em.find(Book.class, id));
detached.changeDetails("小さな書店 改訂版", 15_000);

tx.executeWithoutResult(status -> {
    Book managed = em.merge(detached);
    assertNotSame(detached, managed);
    assertFalse(em.contains(detached));
    assertTrue(em.contains(managed));
});
```

`merge()`は、受け取ったオブジェクトの状態を管理対象のオブジェクトにコピーし、**その管理対象のオブジェクトを返す**。引数として渡したオブジェクトは分離状態のままだ。

Webフォームの値から`new Book()`でオブジェクトを作り、IDを設定した場合は少し事情が違う。このオブジェクトが実際に管理状態にあったことは一度もない。IDがあるだけで分離状態だとは断定できず、必ず`UPDATE`が実行されるとも限らない。次の三つの場合を区別しよう。

- **既存の書籍の状態をマージする場合** コピー対象の通常の属性に`null`や初期値の0が入っていれば、既存の値を上書きすることがある。JPAが未取得と認識している`LAZY`属性はマージの対象から外れる。フォームにないフィールドが自動的に未取得の属性として扱われるわけではない。
- **Spring Data JPAの`save()`を使う場合** デフォルトの新規判定では、まずプリミティブ型以外の`@Version`フィールドを調べる。この例のように`Long version`があれば、その値が`null`かどうかを先に見る。該当するバージョンフィールドがなければIDを確認する。自分で書いた`if (id == null)`の分岐とは結果が異なることがある。
- **分離後に書籍が削除された場合** [Hibernate 6.6以降のマージの規則](https://docs.hibernate.org/orm/6.6/migration-guide/)が重要になる。自動生成されたIDやプリミティブ型以外のバージョンから分離状態だと確実に判断できるのに、該当する行がなければ`OptimisticLockException`が発生する。例で使ったHibernate 7.4でも同じ結果を確認した。

削除した行が再び作られるかどうか、`PersistenceTest`の次のテストを実行して確かめてみよう。

```java
@Test
void マージしても削除済みの行は復活しない() {
    Long id = book("品切れ");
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
利用者が変更できる属性は、編集フォームとドメインのメソッドを見れば分かるようにしておきたい。この書店では**書名と価格は編集画面で、在庫は注文とキャンセルの処理で**変更する。
{{< /conclusion >}}

## 注文検索で遅延ロードとN+1問題を避ける

### 会員名と注文状況を任意の検索条件にする

注文一覧では会員名と注文状況のどちらも省略できる。名前に「夏美」と入力したら「佐藤夏美」が見つかってほしい。講義のJPQLの例では`like :name`に入力値をそのまま渡し、Criteriaの例では前後に`%`を付けている。同じ名前を入力しても検索結果が変わるのはこのためだ。

今回は、入力した文字列をそのまま含む名前を検索する。`locate(:name, m.name)`は一致した最初の位置を1から数えて返し、見つからなければ0を返す。「100%」で検索すると「読者100%本気」は該当し、「読者100点本気」は該当しない。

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

`where 1 = 1`から始め、条件が指定されたときだけ`and`を追加する。文字列として連結するのは開発者が用意したJPQLの断片だけだ。利用者の入力値は`setParameter()`でバインドする。`:name`のコロンはクエリの中だけで使う。

| 入力 | 検索条件 |
| --- | --- |
| 会員名は空欄、状況はすべて | 直近の注文を最大50件取得 |
| 夏美、すべて | 会員名に「夏美」を含む |
| 会員名は空欄、キャンセル | `o.status = CANCEL` |
| 夏美、注文 | 会員名に「夏美」を含み、状態が`ORDER`の注文 |

条件が増えてきたら、Criteria APIで`List<Predicate>`に条件を集め、まとめて`where`に渡す方法もある。検索結果が同じになるよう、名前の比較方法もそろえておこう。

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

これは最初のID検索をCriteria APIで書き換えた例だ。付属のプロジェクトでは先ほどのJPQLを使っている。`CriteriaBuilder.locate`には検索対象の文字列を先に渡し、JPQLの`locate`には探したい文字列を先に渡す。引数の順序に注意しよう。

### 一覧を二段階に分けて取得する理由

注文1には2種類の本が、注文2には1種類の本が含まれている。注文と明細を結合すると、DBが返す結果は3行になる。先頭の2行を取っても、異なる注文を2件取得できるとは限らない。

| 注文ID | 書籍 | 数量 |
| --- | --- | --- |
| 1 | 一冊目 | 2 |
| 1 | 二冊目 | 3 |
| 2 | 一冊目 | 1 |

Part 1では、Hibernate 7.4がクエリの形によっては親エンティティの件数制限をサブクエリに移せることを確認した。生成されるSQLはソート条件やDBの方言によっても変わる。今回は**先に対象の注文を確定してから、その注文の明細をすべて取得する。**

1. 会員名と注文状況で注文IDを最大50件取得する。注文日時が同じなら、IDの大きい注文を先にする。
2. IDが一つもなければ空のリストを返す。1件でもあれば`in :ids`で対象を絞り、会員、配送情報、注文明細をフェッチ結合する。
3. `IN`に渡したIDの順序は保証されないため、二つ目のクエリにも同じソート条件を指定する。コレクションのフェッチ結合で生じるルートエンティティの重複はHibernateが取り除く。

明細が50行あっても注文は1件だ。二つ目のクエリではその50行をすべて取得する。この画面には直近の50件までを表示する。次のページが必要になったら最初のクエリにだけページングの条件を加える。二つのクエリの間に更新があっても同じ時点のデータを読みたい場合は、DBのトランザクション分離レベルも検討する必要がある。

### Thymeleafに渡す前にDTOへ変換する

通常の`join o.member m`を書いただけで会員を取得済みだと思い込むと危ない。会員名を検索条件に使えることと、追加のクエリを発行せずに`o.getMember().getName()`を呼べることは別だ。注文ごとに会員や明細を後から読み込むと、N+1問題が起こり得る。

`OrderService.search()`は、読み取り専用トランザクションの中で検索結果を`OrderRow`に変換する。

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

`LineRow`が持つのは書名、注文時の単価、数量だけだ。どれも`OrderItem`に保存してある。一覧では現在の販売価格を使わないので、`line.getItem()`をたどる必要もない。これでビューからエンティティのプロキシを初期化せずに済む。

`PersistenceTest`では一人の会員が2件の注文を行い、一方には2品目、もう一方には1品目を含めた。検索直前にHibernateの統計をリセットし、DTOへの変換が終わった直後に`getPrepareStatementCount()`を確認した。

| 検索結果 | SQLの準備回数 | 確認した内容 |
| --- | --- | --- |
| 注文2件、明細は合計3行 | 2回 | 2品目を含む注文の明細が両方とも残り、合計は60,000円になる。 |
| 注文0件 | 1回 | 空のリストを返し、二つ目のクエリは実行しない。 |

測定した範囲は`OrderService.search()`の呼び出し1回分だ。注文フォームの選択肢を用意するための検索や、キャンセル時に在庫を戻すための商品取得は含めていない。

## Spring MVCとThymeleafで画面をつなぐ

### URLとテンプレートを決める

コントローラーには`@Controller`を付け、ビュー名を返す。この例の`return "home"`は`src/main/resources/templates/home.html`に対応する。CSSは`src/main/resources/static/shop.css`に置き、`/shop.css`でアクセスする。

| パス | GET | POST |
| --- | --- | --- |
| `/` | ホーム | — |
| `/members/new` | 会員登録フォーム | 登録後に`/members`へ |
| `/members` | 会員一覧 | — |
| `/items/new` | 商品登録フォーム | 登録後に`/items`へ |
| `/items` | 商品一覧 | — |
| `/items/{id}/edit` | 書名、価格、バージョンを取得 | 更新後に`/items`へ |
| `/order` | 会員と書籍を選択 | 注文後に`/orders`へ |
| `/orders` | 会員名と注文状況で検索 | — |
| `/orders/{id}/cancel` | — | キャンセル後に`/orders`へ |

`fragments.html`に、タイトルとスタイルシートを定義する`head(title)`と、共通メニューの`nav`を用意した。各ビューはThymeleaf 3.1の`~{...}`構文でこれらのフラグメントを読み込む。

```html
<head th:replace="~{fragments :: head('会員登録')}"></head>
<body>
    <header th:replace="~{fragments :: nav}"></header>
    <main><!-- ページごとの内容 --></main>
</body>
```

### 会員登録に失敗しても入力内容を残す

会員エンティティに直接バインドすると、リクエストからどのフィールドを変更できるのかが分かりにくくなる。`MemberForm`が受け取るのは氏名と住所だけだ。氏名は空白だけの入力を許可せず、最大40文字とした。住所を構成する三つの項目はそれぞれ80文字まで入力できる。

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
        errors.reject("conflict", "会員情報を保存できませんでした。氏名を確認してください。");
    }
    return "member-form";
}
```

`@Valid`は`jakarta.validation.Valid`を使う。検証対象のフォームの直後に`BindingResult`を置き、そのオブジェクトのバインドエラーと検証エラーを処理する。失敗した場合は同じビュー名をそのまま返す。新しいフォームに置き換えたりリダイレクトしたりすると、入力内容とエラー情報が失われやすい。

会員登録画面から氏名の入力欄を抜き出してみよう。実際のテンプレートでは、市区町村、町名・番地、郵便番号も同じ方法で受け取る。

```html
<form method="post" th:action="@{/members/new}" th:object="${form}">
    <p role="alert" th:errors="*{global}"></p>
    <label for="name">氏名</label>
    <input th:field="*{name}" type="text" maxlength="40" required>
    <small th:errors="*{name}"></small>
    <!-- 住所の入力欄3つ -->
    <button type="submit">登録</button>
</form>
```

`th:object`はモデルから`form`を選択する。`th:field`はプロパティに対応する`id`、`name`、`value`を生成し、`th:errors`はエラーメッセージを表示する。登録に成功したときだけ`redirect:/members`を返す。これでブラウザを再読み込みしても、再送されるのは一覧を取得するGETリクエストになる。このパターンをPRG（Post/Redirect/Get）と呼ぶ。

### 数量の入力エラーと在庫不足を区別する

在庫が10冊のとき、`0`冊も`11`冊も注文できない。ただし、どこでエラーになるかは異なる。

```java
public record OrderForm(
        @NotNull(message = "会員を選択してください。") Long memberId,
        @NotNull(message = "書籍を選択してください。") Long itemId,
        @NotNull(message = "数量を入力してください。")
        @Positive(message = "数量は1以上で入力してください。") Integer count
) {}
```

- 数量が空欄なら`@NotNull`、`0`なら`@Positive`で検出する。未入力と0を区別できるように`Integer`を使った。
- `11`は正の値なのでフォームの検証を通過する。注文処理の時点で在庫を確認する`Item.removeStock()`が例外を投げる。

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
        errors.reject("conflict", "在庫または価格が変わりました。もう一度確認してください。");
    }
    return choices(model);
}
```

POSTでも`choices(model)`を呼ぶのはなぜだろうか。GETでモデルに入れた会員一覧と書籍一覧は、POSTのモデルには自動で引き継がれない。エラーを表示するときに選択肢を読み直しておかないと、利用者が注文を修正しようとしてもプルダウンは空のままだ。入力値は同じ`form`に残し、選択肢だけを再取得する。

### 注文一覧にすべての明細を表示する

コントローラーは会員名と注文状況を受け取り、検索結果と検索条件をモデルに入れる。注文状況を指定しなければ`null`になるので、状態による絞り込みは行わない。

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

`orders.html`で大切なのは二つのループだ。外側で注文を、内側でその注文のすべての明細を順番に取り出す。`lines[0]`と書いても、1種類の本しか注文できない画面では間違いに気づきにくい。

```html
<article th:each="order : ${orders}">
    <h2 th:text="${order.memberName}"></h2>
    <ul>
        <li th:each="line : ${order.lines}">
            <span th:text="${line.itemName}"></span>
            <span th:text="|${line.orderPrice}円 × ${line.count}冊|"></span>
        </li>
    </ul>
    <strong th:text="|注文金額 ${order.total}円|"></strong>
    <form th:if="${order.status == 'ORDER'}" method="post"
          th:action="@{/orders/{id}/cancel(id=${order.id})}">
        <button type="submit">注文をキャンセル</button>
    </form>
</article>
```

キャンセルは注文の状態を変えるため、POSTでだけ受け付ける。サービスがキャンセルを拒否した場合は、次のリクエストで理由を表示できるように`RedirectAttributes.addFlashAttribute()`でメッセージを渡す。

```java
@PostMapping("/orders/{id}/cancel")
public String cancel(@PathVariable Long id, RedirectAttributes flash) {
    try {
        orders.cancel(id);
    } catch (ShopException e) {
        flash.addFlashAttribute("message", e.getMessage());
    } catch (OptimisticLockingFailureException e) {
        flash.addFlashAttribute("message", "注文または商品が更新されました。もう一度確認してください。");
    }
    return "redirect:/orders";
}
```

この例はログイン機能を省いた一人用の実習だ。サービスを外部に公開する際には、リクエストを送った利用者にその注文をキャンセルする権限があるかをサーバー側で確認する。セッション認証を使う場合はCSRF対策も必要になる。

## JUnitとMockMvcで動作を確認する

### テストではどこにトランザクションの境界を置くか

永続化コンテキストの中でエンティティを直接調べたいときは、テストメソッドに`@Transactional`を付けると便利だ。Springが管理するテスト用トランザクションは、デフォルトではテスト終了時にロールバックされる。書き込みのSQLや再取得した結果を確認するために、テストの途中で`flush()`と`clear()`が必要になることもある。

一方、サービスの処理が終わった後も画面が遅延ロードに依存していないかを調べるなら、テスト全体をトランザクションで囲まない方がよい。MockMvcが同じスレッドのテスト用トランザクションに参加すると、実際のリクエストならすでに閉じている永続化コンテキストが、テスト中は残ってしまうことがある。サンプルではサービスの呼び出しごとにトランザクションが終わるようにし、トランザクションの範囲自体を検証するときだけ`TransactionTemplate`を使った。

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

    // テストメソッドと準備用のコード
}
```

JUnit 4の`@RunWith(SpringRunner.class)`や`@Test(expected = ...)`は使わない。Jupiterでは`assertThrows(ShopException.class, () -> orders.cancel(id))`のように、どの呼び出しで例外が発生するはずなのかを明示する。`assertEquals`の引数は期待値、実際の値、必要に応じて失敗時のメッセージの順だ。Boot 4では`@AutoConfigureMockMvc`のパッケージ名に`webmvc.test.autoconfigure`が含まれる点にも注意しよう。

### 過去の注文が変わっていないことを確かめる

`ShopFlowTest`の`join()`は会員を登録し、`register()`は1冊12,000円の書籍を在庫10冊で登録する。冒頭の疑問をテストにすると次のようになる。

```java
@Test
void 販売価格を変更しても過去の注文は注文時の単価で計算する() {
    Long memberId = join("佐藤夏美");
    Long bookId = register("小さな書店", "9780000000019");
    Long orderId = orders.order(memberId, bookId, 2);
    var before = books.find(bookId);
    assertEquals(8, before.stock());

    books.edit(bookId, "小さな書店 改訂版", 15_000, before.version());

    var after = books.find(bookId);
    assertEquals("小さな書店 改訂版", after.name());
    assertEquals(15_000, after.price());
    assertEquals(8, after.stock());
    assertEquals("9780000000019", after.isbn());
    var order = orders.search("佐藤夏美", OrderStatus.ORDER).getFirst();
    assertEquals(orderId, order.id());
    assertEquals(24_000L, order.total());
    assertEquals(1, order.lines().size());
    assertEquals("小さな書店", order.lines().getFirst().itemName());
    assertEquals(12_000, order.lines().getFirst().orderPrice());
    assertEquals(2, order.lines().getFirst().count());
}
```

価格を変更した後に、**商品を読み直す検証と、注文を読み直す検証**を分けた。商品だけを確認すると、過去の注文金額まで変わる不具合を見逃す。合計金額だけを見ても、書名や単価が変わっていないかまでは分からない。

### フォームでエラーが起きても注文をやり直せるか

HTTPステータスコードだけでは確認できないこともある。在庫不足のときは同じ注文フォームを再表示するので、期待するステータスは`200`だ。モデルにエラーがあり、レスポンスのHTMLに会員と書籍の選択肢が再び表示されることまで検証する。

```java
@Test
void 在庫不足のときはエラーと選択肢を一緒に表示する() throws Exception {
    Long memberId = join("中村陽子");
    Long bookId = register("波の音", "9780000000101");
    mvc.perform(post("/order").param("memberId", memberId.toString())
            .param("itemId", bookId.toString()).param("count", "11"))
        .andExpect(status().isOk()).andExpect(model().attributeHasErrors("form"))
        .andExpect(content().string(containsString("在庫が不足しています。")))
        .andExpect(content().string(containsString("中村陽子")))
        .andExpect(content().string(containsString("波の音")));
    assertTrue(orders.search("中村陽子", null).isEmpty());
}
```

### テストの実行結果

```bash
./gradlew test --tests 'blog.shop.ShopFlowTest'
./gradlew test --tests 'blog.shop.PersistenceTest'
./gradlew clean test
```

サンプルのZIPファイルを新しいディレクトリに展開し、Java 25とH2で実行した結果をまとめた。全テストのレポートは`build/reports/tests/test/index.html`で確認できる。

| テストクラス | 成功 | 主な検証内容 |
| --- | --- | --- |
| `ShopFlowTest` | 10件 | 重複登録、注文金額の保持、二重キャンセル、不正な数量、古い編集フォーム、部分一致検索、MVCのリクエストとレスポンス |
| `PersistenceTest` | 5件 | フラッシュ後のロールバック、配送先と配送完了、複数の明細を取得する際のクエリ数、バージョン競合、削除後のマージ |

バージョン競合のテストでは、外側のトランザクションが書籍を読み込んだところで、`REQUIRES_NEW`を使って別のトランザクションを開始する。そこで先に在庫を変更してコミットし、外側のトランザクションで古いバージョンを使って更新すると例外が発生することを確認する。これは処理の順序を固定した実験だ。実際の運用環境で複数の利用者が同時にリクエストを送る状況を調べるには、別途負荷テストが必要になる。

## 実習でつまずいたときの確認ポイント

| 症状 | 最初に確認すること |
| --- | --- |
| `PersistenceContext`が見つからない | 会員リポジトリに`javax.persistence`のimportが残っていないか。 |
| テストが1件も実行されない | `org.junit.jupiter.api.Test`、`useJUnitPlatform()`、ランチャーの依存関係がそろっているか。 |
| ホーム画面に`home`という文字しか出ない | ビューを返すコントローラーに`@RestController`や`@ResponseBody`を付けていないか。 |
| `@NotBlank`が効かない | Validationスターターを追加し、対象のフォーム引数に`jakarta.validation.Valid`を付けたか。 |
| 注文に失敗すると選択肢が消える | POSTでエラーになったとき、会員と書籍の一覧をモデルに入れ直したか。 |
| 注文一覧で`LazyInitializationException`が発生する | エンティティを直接ビューに渡していないか。トランザクション内でDTOを作成したか。 |
| 価格だけを変えたのに在庫が変わる | 編集フォームで在庫まで受け取っていないか。一部の項目しか設定していないオブジェクトをマージしていないか。 |
| キャンセル後に在庫が12冊になる | すでにキャンセルした注文の在庫をもう一度戻していないか。 |

{{< conclusion >}}
『小さな書店』を2冊注文した後に販売価格を変更しても、昨日の注文金額は24,000円のままだ。**注文時の書名と単価は注文明細に残し、現在の在庫は商品で管理する。** 注文時もキャンセル時も、注文と在庫の更新を一つのトランザクションにまとめる。
{{< /conclusion >}}

## 参考資料

- キム・ヨンハン『実践！Spring BootとJPA活用1　Webアプリケーション開発』講義資料、第1〜7章。開発環境の構築、ドメインの分析と設計、実装の準備、会員・商品・注文の各ドメイン、Web層の開発
- [JPA完全攻略 Part 1　永続化コンテキスト、関連付け、値型、JPQL](/ja/posts/jpa-complete-guide-part-1/)
- [Spring Boot 4.1のGradle依存関係管理](https://docs.spring.io/spring-boot/4.1/gradle-plugin/managing-dependencies.html)と[スターター一覧](https://docs.spring.io/spring-boot/4.1/reference/using/build-systems.html)
- [GradleとJavaの互換性一覧](https://docs.gradle.org/current/userguide/compatibility.html)
- [Spring BootのSQLデータベースとOpen EntityManager in Viewの設定](https://docs.spring.io/spring-boot/4.1/reference/data/sql.html)
- [Jakarta Persistence 3.2の仕様書](https://jakarta.ee/specifications/persistence/3.2/jakarta-persistence-spec-3.2.html)と[CriteriaBuilder API](https://jakarta.ee/specifications/persistence/3.2/apidocs/jakarta.persistence/jakarta/persistence/criteria/criteriabuilder)
- [Spring Frameworkの宣言的トランザクション](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)と[テストのトランザクション管理](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/tx.html)
- [Hibernate 6.6のマージに関する変更点](https://docs.hibernate.org/orm/6.6/migration-guide/)と[Hibernate 7.4のフェッチ結合](https://docs.hibernate.org/orm/7.4/querylanguage/html_single/)
- [Spring Data JPAの新規エンティティの判定](https://docs.spring.io/spring-data/jpa/reference/jpa/entity-persistence.html)
- [Spring MVCのフォームバインディング](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/modelattrib-method-args.html)と[ThymeleafとSpringのフォーム処理](https://www.thymeleaf.org/doc/tutorials/3.1/thymeleafspring.html)
- [Spring Boot 4.1のアプリケーションテスト](https://docs.spring.io/spring-boot/4.1/reference/testing/spring-boot-applications.html)
- [Spring Securityのメソッドレベルの認可](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)と[CSRF対策](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
