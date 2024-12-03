### Создадим ВМ
````
yc compute instance create \
    --name pg-node \
    --ssh-key ~/.ssh/id_rsa.pub \
    --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2004-lts,size=100,auto-delete=true \
    --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
    --memory 16G \
    --cores 4 \
    --zone ru-central1-a \
    --hostname pg-node
````
Получили ответ:
````
id: fhm04ltrck372ses8g8g
folder_id: b1go810tlntghfoofbsd
created_at: "2024-12-02T15:15:00Z"
name: pg-node
zone_id: ru-central1-a
platform_id: standard-v2
resources:
  memory: "17179869184"
  cores: "4"
  core_fraction: "100"
status: RUNNING
metadata_options:
  gce_http_endpoint: ENABLED
  aws_v1_http_endpoint: ENABLED
  gce_http_token: ENABLED
  aws_v1_http_token: DISABLED
boot_disk:
  mode: READ_WRITE
  device_name: fhmummg1909nipo854ba
  auto_delete: true
  disk_id: fhmummg1909nipo854ba
network_interfaces:
  - index: "0"
    mac_address: d0:0d:25:7b:b6:50
    subnet_id: e9bj6fodu6lcqh3gqscr
    primary_v4_address:
      address: 10.128.0.32
      one_to_one_nat:
        address: 89.169.129.42
        ip_version: IPV4
serial_port_settings:
  ssh_authorization: OS_LOGIN
gpu_settings: {}
fqdn: pg-node.ru-central1.internal
scheduling_policy: {}
network_settings:
  type: STANDARD
placement_policy: {}
hardware_generation:
  legacy_features:
    pci_topology: PCI_TOPOLOGY_V1
````
### Поставим на нее PostgreSQL через sudo apt
Зайдем на ВМ: <br />
`ssh -l yc-user 89.169.129.42` <br />
Выполним команду: 
````
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt-get update
sudo apt-get -y install postgresql
````
### Проверим что кластер запущен
````sudo -u postgres pg_lsclusters````
````
Ver Cluster Port Status Owner    Data directory              Log file
17  main    5432 online postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log
````
### Зайдем из под пользователя postgres в psql и сделаем произвольную таблицу с произвольным содержимым
Создадим переменную подключения
`export psql="postgres://postgres:postgres@localhost:5432"`
Подключимся через psql `psql $psql`
````
postgres=# create table test(c1 text);
postgres=# insert into test values('1');
\q
````
### Остановим postgres
````
sudo -u postgres pg_ctlcluster 17 main stop
````
Проверим статус через `sudo pg_lsclusters`:
```
Ver Cluster Port Status Owner    Data directory              Log file
17  main    5432 down   postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log
```
### Создадим новый диск к ВМ размером 10GB
Добавили через админку яндекс-консоли диск, присоединили к ВМ и выполняем команду `sudo lsblk -o NAME,FSTYPE,SIZE,MOUNTPOINT,LABEL`:
````
NAME   FSTYPE  SIZE MOUNTPOINT LABEL
vda            100G
├─vda1           1M
└─vda2 ext4    100G /
vdb             10G
````
Указываем формат секционирования `sudo parted /dev/vdb mklabel gpt` <br />
И выделяем секцию `sudo parted -a opt /dev/vdb mkpart primary ext4 0% 100%` <br />
Далее перезагружаем ВМ, заново подключаемся и проверяем `lsblk`:
````
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
vda    252:0    0  100G  0 disk
├─vda1 252:1    0    1M  0 part
└─vda2 252:2    0  100G  0 part /
vdb    252:16   0   10G  0 disk
└─vdb1 252:17   0   10G  0 part
````
Создадим файловую систему `sudo mkfs.ext4 -L datapartition /dev/vdb1`:
````
mke2fs 1.45.5 (07-Jan-2020)
Creating filesystem with 2620928 4k blocks and 655360 inodes
Filesystem UUID: b4d0a28e-e944-4faf-bec3-589cf49de0e9
Superblock backups stored on blocks:
        32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632

Allocating group tables: done
Writing inode tables: done
Creating journal (16384 blocks): done
Writing superblocks and filesystem accounting information: done
````
Для монтирования диска создадим папку `sudo mkdir -p /mnt/data` <br />
И подмонтируем `sudo mount -o defaults /dev/vdb1 /mnt/data` <br />

### Сделаем пользователя postgres владельцем /mnt/data
`sudo chown -R postgres:postgres /mnt/data/`

