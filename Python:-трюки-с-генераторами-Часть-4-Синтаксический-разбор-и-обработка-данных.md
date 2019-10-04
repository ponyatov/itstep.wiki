# Python: трюки с генераторами
# Часть 4 Синтаксический разбор и обработка данных

## Проблема программирования
***
Журналы веб-сервера состоят из разных столбцов данных. Нужно отпарсить каждую строку в полезную структуру данных, которая позволяет нам легко просматривать различные поля.
***
```
81.107.39.38 - - [24/Feb/2008:00:08:59 -0600] "GET ..." 200 7587
```
преобразуется в объект с полями
```
host referrer user [datetime] "request" status bytes
```

## Парсинг с Regex

* Давайте прогоним строки через парсер регулярных выражений
```
logpats = r'(\S+) (\S+) (\S+) \[(.*?)\] '\
          r'"(\S+) (\S+) (\S+)" (\S+) (\S+)'
logpat  = re.compile(logpats)
groups  = (logpat.match(line) for line in loglines)
tuples  = (g.groups() for g in groups if g)
```
* Это генерирует последовательность кортежей
```
('71.201.176.194', '-', '-', '26/Feb/2008:10:30:08 -0600', 'GET', '/ply/ply.html', 'HTTP/1.1', '200', '97238')
```

## Комментарий к кортежу

* Я вообще не люблю обработку данных на кортежах
* Во-первых, они иммутабельные -- поэтому вы не можете изменить данные
* Во-вторых, чтобы извлечь определенные поля, вы должны запомнить номер столбца, что раздражает, если столбцов много.
* В-третьих, существующий код ломается, если вы измените количество полей

## Кортежи в словари

* Давайте превратим кортежи в словари
```
colnames = ('host','referrer','user','datetime','method','request','proto','status','bytes')
log      = (dict(zip(colnames, t)) for t in tuples)
```
* Это создает последовательность именованных полей
```
{ 'status'  : '200',
   'proto'  : 'HTTP/1.1',
 'referrer' : '-',
 'request'  : '/ply/ply.html',
   'bytes'  : '97238',
 'datetime' : '24/Feb/2008:00:08:59 -0600',
    'host'  : '140.180.132.213',
    'user'  : '-',
  'method'  : 'GET'}
```

## Преобразование поля

* Возможно, вы захотите отобразить определенные поля словаря с помощью функции преобразования (например, `int()`, `float()`).
```
def field_map(dictseq, name, func):
    for d in dictseq:
        d[name] = func(d[name])
        yield d
```
* Пример: преобразование нескольких значений полей
```
log = field_map(log, "status", int)
log = field_map(log, "bytes",
      lambda s: int(s) if s !='-' else 0)
```
* Создает словари преобразованных значений
```
{ 'status'  : 200,
...
   'bytes'  : 97238,
...
  'method'  : 'GET'}
```
* Опять же, это всего лишь один большой конвейер обработки

## Результирующий код одним куском

```
from pathlib import Path

lognames = Path('www').rglob('access-log*')
logfiles = gen_open(lognames)
loglines = gen_cat(logfiles)
groups   = (logpat.match(line) for line in loglines)
tuples   = (g.groups() for g in groups if g)
colnames = ('host','referrer','user','datetime','method','request','proto','status','bytes')

log      = (dict(zip(colnames, t)) for t in tuples)
log      = field_map(log,"bytes",
           lambda s: int(s) if s != '-' else 0)
log      = field_map(log,"status",int)
```
