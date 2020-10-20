### 合并多行属性
```sql
select array_to_string(
                        array(--合并列a，b为一列，以数组方式体现
                               select column a ||':'|| column b as ab from table x),chr(59))--将数组变成字符串，a和b用分号分隔
```