### 创建函数
```sql
--创建函数（带输入和输出） 
drop function if exists Reg(in x float,out y float);
create function Reg(in x float,out y float) as 
$$ 
	select 2*$1 + 3 
$$ language SQL;
select Reg(2);
```