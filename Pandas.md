# 读取文件
## 读取CSV文件
### [read_csv](https://blog.csdn.net/Asher117/article/details/84980456)
```python
source=pd.read_csv('cutcsv.csv', encoding = 'gb18030')
```
* 出现`UnicodeDecodeError: `报错，需要添加`encoding = 'gb18030'`