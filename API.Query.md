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

## 実行例

* <http://geonames.jp/api/v1/query/三軒茶屋1>

一件にヒットする事例です。Status Code 200 とともに以下のテキストが返ります。

    http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目


* <http://geonames.jp/api/v1/query/伊達市>


複数にヒットする事例です。Status Code 300 とともに以下のテキストが返ります。

    http://geonames.jp/resource/北海道伊達市 http://geonames.jp/resource/福島県伊達市


* <http://geonames.jp/api/v1/query/アメリカ>

ヒットしない事例です。Status Code 404 とともに以下のテキストが返ります。

    http://geonames.jp/resource/


## Tips

* ToDo