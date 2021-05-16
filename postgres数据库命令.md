## 创建函数
```sql
drop function if exists Reg(in x float,in y float,out a float,out b float);
create function Reg(in x float,in y float,out a float,out b float) as  
$$
	select 2*$1+3*$2,$1+$2
$$ language SQL;
select Reg(2,1);

--输出结果（7，3）
```
$$ 意思是 实际代码的开始，当遇到下一个 $$ 的时候，为代码的结束

# 基本语法
## with
### CET表达式
```sql
with v_product as 	
(
	select * from dim.dim_product where product_category_id = 1 
)
, v_sku as 
( 
	select * from dim.dim_product_sku where product_sku_name like '%iPhone%' 
) 

select v_sku.product_sku_name,v_product.product_id,v_product.product_category_name
from v_sku
join v_product on v_sku.product_id = v_product.product_id
limit 10;
```
With语句引用了表表达式或者CTEs(一种临时数据的存储方式)，可以看做是一个查询语句的临时表。

https://blog.csdn.net/u013452335/article/details/81946192
## case when
```sql
select *,
case when c1='A' then 'a'  
 when c1='B' then 'b'
 when c1='C' then 'c'  
end as day1
from zyt;--生产day1列，根据c1列数值赋值a，b，c

select *,
case when a='A' then c3  end as a1,--将a列值为A的c3列内容，放置在a1列
case when a='B' then c3  end as a2,
case when a='C' then c3  end as a3
from table x;--表x有3列，select后数据为表x+a1,a2,a3，共6列
```
case和end之间的判断不用','分割。

用一次end，就会多生成一列。
## 符号意义
'||'：字符连接

'：：':格式转换


# 表操作
## 索引
```sql
-- 创建索引
create  index idx_city on doba.doba_city_level_mapping(city_id);
-- 删除索引 
drop index if exists doba.idx_city;
-- 查看索引(index)
select * from pg_indexes where tablename =  'doba_city_level_mapping'
```
## 删除表

### truncate
> TRUNCATE TABLE  table_name;--删除表数据，不删除表结构，用于更新月报表，可以不删除使用该表的人的权限

# 窗口函数
http://www.postgres.cn/docs/9.3/sql-expressions.html#SYNTAX-WINDOW-FUNCTIONS
## 语法
窗口函数 over(partition by c1,c2 order by c2 asc frame_clause)
### [ frame_clause ]
> rows BETWEEN frame_start AND frame_end

frame_start & frame_end: UNBOUNDED PRECEDING 组开头，value PRECEDING 向上value行，CURRENT ROW 现有位置，value FOLLOWING 向下value行，UNBOUNDED FOLLOWING组结尾。
```sql
with T as (
  select * from (values('a',1),('a',1),('a',1),('b',1),('b',2),('b',3)) as data(col1,col2)
  )
select col1,col2,
row_number() OVER(partition by col1 order by col2 ),--分组加序列号
sum(col2) OVER(partition by col1 order by col2  rows between unbounded preceding and current row),--分组累加
sum(col2) OVER(partition by col1 order by col2  rows between 1  preceding and current row)--分组计算上一列到现有位置的值
from T;
```

## 聚合类：
### rollup
```sql
select case when c1 is null then '总计' else c1 end as col1,
		case when c2 is null then c1 || '小计' else c2::text end as col2,
		sum(qty) as c3 
from rollup_test
group by rollup(c1,c2)
order by col1 asc ,col2 asc;
```
ROLLUP经常用于生成报表的小计和总计。
rollup=group by A,B union group by A union null,会显示A,B的值，A的小计，总的小计。


### filter
用于聚合函数的筛选功能
```sql
--计算在filter条件下，每天手机设备的数量
select
	count(distinct device_id)filter(where user_id=0 and city='上海') as uv_shanghai_0  			-- 多条件filter
from c2b.doba_test_abc 
group by date;
```

### string_agg/array_agg
聚合函数，将组内的字符合并成一个字符
```sql
select c1,string_agg(c2::text,'-' order by c2 desc)--把c2列的内容，按c2列倒叙排列并用-连接成一整个字符
from rollup_test --::是类型转换的意思
group by c1
```

### rank(),dense_rank(),row_number()
 ```excel
 name  | score | course | rank 
-------+-------+--------+------
 test  |       |      2 |    1
 iris  |    80 |      2 |    2
 jacky |    80 |      2 |    3
 frank |    70 |      2 |    4
 grace |    50 |      2 |    5
```
rank over () 可以把成绩相同的两名是并列，序号会间断，，如下course = 2 的结果rank值为：1 2 2 4 5

dense_rank()和rank over()很相似，可以把学生成绩并列不间断顺序排名，如下course = 2 的结果rank值为：1 2 2 3 4

row_number 可以把相同成绩的连续排名，如下 course = 2 的结果rank值为：1 2 3 4 5
```sql
row_number() over(partition by course order by score desc) as rank
row_number() over(order by score desc) as rank--用于生成不间断索引列
```


