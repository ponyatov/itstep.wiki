# Python: трюки с генераторами 
# Часть 9 Различные хитрости программирования и отладки

## Собираем все вместе

* Эта идея конвейерной обработки данных является мощной
* Но она также потенциально выносит мозг
* Особенно, когда у вас есть десятки этапов конвейера, вещание, мультиплексирования и т.д.
* Давайте посмотрим на несколько полезных трюков

## Создание генераторов

* Любую функцию с одним аргументом легко превратить в функцию-генератор
```py
def generate(func):
    def gen_func(s):
        for item in s:
            yield func(item)
    return gen_func
```
* Пример:
```py
gen_sqrt = generate(math.sqrt)
for x in gen_sqrt(range(100)):
    print(x)
```

## Отладочная трассировка

* Функция отладки, которая будет печатать элементы, проходящие через генератор
```py
def trace(source):
    for item in source:
        print(item)
        yield item
```
* В нее можно завернуть любой генератор
```py
lines = follow(open("access-log"))
log = trace(apache_log(lines))

r404 = trace(r for r in log if r['status'] == 404)
```
* Примечание: возможно, стоит рассмотреть модуль регистрации для этого

## Запись последнего элемента

* Сохранить последний элемент, сгенерированный в генераторе
```py
class storelast(object):
    def __init__(self,source):
        self.source = source
    def __next__(self):
        item = self.source.__next__()
        self.last = item
        return item
    def __iter__(self):
        return self
```
* Она может быть легко обернута вокруг генератора
```py
lines = storelast(follow(open("access-log")))
log = apache_log(lines)

for r in log:
    print(r)
    print(lines.last)
```

## Останов

* Генераторы могут быть отключены с помощью `.close()`
```py
import time
def follow(thefile):
    thefile.seek(0, os.SEEK_END) # конец файла
    while True:
        line = thefile.readline()
        if not line:
            time.sleep(0.1) # короткий сон
            continue
        yield line
```
* Пример:
```py
lines = follow(open("access-log"))
for i, line in enumerate(lines):
    print(line, end='')
    if i == 10:
        lines.close()
```
* В генераторе поднимается исключение `GeneratorExit`
```py
import time
def follow(thefile):
    thefile.seek(0, os.SEEK_END)
    try:
        while True:
            line = thefile.readline()
    if not line:
        time.sleep(0.1) # Sleep briefly
        continue
    yield line
    except GeneratorExit:
        print("Follow: Shutting down")
```
* Это позволяет сделать освобождение ресурсов (при необходимости)

## Игнорирование выключения

* Вопрос: Можете ли вы игнорировать `GeneratorExit`?
* Ответ: Нет. Вы получите `RuntimeError`

## Останов и потоки

* Вопрос: Может ли поток отключить генератор, работающий в другом потоке?
```py
lines = follow(open("foo/test.log"))

def sleep_and_close(s):
    time.sleep(s)
    lines.close()

threading.Thread(target=sleep_and_close,args=(30,)).start()

for line in lines:
    print(line, end='')
```
* Отдельные потоки не могут вызвать `.close()`
* Вывод
```
Exception in thread Thread-1:
Traceback (most recent call last):
    ...
    File "genfollow.py", line 31, in sleep_and_close
        lines.close()
ValueError: generator already executing
```
* Точно так же не вызывайте `.close()` из обработчиков сигналов
* Единственный способ внешнего отключения генератора -- использовать флаг или какой-то другой способ проверки
```py
def follow(thefile,shutdown=None):
    thefile.seek(0, os.SEEK_END)
    while True:
        if shutdown and shutdown.is_set():
            break
        line = thefile.readline()
        if not line:
            time.sleep(0.1)
            continue
        yield line
```
* Пример:
```py
import threading, signal

shutdown = threading.Event()
def sigusr1(signo,frame):
    print("Closing it down")
    shutdown.set()
signal.signal(signal.SIGUSR1,sigusr1)

lines = follow(open("access-log"),shutdown)
for line in lines:
    print(line, end='')
```

[[Python: трюки с генераторами Часть 10 Разбор и печать]]


