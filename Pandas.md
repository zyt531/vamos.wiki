# 1.读取文件
## 1.1读取CSV文件
### [read_csv](https://blog.csdn.net/Asher117/article/details/84980456)
```python
source=pd.read_csv('cutcsv.csv', encoding = 'utf-8'，mode='a',usecols=[0,1,2],nrows=4)
```
* 出现`UnicodeDecodeError: `报错，需要添加`encoding = 'gb18030'`
* [参数](https://blog.csdn.net/u010801439/article/details/80033341)：sep=';' 设定分隔符；header=None 不读取列名。
* mode 默认为w，a为追加模式。
* usecols=读取指定列
* nrows  在读取文件时，限制读取的行数

## 1.2读取excel文件
`pd.read_excel(io, sheet_name=0,header=0,skiprows=None,index_col=None,names=None,
                arse_cols=None,date_parser=None,na_values=None,thousands=None, 
                convert_float=True,has_index_names=None,converters=None,dtype=None,
                true_values=None,false_values=None,engine=None,squeeze=False,**kwds)`
https://blog.csdn.net/brucewong0516/article/details/79096633


## 1.3 格式转换
**二维列表转list**

```python
import pandas as pd
import numpy as np
df = pd.read_csv('mt.csv', encoding='utf-8')
A = df.values.tolist()    

df.values #讲dataframe转为ndarray 
```
### series转str/float
```python
#df.loc[1,2]得到的是Series，无法直接为别的量赋值
data.loc[i,'1_2']=df.loc[1,2].values #Series的值用value获取是常量
```
### series转Dataframe
```python
#groupby之后无论是计数还是求平均得到的结果都是Series格式，用以下方法转变成df输出
group=result_df_x.groupby('center_index').size().reset_index(name='order_amt') #为新列赋值，并写上列名
group_score=comments.groupby([comments['index']])['score'].mean().reset_index(level=None, drop=False, name=None, inplace=False) #列名=score
```
reset_index(level=None, drop=False, name=None, inplace=False) 重置索引
> level：删除给定级别的索引，默认删除所有

> drop=True不保留原来的index

> name：新列赋名。inplace是否修改源数据

# 2. 存储文件
## 2.1 to_csv
```python
source.to_csv('cut.csv',encoding='utf-8_sig',index=False) #source为dataframe格式
```
* 存储后中文字符为乱码，使用`encoding='utf-8_sig'`。

### 按行存储
```python
for i,row in df.iterrows():
    row=[list(row.values)]
    df_row=pd.DataFrame(row)
    df_row.to_csv(out_add,encoding='utf-8_sig',index=False,mode='a',header=None)  #输出文件地址，同文件夹下 
```
或者用loc从原表中定位，但是因为需要遍历原表，效率会低。
```python
for i,row in df.iterrows():
    a=df.loc[[i]]
    a.to_csv('cut.csv',encoding='utf-8_sig',index=False,mode='a',header=None)
```
## 2.2 to_excel
```python
df.to_excel('sx.xls',encoding='utf-8_sig',index=False)
```
# 3. 编辑Daraframe
## 3.1  数据准备
### 3.1.1 生成
```python
import numpy as np
df=pd.DataFrme()
df = pd.DataFrame(columns = ["ebayno", "p_sku", "sale", "sku"])
new_df=pd.DataFrame(columns=df.columns) #生成和df列相同的新df
df=DataFrame([[1.4,np.nan],[7,-4],[np.nan,np.nan],[0.75,-1.3]],index=['a','b','c','d'],columns=['one','two'])
```


### 3.1.2 格式转换
**时间格式**
```python
import datetime
import time
from datetime import datetime,date, timedelta
#字符串格式要与参数中时间格式要严格匹配
source['success_dt']=pd.to_datetime(source['success_dt'],format='%Y-%m-%d %H:%M:%S') #success_dt列的字符串转为时间格式
a=row['date']+timedelta(days=-7)#时间加减，a=row['date']的时间-7天
#datetime变字符串
profit_t1=datetime.strftime(pd.to_datetime(current_date)+timedelta(days=-365), "%Y%m%d")#输入时间字符串'20210101',输出：输入时间-365天的字符串

#按月分组，提取年，月
line.groupby([line['开票日期'].dt.year.rename('year'),line['开票日期'].dt.month.rename('month')])
df['time'].year    #返回年份

```
### 3.1.3 整列处理
**apply(function)实现整列处理**
```python
#根据1列数据生成新列
def merge_list(name):#根据指定符号分列并截取部分--选取split后列表多部分并用空格连接
    return ' '.join(name.split('_')[:-1])
new_data_all['product']=new_data_all['product'].apply(merge_list)
new_data_all['memory']=new_data_all['product'].str.split('_').str[-1] #选取split后的一部分

#根据多列数据生成新列
    def y1x1p(line):
        if line['进项年均业务量 x1']>=0:
            y1x1=2-math.exp(-3*abs(line['进项年均变化率x1~']))
        else:
            y1x1=math.exp(-3*abs(line['进项年均变化率x1~']))
        return y1x1
    basic_df_star123['y1x1p']=basic_df_star123.apply(y1x1p,axis=1) #axis=1指定了按行处理，不然按列，输入是Series
#传入多个参数并生成新列
def month_dif(sign_day,day,a): #计算13-日期与当前日期差
    #print(a)
    month_dif=13-12*(pd.to_datetime(day).year-sign_day.year)+(pd.to_datetime(day).month-sign_day.month) #计算月份差
    return month_dif
sign_df['month_dif']=sign_df['reg_month'].apply(month_dif,args=(current_date,'a')) #月份差权重 #传入一个元组作为参数，a为占位参数无实际作用。
```
使用pandas内置函数--.apply(function)，实现不遍历更改每行数据。

### 3.1.4 空值处理
**删除含空值行**
https://blog.csdn.net/dss_dssssd/article/details/82814673
```python
df=df.dropna(axis=0,subset=['Video ID / Hashtag'])
axis:
    axis=0: 删除包含缺失值的行
    axis=1: 删除包含缺失值的列
how: 与axis配合使用
    how=‘any’ :只要有缺失值出现，就删除该行货列
    how=‘all’: 所有的值都缺失，才删除行或列
thresh： axis中至少有thresh个非缺失值，否则删除
    比如 axis=0，thresh=10：标识如果该行中非缺失值的数量小于10，将删除改行
subset: list在哪些列中查看是否有缺失值
inplace: 是否在原数据上操作。如果为真，返回None否则返回新的copy，去掉了缺失值
```
**NaN值替换**
```python
df = df.fillna(value_to_replace_null)
```

**去重**
```python
df = df.drop_duplicates(
　　subset=['YJML','EJML'], # 去重列，按这些列进行去重
　　keep='first' # 保存第一条重复数据)
```




### 3.1.5 抽样
```python
data_train=data.sample(n=None, frac=0.8, replace=False, weights=None, random_state=None, axis=0)
#n是要抽取的行数。
#frac是抽取的比列。
#replace：是否为有放回抽样
#axis=0的时是抽取行，axis=1时是抽取列
```
### 3.1.6 关联
```python
new_data_all=pd.merge(recycle_data,shopout_data,how='outer',left_on=['product_brand_name','product','month'],right_on=['product_brand_name','product','month'])
```
https://blog.csdn.net/brucewong0516/article/details/82707492

## 3.2 遍历
### 3.2.1 获取列信息
```python
for i,row in df.iterrows(): #遍历行(元组)
    try:
        a=row['attrs']      #获取该行对应列信息
        count=row['total_count']
```
### 3.2.2 空值判断
对于dataframe数据，如果判断空值，需要用numpy.isnan()
```python
import numpy as np
for i,row in df.iterrows(): #遍历行(元组)
    if np.isnan(row['age']):
        row['age']=3
```


### 3.2.3 赋值-loc&iloc
df.loc[行号，列名]-可以为list
```python
a=df.iloc[[行索引]] #a=第i行数据，可以用追加形式存储进csv，来确保程序报错，也能将所有信息保存。
df.loc[i,'avg_count']=avg
df.loc[i,'attras']=str(attras)[1:-1].replace('\'','') #将attrs列内容替换为属性集合
df_new.loc[df_new['task_id']==i,'totaltime']=tt #为task_id=i的totaltime列，赋值tt
df.loc['cobra':'viper', 'max_speed'] # 返回两行1列数据
list=df.loc[df[col]==value].index #获取col列值为value的索引标签，返回一个列表
```
loc，iloc，ix的区别如下：
loc通过索引标签读取数据；iloc通过行号读取数据；
loc是根据dataframe的具体标签选取列，而iloc是根据标签所在的位置，从0开始计数。

* 通过loc赋值的时候，当被赋值的变量格式为dataframe和series的时候，需要`df.reset_index(drop=True)`重置索引标签，否则标签为[0,2,4]的数据会被赋值到表中[0,2,4]行，而不是连续的被放到[0,1,2]行。

## 3.3 列&行处理
### 3.3.1 删列
```python
DataFrame.drop(labels=None,axis=0, index=None, columns=None, inplace=False)

df.drop(['B','C'],axis=1,inplace=True) #按标签来删除列
df.drop([0,1],inplace=True) #按序号来删除行
```
参数说明：

> labels 就是要删除的行列的名字，用列表给定

> axis=1时，删列。否则，默认删行

> index 直接指定要删除的行

> columns 直接指定要删除的列

> inplace=False，默认该删除操作不改变原数据,inplace=True，则会直接在原数据上进行删除操作，删除后无法返回。
https://blog.csdn.net/weixin_44266650/article/details/88416718
* inplace需要设置为True，才在原有df的基础上删除。否则，要用`df_new=df_old.drop()`

### 3.3.2 增列
**新增单列/批量添加新列**
```python
#添加列
df['列名']=None
#批量新增列
col_list=['{}_{}'.format(a,'idelcost') for a in list(result_dic.keys())]+['{}_{}'.format(a,'idelprofit') for a in list(result_dic.keys())]#根据字典中key生成列名list
df2=pd.DataFrame(columns=col_list)
df_all=pd.concat([df1,df2],axis=1)
```

**固定位置增列**
基础命令：`df.reindex(columns=list('ABCDE'), fill_value=0)`

对于没有header的列表，可以为他新增列名（列名=索引），在列名中指定位置增加新列名，并重定义列表中的列，并赋值。
```python
df=pd.read_csv(filepath, delimiter=';',header=None,encoding='gb18030')
col_list=df.columns.tolist() #列名存为list
col_list.insert(new_col_index,len(col_list)) #列名中指定位置new_col_index插入新列名len（col_list)
df=df.reindex(columns=col_list,fill_value='20200316') #重定义列，并为新列赋值
df.to_csv('result.csv',sep=';',header=None,index=None)
```
* fill_value=指定值

### 3.3.3更改列名
```python
#1、修改列名a，b为A、B。
df.columns = ['A','B']
#2、只修改列名a为A,inplace=Ture,修改原数据
df.rename(columns={'a':'A'}, inplace=Ture)
```

### 3.3.4 插入行数据
`df = df.append(dframe1.loc[dframe1.p_sku == ps], ignore_index=True)  #忽略索引,往dataframe中插入一行数据`
```python
1.将另一数据表元素添加到新表
for i,row in df.iterrows():
    df1=df.append(row)  #向df1中添加row行
2.新建表，并把数据存在list中，转为Series，加入df
out_month_df=pd.DataFrame()
month_list=[name,month_time,month_cost,month_x1]
month_df=pd.Series(month_list)
out_month_df=out_month_df.append(month_df,ignore_index=True)

```

## 3.4 分组
```python
grouped = df['gmt_create'].groupby([df['task_id'],df['dt']]) #按task_id,dt分组
for i,j in grouped:
    print(i) #值为(task_id,dt)
    print(j) # j为该task_id,dt下所有的gmt_create记录
    s=j.min() #选取最小的时间
```
```python
group=df.groupby([df['id'],df['type']])
for i,j in group:
    print(i) #值为(task_id,dt)
    print(j) # 形式为包含符合条件的（所有列的dataframe）
    print(j['num']) #提取列数据，如果有多个，需要再加一个循环，才能用赋值获得数据
    s=j['num'].min() #和上面的s的赋值一样
```
区别：
对于上下两种groupby，针对不同的数据格式的提取：

对于单个数值的提取，第一种更加方便。对于dataframe形式的提取，第二种更加方便。

```python
#分组后统计行数并返回dataframe
df.groupby(['col1', 'col2']).size().reset_index(name='counts')
```



## 3.5 筛选
### 根据列值条件选取行
https://www.jb51.net/article/164863.htm
```python
# 多种条件的选取 用 &
df.loc[(df['column'] == some_value) & df['other_column'].isin(some_values)] #isin(),包含在在列表a里面
df.loc[~df['other_column'].isin(some_values)] #不包含在列表a里面
```
tips:多种条件，需要用括号括起所有条件。
### 根据列索引选取指定列
```python
df1=df[[0,2]]#选取索引为0，2位置的列
```
tips：需要使用索引列表形式，即索引外需要用方括号，这里有2个方括号。

## 3.6 计数
### 去重后对列值计数
=sql中的`select count(distinct(列名))`
```python
print(source['user_id'].drop_duplicates().count())
```
### 统计每行出现次数
https://blog.csdn.net/cyx441984694/article/details/85029009
```python
import pandas as pd
df=pd.DataFrame(["a","b","c","a","a",'b'],columns=["city"])
counts=df['city'].value_counts() #统计city列每个值出现的次数
#*******加条件限制**********
a=counts[counts>1] #展示city值出现超过1次的城市
b=list(df['city']).count('a') #统计a出现的次数
c=df['city'].str.contains('a').sum() #统计包含a的值出现的次数
```
### 分组后计数
```python
#统计分组后出现行数
groupby(["Name", "City"])[Val].size().reset_index(name=Size)
#统计分组后每组非(NaN)空数值数
df.groupby(["Name", "City"], as_index=False).count()
```
如果Name，City后的Val列值包括空值，count只统计非空Val值数量，size统计组内所有行数，包括空值

https://blog.csdn.net/missingdi/article/details/106982381

## 1. 排序
```python
df.sort_values(['AAA_cat','BBB_cat'],ascending=[0,1],inplace=True) 
#inplace:替换原始数据, ascending: 布尔型，默认为True,即升序
```
https://blog.csdn.net/u011412768/article/details/107251808



## 各种小代码

`df.columns.size`#计算列数

`df.shape[1]` #返回列数

`df.shape[0]/len(df)` #返回行数

`df.reset_index(drop=True)` #重置index

`list(df)/ df.keys()/ df.columns`#获取列名

`source['update_amt'].sum()` #求和

`df['sum_age'] = df['age'].cumsum()`#生成sum_age列=age累加

`a = df[(df.BoolCol==3)&(df.attr==22)].index.tolist()` #获取块的index列表