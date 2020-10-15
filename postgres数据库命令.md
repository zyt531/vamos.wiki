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
$$ 意思是 实际代码的开始，当遇到下一个 $$ 的时候，为代码的结束