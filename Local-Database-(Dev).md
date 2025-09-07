# Local Supabase Dev Setup (DB + Auth)

This replaces the old Docker‑only Postgres guide. It shows how any collaborator can spin up a **full local Supabase stack** (Auth + Postgres + Studio), connect Prisma, seed demo data, and test API calls.

---

## Prereqs

* **Docker** (required by the Supabase CLI)
* **Node.js 18+**
* **Supabase CLI**

  * macOS: `brew install supabase/tap/supabase`
  * Windows/Linux: see Supabase CLI install docs

> Tip (Windows): enable WSL2 and ensure Docker Desktop is running.

---

## 1) Start Supabase Local

From the repo root (where the `/supabase` folder will live):

```bash
supabase init           # one time
supabase start          # starts local API + Postgres + Studio
supabase status         # copy URLs / keys shown here
```

Take note of:

* **API URL** (e.g. `http://127.0.0.1:54321`)
* **DB URL** (e.g. `postgresql://postgres:postgres@127.0.0.1:54322/postgres`)
* **anon key** (JWT string)
* **Studio URL** (web UI to manage users & tables)

---

## 2) Create `.env.local`

Create or update **`.env.local`** in the repo root:

```env
APP_ENV=dev

# Prisma -> local Postgres (copy from `supabase status`)
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:54322/postgres

# Supabase Local (server-side)
SUPABASE_URL=http://127.0.0.1:54321
SUPABASE_ANON_KEY=<PASTE_LOCAL_ANON_KEY>

# If any client code needs these
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=<PASTE_LOCAL_ANON_KEY>

# Seed helpers
DEMO_USER_ID=
OPERATING_JAR_NAME=Operating
DEMO_JAR_NAME=Savings
```

> Use the exact values printed by `supabase status` on your machine. Restart your dev server after editing envs.

---

## 3) Migrate Prisma against local DB

```bash
npm install
npx prisma generate
npx prisma migrate dev       # applies your existing migrations locally
```

---

## 4) Create a local user in Studio

Open **Studio** (URL from `supabase status`).

1. Go to **Authentication → Users → Add user** (email + password)
2. Copy that user’s **UUID**
3. Paste it into `.env.local` as `DEMO_USER_ID`

---

## 5) Seed demo data

The seed script is guarded to run only when `APP_ENV=dev`.

```bash
node prisma/seed.mjs
```

This creates two jars (Operating + Savings), categories/budgets, and some transactions for `DEMO_USER_ID`.

> Want multiple dev users (owner/member/outsider) for testing? Add their UUIDs as envs and extend the seed to upsert `jarMember` rows with different roles.

---

## 6) Get a `jarId` for testing

**Option A (GUI):**

```bash
npx prisma studio
```

Open the **Jar** table and copy the `id` of **Operating**.

**Option B (quick script):**

```bash
node -e "import('@prisma/client').then(async m=>{const p=new m.PrismaClient();const u=process.env.DEMO_USER_ID;const rows=await p.jar.findMany({where:{createdBy:u},select:{id:true,name:true}});console.log(rows);await p.$disconnect();})"
```

---

## 7) Test with Postman (Bearer token flow)

You can call your API with a **Supabase access token**.

### 7.1 Login (password grant)

```
POST  {{SUPABASE_URL}}/auth/v1/token?grant_type=password
Headers:  apikey: {{SUPABASE_ANON_KEY}}
          Content-Type: application/json
Body:     { "email": "<local-email>", "password": "<password>" }
```

Save `access_token` (and `refresh_token`) as Postman env vars.

### 7.2 Call your API

```
GET  http://localhost:3000/api/jars/{{jarId}}/transactions
Header: Authorization: Bearer {{access_token}}
```

Expect **200** with rows. For **POST** routes, send JSON and expect **201** on create.

> Your server already accepts `Authorization: Bearer <JWT>` and validates it with Supabase.

### 7.3 Refresh token (when access token expires)

```
POST  {{SUPABASE_URL}}/auth/v1/token?grant_type=refresh_token
Headers: apikey: {{SUPABASE_ANON_KEY}}, Content-Type: application/json
Body:    { "refresh_token": "{{refresh_token}}" }
```

Update `access_token` from the response.

---

## Daily workflow

```bash
supabase start         # start local stack (once per boot)
npm run dev            # start Next.js
# prisma changes:
npx prisma migrate dev
node prisma/seed.mjs   # reseed if you need new demo rows
```

Stop/restart Supabase any time:

```bash
supabase stop
supabase start
```

---

## Resetting the local DB

**Soft reset (drop/recreate tables, keep volumes):**

```bash
npx prisma migrate reset --force --skip-seed
node prisma/seed.mjs
```

**Hard reset (wipe all data/volumes):**

```bash
supabase stop
supabase db reset      # or: supabase start --reset
```

Re-run migrate/seed afterwards.

---

## Applying config changes

If you edit `supabase/config.toml` (e.g., JWT expiry), restart the stack:

```bash
supabase stop
supabase start
```

New tokens will use the new expiry; re-login to mint one.

---

## Safety rules

* **Never** put the service‑role key in client apps or Postman.
* Keep local and prod projects **separate**. On Vercel, set env vars to your **prod** Supabase project; locally use `.env.local` with **Supabase Local** values.
* For APIs that require special privileges (e.g., delete a jar), gate with app‑level roles (e.g., `MemberRole.OWNER`) rather than special JWTs.

---

## Troubleshooting

* **401 Unauthorized**: missing/expired bearer token; re‑login or refresh. Ensure your request has `Authorization: Bearer <token>`.
* **403 Forbidden**: user isn’t a member of that jar; check `jarMember` in Studio or re‑seed.
* **Port conflicts**: choose different ports in `supabase/status` or stop other local DBs.
* **500 from API**: check your dev server console; usually an env typo or failing Prisma query.

---

If anything changes or you hit a new error, please update this page and/or open an issue titled **“Local Supabase Setup: <short summary>”** with your command and full error output.
