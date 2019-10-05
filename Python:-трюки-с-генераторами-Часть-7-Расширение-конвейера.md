# Python: трюки с генераторами 
# Часть 7 Расширение конвейера

## Несколько процессов

* Можете ли вы расширить конвейер обработки между процессами и машинами?
![](191005_165456.png)

## (де)сериализация

* Превращение сгенерированной последовательность в маринованные объекты
```py
def gen_pickle(source):
    for item in source:
        yield pickle.dumps(item, protocol)
```
```py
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
```py
def sendto(source,addr):
    s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    s.connect(addr)
    for pitem in gen_pickle(source):
        s.sendall(pitem)
    s.close()
```
* Пример: получатель
```py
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
```py
# producer.py
lines = follow(open("access-log"))
log = apache_log(lines)
sendto(log,("",15000))
```
* Пример: прием журнала на другом компьютере
```py
# consumer.py
for r in receivefrom(("",15000)):
    print(r)
```

## Генераторы и потоки

* Обработка конвейеров иногда возникает в контексте многопоточного программирования
* Проблема производителя / потребителя
```
Thread_1     Thread_2
Procucer --> Consumer
```
* Вопрос: Можно ли интегрировать генераторный конвейер с многопоточным программированием?

## Несколько потоков

* Например, может ли конвейер генераторов быть разделен на несколько потоков?
* Да, если вы связываете их через объект очереди `Queue`

## Генераторы и очереди

* Подать сгенерированную последовательность в очередь
```py
# genqueue.py
def sendto_queue(source, thequeue):
    for item in source:
        thequeue.put(item)
    thequeue.put(StopIteration)
```
* Генерировать элементы, полученные из очереди
```py
def genfrom_queue(thequeue):
    while True:
    item = thequeue.get()
    if item is StopIteration:
        break
    yield item
```
* Примечание: `StopIteration` используется в качестве маркера останова

## Пример с потоками

* функция потребителя
```py
# A consumer. Prints out 404 records.
def print_r404(log_q):
    log = genfrom_queue(log_q)
    r404 = (r for r in log if r['status'] == 404)
    for r in r404:
        print(r['host'],r['datetime'],r['request'])
```
* Эта функция будет запущена в своем собственном потоке
* Использование объекта `Queue` в качестве источника ввода
* Запуск потребителя
```py
import threading, queue
log_q = queue.Queue()
r404_thr = threading.Thread(target=print_r404,args=(log_q,))
r404_thr.start()
```
* Код, который кормит потребителя
```py
lines = follow(open("access-log"))
log   = apache_log(lines)
sendto_queue(log, log_q)
```

[[Python: трюки с генераторами Часть 8 Расширенная маршрутизация данных]]


http://www.dabeaz.com/generators/Generators.pdf

