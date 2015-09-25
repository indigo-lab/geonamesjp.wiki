GeoNames.jp の Query API は住所文字列を GeoNames.jp の URI に名寄せするためのシンプルな API です。
Excel の WEBSERVICE 関数 や javascript など、任意の環境からの利用が可能です。

## 入力仕様

以下のような URL に GET でアクセスすることで実行されます

    http://geonames.jp/api/v1/query/{YOUR_ADDRESS_STRING}

* GET のみを受け付けます
* 特別なクエリーパラメータや HTTP リクエストヘッダの指定は不要です
* クエリーパラメータの指定は無視されます
* 認証は不要です
* rate limit は特に設定していません


## 出力仕様

名寄せの結果に応じて、以下のようなレスポンスが得られます。


Status  | Status Code | Response Body
------- | ------------ | ----
ヒット(一件) | 200 OK       | URL 
ヒット(複数) | 300 Multiple Choices | スペースで区切られた複数の URL
ヒットしない  | 404 Not Found | <http://geonames.jp/resource/> (固定値)

* Content Type は **text/plain;charset=UTF-8** で固定です。

## 実行例

### example 200

一件にヒットする事例です。Status Code 200 とともにテキストが返ります。

**Query** <http://geonames.jp/api/v1/query/三軒茶屋1>

    http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目

* 都道府県郡市区町村名など上位で省略されているものが補完されます
* 丁目番号として認識できる数字が付与されている場合には、○○丁目 のように展開されます
* 大字・町丁目以下の地名・番号については取り除かれます



### example 300

複数にヒットする事例です。Status Code 300 とともにテキストが返ります。

**Query** <http://geonames.jp/api/v1/query/伊達市>

    http://geonames.jp/resource/北海道伊達市 http://geonames.jp/resource/福島県伊達市


### example 404

ヒットしない事例です。Status Code 404 とともにテキストが返ります。

**Query** <http://geonames.jp/api/v1/query/アメリカ>
    
    http://geonames.jp/resource/




## FAQ

### Q. 実在する地名でクエリーを実行したのに 404 エラーが返る

実在の地名であっても、 GeoNames.jp の提供範囲外の地名の場合には 404 エラーとなります。
GeoNames.jp の提供範囲については <https://github.com/indigo-lab/geonamesjp/wiki/FAQ> をご覧ください。

### Q. Status Code 300 で大量の地名が返ってくる

たとえば以下のようなクエリーを実行すると、100件弱の URL が返ってきます。
これは実際に日本中に **八幡町** という地名が存在し、GeoNames.jp に収録されているからです。

* <http://geonames.jp/api/v1/query/八幡町>

より絞り込まれたクエリー結果を得るためには、以下のように市区町村名や都道府県名を補完するのが効果的です。

* <http://geonames.jp/api/v1/query/北海道函館市八幡町>
* <http://geonames.jp/api/v1/query/函館市八幡町>
* <http://geonames.jp/api/v1/query/北海道八幡町>





