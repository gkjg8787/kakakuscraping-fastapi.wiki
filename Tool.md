## ツール
### 目次
- [データベース作成](#データベース作成)
- [登録URL変更](#登録URL変更)
- [登録URL削除](#登録URL削除)
- [ネットオフURL修正](#ネットオフURL修正)
- [サンプルデータ作成](#サンプルデータ作成)

### データベース作成

| 種別 | ツール名 | 説明 | コマンド引数 | コマンド例 |
| ---- | ---- | ----    | ----        | ----      |
| python | db_util.py | データベースを作成/削除する | \[create \| recreate \| drop\] | `python3 db_util.py create` |

[TOP](#ツール)
### 登録URL変更
- 登録済みURLの一部文字列を変更します。対象のドメインを指定し、変更前、変更後の文字列を指定します。

| 種別 | ツール名 | 説明 | コマンド引数 | コマンド例 |
| ---- | ---- | ----    | ----        | ----      |
| python | tool/db_url_update.py | 登録済みURLのドメイン名を変更する | \[target domain\] \[source string\] \[changed string\] | `python3 tool/db_url_update.py "www.suruga-ya.jp" "product-other" "product/other"`

[TOP](#ツール)
### 登録URL削除
- 登録済みのURLを削除します。削除対象に関連する価格ログも全て削除します。消したら元には戻せません。

| 種別 | ツール名 | 説明 | コマンド引数 | コマンド例 |
| ---- | ---- | ----    | ----        | ----      |
| python | tool/db_url_delete.py | 対象のURLに関連するデータを削除する | \[url\] | `python3 tool/db_url_delete.py "https://www.suruga-ya.jp/product/detail/xxxx"`|

[TOP](#ツール)
### ネットオフURL修正
- 登録済みのネットオフURLの中で末尾スラッシュ'/'がないものに'/'を追加します。

| 種別 | ツール名 | 説明 | コマンド引数 | コマンド例 |
| ---- | ---- | ----    | ----        | ----      |
| python | tool/add_slash_to_netoff_url.py | ネットオフURLの末尾スラッシュなしをスラッシュありに変更 |  | `python3 tool/add_slash_to_netoff_url.py`|

[TOP](#ツール)
### サンプルデータ作成
- テスト用のデータを作成します。データベースにデータが入っていない状態のみ機能します。アイテム、ログのみで店舗関連の情報は作成しません。チャートが表示されるかの確認用データで実データではないが登録されたURLは存在します(2025/02/28)。

| 種別 | ツール名 | 説明 | コマンド引数 | コマンド例 |
| ---- | ---- | ----    | ----        | ----      |
| python | create_sample_db.py | サンプル用のログデータを作成する。データがない状態のみ可能。 |  | `python3 tool/create_sample_db.py` |

[TOP](#ツール)


