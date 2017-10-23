## Process

1. **作成された商品の情報を取得**
    * 今日の商品テーブルにあって前日の商品テーブルに無い商品を取得
2. **削除された商品の情報を取得**
    * 前日の商品テーブルにあって今日の商品テーブルに無い商品を取得
3. **DBの商品テーブルを比較用テーブルにコピー**
    * 集計が終わったら前日の商品情報を削除する
    * 翌日の集計で比較するために、今日のテーブルをコピーする

## DataBase

**date_total**  
日付と、その日に作成・削除された商品の合計数  
`
CREATE TABLE date_total(
  id serial PRIMARY KEY,
  date date,
  created_total integer,
  deleted_total integer
);
`

**created_item**  
作成された商品の情報  
`
CREATE TABLE created_item(
  id integer NOT NULL,
  date_id integer,
  title varchar(100),
  note varchar(500),
  price integer,
  image bytea
);
`

**deleted_item**  
削除された商品の情報  
構成は created_item と同じ

**pre_item**  
前日の item テーブルを保存しておくためのテーブル  
`
CREATE TABLE pre_item(
  id integer NOT NULL,
  title varchar(100),
  note varchar(500),
  price integer,
  image bytea
);
`