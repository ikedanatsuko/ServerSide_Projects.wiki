# SpringBoot_Totalization_Batch 設計資料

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
<table>
  <tr>
    <td>id</td>
    <td>serial</td>
    <td>PRIMARY KEY</td>
  </tr>
  <tr>
    <td>date</td>
    <td>date</td>
  </tr>
  <tr>
    <td>created_total</td>
    <td>integer</td>
  </tr>
  <tr>
    <td>deleted_total</td>
    <td>integer</td>
  </tr>
</table>

**created_item**  
作成された商品の情報
<table>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>NOT NULL</td>
  </tr>
  <tr>
    <td>date_id</td>
    <td>integer</td>
  </tr>
  <tr>
    <td>title</td>
    <td>varchar(100)</td>
  </tr>
  <tr>
    <td>note</td>
    <td>verchar(500)</td>
  </tr>
  <tr>
    <td>price</td>
    <td>integer</td>
  </tr>
  <tr>
    <td>image</td>
    <td>bytea</td>
  </tr>
</table>

**deleted_item**  
削除された商品の情報  
構成は created_item と同じ

**pre_item**  
前日の item テーブルを保存しておくためのテーブル
<table>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>NOT NULL</td>
  </tr>
  <tr>
    <td>title</td>
    <td>varchar(100)</td>
  </tr>
  <tr>
    <td>note</td>
    <td>verchar(500)</td>
  </tr>
  <tr>
    <td>price</td>
    <td>integer</td>
  </tr>
  <tr>
    <td>image</td>
    <td>bytea</td>
  </tr>
</table>