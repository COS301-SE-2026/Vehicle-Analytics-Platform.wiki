# Architecture

## Overview

```
Device ──► AWS Lambda ──► raw_telemetry ──(trigger)──► clean_telemetry ──(triggers)──► trips, geofences, alerts
                                           │
                                           ├──► vehicle_events ──(triggers)──► security markers, alerts
                                           ├──► current_vehicle_position
                                           └──► vehicle_location_cache (reverse geocoding)

Browser ──► API Gateway ──► Express backend ──► PostgreSQL / PostGIS / TimescaleDB
```

Most processing happens **inside the database**, in triggers that fire as telemetry arrives. The backend mostly reads the results.

## Ingestion pipeline

1. **Lambda** receives device messages and inserts them into `raw_telemetry`, with every field stored as text exactly as received. It connects as the `lambda_writer` database role.
2. **`parse_and_insert_telemetry_batch`** fires once per insert statement (a batch) and:
   - registers any vehicle seen for the first time in `vehicles`;
   - logs rows with unparseable numbers to `telemetry_errors`;
   - inserts parsed rows into `clean_telemetry` (every breadcrumb);
   - inserts rows with `measurement = 'avl_event'` into `vehicle_events` (harsh driving, crash detection, ignition and so on);
   - updates `current_vehicle_position` with each vehicle's newest point;
   - refreshes `vehicle_location_cache` (road, suburb, city) when a vehicle has moved more than 500 m or its cached address is over 60 seconds old.

> **Important.** This function has an `EXCEPTION WHEN OTHERS` handler. If anything it touches fails, **including any trigger on `clean_telemetry` or `vehicle_events`**, the whole batch's parsed data is rolled back. Only the raw rows survive, plus one `Batch ingestion failure: …` row in `telemetry_errors`. Every trigger downstream of ingestion must therefore catch its own errors (see [Database Migrations](Database-Migrations)).

`raw_telemetry`, `clean_telemetry`, `vehicle_events` and `vehicle_daily_events` are TimescaleDB hypertables partitioned by time.

## Downstream triggers

| Table | Trigger function | What it does | Own error handler |
|---|---|---|---|
| `clean_telemetry` | `process_trips_batch` | Trip state machine (below) | Yes |
| `clean_telemetry` | `process_geofence_events_batch` | Geofence entry/exit events and state | **No** |
| `clean_telemetry` | `evaluate_custom_alert_rules_batch` | Speed and time-window alert rules | Check live DB |
| `vehicle_events` | `detect_security_events_batch` | Towing, unplug and immobiliser markers | Yes |
| `vehicle_events` | `evaluate_repeated_unsafe_events_rules` | "Repeated unsafe events" alert rules | Yes |
| `vehicle_daily_events` | `apply_safety_score_delta_batch` | Live daily safety score | No |
| `driver_daily_safety_scores` | `evaluate_safety_score_drop_rules` | "Safety score drop" alert rules | No |
| `trips` | `calculate_trip_fuel_efficiency` | Estimated fuel use when a trip completes | Yes |
| `trips` | `evaluate_trip_duration_rules` | "Trip duration exceeded" alert rules | No |

## Trips

A trip is detected from the ignition, movement and speed fields:

- **Moving:** ignition on, movement on and speed above 0. Opens a trip if none is open, otherwise updates `last_movement_time`.
- **Stopped:** ignition off, movement off and speed 0 for at least **3 minutes** (the debounce window, so a red light doesn't end a trip). Completes the trip.
- **Idling** (ignition on, not moving) keeps the trip open without advancing `last_movement_time`.
- A vehicle that disappears mid-trip is closed by the watchdog job after **30 minutes** without movement, ending at its last movement.

Completing a trip (`finalize_trip`) calculates distance, duration and speeds, and fires the fuel and trip-duration triggers.

## Scheduled jobs (TimescaleDB)

| Job | Interval | Purpose |
|---|---|---|
| `refresh_daily_safety_scores_job` | 1 hour | Rebuilds yesterday's and today's safety scores from `vehicle_penalties` |
| `close_stale_trips_job` | 10 minutes | Watchdog for trips that never received a stop |
| `refresh_recent_area_vehicle_day` | 15 minutes | Per-area daily stats for the weather and areas report |
| `vehicle_daily_distance` refresh | 1 hour | Continuous aggregate of daily km per vehicle |
| `vehicle_penalties` refresh | 15 minutes | Continuous aggregate of daily penalty points |

List them with:

```sql
SELECT job_id, proc_name, schedule_interval, scheduled, next_start
FROM timescaledb_information.jobs;
```

## Backend scheduled jobs (node-cron)

The Express server starts four more jobs of its own in `backend/index.js`:

| Job | Source |
|---|---|
| Safety score refresh | `src/jobs/safetyScoreRefreshJob.js` |
| Fuel calculation | `src/jobs/fuelCalculationJob.js` |
| Risk prediction | `src/jobs/riskPredictionJob.js` |
| Coaching outcomes | `src/jobs/coachingOutcomeJob.js` |

These only run when the backend runs as a long-lived server (`NODE_ENV` of `development` or unset). They are **not** started when `NODE_ENV=lambda` or `test`, so in the Lambda deployment they need a separate trigger, such as an EventBridge schedule, to run at all.

## Time and the data clock

- The database stores timestamps in UTC. South African time (SAST) is UTC+2.
- Weather and area reports use South African calendar days (`Africa/Johannesburg`).
- `data_now()` and `data_today()` exist for replayed or delayed data, so dashboards can anchor on the newest telemetry rather than the wall clock.

## Backend request flow

1. The frontend sends the Cognito access token with each request.
2. `authenticate` looks the user up by their Cognito identity and re-checks `role` and `is_active` from the database **on every request**, so a role change or deactivation takes effect immediately.
3. `requireRole` checks the route's allowed roles.
4. `requireFleetGroupAccess` sets `req.fleetGroupIds`, which controllers use to scope every query (see [Roles and Access](Roles-and-Access)).
5. The controller runs parameterised SQL through the shared `pg` pool.
