### настройка venv для Python

Для каждого проекта настраивается своя изолированная Python-среда, содержащая интерпретатор и сторонние библиотеки:

```
$ cd ~/project
$ python3 -m venv .
$ . bin/activate
(project)$ pip install -U pip
(project)$ pip install -U flask ply ...
(project)$ pip freeze >> requirements.txt
```

Затем нужно настроить отдельный интерпретатор в вашей IDE. Для Eclipse это делается в свойствах проекта по `rms > Properties > PyDev interpreter`. 