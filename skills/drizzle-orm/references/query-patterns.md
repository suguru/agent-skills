# Query Patterns

Use this reference for CRUD, joins, relational queries, transactions, prepared statements, batch APIs, and raw SQL.

## Imports

```ts
import { and, asc, desc, eq, gt, ilike, inArray, isNull, or, sql } from "drizzle-orm";
import { users } from "./schema";
```

Only import operators that are actually used. Use dialect-specific helpers when the repo already does.

## SQL-Like Query Builder

```ts
const rows = await db
  .select({
    id: users.id,
    email: users.email,
  })
  .from(users)
  .where(and(eq(users.email, email), isNull(users.deletedAt)))
  .orderBy(desc(users.createdAt))
  .limit(20);
```

```ts
const [created] = await db
  .insert(users)
  .values({ email, name })
  .returning({ id: users.id, email: users.email });

await db.update(users).set({ name }).where(eq(users.id, userId));
await db.delete(users).where(eq(users.id, userId));
```

`returning()` support depends on the dialect. For MySQL-style projects, check the existing pattern, such as `$returningId()` or a follow-up select.

## Joins And Aggregates

```ts
const rows = await db
  .select({
    userId: users.id,
    postCount: sql<number>`count(${posts.id})`,
  })
  .from(users)
  .leftJoin(posts, eq(posts.authorId, users.id))
  .groupBy(users.id);
```

Use explicit selected fields for joins so result shapes are obvious. For nullable joins, keep downstream types honest instead of forcing non-null casts.

## Relational Query API

Relational queries require passing the schema to `drizzle`.

```ts
import * as schema from "./schema";

export const db = drizzle(client, { schema });

const result = await db.query.users.findMany({
  where: (users, { eq }) => eq(users.id, userId),
  columns: {
    id: true,
    email: true,
  },
  with: {
    posts: {
      columns: {
        id: true,
        title: true,
      },
      orderBy: (posts, { desc }) => [desc(posts.createdAt)],
      limit: 10,
    },
  },
});
```

Use relational queries for nested reads. Use the SQL-like builder when the query needs custom joins, aggregates, CTEs, locks, vendor-specific SQL, or precise SQL control.

## Transactions

```ts
await db.transaction(async (tx) => {
  const [user] = await tx.insert(users).values(newUser).returning();
  await tx.insert(auditEvents).values({ actorId: user.id, action: "user.created" });
});
```

Keep all dependent writes inside the same callback and use `tx`, not `db`, inside the transaction. Check driver support before using nested transactions or custom isolation options.

## Prepared Statements And Placeholders

```ts
import { placeholder } from "drizzle-orm";

const userById = db
  .select()
  .from(users)
  .where(eq(users.id, placeholder("id")))
  .prepare("user_by_id");

const rows = await userById.execute({ id: userId });
```

Use prepared statements for repeated hot-path queries when the driver supports them. Name prepared statements deterministically.

## Raw SQL

```ts
const rows = await db
  .select({
    id: users.id,
    rank: sql<number>`rank() over (order by ${users.createdAt} desc)`,
  })
  .from(users);
```

Use `sql<T>` for expression typing. Keep values interpolated through Drizzle templates; do not build SQL strings with untrusted input.

## Batch APIs

Some serverless drivers expose `db.batch([...])`. Use it only when the configured driver supports it and the operations are independent enough for the driver's documented batch semantics.
