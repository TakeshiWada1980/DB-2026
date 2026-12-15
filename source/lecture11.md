---
var:
  header-title: "2026-4I データベース工学 第11回 講義資料"
  header-date: "2026年12月16日 (水) 1時限"
---

# 第11回 4I-データベース工学

## 連絡と準備

- **小テスト❽** を実施します。
  - シラバス記載のように、「小テスト」は最終評価の <span class="masked">35\%</span> に相当します。
  - 遅刻・欠席等により追試験を希望する場合は [第01回講義で案内した手続き](lecture01.html#成績評価法と履修上の注意) を行ってください。

### 今回の講義の概要と達成目標

[第10回講義](lecture10.html#内部結合) では、**内部結合** ( `INNER JOIN` ) という **テーブルの結合処理** について学びました。

::: {.balloon .char-01 .face-02 .tone-yellow}
内部結合は、**結合条件を満たす行の組み合わせだけ**を結果セットとして得る結合方法でした。

例えば、キャラクタの情報を管理するテーブルと、各キャラクタの所持アイテムの情報を管理するテーブルを結合して、「**キャラクタとその所持アイテム**」の一覧を取得する場合を考えてみます。このとき、**内部結合**では <span class="masked">アイテムを何も持っていないキャラクタ</span> を結果セットに含めることはできませんでした。

しかし、実際には、アイテムを持っていないキャラクタも含めて一覧を取得したいことがあるハズです。また、2 つのテーブルの行の組み合わせを、条件を設けずに片っ端から取得したいこともあるハズです。

そのようなときに必要になってくるのが、今回の講義で学ぶ **外部結合** や **直積** という結合処理になります。
:::

今回の講義では、新たに次の 4 種類のテーブル結合について学んでいきます。

1. **左外部結合** ( `LEFT OUTER JOIN` )
2. **右外部結合** ( `RIGHT OUTER JOIN` )
3. **完全外部結合** ( `FULL OUTER JOIN` )
4. **直積** ( `CROSS JOIN` )

それぞれの結合処理の特性を理解し、次のことができるようになることを目指します。

:::{.note .type-tips}
**達成目標**

- 取得したいデータの要件に応じて、適切な結合方法 (内部結合、外部結合、直積) を選択し、クエリを記述できる。
- SQL に記述された結合方法と結合条件を読み解き、どのような行が結果セットに含まれ、どのカラムの値が `NULL` になるかを説明できる。
- 外部結合と集約関数を組み合わせて、対応する明細データが 0 件の場合も含めた集計ができる。
- 直積を利用して 2 つのテーブルの行の全組み合わせを取得し、結合前の各テーブルの行数から結果セットの行数を求めることができる。
:::

### ハンズオン学習の準備

次の手順でSQL演習環境を立ち上げ、教材の更新を取得してください。

- [SQL演習環境の動作確認](lecture04.html#sql演習環境の動作確認-前回復習) @ 第04回講義
- [教材の更新の取得](lecture04.html#教材の更新の取得) @ 第04回講義

また、演習環境の [from-teacher/11/setup.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/11/setup.sql) を実行して、`w11` スキーマに次のテーブル群を作成してください。

- **items**
- **jobs**
- **characters**
- **character_items**

これら 4 つのテーブルは、次の関係となっています (テーブルの定義について確認しておいてください)。

![w11 スキーマのテーブル間の関係](figs/11/LER-01.png)

また、今回の講義では、前回に作成した `w10` スキーマのテーブル群も使用します。

::: {.balloon .char-01 .face-05 .tone-blue}
`w10` スキーマのテーブルと初期データは **from-teacher/10/create-tables.sql** と **from-teacher/10/insert-records.sql** で準備できます。
:::

## 前回の復習 (内部結合)

前回の講義では、**内部結合** ( `INNER JOIN` ) を扱いました。まずは、その復習から始めていきます。

**内部結合**では、`FROM` 句のなかで結合するテーブルと結合条件を指定しました。たとえば、以下のように `FROM` 句を記述することで、**characters** と **jobs** の2つのテーブルを、**job_id** の値が一致することを条件として結合することができました。

```sql{.numberLines caption="select-inner_join_01.sql（内部結合）"}
SET
  search_path TO w11;

SELECT
  c.character_id,
  c.name,
  j.name AS "job"
FROM
  characters AS c
  JOIN jobs AS j ON c.job_id = j.job_id
ORDER BY
  c.character_id;
```

- 前回も説明したように、`INNER JOIN` は `JOIN` と省略して記述することができます。これは PostgreSQL 独自の仕様ではなく、SQL 標準に沿ったものです。

`w11` スキーマでは、**jobs** と **characters** テーブルに次のようなデータを用意しています。ここで、<u>下線</u>は「**主キー**」であること、空欄は `NULL` であることを表しています。

**▼ w11.jobs テーブル**

| <u>job_id</u> | name |
|:------:|:-------:|
|   1    | Fighter |
|   2    | Monk    |
|   3    | Ninja   |
|   4    | Samurai |
|   5    | Priest  |
|   6    | Wizard  |

**▼ w11.characters テーブル**

| <u>character_id</u> | name | job_id |
|:--:|:-------:|:--:|
| 1 | Marvin  | 5 |
| 2 | Zach    |  |
| 3 | Charlie | 6 |
| 4 | Tom     | 1 |
| 5 | Alice   | 5 |

このとき、上記の **select-inner_join_01.sql** の実行結果は次のようになります。

```
 character_id |  name   |   job
--------------+---------+---------
            1 | Marvin  | Priest
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```

::: {.balloon .char-01 .face-01 .tone-pink}
ここで注意すべきは、**character_id** が `2` の Zach が、**結果セットに含まれていないこと** です。
:::

**内部結合**では、`ON` で指定した結合条件 (ここでは `c.job_id = j.job_id` ) が `TRUE` になる **行の組み合わせだけ** (＝<span class="masked">つまり、job_id の対応づけに成功した行の組だけ</span>) が結果セットに含まれるようになります。この挙動については、前回講義で確認済みです。

Zach の場合、**characters.job_id** は `NULL` であり、**jobs** テーブルのどの行と組み合わせても、等値比較 `c.job_id = j.job_id` の評価結果は <span class="masked">UNKNOWN</span> となり、その結果、Zach は結果から除外されてしまいます。

- 参考： [3値論理](lecture04.html#sqlの3値論理) (第04回講義)

::: {.note .type-tips}
**ON に `OR c.job_id IS NULL` を追加すると...**

Zach を結果に含めたいからといって `select-inner_join_01.sql` の結合条件に `OR c.job_id IS NULL` を追加したとします。Zach の行の並びも確認できるように、整列キーには `j.job_id` を加えます。

```sql{.numberLines caption="結合条件と整列キーの変更" startFrom="10"}
  JOIN jobs AS j ON c.job_id = j.job_id OR c.job_id IS NULL
ORDER BY
  c.character_id,
  j.job_id;
```

この変更を加えると、次のような結果セットが得られます。

```
 character_id |  name   |   job
--------------+---------+---------
            1 | Marvin  | Priest
            2 | Zach    | Fighter
            2 | Zach    | Monk
            2 | Zach    | Ninja
            2 | Zach    | Samurai
            2 | Zach    | Priest
            2 | Zach    | Wizard
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```
- `c.job_id IS NULL` が `TRUE` になる Zach の行は、**jobs** テーブル側の全行と結びつくため、ジョブの数だけ結果セットに現れます。

:::

次に、内部結合を用いて **ジョブ別のキャラ人数** を集計してみます。

```sql{.numberLines caption="select-inner_join_02.sql ジョブ別のキャラ人数の集計"}
SET
  search_path TO w11;

SELECT
  j.job_id,
  MAX(j.name) AS "name",
  COUNT(*)
FROM
  characters AS c
  JOIN jobs AS j ON c.job_id = j.job_id
GROUP BY
  j.job_id
ORDER BY
  j.job_id;
```


実行結果は次のようになります。

```
 job_id |  name   | count
--------+---------+-------
      1 | Fighter |     1
      5 | Priest  |     2
      6 | Wizard  |     1
```

::: {.balloon .char-01 .face-02 .tone-yellow}
この結果セットには `Monk` や `Ninja`、`Samurai` といった <span class="masked">キャラが 0 人のジョブ</span> の情報が欠落しています。内部結合では、**characters** 側に対応する行が存在しないジョブは、集計対象にすら含まれません。
:::

実際にデータベースを利用する場面では、「何人いるか」だけでなく「**誰もいない (0 人である)**」という情報も重要になります。しかし、<u>**内部結合で得られた結果セットを集計するだけでは、そのような情報が集計結果から抜け落ちてしまいます**</u>。

この問題を解決する方法として、今回の講義では **外部結合** ( `OUTER JOIN` ) について学んでいきます。

#### 演習

- **select-inner_join_01.sql** の `FROM` を次のように書き換えても **結果セットの内容が同じであること** を確認してください。つまり、内部結合では「取得するカラムと結合条件を保ったまま左右を入れ替えても結果が同じになること」を確認してください。
  - 変更前: `FROM characters AS c JOIN jobs AS j ON c.job_id = j.job_id`
  - 変更後: `FROM jobs AS j JOIN characters AS c ON c.job_id = j.job_id`

確認後は、変更前の状態に戻しておいてください。

#### SQLドリル💻 (前回の復習)

この SQL ドリルでは `w11` スキーマのテーブル群を使用します (SQLファイルの冒頭に `SET search_path TO w11;` を記述してください)。

- `ex-01_1.sql` 👉 サブクエリを使用して **characters** と **jobs** から次のような結果を得る SQL 文を記述せよ。
  - **サブクエリ** (副問い合わせ) については [前回講義](lecture10.html#サブクエリ-副問い合わせ) で学習済みです。

    ```
     character_id |  name   |   job
    --------------+---------+---------
                1 | Marvin  | Priest
                2 | Zach    |
                3 | Charlie | Wizard
                4 | Tom     | Fighter
                5 | Alice   | Priest
    ```

- `ex-01_2.sql` 👉 サブクエリを使用して **characters** と **jobs** から次のような結果を得る SQL 文を記述せよ。

    ```
     job_id |  name   | count
    --------+---------+-------
          1 | Fighter |     1
          2 | Monk    |     0
          3 | Ninja   |     0
          4 | Samurai |     0
          5 | Priest  |     2
          6 | Wizard  |     1
    ```

- `ex-01_3.sql` 👉 サブクエリを使用して **characters** と **jobs** から次のような結果を得る SQL 文を記述せよ。
  - job カラムが `NULL` の箇所を `---` で表示する。
  - **ヒント**: <span class="masked">COALESCEを利用</span>

    ```
     character_id |  name   |   job
    --------------+---------+---------
                1 | Marvin  | Priest
                2 | Zach    | ---
                3 | Charlie | Wizard
                4 | Tom     | Fighter
                5 | Alice   | Priest
    ```

#### SQLドリル💻 (EX)

前回講義で扱った `w10` スキーマのテーブル群を使用する演習問題です。

- `ex-01_4.sql` 👉 次のように各ジョブの最高レベルのキャラを出力する SQL 文を記述せよ。**deleted_at** に値が入っているキャラも対象とし、最高レベルのキャラが同じジョブに複数いる場合は全員を出力すること。
  - ヒント: <span class="masked">内部結合に加えて `WHERE` 句で相関サブクエリを使用する</span>

    ```
     job_id |   job   | character_id |  name  | level
    --------+---------+--------------+--------+-------
          1 | Fighter |           17 | Wendy  |    56
          2 | Monk    |            5 | Ivan   |    39
          3 | Ninja   |            2 | Zach   |    62
          4 | Samurai |            9 | Walter |    73
          5 | Priest  |           15 | Trent  |    50
          6 | Wizard  |           13 | Mallet |    64
    ```
- `ex-01_5.sql` 👉 2 種類の異なるアイテムの「セット販売」を考える (価格は単品合計の 3 割引きで、端数は四捨五入する)。次のように、四捨五入後の価格が 3,500 ゴールド以上となるセットをすべて出力する SQL 文を記述せよ。アイテムの順番だけが異なるセットは同じ組み合わせとして扱うこと。
  - ヒント: <span class="masked">items テーブル同士を内部結合する</span>

    ```
         item_1 (price)      |     item_2 (price)      | discounted_price
    -------------------------+-------------------------+------------------
     Potion (200)            | High Mana Potion (5000) |             3640
     High Potion (600)       | High Mana Potion (5000) |             3920
     Mega Potion (1200)      | Giga Potion (4000)      |             3640
     Mega Potion (1200)      | High Mana Potion (5000) |             4340
     Giga Potion (4000)      | Mana Potion (1000)      |             3500
     Giga Potion (4000)      | High Mana Potion (5000) |             6300
     Giga Potion (4000)      | Angel Feather (1200)    |             3640
     Giga Potion (4000)      | Climbing Rope (1000)    |             3500
     Mana Potion (1000)      | High Mana Potion (5000) |             4200
     High Mana Potion (5000) | Antidote (300)          |             3710
     High Mana Potion (5000) | Paralyze Cure (600)     |             3920
     High Mana Potion (5000) | Angel Feather (1200)    |             4340
     High Mana Potion (5000) | Chimera Wing (500)      |             3850
     High Mana Potion (5000) | Torch (820)             |             4074
     High Mana Potion (5000) | Climbing Rope (1000)    |             4200
    (15 行)
    ```

## 外部結合

ここからは `w11` スキーマを使用していきます。

**内部結合** では、結合相手が見つからなかった行は結合結果に含まれませんでした。**外部結合** では、<u>**結合相手が見つからなくても、その行を結合結果に残すことができます**</u>。ここでいう「残す」とは `JOIN` の結果に含めるという意味です。後続の `WHERE` 句で条件を満たさなければ、その行は除外されます。

- **左外部結合** ( `LEFT OUTER JOIN` ) は、`JOIN` の左に書いたテーブルの全行を残します。対応する右側の行がなければ、右側のカラムを `NULL` で補います。
  - 省略形は `LEFT JOIN` です。
  - 「左外部結合」「左側外部結合」「左結合」とも表現します。
- **右外部結合** ( `RIGHT OUTER JOIN` ) は、右に書いたテーブルの全行を残し、対応する行がなければ左側を `NULL` で補います。
  - 省略形は `RIGHT JOIN` です。
  - 「右外部結合」「右側外部結合」「右結合」とも表現します。


::: {.balloon .char-01 .face-05 .tone-blue}
このセクションの学習内容は、教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第7章の「7-2 結合」の「外部結合」(pp.239–241)** に対応しています。

ウェブテキストと並行して教科書を読み、掲載されている SQL 文を実際に記述・実行することで、学習内容への理解をさらに深めることができます。
:::

### 外部結合の使用例

先ほどの **select-inner_join_01.sql** の **第10行目** にある `JOIN` を、以下のように `LEFT JOIN` に書き換え、**select-outer_join_01.sql** とします。

- 省略せずに記述する場合は、`INNER JOIN` を `LEFT OUTER JOIN` に書き換えます。

```sql{.numberLines caption="select-outer_join_01.sql（外部結合）"}
SET
  search_path TO w11;

SELECT
  c.character_id,
  c.name,
  j.name AS "job"
FROM
  characters AS c
  LEFT JOIN jobs AS j ON c.job_id = j.job_id -- ◀ JOIN から LEFT JOIN に変更
ORDER BY
  c.character_id;
```

この SQL を実行すると、内部結合の場合と比べて、得られる結果セットは以下のように変化します。

```
(INNER JOIN の場合)

 character_id |  name   |   job   
--------------+---------+---------
            1 | Marvin  | Priest
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```

```
(LEFT JOIN の場合)

 character_id |  name   |   job   
--------------+---------+---------
            1 | Marvin  | Priest
            2 | Zach    |
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```

::: {.balloon .char-01 .face-05 .tone-blue}

内部結合では除外されていた `character_id = 2` の Zach の行が、左外部結合では結果セットに含まれていることを確認してください。また、その行の **job** カラムの値が `NULL` になっていることにも着目してください。
:::

このように、`FROM` 句で `characters AS c LEFT JOIN jobs AS j` と記述すると、`LEFT JOIN` の左側に記述したテーブル、つまり **characters** テーブルの行は <span class="masked">右側のテーブルに結合条件を満たす相手が存在しなくても結果セット</span> に含まれるようになります。

また、そのような行については、右側のテーブルに由来するカラムの値が <span class="masked">`NULL`</span> で補われるようになります。

### 左外部結合 (LEFT JOIN) と右外部結合 (RIGHT JOIN) の挙動の違い

つづいて、外部結合を利用して、次のように **ジョブ別のキャラクタ人数** を集計する SQL について考えていきます。

```
 job_id |  name   | count 
--------+---------+-------
      1 | Fighter |     1
      2 | Monk    |     0
      3 | Ninja   |     0
      4 | Samurai |     0
      5 | Priest  |     2
      6 | Wizard  |     1
```

まず、先ほどの内部結合を用いた SQL である **select-inner_join_02.sql** (＝ジョブ別のキャラクタ人数を集計する SQL) の **第10行目** にある `JOIN` を、以下のように `LEFT JOIN` に書き換え、**select-outer_join_02-a.sql** としてみます。あわせて、**第07行目** の集計式を `COUNT(c.character_id)` に変更してみます。


```sql{.numberLines caption="select-outer_join_02-a.sql（左外部結合）"}
SET
  search_path TO w11;

SELECT
  j.job_id,
  MAX(j.name) AS "name",
  COUNT(c.character_id)
FROM
  characters AS c
  LEFT JOIN jobs AS j ON c.job_id = j.job_id -- ◀ JOIN から LEFT JOIN に変更
GROUP BY
  j.job_id
ORDER BY
  j.job_id;
```

これを実行すると、次のような結果セットが得られます (実際に実行してみてください)。

```
 job_id |  name   | count 
--------+---------+-------
      1 | Fighter |     1
      5 | Priest  |     2
      6 | Wizard  |     1
        |         |     1
```

この結果には、キャラクタが 0 人のジョブが含まれていません。その一方で、ジョブが未設定のキャラクタが数えられています。

これは、`characters AS c LEFT JOIN jobs AS j` と記述しているため、左側のテーブル (＝**characters**テーブル) の全行を残す形で外部結合が行われ、その結果に対して集計処理が行われていることに起因します。

::: {.balloon .char-01 .face-05 .tone-blue}
`GROUP BY` で集計する前の左外部結合の結果を、キャラクタIDの順に並べると次のようになります。

```
 character_id | character_name | job_id | job_name
--------------+----------------+--------+----------
            1 | Marvin         |      5 | Priest
            2 | Zach           |        |
            3 | Charlie        |      6 | Wizard
            4 | Tom            |      1 | Fighter
            5 | Alice          |      5 | Priest
```

Zach の **job_id** と **job_name** は `NULL` となります。

ただ、**character_id** には値が入っているので、**job_id** が空欄 (`NULL`) のグループでは `COUNT(c.character_id)` の結果が 1 になります。
:::

ここでは、キャラクタが存在しないジョブも含めて「ジョブ別のキャラクタ人数」を集計したいため、<span class="masked">右側のテーブル (＝jobsテーブル) の全行を残す形で外部結合する必要</span> があります。そのためには、次のように **第10行目** において `RIGHT JOIN` (**右外部結合**) を用います。

```sql{.numberLines caption="select-outer_join_02-b.sql（右外部結合）"}
SET
  search_path TO w11;

SELECT
  j.job_id,
  MAX(j.name) AS "name",
  COUNT(c.character_id)
FROM
  characters AS c
  RIGHT JOIN jobs AS j ON c.job_id = j.job_id -- ◀ JOIN から RIGHT JOIN に変更
GROUP BY
  j.job_id
ORDER BY
  j.job_id;
```

これを実行すると、以下のように期待どおりの結果を得ることができます。

```
 job_id |  name   | count 
--------+---------+-------
      1 | Fighter |     1
      2 | Monk    |     0
      3 | Ninja   |     0
      4 | Samurai |     0
      5 | Priest  |     2
      6 | Wizard  |     1
```

なお、**第07行目** の集計式を `COUNT(*)` とすると、意図しない集計結果になるので注意してください (実際に試してみてください)。

::: {.balloon .char-01 .face-02 .tone-yellow}

[第05回講義](lecture05.html#count関数) で学んだように、`COUNT(*)` は <span class="masked">行そのものの数</span> を数えるため、**キャラクタが存在しないジョブについても、外部結合によって残された行が 1 行としてカウント**されてしまいます。

一方、`COUNT(c.character_id)` は、`NULL` を除外してカウントするため、キャラクタが存在しないジョブについては `0` が得られます。
:::

### 左外部結合と右外部結合の書き換え

**左外部結合** ( `LEFT JOIN` ) と **右外部結合** ( `RIGHT JOIN` ) では、**結合条件を保ったまま左右のテーブルと `LEFT`・`RIGHT` を入れ替えると、同じ行の組み合わせが得られます**。`SELECT *` を指定すると列は結合の左側から並ぶため、列の順番をそろえたいときは `SELECT` 句で明示します。

例えば、先ほどの「**右外部結合**」の SQL (**select-outer_join_02-b.sql**) は、次のように「**左外部結合**」を用いた SQL に書き換えることができます。

```sql{.numberLines caption="select-outer_join_02-c.sql 抜粋" startFrom="8"}
FROM
  jobs AS j
  LEFT JOIN characters AS c ON c.job_id = j.job_id -- ◀ 注目
```

次の2つは、いずれも **jobs テーブルの全行を残す外部結合** であり、得られる行の組み合わせは同じになります。

- `FROM characters AS c RIGHT JOIN jobs AS j ON ...` 👈 右外部結合
- `FROM jobs AS j LEFT JOIN characters AS c ON ...` 👈 左外部結合

::: {.balloon .char-01 .face-05 .tone-blue}
外部結合では、`LEFT` と `RIGHT` のどちらを使うかということよりも、まずは「**どちらのテーブルの行を、結合相手がいなくても残したいのか**」を意識することが大切です。

そのうえで、テーブルの記述順序と結合の向き ( `LEFT` または `RIGHT` ) を決定します。
:::

#### 定着確認

- 次の左外部結合と同じ行の組み合わせが得られるように、`RIGHT JOIN` を用いて書き換えよ。
  - `FROM jobs AS j LEFT JOIN characters AS c ON c.job_id = j.job_id`
  - **答え**: <span class="masked">`FROM characters AS c RIGHT JOIN jobs AS j ON c.job_id = j.job_id`</span>
- 標準SQLにおいて、内部結合を指定する正式なキーワードは (　　　) である。なお、このキーワードは `JOIN` と省略して記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked">`INNER JOIN`</span>
- 標準SQLにおいて、右側のテーブルの全行を残す外部結合を指定する正式なキーワードは (　　　) である。なお、このキーワードは `RIGHT JOIN` と省略して記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked">`RIGHT OUTER JOIN`</span>
- 一般に、内部結合と `WHERE` 句を組み合わせることで、外部結合を用いた場合と等価な結果セットを得ることができる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない</span>

- 🏅 データベーススペシャリスト試験 令和 3 年度秋期 午前Ⅱ [問8](https://www.db-siken.com/kakomon/03_aki/am2_8.html)

- 🏅 応用情報技術者試験 令和 6 年度春期 午前 [問26](https://www.ap-siken.com/kakomon/06_haru/q26.html)

- 🏅 基本情報技術者試験 平成 31 年度春期 午後 [問3](https://www.fe-siken.com/kakomon/31_haru/pm03.html) の設問3

#### SQLドリル💻

この SQL ドリルでは `w11` スキーマのテーブル群を使用します。

- `ex-02_1.sql` 👉 **characters** と **jobs** から次のような結果を得る SQL 文を記述せよ。ただし、**右外部結合** `RIGHT JOIN` を使用すること。特定のジョブに就いていない場合は `---` を出力すること。
  - サブクエリを用いたバージョン ( `ex-01_3.sql` ) と SQL 文の構成を比較せよ (可読性や保守性など)。

  ```
  character_id |  name   |   job   
  --------------+---------+---------
              1 | Marvin  | Priest
              2 | Zach    | ---
              3 | Charlie | Wizard
              4 | Tom     | Fighter
              5 | Alice   | Priest
  ```

### 3つ以上のテーブルの外部結合

**内部結合** ( `INNER JOIN` ) の場合と同様に、**外部結合** ( `OUTER JOIN` ) でも **3つ以上のテーブルを結合すること** ができます。

::: {.balloon .char-01 .face-05 .tone-blue}
このセクションの学習内容は、教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第7章の「7-2 結合」の「3 つ以上のテーブルを使った結合」(pp.241-245)** に対応しています。

ウェブテキストと並行して教科書を読み、掲載されている SQL 文を実際に記述・実行することで、学習内容への理解をさらに深めることができます。
:::

たとえば、**characters**、**items**、**character_items** の 3 つのテーブルが次のような内容であるとします。ここで、<u>下線</u>は「**主キー**」であること、空欄は `NULL` であることを表しています。


**▼ characters テーブル** (再掲)

| <u>character_id</u> | name | job_id |
|:--:|:-------:|:--:|
| 1 | Marvin  | 5 |
| 2 | Zach    |  |
| 3 | Charlie | 6 |
| 4 | Tom     | 1 |
| 5 | Alice   | 5 |

**▼ items テーブル**

| <u>item_id</u> |  name   |
|:--:|:--:|
|1|Potion|
|2|High Potion|
|3|Mega Potion|
|4|Giga Potion|
|5|Mana Potion|

**▼ character_items テーブル** (中間テーブル)

| <u>character_id</u> |  <u>item_id</u>  | qty |
|:--:|:--:|:--:|
|1|1|3|
|1|2|2|
|1|3|1|
|2|3|1|
|4|1|2|
|4|5|3|

このとき、<u>アイテムを所持していないキャラクタも含めて</u>、次のような **キャラクタ別の所持アイテム一覧** を取得したいとします。


```
 character_id |  name   |    name     | qty
--------------+---------+-------------+-----
            1 | Marvin  | Potion      |   3
            1 | Marvin  | High Potion |   2
            1 | Marvin  | Mega Potion |   1
            2 | Zach    | Mega Potion |   1
            3 | Charlie |             |
            4 | Tom     | Potion      |   2
            4 | Tom     | Mana Potion |   3
            5 | Alice   |             |
```

このような結果セットは、次の SQL によって取得することができます。

```sql{.numberLines caption="select-outer_join_03.sql"}
SET
  search_path TO w11;

SELECT
  c.character_id,
  c.name,
  i.name,
  ci.qty
FROM
  characters AS c
  LEFT JOIN character_items AS ci ON c.character_id = ci.character_id
  LEFT JOIN items AS i ON ci.item_id = i.item_id
ORDER BY
  c.character_id,
  ci.item_id;
```

ここでも、`FROM` 句における「**結合の記述順序**」が重要となります。括弧によって結合順序を明示的に指定していない場合、複数の `JOIN` は左から順に結合するものとして解釈されます。

つまり、上記の SQL では、まず **characters** と **character_items** を外部結合し、さらに、その結合結果に対して **items** を外部結合したものと同じ結果が得られます。

::: {.balloon .char-01 .face-01 .tone-pink}
ここでの「**記述した順序で結合する**」という説明は、あくまで「論理的な結合処理の順序」についての話です。

データベース内部では、クエリの最適化によって、論理的に等価な結果が得られる範囲で処理順序や処理方法が変更されることがあります。そのため、必ずしも SQL に記述した順序で結合処理が実行されるとは限りません。
:::

具体的には、まず `characters AS c LEFT JOIN character_items AS ci ON c.character_id = ci.character_id` によって、**characters** テーブルの全行を残した次のような結合結果が得られると考えることができます。

```
 character_id |  name   | job_id | character_id | item_id | qty 
--------------+---------+--------+--------------+---------+-----
            1 | Marvin  |      5 |            1 |       1 |   3
            1 | Marvin  |      5 |            1 |       2 |   2
            1 | Marvin  |      5 |            1 |       3 |   1
            2 | Zach    |        |            2 |       3 |   1
            3 | Charlie |      6 |              |         |
            4 | Tom     |      1 |            4 |       1 |   2
            4 | Tom     |      1 |            4 |       5 |   3
            5 | Alice   |      5 |              |         |
```

つづいて、この結合結果を左側のテーブルとして `LEFT JOIN items AS i ON ci.item_id = i.item_id` が適用され、次のような結合結果が得られます。

```
 character_id |  name   | job_id | character_id | item_id | qty | item_id |    name
--------------+---------+--------+--------------+---------+-----+---------+-------------
            1 | Marvin  |      5 |            1 |       1 |   3 |       1 | Potion
            1 | Marvin  |      5 |            1 |       2 |   2 |       2 | High Potion
            1 | Marvin  |      5 |            1 |       3 |   1 |       3 | Mega Potion
            2 | Zach    |        |            2 |       3 |   1 |       3 | Mega Potion
            3 | Charlie |      6 |              |         |     |         |
            4 | Tom     |      1 |            4 |       1 |   2 |       1 | Potion
            4 | Tom     |      1 |            4 |       5 |   3 |       5 | Mana Potion
            5 | Alice   |      5 |              |         |     |         |
```

最後に、`SELECT` 句によって必要なカラムだけが射影され、さらに `ORDER BY` により整列されて、最終的に次のような結果セットが得られます。


```
 character_id |  name   |    name     | qty
--------------+---------+-------------+-----
            1 | Marvin  | Potion      |   3
            1 | Marvin  | High Potion |   2
            1 | Marvin  | Mega Potion |   1
            2 | Zach    | Mega Potion |   1
            3 | Charlie |             |
            4 | Tom     | Potion      |   2
            4 | Tom     | Mana Potion |   3
            5 | Alice   |             |
```

このように、外部結合を2つ以上用いる場合は「**どのテーブルを基準に、どの順序で結合するか**」を意識して `FROM` 句を記述することが重要となります。

:::{.note .type-caution}
**LEFT JOIN と RIGHT JOIN の併用は避ける**

3つ以上のテーブルを結合する場合、`FROM` 句において **LEFT JOIN と RIGHT JOIN を混在させることは、SQL の仕様上は可能** となっています。ただし、両者を混在させると、どのテーブルの行が残るのか、結合処理がどのように進むのかを読み解くことが難しくなります。

そのため、可読性や保守性の観点から、特に理由がない限り、基準となるテーブルを左側に記述し、そこから関連するテーブルを順に `LEFT JOIN` で結合していくことを推奨します。
:::

#### SQLドリル💻

この SQL ドリルでは `w11` スキーマのテーブル群を使用します。

- `ex-03_1.sql` 👉 次のような結果 (アイテムを基準とした所持キャラの一覧) を得る SQL 文を外部結合を用いて記述せよ。

```
 item_id |    name     | holder | qty
---------+-------------+--------+-----
       1 | Potion      | Marvin |   3
       1 | Potion      | Tom    |   2
       2 | High Potion | Marvin |   2
       3 | Mega Potion | Marvin |   1
       3 | Mega Potion | Zach   |   1
       4 | Giga Potion |        |
       5 | Mana Potion | Tom    |   3
```

- `ex-03_2.sql` 👉 次のような結果 (アイテムを基準とした所持キャラの一覧) を得る SQL 文を外部結合を用いて記述せよ。
  - `NULL` の処理に注意すること

```
 item_id |    name     | holder |   job   | qty 
---------+-------------+--------+---------+-----
       1 | Potion      | Marvin | Priest  |   3
       1 | Potion      | Tom    | Fighter |   2
       2 | High Potion | Marvin | Priest  |   2
       3 | Mega Potion | Marvin | Priest  |   1
       3 | Mega Potion | Zach   | ---     |   1
       4 | Giga Potion | ---    | ---     |   0
       5 | Mana Potion | Tom    | Fighter |   3
```

- `ex-03_3.sql` 👉 次のような結果 (キャラを基準とした所持アイテム総数の一覧) を得る SQL 文を外部結合を用いて記述せよ。
  - アイテム未所持のキャラについても出力に含めること
  - 文字列の結合については [第03回講義](lecture03.html#カラム値に文字列演算と算術演算を適用する) で学習済み

```
 character_id |    name (job)    | total_qty 
--------------+------------------+-----------
            1 | Marvin (Priest)  |         6
            2 | Zach             |         1
            3 | Charlie (Wizard) |         0
            4 | Tom (Fighter)    |         5
            5 | Alice (Priest)   |         0
```

- `ex-03_4.sql` 👉 次のような結果 (アイテムを基準とした所持キャラ人数) を得る SQL 文を外部結合を用いて記述せよ。所持数が 1 以上のキャラを数えること。

```
 item_id |    name     | holder_count 
---------+-------------+--------------
       1 | Potion      |            2
       2 | High Potion |            1
       3 | Mega Potion |            2
       4 | Giga Potion |            0
       5 | Mana Potion |            1
```

#### 定着確認

- SQL の仕様上、`FROM` 句において `LEFT JOIN` と `RIGHT JOIN` を混在させることはできない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 3つ以上のテーブルを左外部結合 (`LEFT OUTER JOIN`) のみで結合する場合でも、結合の記述順序を変更すると、結果セットの正味の内容が変化することがある。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>
  
### 内部結合と外部結合を混在させた場合の注意点

`FROM` 句のなかで **内部結合** と **外部結合** を混在させることも可能ですが、その挙動は初学者にとって直感に反する場合があるため注意が必要となります。

たとえば、さきほどの **select-outer_join_03.sql** (＝キャラを基準とした所持アイテムの一覧を出力するSQL) の `FROM` 句を、次のように書き換えたとします。

```sql{.numberLines caption="select-outer_join_03.sql・改" startFrom="9"}
FROM
  characters AS c
  LEFT JOIN character_items AS ci ON c.character_id = ci.character_id
  JOIN items AS i ON ci.item_id = i.item_id -- LEFT JOIN を JOIN に変更
```

ここで、**第12行目** の `JOIN items AS i ON ci.item_id = i.item_id` だけに着目すると「**character_items** と **items** を、**item_id** の一致を条件として内部結合する」という処理に読めて、一見すると問題がない (`LEFT JOIN` と同じ結果が得られる) ように思ってしまいます。

しかし、実際に実行してみると、次のような結果セットが得られます。

```
 character_id |  name  |    name     | qty 
--------------+--------+-------------+-----
            1 | Marvin | Potion      |   3
            1 | Marvin | High Potion |   2
            1 | Marvin | Mega Potion |   1
            2 | Zach   | Mega Potion |   1
            4 | Tom    | Potion      |   2
            4 | Tom    | Mana Potion |   3
```

::: {.balloon .char-01 .face-05 .tone-blue}
アイテムを所持していない Charlie と Alice の行が、結果セットから除外されていることに着目してください。
:::

これは、**第12行目** の内部結合が...

- **character_items** と **items** を、**item_id** の一致を条件として内部結合する

...という処理ではなく、論理的には...

- 「<u>**characters** と **character_items** を **外部結合** した結果</u>」と「**items**」を、**item_id** の一致を条件として内部結合する

...という処理になるためです。

まず、**characters** と **character_items** を **左外部結合** ( `LEFT JOIN` ) した結果は、以下のようになります。


```
 character_id |  name   | job_id | character_id | item_id | qty 
--------------+---------+--------+--------------+---------+-----
            1 | Marvin  |      5 |            1 |       1 |   3
            1 | Marvin  |      5 |            1 |       2 |   2
            1 | Marvin  |      5 |            1 |       3 |   1
            2 | Zach    |        |            2 |       3 |   1
            3 | Charlie |      6 |              |         |
            4 | Tom     |      1 |            4 |       1 |   2
            4 | Tom     |      1 |            4 |       5 |   3
            5 | Alice   |      5 |              |         |
```

ここから分かるように、Charlie と Alice の行では、左外部結合によって **item_id** の値が `NULL` で補われています。

この結合結果と **items** テーブルとの間で `ci.item_id = i.item_id` を結合条件とする内部結合が行われるため、**item_id** が `NULL` の行については、**items** テーブルのどの行と組み合わせても結合条件の評価結果が `UNKNOWN` となります。そのため、`Charlie` と `Alice` の行は最終的な結果セットから除外されます。

このように、内部結合と外部結合を混在させる場合には、**「どの段階の結合結果に対して内部結合が適用されるのか」**によって、結果セットの内容が変化することがあるため注意してください。

:::{.note .type-senior}
**補足**

**select-outer_join_03.sql** と同様の結果セットを、外部結合と内部結合の組み合わせで取得したい場合は、次のように **括弧を用いて結合順序を明示的に指定** します。

```sql{.numberLines caption="select-outer_join_04.sql（非推奨）" startFrom="9"}
FROM
  characters AS c
  LEFT JOIN (
    character_items AS ci
    JOIN items AS i ON ci.item_id = i.item_id
  ) ON c.character_id = ci.character_id
```

ただし、このような記述は構造が複雑で、可読性が悪くなりがちです。そのため、特別な理由がない限り `LEFT JOIN` のみで表現する方が可読性・保守性の両面で望ましいと言えます。
:::

#### 定着確認

- `FROM` 句において、内部結合と外部結合を混在させることは SQL の仕様上は問題ない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>

---

- **問題1** 次の SQL を実行したときに得られるものは、以下の **結果セット A** から **C** のうちどれか。
  - 答え: <span class="masked">結果セットB</span>

  ```sql{.numberLines caption="SQL-1.sql"}
  SET search_path TO w11;

  SELECT
    i.item_id, i.name AS "item", c.name AS "character", j.name AS "job", ci.qty
  FROM
    items AS i
    JOIN character_items AS ci ON i.item_id = ci.item_id -- ◀ 内部結合
    LEFT JOIN characters AS c ON ci.character_id = c.character_id
    LEFT JOIN jobs AS j ON c.job_id = j.job_id
  ORDER BY
    i.item_id, c.character_id;
  ```

  ```
  結果セットA

  item_id |    item     | character |   job   | qty 
  ---------+-------------+-----------+---------+-----
        1 | Potion      | Marvin    | Priest  |   3
        1 | Potion      | Tom       | Fighter |   2
        2 | High Potion | Marvin    | Priest  |   2
        3 | Mega Potion | Marvin    | Priest  |   1
        5 | Mana Potion | Tom       | Fighter |   3
  ```

  ```
  結果セットB

  item_id |    item     | character |   job   | qty 
  ---------+-------------+-----------+---------+-----
        1 | Potion      | Marvin    | Priest  |   3
        1 | Potion      | Tom       | Fighter |   2
        2 | High Potion | Marvin    | Priest  |   2
        3 | Mega Potion | Marvin    | Priest  |   1
        3 | Mega Potion | Zach      |         |   1
        5 | Mana Potion | Tom       | Fighter |   3
  ```

  ```
  結果セットC

  item_id |    item     | character |   job   | qty 
  ---------+-------------+-----------+---------+-----
        1 | Potion      | Marvin    | Priest  |   3
        1 | Potion      | Tom       | Fighter |   2
        2 | High Potion | Marvin    | Priest  |   2
        3 | Mega Potion | Marvin    | Priest  |   1
        3 | Mega Potion | Zach      |         |   1
        4 | Giga Potion |           |         |
        5 | Mana Potion | Tom       | Fighter |   3
  ```

---

- **問題2** 次の SQL を実行したときに得られるものは、**結果セット A** から **C** のうちどれか (結果セットの選択肢は **問題1** と同じ)。
  - 答え: <span class="masked">結果セットA</span>

  ```sql{.numberLines caption="SQL-2.sql"}
  SET search_path TO w11;

  SELECT
    i.item_id, i.name AS "item", c.name AS "character", j.name AS "job", ci.qty
  FROM
    items AS i
    LEFT JOIN character_items AS ci ON i.item_id = ci.item_id
    LEFT JOIN characters AS c ON ci.character_id = c.character_id
    JOIN jobs AS j ON c.job_id = j.job_id -- ◀ 内部結合
  ORDER BY
    i.item_id, c.character_id;
  ```

---

- **問題3** 次の SQL を実行したときに得られるものは、**結果セット A** から **C** のうちどれか (結果セットの選択肢は **問題1** と同じ)。
  - 答え: <span class="masked">結果セットB</span>

  ```sql{.numberLines caption="SQL-3.sql"}
  SET search_path TO w11;

  SELECT
    i.item_id, i.name AS "item", c.name AS "character", j.name AS "job", ci.qty
  FROM
    items AS i
    LEFT JOIN character_items AS ci ON i.item_id = ci.item_id
    JOIN characters AS c ON ci.character_id = c.character_id -- ◀ 内部結合
    LEFT JOIN jobs AS j ON c.job_id = j.job_id
  ORDER BY
    i.item_id, c.character_id;
  ```

- 🏅 基本情報技術者試験 平成 30 年度秋期 午後 [問3](https://www.fe-siken.com/kakomon/30_aki/pm03.html) の設問2

## 完全外部結合 (FULL OUTER JOIN)

<u>**結合条件を満たす行の組み合わせに加えて、左右それぞれのテーブルで結合相手が見つからなかった行も残す**</u> 外部結合を「**完全外部結合** (`FULL OUTER JOIN`)」と言います。結合相手が見つからなかった行は、相手側のカラムが `NULL` で補われます。完全外部結合は「全結合」と呼ばれることもあります。また、標準SQL では `FULL JOIN` という省略形を用いることもできます。

::: {.balloon .char-01 .face-05 .tone-blue}
テーブル同士に適切な **FK制約** (**外部キー制約**) が設定されている場合、それらのテーブルの結合は、**内部結合** もしくは **左外部結合** で <u>**要件を満たせることが多く**</u>、**完全外部結合** が必要となるケースは比較的限定されます。
:::

完全外部結合は、主に <span class="masked">独立した 2 つのデータセットを比較したい場合</span> や <span class="masked">データの「差分」や「過不足」を確認したい場合</span> に使用されます。

ここでは、ギルド「Yamato」と「D.D.D」に所属するキャラクタの一覧を「**比較**」する例を考えます (いま、キャラクタは複数のギルドに所属可能である前提とします)。

:::{.note .type-caution}
**注意** ここからは、前回講義で扱った `w10` スキーマのテーブル群を使用します。
:::

まず、ギルド「**Yamato**」に所属するキャラクタの一覧は、内部結合を用いて次のように取得できます。

```sql{.numberLines caption="ギルド「Yamato」の所属メンバの抽出"}
SET
  search_path TO w10;

SELECT
  c.character_id,
  c.name
FROM
  characters AS c
  JOIN guild_characters AS gc ON gc.character_id = c.character_id
  JOIN guilds AS g ON gc.guild_id = g.guild_id
WHERE
  g.name = 'Yamato'
ORDER BY
  c.character_id;
```

実行結果は、次のようになります。

```
 character_id |  name
--------------+--------
            1 | Marvin
            6 | Alice
            7 | Trudy
           12 | Dave
           15 | Trent
```

また、**第12行目** を `g.name = 'D.D.D'` に変更すれば、ギルド「**D.D.D**」に所属するキャラクタの一覧を次のように取得できます。

```
 character_id |  name
--------------+--------
            2 | Zach
            6 | Alice
           11 | Ellen
           13 | Mallet
           14 | Eve
           17 | Wendy
```

以上を踏まえて、これら 2 つの結果セット (各ギルドに所属するキャラクタの一覧) を **完全外部結合** ( `FULL OUTER JOIN` ) によって比較する例を示します。


```sql{.numberLines caption="select-full_outer_join.sql"}
SET
  search_path TO w10;

SELECT
  COALESCE(c1.character_id, c2.character_id) AS "c_id",
  c1.name AS "Yamato",
  c2.name AS "D.D.D"
FROM
  (
    SELECT
      c.character_id,
      c.name
    FROM
      characters AS c
      JOIN guild_characters AS gc ON gc.character_id = c.character_id
      JOIN guilds AS g ON gc.guild_id = g.guild_id
    WHERE
      g.name = 'Yamato'
  ) AS c1
  FULL OUTER JOIN ( -- ◀ 完全外部結合
    SELECT
      c.character_id,
      c.name
    FROM
      characters AS c
      JOIN guild_characters AS gc ON gc.character_id = c.character_id
      JOIN guilds AS g ON gc.guild_id = g.guild_id
    WHERE
      g.name = 'D.D.D'
  ) AS c2 ON c1.character_id = c2.character_id
ORDER BY
  COALESCE(c1.character_id, c2.character_id);
```

- **第10行目** から **第18行目** には、先ほど示した **「Yamato」の所属メンバを抽出する SQL** から `ORDER BY` 句を除いた `SELECT` 文が、サブクエリとして記述されています。**第21行目** から **第29行目** についても同様です。
- **第05行目** で `COALESCE(c1.character_id, c2.character_id)` を使用しているのは、左右どちらか一方にしか存在しないキャラクタについても、キャラクタID を `NULL` にせずに表示するためです。

実行結果は次のようになります。

```
 c_id | Yamato | D.D.D
------+--------+--------
    1 | Marvin |
    2 |        | Zach
    6 | Alice  | Alice
    7 | Trudy  |
   11 |        | Ellen
   12 | Dave   |
   13 |        | Mallet
   14 |        | Eve
   15 | Trent  |
   17 |        | Wendy
```

この結果セットでは、「**両方のギルドに所属しているキャラクタ**」と「**どちらか一方のギルドにしか所属していないキャラクタ**」を容易に識別することができます。このようなデータの比較処理は、<span class="masked">異なる年度のマスタデータの比較</span> や <span class="masked">設定変更前後の差分確認</span> などで利用されます。

以上のように、完全外部結合は、2 つのデータセットの比較・照合・検証といった用途で特に有用となります。

:::prompts
- SQL に関する質問です。完全外部結合の「つかいどころ」がいまいちわかりません。どんな場面で使用されるか具体例とともに解説してください。
:::

#### 定着確認

- 標準SQLにおいて、`OUTER JOIN` と記述すると、完全外部結合として解釈される。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 2つのテーブルを完全外部結合する場合、結合条件を変えずに左右のテーブルを入れ替えると、行の組み合わせが変化する。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 3つ以上のテーブルを完全外部結合する場合、結合順序を変更すると、結果セットの正味の内容が変化することがある。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。一般に `(A FULL JOIN B) FULL JOIN C` と `A FULL JOIN (B FULL JOIN C)` は等価とは限らない。</span>
- 標準SQLにおいて、完全外部結合を指定する正式なキーワードは `FULL OUTER JOIN` である。なお、このキーワードは (　　　) と省略して記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked">`FULL JOIN`</span>

- 🏅 データベーススペシャリスト試験 令和 5 年度秋期 午前Ⅱ [問10](https://www.db-siken.com/kakomon/05_aki/am2_10.html)


#### SQLドリル💻

この SQL ドリルでは `w10` スキーマのテーブル群を使用します。

- `ex-04_1.sql` 👉 Marvin (`character_id = 1`)、Jack (`character_id = 19`)、Alice (`character_id = 6`) の所持アイテムを比較する。3 人のうち少なくとも 1 人の所持品に含まれるアイテムを、次のようにアイテムごとに 1 行で出力する SQL 文を、完全外部結合を用いて記述せよ。

```
 i_id |    item_name     | Marvin | Jack | Alice |    description     
------+------------------+--------+------+-------+--------------------
    1 | Potion           |      2 |      |       | 単体HPを小回復
    3 | Mega Potion      |        |    1 |       | 単体HPを大回復
    5 | Mana Potion      |        |      |     2 | 単体MPを小回復
    6 | High Mana Potion |        |    1 |       | 単体MPを大回復
    7 | Antidote         |      1 |      |       | 毒状態を回復
    9 | Angel Feather    |        |    1 |     1 | 戦闘不能を回復
   10 | Chimera Wing     |      1 |    2 |     1 | 指定の街に瞬間移動
```

## 直積 (CROSS JOIN)

ここからは `w11` スキーマを使用します。

**直積** ( `CROSS JOIN` ) は、結合条件を指定せずに <u>**2 つのテーブルの行の全組み合わせ**</u> を生成する結合方法です。左側のテーブルの各行に対して、右側のテーブルのすべての行が組み合わされるため、結果セットの行数は「**左側のテーブルの行数** $\times$ **右側のテーブルの行数**」となります。

- 直積は「**クロス結合**」や「**デカルト積**」とも呼ばれます。
  - デカルト積: Cartesian Product

::: {.balloon .char-01 .face-05 .tone-blue}
このセクションの学習内容は、教科書『SQL 第2版 ゼロからはじめるデータベース操作』の **第7章の「7-2 結合」の「クロス結合」(pp.245-248)** に対応しています。

ウェブテキストと並行して教科書を読み、掲載されている SQL 文を実際に記述・実行することで、学習内容への理解をさらに深めることができます。
:::

例えば、次の SQL では、**characters** テーブルの各キャラクタと **jobs** テーブルの各ジョブの全組み合わせを取得しています。

```sql{.numberLines caption="select-cross_join.sql"}
SET
  search_path TO w11;

SELECT
  c.character_id,
  c.name,
  j.job_id,
  j.name AS "job"
FROM
  characters AS c
  CROSS JOIN jobs AS j
ORDER BY
  c.character_id,
  j.job_id;
```

**characters** テーブルには 5 行、**jobs** テーブルには 6 行のデータが存在するため、この SQL を実行すると $5 \times 6 = 30$ 行の結果セットが得られます。


```
 character_id |  name   | job_id |   job   
--------------+---------+--------+---------
            1 | Marvin  |      1 | Fighter
            1 | Marvin  |      2 | Monk
            1 | Marvin  |      3 | Ninja
            1 | Marvin  |      4 | Samurai
            1 | Marvin  |      5 | Priest
            1 | Marvin  |      6 | Wizard
            2 | Zach    |      1 | Fighter
            2 | Zach    |      2 | Monk
            2 | Zach    |      3 | Ninja
            2 | Zach    |      4 | Samurai
            2 | Zach    |      5 | Priest
            2 | Zach    |      6 | Wizard
            3 | Charlie |      1 | Fighter
            3 | Charlie |      2 | Monk
 ～以下略～
```

直積は、主に <span class="masked">テストデータの生成</span> や <span class="masked">全パターンの列挙</span> など、データの全組み合わせが必要となる場面で使用されます。例えば、次のような用途が考えられます。

- 商品の「サイズ」と「カラー」の全組み合わせを生成する。
- 「日付」と「店舗」の全組み合わせを生成し、売上がない日も含めた集計表を作成する。
- 複数の設定項目について、設定値の全組み合わせを生成し、テストに利用する。

::: {.note .type-tips}
**直積と内部結合の関係**

直積 (`CROSS JOIN`) は、結合条件を常に `TRUE` とした内部結合 (`INNER JOIN`) と等価になります。つまり、次の2つの記述からは同じ結合結果が得られます。

- `FROM characters AS c CROSS JOIN jobs AS j`
- `FROM characters AS c INNER JOIN jobs AS j ON TRUE`

内部結合では、結合条件の評価結果が `TRUE` となる行の組み合わせだけが結果セットに含まれるのでした。ここで、結合条件を常に `TRUE` とすれば、すべての行の組み合わせが結果セットに含まれることになります。
:::

::: {.note .type-caution}
**直積による結果セットの肥大化**

直積では、結合するテーブルの行数が増えると、結果セットの行数も急激に増加します。例えば、1,000 行のテーブル同士を直積すると 100 万行、10,000 行のテーブル同士を直積すると 1 億行の結果セットが生成されることになります。

意図せず直積が発生すると、処理時間の増大やメモリ消費量の増加など、パフォーマンス低下の原因となるため注意してください。
:::

::: {.balloon .char-01 .face-05 .tone-blue}

SQL では、`FROM` 句に複数のテーブルをカンマ区切りで列挙することでも直積を生成できます。例えば、次の2つは等価になります。

- `FROM characters AS c CROSS JOIN jobs AS j`
- `FROM characters AS c, jobs AS j`

ただし、結合の意図を明確にするため、本講義では `CROSS JOIN` を用いて明示的に直積を記述することを推奨します。
:::

#### 定着確認

- SQL において、直積は「全結合」とも呼ばれる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 2つのテーブルをクロス結合する場合、左右のテーブルを入れ替えると、行の組み合わせが変化する。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- クロス結合は (　　　) とも呼ばれる。括弧にあてはまる語を漢字2文字で答えよ。
  - **答え**: <span class="masked">直積</span>
- 15 行のテーブルと 20 行のテーブルをクロス結合した場合、得られる結果セットは何行になるか答えよ。
  - **答え**: <span class="masked">300 行</span>
- 10 行のテーブルと 0 行のテーブル (空のテーブル) をクロス結合した場合、得られる結果セットは何行になるか答えよ。
  - **答え**: <span class="masked">0 行</span>
- クロス結合では、`ON` による結合条件の指定が必要となる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 次のクロス結合と同じ行の組み合わせが得られるように、`INNER JOIN` を用いて書き換えよ。
  - `FROM characters AS c CROSS JOIN jobs AS j`
  - **答え**: <span class="masked">`FROM characters AS c INNER JOIN jobs AS j ON TRUE`</span>
- それぞれ 10,000 行のデータを持つ2つのテーブルをクロス結合した場合、得られる結果セットは何行になるか答えよ。
  - **答え**: <span class="masked">1 億行 (100,000,000 行)</span>
- 3つのテーブル (それぞれ 5 行、4 行、3 行) をクロス結合した場合、得られる結果セットは何行になるか答えよ。
  - **答え**: <span class="masked">60 行</span>

- 🏅 基本情報技術者試験 平成 28 年度秋期 午前 [問28](https://www.fe-siken.com/kakomon/28_aki/q28.html)

- 🏅 応用情報技術者試験 平成 28 年度秋期 午前 [問29](https://www.ap-siken.com/kakomon/28_aki/q29.html)

#### 定着確認

次に示すテーブル群 (**table1**、**table2**、**table3**) に対する SQL 操作に関する各問いに答えよ。表の空欄は `NULL` を表す。

**▼ table1**

| <u>id</u> | tbl2_id | tbl3_id |
|:--:|:--:|:--:|
| 1  | 2  | 3  |
| 2  | 4  |    |
| 3  | 3  | 5  |
| 4  |    | 2  |
| 5  |    |    |
| 6  | 4  | 3  |

**▼ table2**

| <u>id</u> | attr_a |
|:--:|:----:|
| 1  | hoge |
| 2  | fuga |
| 3  | piyo |
| 4  | hogera |

**▼ table3**

| <u>id</u> | attr_b |
|:--:|:----:|
| 1  | foo |
| 2  | bar |
| 3  | baz |
| 4  | qux |
| 5  | quux |

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">4行</span>

  ```sql{.numberLines caption="問題1"}
  SELECT
    *
  FROM
    table2 AS "t2"
    JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">6行</span>

  ```sql{.numberLines caption="問題2"}
  SELECT
    *
  FROM
    table2 AS "t2"
    RIGHT JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">5行</span>

  ```sql{.numberLines caption="問題3"}
  SELECT
    *
  FROM
    table2 AS "t2"
    LEFT JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">8行</span>

  ```sql{.numberLines caption="問題4"}
  SELECT
    *
  FROM
    table3 AS "t3"
    FULL JOIN table1 AS "t1" ON t3.id = t1.tbl3_id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">20行</span>

  ```sql{.numberLines caption="問題5"}
  SELECT
    *
  FROM
    table2 AS "t2"
    CROSS JOIN table3 AS "t3";
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">6行</span>

  ```sql{.numberLines caption="問題6"}
  SELECT
    *
  FROM
    table1 AS "t1"
    LEFT JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
    LEFT JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">4行</span>

  ```sql{.numberLines caption="問題7"}
  SELECT
    *
  FROM
    table1 AS "t1"
    JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
    LEFT JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
  ```

- 次の SQL によって得られる結果セットのレコード数 (行数) を答えよ。**答え**: <span class="masked">4行</span>

  ```sql{.numberLines caption="問題8"}
  SELECT
    *
  FROM
    table1 AS "t1"
    LEFT JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
    JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
  ```

## 非正規化 (正規化崩し)

前回と今回の講義では、内部結合 ( `INNER JOIN` )、外部結合 ( `LEFT OUTER JOIN`、`RIGHT OUTER JOIN`、`FULL OUTER JOIN` )、直積 ( `CROSS JOIN` ) について学びました。これらの結合を用いて実際に SQL を記述することで、それぞれの挙動や特徴を体感できたと思います。

SQL を記述するなかで気づいたと思いますが、**複数のテーブルの結合は、SQL の記述を複雑にする要因のひとつ** となります。また、結合処理はデータベース内部での <span class="masked">処理負荷を増大させる要因となり、実行パフォーマンス</span> にも影響を与えることがあります。

本講義の定着確認では 4 つのテーブルを結合する例を扱いましたが、実務では十数個のテーブルを結合するようなケースもあります。このような場合、SQL の記述や保守が難しくなるだけでなく、実行パフォーマンスの面でも無視できない影響が生じることがあります。

テーブルを「正規化」することで、データの冗長性を抑え、整合性を維持しやすくなる一方で、分割されたテーブルから必要な情報を取得するために結合処理が必要となる場面が増えます。

このようなトレードオフがあるため、実務においては、処理性能や運用上の要件を考慮して、**あえて正規化を崩す** という設計上の判断がなされることもあります。このような設計手法は「**非正規化**」や「**正規化崩し**」と呼ばれます。

非正規化 (正規化崩し) については、📖 参考書「達人に学ぶDB設計 徹底指南書 (第2版)」の **第5章 論理設計とパフォーマンス ～正規化の欠点と非正規化～** において詳しく解説されています。

## 授業時間外学習の指示

🚨**本科目は「学修単位科目」であり、1回の講義あたり「4時間相当」の授業時間外学習が求められる科目です**🏃

- 次回の講義で「**小テスト❾**」を実施します。
  - 主に **SQLドリル**、**定着確認**、**演習** から出題します。
- 参考: [教科書通りの正規化が現場で嫌われる理由](https://www.youtube.com/watch?v=UPS-VYkxQE0)@YouTube動画(9:16)

---

- この講義資料を再読・熟読し、「不明な用語」や「理解が不十分な用語」があればインターネットやChatGPTなどの生成AIを利用して解決してください。また、興味関心を持ったトピックについて、ウェブ、生成AI、YouTube動画などを利用して知識を広げ、理解を深めてください。
  - 特に **(プロンプト例)** を示しているものについては、実際に生成AIにプロンプトを投げ、さらに対話を重ねることで、知識の幅を広げるだけでなく、理解をより深く確かなものにしてください。
- 講義資料内の「**演習**」や「**SQLドリル**」に再度取り組んでください。特に、**SQLドリル**💻 は、授業時間中に1回取り組むだけでは定着しないので注意してください。
