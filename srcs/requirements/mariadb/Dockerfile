FROM debian:bookworm

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y mariadb-server \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /run/mysqld \
    && chown mysql:mysql /run/mysqld

COPY conf/mariadb.cnf /etc/mysql/mariadb.conf.d/99-inception.cnf

CMD ["mariadbd", "--user=mysql"]