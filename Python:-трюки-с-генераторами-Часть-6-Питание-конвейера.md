# Python: трюки с генераторами
# Часть 6 Питание конвейера

## Питающие генераторы

* Для подачи данных в конвейер генератора вам необходим источник для их ввода
* Итак, мы рассмотрели два способа ввода для файлов
  * Чтение файла
```
lines = open(filename)
```
  * Хвостовой мониторинг файла
```
lines = follow(open(filename))
```

## Размышления

* Нет правила, согласно которому вы должны генерировать данные конвейера из файла.
* Или что входные данные должны быть строкой
* Или что их нужно преобразовывать в словарь
* Помните: любые объекты Python являются «объектами первого класса»
* Это означает, что любые типы объектов приемлемы для использования в конвейере генераторов.

## Генерация соединений

* Генерация последовательности TCP-соединений
```
import socket
def receive_connections(addr):
    s = socket.socket(socket.AF_INET,socket.SOCK_STREAM)
    s.setsockopt(socket.SOL_SOCKET,socket.SO_REUSEADDR,1)
    s.bind(addr)
    s.listen(5)
    while True:
        client = s.accept()
        yield client
```
* Пример:
```
for c, a in receive_connections(("",9000)):
    c.send(b"Hello World\n")
    c.close()
```

## Генерация сообщений

* Получить последовательность сообщений по UDP
```
import socket
def receive_messages(addr,maxsize):
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    s.bind(addr)
    while True:
        msg = s.recvfrom(maxsize)
        yield msg
```
* Пример:
```
for msg, addr in receive_messages(("",10000), 1024):
    print(msg, "from", addr)
```

[[Python: трюки с генераторами Часть 7 Расширение конвейера]]


http://www.dabeaz.com/generators/Generators.pdf

