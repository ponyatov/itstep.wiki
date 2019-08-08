## OpenWrt

### установка базовой системы сборки

```
project$ mkdir gz ; wget -c -O gz/openwrt-18.06.4.tar.gz https://github.com/openwrt/openwrt/archive/v18.06.4.tar.gz
project$ tar zx < gz/openwrt-18.06.4.tar.gz
project$ ln -fs openwrt-18.06.4 openwrt
```

### установка пакетов расширений

```
project$ cd openwrt
openwrt$ ./scripts/feeds update -a
openwrt$ ./scripts/feeds install -a
```

### преконфигурация для проекта

```
project$ mkdir firmware
project$ echo "CONFIG_VERSION_NUMBER=\"`date +%y.%m.%d`\"" >> openwrt/.config
project$ echo "CONFIG_VERSION_CODE=\"`git rev-parse --short=4 HEAD`\"" >> openwrt/.config
project$ echo "CONFIG_BINARY_FOLDER=\"`pwd`/firmware\"" >> openwrt/.config
project$ echo "CONFIG_DOWNLOAD_FOLDER=\"`pwd`/gz\"" >> openwrt/.config
project$ 
```

### сборка

```
project$ cd openwrt
openwrt$ make menuconfig
openwrt$ make
```
