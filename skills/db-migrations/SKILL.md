---
name: db-migrations
description: Database migration strategies with zero-downtime patterns, rollback procedures, and data integrity validation. Use when creating schema changes, running migrations, optimizing queries, or managing database operations. Covers Supabase/PostgreSQL, Prisma, Alembic, and raw SQL. Don't use for application code — use fullstack-orchestration or python-dev instead.
---

# Database Migrations

Safe, zero-downtime database migrations with validation and rollback.

## Tools Used

- `exec` — run migrations, SQL queries, database CLI tools
- `Read` / `Write` / `Edit` — create migration files
- `web_fetch` — check documentation

## Quick Migration (Supabase)


```bash
# Create a new migration
supabase migration new feature_name

# Edit the generated file in supabase/migrations/
# Then push to remote
supabase db push

# Or reset local (destructive!)
supabase db reset
```

## Migration Checklist

Before running ANY migration in production:

- [ ] Migration tested locally first
- [ ] Rollback script written and tested
- [ ] Backup taken (or point-in-time recovery enabled)
- [ ] Migration is backward-compatible with current code
- [ ] Large table operations use batching
- [ ] Indexes created CONCURRENTLY (PostgreSQL)
- [ ] RLS policies updated if new tables added (Supabase)

## Zero-Downtime Patterns

### Pattern 1: Expand-Contract (Preferred)

Add new things first, migrate data, then remove old things. Never do both at once.

```sql
-- STEP 1: EXPAND (deploy this first, backward compatible)
ALTER TABLE users ADD COLUMN display_name VARCHAR(100);

-- STEP 2: MIGRATE DATA (run separately, can be batched)
UPDATE users SET display_name = name WHERE display_name IS NULL;

-- STEP 3: CONTRACT (deploy after code updated to use new column)
-- ALTER TABLE users DROP COLUMN old_name;  -- Only after all code uses display_name
```

### Pattern 2: Add Column Safely

```sql
-- ✅ Safe: nullable column with default (fast on PostgreSQL 11+)
ALTER TABLE products ADD COLUMN status VARCHAR(20) DEFAULT 'active';

-- ✅ Safe: create index without locking
CREATE INDEX CONCURRENTLY idx_products_status ON products(status);

-- ❌ Dangerous: NOT NULL without default on existing table with data
-- ALTER TABLE products ADD COLUMN status VARCHAR(20) NOT NULL;  -- LOCKS TABLE!
```

### Pattern 3: Rename Column (Two-Phase)

```sql
-- Phase 1: Add new column, copy data (backward compatible)
ALTER TABLE orders ADD COLUMN total_amount DECIMAL(12,2);
UPDATE orders SET total_amount = amount;

-- Deploy code that writes to BOTH columns
-- Deploy code that reads from new column

-- Phase 2: Drop old column (after code fully migrated)
ALTER TABLE orders DROP COLUMN amount;
```

### Pattern 4: Batch Data Migration

For large tables, never UPDATE all rows at once:

```sql
-- Batch update to avoid long locks
DO $$
DECLARE
  batch_size INT := 5000;
  rows_updated INT;
BEGIN
  LOOP
    UPDATE users
    SET status = 'active'
    WHERE id IN (
      SELECT id FROM users
      WHERE status IS NULL
      LIMIT batch_size
      FOR UPDATE SKIP LOCKED
    );
    GET DIAGNOSTICS rows_updated = ROW_COUNT;
    EXIT WHEN rows_updated = 0;
    PERFORM pg_sleep(0.1);  -- Brief pause to reduce load
    COMMIT;
  END LOOP;
END $$;
```

## Supabase Migration Templates

