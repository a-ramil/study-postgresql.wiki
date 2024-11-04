Использую Wsl2 (Ubuntu 22.04)\
Убедимся что Docker доступен:\
`ramil@DESKTOP-JJOAS20:~$ docker -v`\
`Docker version 27.2.0, build 3ab4256`

Создаем каталог \
`sudo mkdir /var/lib/postgres`\
`sudo mkdir /var/lib/postgres/data`

поддиректорию data создали, т.к. есть коммент\
`Important Note: when mounting a volume to /var/lib/postgresql, the /var/lib/postgresql/data path is a local volume from the container runtime, thus data is not persisted on the mounted volume.`

Запустили контейнер \
`docker run -d  -p 5432:5432 --name PG_OTUS -e POSTGRES_PASSWORD=123 -v /var/lib/postgresql/data:/var/lib/postgresql/data postgres:17`
Проверил через `docker ps` что контейнер запущен. ContainerID 7dd9d0911025.
Подключимся 
docker exec -it 7dd9d0911025 bash

Далее по условию домашнего задания нужно установить psql в другом контейнере для обращения к postgres. Для этого сразу установим alias:
`alias psql="docker run -ti --rm alpine/psql"`\
добавим конфиг подключения:\
`export psql_otus="postgres://postgres:123@localhost:5432/psql?sslmode=require"`

