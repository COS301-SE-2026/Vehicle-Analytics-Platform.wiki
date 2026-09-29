# Operations Runbook

Queries for diagnosing and fixing problems on the shared database. All timestamps in the database are UTC; South African time is UTC+2. To see local times in a `psql` session, run `SET timezone = 'Africa/Johannesburg';`.

## 1. Is ingestion healthy?

```sql
SELECT now(), max(time), now() - max(time) AS lag FROM raw_telemetry;
```

A lag of a minute or two is normal. For a longer view, count rows per 5 minutes and look for gaps:

```sql
SELECT time_bucket('5 minutes', time) AS bucket, count(*)
FROM raw_telemetry
WHERE time > now() - INTERVAL '2 hours'
GROUP BY 1 ORDER BY 1;
```

If `raw_telemetry` has rows but `clean_telemetry` doesn't for the same period, the parse step is failing. Go to section 4.

## 2. Is anything stuck or piling up?

```sql
SELECT usename, count(*) AS sessions,
       max(now() - query_start) AS oldest,
       count(*) FILTER (WHERE wait_event_type = 'Lock') AS waiting_on_locks
FROM pg_stat_activity
WHERE state <> 'idle' AND pid <> pg_backend_pid()
GROUP BY usename;
```

Healthy: at most one or two `lambda_writer` sessions, each a few seconds old, and nothing waiting on locks.

## 3. Finding and clearing a blockage

**Find the root blocker:** a session that blocks others but isn't blocked itself.

```sql
SELECT pid, usename, backend_type, state, wait_event_type, wait_event,
       now() - xact_start AS xact_age,
       left(regexp_replace(query, '\s+', ' ', 'g'), 100) AS query
FROM pg_stat_activity
WHERE pid IN (SELECT unnest(pg_blocking_pids(pid)) FROM pg_stat_activity)
  AND cardinality(pg_blocking_pids(pid)) = 0;
```

**Then decide:**

| Root blocker | Action |
|---|---|
| A long-running `SELECT` from the backend (`fleet_admin`) | `SELECT pg_cancel_backend(pid);` Nobody is waiting for the result. |
| `idle in transaction` | `SELECT pg_terminate_backend(pid);` Nothing will ever commit it. |
| A TimescaleDB job (`backend_type` starts with "User-Defined Action") | Cancel it, then pause the job: `SELECT alter_job(<job_id>, scheduled => false);` |
| An active `lambda_writer` insert | **Leave it.** Once the blocker is gone, queued inserts commit and their data is saved. Cancelling them loses it. |

A cancel is ignored by sessions stuck in `ClientWrite` (sending results to a client that has gone). Use `pg_terminate_backend` for those.

**Prevention:** every application role has a statement timeout, so abandoned queries can't run for hours:

```sql
ALTER ROLE fleet_admin   SET statement_timeout = '60s';
ALTER ROLE lambda_writer SET statement_timeout = '60s';
```

This applies to new connections only, so restart the backend after changing it. For a long maintenance query in your own session, override it with `SET statement_timeout = 0;`.

## 4. Reading `telemetry_errors`

```sql
SELECT left(error_message, 160) AS msg, count(*), min(time), max(time)
FROM telemetry_errors
GROUP BY 1
ORDER BY max(time) DESC
LIMIT 20;
```

`Batch ingestion failure: …` means a whole batch of parsed data was lost. The text after the prefix is the actual error, and it usually names the trigger or function at fault.

## 5. Switching off a failing trigger safely

Don't use `ALTER TABLE … DISABLE TRIGGER` on a busy hypertable without a lock timeout: while it waits for its lock, all ingestion stops. For an `AFTER` trigger, replace its function with a no-op instead, which locks nothing:

```sql
-- Back it up first
\o my_trigger_function_backup.sql
\sf my_trigger_function
\o

CREATE OR REPLACE FUNCTION public.my_trigger_function()
RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  RETURN NULL;  -- disabled; see backup file
END $$;
```

Check the trigger type first with `SELECT pg_get_triggerdef(oid) FROM pg_trigger WHERE tgname = '…';`. **Never** do this to a `BEFORE … FOR EACH ROW` trigger, because returning `NULL` there silently drops every row.

To restore it, run the backup file with `\i`.

## 6. Housekeeping

Delete large volumes of rows one day at a time rather than in one statement, then run `VACUUM (ANALYZE) <table>;` (never `VACUUM FULL` on a table that ingestion writes to, because it locks the table).

Check disk usage regularly. The database ran out of space on 12 September 2026.

```sql
SELECT pg_size_pretty(pg_database_size(current_database()));

SELECT hypertable_name,
       pg_size_pretty(hypertable_size(format('%I', hypertable_name)::regclass)) AS size
FROM timescaledb_information.hypertables
ORDER BY hypertable_size(format('%I', hypertable_name)::regclass) DESC;
```

## Incident log

| Date (UTC) | What happened | Cause | Fix |
|---|---|---|---|
| 2–3 Sep 2026 | ~90,000 ingestion batches discarded over 36 hours | Bug in the repeated-unsafe-events trigger, with no error handler | Trigger fixed and given its own handler |
| 12 Sep 2026 | 11 batches lost | Database disk full | Space freed; retention policies still needed |
| 23 Sep 2026 | ~2,800 batches lost over 4 minutes | Alert trigger deployed calling functions that didn't exist yet | Functions created |
| 31 Aug – 25 Sep 2026 | ~1 million error rows logged | Route-deviation trigger left behind without its `routes` table | Feature removed in a migration |
| 25 Sep 2026 | Ingestion stalled for about an hour | Dashboard queries running for hours without a timeout saturated the disk, then `close_stale_trips_job` held trip locks for 46 minutes | Queries cancelled, statement timeouts set, job paused pending a batched rewrite |