### New Table with RLS
```sql
-- Create table
CREATE TABLE IF NOT EXISTS feature_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  data JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_feature_items_user ON feature_items(user_id);
CREATE INDEX idx_feature_items_created ON feature_items(created_at DESC);

-- RLS (ALWAYS enable for Supabase)
ALTER TABLE feature_items ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users read own items" ON feature_items
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users insert own items" ON feature_items
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users update own items" ON feature_items
  FOR UPDATE USING (auth.uid() = user_id);

CREATE POLICY "Users delete own items" ON feature_items
  FOR DELETE USING (auth.uid() = user_id);

-- Updated_at trigger
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON feature_items
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### Add Foreign Key Safely
```sql
-- Add column first (nullable)
ALTER TABLE orders ADD COLUMN customer_id UUID;

-- Create index before adding constraint
CREATE INDEX CONCURRENTLY idx_orders_customer ON orders(customer_id);

-- Add FK constraint (validates existing rows)
ALTER TABLE orders ADD CONSTRAINT fk_orders_customer
  FOREIGN KEY (customer_id) REFERENCES customers(id);
```

## Rollback Templates

Always write a rollback for every migration:

```sql
-- rollback_YYYYMMDD_feature.sql

-- Reverse of: ADD COLUMN
ALTER TABLE users DROP COLUMN IF EXISTS display_name;

-- Reverse of: CREATE TABLE
DROP TABLE IF EXISTS feature_items;

-- Reverse of: ADD INDEX
DROP INDEX IF EXISTS idx_feature_items_user;

-- Reverse of: ADD CONSTRAINT  
ALTER TABLE orders DROP CONSTRAINT IF EXISTS fk_orders_customer;
```

## Query Optimization

### Check Slow Queries (PostgreSQL)
```sql
-- Find slow queries
SELECT query, mean_exec_time, calls, total_exec_time
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Check missing indexes
SELECT relname, seq_scan, seq_tup_read, idx_scan
FROM pg_stat_user_tables
WHERE seq_scan > 1000 AND idx_scan < 100
ORDER BY seq_tup_read DESC;
```

### Analyze Query Performance
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT * FROM orders WHERE customer_id = 'uuid-here' ORDER BY created_at DESC LIMIT 10;
```

### Common Index Strategies
```sql
-- Composite index for common query patterns
CREATE INDEX idx_orders_customer_date ON orders(customer_id, created_at DESC);

-- Partial index for filtered queries
CREATE INDEX idx_orders_active ON orders(created_at DESC) WHERE status = 'active';

-- GIN index for JSONB queries
CREATE INDEX idx_items_data ON items USING GIN(data);
```

## Alembic (Python Projects)

```bash
# Init alembic
alembic init alembic

# Create migration
alembic revision --autogenerate -m "add user preferences"

# Run migrations
alembic upgrade head

# Rollback one step
alembic downgrade -1

# Show current version
alembic current
```

```python
# alembic/versions/001_add_preferences.py
def upgrade():
    op.create_table(
        "user_preferences",
        sa.Column("id", sa.Integer, primary_key=True),
        sa.Column("user_id", sa.Integer, sa.ForeignKey("users.id")),
        sa.Column("theme", sa.String(20), server_default="light"),
    )
    op.create_index("idx_prefs_user", "user_preferences", ["user_id"])

def downgrade():
    op.drop_table("user_preferences")
```

## Pre-Migration Validation Script

```bash
#!/bin/bash
# validate_migration.sh — run before applying migration

echo "=== Pre-Migration Checks ==="

# 1. Check table sizes that will be modified
psql "$DATABASE_URL" -c "
  SELECT relname, pg_size_pretty(pg_total_relation_size(relid))
  FROM pg_stat_user_tables
  ORDER BY pg_total_relation_size(relid) DESC
  LIMIT 10;
"

# 2. Check active connections
psql "$DATABASE_URL" -c "
  SELECT count(*) as active_connections FROM pg_stat_activity WHERE state = 'active';
"

# 3. Check for long-running queries
psql "$DATABASE_URL" -c "
  SELECT pid, now() - pg_stat_activity.query_start AS duration, query
  FROM pg_stat_activity
  WHERE state != 'idle' AND now() - pg_stat_activity.query_start > interval '5 minutes';
"

echo "=== Ready to migrate? ==="
```
