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
```

docker-compose.yml 작성
```
$ sudo vi docker-compose.yml
```
```
version: '3.2'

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
               - ./redmine/themes:/usr/src/redmine/public/themes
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
          volumes:
               - ./redmine/db:/var/lib/mysql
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
SMTP 설정파일(configuration.yml) 수정 및 복사
```
$ cd /srv/docker
$ sudo docker cp redmine:/usr/src/redmine/config/configuration.yml.example ./configuration.yml
$ sudo vi configuration.yml
$ sudo docker cp ./configuration.yml redmine:/usr/src/redmine/config/
$ sudo docker-compose stop
$ sudo docker-compose start
```
configuration.yml 파일 하단의 수정내용(production: 아래 gmail 관련 설정 추가)
```
production:
  email_delivery:
    delivery_method: :smtp
    smtp_settings:
      enable_starttls_auto: true
      address: "smtp.gmail.com"
      port: 587
      domain: "smtp.gmail.com" # 'your.domain.com' for GoogleApps
      authentication: :plain
      user_name: "innodis.main@gmail.com"
      password: "dlsheltm"
```
MySQL 전체 백업
```
$ cd ~
$ sudo docker exec docker_db_1 sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > ./all-databases.sql
```
MySQL 전체 복구
```
$ sudo docker cp ./all-databases.sql docker_db_1:/
$ sudo docker exec -it docker_db_1 bash
# mysql -uroot -p < all-databases.sql
```
