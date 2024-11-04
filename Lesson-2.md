Использую Wsl2 (Ubuntu 22.04)\
При создании интерфейса командной строки yandex cloud вышла ошибка:\
`curl -sSL https://storage.yandexcloud.net/yandexcloud-yc/install.sh | bash`\
`curl: (28) Failed to connect to storage.yandexcloud.net port 443 after 133225 ms: Connection timed out`\
Чтобы решить ошибку выполнил команды:\
`netsh winsock reset `\
`netsh int ip reset all`\
`netsh winhttp reset proxy`\
`ipconfig /flushdns`\
И перезагрузил Windows.\
Далее установил консоль:\
`Downloading yc 0.137.0
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 94.0M  100 94.0M    0     0  6569k      0  0:00:14  0:00:14 --:--:-- 3993k
Yandex Cloud CLI 0.137.0 linux/amd64

yc PATH has been added to your '/home/ramil/.bashrc' profile
yc bash completion has been added to your '/home/ramil/.bashrc' profile.
Now we have zsh completion. Type "echo 'source /home/ramil/yandex-cloud/completion.zsh.inc' >>  ~/.zshrc" to install itTo complete installation, start a new shell (exec -l $SHELL) or type 'source "/home/ramil/.bashrc"' in the current one`
