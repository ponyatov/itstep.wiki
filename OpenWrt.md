## OpenWrt

```
project$ mkdir gz ; wget -c -O gz/openwrt-18.06.4.tar.gz https://github.com/openwrt/openwrt/archive/v18.06.4.tar.gz
project$ tar zx < gz/openwrt-18.06.4.tar.gz
project$ ln -fs openwrt-18.06.4 openwrt
project$ cd openwrt
```

```
openwrt$ ./scripts/feeds update -a
openwrt$ ./scripts/feeds install -a
```

```
openwrt$ make menuconfig
openwrt$ make
```
