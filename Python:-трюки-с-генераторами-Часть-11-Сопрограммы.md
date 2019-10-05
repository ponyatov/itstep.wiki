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


