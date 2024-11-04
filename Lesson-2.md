Использую Wsl2 (Ubuntu 22.04)\
Убедимся что Docker доступен:\
`ramil@DESKTOP-JJOAS20:~$ docker -v`\
`Docker version 27.2.0, build 3ab4256`

### Создаем каталог
`sudo mkdir /var/lib/postgres`\
`sudo mkdir /var/lib/postgres/data`

поддиректорию data создали, т.к. есть коммент\
`Important Note: when mounting a volume to /var/lib/postgresql, the /var/lib/postgresql/data path is a local volume from the container runtime, thus data is not persisted on the mounted volume.`

### Запустили контейнер 
`docker run -d  -p 5432:5432 --name PG_OTUS -e POSTGRES_PASSWORD=123 -v /var/lib/postgresql/data:/var/lib/postgresql/data postgres:17`
Проверил через `docker ps` что контейнер запущен. ContainerID 7dd9d0911025.
Подключимся 
docker exec -it 7dd9d0911025 bash

### psql 
Далее по условию домашнего задания нужно установить psql в другом контейнере для обращения к postgres. Для этого сразу установим alias:
`alias psql="docker run -ti --rm alpine/psql"`\
добавим конфиг подключения:\
`export psql_otus="postgres://postgres:123@localhost:5432/psql"`\
Подключаемся `psql $psql_otus` и получаем ошибку `psql: error: connection to server at "localhost" (::1), port 5432 failed: Connection refused`.
Т.е. нужно выставить listen_addresses = '*' в конфиге.\
Создаем конфиг файл `sudo bash -c "docker run -i --rm postgres:17 cat /usr/share/postgresql/postgresql.conf.sample > my-postgres.conf"`
Удаляем контейнер 
`docker stop 7dd9d0911025`\
`docker rm 7dd9d0911025`\
Запускаем:
`docker run -d  -p 5432:5432 --name PG_OTUS -e POSTGRES_PASSWORD=123 -v /var/lib/postgresql/data:/var/lib/postgresql/data -v "/var/lib/postgresql/my-postgres.conf":/var/postgresql/postgresql.conf postgres:17`\
ContainerId: d6a8da888170 \
Запускаем `psql $psql_otus` и опять ошибка `Connection refused`.\
Решение найдено - надо добавить --network="host":\
`alias psql="docker run -ti --network="host" --rm alpine/psql"`
Запускаем `psql $psql_otus` и наконец получаем результат в консоли: `postgres=#`\

### Создаем таблицу с парой строк:
`create table test(col1 int); insert into test(col1) values(1),(2); select * from test;` и получаем результат.

### Проверяем подключение через DBeaver
Получаем\
Server: PostgreSQL 17.0 (Debian 17.0-1.pgdg120+1)
PostgreSQL 17.0 (Debian 17.0-1.pgdg120+1) on x86_64-pc-linux-gnu, compiled by gcc (Debian 12.2.0-14) 12.2.0, 64-bit \
Driver: PostgreSQL JDBC Driver 42.5.2

### Удаляем контейнер с сервером
`docker stop d6a8da888170`\
`docker rm d6a8da888170` \
Создаем контейнер с сервером `docker run -d  -p 5432:5432 --name PG_OTUS -e POSTGRES_PASSWORD=123 -v /var/lib/postgresql/data:/var/lib/postgresql/data postgres:17`. Убедились через DBeaver что данные и сама таблица test остались. Через контейнер с клиентом тот же результат.