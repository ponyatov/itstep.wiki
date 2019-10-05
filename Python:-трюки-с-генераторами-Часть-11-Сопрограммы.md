# Python: трюки с генераторами 
# Часть 11 Сопрограммы

## Последний рубеж

* Генераторы также могут получать значения, используя `.send()`
```py
def recv_count():
    try:
        while True:
            n = yield # yield-выражение
            print("T-minus", n)
    except GeneratorExit:
        print("Kaboom!")
```
* Думайте об этой функции как о получении значений, а не их генерации
* Использование приемника
```
>>> r = recv_count()
>>> r.send(None) <-- примечание: здесь необходимо вызвать .send(None)
>>> for i in range(5,0,-1):
... r.send(i)
...
T-minus 5
T-minus 4
T-minus 3
T-minus 2
T-minus 1
>>> r.close()
Kaboom!
>>>
```
* Эта форма генератора является "корутиной"
* Также иногда называется «обратным генератором»
* Книги по Python (включая мою) довольно плохо объясняют, как предполагается использовать сопрограммы
* Мне нравится думать о них как о «получателях» или «потребителях». Они получают значения, отправленные им.

## Настройка сопрограммы

* Чтобы заставить сопрограмму работать должным образом, сначала вы должны пропинговать ее с помощью операции `.send(None)`
```py
r = recv_count()
r.send(None)
```
* Этот вызов выполняет её его до первого `yield` -- где она получит свое первое значение

## декоратор `@consumer`

* Инициализация может быть выполнена с помощью декоратора
```py
def consumer(func):
    def start(*args,**kwargs):
        c = func(*args,**kwargs)
        c.send(None) ###
        return c
    return start
```
* Пример:
```py
@consumer
def recv_count():
    try:
        while True:
            n = yield # yield-выражение
            print("T-minus", n)
    except GeneratorExit:
        print("Kaboom!")
```
* Используя декорированную версию
```
>>> r = recv_count()
>>> for i in range(5,0,-1):
... r.send(i)
...
T-minus 5
T-minus 4
T-minus 3
T-minus 2
T-minus 1
>>> r.close()
Kaboom!
>>>
```
* Не нужен дополнительный шаг `.send(None)`

## Конвейерные сопрограммы

* Сопрограммы также настраивают конвейер обработки\
`--.send->[  ]--.send->[  ]--.send->[  ]--.send->[  ]`
* Мы уже видели это в вещании

## Вещание (повтор)

* Потребляем генератор и отправляем данные множеству потребителей.
```py
def broadcast(source, consumers):
    for item in source:
        for c in consumers:
            c.send(item)
```
* Обратите внимание на операцию `send()`
* Потребители могут быть сопрограммами

## Пример

```py
@consumer
def find_404():
    while True:
    r = yield
    if r['status'] == 404:
        print(r['status'],r['datetime'],r['request'])

@consumer
def bytes_transferred():
    total = 0
    while True:
        r = yield
        total += r['bytes']
        print("Total bytes", total)

lines = follow(open("access-log"))
log   = apache_log(lines)
broadcast(log,[find_404(),bytes_transferred()])
```

## Обсуждение

* В последнем примере несколько потребителей
* Тем не менее, не было нитей
* Дальнейшее исследование в этом направлении может привести вас к кооперативной многозадачности, конкурентному программированию без использования потоков.
* Но это тема совершенно другой статьи!

[[Python: трюки с генераторами Заключение]]




