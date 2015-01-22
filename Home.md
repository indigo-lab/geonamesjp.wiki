 [GeoNames.jp](http://geonames.jp/) の目的は日本の地名に永続的な URI を付与することです。

## 1. 設計方針
GeoNames.jp では地名に対して二種類の URI を用意します。ひとつは「地名のさす概念そのものの URI」です。もうひとつは「地名に関して説明した文書の URI」です。この文書では前者を Resource  URI 、後者を Document URI と呼びます。

なお、本家 GeoNames.org ではこの考え方を [Concept vs Document](https://geonames.wordpress.com/2006/10/21/semantic-web-concept-vs-document/) という用語で整理しており、以下のような形式の二種類の URI を付与しています。

1. <http://sws.geonames.org/2950159/>
2. <http://sws.geonames.org/2950159/about.rdf>

[1] は地名の指す概念そのものを指す URI、
[2] はそれに関するドキュメントの URI となっています。

GeoNames.jp ではこれに対応して以下のような URI を提供しています。

1. <http://geonames.jp/resource/東京都>
2. <http://geonames.jp/resource/東京都/about>


本家 GeoNames.org との違いは、URI に地名文字列がそのまま含まれていること、ドキュメント URI の接尾辞が about.rdf から about に変更されていることが挙げられます。

* 既存の日本語データに含まれる日本語地名を簡単に URI 化することを狙っています。ただし、表記ゆれ・省略名・曖昧さに対する対策が必要になります
* RDF に限らないデータ提供(JSON や CSV など)やコンテンツ提供 (HTML) を視野にいれた設計です。[Cool URIs don't change](http://www.w3.org/Provider/Style/URI.html)  の作法に従って拡張子を取り除いています。





## 2. Resource URI

GeoNames.jp では任意の日本語地名の接頭辞として **http://geonames.jp/resource/** を追加することで、
その地名を Resource URI として取り扱います。

* <http://geonames.jp/resource/東京都>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目>
* <http://geonames.jp/resource/世田谷区>
* <http://geonames.jp/resource/銀座>
* <http://geonames.jp/resource/アメリカ>

これらの URI には Web ブラウザやクローラー、各種の HTTP Client などで
実際にリクエストを送信することが可能です。
GeoNames.jp は指定された地名と既知の地名リストを照合することで、
以下のような [HTTP Status Code](http://ja.wikipedia.org/wiki/HTTP%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89) を返します。

### 303 See Other (正式名)

GeoNames.jp では、都道府県からはじまる省略のない地名を **正式名** として取扱います。
たとえば以下のような地名が該当します。

* <http://geonames.jp/resource/東京都>
* <http://geonames.jp/resource/東京都世田谷区>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目>

指定された地名が正式地名リストに含まれている場合には、**HTTP Status Code 303 See Other** が返されます。

また HTTP Response Header の Location フィールドにそれぞれ以下のような URI が設定されており、
リクエストのリダイレクトが行われます。リダイレクト先は
 Document URI (後述) となっています。

* <http://geonames.jp/resource/東京都/about>
* <http://geonames.jp/resource/東京都世田谷区/about>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋/about>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目/about>

このリダイレクトは本家 [GeoNames.org](http://www.geonames.org/ontology/documentation.html) の挙動を踏襲したものです。

### 307 Temporary Redirect (省略名)

都道府県名や市区町村名など、地名の一部分を省略して表記するというのはよくあることです。
GeoNames.jp は **省略名** とそれに対応する正式名のリストを持っています。

たとえば東京都世田谷区の三軒茶屋、という地名については以下のような省略地名が登録されています。

* <http://geonames.jp/resource/三軒茶屋>
* <http://geonames.jp/resource/世田谷区三軒茶屋>
* <http://geonames.jp/resource/東京都三軒茶屋>

これらの省略名に対するリクエストがあった場合、
対応する正式名がただひとつ存在する場合には **HTTP Status Code 307 Temporary Redirect** が返されます。

また HTTP Response Header の Location フィールドには以下のような **正式名** が設定されており、
リクエストのリダイレクトが行われます。

* <http://geonames.jp/resource/東京都世田谷区三軒茶屋>


### 300 Multiple Choices (曖昧な省略名)

省略名に対するリクエストがあった場合、
対応する正式名が複数存在する場合を考えます。

たとえば「府中市」という地名は日本に二つあります。

* <http://geonames.jp/resource/広島県府中市>
* <http://geonames.jp/resource/東京都府中市>

以下の URI ではどちらの府中市を指すのかが曖昧です。

* <http://geonames.jp/resource/府中市>

このような **曖昧な省略名** に対しては、** HTTP Status Code 300 Multiple Choices** が返されます。
複数のページにリダイレクトすることはできないので、
レスポンスボディに候補の URI リストが提示されます。

URI リストのフォーマットは Content Negotiation によって決定されます（通常の Web ブラウザでアクセスした場合には text/html が表示されるのが一般的です）。
サポートしている Content Type は以下の通りです。

* text/plain
* text/html
* text/xml
* text/turtle
* application/xml
* application/json
* application/rdf+xml
* application/ld+json


### 404 Not Found (未登録)

リクエストされた地名が地名リストに存在しない場合には **HTTP Status Code 404 Not Found ** が返ります。

* <http://geonames.jp/resource/アメリカ>
* <http://geonames.jp/resource/Tokyo>



## 3. Document URI

GeoNames.jp では正式名の URI の末尾に **/about** を追加することで、
地名に関するドキュメントやデータを出力します。

* <http://geonames.jp/resource/東京都/about>
* <http://geonames.jp/resource/東京都世田谷区/about>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋/about>
* <http://geonames.jp/resource/東京都世田谷区三軒茶屋一丁目/about>

これらのドキュメント URI は Accept ヘッダを使用した Content Negotiation に対応しています。
サポートしている Content Type は以下の通りです。

* text/plain
* text/html
* text/xml
* text/turtle
* application/xml
* application/json
* application/rdf+xml
* application/ld+json

## 4. Ontology

GeoNames.jp の出力する RDF は、 [GeoNames.org のオントロジー](http://www.geonames.org/ontology/documentation.html) を踏襲したものになります。
独自の語彙などは定義していません。

ToDo : マッピングの実例解説








