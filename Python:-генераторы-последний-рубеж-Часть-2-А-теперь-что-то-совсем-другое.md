# Python: генераторы последний рубеж 
# Часть 2 А теперь что-то совсем другое

## Общий мотив

* Рассмотрим следующее
```py
f = open()
...
f.close()
lock.acquire()
...
lock.release()
db.start_transaction()
...
db.commit()
start = time.time()
...
end = time.time()
```