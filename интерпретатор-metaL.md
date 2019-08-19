## интерпретатор metaL

Объекты класса [[Symbol]] имеют в `metaL` особую роль -- это тип токенов по умолчанию, для них интерпретатор ищет в словаре существующее определение по имени символа, и запускает найденную структуру в текущем [[контексте|Context]].

```py
########################################################## интерпретатор команд
```
```py
# ( -- token ) парсер выделяет один токен из входного потока
def WORD(ctx):
    token = lexer.token()
    if token: ctx // token
    return token 
```
```py
# ( symbol:token -- found | token ) поиск в словаре по имени
def FIND(ctx):
    token = ctx.pop()
    try:   ctx // ctx[token.val]  ; return True
    except KeyError: ctx // token ; return False
```
### [[metaL исполнение фрейма]]
```py
# ( frame -- ) выполнить фрейм
def EVAL(ctx):
    ctx.pop().eval(ctx)
```
```py
# ( str -- ... ) интерпретатор строки как команды metaL
def INTERPRET(ctx):
    lexer.input(ctx.pop().val)
    while True:
        if not WORD(ctx): break
        if isinstance(ctx.top(), Symbol):
            if not FIND(ctx): pass
        if ctx.compile:
              COMPILE(ctx)
        else: EVAL(ctx)
```
```py
# Read-Eval-Print-Loop
def REPL(ctx):
    while True:
        print(ctx)
        try:             ctx // String(input('\nok> ')) ; INTERPRET(ctx)
        except EOFError: BYE(ctx)
```

```
<context:metaL> @7f7a2d3cf6a0 #0

ok> 123 fdsf

<context:metaL> @7f7a2d3cf6a0 #0
	<integer:123> @7f7a2d3cf710 #1
	<symbol:fdsf> @7f7a2ceb2710 #1

ok> Ctrl-D exit...
```

