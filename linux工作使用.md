
### 内存总量/cpu总量
free/top

### 退出postgres

`/q`

### 上传/下载文件

`rz`
`sz 文件path`

### 将这个服务器的内容拷到另一个

`scp -rp multizj.csv 15.75.7.58:~` #拷到地址为15.75.7.58的根目录~


## 查看个数/大小
### 查看文件夹中文件数目
`ls folder(文件夹名)|wc -l`

### 查看当前目录下，名字中包括prepare的txt的总行数
`cat *prepare* | wc -l`

### 查看单个目录下行数
wc -l a.txt

### 查看文件大小
`du -sh *`

## 压缩
### 普通压缩
`zip -r -q black_0324(压缩包名) 1585049602482(文件夹名)`
### [分卷压缩](https://blog.csdn.net/baggio1006/article/details/17503113)
tar -czf - proc(文件名) | split -b 2m -d - proc.tar.gz

### 删除带有固定字符串的一般文件
`find ./ -type f -name "*.txt" -ok rm {} \;`

### python文件快捷键
`：290 #跳到290行`
`/ main #跳到main函数`


## 在Linux上下载数据大于1w的sql文件，并导出
大华场景
### 步骤
1. 把需要下载的数据生成一张新表（不需要加前缀且替换掉‘/’开头的）

2. 进入shell
`cd /root/odpscmd_public/bin/`
`./odpscmd #运行程序`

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

# 运行python计算MD5

`cd /home/docker/ossMd5` #程序存在这里

将需要读取的txt存储在这个路径下面

`vim queueTest.py` #提前修改输入文件名，按esc-->:wq保存退出

`docker ps ` #运行python文件，放在镜像里运行

`docker exec -it 56c bash`

进入docker，`cd /home/ossMd5/`

运行python, `python queueTest.py`

退出docker exit

文件会存储在 home/docker/outer/下，40个进程会存储为40个txt。

输入：`cat *txt>result.txt` 将所有txt合并到一起。

上传到数据库，新建数据表，用string，上传，tunnel upload -fd " " /home/docker/outer/result.txt black_md5;

# 大华下载图片

从7.58进入86 `ssh s86`

`cd /home/utils/download/`

`vim config.properties`  #更改配置，分文件夹要使用txt，分割符是tab，就写\t，是空格就打空格

分文件夹的话，用本地文件。（txt:url+name+folderpath）

`java -jar downloadImg-1.0-SNAPSHOT.jar`

打包文件 `zip -r -q black_0324(压缩包名) 1585049602482(文件夹名)`

上传oss `/home/utils/ossutil64 cp black.zip(压缩包名) oss://rlk-train/black/black.zip(上传地址)`

cd date

### bash文件自动化下图

vim 建立文件，并编写文件 

`chmod a+x 文件名` 为文件授权

如果循环读取txt，用`vi 文件名`生成txt，再讲文字从notepad里复制过去。（别用记事本，乱码）

```linux
#!/bin/bash


for i in $(cat ./info.txt);


do


echo "你输入的表名是: $i"

cd /home/utils/download

sed -i "s#odps.in.table=.*#"odps.in.table=$i#g config.properties


echo "开始下载图片...."

java -jar downloadImg-1.0-SNAPSHOT2.jar

if [ $? -eq 0 ] ; then
		
echo "图片下载完成,正在压缩文件......"
                
cd /home/download/
		
zip -r -q $i".zip" *
		
echo $i".zip" 
		
echo "$i.zip 文件压缩完成,正在上传文件到rlk-train/gjzj/目录下..."
		
/home/utils/ossutil64 \cp -rf $i".zip" oss://rlk-train/gjzj/$i".zip";
		
echo "文件上传完成,正在清空已上传文件..."
		
rm -rf /home/download/*
		
echo "文件清空完成!"

fi


echo "----end-----"

```

### 绿网
服务器地址忘了，试试240
修改config.json，对应表名，列名
java -jar engine-1.0-SNAPSHOT.jar -j init_fjrl_1227
合并结果，prepare.txt
在后台跑 `nohup java -jar engine-1.0-SNAPSHOT.jar -j init_fjrl_1227 &`
查看进度 `vim nohup.out` ---`/worker`
