# 数据类型
## 显示格式
### type&dtype
```python
arr=np.array([1,2,3]) 
print(arr) #[1 2 3]
print(type(arr)) #<class 'numpy.ndarray'>
print(arr.dtype) #int32
```
dtype显示数组元素类型，type显示数据类型。

## 格式转换

### item()
单元素np格式转为普通格式
```python
# numpy.float64 转换 float
arr[0].item() #需要切片
type(np.float64(0).item()) # <type 'float'>
```
### astype
改变整个数组格式
```python
arr=np.array([1,2,3])
float_arr=arr.astype(np.float64)
print(float_arr.dtype) #float64
```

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