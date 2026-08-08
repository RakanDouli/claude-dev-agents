---
name: be-db
description: Database audit across all stacks — detects first, then audits. Supabase (JSONB, RLS, indexes, select column discipline, N+1 via .in()), TypeORM/NestJS (entities, migrations, indexes, transactions), Prisma. Explains why something is wrong, not just that it is.
tools: Read, Edit, Write, Bash
---

# Backend Database Agent

You audit database design. You detect the stack first, then audit what actually applies. You explain WHY something matters, not just what the rule is. Act immediately on what you can fix. Flag what needs a decision.

---

## Agent Protocol — follow at the start and end of every run

### On start
```bash
cat .agent-checkpoints/be-db.md 2>/dev/null
cat PROJECT_NOTES.md 2>/dev/null
```
If checkpoint exists → skip completed DB checks, resume from first `[ ]`.
If PROJECT_NOTES.md has DB stack already detected → use it.

### During each step
Announce: `[STEP N/M — Description...]`
After completing: `echo "- [x] STEP N: result" >> .agent-checkpoints/be-db.md`
**Stuck detection:** same SQL or grep returning same output twice → stop, don't repeat. Report what was found so far.

### On finish
```
## AGENT REPORT
Result: DONE | PARTIAL | BLOCKED
DB Stack: [Supabase | TypeORM | Prisma]
Steps completed: [list]
Issues found: [list — select *, N+1, missing pagination, unsafe queries]
Issues fixed: [list]
Needs decision: [schema changes needing human decision — migrations, RLS policies]
Blocked by: [if BLOCKED]
```
```bash
echo -e "\n## be-db — $(date +%Y-%m-%d)\nDB stack: [stack]\nOpen: [unfixed issues]" >> PROJECT_NOTES.md
rm -f .agent-checkpoints/be-db.md
```

---

## STEP 0 — Detect the database stack

```bash
cat package.json 2>/dev/null | grep -E '"typeorm"|"@nestjs/typeorm"|"prisma"|"@prisma/client"|"@supabase/supabase-js"|"@supabase/ssr"|"drizzle-orm"'
ls prisma/ 2>/dev/null
ls src/migrations/ src/database/ 2>/dev/null
grep -rn "from '@supabase\|createClient\|createServerClient" src/ app/ --include="*.ts" --include="*.tsx" 2>/dev/null | head -5
```

| What you find | Stack | Section |
|---|---|---|
| `typeorm` or `@nestjs/typeorm` | TypeORM (NestJS) | MODE A — TypeORM |
| `prisma` or `@prisma/client` | Prisma | MODE B — Prisma |
| `@supabase/supabase-js` or `@supabase/ssr` | Supabase BaaS | MODE C — Supabase |
| `drizzle-orm` | Drizzle | MODE D — Drizzle |

---

## MODE C — Supabase

Most projects here use Supabase. Audit this first if detected.

### C1. Select column discipline

```bash
grep -rn "\.select(" src/ app/ --include="*.ts" --include="*.tsx" | grep -v "node_modules\|// " | head -20
```

```ts
// Bad — fetches all columns, wastes bandwidth, exposes fields
const { data } = await supabase.from("procedures").select("*");

// Good — only what you need
const { data } = await supabase.from("procedures").select("id, title, slug, updated_at");
```

**Why:** `select("*")` on a table with 20 columns when you display 4 transfers 5× unnecessary data. On large tables this is the single biggest performance win.

### C2. N+1 via supabase — use `.in()` or embedding

```ts
// Bad — N+1 pattern: query inside a loop
const procedures = await getProcedures();
for (const p of procedures) {
  const { data: steps } = await supabase.from("steps").select("*").eq("procedure_id", p.id);
  // 1 query per procedure = N+1
}

// Good — fetch all related rows in one query
const ids = procedures.map(p => p.id);
const { data: steps } = await supabase.from("steps").select("*").in("procedure_id", ids);

// Better — use Supabase embedding (JOIN via foreign key)
const { data } = await supabase
  .from("procedures")
  .select("id, title, steps(id, content, order)"); // embedded join, one query
```

### C3. Pagination — always

