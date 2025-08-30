# Local Database Setup (Dev)

This guide explains how any collaborator can spin up a **local Postgres database** for the project using Docker + Prisma, seed it with demo data, and keep it persistent across restarts.

> **TL;DR**
>
> 1. Install Docker Desktop + Node.js
> 2. `docker compose up -d db`
> 3. `npx prisma generate`
> 4. `npx prisma migrate dev --name init`
> 5. `node --env-file=.env.local prisma/seed.mjs`
> 6. `npx prisma studio`

---

## Prerequisites

* **Docker**

  * macOS: Docker Desktop
  * Windows: Docker Desktop + **WSL2** (Ubuntu recommended)
  * Linux: Docker Engine + Docker Compose plugin
* **Node.js** 18+ (20+ recommended)
* **Git**

> **Windows notes**
>
> * Ensure WSL2 is installed and set as default: `wsl --set-default-version 2`
> * In Docker Desktop → *Settings → Resources → WSL Integration* → enable your distro.

---

## Environment model (Dev vs Prod)

* **Local dev DB** runs in Docker and is controlled by `.env.local`.
* **Production** uses Supabase (managed Postgres) with environment variables set in Vercel.
* Seeding is **guarded** so you can’t accidentally seed anything but dev.

---

## Files you need

Make sure the following files exist in your project folder:

### 1) `docker-compose.yml`

```yaml
name: meld-dev
services:
  db:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: meld_dev
    ports:
      - "5432:5432"  # change left side to 5433 if 5432 is busy
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

> **Persistence:** Data lives in the named volume `pgdata`. Stopping/starting the container keeps your data. Only `docker compose down -v` deletes it.

### 2) `.env.local`

```dotenv
# Mark this environment as dev (used by seed safety guard)
APP_ENV=dev

# Local Postgres
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/meld_dev
DIRECT_URL=postgresql://postgres:postgres@localhost:5432/meld_dev

# Seed helpers (optional)
DEMO_USER_ID=demo-user-id
DEMO_JAR_NAME=Demo Jar
```

> If you changed the host port to 5433, update both URLs accordingly.

### 3) Prisma seed guard (top of `prisma/seed.mjs`)

```js
if (process.env.APP_ENV !== 'dev') {
  console.error('Refusing to seed non-dev DB. Set APP_ENV=dev in .env.local');
  process.exit(1);
}
```

### 4) Prisma config (Prisma 7-compatible)

If you previously had `"prisma": { "seed": ... }` in **package.json**, move it to `prisma.config.ts`:

```ts
// prisma.config.ts
import { defineConfig } from 'prisma/config';
import 'dotenv/config';

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    seed: 'node --env-file=.env.local prisma/seed.mjs',
  },
});
```

*(This file lives at the repo root.)*

---

## One-time setup

Run these from the repo root after cloning.

0. **Install dependencies**

```bash
npm install
```

1. **Start Postgres**

```bash
npm run db:up
```

2. **Generate Prisma client** (safe, codegen only)

```bash
npx prisma generate
```

3. **Create tables** (applies migration to your local DB)

```bash
npm run db:migrate:dev -- --name init
```

> If a migration already exists, you can omit `-- --name init`.

4. **Seed demo data**

```bash
npm run db:seed:dev
# or, with Prisma config enabled:
# npx prisma db seed
```

5. **Inspect data** (optional, GUI)

```bash
npm run studio
```

---

## Daily workflow

* Start DB: `docker compose up -d db`
* Run app: `npm run dev`
* Stop DB: `docker compose stop`
* Restart DB: `docker compose restart db`

> Data persists across restarts. Only destroy the volume if you want a clean slate.

---

## Resetting the local database (dev only)

If you want to drop everything and reseed (keeps the Docker volume, just recreates tables):

```bash
npm run db:reset:dev
# runs: prisma migrate reset --force --skip-seed && node --env-file=.env.local prisma/seed.mjs
```

Or hard reset (deletes the Docker volume and starts fresh):

```bash
docker compose down -v
npm run db:up
npx prisma generate                      # optional if schema changed
npm run db:migrate:dev -- --name init    # omit --name if a migration already exists
npm run db:seed:dev
```
---

## Port conflicts

If port 5432 is in use:

1. Change compose mapping to `"5433:5432"`.
2. Update `.env.local` URLs to `localhost:5433`.

---

## Troubleshooting

### Docker engine not reachable (Windows)

Error like: `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified`.

* Start Docker Desktop and ensure **Linux containers**.
* Verify WSL2: `wsl --status`, `wsl --update`, Docker → *WSL Integration* enabled.
* Switch context: `docker context use desktop-linux`.
* Smoke tests: `docker version`, `docker run --rm hello-world`.

### `node prisma ...` errors (Node tries to execute a file named `prisma`)

Use the Prisma CLI via \`\`. For env loading with `.env.local`, either:

* Temporarily `copy .env.local .env` before Prisma commands, **or**
* Install `dotenv-cli` and run: `dotenv -e .env.local -- npx prisma migrate dev`.

### `Relation "X" does not exist`

You skipped migrations. Run `npx prisma migrate dev` (or `npx prisma db push` for quick prototyping).

### UUID extensions

Not needed. The schema uses `cuid()` for IDs (app-generated strings), so no `pgcrypto`/`uuid-ossp` required.

### Prisma deprecation: `package.json#prisma`

Move seed config to `prisma.config.ts` as shown above.

---

## Compose project & container names

Compose uses the folder (or `name:` in compose) as the **project name**. Container names look like `meld-dev-db-1`.

* To customize project name permanently, add at the top of `docker-compose.yml`:

  ```yaml
  name: meld-dev
  ```
* If you change the project name later, Compose will create a **new** volume. To reuse your old data, declare the volume as external:

  ```yaml
  volumes:
    pgdata:
      external: true
      name: <old_volume_name>
  ```

---

## Optional: Full local Supabase stack

If you also want local **Auth/Storage/Functions**:

```bash
# install CLI (macOS example)
brew install supabase/tap/supabase
supabase init
supabase start  # exposes local Postgres usually at port 54322
```

Then set in `.env.local`:

```dotenv
DATABASE_URL=postgresql://postgres:postgres@localhost:54322/postgres
DIRECT_URL=postgresql://postgres:postgres@localhost:54322/postgres
```

Migrate/seed exactly the same as above.

---

## Safety rules (please read)

* **Never** run dev seeds against production. The seed script refuses to run unless `APP_ENV=dev`.
* In production (Vercel), set env vars in the dashboard; do not rely on `.env.production` files.
* Use `npx prisma migrate deploy` for prod; avoid `migrate dev` in prod.

---

## Quick reference

* Start DB: `docker compose up -d db`
* Apply schema: `npx prisma migrate dev --name <msg>`
* Seed: `node --env-file=.env.local prisma/seed.mjs` (or `npx prisma db seed`)
* GUI: `npx prisma studio`
* Stop DB: `docker compose stop`
* Reset (drop/reseed): `npx prisma migrate reset --force --skip-seed && node --env-file=.env.local prisma/seed.mjs`

---

If anything in this doc feels off or you hit a new error, open an issue titled \*\*“Local DB Setup: \*\*\*\* \*\***”** and paste your command + full error.
