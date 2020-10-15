### 创建函数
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