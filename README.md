# my-api — Example GraphQL backend for AdminForth

A minimal GraphQL API that serves as the backend for the [Working without direct database connection](https://adminforth.dev/docs/tutorial/Advanced/working-without-direct-database-connection) tutorial. AdminForth connects to this API instead of a database directly.

Exposes two entities — `Apartment` and `AdminUser` — via GraphQL queries and mutations backed by PostgreSQL through Prisma.

Demo only: the API has no authentication and returns password hashes, so do not make it reachable from a network.

## Prerequisites

A running PostgreSQL instance. Quickest way with Docker:

```bash
docker run -d \
  --name my-api-pg \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=mypassword \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  postgres:16
```

Or start a locally installed PostgreSQL:

```bash
sudo systemctl start postgresql
```

## Setup

```bash
pnpm install
```

Create a `.env` file:

```bash
DATABASE_URL=postgresql://myuser:mypassword@localhost:5432/mydb
```

Run the migration and generate the Prisma client (PostgreSQL must be running):

```bash
npx prisma migrate dev --name init && npx prisma generate
```

## Run

```bash
npx tsx index.ts
```

API available at `http://localhost:3001/graphql`.
