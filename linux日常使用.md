### 退出postgres

`/q`

### 上传文件

`rz`

### 服务器上的文件拷贝给笔记本

`sz`
## 在Linux上下载数据大于1w的sql文件，并导出
大华场景
### 步骤
1. 把需要下载的数据生成一张新表（不需要加前缀且替换掉‘/’开头的）
2. 进入shell
cd odpscnd_public/bin/odpscmd
3.下载sql
tunnel download -fd "," -cn "_c3" table-name fileName ;

https://help.aliyun.com/document_detail/27833.html?spm=5176.11065259.1996646101.searchclickresult.78163863DjCIdc#title-gbj-67x-va3

4.下载txt
sz

## 大华数据库登录方式
1. 文件夹下选择人脸库

2. 选择7.58，进入，输入root，ssh，密码：YangchaoYue@19

3. 进入终文件：
```linux
ll           #列数所有文件
cd /home/    #进入home
ll
cd ./download/   #进入download
ls               #列出显式图片
```