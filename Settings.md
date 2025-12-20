# 設定ファイル
- 設定ファイルは[settings.py](../blob/main/kakaku/settings.py)にあります。設定を変更するにはイメージを作る前に編集するかコンテナ上で編集し、コンテナを再起動してください。
## 目次
- [データベース設定](#データベース設定)
- [アイテム価格計算の最大選択数](#アイテム価格計算の最大選択数)
- [アイテム価格計算で除外する乖離した価格の幅](#アイテム価格計算で除外する乖離した価格の幅)
- [外部サイト検索の設定](#外部サイト検索の設定)
- [自動更新](#自動更新)
- [自動取得した店舗情報の既定の送付先](#自動取得した店舗情報の既定の送付先)
- [サーバログの保持数](#サーバログの保持数)
- [バックサーバの自動起動](#バックサーバの自動起動)
- [店舗情報取得後の自動コピー](#店舗情報取得後の自動コピー)
- [価格予測の設定](#価格予測の設定)
- [価格取得の設定](#価格取得の設定)
- [HTMLの非対応URLリンクの設定](#HTMLの非対応URLリンクの設定)
- [APIの設定](#APIの設定)
- [操作メニューの設定](#操作メニューの設定)

## データベース設定
- データベースの設定をできます。
- `オプション名 : { 設定種別 : 値 }` の形式で設定します。
- データベースは`default`と`old_db`の２つ使用しています。
- sqliteとpostgresqlでは設定項目に違いがあります。
- 値は全てダブルクォーテーションで囲む必要があります。
- is_echoはデバッグ用の設定です。Falseで設定してください。

| 設定名 | 説明 | sqlite | postgresql |
| ---- | ---- | ---- | ---- |
| drivername| 使用するドライバ名 | sqlite | postgresql+psycopg2 |
| database | データベースの名前 | ファイルパス | データベース名 |
| username | アクセスするユーザ名 | 不要 | ユーザ名 |
| password | アクセスするユーザのパスワード |不要 | パスワード |
| host | アクセスするホスト名 |不要 | ホスト名 |
| port | アクセスするポート番号 |不要 | ポート番号 |

- sqliteの例
```
DATABASES = {
    "default":{
        "drivername":"sqlite",
        "database":f"{BASE_DIR}/db/iteminfo.sqlite",
    },
    "old_db":{
        "drivername":"sqlite",
        "database":f"{BASE_DIR}/db/iteminfo_old.sqlite",
    },
    "is_echo":False
}
```
- postgresqlの例
```
DATABASES = {
    "default":{
        "drivername":"postgresql+psycopg2",
        "username":"dbuser",
        "password":"posgre123",
        "host":"postgres",
        "database":"appdb",
        "port":"5432",
    },
    "old_db":{
        "drivername":"postgresql+psycopg2",
        "username":"dbuser",
        "password":"posgre123",
        "host":"postgres",
        "database":"olddb",
        "port":"5432",
    },
    "is_echo":False
}
```

[TOP](#設定ファイル)
## アイテム価格計算の最大選択数
- 数値を変更すると最大選択数が変更されます。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- |
| ITEMCOMB_SELECT_LIMIT | アイテムの価格計算の最大選択数 | 整数(1〜) | 7 |

[TOP](#設定ファイル)
## アイテム価格計算で除外する乖離した価格の幅
- 価格の計算時に除外する価格の幅を設定します。
  - 計算の際に以下を判定します。<br>同じアイテムA内において<br> アイテムA-1の価格 + 現在のアイテム価格における送料 + 価格の幅（マージン） < アイテムA-2の価格<br> の場合、アイテムA-2を計算の対象外にします。その価格の幅（マージン）をここで設定できます。
- `{ 設定名 : 値 }` の形式で設定します。
  - 値はすべてダブルクォーテーション(")で囲む必要があります。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- |
| type | 幅の種類。固定値または割合のどちらか | fix or rate | 250 |
| value | 幅の値。固定値の場合は円。割合の場合は価格に対する割合 | 固定値は整数(0～) 割合は小数(0.0～) | 250 |
| min-value| 幅の最低値。割合の場合のみ有効。固定値の場合は無視。 | 整数 | 250 |

```
ITEMCOMB_PRICE_MARGIN = {"type": "fix", "value": "250", "min-value": "250"}
```

[TOP](#設定ファイル)
## 外部サイト検索の設定
- [検索キャッシュ設定](#検索キャッシュ)
- [検索オプション設定](#検索オプション)
- [検索における駿河屋のURLの自動変換](#検索における駿河屋のURLの自動変換)

[TOP](#設定ファイル)
### 検索キャッシュ
- 検索キャッシュが有効なら外部サイトの検索結果のキャッシュを保持し、有効時間内の再表示する速度が速くなります。
- キャッシュは検索ワード＋検索オプションによって別々に保持されます。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| SEARCH_CACHE | 検索結果のキャッシュの有効/無効 | True or False | True |
| CACHE_TIME | 検索結果のキャッシュの有効時間 | 秒数(1〜) | 60 |
| CACHE_MAX_NUM | 保持するキャッシュ数 | キャッシュ数(1〜) | 5 |


[TOP](#設定ファイル)
### 検索オプション
- 外部サイトの検索オプションの既定値を設定できます。
- 設定は `オプション名 : { 設定種別 : 値 }` の形式で設定します。
```
SEARCHOPTIONS_DEFAULT = {
    "ZAIKO":{ "INIT":"OFF" },
    "SAFES":{
        "DISPLAY":"OFF",
        "INIT":"ON",
    },
    "LISTVIEW":{ "INIT":"OFF" },
    "CATEGORY":{ "VALUE":"全て" },
    "STORE":{
        "駿河屋":"OFF",
        "ブックオフ":"OFF",
        "ネットオフ":"OFF",
    },
}
```

| オプション名| 説明| 設定種別| 値| 説明|
| ---- | ---- | ---- | ---- | ----- |
| ZAIKO | 在庫あり | INIT | ON or OFF | ONなら既定でチェック済み(在庫あり) |
| SAFES | セーフサーチ | DISPLAY | ON or OFF | ONなら検索オプションに表示。OFFなら表示しない |
||| INIT | ON or OFF | ONなら既定でチェック済み(セーフサーチON)。表示しない場合はセーフサーチON。|
| LISTVIEW | 検索結果をリストで表示 | INIT | ON or OFF | ONなら既定でチェック済み(リストで表示) |
| CATEGORY | カテゴリの設定 | VALUE | 全て or 各カテゴリ名 | 設定したカテゴリが既定 |
| STORE | 検索対象の店舗 | 各店舗 | ON or OFF | ONなら既定でチェック済み(検索対象) | 

[TOP](#設定ファイル)
### 検索における駿河屋のURLの自動変換
- マケプレ1店舗のみの販売の際に個別ページやマケプレ一覧へのリンクが個別店舗ページになっているのを自動で駿河屋本体へのリンクとマケプレ一覧へのリンクに変換する機能です。

  - 例. 検索結果のURL：～/product/detail/0000?tenpo_cd=yyyyy
    - 駿河屋本体へのリンクに変換：～/product/detail/0000
    - マケプレ一覧へのリンクに変換：～/product/other/0000

- Trueなら自動変換、Falseなら変換せず検索結果のままにします。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| SURUGAYA_SEARCH_RESULT_URL_CONVERT| URL自動変換の有効/無効 | True or False | True |


[TOP](#設定ファイル)
## 自動更新
- 自動更新には[アイテムの自動更新](#アイテムの自動更新)と[店舗情報の自動更新](#店舗情報の自動更新)があります。
- [自動更新を確認する時間の間隔](#自動更新を確認する時間の間隔)を設定することができます。

[TOP](#設定ファイル)
### アイテムの自動更新
- 自動更新を有効化をするには`AUTO_UPDATE_ITEM`をTrueにします。無効化するにはFalseに設定します。
- 自動更新の時刻は "HH:MM" の形式で記述します。更新時刻が1つの場合でもリストで表記します。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| AUTO_UPDATE_ITEM | 自動更新の有効/無効 | True or False | True |
| AUTO_UPDATE_TIME | 自動更新を行う時刻 | 更新時刻のリスト | ["08:00", "15:00"] | 

[TOP](#設定ファイル)
### 店舗情報の自動更新
- 自動更新を有効化をするには`AUTO_UPDATE_ONLINE_STORE`をTrueにします。無効化するにはFalseに設定します。
- 自動更新の時刻は "HH:MM" の形式で記述します。更新時刻が1つの場合でもリストで表記します。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| AUTO_UPDATE_ONLINE_STORE_TIME | 自動更新の有効/無効 | True or False | True |
| AUTO_UPDATE_ONLINE_STORE_CYCLE_TIME | 自動更新を行う時刻 | 更新時刻のリスト | ["08:00", "15:00"] | 

[TOP](#設定ファイル)
### 自動更新を確認する時間の間隔
- 自動更新を確認する時間の間隔を秒数で変更できます。1秒以下にはできません。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| AUTO_UPDATE_CHECK_CYCLE_TIME | アイテム自動更新を確認する時間の間隔 | 秒数(1〜) | 5 |
| AUTO_UPDATE_ONLINE_STORE_CYCLE_TIME | 店舗情報の自動更新を確認する時間の間隔 | 秒数(1〜) | 600 |
| AUTO_DB_ORGANIZER_CYCLE_TIME| 日付変更時の自動データベース整理を確認する時間の間隔 | 秒数(1〜) | 600 | 

[TOP](#設定ファイル)
## 自動取得した店舗情報の既定の送付先
- 自動取得した店舗一覧で表示される既定の送付先を設定できます。設定する都道府県名は最後の県まで含める必要があります。
<br>`Bad : 青森`
`Good : 青森県`

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| DEFAULT_SHIPPING_PREFECTURE | 既定の送付先 | 都道府県名 | 青森県 |

[TOP](#設定ファイル)
## サーバログの保持数
- サーバログの最大保持数を設定できます。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| SYSTEM_STATUS_LOG_MAX | サーバログの最大保持数 | 整数(1〜) | 50

[TOP](#設定ファイル)
## バックサーバの自動起動
- WEBアプリケーションが起動した際にバックサーバを自動起動するか設定できます。
- 設定は `{ 設定種別 : 値 }` の形式で設定します。
- 既定値は `False` で自動起動しません。
```
AUTO_STARTUP_BACKSERVER = {"auto": False}
```
| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| auto | 自動起動を設定するかどうか | True or False | False

[TOP](#設定ファイル)
## 店舗情報取得後の自動コピー
- 店舗情報取得した際に自動でMy店舗へコピーするかどうか設定できます。
  - 店舗自動取得は[自動の場合](#店舗情報の自動更新)と[手動の場合](HowToOperate#自動取得した店舗一覧)のどちらでも対象になります。
- 設定は `{ 設定種別 : 値 }` の形式で設定します。
- 既定値は `False` で自動コピーしません。
```
AUTO_COPY_OF_ONLINE_STORE_INFO_TO_LOCAL = {"auto": False, "type": "overwrite"}
```
| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| auto | 店舗情報取得後の自動コピーをするかどうか | True or False | False
| type | コピーの仕方を決める。上書き or 空白を埋めるのどちらか | overwrite or fill_blank | overwrite

[TOP](#設定ファイル)
## 価格予測の設定
- アイテム詳細のグラフ表示からできる価格予測の表示、動作の設定をすることができます。
- 設定は `{ 設定種別 : 値 }` の形式で設定します。

```
PREDICTION = {
    "view": True,
    "everytime": False,
    "forecast_length": 14,
    "show_accuracy": False,
    "learning_timeout": 10,
}
```
| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| view | グラフ表示の際に予測機能を表示するかどうか。Falseだと予測機能の表示をしない＆予測自体動かなくなります。 | True or False | True
| everytime| グラフ表示を開いた際に予測機能が動くかどうか。Trueだと開いた際に予測で計算をするため重くなる。 | True or False | False
| forecast_length | 予測する日数の初期値 | 整数(1〜) | 14
| show_accuracy| 予測した結果のr2_scoreで1に近いほどあてはまりの良い。実測値（ログ）のある範囲を予測した場合のみ表示される。 | True or False | False
|learning_timeout| 機械学習のタイムアウト時間。設定した秒数よりも時間がかかった場合は予測を行わない。|整数(1〜)| 10

[TOP](#設定ファイル)
## 価格取得の設定
- 登録されたURLの価格を取得する際の対象を増やしたり、除外する設定を変更できます。※現在、駿河屋のみ設定できます
- 設定は `{ 設定種別 : 値 }` の形式で設定します。

```
ITEM_PARSE_OPTIONS = {
    "surugaya": {
        "get_other_items_in_detail_page": False,
    },
    "excluded_condition_keywords": [],
}
```
| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| get_other_items_in_detail_page| 駿河屋のdetailページにおいて他のコンディションの価格がある場合、他のコンディションの価格を取得する設定。Trueで取得。Falseで取得しない（ページのメインの価格のみは取得する）。 | True or False | False |
| excluded_condition_keywords| 設定した文字が対象のコンディションに含まれる場合、価格を取得しない。list形式で記述。駿河屋のdetail, otherの両方で適用。 | リスト | ["難", "欠", "ランクB", "不備"]|


[TOP](#設定ファイル)
## HTMLの非対応URLリンクの設定
- 非対応のURLリンクをHTML上で有効にすることができる。デフォルトはFalseで無効。
```
ALLOW_UNSUPPORTED_LINKS_IN_HTML = False
```

[TOP](#設定ファイル)
## APIの設定
- APIで非対応のデータの登録と更新を行うことが出来ます。
- 設定は `{ 設定種別 : 値 }` の形式で設定します。

```
API_OPTIONS = {
    "enable": False,
    "excluded_condition_keywords": [],
    "skip_zero_price": True,
}
```
| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| enable | APIを有効にする設定。Trueで有効。Falseで無効（docsからも見えない）。 | True or False | False |
| excluded_condition_keywords| APIを通して取得したデータのコンディションに設定した文字が含まれる場合、価格を取得しない。list形式で記述。| リスト | ["ランクD", "状態B"]|
| skip_zero_price | APIで受け取ったpriceが0だったときに反映しない設定。Trueだとprice=0の場合、更新しない。Falseだと0でも更新される。| True or False | True |

[TOP](#設定ファイル)
## 操作メニューの設定
- アイテム一覧の操作メニューに好きなリンクボタンを追加で設定できます。
- 設定は `{ 設定種別 : 値 }` の形式で設定します。

```
OPERATION_MENU_OPTIONS = {
    "add_links": {
        "enabled": False,
        "links": [
            {"enabled": True, "name": "search_gui", "url": "http://localhost:8110/"},
        ],
    }
}
```

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- | 
| enabled | 操作メニューへ追加するリンク全体の有効化、無効化の設定。Trueで有効。 | True or False | False |
| links | list型の追加するリンク一覧。１ボタン毎にdict型で設定する。 | list[dict] | |
| links.enabled | リンクの有効化。Trueで有効。 | True or False | True |
| links.name | リンクボタンで表示される名前。 | 文字列 | "よく使うリンク" |
| links.url | リンクするURL。 | 文字列 | "http://localhost:8110/" |

[TOP](#設定ファイル)
