# Adapters

Use this reference when creating or changing Drizzle database clients, adding a driver, moving between runtimes, or debugging connection behavior.

## Selection Checklist

- Identify runtime: Node.js, Bun, Next.js route/server action, edge runtime, Cloudflare Worker, React Native, local script, or test runner.
- Identify database: PostgreSQL, MySQL, SQLite, Turso/libSQL, D1, SingleStore, MSSQL, or another supported target.
- Reuse the project's existing driver unless the task is explicitly to switch drivers.
- Confirm the driver import path from installed packages or current official docs. Drizzle adapter paths are version-sensitive.
- Pass `{ schema }` to `drizzle` when using the relational query API.

## Common Patterns

PostgreSQL with `postgres`:

```ts
import { drizzle } from "drizzle-orm/postgres-js";
import postgres from "postgres";
import * as schema from "./schema";

const client = postgres(process.env.DATABASE_URL!);
export const db = drizzle(client, { schema });
```

PostgreSQL with `pg`:

```ts
import { drizzle } from "drizzle-orm/node-postgres";
import { Pool } from "pg";
import * as schema from "./schema";

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool, { schema });
```

SQLite or Turso/libSQL:

```ts
import { createClient } from "@libsql/client";
import { drizzle } from "drizzle-orm/libsql";
import * as schema from "./schema";

const client = createClient({
  url: process.env.DATABASE_URL!,
  authToken: process.env.DATABASE_AUTH_TOKEN,
});

export const db = drizzle(client, { schema });
```

Cloudflare D1:

```ts
import { drizzle } from "drizzle-orm/d1";
import * as schema from "./schema";

export function createDb(env: Env) {
  return drizzle(env.DB, { schema });
}
```

## Runtime Notes

- Node servers usually want a shared pool or singleton. Avoid creating a new pool for every request.
- Serverless and edge runtimes need drivers designed for short-lived or fetch-based execution, such as HTTP or worker-compatible drivers.
- Next.js development may need a global cached client to avoid connection churn during hot reload. Follow the repo's existing pattern if present.
- Test code often uses a separate local database, in-memory SQLite, Testcontainers, or transaction rollbacks. Do not point tests at production env vars.
- For `db.query.*`, missing `{ schema }` at client creation is a common cause of missing query properties.

## Casing

When the client is configured with Drizzle's `casing` option, TypeScript property names and database column names may intentionally differ. Preserve the existing convention and avoid adding explicit column names that fight the global casing strategy.

## Environment And Secrets

- Keep secrets in env vars, not source files or committed config.
- Preserve the repo's env validation layer if it has one.
- If credentials are missing, fail clearly with the missing variable name.
- Avoid logging full connection URLs; redact passwords and tokens in diagnostics.