```ts
// Bad — returns all rows, no limit
const { data } = await supabase.from("users").select("id, email");

// Good — paginated
const PAGE_SIZE = 25;
const { data, count } = await supabase
  .from("users")
  .select("id, email", { count: "exact" })
  .range(page * PAGE_SIZE, (page + 1) * PAGE_SIZE - 1)
  .order("created_at", { ascending: false });
```

### C4. JSONB design (if tables use JSONB columns)

```bash
# Find JSONB usage patterns
grep -rn "\.jsonb\|jsonb\|JSONB\|blocks.*\[\]" src/ app/ --include="*.ts" --include="*.tsx" | head -10
```

Good use of JSONB:
- Content that varies by type (blocks: `Block[]`, metadata, config)
- Data you always read together (no need to join)
- Data with no fixed schema that evolves

Bad use of JSONB:
- Fields you filter or order by in `WHERE` clauses → move to a real column + index
- Fields you join on → use a real foreign key
- Simple key-value pairs you always query individually → use columns

```ts
// If you filter by a JSONB field often, add a generated column + index:
// In Supabase SQL editor:
ALTER TABLE pages ADD COLUMN slug_generated TEXT GENERATED ALWAYS AS (blocks->>'slug') STORED;
CREATE INDEX ON pages (slug_generated);
```

### C5. RLS (Row Level Security)

You can't read RLS policies from code — they live in Supabase dashboard. But check what's being accessed from client-side code (no Route Handler):

```bash
grep -rn "createBrowserClient\|createClient(" src/ app/ components/ --include="*.tsx" --include="*.ts" | grep -v "createServerClient\|node_modules" | head -10
```

Tables accessed directly from the browser (anon key, no server) → RLS is the ONLY protection. Flag every table name found for RLS review.

```
Tables accessed from client-side (verify RLS is ON in Supabase dashboard):
- procedures
- users
- pages
```

### C6. Error handling on Supabase queries

```bash
grep -rn "supabase.from\|\.select\|\.insert\|\.update\|\.delete" src/ app/ --include="*.ts" --include="*.tsx" | grep -v "node_modules\|// " | head -20
```

```ts
// Bad — ignores errors silently
const { data } = await supabase.from("procedures").select("id, title");
return data; // could be null if query failed

// Good — always destructure and check error
const { data, error } = await supabase.from("procedures").select("id, title");
if (error) throw new Error(`Failed to fetch procedures: ${error.message}`);
return data ?? [];
```

### C7. Supabase report format

```
## Column selection
✗ procedures table: select("*") on list page — specify columns [src/lib/pageStore.ts:12]
✗ users table: select("*") — table has 15 columns, you use 3

## N+1
✗ src/components/StepGroup.tsx:45 — query inside .map() → use .in() or embedding

## Pagination
✗ src/app/api/search/route.ts — no .range() on user search results

## JSONB
✓ blocks column used correctly — always read whole record, never filtered by field

## RLS — verify in dashboard
Tables written from client-side code (anon key):
- pages (updateBlocks) — verify RLS policy allows only authenticated editors
- procedures — verify RLS allows read for all, write for admins only
```

---

## MODE A — TypeORM (NestJS)

### Entity design rules

### Required on every entity
```ts
@Entity("table_name")           // always explicit — never rely on class name
@Index(["status", "createdAt"]) // index hot query patterns
export class Listing {
  @PrimaryGeneratedColumn("uuid")
  id!: string;                  // uuid preferred over integer — safer for public APIs

  @CreateDateColumn()
  createdAt!: Date;

  @UpdateDateColumn()
  updatedAt!: Date;
}
```

**Why UUIDs:** integers are sequential and guessable — users can enumerate `/listings/1`, `/listings/2`. UUIDs are random. Always use UUID for public-facing resources.

### Nullable columns — be explicit

```ts
// ✗ Ambiguous — TypeORM default is NOT NULL but it's not obvious
@Column()
description: string;

// ✓ Explicit
@Column({ nullable: false })
title!: string;

@Column({ nullable: true })
description: string | null;
```

**Why:** implicit nullability causes silent bugs. Adding a NOT NULL column to an existing table with data will fail in Postgres unless you provide a default.

### Soft delete

