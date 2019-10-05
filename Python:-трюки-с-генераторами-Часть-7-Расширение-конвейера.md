# Python: трюки с генераторами 
# Часть 7 Расширение конвейера

## Несколько процессов

* Можете ли вы расширить конвейер обработки между процессами и машинами?
![](191005_165456.png)

## (Де)сериализация

* Превращение сгенерированной последовательность в маринованные объекты
```
def gen_pickle(source):
    for item in source:
        yield pickle.dumps(item, protocol)
```
```
def gen_unpickle(infile):
    while True:
        try:
            item = pickle.load(infile)
            yield item
        except EOFError:
            return
```
* Теперь прикрепим их к потоку или сокету

## Отправитель / Получатель

* Пример: отправитель
```
def sendto(source,addr):
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect(addr)
    for pitem in gen_pickle(source):
        s.sendall(pitem)
    s.close()
```
* Пример: получатель
```
def receivefrom(addr):
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(addr)
    s.listen(5)
    c,a = s.accept()
    for item in gen_unpickle(c.makefile('rb')):
        yield item
    c.close()
```

## Пример использования

* Пример: чтение строк журнала и парсинг в записи
```
# producer.py
lines = follow(open("access-log"))
log = apache_log(lines)
sendto(log,("",15000))
```
* Пример: прием журнала на другом компьютере
```
# consumer.py
for r in receivefrom(("",15000)):
    print(r)
```


http://www.dabeaz.com/generators/Generators.pdf

