# Python: трюки с генераторами 
# Часть 10 Разбор и печать

## Инкрементальный разбор

* Генераторы -- это полезный способ поэтапного разбора практически любого типа данных.
```py
# genrecord.py
import struct

def gen_records(record_format, thefile):
    record_size = struct.calcsize(record_format)
    while True:
        raw_record = thefile.read(record_size)
        if not raw_record:
            break
        yield struct.unpack(record_format, raw_record)
```
* Эта функция просматривает файл и генерирует последовательность распакованных записей.
* Пример:
```py
from genrecord import gen_records

f = open("stockdata.bin","rb")
for name, shares, price in gen_records("<8sif",f):
    # обработка данных
    ...
```
* Совет: посмотрите на `xml.etree.ElementTree.iterparse`, чтобы найти удобный способ пошаговой обработки больших документов XML с использованием генераторов.

## `yield` как `print`

* Генераторные функции могут использовать `yield` как оператор `print`
* Пример:
```py
def print_count(n):
    yield "Hello World\n"
    yield "\n"
    yield "Look at me count to %d\n" % n
    for i in range(n):
        yield " %d\n"
    yield "I'm done!\n"
```
* Это полезно, если вы производите ввод-вывод, но вам нужна гибкость в обработке
* Примеры обработки выходного потока:
```py
# Generate the output
out = print_count(10)

# Turn it into one big string
out_str = "".join(out)

# Write it to a file
f = open("out.txt","w")
for chunk in out:
    f.write(chunk)

# Send it across a network socket
for chunk in out:
    s.sendall(chunk)
```
* Этот метод вывода оставляет конкретный метод вывода неопределенным
* Таким образом, в коде не задано жестко использование файлов, сокетов или любого другого конкретного вида вывода.
* Есть интересный элемент повторного использования кода
* Одно из применений: приложения WSGI

[[Python: трюки с генераторами Часть 11 Сопрограммы]]