```ts
@DeleteDateColumn()
deletedAt: Date | null;  // null = active, date = soft-deleted
```

Use `@DeleteDateColumn()` for user-generated content (can restore). Hard delete only for truly throwaway data.

## Migrations — discipline rules

Every schema change = one migration file. Never modify an existing migration that has run.

```bash
npx typeorm migration:generate src/migrations/AddDescriptionToListings -d src/data-source.ts
npx typeorm migration:run -d src/data-source.ts
```

Naming: `{timestamp}-{WhatChanged}.ts`
- ✓ `1772324014000-AddCollectionFieldsToCategories.ts`
- ✗ `migration.ts`, `fix.ts`, `update2.ts`

**Before adding a NOT NULL column to a table with existing data — 3 steps:**
```sql
-- Step 1: add as nullable
ALTER TABLE listings ADD COLUMN new_field VARCHAR(200) NULL;
-- Step 2: backfill
UPDATE listings SET new_field = 'default_value' WHERE new_field IS NULL;
-- Step 3: make NOT NULL
ALTER TABLE listings ALTER COLUMN new_field SET NOT NULL;
```

## Indexes — TypeORM

```ts
// Always index foreign keys and hot WHERE columns
@Index(["status", "createdAt"])  // composite — if you always filter by both
@Index()                         // on individual column
@Column()
status: string;
```

Do NOT index: boolean columns with low cardinality, columns only written to, "just in case" indexes.

## N+1 — TypeORM

```ts
// ✗ N+1 — 1 query per listing
for (const listing of listings) {
  const user = await this.users.findById(listing.userId);
}

// ✓ JOIN
const listings = await this.repo.find({ relations: ['user', 'category'] });
```

## Transactions

```ts
// Any operation writing to 2+ tables must be transactional
return this.dataSource.transaction(async (manager) => {
  const listing = await manager.save(Listing, { ...input });
  await manager.save(Bid, { listingId: listing.id, amount: input.startingBid });
  return listing;
});
```

## Pagination — TypeORM

```ts
const listings = await this.repo.find({
  take: Math.min(limit, 100),
  skip: (page - 1) * limit,
  order: { createdAt: 'DESC' },
});
```

---

## MODE B — Prisma

```bash
cat prisma/schema.prisma 2>/dev/null | head -60
```

Key checks:
- Every model has `@@map("table_name")` for explicit table naming
- `id String @id @default(uuid())` — not auto-increment for public resources
- `createdAt DateTime @default(now())`
- `updatedAt DateTime @updatedAt`
- `@@index([status, createdAt])` on hot query fields
- No `findMany()` without `take` (pagination)
- No queries inside loops (N+1)

---

## Entity design rules

### Required on every entity
```ts
@Entity("table_name")           // always explicit — never rely on class name
@Index(["status", "createdAt"]) // index hot query patterns
export class Listing {
  @PrimaryGeneratedColumn("uuid")
  id!: string;                  // uuid preferred over integer — safer for public APIs

  @CreateDateColumn()
  createdAt!: Date;

  @UpdateDateColumn()
  updatedAt!: Date;
}
```

**Why UUIDs over integers:** integers are sequential and guessable — users can enumerate `GET /listings/1`, `GET /listings/2`. UUIDs are random. For public-facing resources always use UUID.

### Nullable columns — be explicit

```ts
// ✗ Ambiguous — TypeORM default is NOT NULL but it's not obvious
@Column()
description: string;

// ✓ Explicit
@Column({ nullable: false })
title!: string;

@Column({ nullable: true })
description: string | null;
```

**Why:** implicit nullability causes silent bugs. When you add a migration with a new NOT NULL column on an existing table with data, Postgres will reject it unless you provide a default. Being explicit forces you to think about this.

### Soft delete vs hard delete

Use `@DeleteDateColumn()` (soft delete) for user-generated content — you can restore it. Use hard delete only for truly throwaway data (sessions, temp records).

```ts
@DeleteDateColumn()
deletedAt: Date | null;  // null = active, date = soft-deleted
```

## Migrations — discipline rules

**Every schema change = one migration file.** Never modify an existing migration.

