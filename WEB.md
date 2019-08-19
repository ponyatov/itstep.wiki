## WEB `metaL` интерфейс

```py
#################################################################### ввод/вывод
class IO(Frame): pass
```
```py
############################################################### сетевые функции

class Net(IO): pass
```
```py
################################################################# web-интерфейс

class Web(Net):
    def __init__(self,V):
        Net.__init__(self, V)
        self.flask = __import__('flask')
    def eval(self,ctx):
        app = self.flask.Flask(self.val)
        app.run(host='127.0.0.1',port=8888,debug=True)
```
