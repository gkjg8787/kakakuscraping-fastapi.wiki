## データベース
### 対応するデータベース
- 以下のデータベースに対応します。
  - sqlite
  - postgresql
- データベースの設定について
  - 設定については[データベースの設定](#Settings#データベース設定)を参照
- データベースに使用するドライバは同期のみ対応です。非同期には対応していません。

[TOP](#データベース)
### 対応するデータベースの変更方法
- 既定はsqliteです。postgresqlへ変更したい場合は[postgresqlへの変更方法](#postgresqlへの変更方法)を参照
- postgresqlからsqliteへ変更する場合は[sqliteへの変更方法](sqliteへの変更方法)を参照

[TOP](#データベース)
#### postgresqlへの変更方法
- データベース設定については[データベースの設定](#Settings#データベース設定)を参照し変更してください。
- コンテナをまだ未作成ならpostgresqlに必要なpythonライブラリを[requirements.txt](../blob/main/kakaku/requirements.txt)に追加してください。
<br>コンテナを作成済みならコンテナに入りライブラリのインストールが必要です。
- postgresql側を用意したらテーブルを作成する必要があります。コンテナに入り
`python3 db_util.py create`
で作成できます。

[TOP](#データベース)
#### sqliteへの変更方法
- データベースの設定については[データベースの設定](#Settings#データベース設定)を参照し変更してください。

[TOP](#データベース)

