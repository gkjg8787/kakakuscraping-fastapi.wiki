## docker-composeメモ
- docker-composeを使い、本体 + nginx + postgresのコンテナを作る際のメモ。
- 以下を起動して`http://127.0.0.1/kakaku`へアクセスする。

### kakakuscraping-fastapi + nginx + postgresql
- ディレクトリ構造
```
.
├ docker-compose.yml
├ kakakuscraping/ 
  ├  Dockerfile
  ├  kakaku/
  ├  requirements.txt
├ nginx/
  └ nginx.conf
├ postgres-init/
  └ 01.sql
```

[TOP](#docker-composeメモ)
- docker-compose.yml
```
version: '3'

services:
    nginx:
        image: nginx:latest
        container_name: postgres-nginx
        ports:
            - 80:80
        volumes:
            - ./nginx:/etc/nginx/conf.d
    fastapi:
        build: kakakuscraping/
        ports:
            - 8000:8000
        init: true
        volumes:
            - ./DATA/tempdata/log:/app/tempdata/log
            - ./DATA/tempdata/html:/app/tempdata/html
    postgres:
        image: postgres
        ports:
            - "5432:5432"
        environment:
            POSTGRES_USER: dbuser
            POSTGRES_PASSWORD: posgre123
        volumes:
            - ./DATA/db:/var/lib/postgresql/data
            - ./postgres-init:/docker-entrypoint-initdb.d
```

[TOP](#docker-composeメモ)
- Dockerfile
  - postgresの場合はインストールにlibpq-devを追加する。
  - 最後のコマンド部分を変更する。また、初回時にpostgresを作成する場合は`python3 db_util.py create`を削除してコンテナを作成後、手動でコマンド打つようにする。
```
:
RUN apt-get install -y \
    python3-pip sqlite3 python3-venv procps libpq-dev
:
中略
:
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--root-path=/kakaku", "--proxy-headers"]
```
[TOP](#docker-composeメモ)
- requirements.txt
  - postgresの場合はpsycopg2を追加する。
```
:
中略
:
psycopg2
```

[TOP](#docker-composeメモ)
- kakaku/
  - [kakaku](../blob/main/kakaku)のsettings.pyをpostgres用に変更する。
<br>変更方法は[データベース設定](Settings#データベース設定)を参照

[TOP](#docker-composeメモ)
- nginx.conf
```
server {
    listen 80;
    server_name _;
    location /kakaku/ {
        proxy_redirect   off;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://fastapi:8000/;
    }
}
```

[TOP](#docker-composeメモ)
- 01.sql
  - テストが必要な場合は testdb, testolddbも作成する。
```
CREATE DATABASE appdb;
CREATE DATABASE olddb;
```


[TOP](#docker-composeメモ)