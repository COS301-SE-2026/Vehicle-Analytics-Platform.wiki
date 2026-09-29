# Testing and CI

## Running the tests

| Part | Command (run inside the folder) | Framework |
|---|---|---|
| Backend | `cd backend && npm test` | Jest (Node environment) with Supertest |
| Frontend | `cd frontend && npm test` | Jest (jsdom) with React Testing Library |
| Database | `database/__tests__/` | Jest against a test database (`testDbConfig.js`) |

Both `npm test` scripts run with coverage and `--runInBand` (one test file at a time). Run a single file with `npx jest path/to/file.test.js`.

## Coverage thresholds

A test run fails if coverage drops below these:

| Part | Branches | Functions | Lines | Statements |
|---|---|---|---|---|
| Backend (`src/**/*.js`, except `app.js`) | 75% | 80% | 80% | 80% |
| Frontend (`src/**/*.{js,jsx}`) | 10% | 10% | 10% | 10% |

Coverage reports are written to `coverage/` as text and `lcov` (which SonarCloud reads).

## Backend tests

- Tests live in `backend/__tests__/`. Shared setup runs from `__tests__/setup/jest.setup.js`.
- Integration tests in `backend/__integration__/` are excluded from `npm test`.
- `npm test` sets `NODE_ENV=test`.

## Frontend tests

- Tests live in `frontend/src/__tests__/`, one file per component, named `ComponentName.test.jsx`.
- `@/` in imports maps to `src/`, as in the app.
- CSS and images are stubbed, and `mapbox-gl` and `@mapbox/mapbox-gl-draw` are replaced with mocks from `frontend/__mocks__/`.
- `@testing-library/jest-dom` matchers (`toBeInTheDocument`, `toHaveClass`, …) are available in every test.

### Conventions

- Name `describe` blocks `"Component: behaviour"`, for example `"Geofence: layer mode controls"`.
- Mock child components with `jest.mock` when a test is about the parent's logic, and render them with test IDs that expose the props you want to check.
- Prefer `fireEvent` from `@testing-library/react`.
- **Never put a side effect such as `fireEvent` inside a `waitFor` callback.** `waitFor` re-runs its callback until it passes, so the event can fire several times. SonarCloud flags this. Fire the event first, then `await waitFor(() => expect(...))`.
- Components built on Radix popovers or tooltips need a `ResizeObserver` stub in jsdom:

```js
beforeAll(() => {
  if (!global.ResizeObserver) {
    global.ResizeObserver = class {
      observe() {}
      unobserve() {}
      disconnect() {}
    };
  }
});
```

## Linting

`npm run lint` in `frontend/` or `backend/` (ESLint). `npm run lint:fix` in the backend fixes what it can.

## CI

CI builds a fresh database from `database/migrations/` in order, with `psql` stopping at the first error, then runs the tests. A migration that uses a function no earlier migration creates fails at this step. See [Database Migrations](Database-Migrations).

SonarCloud analyses every pull request and comments on new issues and coverage.
