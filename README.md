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

Start the PostgreSQL service with Docker Compose:

```bash
docker compose -f infrastructure/docker/docker-compose.yml up -d
```

Database models and Prisma configuration are intentionally out of scope for the initial setup.
