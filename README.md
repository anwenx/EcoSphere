# EcoSphere: smart waste collection platform

A platform for managing waste bins, collection vehicles and routes.
**Status: in development.** It is not production-ready.

## Services

| Service | Stack | What it does |
|---|---|---|
| `apps/web` | React, TypeScript, Vite, Tailwind, MapLibre | Login, dashboard, operations map and bins pages |
| `apps/api` | Node.js, Express, TypeScript, Prisma | REST API: auth, bins, routes, drivers, alerts, audit log |
| `services/optimizer` | Python, FastAPI, Google OR-Tools | Plans collection routes (capacitated vehicle routing) |

Data is stored in PostgreSQL (PostGIS image).

## Route optimization

Routes are solved as a capacitated vehicle routing problem. It accounts for vehicle
capacity, maximum stops, route duration and optional time windows. Bins that cannot be
served are reported rather than silently dropped. Without a road-network provider,
distances are straight-line approximations and are labelled as such.
See [`docs/optimization.md`](docs/optimization.md).

## Local development

Needs Node.js 20 or newer, Python and PostgreSQL. Create a `.env` with at least
`DATABASE_URL` and `JWT_SECRET` (32+ characters). Set `OPTIMIZER_SERVICE_TOKEN`
(16+ characters) to enable optimization.

```bash
npm install
npm run db:migrate
npm run db:seed
npm run dev:api   # port 4000
npm run dev:web   # port 5173
```

## Known gaps

- The Docker Compose setup has not been verified, and the API Dockerfile it refers to is missing.
- A clean setup from these steps has not been verified.
