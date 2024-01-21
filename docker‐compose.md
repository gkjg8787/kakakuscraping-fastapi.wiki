## docker-composeメモ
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
        #proxy_set_header X-Script-Name /kakaku;
        proxy_pass http://fastapi:8000/;
    }
}
```

[TOP](#docker-composeメモ)
- 01.sql
```
CREATE DATABASE appdb;
CREATE DATABASE olddb;
```

[TOP](#docker-composeメモ)