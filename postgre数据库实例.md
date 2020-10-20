### 合并多行属性
多列合并为数组，数组转为字符串
```sql
select array_to_string(
                        array(--合并列a，b为一列，以数组方式体现
                               select column a ||':'|| column b as ab from table x),chr(59))--将数组变成字符串，a和b用分号分隔
```
concat_ws
```sql
select concat_ws('分隔符',column a,column b);
```

### 根据A列内容，将对应的b列内容分别放置在c，d列
用于数据透视表，统计不同日期的总值
```sql
select *,
case when a='A' then c3  end as a1,--将a列值为A的c3列内容，放置在a1列
case when a='B' then c3  end as a2,
case when a='C' then c3  end as a3
from table x;--表x有3列，select后数据为表x+a1,a2,a3，共6列
```
### 利用第二个表信息给第一个表打标签
```sql
with Alist as 
(
	select s.a from generate_series(1,100,1) as s(a)-- 0-100的数字，等差1：1,2,3,4,5,6....100
)
,Blist as 
(
	select s.b from generate_series(1,100,3) as s(b)-- 0-100数字，等差3：1,4,7,10,13....100
)
select  a,
	case when exists(select 1 from Blist where Blist.b = Alist.A) then 1 else 0 end as flag-- 如果Alist中的值在Blist能找到，则标记1，否则标记0
from Alist
```