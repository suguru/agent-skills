# Schema And Relations

Use this reference when adding or changing tables, columns, relations, generated types, enums, indexes, or validation schemas.

## Dialect Imports

Match the existing dialect and style in the repo.

```ts
// PostgreSQL
import {
  pgTable,
  text,
  timestamp,
  uniqueIndex,
  uuid,
} from "drizzle-orm/pg-core";

// MySQL
import {
  mysqlTable,
  int,
  varchar,
  timestamp,
  uniqueIndex,
} from "drizzle-orm/mysql-core";

// SQLite
import {
  sqliteTable,
  integer,
  text,
  uniqueIndex,
} from "drizzle-orm/sqlite-core";

// Relations
import { relations } from "drizzle-orm";
```

Do not convert a file from one column-builder style to another unless that is the task. Drizzle docs and projects may use both named columns such as `text("email")` and config-driven names such as `text()` with `casing` on the db client.

## Table Pattern

```ts
import { relations } from "drizzle-orm";
import {
  pgTable,
  text,
  timestamp,
  uniqueIndex,
  uuid,
} from "drizzle-orm/pg-core";

export const users = pgTable(
  "users",
  {
    id: uuid("id").defaultRandom().primaryKey(),
    email: text("email").notNull(),
    name: text("name").notNull(),
    createdAt: timestamp("created_at", { withTimezone: true })
      .notNull()
      .defaultNow(),
  },
  (table) => [uniqueIndex("users_email_idx").on(table.email)],
);

export const posts = pgTable("posts", {
  id: uuid("id").defaultRandom().primaryKey(),
  authorId: uuid("author_id")
    .notNull()
    .references(() => users.id, { onDelete: "cascade" }),
  title: text("title").notNull(),
});

export const usersRelations = relations(users, ({ many }) => ({
  posts: many(posts),
}));

export const postsRelations = relations(posts, ({ one }) => ({
  author: one(users, {
    fields: [posts.authorId],
    references: [users.id],
  }),
}));

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

## Constraints And Indexes

- Put database-enforced foreign keys in table definitions with `references()`.
- Put relation graph names in `relations()` so `db.query.*` can infer nested reads.
- Use named indexes and constraints. Stable names make generated migrations easier to review.
- Use dialect-specific builders for composite indexes, unique constraints, primary keys, and foreign keys.
- For self-references, use the dialect's `Any*Column` helper if TypeScript needs a recursive annotation.

## Defaults And Timestamps

- For PostgreSQL generated UUID primary keys, use `uuid("id").defaultRandom().primaryKey()` and type foreign keys with `uuid(...)` to match.
- Use database defaults such as `defaultNow()` or `default(...)` with a SQL expression when inserts outside Drizzle should get the same default.
- Use `$default`, `$defaultFn`, or `$onUpdate` only when an application-side Drizzle default/update hook is intended.
- For SQLite timestamps, check the repo's existing mode: text timestamps, integer timestamps with `{ mode: "timestamp" }`, or SQL defaults are all common.

## Naming And Casing

- If the project uses explicit database column names, continue using them: `createdAt: timestamp("created_at")`.
- If the db client uses Drizzle's `casing` option, follow that convention and avoid redundant explicit names unless needed.
- Keep exported table and relation names stable. Renaming exports can break app imports even when the SQL table name is unchanged.

## Enums And Custom Types

- For PostgreSQL enums, use `pgEnum` and remember enum value changes can require careful migration review.
- For MySQL enums, use the MySQL dialect's enum builder.
- For SQLite, model enum-like values with TypeScript `$type<...>()`, check constraints if the project uses them, or app-level validation.
- For JSON columns, use `$type<T>()` to preserve app-level typing, but remember the database does not validate that TypeScript shape by itself.

## Validation Schemas

When the project uses validation libraries, prefer generated schemas from the Drizzle ecosystem instead of duplicating shapes by hand.

```ts
import {
  createInsertSchema,
  createSelectSchema,
  createUpdateSchema,
} from "drizzle-zod";
import { users } from "./schema";

export const insertUserSchema = createInsertSchema(users);
export const selectUserSchema = createSelectSchema(users);
export const updateUserSchema = createUpdateSchema(users);
```

Customize generated schemas at the boundary, for example request-only refinements, omitted server-managed columns, or stricter public API constraints.