# 计算类：
## 中位数
-- 获取每个组的中位数(0.5)
```sql
select percentile_cont(0.5) within group (order by qty)
from doba.rollup_test 
group by c1;
```
## 数学函数
```sql
select cbrt(27),--立方根
        ceiling(5.2),--返回结果为：不小于参数的最小的整数，可用于分页问题ceiling(order/page_size)
	floor(10.9),--向下取整
	exp(1),
	ln(exp(1)),
	pi(),
	power(4,3)/pow(4,3),--a的b次方
	round(3.14,1) --保留几位小数，round(cast(a/b as numeric), 2) 这个就可以用
        mod(23,4) --取余数
        random() --0.0到1.0之间的随机数值double 
```
## 极值
```sql
select greatest(2,1,8) as largest,
	least(2,1,8) as smallest;
```
## 统计函数
https://www.cnblogs.com/alianbog/p/5674838.html
```sql
select regr_slope(y,x) as slope,--根据所有输入点(X,Y)利用最小二乘法计算一个线性方程式。然后返回该直线的斜率
       regr_intercept(y,x) as intercept,--根据所有输入点(X,Y)利用最小二乘法计算一个线性方程式。然后返回该直线的Y轴截距
       regr_r2(y,x) as Rsquare --相关系数平方
from stat;
select stddev(x) as std,--样本标准差
	variance(x) as var--样本方差
	from stat;
```
## 随机抽样
### 整体抽样
```sql
--抽取上周10%的样品
select * from table a
where random()<=0.1 and create_date between current_date - 7 and current_date -1;--10%概率，上周中抽样
```
### 分组抽样
```sql
--抽取上周每日1000份样品
with a as (
  select 
      create_date,recycle_product_no,
      row_number()over(partition by create_date order by random() asc) as rnk --按创建日分组，并随机排序
      from dw.dw_source_recycle_order_product_detail as od
)
select * from a where rnk <=1000 and create_date between current_date - 7 and current_date -1;
```
### 分组按比例抽样
```sql
WITH randomID AS (
    -- First assign a random ID to all rows. This will give us a random order.
    SELECT *, random() as random FROM zyt
),
countGroups AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY c1 ORDER BY random) AS rowcnt FROM randomID
)
-- Now we get the data

SELECT * 
    FROM countGroups a1
    WHERE rowcnt <= (
        SELECT MAX(rowcnt) / 2 FROM countGroups a2 WHERE a1.c1 = a2.c1
    )
```
# 赋值类：
## generate_series
批量更新规则数据。

可以用来做序列，增加日期，做ip地址，方法见链接

https://www.cnblogs.com/mchina/archive/2013/04/03/2997722.html
```sql
select generate_series(1, 10);--1,2,3...
select generate_series(1, 10, 3);--1,4,7,10
select generate_series(to_date('20130403','yyyymmdd'), to_date('20130404','yyyymmdd'), '3 hours');  
```

## 字符串函数
### 字符替换&位置&删除
```sql
--字符替换
select overlay('Txxxas' placing 'hom' from 2 for 5);   -- 将位于位置2开始的5个字符替换成'hom'
select replace('Txxxas' ,'xxx','hom');	-- 基于内容
--位置
select position('om' in 'Thoms');--3
select strpos('aihuishou','hui');--3
--删除前后缀
select trim(leading 'x' from 'xxThomsxx') as a,ltrim('xxThomsxx','x') as b,--删除最左前缀
       trim(trailing 'x' from 'xxThomsxx') as c,rtrim('xxThomsxx','x') as d,--删除最右后缀
       trim(both 'x' from 'xxxThomsxxx')as e;--删除前后缀
--删除数组中元素
select array_remove(array[1,2,2,3,4,5],2);
-- 提取字串
select substring('Thoms' from 2 for 3);--hom	
```
### 数组转为列
```sql
select 	*,unnest(string_to_array(answer,'┋'))--将answer列转为数组，用┋分割，并将数组转为列，1行数据会变成多行，unnest列值为answer列分割值依次往下
fromc2b.monthly_questionnaire_door_vba_2020 limit 10;

select *,regexp_split_to_table(answer,'┋')--分割字符串为表
from c2b.monthly_questionnaire_door_vba_2020 limit 10;
------------------
origin：aaa，{1┋2┋3}
result：aaa，1
        aaa，2
        aaa，3
```
### 字符串匹配-正则
```sql
select substring('efaofo0ababswbr' ,3,5) ;--从第3位开始截取，截取长度为5；
select substring('efaofo0ababswbr' from 'o.*') ;--从o开始到字符串结束
select substring('efaofo0ababswbr' from 'o.*?b') ;
select substring('efaofo0ababswbr' from 'o.+?b') ;-- o到第一个b结束，后面有b不再截取
select substring('efaofo0ababswbr' from 'o.*b') ;-- 第一个o到最后一个b
select substring('20161342016346' from '^2016\d+');-- 匹配2016开头的数字字符串-20161342016346
select substring('2016a13b446e' from '^2016.+');-- 匹配2016开头的字符串-2016a13b446e
select substring('1002016a13b446e' from '2016.+');-- 匹配字符串中2016开头的字符子串-2016a13b446e
select substring('name13800011132'  from '[\u4e00-\u9fa5a-zA-Z]+');-- 取汉字或字母
select substring('姓名13800011aaa32123'  from '\d+[^0-9]+\d+');-- 数字+非数字+数字- 结果：13800011aaa32123
select substring('姓名13800011aaa32123'  from '(\d+)[^0-9]+(\d+)');-- 满足数字+非数字+数字组合，只捕获第一段数字- 结果：13800011
SELECT regexp_replace('姓名13800011aaa32123', '[^0-9]+','','g');-- 将字符串中非数字替换成空-1380001132123
SELECT regexp_replace('深圳市龙岗区丹竹头地铁站B出口星悦天地二楼（必胜客斜对面）爱回收', '\（.*\）','','g');--将括号及其中内容替换为空
SELECT regexp_replace(address_txt, '(?:\（|\().*?(?:\）|\))','','g');--将括号中内容替换为空，不区分括号中英文形式，(?:\（|\()=(不区分+中文括号 and 英文括号)
```
### 分列函数split_part
split_part(string text, delimiter text2, field int)

