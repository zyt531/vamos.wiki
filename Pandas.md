# 读取文件
## 读取CSV文件
```python
source=pd.read_csv('cutcsv.csv', encoding = 'gb18030')
```
* 出现`UnicodeDecodeError: `报错，需要添加`encoding = 'gb18030'`