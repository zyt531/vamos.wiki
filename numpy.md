# 数据类型

# 矩阵运算
## 矩阵乘法
### @
```python
tz=[[1,2],[2,2],[3,2],[4,2]]
X=np.array(tz)

xs=[1,1]
theta = np.array(xs)

inner = X @ theta
inner2= X @ theta.T
inner=inner2   #@前的矩阵必须是m*n的，@后的矩阵会自动调整是否需要转置，所以theta和theta.T的结果是一样的
```