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
### 用处
支持协程

## 区别
* c.next() 和 c.send(None) 作用是一样的。
* 第一次调用时，请使用next()语句或是send(None)。使用send发送一个非None的值会出错，因为没有Python yield语句来接收这个值。
* 除非 yield 左边直接跟着等号（不准确），否则必须用扩号括起来。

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
***              #循环开始
0                #第一个next运行到yield，返回num 0并输出
----------------------
receive: None    #从yield下一条开始执行，next不会为receive赋值
extraNone
***              #重新循环
1                #运行到yield，返回num 1并输出
----------------------
receive: None    #从yield下一条开始执行，next不会为receive赋值
extraNone
***              #重新循环
2                #运行到yield，返回num 2并输出
----------------------
receive: 111    #将（yield num）视为整体赋值为111，receive=111
extra111
***             #重新循环
3               #运行到yield，返回num 3并输出
----------------------
receive: 222    #将（yield num）视为整体赋值为222，receive=222
extra222
***             #重新循环
4               #运行到yield，返回num 4并输出
```

# yield from
## 基本用处：
用于组合多个generator。

```python
def odds(n):
    for i in range(n):
        if i % 2 == 1:
            yield i

def evens(n):
    for i in range(n):
        if i % 2 == 0:
            yield i

def odd_even(n):
    yield from odds(n)
    yield from evens(n)
#############如果不同yield from#############
def odd_even(n):
    for x in odds(n):
        yield x
    for x in evens(n):
        yield x
############################################
for x in odd_even(6):
    print(x)
```
## [实际用处](https://blog.csdn.net/qq_27825451/article/details/85244237?depth_1-utm_source=distribute.pc_relevant.none-task&utm_source=distribute.pc_relevant.none-task)
对 yield from 结构来说，解释器不仅会捕获 StopIteration 异常，还会把return返回的值或者是StopIteration的value 属性的值变成 yield from 表达式的值，即上面的result。

对下图例子，如果不使用yeild from，i==2时，直接终止程序，不会print‘我被迫中断了’。
```python
def my_generator():
    for i in range(5):
        if i==2:
            return '我被迫中断了'
        else:
            yield i
 
def wrap_my_generator(generator):  #定义一个包装“生成器”的生成器，它的本质还是生成器
    result=yield from generator    #自动触发StopIteration异常，并且将return的返回值赋值给yield from表达式的结果，即result
    print(result)
 
def main(generator):
    for j in generator:
        print(j)
 
g=my_generator()
wrap_g=wrap_my_generator(g)
main(wrap_g)  #调用
'''运行结果为：
0
1
我被迫中断了
'''
```

# 查看生成器状态：
协程有四种状态，分别是：

> GEN_CREATED：等待执行，即还没有进入协程

> GEN_RUNNING：解释器执行（这个只有在使用多线程时才能查看到他的状态，而协程是单线程的）

> GEN_SUSPENDED：在yield表达式处暂停（协程在暂停等待的时候的状态）

> GEN_CLOSED：执行结束（协程执行结束了之后的状态）

```python
from inspect import getgeneratorstate
print("生成器初始状态为:{0}".format(getgeneratorstate(g))) 

------------output:------------

生成器初始状态为:GEN_CREATED

```