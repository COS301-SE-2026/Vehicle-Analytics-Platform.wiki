# Getting Started

How to run the platform locally.

## Prerequisites

- Node.js, a current LTS release
- PostgreSQL with the **PostGIS** and **TimescaleDB** extensions available
- The OpenStreetMap road import tools described in `database/osm/README.md`
- Access to the team's AWS Cognito user pool (ask a team member for the pool and client IDs)

## 1. Database

Create a database, then run the migrations **in version order**. Plain `ls` sorts `V10` before `V2`, so use `sort -V`.

The road, place and boundary tables come from the OpenStreetMap import, and V6 onwards depend on them. Run the early migrations first, then the import, then the rest:

```bash
cd database
createdb fleet_analytics

run_migrations() {  # run_migrations <from> <to>
  for f in $(ls migrations/V*__*.sql | sort -V); do
    v=$(basename "$f" | sed -E 's/^V([0-9]+)__.*/\1/')
    if [ "$v" -ge "$1" ] && [ "$v" -le "$2" ]; then
      echo "== $f"
      psql -v ON_ERROR_STOP=1 -d fleet_analytics -f "$f" || return 1
    fi
  done
}

run_migrations 0 5        # users, extensions, core telemetry tables
# Import OpenStreetMap roads, places and boundaries now (see database/osm/README.md)
run_migrations 6 9999     # everything else
```

## 2. Backend

```bash
cd backend
npm install
cp .env.example .env      # then fill in the values below
npm run dev               # nodemon; listens on http://localhost:4000
```

Check it's up: `curl http://localhost:4000/api/health`.

| Variable | Purpose |
|---|---|
| `PORT` | Port for the local server. Default `4000`. |
| `NODE_ENV` | `development` locally, `test` for tests, `lambda` when deployed. See the note below. |
| `COGNITO_USER_POOL_ID` | Cognito user pool |
| `COGNITO_CLIENT_ID` | Cognito app client |
| `COGNITO_REGION` | Default `af-south-1` |
| Database connection | See `backend/src/db/pool.js` for the variable names |

`NODE_ENV` changes behaviour, so set it deliberately:

- `lambda`: no local server is started, and the scheduled backend jobs don't run (see [Architecture](Architecture)).
- `test`: the scheduled jobs don't start.
- `development`: the local server starts with the scheduled jobs.

## 3. Frontend

```bash
cd frontend
npm install
echo "VITE_API_URL=http://localhost:4000" > .env.local
npm run dev               # Vite prints the local URL, usually http://localhost:5173
```

Always set `VITE_API_URL`. Some frontend services fall back to a different default port if it's missing.

## 4. Your first admin account

1. Sign up through the app and verify your email. New accounts get the `viewer` role.
2. Promote yourself in the database:

```sql
UPDATE users SET role = 'admin' WHERE email = 'you@example.com';
```

3. Sign out and back in. From then on, admins can manage other users' roles in the app.

## Next steps

- [Architecture](Architecture) for how the pieces fit together
- [Testing and CI](Testing-and-CI) before opening your first pull request
- [Database Migrations](Database-Migrations) before changing the schema
