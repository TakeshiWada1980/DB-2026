---
var:
  header-title: "2026-4I データベース工学 第10回 講義資料"
  header-date: "2026年12月09日 (水) 1時限"
---

# 第10回 4I-データベース工学

## 連絡と準備

- **小テスト❼** を実施します。
  - シラバス記載のように、「小テスト」は最終評価の <span class="masked">35\%</span> に相当します。 
  - 遅刻・欠席等により追試験を希望する場合は [第01回講義で案内した手続き](lecture01.html#成績評価法と履修上の注意) をしてください。

### ハンズオン学習の準備

次の手順でSQL演習環境を立ち上げ、教材の更新を取得してください。

- [SQL演習環境の動作確認](lecture04.html#sql演習環境の動作確認-前回復習) @ 第04回講義
- [教材の更新の取得](lecture04.html#教材の更新の取得) @ 第04回講義

### 今後の講義の流れ

[第07回講義](lecture07.html) では、データの冗長性を抑え、効率的かつ整合性のあるデータ構造を実現するために、データを適切な複数のテーブルに分解する **正規化** (Normalization) について学びました。

また、そのようなデータ構造を実際にデータベース上に構築するためのテーブル定義 ( `CREATE TABLE` 文) と、**テーブル間の参照整合性を保証するための外部キー制約** ( `REFERENCES` ) について学びました。

ここからの講義では、複数のテーブルに分散して格納されているデータを組み合わせ、**目的とする情報を引き出すためのクエリ** (問い合わせ) について学んでいきます。具体的には、**サブクエリ** (副問い合わせ) や **内部結合**・**外部結合** を利用したデータ取得について学んでいきます。

:::prompts
- RDB における「外部キー制約」ってなんでしたっけ？ド忘れしてしまったので、簡単に解説してください。`REFERENCES` キーワードを使ってカラムレベルで制約を設定する方法についても、ザックリと復習したいので解説してください。
:::

## 準備

今回も、データベース **playground** のなかでスキーマを分けて演習します。第09回の **w09** に続き、今回は **w10** スキーマを使用していきます。演習環境の <i class="fa-brands fa-github"></i>[from-teacher/10/create-tables.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/10/create-tables.sql) を実行して、**w10** スキーマと次の 7 個のテーブルを作成してください。

- items
- jobs
- characters
- guilds
- guild_characters
- character_items
- gold_transfers

```bash
npm run sql from-teacher/10/create-tables.sql
```

実行後、**create-tables.sql** を読解して「**各テーブルがどのようなカラムを持っているか**」、「**外部キー制約によってどのように紐付いているか**」を確認してください。第09回で学んだ主キー、外部キー制約、自動採番、デフォルト値、CHECK 制約を組み合わせたテーブル定義になっています。

::: {.balloon .char-01 .face-05 .tone-blue}
SQL ファイルを実行するたびに新しい接続に切り替わるので、サンプルコードの動作確認や、SQL ドリルに取り組む際は、各ファイルの先頭に `SET search_path TO w10;` を記述するようにしてください。

これにより、スキーマ名を省略して `w10.characters` を `characters` のように記述することができます。
:::

::: prompts
- RDBに関する質問です。SQL ファイルのなかに「XXXのマスタテーブル」や「XXXに関するトランザクションテーブル」というコメントが書かれていました。「マスタテーブル」と「トランザクションテーブル」とは何ですか？何か性質や役割が違うのですか？

- 「マスタテーブル」と「トランザクションテーブル」という文脈において、それらは SQL の `START TRANSACTION` や `COMMIT` とは関係がありますか？
:::

つづいて <i class="fa-brands fa-github"></i>[from-teacher/10/insert-records.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/10/insert-records.sql) を実行して、各テーブルにレコードを挿入してください (※意図的にレコードを挿入していないテーブルもあります)。また、**insert-records.sql** を読解してください。

```bash
npm run sql from-teacher/10/insert-records.sql
```

実行後、**characters** にはレコードが 19 件、**jobs** には 6 件、**items** には 12 件、**character_items** には 38 件あることを確認してください。やり直す場合は **insert-records.sql** を再実行すると、w10 の7テーブルのデータと自動採番を初期化して、同じ初期データに戻すことができます。

#### 演習

- <i class="fa-brands fa-github"></i>[create-tables.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/10/create-tables.sql) の内容に基づき「論理ER図」を作成してください。
  - **作成例** : [こちら](figs/10/LER-01.png)

#### 定着確認

**create-tables.sql** で定義されるテーブル群について、次の各問いに答えよ。主に前回の学習内容 (FK制約など) に関する定着の確認問題です。

- あるアイテム (たとえば `Potion`) を所持しているキャラが存在する場合、**items** テーブルから、そのアイテム (＝ `Potion`) のレコードを削除することはできない。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>
  - **解説** : <span class="masked">`character_items.item_id` は `items.item_id` を参照していますが、`ON DELETE CASCADE` も `SET NULL` も設定していません。そのため、参照先を消そうとすると「FK違反」により削除に失敗します。</span>

- ギルドを所有するあるキャラクタについて、**gold_transfers** テーブルには、そのキャラを送信元または送信先とするレコードが **存在しない** とする。このキャラを **characters** テーブルから削除する `DELETE` 文を実行すると、キャラと、そのキャラが所有している <u>**guilds** テーブルのギルド</u> の両方が削除される。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>
  - **解説** : <span class="masked">`guilds.owner_id` は `characters.character_id` を `ON DELETE CASCADE` で参照しているため、キャラを削除すると、そのキャラが所有するギルドも自動的に削除されます。</span>

- ギルドを所有するあるキャラクタについて、**gold_transfers** テーブルには、そのキャラを送信元または送信先とするレコードが **存在する** とする。このキャラを **characters** テーブルから削除する `DELETE` 文を実行すると、キャラと、そのキャラが所有している <u>**guilds** テーブルのギルド</u> の両方が削除される。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切ではない。</span>
  - **解説** : <span class="masked">`gold_transfers.from_character_id` と `gold_transfers.to_character_id` は `characters.character_id` を参照しており、`ON DELETE` は未指定です。そのため、送受信履歴から参照されているキャラは「FK違反」により削除できず、そのキャラが所有するギルドも削除されません。</span>

- **guilds** テーブルからギルドを削除すると、**guild_characters** テーブルのなかで、そのギルドを参照したレコードも自動的に削除される。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>

- **jobs** テーブルのあるジョブについて、そのジョブを参照するキャラクタが **characters** テーブルに存在するとする。このジョブを削除する `DELETE` 文を実行すると、そのジョブを参照しているキャラクタのレコードも自動的に削除される。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切ではない。</span>
  - **解説** : <span class="masked">`characters.job_id` は `jobs.job_id` を参照していますが、`ON DELETE CASCADE` は設定されていません。そのため、キャラクタのレコードは削除されず、ジョブの削除自体が「FK違反」により失敗します。</span>

- **characters** テーブルから、あるキャラクタの削除が成功したとき、そのキャラが所有していたギルドも **guilds** から自動的に削除され、さらに **guild_characters** テーブルで、そのギルドを参照していたレコードも自動的に削除される。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>

- **gold_transfers** テーブルには、**from_character_id** と **to_character_id** の両方が `NULL` のレコードを挿入することはできない。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>

- **gold_transfers** テーブルには、**from_character_id** と **to_character_id** が同じ値のレコードを挿入することはできない。この解釈は「適切である」か「適切ではない」かを答えよ。
  - **答え** : <span class="masked">適切である。</span>

#### SQLドリル💻

後期中間試験前までの内容 (単体テーブルを対象とした `SELECT` 文) に関する復習です。

- `ex-01_1.sql` 👉 **items** テーブルのすべてのレコードについて、次に示すようなカラムを出力する SQL 文を記述せよ。ただし、**item_id** の昇順で整列すること。

```
 item_id |       name       | price | weight_kg |     description      
---------+------------------+-------+-----------+----------------------
       1 | Potion           |   200 |       0.2 | 単体HPを小回復
       2 | High Potion      |   600 |       0.2 | 単体HPを中回復
       3 | Mega Potion      |  1200 |       0.3 | 単体HPを大回復
       4 | Giga Potion      |  4000 |       0.3 | 単体HPを完全回復
       5 | Mana Potion      |  1000 |       0.1 | 単体MPを小回復
       6 | High Mana Potion |  5000 |       0.2 | 単体MPを大回復
       7 | Antidote         |   300 |       0.1 | 毒状態を回復
       8 | Paralyze Cure    |   600 |       0.1 | 麻痺状態を回復
       9 | Angel Feather    |  1200 |       0.1 | 戦闘不能を回復
      10 | Chimera Wing     |   500 |       0.1 | 指定の街に瞬間移動
      11 | Torch            |   820 |       1.5 | 洞窟内を明るく照らす
      12 | Climbing Rope    |  1000 |       1.5 | 崖や段差を乗り越える
```

- `ex-01_2.sql` 👉 **jobs** テーブルのすべてのレコードについて、次に示すようなカラムを出力する SQL 文を記述せよ。ただし、**job_id** の昇順で整列すること。

```
 job_id |  name   
--------+---------
      1 | Fighter
      2 | Monk
      3 | Ninja
      4 | Samurai
      5 | Priest
      6 | Wizard
```

- `ex-01_3.sql` 👉 **character_items** テーブルのすべてのレコードについて、次に示すようなカラムを出力する SQL 文を記述せよ。ただし、第1キーを **item_id** (昇順)、第2キーを **character_id** (昇順) として整列すること。

```
 item_id | character_id | qty 
---------+--------------+-----
       1 |            1 |   2
       1 |            4 |   1
       1 |            7 |  10
       1 |            9 |   1
       1 |           15 |   2
       2 |            5 |   2
       2 |           14 |   1
       3 |            2 |   1
       3 |           12 |   1
 ～～以下略～～
```

- `ex-01_4.sql` 👉 **character_items** テーブルから、各アイテムを所持するキャラの人数、各アイテムの所持総数 (＝全キャラの所持数の合計) を集計して出力する SQL 文を記述せよ。ただし、**item_id** の昇順で整列すること。
  - **character_items** には、**item_id** が `4` または `8` のレコードが存在しないため、これらのアイテムは集計結果に含まれないことに注意すること。
  - **ヒント**: <span class="masked">GROUP BY 句、集約関数 SUM、COUNT を利用</span>


```
 item_id | 所持キャラ数 | 所持総数 
---------+--------------+----------
       1 |            5 |       16
       2 |            2 |        3
       3 |            3 |        3
       5 |            3 |        9
       6 |            3 |        4
       7 |            5 |        8
       9 |            5 |        6
      10 |            6 |        7
      11 |            5 |        9
      12 |            1 |        1
(10 行)
```

- `ex-01_5.sql` 👉 **character_items** テーブルから、各アイテムの所持総数を集計して出力せよ。ただし、次のように所持総数が 6 個以上のレコードについて、**item_id** の昇順で整列して出力する SQL 文を記述せよ。
  - **ヒント**: <span class="masked">HAVING 句を利用</span>

```
 item_id | 所持総数 
---------+----------
       1 |       16
       5 |        9
       7 |        8
       9 |        6
      10 |        7
      11 |        9
(6 行)
```

- `ex-01_6.sql` 👉 **jobs** テーブルから name が `Priest` であるジョブの **job_id** を出力する SQL 文を記述せよ。
  - **ヒント**: <span class="masked">WHERE 句を利用</span>

```
 job_id 
--------
      5
(1 行)
```

## サブクエリ (副問い合わせ)

SQLにおける **サブクエリ** (**副問い合わせ**) とは、ある SQL 文の内部に「入れ子」として記述される `SELECT` 文のことを意味します。これにより、1つのクエリのなかで「**複数のテーブルにまたがる検索条件や、集計結果**」を扱うことが可能になります。

サブクエリは、主に <span class="masked">「WHERE 句」や「SELECT 句」</span> などの一部として利用されます。

::: {.balloon .char-01 .face-05 .tone-blue}
このセクションの学習内容は、教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第5章の「5-2 サブクエリ」「5-3 相関サブクエリ」(pp.162–174)** に対応しています。

ウェブテキストと並行して教科書を読み、掲載されている SQL 文を実際に記述・実行することで、学習内容への理解をさらに深めることができます。
:::

### WHERE句におけるサブクエリの利用

たとえば、正規化によって「キャラクタデータ」と「ジョブデータ」が別々のテーブルに分解されている状況を考えます。このとき「<u>**ジョブが『Wizard』または『Priest』であるキャラの名前を取得したい**</u>」という要求があるとします。

この要求を原始的に実現しようとすると (＝**「サブクエリ」や「結合」を使用せずに実現しようとすると**) 、まずは jobs に対して該当する **job_id** を取得するために、次のような SQL を発行する必要があります。

```sql{.numberLines caption="Wizard と Priest の job_id を取得"}
SELECT
  job_id
FROM
  jobs
WHERE
  name IN ('Wizard', 'Priest');
```

この SQL の実行結果から、以下のように Wizard と Priest に対応する **job_id** (ここでは `5` と `6`) が得られます。

```
 job_id 
--------
      5
      6
(2 行)
```

つづいて、取得した **job_id** をもとに、**characters** テーブルに対して次のような SQL 文を発行し、**条件に一致するキャラクタ情報を取得する** という <u>**2段階の手順**</u> を踏むことになります。


```sql{.numberLines caption="job_id が 5 と 6 のキャラクタの character_id, name, job_id を取得"}
SELECT
  character_id,
  name,
  job_id
FROM
  characters
WHERE
  job_id IN (5, 6) -- 先の実行結果から手作業で値を転記
ORDER BY
  character_id;
```

▼ 実行結果

```
 character_id |  name   | job_id
--------------+---------+--------
            1 | Marvin  |      5
            3 | Charlie |      6
            6 | Alice   |      5
           11 | Ellen   |      6
           13 | Mallet  |      6
           15 | Trent   |      5
           18 | Carol   |      5
           19 | Jack    |      6
(8 行)
```

このような手続きは煩雑になりやすく、特に **第07行目** から **第08行目** の `WHERE job_id IN (5, 6) ` に示すように、最初の SQL の実行結果を手作業で転記する必要があり、転記ミスが発生する可能性もあります。

::: {.balloon .char-01 .face-04 .tone-blue}
ここでは **job_id** として、2 個の整数値 (`5` と `6`) を転記していますが、1000 個の UUIDを転記するような状況は現実的ではありません。
:::

このような場合に活用できるのが「**サブクエリ**」です。サブクエリを利用すると <span class="masked">あるクエリの実行結果を、別のクエリの検索条件として直接利用すること</span> ができます。これにより、以下のように、先ほどの 2 段階の処理を 1 つの SQL 文で実現できるようになります。


```sql{.numberLines caption="WHERE句にサブクエリを用いた例"}
SELECT
  character_id,
  name,
  job_id
FROM
  characters
WHERE
  job_id IN (
    SELECT
      job_id
    FROM
      jobs
    WHERE
      name IN ('Wizard', 'Priest')
  )
ORDER BY
  character_id;
```

上記の SQL の **第09行目** から **第14行目** のように、親クエリの内部に「入れ子」として記述された `SELECT` 文を **_サブクエリ_** (subquery) といいます。サブクエリは必ず <span class="masked">括弧で囲む必要がある</span> ので注意してください。

- **第09行目** から **第14行目** を抜き出しても、それ自体が単独で実行可能な `SELECT` 文になっていることを確認してください。


実際に SQL 文を実行し、以下のように先ほどと同じ結果が得られることを確認してください。

```
 character_id |  name   | job_id
--------------+---------+--------
            1 | Marvin  |      5
            3 | Charlie |      6
            6 | Alice   |      5
           11 | Ellen   |      6
           13 | Mallet  |      6
           15 | Trent   |      5
           18 | Carol   |      5
           19 | Jack    |      6
(8 行)
```

### SELECT句におけるサブクエリの利用

サブクエリは `WHERE` 句 だけではなく、`SELECT` 句 のなかでも利用することができます。`SELECT` 句で利用すれば、先の結果セットに <span class="masked">Wizard や Priest といった「ジョブ名」の情報をあわせて出力すること</span> も可能になります。

このような処理は、後のセクションで学ぶ **結合** ( `JOIN` ) を使用することで、より簡潔に記述することもできます。ただし、実行効率は、データ量や実行計画などに依存します。

```sql{.numberLines caption="SELECT句にサブクエリを用いた例"}
SELECT
  character_id,
  name,
  job_id,
  (
    SELECT
      name
    FROM
      jobs
    WHERE
      job_id = characters.job_id
  ) AS job_name
FROM
  characters
WHERE
  job_id IN (
    SELECT
      job_id
    FROM
      jobs
    WHERE
      name IN ('Wizard', 'Priest')
  )
ORDER BY
  job_id,
  character_id;
```

実行結果は次のようになります。

```
 character_id |  name   | job_id | job_name 
--------------+---------+--------+----------
            1 | Marvin  |      5 | Priest
            6 | Alice   |      5 | Priest
           15 | Trent   |      5 | Priest
           18 | Carol   |      5 | Priest
            3 | Charlie |      6 | Wizard
           11 | Ellen   |      6 | Wizard
           13 | Mallet  |      6 | Wizard
           19 | Jack    |      6 | Wizard
(8 行)
```

なお、この SQL の **第11行目** のように <u>外側 (親側) のクエリのカラム (**characters.job_id**) の参照を含むサブクエリ</u> は **_相関サブクエリ_** (**Correlated Subquery**) と呼ばれます。

- 外側のクエリで処理されるキャラクタに応じて、サブクエリの検索条件が変化します。

::: {.balloon .char-01 .face-05 .tone-blue}
**第17行目** から **第22行目** にかけてのサブクエリは、外側のクエリで処理されるレコードに依存せず、抜き出して単独でも実行できるため、**相関サブクエリではありません**。非相関サブクエリ (Non-correlated Subquery) とも呼ばれます。
:::

::: prompts
- SQLに関する質問です。「サブクエリ」と「相関サブクエリ」の違いがいまいち分かりません。SELECT句に用いるものを「サブクエリ」、WHERE句に用いるものを「相関サブクエリ」というのですか🤔
:::

#### 定着確認

- サブクエリのうち、外側 (親側) のクエリのカラムを参照して評価されるものを特に (　　　) という。括弧にあてはまる最も適切な語を答えよ。
  - **答え**: <span class="masked">相関サブクエリ</span>
- サブクエリは `WHERE` 句のみで使用可能であり、その他の `SELECT` 句などでは使用することはできない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>

- **w10** スキーマの **characters** テーブルには **character_id**、**name**、**job_id** があり、**job_id** は **jobs** テーブルの主キー **job_id** を参照している。**jobs** テーブルの **name** にはジョブ名が格納されている。各キャラクタのジョブ名を **job_name** として取得する次の SQL について、空欄に入る条件式を答えよ。

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT
      character_id,
      name,
      job_id,
      (
        SELECT
          name
        FROM
          jobs
        WHERE
          【空欄】
      ) AS job_name
    FROM
      characters
    ORDER BY
      character_id;
    ```

    - **答え**: <span class="masked">`job_id = characters.job_id` (または `jobs.job_id = characters.job_id`)</span>

- **w10** スキーマの **guilds** テーブルには **guild_id**、**name**、**owner_id** があり、**owner_id** は **characters** テーブルの主キー **character_id** を参照している。**characters** テーブルの **name** にはキャラクタ名が格納されている。各ギルドの所有者の名前を **owner_name** として取得する次の SQL について、空欄に入る条件式を答えよ。

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT
      guild_id,
      name,
      owner_id,
      (
        SELECT
          name
        FROM
          characters
        WHERE
          【空欄】
      ) AS owner_name
    FROM
      guilds
    ORDER BY
      guild_id;
    ```

    - **答え**: <span class="masked">`character_id = guilds.owner_id` (または `characters.character_id = guilds.owner_id`)</span>

### サブクエリを利用する場合の注意点

サブクエリを記述する際には「**外側のクエリが、サブクエリの実行結果としてどのようなデータを期待しているか**」を意識する必要があります。

これまでの例では、サブクエリの実行結果を「**単一のスカラー値**」または「**スカラー値の集合**」として利用してきました。いずれの場合も、サブクエリが返す結果セットのカラム数は 1 である必要がありました。

そのため、サブクエリが **複数のカラム** を返すように記述すると、次のようなエラーが発生します。

```
psql:<stdin>:XX: ERROR:  副問い合わせは1列のみを返さなければなりません
```

英語環境では、次のように表示されます。

```
psql:<stdin>:XX: ERROR:  subquery must return only one column
```

---

また、カラム数が 1 であっても、サブクエリが返すレコード数によってはエラーが発生します。実際に、単一のスカラー値が期待される箇所で、サブクエリが **複数のレコード** を返すと、次のようなエラーが発生します。

```
psql:<stdin>:XX: ERROR:  式として使用された副問い合わせが2行以上の行を返しました
```

英語環境では、次のように表示されます。

```
psql:<stdin>:XX: ERROR:  more than one row returned by a subquery used as an expression
```

たとえば、`WHERE job_id IN ( SELECT ... )` では、複数の **job_id** を検索条件として利用できるため、サブクエリが複数のレコードを返しても問題ありません。

一方、`WHERE job_id = ( SELECT ... )` では、**job_id** と比較するための単一の値が必要になります。そのため、サブクエリは最大で 1 レコードを返すように記述する必要があります。該当するレコードが存在しない場合は、サブクエリの値は `NULL` となります。


:::{.note .type-senior}
**補足**

ここまでの説明では、サブクエリの実行結果を単一の値や値の集合として利用するケースを扱ってきました。

サブクエリの実行結果は「表」として利用することもできます。たとえば、`FROM ( SELECT ... )` のように記述する場合は、**複数のカラムや複数のレコードで構成される結果セットを、外側のクエリの検索対象として利用できます**。

:::

:::prompts
- SQL において、サブクエリの実行結果を「スカラー値」や「スカラー値の集合」として扱うとは、どういうことですか？ サブクエリが返す結果セットのカラム数やレコード数に着目して、丁寧に解説してください。
- SQL の `FROM` 句にサブクエリを記述すると、その実行結果を「表」として利用できると聞きました。どのような場面で役立つのか、具体例を交えて解説してください。
:::

#### 定着確認

- 次の SQL において、サブクエリが返す結果セットの「カラム数」と、複数のレコードを返すことが「許容される」か「許容されない」かを答えよ。  

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT name
    FROM characters
    WHERE job_id = (
      SELECT job_id
      FROM jobs
      WHERE name = 'Priest'
    );
    ```

    - **答え**: <span class="masked">カラム数は「1」、複数レコードを返すことは「許容されない」。`=` で比較するための単一の値が必要。</span>

- 上記の問題について、サブクエリが返す値が `NULL` のときの挙動として、最も適切なものを選び、番号で答えよ。
  1. `NULL` とは比較できないため、エラーになる。
  2. `WHERE` 句の条件が `TRUE` となり、すべてのレコードが取得される。
  3. `WHERE` 句の条件が `FALSE` となり、結果は 0 レコードになる。
  4. `WHERE` 句の条件が `UNKNOWN` となり、結果は 0 レコードになる。
    - **答え**: <span class="masked">4</span>
    - **解説**: <span class="masked">`job_id = NULL` の評価結果は `UNKNOWN` となります。`WHERE` 句では、条件の評価結果が `TRUE` のレコードだけが取得されるため、エラーにはならず、結果は0レコードになります。</span>

- 次の SQL において、サブクエリが返す結果セットの「カラム数」と、複数のレコードを返すことが「許容される」か「許容されない」かを答えよ。  

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT name
    FROM characters
    WHERE job_id IN (
      SELECT job_id
      FROM jobs
      WHERE name IN ('Wizard', 'Priest')
    );
    ```

    - **答え**: <span class="masked">カラム数は「1」、複数レコードを返すことも「許容される」。`IN` は、集合に対して job_id が含まれるかを判定。</span>

- 次の SQL において、サブクエリが返す結果セットの「カラム数」と、複数のレコードを返すことが「許容される」か「許容されない」かを答えよ。  

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT
      name,
      (
        SELECT name
        FROM jobs
        WHERE job_id = characters.job_id
      ) AS job_name
    FROM characters;
    ```

    - **答え**: <span class="masked">カラム数は「1」、複数レコードを返すことは「許容されない」。外側の各レコードの **job_name** に出力する単一の値が必要。</span>

- 次の SQL は、サブクエリが返すレコードが 1 件だけであってもエラーになる。その原因を答えよ。

    ```sql{.numberLines caption="定着確認"}
    SET search_path TO w10;

    SELECT name
    FROM characters
    WHERE job_id IN (
      SELECT job_id, name
      FROM jobs
      WHERE name = 'Priest'
    );
    ```

    - **答え**: <span class="masked">サブクエリが **job_id** と **name** の2カラムを返すため。ここでは、複数のレコードを返すことはできるが、カラム数は 1 である必要がある。</span>

- 🏅 応用情報技術者試験 令和 4 年度秋期 午前 [問28](https://www.ap-siken.com/kakomon/04_aki/q28.html)

- 🏅 基本情報技術者試験 平成 28 年度秋期 午後 [問3 設問3](https://www.fe-siken.com/kakomon/28_aki/pm03.html)

#### SQLドリル💻

やや難易度の高い問題も含まれているため、数分考えても解決しない場合は、<i class="fa-brands fa-github"></i>[解答例](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/10/drill) を参照して理解してください。そのうえで、必ず自分で SQL を書き直してみてください。

::: {.balloon .char-01 .face-01 .tone-pink}
解答例を見て「分かった」と感じても、実際に SQL を記述できない場合、それは理解できているのではなく **理解したという錯覚** に陥っているだけです。注意してください。
::::

- `ex-02_1.sql` 👉 **items** テーブルから「どのキャラも所持していないアイテム」を抽出し、次のような結果セットを得るような SQL 文を記述せよ (**item_id** の昇順で整列すること)。ただし、結合 ( `JOIN` ) ではなくサブクエリを用いた SQL 文とすること。

  ```
  item_id |     name      |   description    
  ---------+---------------+------------------
        4 | Giga Potion   | 単体HPを完全回復
        8 | Paralyze Cure | 麻痺状態を回復
  ```

- `ex-02_2.sql` 👉 **items** テーブルから「全キャラクタを通算した所持数量の合計が 5 個以下であるアイテム」を抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、結合ではなくサブクエリを用いた SQL 文とすること。

  ```
  item_id |       name       |     description      
  ---------+------------------+----------------------
        2 | High Potion      | 単体HPを中回復
        3 | Mega Potion      | 単体HPを大回復
        4 | Giga Potion      | 単体HPを完全回復
        6 | High Mana Potion | 単体MPを大回復
        8 | Paralyze Cure    | 麻痺状態を回復
       12 | Climbing Rope    | 崖や段差を乗り越える
  ```

- `ex-02_3.sql` 👉 **characters** テーブルから、どのギルドにも所属していないキャラクタを抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、結合ではなくサブクエリを用いた SQL 文とすること。

  ```
  character_id |  name   |     deleted_at      
  --------------+---------+---------------------
              3 | Charlie | 
              4 | Tom     | 
              5 | Ivan    |
              9 | Walter  | 2023-08-31 07:10:00
             18 | Carol   |
  ```

- `ex-02_4.sql` 👉 **characters** テーブルから「ジョブが Wizard または Priest のキャラクタ (ただし、**deleted_at** が `NULL` のみ) 」を抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、結合ではなくサブクエリを用いた SQL 文とすること。

  ```
  character_id |  name   | job_id | deleted_at 
  --------------+---------+--------+------------
              1 | Marvin  |      5 |
              3 | Charlie |      6 |
              6 | Alice   |      5 |
             11 | Ellen   |      6 |
             13 | Mallet  |      6 |
             18 | Carol   |      5 |
             19 | Jack    |      6 |
  ```

- `ex-02_5.sql` 👉 **items** テーブルから「所持しているキャラクタの人数が 2 名以下であるアイテム」を抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、結合ではなくサブクエリを用いた SQL 文とすること。
  - **ヒント**: サブクエリで COUNT と HAVING を利用

    ```
    item_id |     name      |     description      
    ---------+---------------+----------------------
          2 | High Potion   | 単体HPを中回復
          4 | Giga Potion   | 単体HPを完全回復
          8 | Paralyze Cure | 麻痺状態を回復
         12 | Climbing Rope | 崖や段差を乗り越える
    ```

- `ex-02_6.sql` 👉 **items** テーブルから「重量が最大のもの」を抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、結合ではなくサブクエリを用いた SQL 文とすること。

  ```
  item_id |     name      | weight_kg |     description      
  ---------+---------------+-----------+----------------------
        11 | Torch         |       1.5 | 洞窟内を明るく照らす
        12 | Climbing Rope |       1.5 | 崖や段差を乗り越える
  ```

- `ex-02_7.sql` 👉 各キャラクタが所持するアイテム種類数を集計し、次のような結果セットを得るような SQL を記述せよ。ただし、結合ではなくサブクエリを用いた SQL とすること。
  - **ヒント**: SELECT句で相関サブクエリを使用

  ```
  character_id |  name   | item_kinds 
  --------------+---------+------------
              1 | Marvin  |          3
              2 | Zach    |          2
              3 | Charlie |          2
              4 | Tom     |          1
              5 | Ivan    |          2
              6 | Alice   |          3
              7 | Trudy   |          3
              8 | Bob     |          0
              9 | Walter  |          4
  ～～以下略～～
  ```

## 内部結合

先のセクションでは、データが複数のテーブルに分散して存在しているとき、それらを組み合わせて情報を引き出すための方法のひとつとして「**サブクエリ**」について学びました。

同様に、複数のテーブルを対象に情報を引き出す方法として「**結合**」があります。結合には、大きくわけて

1. **内部結合** ( `INNER JOIN` )
2. **外部結合** ( `OUTER JOIN` )
3. **直積** ( `CROSS JOIN` )

の 3 つが存在します。

まずは、シンプルで使用頻度も高い「**<u>内部結合</u>**」について学んでいきます。


::: {.balloon .char-01 .face-05 .tone-blue}
このセクションの学習内容は、教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第7章の「7-2 結合」(pp.233–238)** に対応しています。

ウェブテキストと並行して教科書を読み、掲載されている SQL 文を実際に記述・実行することで、学習内容への理解をさらに深めることができます。
:::

### 内部結合の概要

**内部結合** (`INNER JOIN`) は、指定した結合条件に基づいて、**複数のテーブルから条件を満たす行どうしを組み合わせた表を生成します**。内部結合には、次のような特徴があります。

- 結合条件を満たす行の組 (＝結合条件の評価結果が `TRUE` となる行の組) のみが結果セットに含まれる。
- **テーブル間で対応するデータが揃っている行だけを取得したい場合** に利用される。

文章だけではイメージしづらいため、ここからは具体例を見ていきます。以下では、次に示す **jobs** と **characters** の 2 つのテーブルが存在するものとします。

**▼ jobs テーブル**

| <u>job_id</u> | name | attack_gain |
|:---:|:---:|:---:|
| 1 | Fighter | 3 |
| 2 | Monk | 4 |
| 3 | Ninja | 5 |
| 4 | Samurai | 3 |
| 5 | Priest | 0 |
| 6 | Wizard | -1 |

**▼ characters テーブル**

| <u>character_id</u> | name | level | job_id |
|:---:|:---:|:---:|:---:|
| 1 | Marvin | 35 | 5 |
| 2 | Zach | 62 | 3 |
| 3 | Charlie | 57 | |
| 4 | Tom | 1 | 1 |

- ここでは、内部結合の仕組みを説明するために、演習用の **w10.characters** とは異なり、**characters.job_id** に「非NULL制約」は設定されていないものとします。

各テーブルの主キーは下線で示しています。また、**characters.job_id** には、次のような **外部キー制約** が設定されているものとします。

```sql{.numberLines caption="外部キー制約"}
job_id INTEGER REFERENCES jobs (job_id)
```

このとき、`characters.job_id = jobs.job_id` を結合条件として **内部結合** を行うと、次のような結果セットが得られます。

**▼ 内部結合の結果セット**

| character_id | character_name | level | job_id | job_name | attack_gain |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Marvin | 35 | 5 | Priest | 0 |
| 2 | Zach | 62 | 3 | Ninja | 5 |
| 4 | Tom | 1 | 1 | Fighter | 3 |

内部結合では、**対応づけに成功した行の組だけ** (＝結合条件の評価結果が `TRUE` となる行の組だけ) が結果セットに含まれます。そのため、次の点に注意してください。

- どのキャラからも参照されていないジョブ (Monk や Wizard など) は、結果セットに含まれません。
- **job_id** が `NULL` であるキャラクタ (Charlie) も、結果セットに含まれません。
  - `NULL` を含む `=` による比較の結果は `UNKNOWN` となるため、結合条件を満たしません。

このような特性から、内部結合は、SQLドリルの `ex-02_1.sql` のように「**どのキャラも所持していないアイテムを抽出する**」あるいは「**どのキャラも就いていないジョブを抽出する**」といった、対応するデータが存在しない行を直接抽出する用途には適していません。この点が、次回講義で扱う **外部結合** との大きな違いになります。

なお、ここでは、**主キー** (**jobs.job_id**) と **それを参照する外部キー** (**characters.job_id**) の値が等しいことを結合条件としていますが、結合条件に使用するカラムが、必ずしも主キーと外部キーの関係にある必要はありません。


#### 定着確認

- 内部結合では、結合条件の評価結果が `FALSE` または `UNKNOWN` となる行は結果セットに含まれない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>
- CHECK 制約では、条件の評価結果が `FALSE` となる場合に制約違反となる。一方、評価結果が `UNKNOWN` となる場合は制約違反とはならない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>
- 内部結合は、主キーと、それを参照している外部キーのみが、結合条件に使用可能である。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>


### 内部結合のSQL構文

**内部結合**は SQL の `FROM` 句において、`INNER JOIN` と `ON` というキーワードを用いて指定します。たとえば、characters と jobs を「**job_id**」で内部結合する場合、次のような SQL を記述します。

- 演習環境で実行し、実際に、どのような結果セットが得られるかを確認してください。

```sql{.numberLines caption="select-join_01.sql（job_idによるcharactersとjobsの内部結合）"}
SELECT
  character_id,
  characters.name, -- ◀ 注目
  level,
  jobs.job_id, -- ◀ 注目
  jobs.name, -- ◀ 注目
  attack_gain
FROM
  characters
  INNER JOIN jobs ON characters.job_id = jobs.job_id; -- ◀ 注目
```

- 基本的に内部結合では `characters INNER JOIN jobs` と記述しても、`JOIN` 前後のテーブルの順番を入れ替えて `jobs INNER JOIN characters` と記述しても結合される行の組合せは同じとなります (結合の順番は結果に影響しません)。
  - ただし、テーブルの記述順が内部的な実行計画に影響を与えることがあります。また、`ORDER BY` 句を指定しない場合、結果セットの <span class="masked">並び順</span> が変わることがあります。

::: {.balloon .char-01 .face-01 .tone-pink}

ここで、注意してほしいのが `SELECT` 句の記述です。**name** や **job_id** のように<u>両方のテーブルに「同名のカラム」が存在している場合</u>は「**<u>どちらのテーブルに存在するカラムであるか</u>**」を明示する必要があります。

もし、**第03行目** で、`characters.name` ではなく `name` だけを指定すると、次のようなエラーが発生します。

```
psql:<stdin>:XX: ERROR:  列参照"name"は曖昧です
```
:::


一方で、**level** のように、結合対象のテーブル間でカラム名が重複していない場合は、そのまま指定することができます。ただし、将来的にカラムが追加される可能性があることや、可読性・識別性の観点から <span class="masked">テーブル名を明示する書き方が推奨</span> されます。その際、実務では次のセクションで説明するように、テーブルの別名 (**エイリアス**) が用いられます。

::: {.balloon .char-01 .face-04 .tone-blue}

ここでは 2つのテーブルを結合していますが、実務では **数個から十数個のテーブルを同時に結合すること** もあります。このような状況でテーブル名を省略してカラムを指定すると SQL の可読性や保守性が著しく低下します。
::::

なお、SQL標準 (PostgreSQL を含む) では、`INNER JOIN` を `JOIN` のように省略表記することもできます。

:::prompts 
- RDB における「実行計画」とはなんですか。初心者向けにざっくりと概要を教えてください。
:::

#### 定着確認

- 内部結合 (`INNER JOIN`) においては、`table_1 INNER JOIN table_2` と `table_2 INNER JOIN table_1` のように、結合するテーブルの記述順を入れ替えたとき、結果セットの正味の内容が変わる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 内部結合 (`INNER JOIN`) では、3つ以上のテーブルを同時に結合することはできない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 標準SQLでは `OUTER JOIN` を `JOIN` のように略表記できる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- **characters** テーブル と **jobs** テーブルの両方に、**name** という同名のカラムが存在する。この2つのテーブルを内部結合するとき、`SELECT` 句で **characters** の `name` を指定する書き方を答えよ。
  - **答え**: <span class="masked">`characters.name`</span>

次の2問では、内部結合を `FROM A, B WHERE A.id = B.id` の形で記述しています。この書き方は、`FROM A JOIN B ON A.id = B.id` と同じ意味になります。

- 🏅 基本情報技術者試験 平成 31 年度春期 午前 [問29](https://www.fe-siken.com/kakomon/31_haru/q29.html)

- 🏅 基本情報技術者試験 平成 28 年度秋期 午前 [問29](https://www.fe-siken.com/kakomon/28_aki/q29.html)

### 内部結合のSQL構文 (エイリアス使用)

さきほどの **select-join_01.sql** は、PostgreSQL では、次のように記述することもできます。本科目では保守性と可読性の関係から、原則として `INNER JOIN` を `JOIN` と略記し、テーブルには 1 から 2 文字のエイリアス (別名) を設定していきます。

```sql{.numberLines caption="select-join_02.sql (結合におけるエイリアスの使用)"}
SELECT
  c.character_id,
  c.name,
  c.level,
  j.job_id,
  j.name,
  j.attack_gain
FROM
  characters AS c
  JOIN jobs AS j ON c.job_id = j.job_id;
```

ここでは `AS c` や `AS j` のように、テーブルに「**1文字のエイリアス (別名)**」を指定していますが <span class="masked">エイリアスは必ずしも1文字である必要はありません</span>。ただし、結合条件やカラムの参照などで繰り返し記述することになるため、実務でも 1 ～ 2 文字程度の短いエイリアスがよく用いられます。

#### 定着確認

過去問では、テーブルの別名を指定する `AS` が省略されている場合もあります。たとえば、`FROM 社員 S1` は `FROM 社員 AS S1` と同じ意味になります。

- 🏅 応用情報技術者試験 平成 23 年度特別 午前 [問30](https://www.ap-siken.com/kakomon/23_toku/q30.html)

- 🏅 データベーススペシャリスト試験 令和 2 年度秋期 午前Ⅱ [問10](https://www.db-siken.com/kakomon/02_aki/am2_10.html) (相関サブクエリの復習)

#### SQLドリル💻

**create-tables.sql** および **insert-records.sql** で初期化した **items**、**jobs**、**characters**、**guilds**、**guild_characters**、**character_items**、**gold_transfers** を対象として、次の要求を満たす SQL を記述せよ。

- `ex-03_1.sql` 👉 **characters** と **guilds** テーブルから、次のような結果セットを得るような SQL 文を記述せよ (**guild_id** の昇順で整列すること)。ただし、内部結合を用いた SQL文 とすること。

  ```
  guild_id |  name  | owner_name | owner_level 
  ----------+--------+------------+-------------
          1 | Yamato | Marvin     |          35
          2 | D.D.D  | Ellen      |          51
          3 | hameln | Bob        |          33
```

- `ex-03_2.sql` 👉 `ex-03_1.sql` と同じ結果セットを得る SQL 文を記述せよ。ただし、<u>結合を使用せず、サブクエリ (相関サブクエリ) を用いた SQL文 とすること</u>。

- `ex-03_3.sql` 👉 **characters** と **character_items** テーブルから、次のような結果セットを得るような SQL 文を記述せよ (**character_id**、**item_id** の昇順で整列すること)。ただし、内部結合を用いた SQL 文とすること。

  ```
  character_id |  name   | item_id | qty 
  --------------+---------+---------+-----
              1 | Marvin  |       1 |   2
              1 | Marvin  |       7 |   1
              1 | Marvin  |      10 |   1
              2 | Zach    |       3 |   1
              2 | Zach    |      11 |   2
  ～以下略～
  ```

- `ex-03_4.sql` 👉 ジョブが `Wizard` または `Priest` のキャラクタ (ただし、**deleted_at** が `NULL` のキャラクタのみ) を抽出し、次のような結果セットを得るような SQL 文を記述せよ。ただし、内部結合を用いた SQL 文とすること。
  - `ex-02_4.sql` では、同様の処理を「サブクエリ」を用いて実装をしている。両者を比較せよ。

  ```
  character_id |  name   |  job   | deleted_at 
  --------------+---------+--------+------------
              1 | Marvin  | Priest |
              3 | Charlie | Wizard |
              6 | Alice   | Priest |
            11 | Ellen   | Wizard |
            13 | Mallet  | Wizard |
            18 | Carol   | Priest |
            19 | Jack    | Wizard |
  ```

- `ex-03_5.sql` 👉 全キャラクタを通算した所持数量の合計が 6 個以上であるアイテムを抽出し、次のような結果セットを得る SQL 文を記述せよ。ただし、内部結合を用いた SQL 文とすること。
  - 参考: `ex-01_5.sql` でも同様の処理をしている。

  ```
  item_id |     name      | 所持総数 
  ---------+---------------+----------
        1 | Potion        |       16
        5 | Mana Potion   |        9
        7 | Antidote      |        8
        9 | Angel Feather |        6
        10 | Chimera Wing  |        7
        11 | Torch         |        9
  ```

- `ex-03_6.sql` 👉 各ジョブに就いているキャラクタの人数を集計し、次のような結果セットを得る SQL 文を記述せよ。ただし、論理削除済みのキャラクタは除外し (**characters.deleted_at** が `NULL` のキャラクタのみを集計対象とし)、**job_id** の昇順に整列すること。

  ```
  job_id |   job   | count 
  --------+---------+-------
        1 | Fighter |     4
        2 | Monk    |     2
        3 | Ninja   |     2
        4 | Samurai |     2
        5 | Priest  |     3
        6 | Wizard  |     4
  ```

- `ex-03_7.sql` 👉 `ex-03_6.sql` に、次のように全ジョブの合計人数を加えた結果セットを得るような SQL を記述せよ。
  - ヒント: 全体集計には `ROLLUP` を利用 ([第05回講義](lecture05.html#rollupによる全体集計))

  ```
  job_id |   job   | count 
  --------+---------+-------
        1 | Fighter |     4
        2 | Monk    |     2
        3 | Ninja   |     2
        4 | Samurai |     2
        5 | Priest  |     3
        6 | Wizard  |     4
          | (Total) |    17
  ```

### 3つ以上のテーブルの内部結合


内部結合 ( `INNER JOIN` ) では、**3つ以上のテーブル**を対象に結合することもできます。例として、次に示す論理ER図のような関係をもつ **characters**、**character_items**、**items** という 3 つのテーブルを結合することを考えていきます。

![img](figs/10/LER-02.png)

ここで **character_items** は、キャラクタとアイテムの関係を表す「**中間テーブル**」となっています。これらの3つのテーブルを結合し、キャラクタ名、アイテム名、所持数の一覧を得るには、以下のような SQL を記述します。

- **第08行目** から **第10行目** が「内部結合」に関する記述になります。複数の JOIN が連続すると、構文のまとまりが把握しづらくなります。各 JOIN と、それに対応する ON 句をひとまとまりとして捉え、じっくりと読み解いてください。

```sql{.numberLines caption="select-join_03.sql"}
SELECT
  c.character_id,
  c.name AS "character",
  i.item_id,
  i.name AS "item",
  ci.qty
FROM
  characters AS c
  JOIN character_items AS ci ON c.character_id = ci.character_id
  JOIN items AS i ON i.item_id = ci.item_id
ORDER BY
  c.character_id,
  i.item_id;
```

実行結果は、次のようになります。実際に試してみてください。

```
 character_id | character | item_id |       item       | qty 
--------------+-----------+---------+------------------+-----
            1 | Marvin    |       1 | Potion           |   2
            1 | Marvin    |       7 | Antidote         |   1
            1 | Marvin    |      10 | Chimera Wing     |   1
            2 | Zach      |       3 | Mega Potion      |   1
            2 | Zach      |      11 | Torch            |   2
            3 | Charlie   |       6 | High Mana Potion |   1
            3 | Charlie   |       9 | Angel Feather    |   2
            4 | Tom       |       1 | Potion           |   1
 ～以下略～
```

先に述べたように、内部結合は「**どの組み合わせで結合するか (結合条件)**」が同じであれば、`FROM` 句の書き方をある程度入れ替えても、結果セットの正味の内容は同じものとなります (結果セットに含まれるデータは変わりません)。

::: {.balloon .char-01 .face-02 .tone-yellow}
たとえば、 **第08行目** から **第10行目** を以下のように書き換えても、結合される行の組合せは変わらず、同じ結果セットが得られます。

```sql{.numberLines caption="内部結合の別記述" startFrom="8"}
character_items AS ci
JOIN items AS i ON ci.item_id = i.item_id
JOIN characters AS c ON ci.character_id = c.character_id
```

ただし、 `ORDER BY` を指定していない場合は、行の並び順は変わる可能性があります。
:::


#### SQLドリル💻

- `ex-04_1.sql` 👉 次に示すような結果セットを得る SQL 文を記述せよ。
  - 整列順は、**guild_id** を昇順とし、同一ギルド内では 所有者 → 非所有者 の順に並べ、さらに level を降順で整列すること。
  - 論理削除済みのキャラクタは集計から除外すること。

  ```
  guild_id | guild  | member | level | is_owner 
  ----------+--------+--------+-------+----------
          1 | Yamato | Marvin |    35 | *
          1 | Yamato | Dave   |    68 |
          1 | Yamato | Trudy  |    48 |
          1 | Yamato | Alice  |    42 |
          2 | D.D.D  | Ellen  |    51 | *
          2 | D.D.D  | Mallet |    64 |
          2 | D.D.D  | Zach   |    62 |
          2 | D.D.D  | Wendy  |    56 |
          2 | D.D.D  | Eve    |    46 |
          2 | D.D.D  | Alice  |    42 |
          3 | hameln | Bob    |    33 | *
          3 | hameln | Steve  |    70 |
          3 | hameln | Dave   |    68 |
          3 | hameln | Jack   |    61 |
          3 | hameln | Oscar  |    44 |
  (15 行)
  ```

- `ex-04_2.sql` 👉 次に示すような結果セットを得る SQL 文を記述せよ。
  - 整列順は、所属人数の降順とすること。
  - 論理削除済みのキャラクタは集計から除外すること。
  - 内部結合のみで実装する方法、相関サブクエリを併用する方法などがあります。

  ```
  guild_id |  name  | owner  | member_count | avg_level 
  ----------+--------+--------+--------------+-----------
          2 | D.D.D  | Ellen  |            6 |      53.5
          3 | hameln | Bob    |            5 |      55.2
          1 | Yamato | Marvin |            4 |      48.3
  (3 行)
  ```

- `ex-04_3.sql` 👉 次に示すようにギルドごとにジョブ別の人数を集計した結果セットを得る SQL 文を記述せよ。
  - 第1キーを **guild_id** (昇順)、第2キーを **job_id** (昇順) とすること。 
  - 論理削除済みのキャラクタは集計から除外すること。

  ```
  guild_id | guild  |   job   | count 
  ----------+--------+---------+-------
          1 | Yamato | Fighter |     1
          1 | Yamato | Samurai |     1
          1 | Yamato | Priest  |     2
          2 | D.D.D  | Fighter |     1
          2 | D.D.D  | Ninja   |     2
          2 | D.D.D  | Priest  |     1
          2 | D.D.D  | Wizard  |     2
          3 | hameln | Fighter |     1
          3 | hameln | Monk    |     1
          3 | hameln | Samurai |     2
          3 | hameln | Wizard  |     1
  (11 行)
  ```

::: {.balloon .char-01 .face-05 .tone-blue}

0人のジョブも表示したい場合、次回講義で扱う **外部結合** を使用します。
:::

## 授業時間外学習の指示

🚨**本科目は「学修単位科目」であり、1回の講義あたり「4時間相当」の授業時間外学習が求められる科目です**🏃

- 次回の講義で「**小テスト❽**」を実施します。
  - 主に **SQLドリル**、**定着確認**、**演習** から出題します。
- **外部結合** ( `OUTER JOIN` ) について予習しておいてください。
  - 教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第7章の「7-2 結合」のなかの「外部結合」(pp.239–241)** に対応しています。
- 次のYouTube動画がおすすめです。時間があるときに視聴してください。
  - [AIが代わりに書く時代に「SQLを学ぶ意味」はあるのか](https://www.youtube.com/watch?v=ft-OviQjSgA) 4分17秒
  - [やらかし注意。SQLでやるな、NoSQLでやるな、を完全整理](https://www.youtube.com/watch?v=RjIYL-g53_g) 6分25秒

---

- この講義資料を再読・熟読し「不明な用語」や「理解が不十分な用語」があればインターネットや、ChatGPTなどの生成AIを利用して解決してください。また、興味関心を持ったトピックについて、ウェブ、生成AI、YouTube動画などを利用して知識を広げ、理解を深めてください。
  - 特に 「**プロンプト例**」を示しているものについては、実際に生成AIにプロンプトを投げ、さらに対話を重ねることで、知識の幅を広げるだけでなく、理解をより深く確かなものにしてください。
- 講義資料内の「**演習**」や「**SQLドリル**」に再度取り組んでください。特に、**SQLドリル**💻 は、授業時間中に1回取り組むだけでは定着しないので注意してください。
