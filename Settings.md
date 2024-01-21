# 設定ファイル
- 設定ファイルは[settings.py](../blob/main/kakaku/settings.py)にあります。設定を変更するにはイメージを作る前に編集するかコンテナ上で編集し、コンテナを再起動してください。
## 目次
- [データベース設定](#データベース設定)
- [アイテム価格計算の最大選択数](#アイテム価格計算の最大選択数)
- [外部サイト検索の設定](#外部サイト検索の設定)
- [自動更新](#自動更新)
- [自動取得した店舗情報の既定の送付先](#自動取得した店舗情報の既定の送付先)
- [サーバログの保持数](#サーバログの保持数)

## データベース設定
- データベースの設定をできます。
- 設定は `オプション名 : { 設定種別 : 値 }` の形式で設定します。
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
```

[TOP](#設定ファイル)
## アイテム価格計算の最大選択数
- 数値を変更すると最大選択数が変更されます。

| 設定名 | 説明 | 値 | 例 |
| ---- | ---- | ---- | ---- |
| ITEMCOMB_SELECT_LIMIT | アイテムの価格計算の最大選択数 | 整数(1〜) | 7 |

[TOP](#設定ファイル)
## 外部サイト検索の設定
- [検索キャッシュ設定](#検索キャッシュ)
- [検索オプション設定](#検索オプション)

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
        "ゲオ":"OFF",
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
<br>`BAD : 青森`
`GOD : 青森県`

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