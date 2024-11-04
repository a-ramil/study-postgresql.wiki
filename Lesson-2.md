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
Проверил через `docker ps` что контейнер запущен.

