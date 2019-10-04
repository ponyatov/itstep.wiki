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

### Support Files

* Files used in this tutorial are available here:\
http://www.dabeaz.com/generators/
* Go there to follow along with the examples

### An Introduction

* Generators are cool!
* But what are they?
* And what are they good for?
* That's what this tutorial is about

### Our Goal

* Explore practical uses of generators
* Focus is "systems programming"
* Which loosely includes files, file systems, parsing, networking, threads, etc.
* My goal: To provide some more compelling examples of using generators

### Disclaimer

* This isn't meant to be an exhaustive tutorial on generators and related theory
* Will be looking at a series of examples
* I don't know if the code I've written is the "best" way to solve any of these problems.
* Let's have a discussion

## Part I
## Introduction to Iterators and Generators

### Iteration

* As you know, Python has a "for" statement
* You use it to iterate over a collection of items
```
>>> for x in [1,4,5,10]:
... print(x, end=' ')
...
1 4 5 10
>>>
```
* And, as you have probably noticed, you can
iterate over many different kinds of objects
(not just lists)

