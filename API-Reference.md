# API Reference

Every endpoint the backend exposes, from `backend/src/app.js` and `backend/src/routes/`.

## Conventions

- **Base path:** all endpoints start with `/api`.
- **Authentication:** send the Cognito access token as `Authorization: Bearer <token>`. Only `/api/auth/register`, `/api/auth/login` and `/api/health` work without one.
- **Responses:** successful responses wrap the payload in `data`. Errors return `{ "error": "message" }` with a matching HTTP status.
- **Rate limit:** 1,000 requests per 15 minutes per client IP.
- **Scoping:** for fleet managers, list endpoints only return vehicles in their assigned fleet groups, and ID endpoints return 404 for anything outside them. See [Roles and Access](Roles-and-Access).

Role key: **A** = `admin`, **FM** = `fleet_manager`, **V** = `viewer`.

## Auth: `/api/auth`

| Method | Path | Roles | Notes |
|---|---|---|---|
| POST | `/register` | public | Body: `name`, `email`, `password` (8–128 chars). New users get the `viewer` role. |
| POST | `/login` | public | Body: `email`, `password`. Returns access, ID and refresh tokens plus the user. |
| POST | `/logout` | any signed-in user | Signs the user out of Cognito everywhere. |

## Admin: `/api/admin`

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/users` | A | Query: `page`, `limit` (max 100) |
| PATCH | `/users/:userId/role` | A | Body: `role` = `admin`, `fleet_manager` or `viewer`. Can't change your own role. |
| DELETE | `/users/:userId` | A | **Deactivates** the user (disables their Cognito login and sets `is_active = false`); nothing is deleted. |

## Dashboard: `/api/dashboard`

All: A, FM, V.

| Method | Path | Notes |
|---|---|---|
| GET | `/kpis` | Total and active vehicles, alerts today, distance today |
| GET | `/alerts` | Recent driving and security alerts. Query: `limit` (max 100) |
| GET | `/activity` | Active vehicles over time. Query: `range` = `day` or `week` |
| GET | `/total-distance` | Lifetime and today's distance |
| GET | `/stats` | Vehicle status counts and user counts |

## Vehicles: `/api/vehicles`

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/` | A, FM, V | Paged list. Query: `status`, `fleet_group_id`, `page`, `limit` |
| GET | `/locations` | A, FM, V | Live positions for the map |
| GET | `/buffer` | A, FM, V | Recent positions for map playback |
| GET | `/:vehicleId` | A, FM, V | Details, current trip and recent events |
| GET | `/:vehicleId/trips` | A, FM, V | Query: `limit` (max 100), `before` (for paging) |
| GET | `/:vehicleId/safety-trend` | A, FM, V | Query: `days` (max 365) |
| PATCH | `/:vehicleId/fleet-group` | A | Move a vehicle to a fleet group |

## Safety scores: `/api/safety`

All: A, FM, V.

| Method | Path | Notes |
|---|---|---|
| GET | `/scores` | Every vehicle's daily score. Query: `date`, or `start_date` and `end_date`; defaults to the latest day |
| GET | `/scores/:vehicleId` | One vehicle. Same query options; defaults to today |

## Trips: `/api/trips`

All: A, FM, V.

| Method | Path | Notes |
|---|---|---|
| GET | `/history/:vehicleId` | Query: `limit` (max 100), `before` |
| GET | `/replay/:tripId` | GPS points (coloured by speed) and events for a completed trip |

## Fleet analytics: `/api/fleet`

All: A, FM, V.

| Method | Path | Notes |
|---|---|---|
| GET | `/analytics` | Score trend, ranked vehicles, event breakdown. Query: `period` = `day`, `week` or `month` |
| GET | `/vehicle/:vehicleId/scores` | Query: `days` (max 90) |

