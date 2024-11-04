Использую Wsl2 (Ubuntu 22.04)\
При создании интерфейса командной строки yandex cloud вышла ошибка:\
`curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash`\
`curl: (28) Failed to connect to storage.yandexcloud.net port 443 after 133225 ms: Connection timed out`\
/etc/wsl.conf
# [network]
# generateResolvConf = false
Чтобы решить ошибку выполнил команды:\
`netsh winsock reset `\
`netsh int ip reset all`\
`netsh winhttp reset proxy`\
`ipconfig /flushdns`\
И перезагрузил Windows.
