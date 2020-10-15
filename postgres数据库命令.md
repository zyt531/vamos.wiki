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
