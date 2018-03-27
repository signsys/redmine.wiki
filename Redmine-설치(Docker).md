Docker 이미지(Redmine, MySQL) 다운로드
```
$ sudo docker pull redmine
$ sudo docker pull mysql
```
Docker 및 Redmine 디렉토리 생성
```
$ cd /srv
$ sudo mkdir docker
$ cd docker
$ sudo mkdir redmine
$ cd redmine
$ sudo mkdir db
$ sudo chmod 757 db
$ sudo mkdir files
$ sudo mkdir plugins
$ sudo mkdir public
$ cd public
$ sudo mkdir themes
$ cd /srv/docker
```

docker-compose.yml 작성
```
$ sudo vi docker-compose.yml
```

```
version: '3.1'

services:
     redmine:
          image: redmine
          restart: always
          container_name: redmine
          ports:
               - 3000:3000
          volumes:
               - ./redmine/files:/usr/src/redmine/files
               - ./redmine/plugins:/usr/src/redmine/plugins
               - ./redmine/public/themes:/usr/src/redmine/public/themes
          environment:
               REDMINE_DB_MYSQL: db
               REDMINE_DB_PASSWORD: redmine
               REDMINE_DB_DATABASE: redmine
               REDMINE_DB_ENCODING: utf8
     db:
          image: mysql
          restart: always
          ports:
               - 3306:3306
          environment:
               MYSQL_ROOT_PASSWORD: redmine
               MYSQL_DATABASE: redmine
          command:
               - --character-set-server=utf8mb4
               - --collation-server=utf8mb4_unicode_ci
```
docker container 생성 및 기동
```
$ sudo docker-compose up -d
$ sudo docker ps -a
```
docker container 접근
```
$ sudo docker exec -it redmine bash
$ sudo docker exec -it docker_db_1 bash
```
MySQL 전체 백업
```
$ sudo docker exec docker_db_1 sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > /srv/docker/redmine/db/all-databases.sql
```
MySQL 전체 복구
```
$ sudo docker cp /srv/docker/redmine/db/all-databases.sql docker_db_1:/
$ sudo docker exec -it docker_db_1 bash
# mysql -uroot -p < all-databases.sql
```
SMTP 설정
```
$ sudo docker exec -it redmine bash
# cd /usr/src/redmine/config
# cp configuration.yml.example configuration.yml
# sudo vi configuration.yml
```