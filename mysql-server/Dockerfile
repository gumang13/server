FROM mysql:8.0
# env = 환견변수 설정 
ENV MYSQL_ROOT_PASSWORD=123456

COPY init.sql /docker-entrypoint-initdb.d/init.sql





# docker run -d --name mysql-server -p 3307:3306 -e MYSQL_ROOT_PASSWORD=123456 -e MYSQL_DATABASE=testdb mysql:8.0

# docker exec -it mysql-server bash

# mysql -u root -p
# 123456show

#docker run -d --name my-mysql -p 3308:3306 -v c:/server/mysql-data:/var/lib/mysql mysql-server

# mysql 계정생성 , DB생성, 권한부여
# 계정생성
# -> create user 계정명 identified by '비밀번호';
# DB 생성
# -> create database DB명;
# 권한부여
# -> grant all privileges on DB명.* to '계정명';