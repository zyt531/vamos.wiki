# 文件读取
## csv文件读取
### csv to dataframe
```python
df=pd.read_csv('010619shuxing.csv', encoding='utf-8') 
```
* 读取数据加`encoding='utf-8'`防止乱码
### 按行裁剪csv
```python
source=pd.read_csv('010619shuxing.csv', encoding='utf-8',nrows=n)
```
# 文件存储
## to_csv
`source.to_csv('cut.csv',encoding='utf-8_sig',index=False)`
裁切csv时index设置为False，新表才和原表一样。
* 设置encoding防止中文乱码问题。
## to_excel
`df.to_excel('sx.xls',encoding='utf-8_sig',index=False)`




