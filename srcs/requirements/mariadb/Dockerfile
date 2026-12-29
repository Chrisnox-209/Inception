FROM debian:bookworm

RUN apt-get update && apt upgrade -y
RUN apt-get install -y mariadb-server

RUN mkdir -p /run/mysqld && chown mysql:mysql /run/mysqld

COPY conf/mariadb.cnf /etc/mysql/mariadb.conf.d/99-inception.cnf

CMD ["mariadbd", "--user=mysql"]