text要切割的字段； text2按照什么形式切割 int截取的位置

```sql
select split_part('thoms,male,22,street 12323',',',1) as name,
		 split_part('thoms,male,22,street 12323',',',2) as sex,
		 split_part('thoms,male,22,street 12323',',',3) as age;
```

### 注意事项
1. 分号的表示
分号用||chr(59)||表示
```sql
with a as 
(
	select 'tang' || chr(59)  || 'zheng1' as name  --tang;zheng1
	union 
	select 'tangzheng2' as name
)
select * from a where name not like '%' || chr(59) || '%' --result:tangzheng2
```
## 时间函数
### 截取日期内容 day_part/extract
http://blog.qdac.cc/?p=70

EXTRACT(field FROM sorcetype source)/day_part(field,source)

有效数据域名字field:

> century 世纪, year年, quarter季度, month月份,week年中的第几周, day 月份里的天, hour 小时, minute分钟, second秒,

>  doy一年中的第几天, isodow星期几，

> decade 年份/10, 
```sql
select current_date;--2020-10-20
select now();--2020-10-20 11:03:54.17225+08

select date_part('year',current_date) as year,--2020
        extract('quarter' from current_date) as quarter,--4
	date_part('month',current_date) as month,--10
	date_part('week',current_date) as week,--43
	extract('day' from current_date) as day,--20
        extract('hour' from now()) as hour,--11
        extract('minute' from now()) as minute,--03
        cast(extract('second' from now()) as decimal(18,0)) as second,--54,用cast保留2位小数
        extract(doy from current_date) as dayofyear,--294
	extract(isodow from current_date) as dayofweek;--2
```
### 截断日期date_trunc()
date_trunc(field,timestamp)+interval‘time’ 截取timestamp在field维度的第一天+自己设定的时间
```sql
select date_trunc('year',current_date) as firstDayofYear,--今年的第一天
		 date_trunc('month',current_date) as firstDayofMonth,--这个月的第一天
		 date_trunc('week',current_date) as firstDayofWeek;--这周的第一天
select date_trunc('day',now()) + interval '7 d ';--每周今天
select date_trunc('month',now()) + interval '15 d 9 h 30 min';	--每月15号9点半		
```
### 计算时间差age()
```sql
select extract('year' from age(current_date , '2018-6-1')) *12 + extract('month' from age(current_date , '2018-6-1'))-- 获取2个日期相差月份数
```



## 格式转换
### 保留小数位数
```sql
cast(column as DECIMAL(18,2))--将column转换为数字，并保留2位小数
```
### 转换格式to_char()
to_char(待转换值，转换格式)
```sql
select to_char(123,'000000')--000123，转换值<待转换格式的长度，且用0表示，用0从左补全
select to_char(123,'00')--##，转换值>待转换格式的长度，且用0/9表示，输出长度为待转换格式的#
select to_char(123,'9999')--000123，转换值<待转换格式的长度，且用9表示，正常输出
select to_char((current_date - interval '1 day'),'yyyy-mm-dd')--输出昨天的年月日
```
### 时间函数返回格式区别
date格式可以+1或者+interval'1 day'
```sql
select
'${yyyy-MM-dd}' as date1,  --格式字符串
'${yyyy-MM-01}' as date2,
current_date as current_date, --格式date
'${yyyy-MM-01,1,month}' as date3,
date('${yyyy-MM-01}')-interval'1 month' as date4,
date('${yyyy-MM-dd}')+1 as date5,
date_trunc('month',date('${yyyy-MM-dd}'))+interval'1 day' as date6, --date_trunc格式timestamp
current_date+1 as date7


```



## 空值处理
### coalesce
返回其参数中第一个非空表达式
```sql
select COALESCE(null,null,now(),'');
```