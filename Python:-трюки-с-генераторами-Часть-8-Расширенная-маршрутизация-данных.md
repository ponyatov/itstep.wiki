# Python: трюки с генераторами 
# Часть 8 Расширенная маршрутизация данных

## История до текущего момента

* Вы можете использовать генераторы для создания конвейеров
* Вы можете расширить конвейер по сети
* Вы можете разделить его между потоками
* Тем не менее, это все еще просто конвейер (есть один вход и один выход).
* Можете ли вы сделать больше, чем это?

## Несколько источников

* Может ли конвейер обработки питаться несколькими источниками, например, несколькими генераторами?

## конкатенация

* Объединить один источник за другим (реприза)
```py
def gen_cat(sources):
    for src in sources:
        yield from src
```
* Это генерирует одну большую последовательность
* Опрашивает каждый генератор по одному
* Но работает только если генераторы прекращают работу
* Таким образом, вы не будете использовать этот вариант для потоков реального времени

## Параллельная итерация

* Объединение нескольких генераторов
```py
import itertools
z = itertools.izip(s1,s2,s3)
```
* Этот вариант только незначительно полезен
* Требуются генераторы, работающие пошагово
* Завершается, когда заканчивается любой из вводов

## Мультиплексирование

* Запитывайте конвейер от нескольких генераторов в режиме реального времени, создавая значения по мере их поступления.
* Пример использования
```py
log1  = follow(open("foo/access-log"))
log2  = follow(open("bar/access-log"))
lines = multiplex([log1,log2])
```
* Нет способа опросить генератор
* И только один цикл `for` выполняется одновременно
* Вы можете мультиплексировать, если вы используете потоки, и вы используете инструменты, которые мы разработали до сих пор
* Идея: кормить конвейер через очередь

```py
# genmulti.py
import threading, queue
from genqueue import genfrom_queue
from gencat import gen_cat

def multiplex(sources):
    in_q = queue.Queue()
    consumers = []
    for src in sources:
        thr = threading.Thread(target=sendto_queue,args=(src, in_q))
        thr.start()
        consumers.append(genfrom_queue(in_q))
    return gen_cat(consumers)
```

* Примечание: это самый хитрый пример до сих пор ...
* Каждый входной источник обернут потоком, который запускает генератор и сбрасывает элементы в общую очередь
![](191005_190537.png)
* Для каждого источника мы создаем потребителя данных из очереди
![](191005_190642.png)
* Теперь нужно просто объединить потребителей вместе\
`get_cat(consumers)`
* Каждый раз, когда производитель прекращает работу, мы переходим к следующему потребителю (пока никого не останется).

## Вещание

* Можете ли вы вещать нескольким потребителям?
![](191005_191236.png)
* Опросить генератор и отправить потребителям
```py
def broadcast(source, consumers):
    for item in source:
        for c in consumers:
            c.send(item)
```
* Это работает, но теперь управление потоком необычно
* Широковещательный цикл -- это то, что запускает программу
* Потребители работают, получая элементы, _которые были им отправлены_
* Чтобы создать потребителя, определите объект с методом `send()`
```py
class Consumer(object):
    def send(self,item):
        print(self, "got", item)
```
* Пример:
```py
c1 = Consumer()
c2 = Consumer()
c3 = Consumer()
lines = follow(open("access-log"))
broadcast(lines,[c1,c2,c3])
```

## Сетевой потребитель

* Пример:
```py
import socket,pickle
class NetConsumer(object):
    def __init__(self,addr):
        self.s = socket.socket(socket.AF_INET,socket.SOCK_STREAM)
        self.s.connect(addr)
    def send(self,item):
        pitem = pickle.dumps(item)
        self.s.sendall(pitem)
    def close(self):
        self.s.close()
```
* This will route items across the network
* Пример использования:
```py
class Stat404(NetConsumer):
    def send(self,item):
        if item['status'] == 404:
            NetConsumer.send(self,item)
lines = follow(open("access-log"))
log   = apache_log(lines)

stat404 = Stat404(("somehost",15000))

broadcast(log, [stat404])
```
* 404 записи пойдут в другое место ...

## Комментарий

* Как только вы начинаете вещание, потребители не могут следовать той же модели программирования, что и раньше
* Только один цикл `for` может запустить конвейер.
* Однако вы можете питать существующий конвейер, если хотите запустить его в другом потоке или в другом процессе.

## Поток потребителя

* Пример: маршрутизация элементов в отдельном потоке
```py
import queue, threading
from genqueue import genfrom_queue

class ConsumerThread(threading.Thread):
    def __init__(self,target):
        threading. Thread.__init__(self)
        self.setDaemon(True)
        self.in_q = queue.Queue()
        self.target = target
    def send(self,item):
        self.in_q.put(item)
    def run(self):
        self.target(genfrom_queue(self.in_q))
```
* Пример использования (построено на более раннем коде)
```py
def find_404(log):
    for r in (r for r in log if r['status'] == 404):
        print r['status'],r['datetime'],r['request']

def bytes_transferred(log):
    total = 0
    for r in log:
        total += r['bytes']
        print("Total bytes", total)

c1 = ConsumerThread(find_404)
c1.start()
c2 = ConsumerThread(bytes_transferred)
c2.start()

lines = follow(open("access-log")) # мониторинг журнала
log = apache_log(lines)            # преобразование в записи
broadcast(log,[c1,c2])             # вещание потребителям
```

[[Python: трюки с генераторами Часть 9 Различные хитрости программирования и отладки]]