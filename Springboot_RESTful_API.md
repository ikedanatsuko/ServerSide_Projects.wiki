<h2>Parameters</h2>
<table>
  <tr>
    <td>text</td>
    <td>title</td>
    <td>商品タイトル</td>
  </tr>
  <tr>
    <td>text</td>
    <td>note</td>
    <td>説明文</td>
  </tr>
  <tr>
    <td>int</td>
    <td>price</td>
    <td>価格</td>
  </tr>
  <tr>
    <td>text</td>
    <td>image</td>
    <td>
      request: 商品画像データ（Base64エンコード文字列）<br>
      response: 商品画像URL
    </td>
  </tr>
</table>

<h2>Schema</h2>

<h4>/api/items</h4>
<table>
  <tr>
    <td>GET</td>
    <td></td>
    <td>Itemの一覧取得</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>title</td>
    <td>タイトルで商品検索（部分一致）</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>note</td>
    <td>説明文で商品検索（部分一致）</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>price</td>
    <td>価格で商品検索（完全一致）</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>title(必須)/note/price/image</td>
    <td>商品を生成</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td></td>
    <td>商品の一括削除</td>
  </tr>
</table>

<h4>/api/items/:id</h4>
<table>
  <tr>
    <td>GET</td>
    <td></td>
    <td>商品を取得</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>title(必須)/note/price/image</td>
    <td>商品の更新（要素全て入れ替え）</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td></td>
    <td>商品の削除</td>
  </tr>
</table>

<h4>/api/items/:id/:param</h4>
<table>
  <tr>
    <td>GET</td>
    <td></td>
    <td>商品の要素を取得</td>
  </tr>
</table>


<h2>Response example</h2>

<h4>商品取得</h4>
<table>
  <tr>
    <td>Request</td>
    <td>GET /api/items/3</td>
  </tr>
  <tr>
    <td>Response header</td>
    <td>
      Status: 200 OK
    </td>
  <tr>
    <td>Response</td>
    <td>{"id": 3,<br>
      "title": "トートバッグ",<br>
      "note": "大きめサイズ",<br>
      "price": 1000,<br>
      "image": http://example.net/image/3 }</td>
  </tr>
</table>

<h4>商品取得（複数）</h4>
<table>
  <tr>
    <td>Request</td>
    <td>GET /api/items?price=1000</td>
  </tr>
  <tr>
    <td>Response header</td>
    <td>
      Status: 200 OK
    </td>
  <tr>
  <tr>
    <td>Response</td>
    <td>
      {{"id": 1,<br>
      "title": "Tシャツ",<br>
      "note": "サイズS、古着",<br>
      "price": 1000,<br>
      "image": null },<br>
      {"id": 3,<br>
      "title": "トートバッグ",<br>
      "note": "大きめサイズ",<br>
      "price": 1000,<br>
      "image": http://example.net/image/3 }</td>
  </tr>
</table>

<h4>商品作成</h4>
<table>
  <tr>
    <td>Request</td>
    <td>POST /api/items</td>
  </tr>
  <tr>
    <td>Input</td>
    <td>{"title": "ウエストポーチ"}</td>
  </tr>
  <tr>
    <td>Response header</td>
    <td>
      Status: 201 Created<br>
      Location: http://localhost/api/items/5
    </td>
  </tr>
  <tr>
    <td>Response</td>
    <td>{"id": 5,<br>
      "title": "ウエストポーチ",<br>
      "note": null,<br>
      "price": 0,<br>
      "image": null}</td>
  </tr>
</table>

<h4>商品更新</h4>
<table>
  <tr>
    <td>Request</td>
    <td>POST /api/items/5</td>
  </tr>
  <tr>
    <td>Input</td>
    <td>
      {"title": "ウエストポーチ",<br>
      "price": 1500}
    </td>
  </tr>
  <tr>
    <td>Response header</td>
    <td>
      Status: 200 OK
    </td>
  </tr>
  <tr>
    <td>Response</td>
    <td>{"id": 5,<br>
      "title": "ウエストポーチ",<br>
      "note": null,<br>
      "price": 1500,<br>
      "image": http://example.net/image/5 }</td>
  </tr>
</table>


<h2>Error</h2>

<h4>エラー時のレスポンス</h4>
<table>
  <tr>
    <td>Validation</td>
    <td>
      {"error1": error_message,<br>
      "error2": error_message, ...}
    </td>
  </tr>
  <tr>
    <td>Exception</td>
    <td>
      {"message": error_message,<br>
      "type": exception_type}
    </td>
  </tr>
</table>