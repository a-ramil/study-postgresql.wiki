Использую Wsl2 (Ubuntu 22.04)\
При создании интерфейса командной строки yandex cloud вышла ошибка:\
`curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash`\
`curl: (28) Failed to connect to storage.yandexcloud.net port 443 after 133225 ms: Connection timed out`\
Чтобы решить ошибку открыл файл /etc/resolv.conf и заменил nameserver 172.30.48.1 на nameserver 8.8.8.8\
