## What this means now

If **single session** still hangs with waits = **`direct path write temp` + `db file sequential read`**, contention is no longer the cause. You’re down to two likely root causes:

1. **Massive sort/hash spill to Oracle TEMP** (memory/plan issue)
2. **Slow storage / random I/O latency** (sequential reads are slow, tempfiles or datafiles)

You need 3 data points to choose the right fix. Do the steps below in order.

---

## 1) Capture the exact stuck session + SQL_ID (5 min)

Run:

```sql
select sid, serial#, status, username, module, action, program,
       sql_id, event, state, seconds_in_wait,
       blocking_session
from v$session
where username in ('SYSADM','PS')
  and (program like 'PSAE%' or lower(program) like '%psae%')
order by seconds_in_wait desc;
```

Pick the **top SID** (highest `seconds_in_wait`).

---

## 2) Check if it’s spilling huge to TEMP (this decides PGA vs storage)

### 2A) How much TEMP is this session consuming?

```sql
select s.sid, s.serial#, s.sql_id,
       u.tablespace, u.segtype,
       round(u.blocks * dt.block_size / 1024 / 1024) as temp_mb
from v$sort_usage u
join v$session s on s.saddr = u.session_addr
join dba_tablespaces dt on dt.tablespace_name = u.tablespace
where s.sid = :sid
order by temp_mb desc;
```

### 2B) Confirm workarea “passes” (spills)

```sql
select sql_id, operation_type,
       number_passes,
       round(actual_mem_used/1024/1024) mem_mb,
       round(tempseg_size/1024/1024) temp_mb
from v$sql_workarea_active
where sql_id = (select sql_id from v$session where sid = :sid)
order by tempseg_size desc;
```

**Interpretation**

* If `temp_mb` is **large and growing** and `number_passes > 0` → it’s a **PGA/workarea or bad plan** problem.
* If temp usage is not huge, but still slow → look at **I/O latency** and which file is being hit.

---

## 3) For `db file sequential read`, identify which file/tablespace is slow

```sql
select s.sid, s.event,
       s.p1 as file#,
       s.p2 as block#,
       s.p3 as blocks,
       coalesce(df.tablespace_name, tf.tablespace_name) as tablespace_name,
       coalesce(df.file_name, tf.file_name) as file_name
from v$session s
left join dba_data_files df on df.file_id = s.p1
left join dba_temp_files tf on tf.file_id = s.p1
where s.sid = :sid
  and s.event = 'db file sequential read';
```

**Interpretation**

* If `tablespace_name` = **TEMP** → your tempfiles are on **slow storage** (space increase won’t help; you need faster I/O or less spill).
* If it’s a normal tablespace (AR tables/index tablespace) → random reads are slow (indexes/plan/storage).

---

## 4) Apply the correct fix

### Case A — Huge TEMP spill (most common with `direct path write temp`)

**Next action:** increase PGA / avoid hitting PGA limit, then rerun.

Ask DBA to check:

```sql
show parameter pga_aggregate_target;
show parameter pga_aggregate_limit;
show parameter workarea_size_policy;
```

And system pressure:

```sql
select name, value
from v$pgastat
where name in (
 'aggregate PGA target parameter',
 'aggregate PGA auto target',
 'total PGA inuse',
 'maximum PGA allocated',
 'over allocation count'
);
```

**If you can’t change memory immediately**

* Run the AR job **alone** (no competing batch)
* If parallelism is enabled, **reduce/disable parallel** for the batch window (DBA-controlled; depends on your standards)

### Case B — TEMP is fine, but `db file sequential read` is slow

**Next action:** verify storage latency.

Quick signal:

```sql
select event,
       total_waits,
       round(time_waited/100,1) as time_waited_s,
       round(average_wait*10,1) as avg_wait_ms
from v$system_event
where event in ('db file sequential read','direct path write temp');
```

If `avg_wait_ms` is high (often > 10–20ms consistently), this is **storage**. Fix is:

* Move/add **TEMPFILE** on faster disk / ASM diskgroup
* If reads are on AR tablespaces, investigate SAN mount / ASM / IOPS cap

### Case C — It’s inserting into a PeopleSoft temp/staging table and still slow

Even single session can be slow if the table/index is bloated or stats are wrong.

Do (after stopping the run):

* **TRUNCATE** the specific PS temp table instance being used (e.g., `...TAO1`)
* Gather stats on that table (and key base tables once identified)

---

## Copy-paste to Murali (status + next action)

> Space increase to TEMP is done, but single session still waits on `direct path write temp` + `db file sequential read`. Next we need to confirm whether it’s (a) massive TEMP spill (PGA/workarea/plan) or (b) slow storage (tempfiles/datafiles). I’m pulling SID/SQL_ID + TEMP usage from `v$sort_usage` and mapping the `db file sequential read` file# to the actual datafile/tempfile. Based on that we’ll either raise PGA / reduce spill, or move/add tempfiles to faster storage.

---

## One thing I need from you

Paste the output (for the stuck SID) of:

1. the session row from step **1** (SID/SERIAL#/SQL_ID/event), and
2. the step **3** mapping output (tablespace_name + file_name).
