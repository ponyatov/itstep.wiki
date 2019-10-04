# Трюки с генераторами для системных программистов
## (версия 3)

(с) David Beazley http://www.dabeaz.com/generators/

Первоначально представлен на PyCon 2008\
Обновлено: октябрь 2018 г.

### Введение 3.0

Этот учебник был первоначально представлен на PyCon'2008 (Чикаго). Хотя исходное руководство было написано для Python 2.5, основные концепции остаются актуальными. Эта пересмотренная версия руководства была обновлена для Python 3.7.\
Наслаждайтесь!

-- Dave Beazley (октябрь 2018)

Если вам понравился этот урок, приезжайте в Чикаго и возьмите продвинутый курс программирования!

https://www.dabeaz.com/courses.html

### Файлы поддержки

* Файлы, используемые в этом учебнике, доступны здесь:\
http://www.dabeaz.com/generators/
* Идите туда, чтобы следовать курсу параллельно с примерами

### Введение

* Генераторы это круто!
* Но что они такое?
* И для чего они хороши?
* Вот о чем этот учебник

### Наша цель

* Изучить практическое использование генераторов
* Сфокусироваться на "системном программировании"
* Что включает в себя файлы, файловые системы, синтаксический разбор, сеть, потоки и т.д.
* Моя цель: предоставить несколько более убедительных примеров использования генераторов

### Отречение

* Это не полный учебник по генераторам и связанной с ними теории
* Курс будем рассматривать на серии примеров
* Я не знаю, является ли написанный мною код «лучшим» способом решения любой из этих проблем.
* Давайте обсуждать

## Часть I
## Введение в итераторы и генераторы

### Итерация

* Как вы знаете, в Python есть оператор `for`
* Вы используете его, чтобы перебрать коллекцию элементов
```
>>> for x in [1,4,5,10]:
... print(x, end=' ')
...
1 4 5 10
>>>
```
* И, как вы, наверное, заметили, вы можете перебирать различные типы объектов (не только списки)

### Итерация по словарю

* Если вы перебираете словарь, вы получаете ключи
```
>>> prices = { 'GOOG' : 490.10,
... 'AAPL' : 145.23,
... 'YHOO' : 21.71 }
...
>>> for key in prices:
... print(key)
...
YHOO
GOOG
AAPL
>>>
```

### Итерация по строке

* Если вы перебираете строку, вы получаете символы
```
>>> s = "Yow!"
>>> for c in s:
... print(c)
...
Y
o
w
!
>>>
```

### Итерация по файлу

* Если вы итерируете по файлу, вы получаете строки
```
>>> for line in open("real.txt"):
... print(line, end='')
...
 Real Programmers write in FORTRAN
 Maybe they do now,
 in this decadent era of
 Lite beer, hand calculators, and "user-friendly" software
 but back in the Good Old Days,
 when the term "software" sounded funny
 and Real Computers were made out of drums and vacuum tubes,
 Real Programmers wrote in machine code.
 Not FORTRAN. Not RATFOR. Not, even, assembly language.
 Machine Code.
 Raw, unadorned, inscrutable hexadecimal numbers.
 Directly.
```

### Потребление итерируемых объектов

* Многие операции потребляют итерируемый объект
* Редукции:\
`sum(s)`, `min(s)`, `max(s)`
* Конструкторы\
`list(s)`, `tuple(s)`, `set(s)`, `dict(s)`
* Различные операторы\
`item in s`
* Many others in the library

### Протокол итерации

* Причина, по которой вы можете перебирать различные объекты, заключается в том, что существует определенный протокол (интерфейс):
```
>>> items = [1, 4, 5]
>>> it = iter(items)
>>> it.__next__()
1
>>> it.__next__()
4
>>> it.__next__()
5
>>> it.__next__()
Traceback (most recent call last):
 File "<stdin>", line 1, in <module>
StopIteration
>>>
```

* Взгляд изнутри на цикл `for`
```
for x in obj:
    # statements
```
* Под капотом
```
_iter = iter(obj)            # Получить объект итератора
while 1:
    try:
        x = _iter.__next__() # Получить следующий элемент
    except StopIteration:    # Больше нет элементов
        break
 # statements
 ...
```
* Любой объект, который поддерживает метод `iter()`, называется «**итерируемым**».

### Поддержка итерации

* Пользовательские объекты могут поддерживать итерацию
* Пример: обратный отсчет ...
```
>>> for x in countdown(10):
... print(x, end=' ')
...
10 9 8 7 6 5 4 3 2 1
>>>
```
* Для этого вы должны реализовать для объекта методы `__iter__()` и `__next__()`
* Пример реализации
```
class countdown(object):
    def __init__(self,start):
        self.start = start
    def __iter__(self):
        return countdown_iter(self.start)
class countdown_iter(object):
    def __init__(self, count):
        self.count = count
    def __next__(self):
        if self.count <= 0:
            raise StopIteration
        r = self.count
        self.count -= 1
        return r
```

