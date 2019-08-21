### docker сборка древней прошивки

* создаем контейнер
```
$ docker create -it -v ~/legacy/docker/openwrt:/openwrt -v ~/legacy/rootfs:/openwrt/files ubuntu:12.04.5 bash
d151ac245afa9abdedb9857aa808dc3132d807450138456582ad4956d9f9492c

$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
d151ac245afa        ubuntu:12.04.5      "bash"              2 minutes ago       Created                                 lucid_satoshi
```
* запускаем контейнер и подключаемся в консоль
```
$ docker start d151ac245afa
d151ac245afa

$ docker attach d151ac245afa
root@d151ac245afa:/# 

root@d151ac245afa:/# uname -a
Linux d151ac245afa 4.9.0-8-amd64 #1 SMP Debian 4.9.130-2 (2018-10-27) x86_64 x86_64 x86_64 GNU/Linux

root@d151ac245afa:/# cat /etc/os-release 
NAME="Ubuntu"
VERSION="12.04.5 LTS, Precise Pangolin"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu precise (12.04.5 LTS)"
VERSION_ID="12.04"
```
* переходим в рабочий каталог старого OpenWrt развернутого из бэкапа, с кучей костыльных патчей, запихнутых прямо в дерево пакетов
```
root@d151ac245afa:/# cd /openwrt/
root@d151ac245afa:/openwrt# ls files/ -la
drwxr-xr-x  3 1000 1000 4096 Aug 21 04:50 .
drwxr-xr-x 18 1000 1000 4096 Aug 21 07:48 ..
drwxr-xr-x  4 1000 1000 4096 Aug 21 04:59 etc
```
* пытаемся запустить сборку, и выясняем что система пуста, и нужно наставить кучу пакетов для разработки
```
root@d151ac245afa:/openwrt# make menuconfig
bash: make: command not found
```
* обновляем список пакетов из архивов древней Ubuntu
```
root@d151ac245afa:/openwrt# apt-get update
Get:1 http://archive.ubuntu.com precise Release.gpg [198 B]
Get:2 http://archive.ubuntu.com precise-updates Release.gpg [198 B]
Get:3 http://archive.ubuntu.com precise-security Release.gpg [181 B]
Get:4 http://archive.ubuntu.com precise Release [49.6 kB]
Get:5 http://archive.ubuntu.com precise-updates Release [55.4 kB]
Get:6 http://archive.ubuntu.com precise-security Release [55.5 kB]
Get:7 http://archive.ubuntu.com precise/main Sources [1175 kB]
Get:8 http://archive.ubuntu.com precise/restricted Sources [5306 B]
Get:9 http://archive.ubuntu.com precise/universe Sources [6239 kB]
Get:10 http://archive.ubuntu.com precise/main amd64 Packages [1640 kB]
Get:11 http://archive.ubuntu.com precise/restricted amd64 Packages [9098 B]
Get:12 http://archive.ubuntu.com precise/universe amd64 Packages [6167 kB]
Get:13 http://archive.ubuntu.com precise/main i386 Packages [1641 kB]
Get:14 http://archive.ubuntu.com precise/restricted i386 Packages [9108 B]
Get:15 http://archive.ubuntu.com precise/universe i386 Packages [6180 kB]
Get:16 http://archive.ubuntu.com precise-updates/main Sources [618 kB]
Get:17 http://archive.ubuntu.com precise-updates/restricted Sources [9232 B]
Get:18 http://archive.ubuntu.com precise-updates/universe Sources [169 kB]
Get:19 http://archive.ubuntu.com precise-updates/main amd64 Packages [960 kB]
Get:20 http://archive.ubuntu.com precise-updates/restricted amd64 Packages [19.6 kB]
Get:21 http://archive.ubuntu.com precise-updates/universe amd64 Packages [372 kB]
Get:22 http://archive.ubuntu.com precise-updates/main i386 Packages [964 kB]
Get:23 http://archive.ubuntu.com precise-updates/restricted i386 Packages [19.5 kB]
Get:24 http://archive.ubuntu.com precise-updates/universe i386 Packages [382 kB]
Get:25 http://archive.ubuntu.com precise-security/main Sources [190 kB]
Get:26 http://archive.ubuntu.com precise-security/restricted Sources [4579 B]
Get:27 http://archive.ubuntu.com precise-security/universe Sources [68.4 kB]
Get:28 http://archive.ubuntu.com precise-security/main amd64 Packages [481 kB]
Get:29 http://archive.ubuntu.com precise-security/restricted amd64 Packages [13.8 kB]
Get:30 http://archive.ubuntu.com precise-security/universe amd64 Packages [187 kB]
Get:31 http://archive.ubuntu.com precise-security/main i386 Packages [483 kB]
Get:32 http://archive.ubuntu.com precise-security/restricted i386 Packages [13.8 kB]
Get:33 http://archive.ubuntu.com precise-security/universe i386 Packages [197 kB]
Fetched 28.4 MB in 6s (4601 kB/s)                                                                                                                                                                                                                                                                                            
Reading package lists... Done
```
* **ставим пакеты разработчика** (долго и много)
```
root@d151ac245afa:/openwrt# apt-get install -u \
                            make git libncurses5-dev gcc m4 gawk \
                            build-essential xz-utils wget \
                            libz-dev libssl-dev unzip subversion \
                            python

Reading package lists... Done
Building dependency tree       
Reading state information... Done
Note, selecting 'libncurses5-dev' instead of 'libncurses-dev'
The following extra packages will be installed:
  binutils ca-certificates cpp cpp-4.6 gcc-4.6 git-man krb5-locales less libasn1-8-heimdal libbsd0 libc-dev-bin libc6-dev libclass-isa-perl libcurl3-gnutls libedit2 liberror-perl libexpat1 libgcrypt11 libgdbm3 libgmp10 libgnutls26 libgomp1 libgpg-error0 libgssapi-krb5-2 libgssapi3-heimdal libhcrypto4-heimdal
  libheimbase1-heimdal libheimntlm0-heimdal libhx509-5-heimdal libidn11 libk5crypto3 libkeyutils1 libkrb5-26-heimdal libkrb5-3 libkrb5support0 libldap-2.4-2 libmpc2 libmpfr4 libp11-kit0 libpopt0 libquadmath0 libroken18-heimdal librtmp0 libsasl2-2 libsasl2-modules libsqlite3-0 libswitch-perl libtasn1-3 libtinfo-dev
  libwind0-heimdal libx11-6 libx11-data libxau6 libxcb1 libxdmcp6 libxext6 libxmuu1 linux-libc-dev manpages manpages-dev netbase openssh-client openssl patch perl perl-modules rsync xauth
Suggested packages:
  binutils-doc cpp-doc gcc-4.6-locales gcc-multilib autoconf automake1.9 libtool flex bison gdb gcc-doc gcc-4.6-multilib libmudflap0-4.6-dev gcc-4.6-doc libgcc1-dbg libgomp1-dbg libquadmath0-dbg libmudflap0-dbg binutils-gold git-daemon-run git-daemon-sysvinit git-doc git-el git-arch git-cvs git-svn git-email
  git-gui gitk gitweb glibc-doc rng-tools gnutls-bin krb5-doc krb5-user ncurses-doc libsasl2-modules-otp libsasl2-modules-ldap libsasl2-modules-sql libsasl2-modules-gssapi-mit libsasl2-modules-gssapi-heimdal make-doc man-browser ssh-askpass libpam-ssh keychain monkeysphere openssh-blacklist openssh-blacklist-extra
  ed diffutils-doc perl-doc libterm-readline-gnu-perl libterm-readline-perl-perl libpod-plainer-perl openssh-server
Recommended packages:
  ssh-client
The following NEW packages will be installed:
  binutils ca-certificates cpp cpp-4.6 gcc gcc-4.6 git git-man krb5-locales less libasn1-8-heimdal libbsd0 libc-dev-bin libc6-dev libclass-isa-perl libcurl3-gnutls libedit2 liberror-perl libexpat1 libgcrypt11 libgdbm3 libgmp10 libgnutls26 libgomp1 libgpg-error0 libgssapi-krb5-2 libgssapi3-heimdal
  libhcrypto4-heimdal libheimbase1-heimdal libheimntlm0-heimdal libhx509-5-heimdal libidn11 libk5crypto3 libkeyutils1 libkrb5-26-heimdal libkrb5-3 libkrb5support0 libldap-2.4-2 libmpc2 libmpfr4 libncurses5-dev libp11-kit0 libpopt0 libquadmath0 libroken18-heimdal librtmp0 libsasl2-2 libsasl2-modules libsqlite3-0
  libswitch-perl libtasn1-3 libtinfo-dev libwind0-heimdal libx11-6 libx11-data libxau6 libxcb1 libxdmcp6 libxext6 libxmuu1 linux-libc-dev m4 make manpages manpages-dev netbase openssh-client openssl patch perl perl-modules rsync xauth
0 upgraded, 73 newly installed, 0 to remove and 0 not upgraded.
Need to get 44.1 MB of archives.
After this operation, 127 MB of additional disk space will be used.
Do you want to continue [Y/n]? 
```
* проблема с `menuconfig` из-за того что бэкап был слит вместе с собранными в другой системе бинарниками, подчищаем:
```
root@d151ac245afa:/openwrt# make config-clean
root@d151ac245afa:/openwrt# make menuconfig
```
* получаем аналогичную проблему с бинарниками для 32-битной виртуалки, и невнятные сообщения об ошибках
```
root@d151ac245afa:/openwrt# make distclean
~/legacy:$ git checkout openwrt/.config
```
* пересобираем весь toolchain несколько часов
```
root@d151ac245afa:/openwrt# make 
 make[1] world
 make[2] tools/install
 make[3] -C tools/patch compile
 make[3] -C tools/patch install
 make[3] -C tools/sed compile
 make[3] -C tools/sed install
 make[3] -C tools/m4 compile
 make[3] -C tools/m4 install
 make[3] -C tools/autoconf compile
 make[3] -C tools/autoconf install
 make[3] -C tools/pkg-config compile
 make[3] -C tools/pkg-config install
 make[3] -C tools/xz compile
...
```

