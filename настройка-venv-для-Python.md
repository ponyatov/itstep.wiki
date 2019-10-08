### настройка venv для Python

Для каждого проекта настраивается своя изолированная Python-среда, содержащая интерпретатор и сторонние библиотеки:

```sh
$ cd ~/project
$ python3 -m venv .
$ . bin/activate
(project)$ pip install -U pip
(project)$ pip install -U flask ply ...
(project)$ pip freeze >> requirements.txt
```
при клонировании / git pull существующего проекта
```
(project)$ pip install -U -r requirements.txt
```

Затем нужно настроить отдельный интерпретатор в вашей IDE. Для Eclipse это делается в свойствах проекта по * `rms > Properties > PyDev interpreter`
* `click here to configure interpreter not listed`
* `open interpreter preferences page`
* `browse for python.exe`, укажите файл `project/bin/python3`
* `interpeter name` укажите в формате `<project>_py3` в частности `itstep_py3`
* `pythonpath > select all`
* `itstep_py3 > Apply and Close`
* `PyDev interpreter > Interpreter > itstep_py3 > Apply and Close`

допишите в [[.gitignore|gitignore]]:

```
bin/
lib/
lib64
share/
pyvenv.cfg
```

```make
.PHONY: venv install update requirements.txt

venv:
	python3 -m venv .
	echo "run . bin/activate"

install: update

update:
	pip install -U pip
	pip install -U -r requirements.txt

requirements.txt:
	pip freeze | grep -v 0.0.0 > $@
```
