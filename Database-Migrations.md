# Database Migrations

All schema changes live in `database/migrations/`. CI builds a fresh database from these files, in order, with `psql` set to stop on the first error. If the migrations don't describe the database completely, CI fails, or worse, a fresh environment silently lacks a function the backend needs.

## Naming

```
V<number>__<short_description>.sql      e.g. V39__add_retention_policies.sql
```

- **Every version number must be unique.** Two files with the same number (such as two `V31__…` files) break migration tools and make the run order ambiguous. The existing duplicates in V31–V35 are a known issue to renumber.
- Use the next free number. Check the folder first, since someone may have merged one since you branched.
- Undo scripts go in `database/reverse-migrations/` as `U<number>__<description>.sql`.

## Rules

### 1. Nothing is created by hand without a migration

If you create or change a function, trigger, table or job directly on the shared database, even to test something, put it in a migration the same day. Objects that exist only in the live database are how we ended up with CI failing on `incident_burst_window()`, and with backend endpoints that would return errors on any fresh database.

This lists every function in the live database so you can compare it with the migrations:

```sql
SELECT p.proname, pg_get_function_identity_arguments(p.oid) AS args
FROM pg_proc p
JOIN pg_namespace n ON n.oid = p.pronamespace
LEFT JOIN pg_depend d ON d.objid = p.oid AND d.deptype = 'e'
WHERE n.nspname = 'public' AND d.objid IS NULL   -- skips PostGIS/Timescale functions
ORDER BY 1;
```

Copy a live definition into a migration with `\sf function_name` in `psql`.

### 2. Define things before anything that uses them

- `LANGUAGE sql` function bodies are checked **when the function is created**. If one calls a function that doesn't exist yet, that migration fails.
- `LANGUAGE plpgsql` bodies are only checked **when they run**. A missing dependency passes CI and fails later in production.
- So put a helper function in the earliest migration that uses it.

### 3. Make migrations safe to re-run

- `CREATE OR REPLACE FUNCTION`, `CREATE TABLE IF NOT EXISTS`, `CREATE INDEX IF NOT EXISTS`, `DROP … IF EXISTS`.
- Guard scheduled jobs, because `add_job` does not check for duplicates. An unguarded call is how `close_stale_trips_job` ended up registered twice:

```sql
DO $$
BEGIN
    IF NOT EXISTS (SELECT 1 FROM timescaledb_information.jobs WHERE proc_name = 'my_job') THEN
        PERFORM add_job('my_job', INTERVAL '15 minutes');
    END IF;
END $$;
```

### 4. Triggers on the ingestion path must catch their own errors

Any trigger on `clean_telemetry` or `vehicle_events` runs inside the ingestion function. An uncaught error there discards the whole telemetry batch (see [Architecture](Architecture)). End every such trigger function with:

```sql
EXCEPTION WHEN OTHERS THEN
    INSERT INTO telemetry_errors (vehicle_id, error_message, raw_payload)
    VALUES (NULL, 'My trigger failure: ' || SQLERRM, NULL);
    RETURN NULL;
```

In September 2026 a bug in the repeated-unsafe-events trigger discarded about 90,000 batches over 36 hours this way.

### 5. Fixing a migration that has already run

Prefer a new migration containing `CREATE OR REPLACE FUNCTION …`. It changes the function body in place, the existing trigger picks it up automatically, and it doesn't lock the table.

If you must edit an old migration (for example to add a missing function so CI passes), keep it `CREATE OR REPLACE`, run it by hand on the shared database, and tell the team, because databases that already ran that version won't pick up the change on their own.

### 6. Be careful with locks on busy tables

- `ALTER TABLE … DISABLE TRIGGER`, `DROP TRIGGER` and `CREATE TRIGGER` need strong locks on the table, and on hypertables on every chunk. While one waits for its lock, **every insert queues behind it**, so ingestion stops.
- Always set a lock timeout first, and retry if it times out:

```sql
SET lock_timeout = '3s';
```

- `CREATE OR REPLACE FUNCTION` only locks the function, so it's the safe way to change what a trigger does.

## Running a migration by hand

```bash
psql -d fleet_analytics -v ON_ERROR_STOP=1 -f database/migrations/V39__example.sql
```

If `psql` reports `Permission denied` for a file under `/mnt/c/...`, psql is running as a different operating-system user. Copy the file to `/tmp` and run it from there.
