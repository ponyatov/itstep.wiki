# Использование docker для воспроизводимой компиляции

**Docker** — _программа, позволяющая операционной системе **запускать процессы в изолированном окружении**_ на базе специально созданных образов. Несмотря на то, что технологии, лежащие в основа Докера появились до него, именно Докер произвел революцию в том, как сегодня создается инфраструктура проектов, собираются и запускаются сервисы.

У каждого разработчика в команде на рабочей станции свое собственное рабочее окружение, установленный набор ПО, разные версии компиляторов и библиотек. При групповой работе вполне вероятна ситуация, когда сборка пакета ПО успешно отрабатывает не у всех членов группы разработчиков. Другая ситуация -- для некоторых проектов необходимо обеспечить повторяемость компиляции с точностью до версий всех инструментов и библиотек. Это может потребоваться для банковской сферы, систем безопасности, и т.п. для проведения аттестации одной конкретной сборки, и ее фиксации.

С течением времени рабочие системы обновляются, добавляются новые разработчики со свежими дистрибутивами, с новыми версиями компиляторов. В какой-то момент требуется пересобрать прошивку, добавить одну-две новые фичи, или обновить ПО для закрытия дыр в безопасности. На задачу отводится всего пару часов, но внезапно сборка начинает падать в ошибки, перестают компилироваться какие-то программы, скомпилированное ядро Linux перестает находить устройства, или возникают непонятные глюки, при том что раньше все работало идеально, и вы не поменяли ни одного файла.

Хорошим решением будет изолировать нашу среду для сборки внутри docker-контейнера. Сам docker-файл будет содержать самодостаточный набор инструкций по развертыванию среды на рабочей станции любого разработчика, а наличие контейнера позволит избежать захламления домашней системы лишними библиотеками и неявными зависимостями.

* https://guides.hexlet.io/docker/
* https://www.pvsm.ru/qt-2/321807

### установка

```
$ cat /etc/apt/sources.list.d/docker.list 
deb [arch=amd64] https://download.docker.com/linux/debian stretch stable
      
$ cat /etc/os-release 
PRETTY_NAME="Debian GNU/Linux 9 (stretch)"
NAME="Debian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"

$ sudo apt update
$ sudo apt install -u docker
Чтение списков пакетов… Готово
Построение дерева зависимостей       
Чтение информации о состоянии… Готово
Следующие пакеты устанавливались автоматически и больше не требуются:
  liblua5.1-0 libluajit-5.1-2 libluajit-5.1-common pandoc-data
Для их удаления используйте «sudo apt autoremove».
НОВЫЕ пакеты, которые будут установлены:
  docker
обновлено 0, установлено 1 новых пакетов, для удаления отмечено 0 пакетов, и 276 пакетов не обновлено.
Необходимо скачать 12,8 kБ архивов.
После данной операции, объём занятого дискового пространства возрастёт на 42,0 kB.
Пол:1 http://mirror.yandex.ru/debian stretch/main amd64 docker amd64 1.5-1+b1 [12,8 kB]
Получено 12,8 kБ за 0с (108 kБ/c)  
Выбор ранее не выбранного пакета docker.
(Чтение базы данных … на данный момент установлено 416636 файлов и каталогов.)
Подготовка к распаковке …/docker_1.5-1+b1_amd64.deb …
Распаковывается docker (1.5-1+b1) …
Обрабатываются триггеры для man-db (2.7.6.1-2) …
Настраивается пакет docker (1.5-1+b1) …

```

По умолчанию Докер работает через unix-сокет. В целях безопасности сокет закрыт для пользователей, не входящих в группу `docker`. И хотя установщик добавляет текущего пользователя в эту группу автоматически, Докер сразу не заработает. Дело в том, что если пользователь меняет группу сам себе, то ничего не изменится до тех пор, _пока пользователь не перелогинится_. Такова особенность работы ядра. Для проверки того, в какие группы входит ваш пользователь, можно набрать команду `id`.

Проверить успешность установки можно командой `docker info`:

```
dpon@dpon:~$ docker info
Client:
 Debug Mode: false

Server:
 Containers: 0
  Running: 0
  Paused: 0
  Stopped: 0
 Images: 59
 Server Version: 19.03.0
 Storage Driver: overlay2
  Backing Filesystem: extfs
  Supports d_type: true
  Native Overlay Diff: true
 Logging Driver: json-file
 Cgroup Driver: cgroupfs
 Plugins:
  Volume: local
  Network: bridge host ipvlan macvlan null overlay
  Log: awslogs fluentd gcplogs gelf journald json-file local logentries splunk syslog
 Swarm: inactive
 Runtimes: runc
 Default Runtime: runc
 Init Binary: docker-init
 containerd version: 894b81a4b802e4eb2a91d1ce216b8817763c29fb
 runc version: 425e105d5a03fabd737a126ad93d62a9eeede87f
 init version: fec3683
 Security Options:
  seccomp
   Profile: default
 Kernel Version: 4.9.0-8-amd64
 Operating System: Debian GNU/Linux 9 (stretch)
 OSType: linux
 Architecture: x86_64
 CPUs: 4
 Total Memory: 7.533GiB
 Name: dpon
 ID: VXGJ:M25F:TMDC:RWT7:OVCS:LIQ6:KQE4:D6EK:IRJR:5EZ2:FTTM:DD5Z
 Docker Root Dir: /var/lib/docker
 Debug Mode: false
 Registry: https://index.docker.io/v1/
 Labels:
 Experimental: false
 Insecure Registries:
  127.0.0.0/8
 Live Restore Enabled: false

WARNING: No swap limit support
```

### сборка древней прошивки

```
$ docker create -it -v ~/legacy/docker/openwrt:/openwrt -v ~/legacy/rootfs:/openwrt/files ubuntu:12.04.5 bash
d151ac245afa9abdedb9857aa808dc3132d807450138456582ad4956d9f9492c

```


