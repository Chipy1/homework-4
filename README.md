# Задача 1
`https://hub.docker.com/r/chipy0/custom-nginx`

`/general` в конце у Docker Hub сейчас не существует как валидная страница. Потому `https://hub.docker.com/chipy0/custom-nginx/general` отваливается. Актуальный формат Docker Hub использует `/r/` как сокращение repository, после которого идёт username, и имя репозитория.
# Задача 2
## Команды
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker run -p 8080:80/tcp -d --name "Alexandr-Ismagilov-Marselyevich-custom-nginx-t2" chipy0/custom-nginx:1.0.0
a8eff1dd29847f65deea38fff761353315e10512b85fed6f222d5371fdf7d0ff
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker rename Alexandr-Ismagilov-Marselyevich-custom-nginx-t2 custom-nginx-t2
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker ps                                                                    
CONTAINER ID   IMAGE                       COMMAND                  CREATED          STATUS          PORTS                                     NAMES
a8eff1dd2984   chipy0/custom-nginx:1.0.0   "/docker-entrypoint.…"   28 seconds ago   Up 27 seconds   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   custom-nginx-t2
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ date +"%d-%m-%Y %T.%N %Z" ; sleep 0.150 ; docker ps ; ss -tlpn | grep 127.0.0.1:8080  ; docker logs custom-nginx-t2 -n1 ; docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
18-05-2026 22:20:38.769276217 CEST
CONTAINER ID   IMAGE                       COMMAND                  CREATED              STATUS              PORTS                                     NAMES
a8eff1dd2984   chipy0/custom-nginx:1.0.0   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp   custom-nginx-t2
2026/05/18 20:18:58 [notice] 1#1: start worker process 40
PGh0bWw+CjxoZWFkPgpIZXksIE5ldG9sb2d5CjwvaGVhZD4KPGJvZHk+CjxoMT5JIHdpbGwgYmUg
RGV2T3BzIEVuZ2luZWVyITwvaDE+CjwvYm9keT4KPC9odG1sPg==
```

## index.html доступен:
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ curl localhost:8080
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>%          
```
# Задача 3
## 2-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker attach custom-nginx-t2 
^C2026/05/18 20:26:22 [notice] 1#1: signal 2 (SIGINT) received, exiting
2026/05/18 20:26:22 [notice] 29#29: exiting
2026/05/18 20:26:22 [notice] 31#31: exiting
2026/05/18 20:26:22 [notice] 30#30: exiting
2026/05/18 20:26:22 [notice] 37#37: exiting
2026/05/18 20:26:22 [notice] 29#29: exit
2026/05/18 20:26:22 [notice] 35#35: exiting
2026/05/18 20:26:22 [notice] 39#39: exiting
2026/05/18 20:26:22 [notice] 30#30: exit
2026/05/18 20:26:22 [notice] 32#32: exiting
2026/05/18 20:26:22 [notice] 37#37: exit
2026/05/18 20:26:22 [notice] 36#36: exiting
2026/05/18 20:26:22 [notice] 35#35: exit
2026/05/18 20:26:22 [notice] 39#39: exit
2026/05/18 20:26:22 [notice] 36#36: exit
2026/05/18 20:26:22 [notice] 31#31: exit
2026/05/18 20:26:22 [notice] 32#32: exit
2026/05/18 20:26:22 [notice] 33#33: exiting
2026/05/18 20:26:22 [notice] 33#33: exit
2026/05/18 20:26:22 [notice] 34#34: exiting
2026/05/18 20:26:22 [notice] 34#34: exit
2026/05/18 20:26:22 [notice] 38#38: exiting
2026/05/18 20:26:22 [notice] 38#38: exit
2026/05/18 20:26:22 [notice] 40#40: exiting
2026/05/18 20:26:22 [notice] 40#40: exit
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 32
2026/05/18 20:26:22 [notice] 1#1: worker process 32 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: worker process 34 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: worker process 39 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 39
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 36
2026/05/18 20:26:22 [notice] 1#1: worker process 36 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 29
2026/05/18 20:26:22 [notice] 1#1: worker process 29 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 38
2026/05/18 20:26:22 [notice] 1#1: worker process 37 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: worker process 38 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 37
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 31
2026/05/18 20:26:22 [notice] 1#1: worker process 31 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 30
2026/05/18 20:26:22 [notice] 1#1: worker process 30 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: worker process 33 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 29 (SIGIO) received
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 35
2026/05/18 20:26:22 [notice] 1#1: worker process 35 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: signal 17 (SIGCHLD) received from 40
2026/05/18 20:26:22 [notice] 1#1: worker process 40 exited with code 0
2026/05/18 20:26:22 [notice] 1#1: exit
```

## 3-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker ps -a  
CONTAINER ID   IMAGE                           COMMAND                  CREATED              STATUS                          PORTS     NAMES
7b5a911c004c   chipy0/custom-nginx:1.0.0       "/docker-entrypoint.…"   About a minute ago   Exited (0) About a minute ago             custom-nginx-t2
```
Основной процесс контейнера завершился с кодом 0. Завершился потому что я его прервал комбинацией Ctrl+c в "стандартном потоке ввода/вывода" `docker attach custom-nginx-t2`. 