### Перенесем содержимое /var/lib/postgres/17 в /mnt/data
Сперва остановим кластер `sudo -u postgres pg_ctlcluster 17 main stop` <br />
и перенесем данные `mv /var/lib/postgresql/17 /mnt/data`
### Попытаемся запустить кластер 
`sudo -u postgres pg_ctlcluster 17 main start`
````
Error: /var/lib/postgresql/17/main is not accessible or does not exist
````
Ошибка из-за того что мы переместили директорию, но не указали новый путь в параметрах для postgresql.
### Обновим конфигурационный параметр
`sudo nano /etc/postgresql/17/main/postgresql.conf` <br />
Укажем в параметре новый путь `data_directory = '/mnt/data/17/main'`
### Попытаемся запустить кластер 
`sudo -u postgres pg_ctlcluster 17 main start` <br />
Проверим `sudo pg_lsclusters`: <br />
````
Ver Cluster Port Status Owner    Data directory    Log file
17  main    5432 online postgres /mnt/data/17/main /var/log/postgresql/postgresql-17-main.log
````
Теперь кластер запущен, т.к. указали актуальную папку с данными для конфигурационного параметра data_directory.

### Зайдем через через psql и проверим содержимое ранее созданной таблицы
`sudo -u postgres psql $psql`:
````
postgres=# select * from test;
 c1
----
 1
(1 row)
````
### Задание со звездочкой
Остановим кластер `sudo -u postgres pg_ctlcluster 17 main stop` <br />
Отмонтируем диск `sudo umount /mnt/data` <br />
Отключимся `exit` <br />
Создадим новую ВМ 
````
yc compute instance create \
    --name pg-node2 \
    --ssh-key ~/.ssh/id_rsa.pub \
    --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2004-lts,size=20,auto-delete=true \
    --network-interface subnet-name=default-ru-central1-a,nat-ip-version=ipv4 \
    --memory 16G \
    --cores 4 \
    --zone ru-central1-a \
    --hostname pg-node2
````
Получили ответ:
````
id: fhmi3ve3hsn81p4vge7o
folder_id: b1go810tlntghfoofbsd
created_at: "2024-12-03T13:12:28Z"
name: pg-node2
zone_id: ru-central1-a
platform_id: standard-v2
resources:
  memory: "17179869184"
  cores: "4"
  core_fraction: "100"
status: RUNNING
metadata_options:
  gce_http_endpoint: ENABLED
  aws_v1_http_endpoint: ENABLED
  gce_http_token: ENABLED
  aws_v1_http_token: DISABLED
boot_disk:
  mode: READ_WRITE
  device_name: fhmsghfc1252vtcq0h5g
  auto_delete: true
  disk_id: fhmsghfc1252vtcq0h5g
network_interfaces:
  - index: "0"
    mac_address: d0:0d:12:1f:dc:38
    subnet_id: e9bj6fodu6lcqh3gqscr
    primary_v4_address:
      address: 10.128.0.4
      one_to_one_nat:
        address: 84.201.134.120
        ip_version: IPV4
serial_port_settings:
  ssh_authorization: OS_LOGIN
gpu_settings: {}
fqdn: pg-node2.ru-central1.internal
scheduling_policy: {}
network_settings:
  type: STANDARD
placement_policy: {}
hardware_generation:
  legacy_features:
    pci_topology: PCI_TOPOLOGY_V1
````

Зайдем на новую вторую ВМ: <br />
`ssh -l yc-user 84.201.134.120` <br />
Выполним команду: 
````
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'

wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

sudo apt-get update
sudo apt-get -y install postgresql
````
### Проверим что кластер запущен
````sudo -u postgres pg_lsclusters````
````
Ver Cluster Port Status Owner    Data directory              Log file
17  main    5432 online postgres /var/lib/postgresql/17/main /var/log/postgresql/postgresql-17-main.log
````
Остановим кластер `sudo -u postgres pg_ctlcluster 17 main stop` <br />
Удалим папку `sudo rm -rf /var/lib/postgresql/17` <br />
В админке Яндекс-консоли отсоединим диск и присоединим к новой (pg_node2) <br />

проверяем `lsblk`:
````
NAME   MAJ:MIN RM SIZE RO TYPE MOUNTPOINT
vda    252:0    0  20G  0 disk
├─vda1 252:1    0   1M  0 part
└─vda2 252:2    0  20G  0 part /
vdb    252:16   0  10G  0 disk
└─vdb1 252:17   0  10G  0 part
````

Для монтирования диска создадим папку `sudo mkdir -p /mnt/data` <br />
И подмонтируем `sudo mount -o defaults /dev/vdb1 /mnt/data` <br />

Сделаем пользователя postgres владельцем /mnt/data <br />
`sudo chown -R postgres:postgres /mnt/data/`

Обновим конфигурационный параметр <br />
`sudo nano /etc/postgresql/17/main/postgresql.conf` <br />
Укажем в параметре новый путь `data_directory = '/mnt/data/17/main'`

Попытаемся запустить кластер <br />
`sudo -u postgres pg_ctlcluster 17 main start` <br />

Проверим `sudo pg_lsclusters`: <br />
````
Ver Cluster Port Status Owner    Data directory    Log file
17  main    5432 online postgres /mnt/data/17/main /var/log/postgresql/postgresql-17-main.log
````


Зайдем через через psql и проверим содержимое ранее созданной таблицы
`sudo -u postgres psql $psql`:
````
postgres=# select * from test;
 c1
----
 1
(1 row)
postgres=# \q
````