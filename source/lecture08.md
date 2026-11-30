---
var:
  header-title: "2026-4I データベース工学 第08回 講義資料"
  header-date: "2026年11月25日 (水) 1時限 後期中間試験"
---

# 第08回 4I-データベース工学

## 連絡

- 試験問題と解答例は、Teams にアップしています。

### 後期中間成績について

シラバス記載のように「試験**45\%**、小テスト**35\%**、課題**20\%**の割合で総合して評価」します。

具体的には、以下を合計し、小数点第1位を四捨五入して整数値としたものを「後期中間成績」とします (個人成績通知の発行は12月中旬です)。ただし、欠課時数が **10時間超** の場合は、これらに関わらず 0点 となります。

1. **_試験_** : 後期中間試験 (100点満点) を **45点換算** (小数点第3位を四捨五入)。
2. **_小テスト_** : 小テスト①～⑥の合計点 (60満点) を **35点換算** (小数点第3位を四捨五入)。
3. **_課題_** : 課題1 (20点満点) を **20点換算** (小数点第3位を四捨五入)。

後期中間試験は、[第07回講義](lecture07.html#出題内容と範囲) の「出題内容と範囲」に示したように、基本的に「定着確認」および「SQLドリル」から出題しています。

## 問題1 の解説

「問題1」の解説と補足です。

### (02)

代表的な DBMS (製品名) については把握しておいてください。[第01回講義](lecture01.html#主要なrdbms)で紹介したように「MySQL」「Microsoft SQL Server」「SQLite」「Microsoft Access」「MariaDB」はリレーショナル型のデータベース管理システム、「MongoDB」はドキュメント指向のデータベース管理システムとなります。

一方で「Prisma」「Drizzle」は [第03回講義](lecture03.html#演習-授業時間外学習)TypeScript用の ORM ライブラリ、「SQLAlchemy」は **知能情報実験実習 (IoT)** で使用したようにPython用の ORM ライブラリの名称です。「Pandas」は Python 用のデータ分析ライブラリです。

### (08)

「ページネーション」もしくは「ページング処理」が正答です。

### (10)・(11)

オプショナリティ (Optionality) は「任意**性**」、カーディナリティ (Cardinality) は「多重**度**」と呼ばれるので注意してください。

### (20)

`DATE_PART('year',CURRENT_DATE)` もしくは `DATE_PART('year',LOCALTIMESTAMP)` が正答です。次の SQL で動作を確認できます。

```sql{.numberLines caption="現在日時の「年」の取得"}
SELECT
  DATE_PART('year', LOCALTIMESTAMP);

SELECT
  DATE_PART('year', CURRENT_DATE);
```

## 問題2 の解説

「問題2」の解説と補足です。

### (23)

一般に `-a` のような1文字のオプションを「**ショートオプション**」や「ショートフラグ」と呼びます。また、`--all` のようなオプションを「**ロングオプション**」や「ロングフラグ」と呼びます。

なお、`-all` や `--a` といった形式は通常サポートされておらず、多くの場合エラーとなります。使用する際は、それぞれの書式が明確に区別されている点に注意してください。

### (25)

Dockerコンテナのカスタマイズや、APIキー (アクセストークン) の設定・管理には、**環境変数** (Environment Variables) を利用するケースが多くあります。Linux および Windows における環境変数の確認方法、設定方法 (編集方法) は、実務上の必須知識となるので、あいまいな人は、再度、学び直しておいてください。

なお、環境変数に機密情報を格納する際はログ出力や履歴 (history) に残さない運用にも注意してください。

## 問題4 の解説

「問題4」の解説と補足です。

### 非正規形

「問題4」では、次のような非正規形のテーブル (**books**) が与えられています。

**books** テーブル

|<u>id</u>|title|author1|author2|author3|price|publisher_name|publisher_tel|
|:--:|:--|:--:|:--:|:--:|:--:|:--:|:--:|
|1|Modern COBOL|Alice|Steve||2000|Hoge Inc.|9696|
|2|New Fortran|Dave|||3800|Piyo Inc.|0120|
|3|Advanced C#|Ellen|Carol||2500|Hoge Inc.|9696|
|4|Hello Pascal|Bob|Alice|Dave|4800|Piyo Inc.|0120|

この books テーブルにおいて、「本」を基準と考えて「**1対多**」または「**多対多**」の関係にある情報を別テーブルに分解していきます。

- 本を基準として考えるとき、「本」と「タイトル」のように「**1対1**」の関係にあるものは、別テーブルに分解する必要はありません。

<u>慣れるまでは (＝問題4が完答できなかった学生は) 丁寧に「第1正規化」から「第3正規化」まで手順を踏むこと</u> をお勧めします。また、慣れてきたら脳内で以下のような論理ER図を描いて、一気に第3正規形のテーブルが構成できるようになります。

![img](figs/08/LER-ex4.png)

### 第1正規形

問題文で与えられている非正規形の **books** テーブルから <span class="masked">列方向の繰り返し</span> を排除すると、次のような第1正規形 (1NF) となります。ここでは **author_id** カラムを新たに追加し、**id** と **author_id** を **複合主キー** としています。  

**books** テーブル

|<u>id</u>|title|<u>author_id</u>|author|author_order|price|publisher_name|publisher_tel|
|:--:|:--|:--:|:--:|:--:|:--:|:--:|:--:|
|1|Modern COBOL|1|Alice|1|2000|Hoge Inc.|9696|
|1|Modern COBOL|2|Steve|2|2000|Hoge Inc.|9696|
|2|New Fortran|3|Dave|1|3800|Piyo Inc.|0120|
|3|Advanced C#|4|Ellen|1|2500|Hoge Inc.|9696|
|3|Advanced C#|5|Carol|2|2500|Hoge Inc.|9696|
|4|Hello Pascal|6|Bob|1|4800|Piyo Inc.|0120|
|4|Hello Pascal|1|Alice|2|4800|Piyo Inc.|0120|
|4|Hello Pascal|3|Dave|3|4800|Piyo Inc.|0120|

現状では、**title** と **price**、**publisher_name**、**publisher_tel** が、**id** (＝複合主キーの一部) に <span class="masked">部分関数従属</span> しています。また、**author** は、**author_id** (＝複合主キーの一部) に **部分関数従属** しています。

- [部分関数従属とは](lecture07.html#部分関数従属と完全関数従属)(第07回講義)

### 第2正規形

第1正規形について、<u>複合主キーの一部に対する部分関数従属を排除</u> するようにテーブルを分解すると、次のような第2正規形 (2NF) となります。

- books テーブルの **id** を **book_id** に変更しています。
- authors テーブルを作成しました。
- book_authors テーブルを作成しました。

**books** テーブル

|<u>book_id</u>|title|price|publisher_name|publisher_tel|
|:--:|:--|:--:|:--:|:--:|
|1|Modern COBOL|2000|Hoge Inc.|9696|
|2|New Fortran|3800|Piyo Inc.|0120|
|3|Advanced C#|2500|Hoge Inc.|9696|
|4|Hello Pascal|4800|Piyo Inc.|0120|

**authors** テーブル

|<u>author_id</u>|name|
|:--:|:--|
|1|Alice|
|2|Steve|
|3|Dave|
|4|Ellen|
|5|Carol|
|6|Bob|

**book_authors** テーブル

|<u>book_id</u>|<u>author_id</u>|author_order|
|:--:|:--:|:--:|
|1|1|1|
|1|2|2|
|2|3|1|
|3|4|1|
|3|5|2|
|4|6|1|
|4|1|2|
|4|3|3|

現状では、books テーブルにおいて、**publisher_tel** が <span class="masked">推移的関数従属</span> になっています。つまり、$\{$ **book_id** $\} \rightarrow \{$ **publisher_name** $\} \rightarrow \{$ **publisher_tel** $\}$ のような関係となっています。

- [推移的関数従属とは](lecture07.html#推移的関数従属)(第07回講義)

### 第3正規形

第2正規形について、<u>非キー属性同士の推移的関数従属を排除</u> すると、次のような第3正規形 (3NF) となります。

**publishers** テーブル

|<u>publisher_id</u>|name|tel|
|:--:|:--:|:--:|
|1|Hoge Inc.|9696|
|2|Piyo Inc.|0120|

**books** テーブル

|<u>book_id</u>|title|price|publisher_id|
|:--:|:--|:--:|:--:|
|1|Modern COBOL|2000|1|
|2|New Fortran|3800|2|
|3|Advanced C#|2500|1|
|4|Hello Pascal|4800|2|

**authors** テーブル

|<u>author_id</u>|name|
|:--:|:--|
|1|Alice|
|2|Steve|
|3|Dave|
|4|Ellen|
|5|Carol|
|6|Bob|

**book_authors** テーブル

|<u>book_id</u>|<u>author_id</u>|author_order|
|:--:|:--:|:--:|
|1|1|1|
|1|2|2|
|2|3|1|
|3|4|1|
|3|5|2|
|4|6|1|
|4|1|2|
|4|3|3|

## 問題5 の解説

[第07回講義の「出題内容と範囲」](lecture07.html#出題内容と範囲) でお知らせしたとおり、問題5は、これまでの **SQLドリル** をもとに出題しました。ドリルで練習したSQLを、試験のテーブルや条件に合わせて書き換えたり、いくつかのドリルで使った書き方を組み合わせたりすれば解ける問題です。

解けなかった小問については、対応するSQLドリルを、解答例を見ずにもう一度解いてみてください。どの書き方が試験問題のどの条件に対応するかも確認しておいてください。

- 解答例を実行するときは、SQL演習環境で [setup.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/setup.sql) を実行し、試験で使用した **exam1.users** テーブルを用意してください。なお、このSQLは既存の **exam1** スキーマを削除して作り直します。
- (32)・(33) の解答例は、実行結果を確認したあとに `ROLLBACK` で変更を取り消します。

### (28)

- `DATE_PART` で日付から「年」や「月」を取り出すところは、第03回講義のSQLドリルで練習しました。[ex-08_1・ex-08_2](lecture03.html#sqlドリル-7)
- `ORDER BY` には、誕生月の昇順、誕生年の降順、氏名の昇順を指定します。複数のソートキーを指定する書き方と、`NULLS FIRST` で `NULL` を先頭に置く書き方を組み合わせるとよいです。[第04回 ex-01_1](lecture04.html#sqlドリル)・[ex-02_1](lecture04.html#sqlドリル-1)
- **解答例** [p-28.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-28.sql)

### (29)

- 残業時間の値に「時間」を付けるところは、第03回講義のSQLドリルで、数値と文字列を連結したときと同じです。[ex-04_1](lecture03.html#sqlドリル-3)
- 残業時間が `NULL` のときは「未記録」と表示します。ここでは、`COALESCE` の第1引数に連結した結果、第2引数に「未記録」を指定するとよいです。[第03回 ex-06_1](lecture03.html#sqlドリル-5)
- **解答例** [p-29.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-29.sql)

### (30)

- 第03回講義の `ex-05_1` では、職の種類に応じて「前衛」と「後衛」に分類しました。この問題でも、別解で使ったように、`IN` で複数の部署名をまとめて指定できます。[ex-05_1・ex-05_2](lecture03.html#sqlドリル-4)
- 分類先は「A班」「B班」「未割当」の3つです。`ex-05_2` と同じように、`CASE` 式に2つの `WHEN` を記述し、残りを `ELSE` で扱います。
- **解答例** [p-30.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-30.sql)

### (31)

- 条件で対象を絞り、合計・平均・人数を求める書き方は、第05回講義のSQLドリルで練習しました。平均を小数第1位まで表示するには、`ROUND` の第2引数に `1` を指定します。[ex-03_3・ex-03_4](lecture05.html#sqlドリル-6)
- 問題文の `WHERE ot_hours IS NOT NULL` によって、`COUNT(*)` で数えるのは残業時間が記録されている行です。残業時間が0時間の行も含まれます。
- `ex-03_5` では、集計して得られた最大値と最小値の差を求めました。ここでは、残業時間の合計から「記録人数×20時間」を引きます。[第05回 ex-03_5](lecture05.html#sqlドリル-7)
- **解答例** [p-31.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-31.sql)

### (32)

- 第04回講義のSQLドリルでも、挿入先のカラムを **name**、**id** の順に指定し、ほかのカラムの指定を省略して、1つの `INSERT` 文で2件のレコードを挿入しました。カラムの指定順と、`VALUES` に記述する値の順番が対応していることを確認してください。[ex-06_2](lecture04.html#sqlドリル-5)
- **解答例** [p-32.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-32.sql)

### (33)

- 条件に該当するレコードを `WHERE` で絞り込み、`SET` でカラムの現在値に加算する書き方は、第05回講義のSQLドリルと同じです。[ex-02_3](lecture05.html#sqlドリル-3)
- 更新と同じSQL文で更新後の値を取得するには、文末に `RETURNING` を記述します。この書き方は、第05回講義の補足と、そのあとの定着確認で扱いました。[補足「RETURNING 句」](lecture05.html#補足-returning-句)
- **解答例** [p-33.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-33.sql)

### (34)

- 部署ごとの人数に加えて全体の人数を求めるには、`ROLLUP` を使用します。全体の行に「Total」というラベルを付けるには、`GROUPING` で全体の行を判定します。[第05回 ex-04_4](lecture05.html#sqlドリル-10)
- 部署が `NULL` のグループを「Unassigned」と表示するところは、ギルドの無所属グループに名前を付けたときと同じです。`COALESCE` を使用します。[第05回 ex-04_1](lecture05.html#sqlドリル-8)
- グループの人数で絞り込むには、`HAVING` 句で `COUNT(*)` を使います。この問題では、2人以上の部署に加えて、未所属と全体の行も残すように条件を指定します。[第05回 ex-05_1](lecture05.html#sqlドリル-13)
- **解答例** [p-34.sql](https://github.com/TakeshiWada1980/DB-2026-PostgreSQL/blob/main/from-teacher/08/p-34.sql)


