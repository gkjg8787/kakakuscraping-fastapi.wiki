## URL
### 目次
- [対応するドメイン](#対応するドメイン)
- [アイテム更新に対応するURL](#アイテム更新に対応するURL)
- [対応するサイトの更新履歴](#対応するサイトの更新履歴)

### 対応するドメイン

|サイト名|ドメイン|
|----|----|
|駿河屋|`www.suruga-ya.jp`|
|ネットオフ|`www.netoff.co.jp`|
|ブックオフ|`shopping.bookoff.co.jp`|
|ゲオ|`ec.geo-online.co.jp`|

[TOP](#URL)
### アイテム更新に対応するURL
- アイテム更新において情報を取得できるURLパターンは以下になります。
<br>ドメインは省略

|サイト名|URL|備考|
|----|----|----|
|駿河屋|/product/detail/xxxx|駿河屋の単一店舗で販売する商品ページ<br>(2024/10/28 駿河屋固定からマケプレ店での販売にも対応)|
||/product/other/xxxx|駿河屋マーケットプレイスで販売する商品ページ|
|ネットオフ|/detail/xxxx|ネットオフの商品ページ|
|ブックオフ|/used/xxxx|ブックオフの中古商品ページ|
||/new/xxxx|ブックオフの新品商品ページ|
|ゲオ|shop/g/xxxx | ゲオの商品ページ|

[TOP](#URL)
### 対応するサイトの更新履歴
- 2024/10/28 駿河屋の検索における中古価格が範囲表示(xxxx～yyyy)されるように修正。駿河屋の個別ページ(product/detail)においてマケプレである場合でも店舗名が駿河屋だったのをマケプレの店舗名になるように修正。（どちらもdevelop版)
- 2024/10/27 駿河屋の検索においてマケプレが表示されなくなっていたのを修正(develop版)
  - product/detail/配下のランクB等の複数価格については保留
- 2024/07/26 HTTPクライアントヒントを追加(develop版)
- 2024/04/25 userAgentの更新(develop版)
- 2023/10/11 駿河屋の一部のURLの変更
  - URL階層：`product-other`から`product/other`へ変更
- 2023/9/19 ブックオフのURLの変更
  - ドメイン：`www.bookoffonline.co.jp`から`shopping.bookoff.co.jp`へ変更
  - URL階層：`old`から`used`へ変更

[TOP](#URL)
