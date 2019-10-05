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

* Кроме того, вы можете зарегистрировать обратный вызов
```py
def run():
    fut = pool.submit(func, 2, 3)
    fut.add_done_callback(result_handler)

def result_handler(fut):
    result = fut.result()
    print('Got:', result)
```
* Срабатывает при завершении

## Исключения
```
>>> fut = pool.submit(func, 2, 'Hello')
>>> fut.result()
Traceback (most recent call last):
 File "<stdin>", line 1, in <module>
 File "/usr/local/lib/python3.4/concurrent/futures/_base.py",
line 395, in result
 return self.__get_result()
 File "/usr/local/lib/python3.4/concurrent/futures/_base.py",
line 354, in __get_result
 raise self._exception
 File "/usr/local/lib/python3.4/concurrent/futures/thread.py",
line 54, in run
 result = self.fn(*self.args, **self.kwargs)
 File "future2.py", line 6, in func
 return x + y
TypeError: unsupported operand type(s) for +: 'int' and 'str'
>>> 
```

## Фьючерсы с ошибками

* Обработка ошибок с обратными вызовами
```py
def run():
    fut = pool.submit(func, 2, 3)
    fut.add_done_callback(result_handler)
def result_handler(fut):
    try:
        result = fut.result()
        print('Got:', result)
    except Exception as e:
        print('Failed: %s: %s' % (type(e).__name__, e))
```
* Исключение распространяется из метода `fut.result()`

## Интерлюдия