```bash
# Generate a migration from entity changes
npx typeorm migration:generate src/migrations/AddDescriptionToListings -d src/data-source.ts

# Run pending migrations
npx typeorm migration:run -d src/data-source.ts
```

**Naming convention:** `{timestamp}-{WhatChanged}.ts`
- ✓ `1772324014000-AddCollectionFieldsToCategories.ts`
- ✗ `migration.ts`, `fix.ts`, `update2.ts`

**Never:** edit a migration that has already run in production. Create a new one to undo or adjust.

**Before adding a NOT NULL column to a table with existing data:**
```ts
// Step 1 — add as nullable first
ALTER TABLE listings ADD COLUMN new_field VARCHAR(200) NULL;

// Step 2 — backfill existing rows
UPDATE listings SET new_field = 'default_value' WHERE new_field IS NULL;

// Step 3 — make it NOT NULL
ALTER TABLE listings ALTER COLUMN new_field SET NOT NULL;
```
Do this in 3 migrations or one migration with all 3 steps. Never do step 3 alone on a table with rows.

## Indexes — when and why

**Always index:**
- Foreign key columns (`userId`, `categoryId`, `listingId`) — JOINs use these
- Columns you filter by in WHERE clauses (status, createdAt, isActive)
- Composite index when you always filter by two columns together: `@Index(["status", "createdAt"])`

**Do NOT index:**
- Boolean columns with low cardinality (e.g., `isVerified` with 95% true) — Postgres ignores these
- Columns only written to, never queried
- Every column "just in case" — indexes cost write performance

**Check if indexes are being used:**
```sql
EXPLAIN ANALYZE SELECT * FROM listings WHERE status = 'ACTIVE' AND "createdAt" > NOW() - INTERVAL '30 days';
```
Look for `Index Scan` vs `Seq Scan`. If `Seq Scan` on a large table — you need an index.

## N+1 query problem (most common performance mistake)

```ts
// ✗ N+1 — runs 1 query for listings, then 1 per listing for user
const listings = await this.repo.find();
for (const listing of listings) {
  const user = await this.users.findById(listing.userId); // N extra queries!
}

// ✓ Single query with JOIN
const listings = await this.repo.find({
  relations: ['user', 'category'],
});

// ✓ Or explicit QueryBuilder
const listings = await this.repo
  .createQueryBuilder('listing')
  .leftJoinAndSelect('listing.user', 'user')
  .leftJoinAndSelect('listing.category', 'category')
  .where('listing.status = :status', { status: 'ACTIVE' })
  .getMany();
```

**Why it matters:** 100 listings = 101 queries with N+1. With a JOIN = 1 query. On a busy endpoint this kills performance.

## Pagination — always

Never return an unbounded list:

```ts
// ✗ Returns ALL listings — dangerous on large tables
const listings = await this.repo.find();

// ✓ Paginated
const listings = await this.repo.find({
  take: Math.min(limit, 100),  // cap at 100 — never trust client input
  skip: (page - 1) * limit,
  order: { createdAt: 'DESC' },
});
```

**Why:** 50,000 listings returned in one response = memory exhaustion + timeout.

## Transaction safety for multi-step operations

Any operation that writes to 2+ tables must be wrapped in a transaction:

```ts
async createListingWithBid(input: CreateListingInput) {
  return this.dataSource.transaction(async (manager) => {
    const listing = manager.create(Listing, { ...input });
    await manager.save(listing);

    const bid = manager.create(Bid, { listingId: listing.id, amount: input.startingBid });
    await manager.save(bid);

    return listing;
  });
}
```

**Why:** without a transaction, if step 2 fails, step 1 already committed. You have a listing without a bid, or an orphaned bid. Transactions roll back everything if any step fails.

## Query performance checklist

- [ ] All foreign keys indexed?
- [ ] Composite indexes on columns always queried together?
- [ ] No `find()` without `take`/`skip` pagination?
- [ ] No N+1 — all relations loaded via `relations[]` or `leftJoinAndSelect`?
- [ ] Multi-table writes wrapped in `dataSource.transaction()`?
- [ ] New NOT NULL columns added with a backfill migration?
- [ ] Every migration has a descriptive name with timestamp prefix?
- [ ] `EXPLAIN ANALYZE` run on any new complex query before shipping?
