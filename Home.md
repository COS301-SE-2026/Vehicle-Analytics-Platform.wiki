# Vehicle Analytics Platform

A fleet telematics platform. Vehicle tracking devices send GPS positions and driving events; the platform turns them into live maps, trips, safety scores, geofence alerts, custom alert rules and fleet reports for administrators and fleet managers.

## Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite), Tailwind, shadcn/ui, Recharts |
| Backend | Node.js / Express, deployed to AWS Lambda behind API Gateway |
| Database | PostgreSQL with PostGIS and TimescaleDB |
| Authentication | AWS Cognito |
| Ingestion | AWS Lambda writing into the database |
| Weather data | Open-Meteo (daily rainfall and temperature) |
| Road and place data | OpenStreetMap import |
| Tests and quality | Jest + React Testing Library, SonarCloud |

## Repository layout

```
frontend/src/     React app: pages/, components/, services/, hooks/, __tests__/
backend/src/      Express API: routes/, controllers/, services/, middleware/, db/, utils/
database/         migrations/, reverse-migrations/, osm/ (road import), __tests__/
```

## Pages

- [Getting Started](Getting-Started): run the platform locally
- [Architecture](Architecture): how data flows from device to dashboard
- [API Reference](API-Reference): every endpoint, its roles and parameters
- [Roles and Access](Roles-and-Access): who can see what
- [Database Migrations](Database-Migrations): rules for changing the schema
- [Report Metrics and Formulas](Report-Metrics-and-Formulas): how every report number is calculated
- [Testing and CI](Testing-and-CI): running tests, coverage and conventions
- [Operations Runbook](Operations-Runbook): diagnosing and fixing production problems

## Editing this wiki

Clone the wiki repository, edit the Markdown files, then commit and push:

```bash
git clone https://github.com/COS301-SE-2026/Vehicle-Analytics-Platform.wiki.git
```

Each file is one page, and the file name becomes the page title (`Database-Migrations.md` → "Database Migrations"). `_Sidebar.md` is the navigation shown on every page. Keep pages in step with the code: when a change alters behaviour described here, update the page in the same week.
