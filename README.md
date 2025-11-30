# Задача 1
## Ответ:
https://hub.docker.com/repository/docker/lexan405/custom-nginx/general

# Задача 2
## Ответ:
![1](screenshot/1.png)

![2](screenshot/2.png)

# Задача 3
## Выполните docker ps -a и объясните своими словами почему контейнер остановился.

![3](screenshot/3.png)

Команда docker attach подключает к основному процессу контейнера.
В случае с nginx это команда вида nginx -g 'daemon off;' — она запускает nginx в foreground (на переднем плане), чтобы контейнер не завершился сразу.

Когда нажимаешь Ctrl+C, система посылает сигнал SIGINT, который останавливает этот основной процесс.
А когда основной процесс завершается — Docker останавливает весь контейнер.

Поэтому после Ctrl+C контейнер перестаёт работать.

## Проверьте вывод команд: ss -tlpn | grep 127.0.0.1:8080 , docker port custom-nginx-t2, curl http://127.0.0.1:8080. Кратко объясните суть возникшей проблемы.

![4](screenshot/4.png)

Контейнер с Nginx слушает порт 80 внутри контейнера, который проброшен на хост как 127.0.0.1:8081.
Запрос к 127.0.0.1:8080 отклоняется, потому что на хосте ничего не слушает порт 8080 — он не используется.

# Задача 4

![5](screenshot/5.png)

![6](screenshot/6.png)

# Задача 5
## Выполните команду "docker compose up -d". Какой из файлов был запущен и почему?

![7](screenshot/7.png)

Согласно официальной документации, Compose ищет файлы в порядке:

compose.yaml (предпочтительно)
compose.yml
docker-compose.yaml
docker-compose.yml
Так как compose.yaml существует — он и был запущен, сервис portainer.

![8](screenshot/8.png)

Warning:
WARNING: The compose file is invalid because...
Но на самом деле Compose всё равно пытается использовать docker-compose.yaml, так как он теперь единственный.

Однако если использовать include, а файл compose.yaml удалён — включение ломается.

Решение: восстановить compose.yaml или перейти на один файл.

![9](screenshot/9.png)

![10](screenshot/10.png)

![11](screenshot/11.png)

![12](screenshot/12.png)


