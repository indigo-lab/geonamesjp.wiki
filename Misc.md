
## Terms

| 用語       | 説明  |
| ----------|-------|
| 正式名 | 省略されていない地名。通常は一意。 |
| 省略名 | 省略されている地名だが、一意であるもの |
| 曖昧な省略名 | 省略された結果、一意でなくなった地名 |
| Resource URI | 地名のさす概念そのものを指す URI |
| Document URI | 地名に関する説明文書を指す URI |



## Resource URI

> http://geonames.jp/resource/東京都世田谷区三軒茶屋


| Code          | Description  | Action |
| ------------- |------------- | ------- |
| 303 See Other | Resource URI は正式名を指す有効なものである | Document URI にリダイレクトされる |
| 307 Temporary Redirect | Resource URI は省略名を指すものである | 正式名のResource URI にリダイレクトされる |
| 300 Multiple Choices | Resource URI は曖昧な省略名を指すものである | 対応する正式名のリストが文書として提示される |
| 404 Not found | Resouce URI に該当する地名が存在しない | エラーメッセージが提示される |



## Document URI

> http://geonames.jp/resource/東京都世田谷区三軒茶屋/about


| Code          | Description  | Action |
| ------------- | ------------- | ------- |
| 200 OK |  URI は正式名を指す有効なものである | 文書が提示される |
| 404 Not found | URI に該当する地名が存在しない | エラーメッセージが提示される |
| 415 Unsupported Media Type | Content negotiation の失敗 | エラーメッセージが提示される |

## Supported Content Types

* text/plain
* text/html
* text/xml
* text/turtle
* application/xml
* application/json
* application/rdf+xml
* application/ld+json

