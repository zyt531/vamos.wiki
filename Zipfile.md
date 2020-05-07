# 压缩文件夹
```python
import os
import zipfile
def zip_folder(zippath,outpath):
    with zipfile.ZipFile(outpath,'w') as z:#打开输出文件开始写入
        for home,dirs,files in os.walk(zippath):#循环读取输入文件夹内所有文件
            for file in files:
                z.write(''.join((home,'\\',file)))#对所有文件，压缩路径
                
 
zippath=带压缩文件夹路径
outpath=os.path.join(os.path.abspath('.'),'压缩包名.zip')
zip_folder(zippath,outpath)

```