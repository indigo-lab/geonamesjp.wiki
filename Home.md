# Geonames.jp

![トップページ](wiki/img/Home.png)



# 用語集

| 用語       | 説明  |
| ----------|-------|
| 正式名 | 省略されていない地名。通常は一意。 |
| 省略名 | 省略されている地名だが、一意であるもの |
| 曖昧な短縮名 | 省略された結果、一意でなくなった地名 |
| リソースURI | 地名という概念そのものを指す URI |
| ドキュメントURI | 地名に関する説明文書を指す URI |

# URI

## リソース URI

> http://geonames.jp/resource/東京都世田谷区三軒茶屋


| Code          | Description  | Action |
| ------------- |------------- | ------- |
| 303 See Other | リソース URI は正式名を指す有効なものである | ドキュメント URI にリダイレクトされる |
| 307 Temporary Redirect | リソース URI は省略名を指すものである | 正式名のリソース URI にリダイレクトされる |
| 300 Multiple Choices | リソース URI は曖昧な省略名を指すものである | 対応する正式名のリストが文書として提示される |
| 404 Not found | リソース URI に該当する地名が存在しない | エラーメッセージが提示される |



## ドキュメント URI

> http://geonames.jp/resource/東京都世田谷区三軒茶屋/about


| Code          | Description  | Action |
| ------------- | ------------- | ------- |
| 200 OK | リソース URI は正式名を指す有効なものである | 文書が提示される |
| 307 Temporary Redirect | リソース URI は省略名を指すものである | 正式名のドキュメント URI にリダイレクトされる |
| 300 Multiple Choices | リソース URI は曖昧な省略名を指すものである | 対応する正式名のリストが文書として提示される |
| 404 Not found | リソース URI に該当する地名が存在しない | エラーメッセージが提示される |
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

