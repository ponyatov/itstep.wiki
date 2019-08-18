# Skynet

### Which programming language will be best for making Skynet, and why?
https://qr.ae/TWrO0g
### Какой язык программирования лучше всего подойдет для создания Skynet и почему?

Для Skynet определенно необходима модель вычислений, специально предназначения для приложений ИИ (искусственного интеллекта). Последние 50 лет для таких задач [[Lisp]] и [[Prolog]] рассматривались как готовые к использованию языки и абстрактные машины. Но они показали очень скромные результаты.

Я думаю, что первое, что мы должны добавить в современную разработку программного обеспечения, -- это инструменты, предназначенные для [[представления знаний и логического вывода на них|KRR]]. Я чувствую недостаток таких инструментов в повседневной работе (во встроенной разработке), когда не могу описать свои идеи на популярных языках программирования, потому что в этих языках нет средств, позволяющих мне описать концепции программного обеспечения, которое я делаю.

I think that the first thing we must see in modern software development is tools targets on knowledge representation and reasoning. I feel the lack of such tools in everyday work (in embedded development) when I can't describe my ideas in mainstream programming languages because there are no features which allow me to describe concepts of the software I make.

Also, I think that programming languages not needed at all. The goal of them to describe software structure and behavior, but factically we need only some data structure to do it. It does not matter what tools we use to construct this structure -- is it programming language, some visual tools, or other executable data structure that produces and transform this target structure.

If you want to research, first look on Marvin Minsky frame model. I played with it some time, and it shows a native representation for attribute grammar structures, and OOP features from the roots. So right now we can represent any program in any existing programming language using the framed form. Also, you need some abstract machine to run these object frame graphs -- some interpreter, written in any mainstream language you prefer (I use Python), which able to make these data structure to be executable. Maybe we need some tool to make it persistent between multiple interpreter runs and share between many computing nodes. Definitely, it must be some object database, maybe ZopeDB is one of the candidates for the Python environment.

Another mechanics we must to have is the inference engine which able to deduct across frame object graphs and some tool to visualize these structures to be human-friendly. I look on Yield Prolog as a base for such inference engine, but it is not the fact that Prolog model is capable to do things required for semantic AI. I want especially note and distinct semantic AI and Machine Learning rock these days. They differ like formula-based analytic math vs numerical computations. Factically, ML is numerical methods. They work but have the same lacks like numerical model comparing to analytical math ideal solutions.

And, the last step is creating nextgen Internet which acts as a globally distributed network of knowledge, which uses not texts and gluks as now Web x.0, but pure knowledge representation form both to store it, search over it in a semantic network way, and render to represent in a human-readable and computer-executable forms (source code generation, documentation, concept schemes,..)

The whole knowledge representation is built as a directed graph of objects inherited from base Frame class:
```
class Frame:
    def __init__(self,V):
        self.type = self.__class__.__name__.lower()
        self.val  = V
        self.slot = {}
        self.nest = []
        self.ref  = 0
    def __repr__(self):
        return self.dump()
    def dump(self,depth=0,prefix=''):
        tree = self._pad(depth) + self.head(prefix)
        if not depth: Frame._dumped = []
        if self in Frame._dumped: return tree + ' _/'
        else: Frame._dumped.append(self)
        for i in self.slot:
            tree += self.slot[i].dump(depth+1,prefix=i+' = ')
        for j in self.nest:
            tree += j.dump(depth+1)
        return tree
    def head(self,prefix=''):
        return '%s<%s:%s> @%x' % (prefix,self.type,self._val(),id(self))
    def _pad(self,depth):
        return '\n' + '\t' * depth
    def _val(self):
        return str(self.val)
    
    def __getitem__(self,key):
        return self.slot[key]
    def __setitem__(self,key,that):
        self.slot[key] = that ; return self
    def __lshift__(self,that):
        self[that.val] = that ; return self
    def __floordiv__(self,that):
        return self.push(that)
    
    def push(self,that):
        self.nest.append(that) ; return self
```

* type holds object class (the string used not only for demonstration but also PLY parser library requires this field as a token type indicator)
* val is value: any scalar data type available in your implementation language
* slot is a string-keyed associative array binds names to Minsky slots -- slot name points to other Frame class instance forming frame network.
nest means nested: I added this as it was required to represent any ordered data, including branches of AST parsing trees (see any computer language design tutorial)
* ref is a reference counter required for dynamic memory arbitration if your implementation language does not have automatic memory management itself (say C++)

```
hello = Frame('hello') ; hello // hello ; hello << hello
print(hello)
```

As you see, this is not a programming language, but the universal form of data builds and runs over any existing programming environment, say Python. This data structure can be executed by an interpreter, so I called this model as EDS: Executable Data Structure.

This KR&R structure is native for any programming language/environment, notably simple to process, and easy to read for human ever in a text tree dump form:
```
<frame:hello> @7f1569ddec88
	hello = <frame:hello> @7f1569ddec88 _/
	<frame:hello> @7f1569ddec88 _/
```
I will not write the tutorial here (ask me if you want it in Quora pages), here I must justify the model used for the question topic. This Marvin Minsky's frame model extended with ordering

is uniform, and
targeted primarily for semantic AI implementation and knowledge representation and reasoning.
Your data structure can transform other data structure, and do it on itself, so metaprogramming is the first-class method. Depending on how you implement your EDS interpreter, you are not limited only with imperative programming paradigm. It will be much much powerful with structural pattern matching, and Prolog-like unification (see YeldProlog mentioned above).