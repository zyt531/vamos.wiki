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
        pg_stat_get_backend_pid(S1.backendid) AS procpid,				-- 进程ID
        pg_stat_get_backend_activity_start(S1.backendid) AS start,		-- 进程开始时间
       	pg_stat_get_backend_activity(S1.backendid) AS current_query		-- 当前查询
    FROM S1
  ) 
------------------------------------------------------------------------ 
SELECT
--    'select pg_cancel_backend('||S2.procpid||')'||chr(59) as "取消当前进程代码",
    'select pg_terminate_backend('||S2.procpid||')'||chr(59) "终止当前进程代码",
    S2.procpid as "进程id",
    S2.start as "进程开始时间",
    now() - S2.start as "持续时长",
    now() -pa.xact_start "持续时长(事务)",
    S2.current_query as "当前查询",
    pa.waiting_reason as "等待理由",
    pa.datname,
    pa.usename as "用户名称",
    pa.client_addr,
    pa.client_port,
    pa.application_name,
    pa.query_start,
    pa.backend_start
from S2
join pg_stat_activity as pa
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