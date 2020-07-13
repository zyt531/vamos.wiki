# Head First Java

## chapter 3:
### 易错点
```java
        hp[3]=hp[1];//hp[3].id=1
        System.out.println("hp[3],"+hp[3].id);
        hp[1].id=100;
        System.out.println("hp[1],"+hp[1].id);
        System.out.println("hp[3],"+hp[3].id);
        //如果更改hp[1]=null,hp[3]不变，hp[3].id=1；如果更改hp[1].id=100，hp[3].id=100；
```
更改引用变量hp[1]，hp[3](=hp[1])不变，因为它指向的堆没有改变。

更改hp[1].id等于更改了堆，另一个引用变量hp[3]会改变。