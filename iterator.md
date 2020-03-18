# generator
generator中的yeild=return。
## next
### 执行过程：

第一个next调用，相当于启动生成器，会从生成器函数的第一行代码开始执行，直到第一次执行完yield语句后，返回yield后的值。

然后第二个next调用，进入生成器函数后，从yield语句的下一句语句开始执行，然后重新运行到yield语句，返回yield后的值。
### 语句：
`c = consumer()`
`n = c.next()`

## send





