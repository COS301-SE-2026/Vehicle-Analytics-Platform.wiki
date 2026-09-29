# Roles and Access

## Roles

| Role | Who | Can see |
|---|---|---|
| `admin` | Platform administrators | Every fleet group and vehicle; user management |
| `fleet_manager` | Managers responsible for one or more fleet groups | Only the fleet groups they are assigned to |
| `viewer` | Default role for every new sign-up | Scope still to be decided by the team; until then, no fleet data |

Only an admin can change a user's role or deactivate a user, and nobody can change their own role or deactivate themselves. Changes take effect on the user's next request, not their next login, because the backend re-reads the role and active flag from the database every time.

## Fleet groups

- A **fleet group** is a named set of vehicles. Each vehicle belongs to at most one group (`vehicles.fleet_group_id`).
- Admins assign managers to groups (`fleet_manager_assignments`). A manager can be assigned to several groups.
- Every assignment and removal is recorded in `fleet_assignment_audit_log`. The notifications bell reads this log to tell a manager when they gain or lose access to a group.
- Groups are soft-deleted (`deleted_at`), so their history stays intact. Deleting a group removes its manager assignments.

## How scoping works in code

`requireFleetGroupAccess` sets `req.fleetGroupIds` before any controller runs:

| Value | Meaning |
|---|---|
| `null` | Unrestricted. **Admins only.** |
| `[1, 4, 7]` | Only vehicles in these groups |
| `[]` | No fleet data at all |

Rules for every controller and query:

1. **Never turn `[]` into `null`.** An empty list means "sees nothing". Converting it to `null` would give an unassigned manager admin-level visibility.
2. **Anything that isn't explicitly an admin gets a list**, even if it's empty. Unknown or future roles default to no access.
3. Filter with `v.fleet_group_id = ANY($1::bigint[])`; with an empty array this correctly matches no rows.
4. Endpoints that take an ID (vehicle, trip, geofence, alert) must check that the item belongs to one of the caller's groups, and return 404 rather than 403 so they don't reveal that it exists.

## Custom alert rules

- A rule belongs to the manager who created it and applies to one fleet group.
- A manager can only create or move a rule into a group they are assigned to.
- Triggered alerts are visible to every manager assigned to the alert's group, and are acknowledged, then resolved, in that order.

## Geofences and hotspots

- A geofence with no `vehicle_id` is shared; one with a `vehicle_id` is visible only to that vehicle's fleet.
- Automatic hotspots created from a single vehicle's events are attached to that vehicle, so another fleet's driving behaviour isn't visible across fleets.
