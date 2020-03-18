generator中的yeild=return。
# next和send的区别
## next
### 执行过程：
第一个next调用，相当于启动生成器，会从生成器函数的第一行代码开始执行，直到第一次执行完yield语句后，返回yield后的值。

然后第二个next调用，进入生成器函数后，从yield语句的下一句语句开始执行，然后重新运行到yield语句，返回yield后的值。
### 语句：
`c = consumer()`
`n = c.next()`

## send
### 执行过程：
（yield 及后面的内容）整体被视为一个表达式，send的内容会作为这个表达式的值。上一条指令return后，send为yield语句赋值后，继续执行yield下一条语句，直到重新运行完yield语句。

## 区别
* c.next() 和 c.send(None) 作用是一样的。
* 第一次调用时，请使用next()语句或是send(None)。使用send发送一个非None的值会出错，因为没有Python yield语句来接收这个值。

例子：
```python
def generator():
    num=0
    while True:
        print('***')
        receive=yield num
        print('receive:',receive)
        print('extra'+str(receive))
        num+=1
 
 
g=generator()
print(next(g))
print('----------------------')
print(next(g))
print('----------------------')
print(next(g))
print('----------------------')
print(g.send(111))
print('----------------------')
```
Output：
```python
***
0
----------------------
receive: None
extraNone
***
1
----------------------
receive: None
extraNone
***
2
----------------------
receive: 111
extra111
***
3
----------------------
receive: 222
extra222
***
4
```