## Fuel: `/api/fuel`

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/vehicle/:vehicleId/history` | A, FM, V | Query: `period` = `day`, `week`, `month` or `year`; `limit` (max 100) |
| GET | `/vehicle/:vehicleId/trend` | A, FM, V | Query: `days` (max 365) |
| GET | `/fleet/history` | A, FM | Query: `period`, `limit` |
| POST | `/vehicle/:vehicleId/calculate` | A | Recalculate one day. Query: `date` (YYYY-MM-DD) |

Fuel figures are estimates from distance, speed and road type, not sensor readings.

## Geofences: `/api/geofences`

| Method | Path | Roles | Notes |
|---|---|---|---|
| POST | `/` | A, FM | Body: `name`, `boundary` (GeoJSON polygon), optional `vehicle_id`, `trigger_type` = `entry`, `exit` or `both` |
| GET | `/` | A, FM, V | Query: `source` (`user`, `auto_hotspot`, `security_marker`) |
| GET | `/geojson` | A, FM, V | All zones as a GeoJSON FeatureCollection. Query: `vehicle_id` |
| GET | `/events` | A, FM, V | Entry, exit, hotspot and security events. Query: `geofence_id`, `vehicle_id`, `limit` |
| DELETE | `/events` | A, FM | Bulk delete. Query: at least one of `geofence_id`, `event_type`, `before` |
| GET | `/discover/stops` | A, FM | Frequent stop clusters. Query: `vehicle_id`, `days`, `radius_km`, `min_points` |
| GET | `/discover/events` | A, FM | Event hotspots. Query: `vehicle_id`, `event_category`, `event_detail`, `days`, `radius_km`, `min_points` |
| POST | `/discover/create` | A, FM | Circular zone from a cluster. Body: `name`, `center_lat`, `center_lng`, `radius_km`, optional `vehicle_id` |
| GET | `/:id` | A, FM, V | |
| PUT | `/:id` | A, FM | Body: any of `name`, `boundary`, `trigger_type` |
| DELETE | `/:id` | A, FM | |

## Fleet groups: `/api/fleet-groups`

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/` | A | All groups |
| POST | `/` | A | Body: `name`, `description` |
| PATCH | `/:id` | A | Body: `name`, `description` |
| DELETE | `/:id` | A | Soft delete; removes manager assignments |
| GET | `/my-groups` | A, FM | The caller's groups |
| GET | `/leaderboard` | A, FM | Managers ranked by fleet performance. Query: `limit` |
| POST | `/:id/assignments` | A | Assign a manager. Body: `managerId` |
| DELETE | `/:id/assignments/:managerId` | A | Remove a manager |
| GET | `/:id/available-vehicles` | A | Query: `status`, `search`, `page`, `limit` |
| PATCH | `/:id/vehicles` | A | Add vehicles. Body: `vehicleIds` |
| PATCH | `/:id/vehicles/unassign` | A | Remove vehicles. Body: `vehicleIds` |

## Custom alert rules: `/api/custom-alerts`

All: FM.

| Method | Path | Notes |
|---|---|---|
| GET | `/rules` | The caller's rules |
| POST | `/rules` | Body: `name`, `fleet_group_id`, `condition_type`, `condition_params` |
| GET | `/rules/:id` | |
| PUT | `/rules/:id` | Same body as create, plus optional `status` |
| PATCH | `/rules/:id/status` | Body: `status` = `active` or `inactive` |
| DELETE | `/rules/:id` | |
| POST | `/backtest` | Try a rule against past data |

`condition_type` is one of `speed_threshold`, `time_based_restriction`, `repeated_unsafe_events`, `safety_score_drop` or `trip_duration_exceeded`.

## Triggered alerts: `/api/alerts`

All: FM.

| Method | Path | Notes |
|---|---|---|
| GET | `/triggered` | Query: `fleet_group_id`, `vehicle_id`, `status`, `condition_type`, `start_date`, `end_date`, `limit`, `offset` |
| GET | `/triggered/new` | Alerts since a time, for pop-up notifications. Query: `since` |
| GET | `/triggered/:id` | |
| PUT | `/triggered/:id/acknowledge` | Only from status `new` |
| PUT | `/triggered/:id/resolve` | Only once acknowledged |
| GET | `/count/new` | Query: `fleet_group_id` |

## Reports: `/api/reports`

All: A, FM.

| Method | Path | Notes |
|---|---|---|
| GET | `/scopes` | Groups and vehicles the caller can report on |
| POST | `/generate` | Fleet performance report. Body: `scope_type`, `scope_id`, `period_type`, and `from`/`to` for custom periods |
| POST | `/weather` | Weather and areas report. Body: `scope_type`, `scope_id`, `days`, optional `end_date` |

See [Report Metrics and Formulas](Report-Metrics-and-Formulas).

## Risk: `/api/risk`

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/vehicle/:vehicleId` | A, FM, V | Query: `days` |
| GET | `/vehicle/:vehicleId/coaching` | A, FM, V | |
| GET | `/vehicle/:vehicleId/similar` | A, FM, V | Query: `k` |
| GET | `/fleet` | A, FM, V | |
| GET | `/notifications` | A, FM, V | Query: `since` |
| POST | `/run` | A, FM | Run the risk prediction |

## Other

| Method | Path | Roles | Notes |
|---|---|---|---|
| GET | `/api/notifications` | A, FM, V | Fleet-group assignment changes for the caller. Query: `since`, `limit` |
| GET | `/api/health` | public | Liveness check |
