---
var:
  header-title: "2026-4I データベース工学 第09回 講義資料"
  header-date: "2026年12月02日 (水) 1時限"
---

# 第09回 4I-データベース工学

## 連絡

- 試験答案を返却します。
  - 後期中間の試験の解答例と解説、成績評価は [第08回講義](lecture08.html) を参照してください。
  - 返却された採点済み答案について、採点ミスや集計ミスがないか確認してください。ミスと思われるものがあれば、この授業時間内に申し出てください。
- [課題1](lecture06.html#課題1) を返却します。
- 参考
  - 2年 [プログラミング1](https://takeshiwada1980.github.io/Programming1-2026/) で作成されたポートフォリオの [作品共有](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQDC6QyXroEtTqpZ6Iz8GdDQAXyHAs3t6JGkZQvUPfEy4VA?e=CxhF07) <font size="-1">(学内のみ)</font>
  - 3年 [プログラミング3](https://takeshiwada1980.github.io/Programming3-2026/) で作成されたTodoアプリの [作品共有](https://omunet-my.sharepoint.com/:t:/g/personal/z21707r_omu_ac_jp/IQCpSh7zTNpZS7kiYVonZhn5AR_f9MU1rABTV83lC9srbqI?e=bCn4QQ) <font size="-1">(学内のみ)</font>

### 課題1の作品共有

[課題1](lecture06.html#課題1)として提出してもらったレポートは、模範解答を含めて [こちら](https://omunet-my.sharepoint.com/:f:/g/personal/z21707r_omu_ac_jp/IgDTqYinuOhRRoI93rJw4GtSAb057PTVJXZER_7MMnOZ82k?e=rGo5vA) に配置しています。<font size="-1">(学内のみ)</font>


### ハンズオン学習の準備

次の手順で、SQL演習環境を立ち上げ、教材の更新を取得してください。

- [SQL演習環境の動作確認](lecture04.html#sql演習環境の動作確認-前回復習) @ 第04回講義
- [教材の更新の取得](lecture04.html#教材の更新の取得) @ 第04回講義

今回の講義では、データベース **playground** に新たに **w09** スキーマを作成し、そのスキーマ内でテーブルの制約やカラム構成を変更しながら動作確認や演習を進めていきます。次の SQL 文を実行して **w09** スキーマを作成してください。

```sql{.numberLines caption="from-teacher/09/setup.sql（w09スキーマの作成）"}
CREATE SCHEMA IF NOT EXISTS w09;

SET
  search_path TO w09;

SHOW search_path;
```

::: {.balloon .char-01 .face-05 .tone-blue}

演習環境では `npm run db:up` で PostgreSQL コンテナを起動後、以下のコマンドで SQL を実行することができました。

```bash
npm run sql from-teacher/09/setup.sql
```

もしくは、VSCode で対象のファイルがアクティブな状態で `[Ctrl]+[Shift]+[B]` でも実行ができました。

:::

実行後、次のような結果が表示されれば、**w09** スキーマが問題なく作成されています。

```
CREATE SCHEMA
SET
 search_path 
-------------
 w09
```

::: {.balloon .char-01 .face-05 .tone-blue}

SQL ファイルを実行するたびに新しい接続に切り替わるので、SQLドリルに取り組む際には、SQL ファイルの先頭に、都度、`SET search_path TO w09;` を記述するようにしてください。

:::

## 前回の復習 (CREATE TABLE文の超基礎)

後期中間試験前の [第07回講義](lecture07.html#テーブルの定義) では `CREATE TABLE` 文による「**テーブル定義 (作成)**」の基礎について解説しました。テーブルは基本的には **カラム名**、[データ型](lecture07.html#データ型)、**制約** の「3つ」を指定して定義しました。

具体的には、次の **第11行目** から **第16行目** のような `CREATE` 文によって、テーブルを定義・作成することができました。

```sql{.numberLines caption="init-tables_01.sql テーブルの初期化（作成と挿入）"}
SET
  search_path TO w09;

-- トランザクションの開始
START TRANSACTION;

-- 既に characters が存在する場合は削除
DROP TABLE IF EXISTS w09.characters;

-- キャラクタテーブルの作成
CREATE TABLE characters (
  character_id INTEGER PRIMARY KEY, -- PK指定
  name VARCHAR(16) NOT NULL, -- 非NULL制約
  job VARCHAR(16) NOT NULL, -- 非NULL制約
  guild VARCHAR(16)
);

-- レコードの追加
INSERT INTO
  characters (character_id, name, job, guild)
VALUES
  (1, 'Alice', 'Priest', 'Yamato'),
  (2, 'Bob', 'Monk', 'hameln'),
  (3, 'Charlie', 'Wizard', NULL),
  (4, 'Dave', 'Samurai', 'Yamato');

-- テーブルの確認
SELECT
  *
FROM
  characters;

-- ロールバックによる処理の取り消し
ROLLBACK;
```

正常に実行できたときの実行結果 (`SELECT * FROM characters` の出力) は、次のようになります。

```
 character_id |  name   |   job   | guild  
--------------+---------+---------+--------
            1 | Alice   | Priest  | Yamato
            2 | Bob     | Monk    | hameln
            3 | Charlie | Wizard  | 
            4 | Dave    | Samurai | Yamato    
```

ここで、**第12行目** の `PRIMARY KEY` は、**主キー指定** (PK: Primary Key) をするためのキーワードでした。主キーとして指定したカラムには、自動的に <span class="masked">「非NULL制約」と「UNIQUE制約」</span> が適用されます。

**第13行目** と **第14行目** の `NOT NULL` は、**非NULL制約** を指定するためのキーワードでした。これにより、**name** および **job** カラムには、**値の欠損が許容されなくなります** (＝ `NULL` を格納することができなくなります)。

#### 演習

- 主キー指定している **character_id** に `NULL` や、**既にレコードに存在する値** を挿入しようとすると、失敗することを実際に確認してください。また、英語環境でのエラーメッセージについても確認してください。
  - 例: **第25行目** を `(NULL, 'Dave', 'Samurai', 'Yamato');` に変更
  - 例: **第25行目** を `(1, 'Dave', 'Samurai', 'Yamato');` に変更
- 非NULL制約を与えている **name** や **job** に `NULL` を挿入しようとすると、失敗することを実際に確認してください (英語環境のエラーメッセージも確認)。また、**空文字** `''` については問題なく挿入できることを確認してください。
  - 例: **第25行目** を `(4, NULL, 'Samurai', 'Yamato');` に変更
  - 例: **第25行目** を `(4, '', 'Samurai', 'Yamato');` に変更

::: {.note .type-senior}
**中級者向け: 英語環境でのエラーメッセージを確認するには...**

演習環境では、以下のように `sql:en` スクリプトを実行することで、エラーメッセージなどの応答を 英語 (標準) に切り替えられます。英語環境の RDBMS を扱うことも多いので、この形式のメッセージにも慣れておくと後々役に立ちます。

```bash
npm run sql:en from-teacher/09/init-tables_01.sql
```

演習用に SQL を書き換える場合は、`sql/09/` フォルダを作成し、配布ファイルをそこにコピーしてから編集してください。そのファイルを実行するときは `npm run sql:en sql/09/init-tables_01.sql` を使用します。

なお、`[Ctrl]+[Shift]+[B]` で SQL を実行するとき、常に英語環境を使用したい場合は、プロジェクトの `.vscode\tasks.json` の `"args"` の項目を編集してください。

:::

### テーブルレベルの制約指定

`init-tables_01.sql` では `PRIMARY KEY` や `NOT NULL` を **カラムレベルの制約** (Column Constraint) として記述しました。これらは、次のように **テーブルレベル**  (Table Constraint) として記述することも可能となっています。

```sql{.numberLines caption="テーブルレベルの制約指定"}
CREATE TABLE characters (
  character_id INTEGER,
  name VARCHAR(16),
  job VARCHAR(16),
  guild VARCHAR(16),

  -- テーブルレベルでの制約指定
  PRIMARY KEY (character_id),
  NOT NULL name,
  NOT NULL job
);
```

- PostgreSQL 18 では、テーブルレベルの非NULL制約を `NOT NULL カラム名` と記述できます。
- <span class="masked">複合主キー</span> のように <u>テーブルレベルでのみ指定可能</u> な制約もあります([前回講義](lecture07.html#primary-key指定) を参照)。
- `NOT NULL` や `UNIQUE` のような単純な制約は、可読性の観点から一般に「カラムレベル」で指定します。

::: {.balloon .char-01 .face-02 .tone-yellow}

テーブル作成後に制約を追加したい場合は `ALTER TABLE` 文を使用します。たとえば、以下のように `ADD CHECK` 句により CHECK 制約を追加することができます。詳しくは、今後の授業で取り上げます。

```sql{.numberLines caption="テーブル定義後の制約追加"}
ALTER TABLE characters ADD CHECK (job IS NOT NULL);
```

:::

## 一意性制約 (UNIQUE制約)

カラムに対して**一意性制約** (UNIQUE制約) を設定したい場合は `UNIQUE` キーワードを使用します。例えば **characters** テーブルにおいて <u>キャラクタ名の重複を許可したくない場合</u> は、**name** カラムに対して、次のように `UNIQUE` キーワードを指定します。

```sql{.numberLines caption="一意性制約 (UNIQUE制約) の追加" startFrom="11"}
CREATE TABLE characters (
  character_id INTEGER PRIMARY KEY, -- PK指定
  name VARCHAR(16) NOT NULL UNIQUE, -- 非NULL制約 + 一意性制約
  job VARCHAR(16) NOT NULL, -- 非NULL制約
  guild VARCHAR(16)
);
```

なお、`NOT NULL` を付けずに `UNIQUE` だけを指定した場合、そのカラムには `NULL` が許容されます。

このとき注意したいのは「**複数レコードが同時に** `NULL` **を持っていても一意性違反にはならない**」という点です。これは、SQL において `NULL` が <span class="masked">値が不明で比較できないもの</span> と扱われ、<u>一意性チェックの対象にならない</u> ために生じる挙動です。

実際に、以下の SQL を実行すると、**第11行目** で **email** カラムに「一意性制約」をつけているにも関わらず、**第17〜18行目** で Alice と Bob の **email** に同時に `NULL` が登録できてしまいます。

```sql{.numberLines caption="UNIQUE制約では「NULLの重複」は起き得る"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

CREATE TABLE characters (
  character_id INTEGER PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  email VARCHAR(64) UNIQUE -- 一意性制約を設定
);

INSERT INTO
  characters (character_id, name, email)
VALUES
  (1, 'Alice', NULL), -- email に NULL を登録
  (2, 'Bob', NULL);

SELECT
  *
FROM
  characters;

ROLLBACK;
```

実行結果は次のようになります。**email** カラムに一意性制約を指定していても `NULL` は例外となる点に注意してください。

```
 character_id | name  | email
--------------+-------+-------
            1 | Alice |
            2 | Bob   |
```

::: prompts
- PostgreSQL に関する質問です。あるカラムに対して、`NULL` を含めて一意性を保証するような制約を指定することは可能ですか。つまり、そのカラムについて、`NULL` を持つレコードがただひとつになるような制約を設定することは可能ですか。
:::

#### 定着確認

- 次の説明のうち、正しいものを <u>すべて</u> 選び記号で答えよ。
  1. `UNIQUE` 制約を付けたカラムには、`NULL` は格納できない。
  2. `UNIQUE` 制約を付けたカラムでは、`NULL` が複数行に存在しても一意性違反にはならない。
  3. `UNIQUE` と `NOT NULL` を併用すると、そのカラムは「一意で、かつ必ず値を持つ」ことが保証される。
  4. 単一カラムの `PRIMARY KEY` は、値の重複と `NULL` の両方を禁止する。
      - **答え**: <span class="masked">2、3、4</span>

- **w09.characters** の `name` カラムを最大 16 文字の可変長文字列型とし、すべてのレコードで名前の入力を必須にして、同じ名前の登録も禁止したい。`CREATE TABLE` 文に記述する **name** のカラム定義を答えよ。
  - **答え**: <span class="masked">`name VARCHAR(16) NOT NULL UNIQUE`</span>
- **w09.users** の **email** カラムは `email VARCHAR(64) UNIQUE` と定義され、既存の 2 件のレコードには `alice@example.com` と `NULL` が格納されている。以下の問に答えよ。
  1. **email** に `'alice@example.com'` を指定した新しいレコードを挿入することが「できる」か「できない」か答えよ。
  2. **email** に `'bob@example.com'` を指定した新しいレコードを挿入することが「できる」か「できない」か答えよ。
  3. **email** に `NULL` を指定した新しいレコードを挿入することが「できる」か「できない」か答えよ。
      - **答え**: <span class="masked">1.「できない」。2.「できる」。3.「できる」。</span>
- **w09.characters** の **character_id** は `INTEGER PRIMARY KEY`、**name** は `VARCHAR(16) NOT NULL UNIQUE` と定義されている。既存レコードが `(1, 'Alice')` の 1 件だけであるとき、`(1, 'Bob')` と `(2, 'Alice')` をそれぞれ挿入しようとすると、どのカラムのどの指定に違反するか答えよ。
  - **答え**: <span class="masked">`(1, 'Bob')` は `character_id` の主キー指定に違反する。`(2, 'Alice')` は `name` の一意性制約に違反する。</span>

- 🏅 基本情報技術者試験 令和 6 年度 12 月実施分 修了認定試験 [問19](https://e-words.jp/p/e-fe-past-R0612-19.html)

#### 演習

- 一意性制約を与えた **name** カラムに重複する値を挿入しようとすると、失敗することを実際に確認してください。
- `name VARCHAR(16) NOT NULL UNIQUE` を `name VARCHAR(16) UNIQUE NOT NULL` のように書き換えるとどうなるか確認してください。

## カラムのデフォルト値の設定

`CREATE TABLE` 文では、カラムの「**デフォルト値** (既定値)」を設定することができます。デフォルト値を設定しておくと、`INSERT` 文で <span class="masked">そのカラムの値の指定を省略した場合に、設定されたデフォルト値</span> が使用されます。

たとえば、次の **第15行目**～**第18行目** のように、`CREATE TABLE` 文によるテーブル定義の中でデフォルト値を設定することができます。ここでは、**level**、**guild**、**created_on**、**updated_at** の 4 つのカラムに対して、`DEFAULT` キーワードを使用してデフォルト値を設定しています。

```sql{.numberLines caption="init-tables_02.sql テーブルの初期化（デフォルト値の設定）"}
SET
  search_path TO w09;

-- トランザクションの開始
START TRANSACTION;

-- 既に characters が存在する場合は削除
DROP TABLE IF EXISTS w09.characters;

-- キャラクタテーブルの作成
CREATE TABLE characters (
  character_id INTEGER PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  job VARCHAR(16) NOT NULL,
  level INTEGER NOT NULL DEFAULT 1, -- 1 をデフォルト値に設定
  guild VARCHAR(16) DEFAULT NULL, -- NULL を 〃
  created_on DATE DEFAULT CURRENT_DATE, -- 現在日付を 〃
  updated_at TIMESTAMP DEFAULT LOCALTIMESTAMP(0) -- 現在日時 (TZ なし) を 〃
);

-- レコードの追加 1
INSERT INTO
  characters (character_id, name, job)
VALUES
  (1, 'Alice', 'Priest');

-- レコードの追加 2
INSERT INTO
  characters (character_id, name, job, guild)
VALUES
  (2, 'Bob', 'Monk', 'hameln');

-- レコードの追加 3
INSERT INTO
  characters (character_id, name, job, level, created_on)
VALUES
  (3, 'Charlie', 'Wizard', 5, '2025-10-30'),
  (4, 'Dave', 'Samurai', 20, '2025-08-10');

-- テーブルの確認
SELECT
  character_id,
  name,
  job,
  level,
  guild,
  created_on,
  updated_at
FROM
  characters
ORDER BY
  character_id;

-- ロールバックによる処理の取り消し
ROLLBACK;
```

実行結果の一例を次に示します。現在日付や現在日時がデフォルト値として使用された箇所は、実行する日時によって異なります。

```
 character_id |  name   |   job   | level | guild  | created_on |     updated_at
--------------+---------+---------+-------+--------+------------+---------------------
            1 | Alice   | Priest  |     1 |        | 2025-12-09 | 2025-12-09 15:13:32
            2 | Bob     | Monk    |     1 | hameln | 2025-12-09 | 2025-12-09 15:13:32
            3 | Charlie | Wizard  |     5 |        | 2025-10-30 | 2025-12-09 15:13:32
            4 | Dave    | Samurai |    20 |        | 2025-08-10 | 2025-12-09 15:13:32
```

- PostgreSQL では、`CURRENT_DATE` と `LOCALTIMESTAMP` は、**現在のトランザクションの開始時点を基準とした日付・日時** を返します。
- `LOCALTIMESTAMP(0)` とすることで、小数秒を含まない現在日時 (＝秒単位に丸められた日時値) を得ることができます。小数秒を切り捨てる場合は `DATE_TRUNC('second', LOCALTIMESTAMP)` を使用します。

`INSERT` 文のカラムリストに含めなかったカラムには、デフォルト値が使用されます。たとえば、次のように **level**、**guild**、**created_on**、**updated_at** の 4 つのカラムの値の指定を省略して、レコードを追加することができます。

```sql{.numberLines caption="init-tables_02.sql（抜粋）" startFrom="22"}
INSERT INTO
  characters (character_id, name, job)
VALUES
  (1, 'Alice', 'Priest');
```

また、一部のカラムに明示的に値を指定し、残りのカラムにデフォルト値を使用することもできます。たとえば、**guild** と **updated_at** の 2 つのカラムにデフォルト値を使用する場合は、次のように記述します。

```sql{.numberLines caption="init-tables_02.sql（抜粋）" startFrom="34"}
INSERT INTO
  characters (character_id, name, job, level, created_on)
VALUES
  (3, 'Charlie', 'Wizard', 5, '2025-10-30'),
  (4, 'Dave', 'Samurai', 20, '2025-08-10');
```

なお、カラムリストからカラムを省略する代わりに、`VALUES` 句で値として `DEFAULT` を指定することでも、デフォルト値を使用することができます。

::: {.note .type-tips}
**`DEFAULT` を指定しない場合のデフォルト値**

テーブル定義でカラムに `DEFAULT` を指定していない場合、`INSERT` 文でそのカラムの値の指定を省略すると `NULL` が使用されます。ただし、そのカラムに `NOT NULL` 制約が設定されていれば、制約違反となり、レコードの追加は失敗します。

たとえば、**第16行目** の `guild VARCHAR(16) DEFAULT NULL` は、単に `guild VARCHAR(16)` と記述した場合と、レコード追加時のデフォルト値に関する挙動が「同じ」になります。
:::

::: {.balloon .char-01 .face-05 .tone-yellow}
ここで **updated_at** カラムに指定したデフォルト値の設定 (`TIMESTAMP DEFAULT LOCALTIMESTAMP(0)`) は <span class="masked">レコードの追加時に値の指定を省略した場合などに使用されるもの</span> です。

そのため、`UPDATE` 文でレコードを更新しても、**updated_at** の値が自動的に現在日時に更新されるわけではないので注意してください。

:::

#### 定着確認

- 次の説明のうち、正しいものを <u>すべて</u> 選び記号で答えよ。
  1. デフォルト値が設定されているカラムは、`INSERT` 文でそのカラムの指定を省略できる。
  2. `DEFAULT CURRENT_DATE` を指定したカラムは、`INSERT` 文でそのカラムの指定を省略すると「現在日付」が自動的に入る。
  3. `DEFAULT` も `NOT NULL` も指定していないカラムを `INSERT` 文で省略すると、`NULL` が入る。
  4. デフォルト値が設定されていないカラムは、`INSERT` 文で必ず値を明示的に指定しなければならない。
      - **答え**: <span class="masked">1、2、3</span>

- 小数秒を含まない現在日時を `TIMESTAMPTZ` 型の値として取得するための日時値関数を、適切な引数を含めて答えよ。
  - **答え**: <span class="masked">`CURRENT_TIMESTAMP(0)`</span>

- **items** テーブルに「在庫数」を保持する `stock` カラムを整数型で定義したい。その際、レコードの追加時に値を省略すると `0` が入り、明示的な `NULL` は格納できないようにしたい。`CREATE TABLE` 文に記述する `stock` のカラム定義を答えよ。
  - **答え**: <span class="masked">`stock INTEGER NOT NULL DEFAULT 0`</span>
- **shipments** テーブルには、`shipment_id INTEGER PRIMARY KEY` と `status VARCHAR(16) DEFAULT 'pending'` のように定義された 2 つのカラムがある。レコードが空の **shipments** テーブルに `INSERT INTO shipments (shipment_id, status) VALUES (1, DEFAULT), (2, NULL);` を実行したとき、**shipment_id** が `1` と `2` の各レコードの `status` に格納される値を答えよ。
  - **答え**: <span class="masked">`1` の `status` は `'pending'`、`2` の `status` は `NULL` となる。</span>
  - **解説**: <span class="masked">`DEFAULT` を指定したときはデフォルト値が使用され、`NULL` を指定したときはそのまま `NULL` が格納されます。</span>
- **articles** テーブルの **updated_at** カラムは　`TIMESTAMP DEFAULT LOCALTIMESTAMP(0)` のように定義されている。現在、**article_id** が `1` のレコードの **updated_at** には `2026-11-25 09:00:00` が格納されている。次の SQL を実行した場合、**updated_at** の値はどうなるか。正しいものを1つ選べ。なお、トリガーなどによる自動更新の設定はないものとする。
  - `UPDATE articles SET title = '改訂版' WHERE article_id = 1;`
  1. `UPDATE` 文の実行時の日時に更新される。
  2. `2026-11-25 09:00:00` のまま変化しない。
  3. 値の指定が省略されているため `NULL` になる。
  4. **updated_at** の値が指定されていないためエラーになる。
      - **答え**: <span class="masked">2</span>
      - **解説**: <span class="masked">この `UPDATE` 文で更新されるのは title カラムだけです。updated_at カラムにデフォルト値が設定されていても、その値が自動的に更新されるわけではありません。</span>

#### 演習

- 非NULL制約があり、デフォルト値を設定していないカラムを省いてレコードを挿入しようとすると、失敗することを実際に確認してください。英語環境でのエラーメッセージについても確認してください。
  - 例: **第22〜25行目** を `INSERT INTO characters (character_id, name) VALUES (1, 'Alice');` に変更

- **init-tables_02.sql** の **第16行目** を `guild VARCHAR(16),` に書き換えても (＝`DEFAULT NULL` を明示しなくても)、同じ実行結果が得られることを確認してください。

- **init-tables_02.sql** の **第18行目** の `LOCALTIMESTAMP(0)` を `LOCALTIMESTAMP` に書き換えたときの実行結果について確認してください。

### サロゲートキーの自動採番設定

[サロゲートキー](lecture06.html#nameカラムを主キーにできるか) を「主キー」として用いる場合は、「**自動採番機能**」を利用することで、<u>キー値の管理をデータベース側に任せることができ、安全かつシンプルなデータ管理が可能</u> になります。

整数値を順次割り当てる **自動採番機能** (＝**オートインクリメント**) を利用するには、次の **第10行目** のように、カラムの定義に `GENERATED ALWAYS AS IDENTITY` を指定します。

```sql{.numberLines caption="init-tables_03.sql テーブルの初期化（自動採番）"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

-- キャラクタテーブルの作成
CREATE TABLE characters (
  character_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY, -- 自動採番
  name VARCHAR(16) NOT NULL
);

-- レコードの追加
INSERT INTO
  characters (name) -- character_id を省略
VALUES
  ('Alice'),
  ('Bob');

-- テーブルの確認 1
SELECT
  *
FROM
  characters;

-- レコードの全件削除
DELETE FROM characters;

-- レコードの再挿入
INSERT INTO
  characters (name)
VALUES
  ('Alice'),
  ('Bob'),
  ('Carol');

-- テーブルの確認 2
SELECT
  *
FROM
  characters;

ROLLBACK;
```

実行結果の一例を次に示します。**第28行目** の `DELETE FROM characters` でレコードを全件削除していますが、<span class="masked">自動採番の値は「リセット」されず、前回の採番につづく値が割り当てられていること</span> に注意してください。

```
 character_id | name
--------------+-------
            1 | Alice
            2 | Bob

 character_id | name
--------------+-------
            3 | Alice
            4 | Bob
            5 | Carol
```

なお、`GENERATED ALWAYS AS IDENTITY` を指定したカラムでは、通常の `INSERT` 文で <span class="masked">任意の値を明示的に指定すること</span> はできません。

::: {.balloon .char-01 .face-05 .tone-blue}
自動採番を基本としながらも、**必要に応じて任意の値を指定できるようにしたい場合** は、`GENERATED BY DEFAULT AS IDENTITY` を使用してください。
:::

- 自動採番を利用していても「レコードの削除」や「トランザクションのロールバック」などによって <span class="masked">欠番が生じること</span> があります。自動採番だからといって、必ずしも連続した整数値になるわけではないことに注意してください。
- 従来、PostgreSQL では、自動採番を実現するために **PostgreSQL 独自の構文** である `SERIAL` が広く用いられてきましたが、現在、新規にテーブルを設計する場合は、**標準 SQL に準拠した IDENTITY カラム** ( `GENERATED ALWAYS AS IDENTITY` や `GENERATED BY DEFAULT AS IDENTITY` ) の使用が推奨されています。本科目でも、この IDENTITY カラムを使用していきます。

::: prompts
- PostgreSQL で、自動採番される主キーを設定する際、`SERIAL` ではなく `GENERATED ALWAYS AS IDENTITY` などを使用するメリットについて、両者の仕組みや違いを踏まえて解説してください。
:::

#### 演習

- **init-tables_03.sql** の **第28行目** において `DELETE FROM characters` の代わりに、`TRUNCATE TABLE characters RESTART IDENTITY` を使用すると「**連番 (IDシーケンス) がリセットされること**」を確認してください。
- **init-tables_03.sql** の **第15行目** から **第19行目** を以下のように書き換えると (つまり **character_id** を指定すると)、レコードの挿入に失敗することを実際に確認してください。

```sql{.numberLines caption="手動でcharacter_idを指定" startFrom="15"}
INSERT INTO
  characters (character_id, name)
VALUES
  (995, 'Alice'),
  (996, 'Bob');
```

::: {.balloon .char-01 .face-05 .tone-blue}
**init-tables_03.sql** の **第10行目** の `GENERATED ALWAYS AS IDENTITY` を `GENERATED BY DEFAULT AS IDENTITY` に変更すると、<u>手動による **character_id** の指定も可能になること</u> を確認してください。
:::

::: {.note .type-tips}
**「手動採番」と「自動採番」の衝突**

手動採番と自動採番を混在させると、予期せぬ「**主キー制約違反 (PRIMARY KEY 制約違反)**」が発生する場合があるので注意してください。

たとえば、次の SQL では、**第14〜18行目** で手動採番、**第21〜25行目** で自動採番によるレコードの追加を行おうとしています。しかし、自動採番に使用されるシーケンスには、<span class="masked">手動で指定したキー値に合わせて、次に採番する値を自動的に調整する機能</span> はありません。

そのため、**第24行目** のレコードを追加する際に `1` が自動採番され、既に存在するキー値 `1` と重複するため、**主キー制約違反 (一意性制約違反)** が発生します。

```sql{.numberLines caption="手動採番と自動採番の衝突"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

CREATE TABLE characters (
  character_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
  name VARCHAR(16) NOT NULL
);

-- レコードの追加 (手動採番)
INSERT INTO
  characters (character_id, name)
VALUES
  (1, 'Alice'),
  (2, 'Bob');

-- レコードの追加 (自動採番)
INSERT INTO
  characters (name)
VALUES
  ('Carol'), -- 1 が自動採番され、主キー制約違反が発生
  ('Dave');

ROLLBACK;
```

実行すると、次のようなエラーメッセージが出力されます。

```
psql:<stdin>:25: ERROR:  重複したキー値は一意性制約"characters_pkey"違反となります
DETAIL:  キー (character_id)=(1) はすでに存在します。
```

英語環境では、次のようになります。

```
psql:<stdin>:25: ERROR:  duplicate key value violates unique constraint "characters_pkey"
DETAIL:  Key (character_id)=(1) already exists.
```

なお、この場合は **第21〜25行目** の `INSERT` 文全体が失敗するため、<span class="masked">Carol と Dave のどちらのレコード</span> も追加されません。

:::

なお、`GENERATED ... AS IDENTITY` を指定する際には、自動採番の開始値や増分を設定することもできます。

::: prompts
- PostgreSQL に関する質問です。`id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY` のようにカラムを定義しています。自動採番の「初期値」や「増分」を指定する方法を、具体的な SQL の例を交えて解説してください。また、設定や運用上の注意点についても教えてください。
:::

#### 定着確認

- テーブル **items** に、整数型の主キーとして **item_id** というカラムを定義したい。そして、レコードの追加時に値を省略すると自動採番され、必要に応じて値を明示的に指定できるようにしたい。`CREATE TABLE` 文に記述すべき **item_id** のカラムの定義を答えよ。
  - **答え**: <span class="masked">`item_id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY`</span>
  - **解説**: <span class="masked">カラム名に続けて、データ型 (`INTEGER`)、自動採番の設定 (`GENERATED BY DEFAULT AS IDENTITY`)、主キー制約 (`PRIMARY KEY`) を指定しています。</span>

- `CREATE TABLE` 文における次の2つのカラム定義は、いずれも有効であり、同じ意味を持つ。この説明は「適切である」か「適切ではない」か答えよ。
  ```sql{.numberLines caption="カラムの定義1"}
 id INTEGER GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
 ``` 

  ```sql{.numberLines caption="カラムの定義2"}
 id INTEGER PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY
 ``` 
  - **答え**: <span class="masked">適切である</span>
  - **解説**: <span class="masked">データ型である `INTEGER` はカラム名の直後に記述する必要があるので注意してください。</span>

- テーブル **members** には、`member_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY` と `name TEXT NOT NULL` の2つのカラムがある。自動採番は `1` から `1` ずつ進み、これまでに `1`、`2`、`3` が割り当てられている。  
いま、`DELETE FROM members;` で全件削除した後、`INSERT INTO members (name) VALUES ('Ellen');` を実行すると、**member_id** にどのような値が格納されるか答えよ。
  - **答え**: <span class="masked">`4`</span>

- テーブル **members** には、`member_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY` と `name TEXT NOT NULL` の2つのカラムがある。自動採番は `1` から `1` ずつ進み、これまでに `1`、`2`、`3` が割り当てられている。  
いま、`TRUNCATE TABLE members RESTART IDENTITY;` で全件削除した後、`INSERT INTO members (name) VALUES ('Ellen');` を実行すると、**member_id** にどのような値が格納されるか答えよ。
  - **答え**: <span class="masked">`1`</span>

### UUID をサロゲートキーとして使用

サロゲートキーの生成方法としては、整数値の自動採番のほか、**UUID v4** (Universally Unique Identifier Version 4) を利用する方法も広く用いられています。昨年度の「プログラミング3」におけるウェブアプリ開発でも [UUID v4 を利用](https://takeshiwada1980.github.io/Programming3-2025/lecture04.html#準備-初期データの作成) しました。

::: prompts
- UUID v4 とは何ですか。RDB の主キーとして使用する場合、整数値の自動採番を使用する場合と比較して、どのようなメリット・デメリットがあるか教えてください。

- UUID では v4 が広く使われていますが、それ以外のバージョンもあると聞きました。各バージョンの特徴や生成方法の違い、主な用途について解説してください。

- RDB の主キーには、UUID v4 のほかに、UUID v7 や Nano ID、CUID2 といった識別子を使用するケースもあると聞きました。それぞれの特徴と、使い分けについて教えてください。
:::

PostgreSQL において、**レコードの追加時に UUID v4 を自動生成してカラムに格納したい場合** は、次の **第09行目** のようにデフォルト値を設定します。

```sql{.numberLines caption="init-tables_04.sql テーブルの初期化（UUID）"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

CREATE TABLE characters (
  character_id UUID DEFAULT GEN_RANDOM_UUID() PRIMARY KEY, -- UUID 型、自動生成
  name VARCHAR(16) NOT NULL,
  karma INTEGER DEFAULT (FLOOR(RANDOM() * 20) + 1) -- デフォルト値：1～20の整数乱数
);

INSERT INTO
  characters (name)
VALUES
  ('Alice'),
  ('Bob'),
  ('Carol');

SELECT
  *
FROM
  characters;

ROLLBACK;
```

実行結果の一例を次に示します (**character_id** と **karma** の値は、レコードを追加するたびに生成されます)。

```
             character_id             | name  | karma
--------------------------------------+-------+-------
 151ab517-d93e-4b46-90ef-70fd1419ef2a | Alice |     4
 1c756f44-cad1-4161-902e-db0a1d4290b2 | Bob   |     5
 50b2e2a8-7774-4623-9cc6-bf36e238a6e7 | Carol |    12
```

**第09行目** では、**character_id** を「**UUID 型**」として定義しています。


::: {.balloon .char-01 .face-02 .tone-yellow}
UUID は **文字列型** ( `TEXT` や `CHAR(36)` など) としても保持できますが、UUID 型を使用すると、UUID の値を128ビット (16バイト) で保持できます。文字列型で保持する場合に比べて、データやインデックスのサイズを抑えることができ、**比較や検索の処理の効率化** も期待できます。
:::


`DEFAULT GEN_RANDOM_UUID()` の指定により、`INSERT` 文で **character_id** の値の指定を省略すると、UUID v4 が自動的に生成され、割り当てられます。

- PostgreSQL 18 では、`GEN_RANDOM_UUID()` は拡張機能を追加することなく利用できる組み込み関数です。

::: prompts
- PostgreSQL に関する質問です。カラムに UUID を格納する場合、データ型として `CHAR(36)` 型よりも `UUID` 型を使用するほうがよいと聞きました。その理由について、データの保持形式、インデックスのサイズ、検索性能などの観点から詳しく解説してください。
:::

この例では、キャラクタのカルマ (業) を **karma** カラムに格納します。**第11行目** では、`INSERT` 文で **karma** の指定を省略したときに、<span class="masked">1から20までのランダムな整数値</span> が初期値として入るようにしています。

ゲームのルールに沿ってカルマの初期値を決める場合は、アプリケーション側で値を計算し、`INSERT` 文で明示的に指定する設計もあります。

::: {.balloon .char-01 .face-05 .tone-blue}
PostgreSQL 18 では、整数の範囲を引数として指定できる `RANDOM()` も利用できます。そのため、**第11行目** は以下のようにも記述できます。

```sql{.numberLines caption="整数範囲を引数に指定する方法" startFrom="11"}
karma INTEGER DEFAULT RANDOM(1, 20) -- デフォルト値：1～20の整数乱数
```
:::

#### 定着確認

- テーブル **documents** の **document_id** を UUID 型の主キーとして定義したい。レコードの追加時に値を省略すると、UUID v4 が自動的に生成されるようにしたい。`GEN_RANDOM_UUID()` を使用して、`CREATE TABLE` 文に記述する **document_id** のカラム定義を答えよ。
  - **答え**: <span class="masked">`document_id UUID DEFAULT GEN_RANDOM_UUID() PRIMARY KEY`</span>
- PostgreSQL 18 で、テーブル **players** の **karma** を `karma INTEGER DEFAULT RANDOM(3, 8)` と定義した。レコードの追加時に **karma** の値を省略すると、どの範囲の整数が格納されるか答えよ。
  - **答え**: <span class="masked">`3` 以上 `8` 以下の整数。`8` 未満ではないので注意すること。</span>

## CHECK制約

PostgreSQL では、レコードを挿入・更新する際に <span class="masked">格納しようとする値が、あらかじめ定義した条件を満たしているか</span> を **自動的に検査する仕組み** として **_CHECK制約_** が利用できます。これにより、データベース側でデータの整合性を維持し、定義した条件に反するデータが格納されることを防ぐことができます。

- **CHECK制約** を設定するには `CHECK (...)` を使用し、括弧の内部には真偽値 (＝[3値論理](lecture04.html#sqlの3値論理) 👉 `TRUE` / `FALSE` / `UNKNOWN` ) を返す「**条件式**」を記述します。
  - たとえば、`CREATE TABLE` 文で `level INTEGER CHECK (level < 100)` と定義すると、**level** カラムには <span class="masked">100 以上の値</span> が格納できなくなります。
  - 条件式の評価結果が `FALSE` の場合は、「制約違反」となりエラーが発生します (＝レコードの挿入や更新に失敗します)。

::: {.balloon .char-01 .face-01 .tone-pink}
条件式の評価結果が `TRUE` の場合だけでなく、`UNKNOWN` (＝真偽が確定しない場合) についても「**制約違反とは見なされないこと**」が罠なので注意してください。🚨<font color="deeppink">重要です。</font>
:::

- 「アプリ側のバリデーション (入力値の検証) 」と「DB 側の CHECK制約」では、それぞれで役割が異なります。アプリ側では利用者の入力ミスの検出や分かりやすいエラー表示を行ない、DB 側ではデータの整合性を維持します。**両者を適切に組み合わせることが重要**です。

**CHECK制約** では、単純な数値範囲のチェック (＝**level** は 1 以上 255 以下など) だけでなく、**同一レコード内の複数のカラム間の関係** についても条件を設定できます。たとえば、`CHECK (started_at < finished_at)` と指定することで、<span class="masked">「開始時刻は終了時刻より前でなければならない」という関係</span> を保証することができます。

- ただし、いずれかのカラムの値が `NULL` の場合は、条件式の評価結果が `UNKNOWN` となるため、制約違反にはなりません。

**CHECK制約** の設定例を以下に示します。まずは、実際に実行してみてください。

```sql{.numberLines caption="init-tables_05.sql テーブルの初期化（CHECK制約）"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

DROP TABLE IF EXISTS w09.users;

CREATE TABLE users (
  user_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(16) NOT NULL CHECK (name <> '') CHECK (name ~ '^[A-Za-z]*$'),
  zip_code CHAR(8) NOT NULL CHECK (zip_code ~ '^[0-9]{3}-[0-9]{4}$'),
  birthday DATE NOT NULL CHECK (birthday BETWEEN '1900-01-01' AND CURRENT_DATE),
  locale VARCHAR(5) NOT NULL CHECK (locale IN ('ja', 'en', 'de', 'ru')),
  created_at TIMESTAMP NOT NULL CHECK (
    created_at >= birthday AND
    created_at >= '2024-12-01'
  ),
  deleted_at TIMESTAMP CHECK (deleted_at > created_at)
);

INSERT INTO
  users (name, zip_code, birthday, locale, created_at)
VALUES
  (
    'Alice',
    '572-8572',
    '2001-03-12',
    'en',
    DATE_TRUNC('second', CURRENT_TIMESTAMP)
  );

SELECT
  *
FROM
  users;

ROLLBACK;
```

**第12行目** の **name** カラムでは、`CHECK (name <> '')` によって「空文字列」の格納を禁止しています。[第04回講義](lecture04.html#where句でよく利用する述語) で解説したように `<>` は <span class="masked">等しくない</span> を表す比較演算子となります。

さらに、`CHECK (name ~ '^[A-Za-z]*$')` によって、使用できる文字を英大文字・英小文字のアルファベットに限定しています (数字や記号、日本語などの使用を禁止しています)。ここで用いている `~` は、PostgreSQL における <span class="masked">正規表現マッチ演算子</span> です (正規表現については PG1 で [学習済み](https://takeshiwada1980.github.io/Programming1-2024/lecture27.html#正規表現) です)。

::: {.balloon .char-01 .face-05 .tone-blue}
**第12行目** において `CHECK (name ~ '^[A-Za-z]+$')` とすれば、`CHECK (name <> '')` は省略できます。

正規表現において `*` は直前の文字やパターンの「0回以上の繰り返し」、`+` は「1回以上の繰り返し」を意味します。
:::

::: prompts
- PostgreSQL における `'^[A-Za-z]*$'` という正規表現の意味を詳しく解説してください。
- PostgreSQL において `CHECK (name <> '') CHECK (name ~ '^[A-Za-z]*$')` は、`CHECK (name ~ '^[A-Za-z]+$')` で代替できると説明されました。意味が分かりません。丁寧に解説してください。
:::

---

**第13行目** の **zip_code** カラム (郵便番号カラム) では、`'^[0-9]{3}-[0-9]{4}$'` という正規表現を利用して、格納できる文字列を `NNN-NNNN` の形式 (`N` は半角数字) に限定しています。これにより、ハイフンのない郵便番号や <span class="masked">全角数字や漢数字を使用した郵便番号</span> が格納されることを防いでいます。

::: prompts
- PostgreSQL における `'^[0-9]{3}-[0-9]{4}$'` という正規表現の意味を詳しく解説してください。
:::

---

**第14行目** の **birthday** カラムでは、`birthday BETWEEN '1900-01-01' AND CURRENT_DATE` という条件により、**1900年1月1日以上、レコードの挿入・更新時点における現在日付以下の日付のみ** を誕生日として格納できるようにしています。

---

**第15行目** の **locale** カラムでは、利用者が選択できる言語コードを <span class="masked">`ja`、`en`、`de`、`ru` のいずれかに限定</span> しています。これにより、誤った言語コード (たとえば `jp` など) や、システムが対応していない言語コード (たとえば `bo` や `sux`) が格納されることを防いでいます。

::: prompts
- 言語コードの `bo` と `sux` について教えてください。これらに対応したシステムをつくろうとおもうのですが... 
:::

---

**第16〜19行目** では、**created_at** と **birthday** の時間的な前後関係や、**created_at** に格納できる日時の範囲に関する制約を設定しています。

具体的には、`created_at >= birthday` によって「**作成日時は誕生日の午前0時以降であること**」を保証し、さらに、`created_at >= '2024-12-01'` によって「**作成日時は2024年12月1日の午前0時 (システム運用開始日時を想定) 以降であること**」を保証しています。

::: {.balloon .char-01 .face-02 .tone-yellow}

```sql{.numberLines caption="CHECK制約の記述1"}
CHECK (created_at >= birthday AND created_at >= '2024-12-01')
```

のように **AND条件** で結合した CHECK制約は、

```sql{.numberLines caption="CHECK制約の記述2"}
CHECK (created_at >= birthday) CHECK (created_at >= '2024-12-01')
```

のように **複数の CHECK制約に分割して記述しても、許容されるデータの条件は同じ** になります。
:::

---

**第20行目** では、**created_at** と **deleted_at** の時間的な前後関係を保証するための制約を設定しています。具体的には、`deleted_at > created_at` によって「削除日時を設定する場合は、作成日時よりも後の日時でなければならない」という条件を強制しています。

::: {.balloon .char-01 .face-01 .tone-pink}

**deleted_at** には `NULL` が格納可能であることに注意してください。

そして `NULL > created_at` の評価結果は `UNKNOWN` であり、**CHECK制約の違反にはならないことに注意してください**。CHECK制約の違反となるのは、条件式の評価結果が `FALSE` の場合のみです。

この例では、まだ削除されていないレコードの **deleted_at** に `NULL` を格納することを想定しています。
:::

---

**第31行目** の `DATE_TRUNC` 関数については [第05回講義](lecture05.html#date_trunc関数を利用した時間軸に沿った集計処理) を参照してください。


:::: {.note .type-senior}
**中級者向け: PostgreSQL で格納可能な値を限定する3つの実装パターン**

PostgreSQL で、あるカラムに格納できる値を `admin`、`user`、`guest` の **いずれかに限定したい場合**、その実現方法には、いくつかの選択肢があります。

ひとつは、このセクションで扱ったように、CHECK制約で許容する値を列挙し、格納可能な値を限定する方法です。そのほかにも、`CREATE TYPE role AS ENUM ('admin', 'user', 'guest')` のように **専用の列挙型 (ENUM型) を定義する方法** や、**ロール情報を管理するマスタテーブルを用意し、外部キー制約によって参照先を限定する方法** (後述) などが挙げられます。

これらはいずれも実現可能な選択肢ですが、保守性や拡張性、運用コスト、アプリケーション側からの扱いやすさなどの観点で、それぞれにメリットとデメリットがあります。

::: prompts
- PostgreSQL において区分値を扱う際、「CHECK制約」「ENUM型」「マスタテーブル＋外部キー制約」による設計の違いを考察してください。特に、柔軟性・運用コスト・データの整合性・アプリケーション側からの扱いやすさの観点で比較してください。
:::

::::

#### 演習

- **init-tables_05.sql** に、CHECK制約に違反するレコードを挿入するような `INSERT` 文を記述し、実行するとどのような応答になるかを確認してください。

#### SQLドリル💻

- `ex-01_1.sql` 👉 次のようなカラムを持ったテーブル **w09.characters** を定義する `CREATE TABLE` 文を記述せよ。
  - **character_id**: 整数型とし、値を省略したときは、初期値を1000とする自動採番とすること。手動でも設定可能とすること。主キーとすること。
  - **public_id**: UUID型として、非NULL制約と一意性制約を設定すること。デフォルト値としてランダムな UUID v4 を設定すること。
  - **name**: 文字列型で、3文字以上16文字以内の英文字 (大文字・小文字) のみ使用可とすること。非NULL制約と一意性制約を設定すること。
  - **hair_color**: `#FFFFFF` や `#3333aa` のような形式のカラーコードのみが格納できる7文字の固定長文字列型とすること。非NULL制約を設定すること。
  - **hp_max**: 整数型で、値を 0 以上に限定すること。非NULL制約を設定すること。
  - **hp**:  整数型で、値を 0 以上かつ hp_max 以下に限定すること。非NULL制約を設定すること。
  - **blood_type**: 文字列型として、格納可能な値は `A`、`B`、`O`、`AB` のいずれかに限定すること。NULLを許可すること。
  - **height_cm**: 固定小数点数型とし、**50.0〜250.0** の範囲の値に限定すること。非NULL制約を設定すること。
  - **created_on**: 日付型として、格納できる値を 2025年12月1日 (データの登録開始日を想定) 以降、現在日以前にすること。非NULL制約を設定すること。
  - **deleted_on**: 日付型として、格納できる値を created_on 以降とすること (未来の日付も格納可能とすること)。NULLを許可すること。

テーブル定義後は、次の `INSERT` 文が **正常に処理されること** を確認すること。

```sql{.numberLines caption="ex-01_1（正常に処理されるべきINSERT処理）"}
INSERT INTO
  characters (character_id, name, hair_color, hp_max, hp, height_cm, created_on)
VALUES
  (1, 'TEST', '#000000', 512, 256, 200, '2025-12-01');

INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Alice', '#A1B2C3', 120, 100, 'A', 162.5, '2025-12-05'),
  ('Bob', '#3344FF', 150, 149, 'O', 175.0, '2025-12-07');
```

テーブル定義と正常な挿入を行う SQL に、次の `INSERT` 文を1つずつ追加して実行し、それぞれが **制約違反で失敗すること** を確認すること。

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 1）"}
-- 1. name の一意制約違反（すでに 'Alice' が存在すると仮定）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Alice', '#112233', 100, 80, 'A', 160.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 2）"}
-- 2. name が短すぎる（3文字未満で CHECK (name ~ '^[A-Za-z]{3,}$') に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Al', '#112233', 100, 80, 'A', 160.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 3）"}
-- 3. hair_color が「#」なしで正規表現に違反
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Charlie', '112233', 100, 80, 'B', 170.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 4）"}
-- 4. hp_max が負の値（CHECK (hp_max >= 0) に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('David', '#445566', -10, 0, 'O', 165.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 5）"}
-- 5. hp が負の値（CHECK (hp >= 0) に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Eve', '#778899', 100, -5, 'AB', 155.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 6）"}
-- 6. hp が hp_max を超えている（CHECK (hp_max >= hp) に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Frank', '#ABCDEF', 50, 60, 'A', 180.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 7）"}
-- 7. blood_type が候補外（IN ('A','B','O','AB') に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Grace', '#123456', 100, 50, 'C', 160.0, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 8）"}
-- 8. height_cm が範囲外（50〜250 から外れている）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Heidi', '#654321', 100, 80, 'B', 49.9, '2025-12-02');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 9）"}
-- 9. created_on が 2025-12-01 より前（CHECK (created_on >= '2025-12-01') に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on)
VALUES
  ('Ivan', '#00FF00', 100, 80, 'O', 170.0, '2025-11-30');
```

```sql{.numberLines caption="ex-01_1（失敗するべきINSERT処理 10）"}
-- 10. deleted_on が created_on より前（CHECK (deleted_on >= created_on) に違反）
INSERT INTO
  characters (name, hair_color, hp_max, hp, blood_type, height_cm, created_on, deleted_on)
VALUES
  ('Judy', '#FF00FF', 100, 80, 'AB', 165.0, '2025-12-02', '2025-12-01');
```

#### 定着確認

- **age** カラムが `age INTEGER CHECK (age >= 0)` のように定義されるとき、このカラムに `NULL` を挿入することは「できる」か「できない」か答えよ。
  - **答え**: <span class="masked">できる。`null >= 0`の評価結果は`UNKNOWN`であり、制約違反にはならない。</span>
- **level** カラムが `level INTEGER NOT NULL CHECK (level BETWEEN 0 AND 100)` のように定義されるとき、このカラムに格納可能な値は 1 以上 99 以下の整数値に制限される。この説明は「適切である」か「適切ではない」か答えよ。
  - **答え**: <span class="masked">適切ではない。`BETWEEN` は開始値と終了値を含む。</span>
- `CHECK (gender = 'male' OR gender = 'female')` は、`CHECK (gender = 'male') CHECK (gender = 'female')` と等価である。この説明は「適切である」か「適切ではない」か答えよ。
  - **答え**: <span class="masked">適切ではない (分解可能なのは `AND` の場合)。</span>

- **users** テーブルに携帯電話番号 (この例では `070`、`080`、`090` から始まる番号を想定) を保持する **mobile_phone** というカラムを作成したい。適切なデータ型とCHECK制約を答えよ。非NULL制約も設定すること。
  - **答え**: <span class="masked">`mobile_phone CHAR(13) NOT NULL
  CHECK (mobile_phone ~ '^0(90|80|70)-[0-9]{4}-[0-9]{4}$')` 正規表現に関する別解は多数あり。</span>

- **users** テーブルに「性別」を保持する **gender** というカラムを作成したい。このカラムには、NULL許容の文字列として `male`、`female`、`other` のいずれかを格納したい。適切なデータ型とCHECK制約を答えよ。
  - **答え**: <span class="masked">`gender VARCHAR(6) CHECK (gender IN ('male', 'female', 'other'))` 別解は多数あり。</span>

::: prompts
- PostgreSQL に関する質問です。テーブルの定義において `CHECK (gender IN ('male', 'female', 'other'))` という制約を設定するとき、データ型として `VARCHAR(6)` と `TEXT` のどちらを使用するのが適切でしょうか。`VARCHAR` 型にすると、挿入時に文字長チェックがはいりますが、`CHECK (...)` が設定されているので冗長であるようにも思います。また、今後、`non_binary` や `prefer_not_to_say` などの拡張があった場合に変更が必要そうです。一方で、`TEXT` にすると「性別に関する短い識別子を格納する」という設計意図がぼける気がします。
:::

### テーブルレベルのCHECK制約

**init-tables_05.sql** と同じ CHECK 条件は、カラム定義に併記する代わりに以下のようにまとめて書くこともできます。**from-teacher/09/init-tables_06.sql** を実行し、その結果を確認してください。

```sql{.numberLines caption="init-tables_06.sql（CHECK制約）抜粋" startFrom="10"}
CREATE TABLE users (
  user_id INTEGER GENERATED ALWAYS AS IDENTITY,
  name VARCHAR(16) NOT NULL,
  zip_code CHAR(8) NOT NULL,
  birthday DATE NOT NULL,
  locale VARCHAR(5) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  deleted_at TIMESTAMP,
  -- ▼ テーブルレベルの制約
  PRIMARY KEY (user_id),
  CHECK (name <> ''),
  CHECK (name ~ '^[A-Za-z]*$'),
  CHECK (zip_code ~ '^[0-9]{3}-[0-9]{4}$'),
  CHECK (birthday BETWEEN '1900-01-01' AND CURRENT_DATE),
  CHECK (locale IN ('ja', 'en', 'de', 'ru')),
  CHECK (created_at >= birthday),
  CHECK (created_at >= '2024-12-01'),
  CHECK (
    deleted_at > created_at OR
    deleted_at IS NULL
  )
);
```

### CHECK制約が検証されるタイミングと範囲

ここまでは、レコードの挿入 ( `INSERT` ) のタイミングで CHECK制約 が機能することを確認してきましたが、以下のように、**レコードの更新** ( `UPDATE` ) のタイミングでも CHECK制約 は機能します。

また、**第12行目** で **hp** カラムの定義で設定している `CHECK (hp_max >= hp)` は、**hp** の変更時だけでなく <span class="masked">hp_max を更新した際にも再評価</span> されます。つまり、どちらか一方の値を変更したときでも、常に「**hp_max** は **hp** 以上である」という条件が満たされているかどうかが検査される点に注意してください。

```sql{.numberLines caption="CHECK制約が検証されるタイミングと範囲"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

CREATE TABLE characters (
  character_id INTEGER PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  hp_max INTEGER NOT NULL CHECK (hp_max >= 0),
  hp INTEGER NOT NULL CHECK (hp >= 0) CHECK (hp_max >= hp)
);

INSERT INTO
  characters (character_id, name, hp_max, hp)
VALUES
  (1, 'Alice', 200, 180);

SELECT
  *
FROM
  characters;

SAVEPOINT before_update;

-- CHECK制約違反により失敗
UPDATE characters
SET
  hp_max = 100
WHERE
  character_id = 1;

ROLLBACK TO SAVEPOINT before_update;

SELECT
  *
FROM
  characters;

ROLLBACK;
```

**第28行目** からの `UPDATE` 文は「CHECK制約」に違反して失敗します。`ROLLBACK TO SAVEPOINT` で更新直前の状態に戻すと、その後の `SELECT` で **hp_max** が `200` のままであることを確認できます。

#### 定着確認

- 次のように定義されるテーブルにおいて、**hp** カラムで設定している `CHECK (hp_max >= hp)` は、**hp** カラムの更新時には検査されるが、**hp_max** カラムの更新時には検査されないので注意する必要がある。この説明は「適切である」か「適切ではない」かを答えよ。  
  ```sql{.numberLines caption="定着確認"}
CREATE TABLE characters (
    character_id INTEGER PRIMARY KEY,
    name VARCHAR(16) NOT NULL,
    hp_max INTEGER NOT NULL,
    hp INTEGER NOT NULL CHECK (hp_max >= hp)
);
```
  - **答え**: <span class="masked">適切ではない</span>

- 上記のテーブル定義は、次のように書き換えても同様に機能する。この説明は「適切である」か「適切ではない」かを答えよ。  
  ```sql{.numberLines caption="定着確認"}
CREATE TABLE characters (
    character_id INTEGER PRIMARY KEY,
    name VARCHAR(16) NOT NULL,
    hp_max INTEGER NOT NULL CHECK (hp_max >= hp),
    hp INTEGER NOT NULL
);
```
  - **答え**: <span class="masked">適切である。hp カラムの定義前にも CHECK で参照可能。</span>

- テーブル **events** では、開始日時を **started_at**、終了日時を **finished_at** に格納する。どちらも `TIMESTAMP NOT NULL` とし、終了日時は開始日時より後でなければならない。`CREATE TABLE` 文に記述するテーブルレベルの `CHECK` 制約を答えよ。
  - **答え**: <span class="masked">`CHECK (started_at < finished_at)`</span>
- テーブル **bookings** には、`capacity INTEGER NOT NULL` と `reserved INTEGER NOT NULL CHECK (reserved <= capacity)` の2つのカラムがある。**capacity** が `10`、**reserved** が `8` のレコードが1件ある。`UPDATE bookings SET capacity = 7;` を実行した後、**capacity** に格納されている値を答えよ。
  - **答え**: <span class="masked">`10`。更新後の値で `8 <= 7` を判定すると `FALSE` になるため、`UPDATE` は失敗する。</span>
- テーブル **price_ranges** には、`min_price INTEGER NOT NULL` と `max_price INTEGER NOT NULL` の2つのカラムがあり、`CHECK (min_price <= max_price)` が設定されている。**min_price** が `200`、**max_price** が `300` のレコードが 1 件ある。`UPDATE price_ranges SET min_price = 400, max_price = 500;` は「成功する」か「失敗する」か答えよ。
  - **答え**: <span class="masked">成功する。2 つのカラムを同じ `UPDATE` 文で変更すると、変更後の値の組み合わせで `400 <= 500` が検査される。</span>

## 外部キー制約 (FK制約)

**外部キー制約** (FK制約) は、あるカラムに格納する **`NULL` 以外の値** を、**参照先テーブルに実在する主キー (あるいは一意キー) の値に限定する** 仕組みです。参照先の指定を必須にする場合は、そのカラムに `NOT NULL` も設定します。外部キー制約を設定することで、関連づけられたテーブル同士の整合性が自動的に保証されるようになります。

たとえば、次のような **jobs** テーブルがあるとします。

**▼ jobsテーブル**

|<u>job_id</u>|name|attack_gain|defense_gain|magic_gain|
|:--:|:--|:--:|:--:|:--:|
|1|Fighter|+3|+5|-2|
|2|Monk|+4|0|-1|
|3|Ninja|+5|-1|0|
|4|Samurai|+3|+3|+2|
|5|Priest|0|-1|+4|
|6|Wizard|-1|-3|+5|

このとき、以下の **characters** テーブルの **job_id** (以下、**characters.job_id**) に格納できる値を、上記 **jobs** テーブルの **job_id** (主キー) に限定したい場合に「**外部キー制約**」を設定します。

**▼ charactersテーブル** 

|<u>character_id</u>|name|level|job_id|
|:--:|:--|:--:|:--:|
|1|Alice|42|5|
|2|Bob|33|2|
|3|Charlie|33|6|

この例では、外部キー制約と `NOT NULL` を組み合わせるので、**characters.job_id** には **jobs.job_id** に存在する値 (具体的には `1` から `6` のみ) を挿入・更新できます。これにより、`0` や `7` などの不正な **job_id** が保存されることを防げます。

---

たとえば、次のような論理ER図で示されるテーブル同士の関係 (＝**外部キー制約による参照関係**) は...

![img](figs/09/LER-01-1.png)

...以下のような、FK制約を含むテーブル定義 ( `CREATE TABLE` 文) で実装することができます。なお、**characters** テーブルを構成するカラムが、**jobs.job_id** と **users.user_id** を参照する関係上、<span class="masked">jobs テーブルと users テーブルを先に定義しておく必要</span> があります。

```sql{.numberLines caption="init-tables_07.sql（FK制約）"}
SET
  search_path TO w09;

START TRANSACTION;

DROP TABLE IF EXISTS w09.characters;

DROP TABLE IF EXISTS w09.users;

DROP TABLE IF EXISTS w09.jobs;

-- テーブル定義・作成
CREATE TABLE jobs (
  job_id INTEGER PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  attack_gain INTEGER NOT NULL,
  defense_gain INTEGER NOT NULL,
  magic_gain INTEGER NOT NULL
);

CREATE TABLE users (
  user_id INTEGER PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  email VARCHAR(32) NOT NULL
);

CREATE TABLE characters (
  character_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  level INTEGER NOT NULL,
  job_id INTEGER NOT NULL REFERENCES jobs (job_id), -- FK制約
  user_id INTEGER NOT NULL REFERENCES users (user_id) -- FK制約
);

-- レコード挿入
INSERT INTO
  jobs (job_id, name, attack_gain, defense_gain, magic_gain)
VALUES
  (1, 'Fighter', 3, 5, -2),
  (2, 'Monk', 4, 0, -1),
  (3, 'Ninja', 5, -1, 0),
  (4, 'Samurai', 3, 3, 2),
  (5, 'Priest', 0, -1, 4),
  (6, 'Wizard', -1, -3, 5);

INSERT INTO
  users (user_id, email, name)
VALUES
  (1, 'sarah.s@example.com', 'Sarah Smith'),
  (2, 'james.m@example.com', 'James Miller');

INSERT INTO
  characters (name, level, job_id, user_id)
VALUES
  ('Alice', 42, 5, 1),
  ('Bob', 33, 2, 2),
  ('Charlie', 33, 6, 1);

-- レコードの確認
SELECT
  *
FROM
  jobs;

SELECT
  *
FROM
  users;

SELECT
  *
FROM
  characters;

COMMIT;
```

**第31行目** と **第32行目** で「外部キー制約」を設定しています。これらの制約により、次のような動作が保証されます。

- **jobs.job_id** に存在しない値を、**characters.job_id** に挿入・更新することができなくなります。
- **users.user_id** に存在しない値を、**characters.user_id** に挿入・更新することができなくなります。
- **characters.job_id** で参照しているレコードを <span class="masked">jobs から削除できなくなります</span>。
- **characters.user_id** で参照しているレコードを <span class="masked">users から削除できなくなります</span>。

#### 演習

- **init-tables_07.sql** の **第55行目** を `('Alice', 42, 10, 1),` のように書き換えると、レコードの挿入に失敗することを確認してください (どのようなエラーメッセージが表示されるかを確認してください)。確認後、変更は元に戻しておいてください。
  - 同様に `('Alice', 42, 5, 10),` に書き換えたときについても確認してください。 
- **init-tables_07.sql** を一度正常に実行した後、`DROP TABLE IF EXISTS w09.characters;` と `DROP TABLE IF EXISTS w09.users;` の順番を入れ替えて再実行すると、`users` の削除に失敗することを確認してください (どのようなエラーメッセージが表示されるかを確認してください)。確認後、変更は元に戻しておいてください。
- **init-tables_07.sql** の最後に `DELETE FROM users WHERE user_id=1;` を追加すると処理に失敗することを確認してください。
- **init-tables_07.sql** の最後に `DELETE FROM jobs WHERE job_id=5;` を追加すると処理に失敗することを確認してください。

#### 定着確認

- 次に示すリレーショナルモデルを SQL の `CREATE` で実装したい。外部キー制約が適切に設定可能となるように、**users**、**characters**、**jobs** のテーブルを定義する適切な順番を答えよ。なお、`ALTER TABLE` による後付けの制約追加は考えないものとする。
  - **答え**: <span class="masked">users👉jobs👉characters。あるいは jobs👉users👉characters</span>

![img](figs/09/LER-01-1.png)

- テーブル **products** の **category_id** を整数型とし、テーブル **categories** の主キー **category_id** を参照する外部キーとして定義したい。すべての商品にカテゴリの指定を必須とする。`CREATE TABLE products` 文に記述する **category_id** のカラム定義を答えよ。
  - **答え**: <span class="masked">`category_id INTEGER NOT NULL REFERENCES categories (category_id)`</span>

- 🏅 応用情報技術者試験 平成 30 年度春期 午前 [問28](https://www.ap-siken.com/kakomon/30_haru/q28.html)

- 🏅 ITパスポート試験 平成 30 年度秋期 [問73](https://www.itpassportsiken.com/kakomon/30_aki/q73.html)

- 🏅 基本情報技術者試験 平成 29 年度春期 午後 [問3 設問2](https://www.fe-siken.com/kakomon/29_haru/pm03.html)

### ON DELETE CASCADE 指定

外部キー制約では、以下の **第31〜32行目** のように `ON DELETE CASCADE` を付与することで、**参照先 (親テーブル) のレコードが削除されたとき**、そのレコードを参照している <u>子テーブル側のレコードが自動的に削除されるように設定</u> することができます。

```sql{.numberLines caption="ON DELETE CASCADE 指定" startFrom="27"}
CREATE TABLE characters (
  character_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  level INTEGER NOT NULL,
  job_id INTEGER NOT NULL REFERENCES jobs (job_id) ON DELETE CASCADE, -- ◀ 注目
  user_id INTEGER NOT NULL REFERENCES users (user_id) ON DELETE CASCADE -- ◀ 注目
);
```

たとえば、jobs テーブルから `job_id = 5` のレコードが削除されると、それを参照している characters テーブルのレコード (Alice) も自動的に削除され、結果的に参照整合性が保証されます。

- `ON DELETE CASCADE` が逆に作用することはありません。つまり、**characters** テーブルのレコードを削除したとき、**jobs** や **users** のレコードが影響を受けること (削除されること) は一切ありません。
 
#### 演習

- **init-tables_07.sql** の **characters** の FK制約に `ON DELETE CASCADE` を指定してください。そのうえで...
  - `DELETE FROM jobs WHERE job_id=5` により、**characters** の `Alice` のレコードが自動削除されることを確認してください。
  - `DELETE FROM users WHERE user_id=2` により `Bob` のレコードが自動削除されることを実際に確認してください。
  - [実装例 (init-fk_01.sql)](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/09/init-fk_01.sql) 

### ON DELETE SET NULL 指定

外部キー制約では、以下の **第31〜32行目** のように `ON DELETE SET NULL` を付与することで、参照先 (親テーブル) のレコードが削除されたとき、その値を参照している子テーブル側の外部キーを <span class="masked">NULL に書き換える</span> ように設定することもできます。

参照先のレコードを削除した後も、参照が切れた状態で子テーブルのレコードを残したいときに用います。なお、`NULL` に書き換えるカラムに <span class="masked">非NULL制約</span> があると、書き換えが制約違反となり、親テーブルのレコードの削除は失敗します。

```sql{.numberLines caption="ON DELETE SET NULL 指定" startFrom="27"}
CREATE TABLE characters (
  character_id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR(16) NOT NULL,
  level INTEGER NOT NULL,
  job_id INTEGER REFERENCES jobs (job_id) ON DELETE SET NULL, -- ◀ 注目
  user_id INTEGER REFERENCES users (user_id) ON DELETE SET NULL -- ◀ 注目
);
```

たとえば、jobs テーブルから `job_id = 5` のレコードが削除された場合、これを参照している characters テーブルの **job_id** は `NULL` に更新されます。キャラクタ自体は残しつつ、「職業情報だけが失われた状態」を表現できるため、履歴保持や一時的な未所属状態のモデル化に適しています。

- `ON DELETE SET NULL` が逆に作用することはありません。つまり、**characters** テーブルのレコードを削除したり、`NULL` にしたとき、**jobs** や **users** が影響を受けることは一切ありません。

#### 演習

- **init-tables_07.sql** の **characters** の FK制約に `ON DELETE SET NULL` を指定 (同時に `NOT NULL` 制約解除) してください。そのうえで...
  - `DELETE FROM jobs WHERE job_id=5` により、**characters** の `Alice` のレコードの **job_id** カラムが `NULL` になることを確認してください。
  - `DELETE FROM users WHERE user_id=2` により `Bob` のレコードの **user_id** カラムが `NULL` になることを確認してください。
  - [実装例 (init-fk_02.sql)](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/09/init-fk_02.sql) 

#### 定着確認

- テーブル **books** の **publisher_id** には、テーブル **publishers** の主キー **publisher_id** を参照する外部キー制約が設定されている。参照先のレコードが削除されたときの動作を指定する `ON DELETE` 句は省略されている。**books** テーブルに **publisher_id** が `5` のレコードが存在するとき、`DELETE FROM publishers WHERE publisher_id = 5;` を実行すると「成功する」か「失敗する」か答えよ。
  - **答え**: <span class="masked">失敗する</span>
  - **解説**: <span class="masked">`ON DELETE` 句を省略した場合、デフォルトの動作は `NO ACTION` となります。参照元である books テーブルに、削除対象のレコードを参照しているレコードが存在するため、削除すると参照整合性が損なわれます。そのため、外部キー制約違反となり、削除は失敗します。</span>

- 🏅 応用情報技術者試験 令和 7 年度春期 午前 [問27](https://www.ap-siken.com/s/kakomon/07_haru/q27.html)

- 🏅 データベーススペシャリスト試験 令和 6 年度秋期 午後Ⅰ [問3 設問1 (3)](https://ipa.kinocode.jp/db/questions/db-2024-autumn-pm1-03) (発展。`SET NULL` と `RESTRICT`)

#### SQLドリル💻

- `ex-02_1.sql` 👉 次に示す「論理ER図」と「仕様」に基づく **w09** のテーブル群を定義する SQL文 を記述せよ。
  - 特に指示がない限り、非キーのカラムには「非NULL制約」を設定すること。FKカラムについては論理ER図の任意性と仕様に基づき「非NULL制約」の有無を適切に設定すること。
  - 論理ER図のなかで水色背景のカラムは主キーであることを意味する。
  
![img](figs/09/LER-ex-02-1.png)

- **仕様**
  - users.user_id, articles.article_id, comments.comment_id, categories.category_id: デフォルト値を自動採番 (開始値は 1001) とすること。また、手動でも値を設定できるようにすること。
  - users.name : 3文字以上を強制すること。
  - users.email : 一意性制約を付加すること。
  - *.created_at : デフォルト値として現在日時を設定すること。ただし、小数秒を 0 に揃えた値とすること。
  - *.updated_at : 〃
  - articles.created_at ≦ articles.updated_at とすること。
  - comments.created_at ≦ comments.updated_at とすること。
  - categories.name : 3文字以上を強制すること。一意性制約を付加すること。
  - 記事が削除されても、その記事に関連づいたコメントは<u>消えないように</u>すること。
  - カテゴリが削除されたら、そのカテゴリとの対応を article_categories から削除すること。ただし、そのカテゴリに属していた記事は<u>消えないように</u>すること。
  - ユーザが削除されると、そのユーザが作成した記事とコメントが<u>自動的に削除されるように</u>すること。

## 授業時間外学習の指示 (宿題)

🚨**本科目は「学修単位科目」であり、1回の講義あたり「4時間相当」の授業時間外学習が求められる科目です**🏃

- 次回の講義で「**小テスト❼**」を実施します。
  - 主に **SQLドリル**、**定着確認**、**演習** から出題します。

---

- この講義資料を再読・熟読し「不明な用語」や「理解が不十分な用語」があればインターネットや、ChatGPTなどの生成AIを利用して解決してください。また、興味関心を持ったトピックについて、ウェブ、生成AI、YouTube動画などを利用して知識を広げ、理解を深めてください。
  - 特に **プロンプト例** を示しているものについては、実際に生成AIにプロンプトを投げ、さらに対話を重ねることで、知識の幅を広げるだけでなく、理解をより深く確かなものにしてください。
- 講義資料内の「**演習**」や「**SQLドリル**」に再度取り組んでください。特に、**SQLドリル**💻 は、授業時間中に1回取り組むだけでは定着しないので注意してください。
