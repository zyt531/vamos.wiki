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
```python
source.to_csv('cut.csv',encoding='utf-8_sig') #source为dataframe格式
```
* 存储后中文字符为乱码，使用`encoding='utf-8_sig'`。


