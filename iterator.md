## [迭代器](https://blog.csdn.net/DucklikeJAVA/article/details/73612631)
### 单个迭代器：
单个迭代器整个类只能调用一次_iter_,如果需要2次调用，需要再次使`s1 = Squares(1, 4)`

```python
class Squares：
    def __init__(self, start, stop):
        self.value = start - 1
        self.stop = stop
        print("s1 init ---- ", start, stop)
    def __iter__(self):
        print('s1: _iter_')
        return self

    def __next__(self):
        print("s1: _next_")
        if self.value == self.stop: #####停止条件
            raise StopIteration
        self.value += 1
        return self.value ** 2
```
调用：
`s1 = Squares(1, 4)` 只调用init

`print([x for x in s1])` 调用iter， 调用next多遍直到满足终止条件。
### 多个迭代器
整个迭代器可以被多次调用，但不需要输入`s2 = Squares2(1, 4)`
```python
class Squares2:
    def __init__(self, start, stop):
        self.start = start
        self.value = start - 1
        self.stop = stop
        print("init: ", start, stop)
    def __iter__(self):
        print("__iter__ -- ")
        return Squares2(self.value + 1, self.stop)  ####和单个迭代器的区别=在该循环结束时，执行了`s2 = Squares2(1, 4)`
    def __next__(self):   
        print("__next__")
        if self.value == self.stop:
            raise StopIteration
        self.value += 1
        return self.value ** 2
```
调用：

    s2 = Squares2(1, 4) #调用init
    print([x for x in s2]) #调用iter，循环执行next多遍
    print([x for x in s2]) #调用iter，循环执行next多遍