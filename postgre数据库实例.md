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

### 数据累乘
```sql
with V as 
(
	select s.a from generate_series(1,10,4) as s(a)
	-- 生成 ,1,5,9三个数字
)
select cast(exp(sum(ln(a))) as numeric(10,0)) as m from V
-- 先计算ln(1)+ln(5)+ln(9)，等同于ln(1*5*9)=k，然后计算exp(k) = 1*5*9 = 45
```

### 模拟透视图，展示小计
**rollup**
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

### pg实现指数回归
```sql
with base_data as (--得到月份(1,2,3...),残值率(0.9,0.8,0.75...)
	select
			month_diff,--月份
			sum(release_amt)/sum(qty) as release_price,
			sum(amt)/sum(qty) as saleprice,
			sum(amt)/sum(release_amt) as depre_ration--残值率
	from 
			c2b.doba_depreciation_curve_shopout_agg_result soa
  where 1=1 and month_diff > 0
	$if(category)$
  	   and 	product_category_parent_name = any(string_to_array('$category$',','))
   $endif$
  	$if(brand)$
		and product_brand_name = any(string_to_array('$brand$',','))
	$endif$
   $if(product)$
   	  and product = any(string_to_array('$product$',','))
   $endif$
   $if(level)$
     and product_combine_level_name = any(string_to_array('$level$',','))
    $endif$
 	group by 
			month_diff
	order by 
			month_diff asc 
)
,data_ln_y as --得到月份，对应的ln(y)
(
	select month_diff,ln(depre_ration) as ln_depre_ration from base_data
)
, coe_data as --得到月份和ln(y)的截距和斜率
(
select 
		regr_slope(ln_y.ln_depre_ration,ln_y.month_diff) as b,
		exp(regr_intercept(ln_y.ln_depre_ration,ln_y.month_diff)) as a
from data_ln_y as ln_y
)
,base_month_data as 
(
	select generate_series(1,72) as month
)
select 
		bmd.month,
		bda.month_diff,
		round(bda.release_price,0) as release_price,
		round(bda.saleprice,0) as saleprice,
		(100.00*bda.depre_ration)::numeric(6,2) as real_depre_ration,
		(100.00*cod.a*exp(cod.b*bmd.month))::numeric(6,2) as predict_depre_ration--得到预测残值率=a*exp(bx)
from base_month_data as bmd
left join base_data as bda on bmd.month = bda.month_diff
cross join coe_data as cod
order by bmd.month asc
```
已知x,y为月份和残值率。

需要拟合的曲线为，y=a*exp(b*x)需要拟合的曲线，接下来计算a,b

ln(y)=lna+ln(exp(bx))=ln(a)+bx,计算出ln(y),通过ln(y)和x的线性关系得到截距ln(a)和斜率(b)

通过计算exp(ln(a))得到a，得到预期残值计算公式，y=a*exp(b*x)

join72个月的月份信息和含有a,b值的表，得到每个月的残值率。

