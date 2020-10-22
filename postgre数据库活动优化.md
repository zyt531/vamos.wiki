### 识别正在运行的进程
```sql
-----------------------------------固定格式----------------------------
with S1 as (
	SELECT pg_stat_get_backend_idset() AS backendid--获取当前活动的id
  )
,S2 as --RESULT:活动ID，进程ID，进程开始时间，最近的查询语句
(
  	SELECT
        S1.backendid,
        pg_stat_get_backend_pid(S1.backendid) AS procpid,		-- 进程ID
        pg_stat_get_backend_activity_start(S1.backendid) AS start,	-- 进程开始时间
       	pg_stat_get_backend_activity(S1.backendid) AS current_query	-- 当前查询
    FROM S1
  ) 
------------------------------------------------------------------------ 
SELECT
--    'select pg_cancel_backend('||S2.procpid||')'||chr(59) as "取消当前进程代码",--取消后端当前的查询
--    'select pg_terminate_backend('||S2.procpid||')'||chr(59) "终止当前进程代码",
    S2.procpid as "进程id",
    S2.start as "进程开始时间",
    now() - S2.start as "持续时长",
    now() -pa.xact_start "持续时长(事务)",--现在-此进程当前事务启动时的时间
    S2.current_query as "当前查询",
    pa.waiting_reason as "等待理由",
    pa.datname,                     --此后端所连接的数据库的名称
    pa.usename as "用户名称",
    pa.client_addr,                 -- 连接到此后端客户机的IP地址
    pa.client_port,                 -- 连接到此后端客户机的端口。
    pa.application_name,            -- 连接到此后端的应用程序的名称
    pa.query_start,                 -- 当前活动查询启动时的时间
    pa.backend_start                -- 启动该进程的时间，即客户端连接到服务器的时间
from S2
join pg_stat_activity as pa         --pg_stat_activity视图将为每个服务器进程提供一行，显示与该进程当前活动相关的信息。
 on S2.procpid=pa.procpid
where 
	S2.current_query <> '<IDLE>'
    and S2.procpid<> pg_backend_pid() 
    and S2.start is not NULL
    -- and S2.current_query like 'SELECT%'
	-- and pa.waiting_reason='lock'
	-- and usename in('u_risk','u_c2b','u_b2b')
order by 6 desc
```
pg_cancel_backend and pg_terminate_backend send signals (SIGINT or SIGTERM respectively) to backend processes identified by process ID. The process ID of an active backend can be found from the pid column of the pg_stat_activity view, or by listing the postgres processes on the server (using ps on Unix or the Task Manager on Windows). The role of an active backend can be found from the usename column of the pg_stat_activity view.

pg_cancel_backend和pg_terminate_backend发送信号(SIGINT或分别SIGTERM)到后端进程的进程ID被进程ID。一个活跃的后端可以找到pid pg_stat_activity视图的列,或者通过清单postgres过程在服务器上(使用ps在Unix或Windows上的任务管理器)。活动后端角色可以从pg_stat_activity视图的usename列中找到。

### 终止任务
> select pg_terminate_backend(40259);

根据识别任务中显示的进程ID S2.procpid，来终止任务。

### 优化分布
分布键优化：用于均衡节点计算负载。将计算量平均到每个节点，提高效率。
```sql
-- Step 1 检查节点的任务分布
select gp_segment_id,count(1) from c2b.doba_tz_iphone_release_monitor_order_detail_01  group by 1 order by 2 desc;
-- Step 2 查看表格字段
select * from c2b.doba_tz_iphone_release_monitor_order_detail_01 limit 2;
-- Step 3 修改节点的分布（用最小粒度做分布键）
alter table c2b.doba_tz_iphone_release_monitor_order_detail_01 set distributed by (create_product_sku_id,create_product_level_id);
--查看节点数目
select count(distinct gp_segment_id) from c2b.doba_tz_iphone_release_monitor_order_detail_01;
```