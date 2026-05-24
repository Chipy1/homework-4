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
## 1-й шаг
Запустился `compose.yaml`, потому что он предпочтителен docker compose.

## 2-й шаг
Добавим в `compose.yml` сверху всего:
```yaml
include:
  - docker-compose.yml
```

## 3-й шаг
```sh
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker tag custom-nginx-nginx:latest localhost:5000/custom-nginx:latest 
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ docker push localhost:5000/custom-nginx:latest
The push refers to repository [localhost:5000/custom-nginx]
f2f0cba15f6c: Pushed 
2e174fd56089: Pushed 
727839498dfa: Pushed 
508937af8963: Pushed 
e9b5d470f331: Pushed 
5e1b8f458cec: Pushed 
d89e58119fc7: Pushed 
eb5f13bce993: Pushed 
latest: digest: sha256:d1ea3a32a0c75ef3e9814f7d9246b507af688f63b5383ebd3c72ffed791d5ebf size: 1985
┌──(alex~z490ud)-[~/…/Projects/Docker/1/custom-nginx]
└─$ curl localhost:5000/v2/_catalog
{"repositories":["custom-nginx"]}
```
Выше, последней командой с помощью curl проверили что в репозитории есть наш образ.

## 4-й шаг
Произвёл настройку, вошёл. Всё ок.


## 5-й шаг
Задеплоил с именем `something`.

## 6-й шаг
Страницы `http://127.0.0.1:9000/#!/2/docker/containers` не существует. Ну, не в том плане что не работает portainer, в том, что перебрасывает на главную страницу portainer. Почему? Потому что у меня id оказался не 2, а 3. То есть должно быть `http://127.0.0.1:9000/#!/3/docker/containers/`.

## 6-й шаг
```conf
AppArmorProfile:"docker-default",
Args:[
"nginx",
"-g",
"daemon off;"
],
Config:{
AttachStderr:true,
AttachStdin:false,
AttachStdout:true,
Cmd:[
"nginx",
"-g",
"daemon off;"
],
Domainname:"",
Entrypoint:[
"/docker-entrypoint.sh"
],
Env:[
"PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin",
"NGINX_VERSION=1.29.0",
"NJS_VERSION=0.9.0",
"NJS_RELEASE=1~bookworm",
"PKG_RELEASE=1~bookworm",
"DYNPKG_RELEASE=1~bookworm"
],
ExposedPorts:{
80/tcp:{
}
},
Hostname:"071b7c6f991e",
Image:"127.0.0.1:5000/custom-nginx",
Labels:{
com.docker.compose.config-hash:"8b9fe9ab3a7934244a4cb3d97ea83abe99d1849b88a7d7931370a021dd008c42",
com.docker.compose.container-number:"1",
com.docker.compose.depends_on:"",
com.docker.compose.image:"sha256:5cdaa6c69ae467207c7dacd5d5d1360fdd6b4787b74149fdf3b03639e19baadc",
com.docker.compose.oneoff:"False",
com.docker.compose.project:"something",
com.docker.compose.project.config_files:"/data/compose/2/docker-compose.yml",
com.docker.compose.project.working_dir:"/data/compose/2",
com.docker.compose.service:"nginx",
com.docker.compose.version:"",
maintainer:"NGINX Docker Maintainers <docker-maint@nginx.com>"
},
OpenStdin:false,
StdinOnce:false,
StopSignal:"SIGQUIT",
Tty:false,
User:"",
Volumes:null,
WorkingDir:""
},
Created:"2026-05-24T13:44:17.457369803Z",
Driver:"overlay2",
```

## 7-й шаг
Удалил `compose.yml`:

```sh
┌──(alex~z490ud)-[~/…/Домашка/4/task5]
└─$ rm compose.yml
```

Запустил `docker compose up -d` - получил warning:

```sh
┌──(alex~z490ud)-[~/…/Домашка/4/task5]
└─$ docker compose up -d
time="2026-05-24T16:24:08+02:00" level=warning msg="Found orphan containers ([task5-portainer-1]) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up."
 Container task5-registry-1  Running
```

`compose.yml` удалён, сервис `portainer` больше не описан в компоузе, но контейнер `task5-portainer-1` остался запущенным - Docker считает его "orphan".

Выполнил предложенное действие - запустил с флагом `--remove-orphans`:

```sh
┌──(alex~z490ud)-[~/…/Домашка/4/task5]
└─$ docker compose up -d --remove-orphans
 Container task5-portainer-1  Stopping
 Container task5-portainer-1  Stopped
 Container task5-portainer-1  Removing
 Container task5-portainer-1  Removed
 Container task5-registry-1   Running
```

Погасил compose-проект одной командой `docker compose down`:

```sh
┌──(alex~z490ud)-[~/…/Домашка/4/task5]
└─$ docker compose down
 Container task5-registry-1  Stopping
 Container task5-registry-1  Stopped
 Container task5-registry-1  Removing
 Container task5-registry-1  Removed
 Network task5_default       Removing
 Network task5_default       Removed
```

Проект полностью остановлен и удалён.
