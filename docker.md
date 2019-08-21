# Использование docker для воспроизводимой компиляции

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
