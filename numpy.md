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

### 数组和DataFrame互换
```python
np.array(df) #datafame转换成array
df.values #datafame转换成array
pd.dataframe(array) #array转换成dataframe
```



## 数据显示
### 根据位置筛选部分数组元素
```python
a=[True,False,True]
b=[[30,31],[20,21],[10,11]]
a=np.array(a)
b=np.array(b)
print(b[[0,1,0],0]) #output:[30 20 30],输出数组第0，1，0个元素的第0个子元素作为array
print(b[a,0]) #output:[30 10],输出数组第0，2个元素的第0个子元素作为array
```
可以用来画聚类的二维图

### 改变数组形状
```python
a = np.array([1, 2, 3，4])
b = a.reshape((2,2)) #数组变为2行2列的2维数组
a = a.reshape(-1) #可以将数组平摊为1行
a = a.reshape(-1, 1) #-1表示任意行数，1表示1列  #行转列
a = a.reshape(-1, 2) #行数任意，2列
```
reshape():用来改变数组形状
通过reshape生成的新数组和原始数组公用一个内存，也就是说，假如更改原始数组a的元素，另一个数组b也将发生改变 


# 矩阵运算
## 数组堆叠
https://blog.csdn.net/csdn15698845876/article/details/73380803
### 水平堆叠hstack
```python
np.hastack((a,b))

cluster1=np.random.uniform(0.5,1.5,(2,10)) #范围0.5-1.5,尺寸2*10--第一类
cluster2=np.random.uniform(3.5,4.5,(2,10)) #第二类
X=np.hstack((cluster1,cluster2)).T #水平堆叠数组
```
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
## 统计计算
```python
def func(x, a, b):
        return a*np.log(x)+b
y=sign_df['fin_user'].values
pre_y = func(x, *popt)
abs_error = pre_y-y #误差
SE = np.square(abs_error) # squared 平方
    MSE = np.mean(SE) # mean 平均值
    RMSE = np.sqrt(MSE) # sqrt 开方
    Rsquared = 1.0 - (np.var(abs_error) / np.var(y)) #R方 var：方差
```

# 随机生成模块numpy.random
https://www.cnblogs.com/oddcat/articles/9633771.html
## 简单随机数
```python
np.random.rand(2,3) #产生2行三列均匀分布随机数组
np.random.randn(3,3) #三行三列正态分布随机数据
np.random.randint(1,100,[5,5]) #(1,100）以内的5行5列随机整数
np.random.random(10) #(0,1）以内10个随机浮点数
```
## 随机排列


## 指定分布
```python
#均匀分布
np.random.uniform(0.5,1.5,(2,10)) #范围0.5-1.5,尺寸2*10
```
## 生成器


# 小案例
### 将ndarray按行存储在Dataframe中
使用场景：多元回归系数输出
```python
theta_df=pd.DataFrame(index=[0],columns=data.columns.tolist()[1:-2]) #设置df列名
final_theta_t=final_theta.T #转置ndarray
for i in range(1,len(final_theta_t)):
    theta_df.iloc[0,i-1]=final_theta_t[i].item() #循环填充df
theta_df.to_csv('theta.csv',encoding='utf-8_sig',index=False)
```