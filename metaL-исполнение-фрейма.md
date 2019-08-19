## metaL исполнение фрейма

```py
# ( frame -- ) выполнить фрейм
def EVAL(ctx):
    ctx.pop().eval(ctx)
```