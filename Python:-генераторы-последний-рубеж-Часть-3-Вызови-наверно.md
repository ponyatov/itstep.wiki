# Python: генераторы последний рубеж 
# Часть 3 Вызови наверно

## Асинхронная обработка

* Рассмотрим следующую модель исполнения
```py
def main():
    ...
    run_async(func,argc)
    ...

def func(args):
   ...
   return result
```
* Примеры: запуск в отдельном процессе или потоке, задержка по времени, реакция на событие и т.д.

## Пример: пул потоков
```py
from concurrent.futures import ThreadPoolExecutor

def func(x, y):
    'Some function. Nothing too interesting'
    import time
    time.sleep(5)
    return x + y

pool = ThreadPoolExecutor(max_workers=8)
fut = pool.submit(func, 2, 3)
r = fut.result()
print('Got:', r)
```
* Запускает функцию в отдельном потоке
* Футура ждет результата

## Фьючерсы

* Будущее -- результат, который будет вычислен позже
```
>>> fut = pool.submit(func, 2, 3)
>>> fut
<Future at 0x1011e6cf8 state=running>
>>>
```
* Вы можете дождаться возвращения результата
```
>>> fut.result()
5
>>>
```
* Тем не менее, это блокирует вызывающую сторону






