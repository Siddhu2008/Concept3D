# GATE 3D Learning Platform

A monorepo for the GATE 3D Learning Platform, built with Next.js, NestJS, TypeScript, and PostgreSQL.

## Technology Stack

- Frontend: Next.js App Router with TypeScript
- Backend: NestJS with TypeScript
- Database: PostgreSQL through Docker
- Package manager: npm workspaces
- Future shared tooling: Prisma and visualization packages

## Repository Structure

```text
gate-3d-learning/
├── apps/
│   ├── web/                 # Next.js frontend
│   └── api/                 # NestJS backend
├── packages/
│   ├── database/            # Shared database package
│   ├── shared/              # Shared types and utilities
│   └── visualization/       # Visualization package
├── infrastructure/docker/   # Docker infrastructure
└── docs/                    # Project documentation
```

## Prerequisites

- Node.js 20 or newer
- npm 10 or newer
- Docker Desktop or Docker Engine

## Setup

```bash
npm install
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env`.

## Development

Run the frontend and backend independently:

```bash
npm run dev:web
npm run dev:api
```

Run both applications from the workspace root:

```bash
npm run dev:stack
```

- Frontend: http://localhost:3000
- Backend: http://localhost:3001

## Other Commands

```bash
npm run build
npm run lint
npm test
```

Individual application commands are also available:

```bash
npm run build:web
npm run build:api
npm run test:e2e
```

## PostgreSQL

The database configuration is in `infrastructure/docker/docker-compose.yml`. Copy the
environment template before starting the service:

```bash
Copy-Item .env.example .env
```

Start PostgreSQL from the repository root:

```bash
docker compose up -d
```

Check service and health status:

```bash
docker compose ps
```

Follow PostgreSQL logs:

```bash
docker compose logs -f postgres
```

Stop PostgreSQL and remove containers and networks while preserving the named volume:

```bash
docker compose down
```

Remove the named volume as well only when local database data should be deleted:

```bash
docker compose down -v
```

Connect to the database from the Docker host with `psql`:

```bash
psql "postgresql://concept3d:concept3d_local_password@localhost:5432/concept3d"
```

Or open a PostgreSQL shell inside the container:

```bash
docker compose exec postgres psql -U concept3d -d concept3d
```

Database-aware GUI clients can connect with host `localhost`, port `5432`, database
`concept3d`, and the matching local user and password. Replace the example password
with `POSTGRES_PASSWORD` from the local `.env` file. Do not commit `.env`.

Database models and Prisma configuration are intentionally out of scope for this setup.
