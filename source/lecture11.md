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

[第09回](lecture09.html#外部キー制約-fk制約) では、外部キー制約を設定して、characters の `job_id` から jobs の行を参照する方法を学びました。また、[ON DELETE SET NULL の例](lecture09.html#on-delete-set-null-指定) では、`job_id` に `NULL` を許す場合を扱いました。

[第10回](lecture10.html#内部結合) では、両方の `job_id` が等しい行を内部結合して、キャラクタ名の横にジョブ名を表示しました。第10回のテーブルでは `job_id` が必須でしたが、今回は **ジョブ未設定のキャラクタも登録できるテーブル** で、同じ内部結合を試します。

では、ジョブ未設定のキャラクタも含めて名簿を表示したい場合や、所属者が 0 人のジョブも集計に載せたい場合は、どう記述すればよいでしょうか。今回は、**どの表の行を残したいか** を手掛かりに、外部結合を考えていきます。

今回の講義を終えると、次のことができるようになります。

- 対応相手がいなくても残す必要がある行を要件から判断し、左・右・完全外部結合を選んでクエリを記述できる。
- 複数のテーブルを結合する SQL を読み、条件と結合の組み合わせをもとに、どの行が残り、どのカラムが `NULL` になるかを説明できる。
- 外部結合と集約関数を組み合わせて、対応する明細が 0 件の場合も含めた集計ができる。
- 2つの表から全組み合わせが必要なときに直積を使用し、元の表の行数から結果の行数を求められる。

### ハンズオン学習の準備

1. [SQL演習環境の動作確認](lecture04.html#sql演習環境の動作確認-前回復習) と [教材の更新の取得](lecture04.html#教材の更新の取得) の手順に従って、演習環境を準備してください。以降の `npm run sql` は、演習用リポジトリ **DB-2026-PostgreSQL** のルートで実行します。
2. 演習環境の <i class="fa-brands fa-github"></i> [from-teacher/11/init-n_db.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/11/init-n_db.sql) を実行してください。データベース **playground** の **w11** スキーマに、characters、jobs、items、character_items の4つのテーブルが作成され、初期データが入ります。このファイルを再実行すると、w11 のこの4つのテーブルが初期状態に戻ります。

    ```bash
    npm run sql from-teacher/11/init-n_db.sql
    ```

3. **init-n_db.sql** を読み、characters の `job_id` に `NULL` を入れられることと、character_items の2つの外部キーが何を参照しているかを確認してください。初期データにはキャラクタ5人とジョブ6種類があり、Zach の `job_id` は `NULL` です。

<!-- 図更新待ち: figs/11/LER-01.png の n_ 付きテーブル名を w11 の characters、jobs、items、character_items に合わせる。characters.job_id の任意性と、character_items の複合主キー (character_id, item_id) および2本の外部キーを示す。 -->
![w11 スキーマのテーブル間の関係](figs/11/LER-01.png)

::: {.balloon .char-01 .face-05 .tone-blue}
配布サンプルは **from-teacher/11** にあります。書き換えを試す場合やドリルに取り組む場合は **sql/11** フォルダを作成し、そこに自分の SQL ファイルを保存してください。

実行する SQL ファイルごとに接続が開き直されるので、w11 を参照するファイルの先頭には `SET search_path TO w11;` を記述してください。
:::

#### 第10回データの準備

発展ドリルと完全外部結合の例に進むときだけ、第10回の **w10** スキーマの初期データが必要です。第10回の初期データがあれば、そのまま使用できます。未準備の場合や、w10 を初期状態に戻して出力例を再現したい場合は、次の2つを順に実行してください。再実行すると w10 の演習テーブルとデータが初期状態に戻ります。

```bash
npm run sql from-teacher/10/create-tables.sql
npm run sql from-teacher/10/insert-records.sql
```

w10 を参照する SQL ファイルの先頭には `SET search_path TO w10;` を記述します。

## 前回の復習 (内部結合)

**from-teacher/11/select-inner_join_01.sql** を実行してください。第10回と同じように characters と jobs を `job_id` で結合します。今回はジョブ未設定の Zach の行が出力にあるかを確認してください。

```bash
npm run sql from-teacher/11/select-inner_join_01.sql
```

```sql{.numberLines caption="select-inner_join_01.sql (内部結合)"}
SET search_path TO w11;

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

ここでの `JOIN` は、`INNER JOIN` の省略形です。

確認に使用する w11 の初期データです。表の見出しの<u>下線</u>は主キー、データと出力例の空欄は `NULL` を表しています。

**▼ jobs テーブル**

| <u>job_id</u> | name |
|:------:|:-------:|
|   1    | Fighter |
|   2    | Monk    |
|   3    | Ninja   |
|   4    | Samurai |
|   5    | Priest  |
|   6    | Wizard  |

**▼ characters テーブル**

| <u>character_id</u> | name | job_id |
|:--:|:-------:|:--:|
| 1 | Marvin  | 5 |
| 2 | Zach    |  |
| 3 | Charlie | 6 |
| 4 | Tom     | 1 |
| 5 | Alice   | 5 |

このとき、**select-inner_join_01.sql** の実行結果は次のようになります。

```
 character_id |  name   |   job
--------------+---------+---------
            1 | Marvin  | Priest
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```

初期データには5人いますが、出力は4行です。Zach の `c.job_id` は `NULL` なので、jobs のどの行と比較しても `c.job_id = j.job_id` は [3値論理](lecture04.html#sqlの3値論理) の <span class="masked">UNKNOWN</span> になります。内部結合に含まれるのは、`ON` の条件が `TRUE` になった行の組み合わせです。そのため、Zach の行が出力に現れません。

::: {.note .type-tips}
**ON に `OR c.job_id IS NULL` を加えた場合**

Zach も含めたいと考えて `ON c.job_id = j.job_id OR c.job_id IS NULL` と書くと、Zach の場合は右側の条件が `TRUE` になるため、jobs の6行すべてと組み合わされます。以下は、確認しやすいように最後の整列条件を `ORDER BY c.character_id, j.job_id` とした出力です。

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

:::

次に、各ジョブに何人のキャラクタがいるかを調べます。**select-inner_join_02.sql** を実行し、どのジョブが集計結果に出てくるかを確認してください。

```sql{.numberLines caption="select-inner_join_02.sql ジョブ別のキャラクタ人数の集計"}
SET search_path TO w11;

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

この結果セットには Monk や Ninja、Samurai といった <span class="masked">キャラクタが 0 人のジョブ</span> の情報が欠落しています。内部結合では、characters 側に対応する行が存在しないジョブは、集計対象にすら含まれません。

この例で「**0 人であること**」も出力するには、集計する前の結合結果に Monk、Ninja、Samurai を残しておく必要があります。そこで、対応するキャラクタがいないジョブも残せる **外部結合** を使用します。

#### 演習

**select-inner_join_01.sql** を **sql/11** にコピーして、`FROM` 句の左右を入れ替えてください。`SELECT` するカラムと `ON` の条件はそのままにして、元の4行と見比べてください。

- 変更前は `FROM characters AS c JOIN jobs AS j ON c.job_id = j.job_id`
- 変更後は `FROM jobs AS j JOIN characters AS c ON c.job_id = j.job_id`

#### SQLドリル💻 (前回の復習)

ここでは **w11** のテーブルを使用します。例えば1問目は **sql/11/ex-01_1.sql** に記述して、`npm run sql sql/11/ex-01_1.sql` で実行してください。解答を確認するときは、**from-teacher/11/drill** の同じ番号のファイルを参照できます。末尾の **-a** と **-b** は同じ問題の別解です。

第10回の [SELECT句のサブクエリ](lecture10.html#select句におけるサブクエリの利用) を振り返りながら、外側のクエリでどの表を基準にするかを考えてください。SELECT 句で値として使用するサブクエリは、対応する行を1行も返さなければ `NULL` になります。

- `ex-01_1.sql` 👉 SELECT 句のサブクエリを使用して、w11 の全キャラクタの名前とジョブ名を表示する SQL を記述せよ。ジョブ未設定のキャラクタの job 欄は `NULL` とすること。

    ```
     character_id |  name   |   job
    --------------+---------+---------
                1 | Marvin  | Priest
                2 | Zach    |
                3 | Charlie | Wizard
                4 | Tom     | Fighter
                5 | Alice   | Priest
    ```

- `ex-01_2.sql` 👉 SELECT 句のサブクエリを使用して、w11 の全ジョブについて、所属するキャラクタの人数を表示する SQL を記述せよ。所属者がいないジョブも人数を 0 として表示すること。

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

- `ex-01_3.sql` 👉 SELECT 句のサブクエリを使用して、w11 の全キャラクタの名前とジョブ名を表示する SQL を記述せよ。ジョブ未設定の場合は job 欄に `---` を表示すること。
  - **ヒント** <span class="masked"><code>COALESCE</code> を使用します。</span>

    ```
     character_id |  name   |   job
    --------------+---------+---------
                1 | Marvin  | Priest
                2 | Zach    | ---
                3 | Charlie | Wizard
                4 | Tom     | Fighter
                5 | Alice   | Priest
    ```

#### SQLドリル💻 (発展)

ここでは、第10回で使用した **w10** スキーマのテーブルを参照します。初期データの準備は [第10回データの準備](#第10回データの準備) を参照してください。SQL ファイルの先頭は `SET search_path TO w10;` とします。

- `ex-01_4.sql` 👉 各ジョブでレベルが最大のキャラクタを得る SQL を記述せよ。各ジョブで最高レベルのキャラクタが複数いるときは、全員を出力すること。`deleted_at` に値が入っているキャラクタも対象とし、ジョブID、キャラクタIDの順で整列すること。
  - **ヒント** <span class="masked">内部結合に加えて `WHERE` 句で相関サブクエリを使用する</span>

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
- `ex-01_5.sql` 👉 異なる2品を組み合わせたセットのうち、割引後価格が 3,500 ゴールド以上となるものを出力する SQL を記述せよ。割引後価格は2品の合計の7割を整数に四捨五入した値とし、その値で 3,500 以上かを判定すること。同じ2品の組み合わせは1回だけ出力し、item_id が小さい方を item_1 とすること。結果は item_1、item_2 の item_id の順で整列すること。
  - **ヒント** <span class="masked">items テーブル同士を内部結合する</span>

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
    ```

## 外部結合

ここからは **w11** スキーマを使用します。

**外部結合** では、条件を満たす行の組み合わせに加えて、相手が見つからなかった左側または右側の行も、結合の種類に応じて残せます。

- **左外部結合** (`LEFT OUTER JOIN`、省略形は `LEFT JOIN`) は、`JOIN` の左に書いたテーブルの全行を残します。対応する右側の行がなければ、右側のカラムを `NULL` で補います。
- **右外部結合** (`RIGHT OUTER JOIN`、省略形は `RIGHT JOIN`) は、右に書いたテーブルの全行を残し、対応する行がなければ左側を `NULL` で補います。

### 外部結合の使用例

**select-outer_join_01.sql** を実行してください。先ほどの内部結合から変えたのは、`JOIN` を `LEFT JOIN` にした箇所です。結果に Zach の行があるか、その行の job 欄には何が入っているかを確認してください。

```sql{.numberLines caption="select-outer_join_01.sql (ジョブ未設定のキャラクタも表示)"}
SET search_path TO w11;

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

```
 character_id |  name   |   job
--------------+---------+---------
            1 | Marvin  | Priest
            2 | Zach    |
            3 | Charlie | Wizard
            4 | Tom     | Fighter
            5 | Alice   | Priest
```

Zach に対応する行は jobs にありません。`LEFT JOIN` では characters の Zach の行を残し、jobs 側から取得する値を `NULL` で補います。このため、出力例では Zach の job 欄が空欄になっています。

#### 演習

**select-outer_join_01.sql** を **sql/11** にコピーし、次の2通りをそれぞれ実行してください。

1. `ON` の条件を `c.job_id = j.job_id AND j.name = 'Priest'` に変更する。行末の `--` より前に条件を記述すること。
2. `ON` の条件を元に戻し、`ORDER BY` の直前に `WHERE j.name = 'Priest'` を追加する。

それぞれ何行残るか、Charlie の行自体が残るか、残る場合は job 欄がどうなるかを比べてください。

::: {.note .type-tips}
`ON` は、2つの表のどの行を組み合わせるかを決めます。`WHERE` は、外部結合で行を補ったあとに、結果からどの行を取り出すかを決めます。キャラクタ全員を残して Priest にだけジョブ名を表示する場合、条件をどこに置けばよいかを、実行結果で確認してください。
:::

### 左外部結合 (LEFT JOIN) と右外部結合 (RIGHT JOIN) の挙動の違い

つづいて、**ジョブ別のキャラクタ人数** を、所属者が 0 人のジョブも含めて集計します。先ほど Zach を残したときは characters を基準にしました。今回は、すべてのジョブを表示したいので、結果に残す基準が jobs に変わります。まず、目標となる出力を確認してください。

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

手始めに、characters を左に置いたまま `LEFT JOIN` に変えた **select-outer_join_02-a.sql** を実行してください。結果の末尾に追加された行と、依然として出てこないジョブに注目してください。

```sql{.numberLines caption="select-outer_join_02-a.sql (左外部結合)"}
SET search_path TO w11;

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

実行結果は次のとおりです。

```
 job_id |  name   | count
--------+---------+-------
      1 | Fighter |     1
      5 | Priest  |     2
      6 | Wizard  |     1
        |         |     1
```

末尾の `job_id` が空欄で人数が 1 の行は、Zach の分です。左に置いた characters の全員が集計に入っています。一方、Monk、Ninja、Samurai は、この結合では集計の対象に入りません。

今回は jobs の全行を残したいので、同じ並びで jobs がある右側を残す `RIGHT JOIN` を選びます。**select-outer_join_02-b.sql** を実行し、Monk、Ninja、Samurai の行を確認してください。

```sql{.numberLines caption="select-outer_join_02-b.sql (右外部結合)"}
SET search_path TO w11;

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

これを実行すると、以下のように期待どおりの結果が得られます。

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

::: {.balloon .char-01 .face-04 .tone-blue}
Monk に所属するキャラクタは 0 人ですが、結合結果には Monk の行が 1 行あります。この行の `c.character_id` は `NULL` です。`COUNT(c.character_id)` はキャラクタIDが `NULL` の行を数えないので、Monk の人数を 0 と表示できます。
:::

#### 演習

**select-outer_join_02-b.sql** を **sql/11** にコピーして、集計式を `COUNT(c.character_id)` から `COUNT(*)` に変えて再実行してください。Monk の人数表示がどう変わるかを確認し、[第05回で学んだ COUNT 関数](lecture05.html#count関数) の挙動から理由を説明できるようにしておいてください。

### 左外部結合と右外部結合の書き換え

**左外部結合** (`LEFT JOIN`) と **右外部結合** (`RIGHT JOIN`) は、**相互に書き換えが可能**となっています。例えば、先ほどの右外部結合の SQL (**select-outer_join_02-b.sql**) は、次のような **左外部結合** の SQL に書き換えが可能です。**select-outer_join_02-c.sql** を実行し、ジョブID 2〜4 の人数も含めて **select-outer_join_02-b.sql** と一致することを確認してください。

```sql{.numberLines caption="select-outer_join_02-c.sql 抜粋" startFrom="7"}
FROM
  jobs AS j
  LEFT JOIN characters AS c ON c.job_id = j.job_id
```

この2つの書き方は、同じカラムを `SELECT` し、同じ条件で並べれば、同じ結果になります。

- `FROM characters AS c RIGHT JOIN jobs AS j ON ...` 👈 右外部結合
- `FROM jobs AS j LEFT JOIN characters AS c ON ...` 👈 左外部結合

このように、外部結合では「**どのテーブルを基準として行を残したいか**」を意識して結合の向き (`LEFT` or `RIGHT`) を指定することが大切になってきます。

#### 定着確認

- jobs の全行が残るよう、次の `FROM` 句を `RIGHT JOIN` で書き換えよ。結合条件は同じものを使用すること。
  - `FROM jobs AS j LEFT JOIN characters AS c ON c.job_id = j.job_id`
  - **答え**: <span class="masked"><code>FROM characters AS c RIGHT JOIN jobs AS j ON c.job_id = j.job_id</code></span>
- 標準SQLにおいて、内部結合を表す正式なキーワードは (　　　) である。なお、このキーワードは `JOIN` という省略形で記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked"><code>INNER JOIN</code></span>
- 標準SQLにおいて、右側のテーブルを基準に結合を行う外部結合を指定する正式なキーワードは (　　　) である。なお、このキーワードは `RIGHT JOIN` という省略形で記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked"><code>RIGHT OUTER JOIN</code></span>
- w11 で characters と jobs を `c.job_id = j.job_id` で内部結合したあと、`WHERE c.job_id IS NULL` を指定すると、ジョブ未設定の Zach は得られるか。理由も答えよ。
  - **答え** <span class="masked">得られません。Zach の行は内部結合の時点で除外されるので、WHERE で調べる行には含まれていません。</span>

#### SQLドリル💻

- `ex-02_1.sql` 👉 w11 の全キャラクタの名前とジョブ名を、右外部結合 `RIGHT JOIN` を使用して表示する SQL を記述せよ。ジョブ未設定の場合は job 欄に `---` を表示すること。
  - サブクエリを使用した **ex-01_3.sql** と比べ、ジョブ未設定のキャラクタが残る理由をそれぞれ説明せよ。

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

第10回の [3つ以上のテーブルの内部結合](lecture10.html#つ以上のテーブルの内部結合) と同じように、キャラクタとアイテムを中間テーブルでつなぎます。ここでは、**所持品がないキャラクタも含めて一覧にする** ため、外部結合を使用します。

初期データは次のとおりです。character_items の `character_id` と `item_id` は、2列を組み合わせて1つの主キーになります。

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

まず、**select-outer_join_03.sql** を実行し、所持品がある Marvin と、持っていない Charlie が、それぞれ何行で表示されるかを比べてください。出力の2列目の name はキャラクタ名、3列目の name はアイテム名です。

```
 character_id |  name   |    name     | qty
--------------+---------+-------------+-----
            1 | Marvin  | Potion      |   3
            1 | Marvin  | High Potion |   2
            1 | Marvin  | Mega Potion |   1
            2 | Zach    | Mega Potion |   1
            3 | Charlie |             |
            4 | Tom     | Mana Potion |   3
            4 | Tom     | Potion      |   2
            5 | Alice   |             |
```

この出力を得る SQL を確認します。

```sql{.numberLines caption="select-outer_join_03.sql"}
SET search_path TO w11;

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

括弧で結合の組み合わせを指定していないので、この `FROM` 句は左から順に読みます。まず **characters と character_items の結合結果** を求め、その結果を左側として items と結合します。

::: {.note .type-senior}
ここでの順序は、SQL を読んで結果を考えるときの順序です。PostgreSQL がどの順序でデータにアクセスするかは、クエリの実行計画によって決まります。
:::

最初の結合で、Marvin には3行の明細が対応します。Charlie と Alice には明細がないため、2人の行は1行ずつ残り、表の右側3列 (character_items から得る列) は `NULL` になります。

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

2番目の `LEFT JOIN` で、明細の `item_id` に対応するアイテム名が加わります。Charlie と Alice の明細の `item_id` は `NULL` ですが、この結合でも左側の行を残すので、2人の行はそのまま残ります。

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

最後に、`SELECT` で必要な4列を取り出し、`ORDER BY` でキャラクタID、アイテムIDの順に並べると、最初に実行した出力になります。

::: {.note .type-caution}
**複数の外部結合を読みやすくするには**

3つ以上のテーブルを結合する場合、FROM 句において **LEFT JOIN と RIGHT JOIN を混在させることは、SQL の仕様上は可能** となっています。

この講義の例では、基準となるテーブルを最初に置き、そこに情報を足していく形で `LEFT JOIN` を記述します。所持品一覧で誰の行を残すか、`FROM` の先頭から追えるようになります。

:::

#### SQLドリル💻

**w11** スキーマのテーブルを使用して、次の各問いに答えよ。所持者を1人ずつ表示する問題では、アイテムIDの昇順に並べ、同じアイテム内はキャラクタIDの昇順とすること。

- `ex-03_1.sql` 👉 すべてのアイテムについて、所持しているキャラクタと数量を表示する SQL を外部結合で記述せよ。所持者がいないアイテムも1行表示し、holder と qty は `NULL` とすること。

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

- `ex-03_2.sql` 👉 すべてのアイテムについて、所持しているキャラクタとそのジョブ、数量を表示する SQL を外部結合で記述せよ。所持者がいないアイテムも1行表示すること。
  - キャラクタ名とジョブ名の `NULL` は `---`、数量の `NULL` は `0` と表示すること。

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

- `ex-03_3.sql` 👉 キャラクタごとに、所持アイテムの数量の合計を取得する SQL を外部結合で記述せよ。
  - アイテムを所持していないキャラクタも含め、総数を 0 と表示すること。名前は、ジョブに就いていればジョブ名を括弧付きで添え、ジョブ未設定ならキャラクタ名だけを表示すること。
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

- `ex-03_4.sql` 👉 すべてのアイテムについて、所持しているキャラクタの人数を得る SQL を外部結合を用いて記述せよ。誰も所持していないアイテムは 0 人と表示すること。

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

- SQLの仕様上、`FROM` 句において `LEFT JOIN` と `RIGHT JOIN` を混在させることはできない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 左外部結合 (`LEFT OUTER JOIN`) のみで構成される場合、結合の記述順序を変更すると、結果セットの正味の内容が変化することがある。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>

### 内部結合と外部結合を混在させた場合の注意点

`FROM` 句のなかで **内部結合** と **外部結合** を混在させることも可能ですが、その挙動は初学者にとって直感に反しやすいため注意が必要となります。

所持アイテム一覧の **select-outer_join_03.sql** を **sql/11** にコピーし、次のように最後の `LEFT JOIN` だけを `JOIN` に変更します。

```sql{.numberLines caption="select-outer_join_03.sql (FROM句の変更箇所)" startFrom="8"}
FROM
  characters AS c
  LEFT JOIN character_items AS ci ON c.character_id = ci.character_id
  JOIN items AS i ON ci.item_id = i.item_id -- LEFT JOIN を JOIN に変更
```

実行したら、所持品のない Charlie と Alice (キャラクタID 3 と 5) の行が残るかを、変更前の出力と比べてください。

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

ここで内部結合の左側にあるのは、**characters と character_items を外部結合した結果全体** です。左外部結合の直後まで戻って確認すると、次のようになっています。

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

Charlie と Alice の行では、明細側の `ci.item_id` が `NULL` です。`ci.item_id = i.item_id` はどのアイテムとの比較でも `UNKNOWN` になるので、最後の内部結合で2人の行が除外されます。

内部結合と外部結合を組み合わせた SQL を読むときは、**内部結合の左右に何が入るか** を確かめてください。

::: {.note .type-senior}
**select-outer_join_03.sql** と同様の結果セットを、外部結合と内部結合の組み合わせで取得したい場合は、次のように **括弧を用いて結合順序を明示的に指定** します。

```sql{.numberLines caption="select-outer_join_04.sql (FROM句の抜粋)" startFrom="8"}
FROM
  characters AS c
  LEFT JOIN (
    character_items AS ci
    JOIN items AS i ON ci.item_id = i.item_id
  ) ON c.character_id = ci.character_id
```

character_items の `item_id` は、複合主キーの一部なので `NULL` にならず、外部キー制約によって items に参照先が存在します。そのため、括弧内の内部結合では所持品の明細がすべて残ります。その結果を characters と左外部結合するので、Charlie と Alice も一覧に残ります。**select-outer_join_04.sql** を実行し、**select-outer_join_03.sql** と同じ出力になることを確かめてください。

:::

#### 定着確認

- `FROM` 句において、内部結合と外部結合を混在させることは SQL の仕様上は問題ない。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切である。</span>

**問題1** w11 の初期データで、Giga Potion を所持するキャラクタはおらず、Zach はジョブ未設定ですが Mega Potion を所持しています。次の SQL の結果に、Giga Potion の行と Zach が所持する Mega Potion の行はそれぞれ残るか。理由も答えよ。

```sql{.numberLines caption="問題1のSQL"}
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

- **答え** <span class="masked">Zach の行だけが残ります。Giga Potion は、最初の内部結合で所持明細と組み合わせられず、除外されます。Zach の所持明細は、最後の左外部結合でも残ります。</span>

**問題2** w11 の初期データで、Giga Potion を所持するキャラクタはおらず、Zach はジョブ未設定ですが Mega Potion を所持しています。次の SQL の結果に、Giga Potion の行と Zach が所持する Mega Potion の行はそれぞれ残るか。理由も答えよ。

```sql{.numberLines caption="問題2のSQL"}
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

- **答え** <span class="masked">どちらの行も残りません。最後の内部結合の直前では、どちらも c.job_id が NULL です。Giga Potion は所持者がいないため、Zach はジョブ未設定のためです。</span>

**問題3** w11 の初期データで、Giga Potion を所持するキャラクタはおらず、Zach はジョブ未設定ですが Mega Potion を所持しています。次の SQL の結果に、Giga Potion の行と Zach が所持する Mega Potion の行はそれぞれ残るか。理由も答えよ。

```sql{.numberLines caption="問題3のSQL"}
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

- **答え** <span class="masked">Zach の行だけが残ります。Giga Potion は最初の左外部結合では残りますが、次の内部結合で所持者を参照できず、除外されます。Zach は最後の左外部結合で残ります。</span>

## 完全外部結合 (FULL OUTER JOIN)

**完全外部結合** (`FULL OUTER JOIN`、省略形は `FULL JOIN`) では、結合条件を満たす行を組み合わせます。**左右どちらの表についても、相手が見つからなかった行を残し**、相手側のカラムを `NULL` で補います。

ここでは、ギルド「Yamato」と「D.D.D」の所属者を比較します。知りたいのは、**両方に所属する人** と **一方だけに所属する人** です。結合する2つの表は、ギルドごとの所属者を取得するサブクエリで用意します。[第10回のサブクエリ](lecture10.html#サブクエリを利用する場合の注意点) では、`FROM` 句のサブクエリの結果を表として扱えることを確認しました。今回は、その表同士を結合します。

::: {.note .type-tips}
この例では、第10回の **w10** スキーマを参照します。まだ準備していない場合は、[第10回データの準備](#第10回データの準備) を参照してください。
:::

まず、`Yamato` に所属するキャラクタを取得します。次の SQL を **sql/11/guild-members.sql** に保存し、`npm run sql sql/11/guild-members.sql` で実行してください。

```sql{.numberLines caption="ギルド「Yamato」の所属メンバの抽出"}
SET search_path TO w10;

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

次に、同じファイルの `WHERE` の条件を `g.name = 'D.D.D'` に変更して再実行してください。Alice が両方の一覧に載っていることを確認してください。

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

今度は、2つの一覧をキャラクタIDで照合します。左右どちらか一方の一覧にしか載っていないキャラクタも残すため、`FULL OUTER JOIN` を使用します。

```sql{.numberLines caption="select-full_outer_join.sql"}
-- 第10回の create-tables.sql と insert-records.sql で準備した w10 を使用します。
SET search_path TO w10;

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

`c1` が Yamato の所属者一覧、`c2` が D.D.D の所属者一覧です。それぞれを単独で実行したときの表を思い浮かべ、その2つを `character_id` で結合していると考えてください。

`COALESCE(c1.character_id, c2.character_id)` は、左右のうち `NULL` でない方のIDを表示するために使用しています。例えば D.D.D だけに所属する Zach の行では、`c1.character_id` が `NULL` なので `c2.character_id` の値が表示されます。**select-full_outer_join.sql** を実行してください。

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

Alice は左右両方に、Marvin は Yamato 側に、Zach は D.D.D 側に名前があります。左右の所属者一覧に戻って、それぞれの行がどこから来たかを確認してください。棚卸しで前回と今回の一覧を照合するときも、片方にだけあるデータを残しておくと、追加や欠落を確認できます。

::: prompts
- 完全外部結合で2つのギルド名簿を見比べる例は分かりました。名前は同じでもIDが違う場合や、IDは同じで名前だけ変わった場合は、比較のキーをどう考えればいいですか？
:::

#### 定着確認

- 標準SQLにおいて `OUTER JOIN` と記述した場合、それは「完全外部結合」として解釈される。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 2つの表を `FULL JOIN` で結合する。左右の表を入れ替え、`ON` の条件と `SELECT` するカラムを同じにした場合、結果に含まれる行と各行の出現回数は変わるか。表示順は考えなくてよい。
  - **答え** <span class="masked">変わりません。対応する組み合わせに加え、左右それぞれで相手が見つからなかった行も残るためです。</span>
- A、B、C の3表を `FULL JOIN` で結合するとき、`(A FULL JOIN B) FULL JOIN C` と `A FULL JOIN (B FULL JOIN C)` のように結合の組み合わせを変えると、結果が変わることがある。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え** <span class="masked">適切である。どの結合で NULL が補われるかが変わり、後続の結合条件を満たす行の組み合わせが変わることがあります。</span>
- 標準SQLにおいて、完全外部結合を表す正式なキーワードは `FULL OUTER JOIN` である。なお、このキーワードは (　　　) という省略形で記述することができる。括弧にあてはまる語を答えよ。
  - **答え**: <span class="masked"><code>FULL JOIN</code></span>

#### SQLドリル💻

第10回の **w10** スキーマを使用します。SQL ファイルの先頭に `SET search_path TO w10;` を記述してください。

- `ex-04_1.sql` 👉 Marvin、Jack、Alice のうち、少なくとも1人が所持するアイテムを1種類につき1行で表示し、3人の所持数を比較する SQL を、完全外部結合を用いて記述せよ。所持していない人の数量は `NULL` とし、アイテムIDの昇順で整列すること。
  - **ヒント** <span class="masked">最初の2人を結合した結果では、どちらか片方の item_id が NULL になる行もあります。3人目と照合するキーは、最初の2人のどちらにアイテムがあっても取り出せるようにします。</span>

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

ここからは **w11** スキーマに戻ります。キャラクタごとに、就けるジョブの候補として6種類をすべて表示する例を考えます。

**直積** (`CROSS JOIN`) は **結合条件を使用せずに <u>2つのテーブルの全組み合わせ</u>** を生成する結合となります。左側のテーブルの各行に対して、右側のテーブルのすべての行が組み合わされるため、結果セットの行数は「**左テーブルの行数** $\times$ **右テーブルの行数**」となります。

- 直積は「クロス結合」とも呼ばれます。

```sql{.numberLines caption="select-cross_join.sql"}
SET search_path TO w11;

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

**select-cross_join.sql** を実行し、Marvin の6行の次に Zach の6行が並ぶことを確認してください。次は全30行のうち、冒頭の抜粋です。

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

直積は、テストデータの生成や候補の全パターンを列挙するときに使用できます。たとえば両方の表が1,000行ずつあると、直積の結果は100万行になります。全組み合わせが必要か、実行前に確認してください。

#### 定着確認

- SQLにおいて、「直積」は「全結合」ともよばれる。この説明は「適切である」か「適切ではない」かを答えよ。
  - **答え**: <span class="masked">適切ではない。</span>
- 2つの表を `CROSS JOIN` で結合する。左右の表を入れ替え、`SELECT` するカラムを同じにした場合、行の組み合わせと出現回数は変わるか。表示順は考えなくてよい。
  - **答え** <span class="masked">変わりません。どちらの場合も、片方の表の各行と、もう片方の表のすべての行が組み合わされます。</span>
- クロス結合は (　　　) とも呼ばれる。括弧にあてはまる語を漢字2文字で答えよ。
  - **答え**: <span class="masked">直積</span>

### 定着確認 (結合結果の行数)

次の3表をもとに、各 SQL が返す行数を求めよ。表の空欄は `NULL` を表します。照合するときは、どちらの表の行を残すかと、1行に複数の対応相手があるかに注目してください。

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

::: {.note .type-tips}
実行して確かめる場合は、次の準備用 SQL と、試す問題の `SELECT` 文を同じ **sql/11/join-practice.sql** に記述してください。`npm run sql sql/11/join-practice.sql` で実行します。一時テーブルは、このファイルの実行に使用した接続が閉じると削除されます。

```sql{.numberLines caption="行数問題の準備 (一時テーブル)"}
CREATE TEMP TABLE table1 (id INTEGER PRIMARY KEY, tbl2_id INTEGER, tbl3_id INTEGER);
CREATE TEMP TABLE table2 (id INTEGER PRIMARY KEY, attr_a TEXT);
CREATE TEMP TABLE table3 (id INTEGER PRIMARY KEY, attr_b TEXT);

INSERT INTO table1 VALUES (1, 2, 3), (2, 4, NULL), (3, 3, 5), (4, NULL, 2), (5, NULL, NULL), (6, 4, 3);
INSERT INTO table2 VALUES (1, 'hoge'), (2, 'fuga'), (3, 'piyo'), (4, 'hogera');
INSERT INTO table3 VALUES (1, 'foo'), (2, 'bar'), (3, 'baz'), (4, 'qux'), (5, 'quux');
```
:::

**問題1** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題1"}
SELECT
  *
FROM
  table2 AS "t2"
  JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
```

- **答え** <span class="masked">4行</span>

**問題2** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題2"}
SELECT
  *
FROM
  table2 AS "t2"
  RIGHT JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
```

- **答え** <span class="masked">6行</span>

**問題3** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題3"}
SELECT
  *
FROM
  table2 AS "t2"
  LEFT JOIN table1 AS "t1" ON t2.id = t1.tbl2_id;
```

- **答え** <span class="masked">5行</span>

**問題4** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題4"}
SELECT
  *
FROM
  table3 AS "t3"
  FULL JOIN table1 AS "t1" ON t3.id = t1.tbl3_id;
```

- **答え** <span class="masked">8行</span>

**問題5** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題5"}
SELECT
  *
FROM
  table2 AS "t2"
  CROSS JOIN table3 AS "t3";
```

- **答え** <span class="masked">20行</span>

**問題6** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題6"}
SELECT
  *
FROM
  table1 AS "t1"
  LEFT JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
  LEFT JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
```

- **答え** <span class="masked">6行</span>

**問題7** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題7"}
SELECT
  *
FROM
  table1 AS "t1"
  JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
  LEFT JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
```

- **答え** <span class="masked">4行</span>

**問題8** 次の SQL が返す行数を答えよ。

```sql{.numberLines caption="問題8"}
SELECT
  *
FROM
  table1 AS "t1"
  LEFT JOIN table2 AS "t2" ON t1.tbl2_id = t2.id
  JOIN table3 AS "t3" ON t1.tbl3_id = t3.id;
```

- **答え** <span class="masked">4行</span>

## 非正規化 (正規化崩し)

[第07回の正規化](lecture07.html#正規化-概要) では、同じ事実の重複を減らし、更新時の不整合を防ぐためにテーブルを分けました。今回の所持品一覧では、そのように分かれているキャラクタ名、アイテム名、数量を結合して、1つの一覧として取得しました。

たとえば、所持品の一覧を何度も取得するシステムで、参照にかかる時間が実測で問題になったとします。その対策の一つとして、character_items にアイテム名も持たせる設計が考えられます。このように、読み出しなどの要件のために、重複を承知でデータを持たせる設計を **非正規化** と呼びます。アイテム名を変更した場合は、items と所持品側の両方をそろえるための仕組みが必要です。どの問い合わせを速くしたいのかと、更新時にどのように整合性を保つのかを合わせて考える必要があります。

## 授業時間外学習の指示

**本科目は「学修単位科目」であり、1回の講義あたり「4時間相当」の授業時間外学習が求められる科目です。**

- 次回の講義で **小テスト❾** を実施します。主に **SQLドリル**、**定着確認**、**演習** から出題します。
- ジョブ別人数の集計を、配布サンプルを見ずに書き直してください。ジョブ未設定のキャラクタと所属者が 0 人のジョブを、各クエリでどう扱ったかも説明できるようにしておいてください。
- 3つ以上のテーブルを結合する例では、まず途中の結合結果を予想し、実行結果で確かめてください。どこで行が増え、どこで行が落ちたかを SQL の記述と対応づけて復習してください。
