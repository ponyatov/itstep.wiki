## визуализация в `metaL`

Визуализация реализована через [[WEB]] с использованием библиотеки [[GOjs]].

Запускается через http://127.0.0.1:8888/plot/

![](plot.png)

Реализация довольно сложная, включает
* специальный метод рекурсивного обхода дерева фреймов:
```py
class Frame:
    def plot(self,depth=0,parent=None,link=None):
        nodes = ''
        par = ''
        if parent: par = ', parent:0x%x ' % id(parent)
        if link: par += ', link:"%s" ' % link
        def key(what):
            return '\n{ key: 0x%x, head:"%s:%s" %s },' % \
                (id(what),what.type,what._val(),par) 
        nodes += key(self)
        if not depth: Frame._ploted = []
        if self in Frame._ploted: return nodes
        else: Frame._ploted.append(self)
        for i in self.slot:
            nodes += self.slot[i].plot(depth+1,parent=self,link=i)
        count = 0
        for j in self.nest:
            count += 1
            nodes += j.plot(depth+1,parent=self,link=count)
        return nodes    
```
* набор шаблонов [[Jinja2]] для [[Flask]]
```html
* подгружаемую внешнюю библиотеку [[GOjs]]
