## Buildroot

### установка для текущего проекта

```{Makefile}
## Makefile

os: dirs gz

BR_VER = 2019.02.4
BR     = buildroot-$(BR_VER)
BR_GZ  = $(BR).tar.gz

MODULE = $(notdir $(CURDIR))

CWD = $(CURDIR)
GZ  = $(CWD)/gz
TMP = $(CWD)/tmp
SRC = $(TMP)/src

dirs:
	mkdir -p $(GZ) $(TMP) $(SRC)
	
gz: $(GZ)/$(BR_GZ)

$(GZ)/$(BR_GZ):
	wget -c -O $@ https://github.com/buildroot/buildroot/archive/$(BR_VER).tar.gz
```

### типичные ошибки

* не выключайте [[squashfs]], 
  - иначе сборщик не добавит в прошивку [[.dts]] и система не будет запускаться

### [[расширение Buildroot]]

* [пользовательские пакеты](http://buildroot.uclibc.org/downloads/manual/manual.html#adding-packages)
* [полностью кастомный пакет](https://github.com/jrspruitt/OpenLF-Buildroot/blob/master/docs/manual/adding-packages-handwritten.txt)
