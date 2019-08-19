## Cmd

команды [[Cmd]] выполняют внутреннюю функцию, определенную на Python, передавая ей контекст в качестве параметра:
```py
class Cmd(Active):
    def __init__(self,F):
        Active.__init__(self, F.__name__)
        self.fn = F
    def eval(self,ctx):
        self.fn(ctx)
```