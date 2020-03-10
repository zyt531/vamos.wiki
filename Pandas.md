# 读取文件
## 读取CSV文件
### [read_csv](https://blog.csdn.net/Asher117/article/details/84980456)
```python
source=pd.read_csv('cutcsv.csv', encoding = 'utf-8')
```
* 出现`UnicodeDecodeError: `报错，需要添加`encoding = 'gb18030'`

**裁剪csv文件**
```python
source=pd.read_csv('cutcsv.csv', encoding = 'utf-8',nrows=4) #在读取文件时，限制读取的行数
```
使用参数nrows限制读取行数，如上读取列名+4行数据。

# 存储文件
## to_csv
```python
source.to_csv('cut.csv',encoding='utf-8_sig',index=False) #source为dataframe格式
```
* 存储后中文字符为乱码，使用`encoding='utf-8_sig'`。
## to_excel
```python
df.to_excel('sx.xls',encoding='utf-8_sig',index=False)
```
# 编辑Daraframe
## 遍历
### 获取列信息
```python
for i,row in df.iterrows(): #遍历行(元组)
    try:
        a=row['attrs']      #获取该行对应列信息
        count=row['total_count']
```
### 赋值-loc&iloc
df.loc[行号，列名]-可以为list
```python
        df.loc[i,'avg_count']=avg
        df.loc[i,'attras']=str(attras)[1:-1].replace('\'','') #将attrs列内容替换为属性集合
```
loc，iloc，ix的区别如下：
loc通过索引标签读取数据；iloc通过行号读取数据；
loc是根据dataframe的具体标签选取列，而iloc是根据标签所在的位置，从0开始计数。

## 删除列&行
### 删列
```python
df.drop(columns=['attrs'],axis=1,inplace=True)
```
axis=1时，删列。否则，删行。
* inplace需要设置为True，才在原有df的基础上删除。否则，要用`df_new=df_old.drop()`