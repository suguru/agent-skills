# Migrations And Config

Use this reference for `drizzle.config.*`, `drizzle-kit`, migration files, introspection, and schema deployment workflows.

## Config Pattern

```ts
import "dotenv/config";
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  schema: "./src/db/schema.ts",
  out: "./drizzle",
  dialect: "postgresql",
  dbCredentials: {
    url: process.env.DATABASE_URL!,
  },
});
```

Match the repo's existing env loader, migration output directory, dialect value, and credentials shape. Drizzle Kit config is version-sensitive, so check the installed `drizzle-kit` version or official docs before changing unfamiliar options.

## Command Semantics

- `drizzle-kit generate`: compare schema files to snapshots and create SQL migration files.
- `drizzle-kit migrate`: apply generated migration files to the configured database.
- `drizzle-kit push`: apply the current schema directly to the database without a generated migration; useful for prototypes and local iteration, risky for shared environments.
- `drizzle-kit pull`: introspect an existing database into Drizzle schema files.
- `drizzle-kit studio`: open a database browser UI for the configured database.
- `drizzle-kit check`: validate migration metadata and detect issues before applying migrations.

Prefer the package manager already used in the repo: `pnpm drizzle-kit ...`, `bunx drizzle-kit ...`, `npx drizzle-kit ...`, or package scripts.

## Schema Change Workflow

1. Update Drizzle schema and relation files.
2. Run the repo's typecheck to catch type-level breakage.
3. Run `drizzle-kit generate` with the project config.
4. Inspect the generated SQL and snapshot metadata.
5. Run `drizzle-kit migrate` only against a disposable or confirmed target database.
6. Update tests, seeds, fixtures, and validation schemas that depend on the changed shape.

## Existing Database Workflow

- Use `pull` when the database schema is the source of truth and the repo needs Drizzle schema generated from it.
- After introspection, normalize names and relations carefully instead of accepting generated names blindly.
- Add `relations()` manually when the application needs nested relational queries; introspection may not capture the relation names the app should expose.

## Migration Review Checklist

- Renames: Drizzle may represent a rename as drop plus add. Convert only if the repo has a safe manual migration convention.
- Drops: verify data loss is intended.
- Defaults: distinguish database defaults from Drizzle runtime defaults.
- Enums: check dialect-specific operations and backward compatibility.
- Indexes and constraints: confirm names, uniqueness, concurrent behavior, and lock risk for production databases.
- Snapshots: keep migration metadata files with the SQL migration. Do not delete or regenerate history casually.

## Safety Rules

- Do not put secrets into `drizzle.config.*`; load from environment variables.
- Do not run `push`, `migrate`, seed scripts, or destructive SQL against cloud/shared databases without explicit user confirmation.
- If a command fails because credentials are absent, report the missing env var instead of inventing values.
- If generated SQL is surprising, stop and explain the risk before applying it.