## 4-й шаг
restart.
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker restart custom-nginx-t2 
custom-nginx-t2
```

## 5-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker exec -it custom-nginx-t2 bash
```

## 6-й шаг.
```sh
root@7b5a911c004c:/# apt-get update && apt-get install nano
Hit:1 http://deb.debian.org/debian bookworm InRelease
Hit:2 http://deb.debian.org/debian bookworm-updates InRelease
Hit:3 http://deb.debian.org/debian-security bookworm-security InRelease
Reading package lists... Done
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libncursesw6
Suggested packages:
  hunspell
The following NEW packages will be installed:
  libncursesw6 nano
0 upgraded, 2 newly installed, 0 to remove and 40 not upgraded.
Need to get 823 kB of archives.
After this operation, 3293 kB of additional disk space will be used.
Do you want to continue? [Y/n] 
Get:1 http://deb.debian.org/debian bookworm/main amd64 libncursesw6 amd64 6.4-4 [134 kB]
Get:2 http://deb.debian.org/debian bookworm/main amd64 nano amd64 7.2-1+deb12u1 [690 kB]
Fetched 823 kB in 1s (985 kB/s)
debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package libncursesw6:amd64.
(Reading database ... 9748 files and directories currently installed.)
Preparing to unpack .../libncursesw6_6.4-4_amd64.deb ...
Unpacking libncursesw6:amd64 (6.4-4) ...
Selecting previously unselected package nano.
Preparing to unpack .../nano_7.2-1+deb12u1_amd64.deb ...
Unpacking nano (7.2-1+deb12u1) ...
Setting up libncursesw6:amd64 (6.4-4) ...
Setting up nano (7.2-1+deb12u1) ...
update-alternatives: using /bin/nano to provide /usr/bin/editor (editor) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/editor.1.gz because associated file /usr/share/man/man1/nano.1.gz (of link group editor) doesn't exist
update-alternatives: using /bin/nano to provide /usr/bin/pico (pico) in auto mode
update-alternatives: warning: skip creation of /usr/share/man/man1/pico.1.gz because associated file /usr/share/man/man1/nano.1.gz (of link group pico) doesn't exist
Processing triggers for libc-bin (2.36-9+deb12u10) ...
```

## 7-й шаг
Выполняем `nano /etc/nginx/conf.d/default.conf`.
Внутри меняем то, что указано в шагу.

## 8-й шаг
```sh
root@7b5a911c004c:/# nginx -s reload
2026/05/18 20:44:54 [notice] 496#496: signal process started
root@7b5a911c004c:/# curl http://127.0.0.1:80 ; curl http://127.0.0.1:81
curl: (7) Failed to connect to 127.0.0.1 port 80 after 0 ms: Couldn't connect to server
<html>
<head>
Hey, Netology
</head>
<body>
<h1>I will be DevOps Engineer!</h1>
</body>
</html>
```

## 10-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ ss -tlpn | grep 127.0.0.1:8080
```
...выдало ничего, потому что у нас нет открытого порта `8080`. Потому что nginx теперь слушает на `81/tcp`, а не `80/tcp` как мы указали в docker run, и теперь порт `8080:80/tcp` не отвечает.

```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker port custom-nginx-t2
80/tcp -> 0.0.0.0:8080
80/tcp -> [::]:8080
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ curl http://127.0.0.1:8080
curl: (56) Recv failure: Connection reset by peer
```
...получили то, что подтверждает моё суждение выше.

## 12-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker rm -f custom-nginx-t2 
custom-nginx-t2
```
# Задача 5
С `docker compose` проблем нет, я разворачиваю сервер под домен imarsel.ru вместе с traefik. И нет, я не буду ставить portainer.

...Ищу способ отмазаться потому что под это задание времени не осталось.(