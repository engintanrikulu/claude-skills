# Database Migration Strategy

## Overview

Manual SQL migrations with copy-paste ready scripts, clear rollback plans, and no auto-generated migrations. This approach prioritizes control, visibility, and safety over convenience.

## Core Principles

1. **Manual SQL only** - No ORMs, no auto-generation
2. **Copy-paste ready** - Scripts work directly in Supabase SQL editor
3. **Reversible when possible** - Include rollback scripts
4. **Test before prod** - Run on dev/staging first
5. **Document everything** - Purpose, risks, verification steps

## Migration File Structure

```
docs/migrations/
├── README.md                    # Overview and process
├── 2026-01-15_add_favorites/
│   ├── 01_up.sql               # Forward migration
│   ├── 02_down.sql             # Rollback
│   ├── 03_verify.sql           # Verification queries
│   └── README.md               # Purpose and notes
├── 2026-01-20_add_catalogs/
│   ├── 01_up.sql
│   ├── 02_down.sql
│   └── README.md
└── applied.md                   # Log of applied migrations
```

## Migration Script Template

### Up Migration (01_up.sql)

```sql
-- Migration: Add user_program_favorites table
-- Date: 2026-01-15
-- Author: [Name]
-- Purpose: Allow users to favorite programs for quick access
-- Dependencies: programs table, auth.users
-- Estimated rows: ~10 per active user

-- ============================================================
-- PRE-FLIGHT CHECKS
-- ============================================================

-- Verify programs table exists
SELECT EXISTS (
  SELECT FROM information_schema.tables
  WHERE table_name = 'programs'
);

-- ============================================================
-- TABLE CREATION
-- ============================================================

CREATE TABLE IF NOT EXISTS user_program_favorites (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  program_id UUID NOT NULL REFERENCES programs(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT now(),

  -- Prevent duplicate favorites
  UNIQUE(user_id, program_id)
);

-- ============================================================
-- INDEXES
-- ============================================================

-- Fast lookup by user (for listing favorites)
CREATE INDEX IF NOT EXISTS idx_favorites_user
  ON user_program_favorites(user_id);

-- Fast lookup by program (for checking if favorited)
CREATE INDEX IF NOT EXISTS idx_favorites_program
  ON user_program_favorites(program_id);

-- ============================================================
-- ROW LEVEL SECURITY
-- ============================================================

ALTER TABLE user_program_favorites ENABLE ROW LEVEL SECURITY;

-- Users can only see their own favorites
CREATE POLICY "Users can read own favorites"
  ON user_program_favorites FOR SELECT
  USING (auth.uid() = user_id);

-- Users can add their own favorites
CREATE POLICY "Users can insert own favorites"
  ON user_program_favorites FOR INSERT
  WITH CHECK (auth.uid() = user_id);

-- Users can remove their own favorites
CREATE POLICY "Users can delete own favorites"
  ON user_program_favorites FOR DELETE
  USING (auth.uid() = user_id);

-- ============================================================
-- VERIFY
-- ============================================================

-- Check table exists
SELECT 'user_program_favorites exists' as check,
       EXISTS (
         SELECT FROM information_schema.tables
         WHERE table_name = 'user_program_favorites'
       ) as result;

-- Check RLS is enabled
SELECT 'RLS enabled' as check,
       relrowsecurity as result
FROM pg_class
WHERE relname = 'user_program_favorites';
```

### Down Migration (02_down.sql)

```sql
-- Rollback: Remove user_program_favorites table
-- WARNING: This will delete all user favorites data!
-- Date: 2026-01-15

-- ============================================================
-- PRE-FLIGHT: Check for dependent data
-- ============================================================

SELECT 'Favorites to be deleted' as warning,
       count(*) as count
FROM user_program_favorites;

-- ============================================================
-- ROLLBACK (uncomment to execute)
-- ============================================================

-- DROP POLICY IF EXISTS "Users can read own favorites" ON user_program_favorites;
-- DROP POLICY IF EXISTS "Users can insert own favorites" ON user_program_favorites;
-- DROP POLICY IF EXISTS "Users can delete own favorites" ON user_program_favorites;

-- DROP INDEX IF EXISTS idx_favorites_user;
-- DROP INDEX IF EXISTS idx_favorites_program;

-- DROP TABLE IF EXISTS user_program_favorites;

-- ============================================================
-- VERIFY ROLLBACK
-- ============================================================

-- SELECT 'Table removed' as check,
--        NOT EXISTS (
--          SELECT FROM information_schema.tables
--          WHERE table_name = 'user_program_favorites'
--        ) as result;
```

### Verification Queries (03_verify.sql)

```sql
-- Verification: user_program_favorites migration
-- Run after applying migration

-- 1. Table structure
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_name = 'user_program_favorites'
ORDER BY ordinal_position;

-- 2. Indexes
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'user_program_favorites';

-- 3. RLS Policies
SELECT policyname, permissive, roles, cmd, qual
FROM pg_policies
WHERE tablename = 'user_program_favorites';

-- 4. Foreign keys
SELECT
  tc.constraint_name,
  tc.table_name,
  kcu.column_name,
  ccu.table_name AS foreign_table_name,
  ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
  ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage AS ccu
  ON ccu.constraint_name = tc.constraint_name
WHERE tc.table_name = 'user_program_favorites'
  AND tc.constraint_type = 'FOREIGN KEY';

-- 5. Test insert (as authenticated user)
-- INSERT INTO user_program_favorites (user_id, program_id)
-- VALUES (auth.uid(), 'some-program-id')
-- RETURNING *;
```

## Migration Checklist

```markdown
## Pre-Migration
- [ ] Script tested on local/dev environment
- [ ] Rollback script prepared and tested
- [ ] Dependent services identified (which services touch this table?)
- [ ] Estimated impact time (< 1 min for most DDL)
- [ ] Backup strategy confirmed (Supabase auto-backups)

## Migration
- [ ] Announce maintenance window if needed
- [ ] Run on staging first
- [ ] Execute migration script
- [ ] Run verification queries
- [ ] Check application still works

## Post-Migration
- [ ] Update applied.md log
- [ ] Update CLAUDE_REFERENCE.md if schema changed
- [ ] Update types/supabase.ts if using generated types
- [ ] Deploy service code that uses new tables
- [ ] Monitor for errors in logs
```

## RPC Migration Pattern

```sql
-- Migration: Add get_user_favorites RPC
-- Date: 2026-01-16

-- ============================================================
-- DROP EXISTING (if updating)
-- ============================================================

DROP FUNCTION IF EXISTS get_user_favorites(UUID);

-- ============================================================
-- CREATE FUNCTION
-- ============================================================

CREATE OR REPLACE FUNCTION get_user_favorites(
  p_user_id UUID
)
RETURNS TABLE (
  id UUID,
  program_id UUID,
  created_at TIMESTAMPTZ,
  -- Program fields
  program_slug TEXT,
  program_title TEXT,
  program_thumbnail TEXT,
  program_style TEXT,
  program_duration_weeks INTEGER
)
LANGUAGE plpgsql
SECURITY DEFINER  -- Runs with function owner's permissions
AS $$
BEGIN
  RETURN QUERY
  SELECT
    f.id,
    f.program_id,
    f.created_at,
    p.slug as program_slug,
    p.title as program_title,
    p.thumbnail_url as program_thumbnail,
    p.style as program_style,
    p.duration_weeks as program_duration_weeks
  FROM user_program_favorites f
  JOIN programs p ON f.program_id = p.id
  WHERE f.user_id = p_user_id
    AND p.is_active = true
  ORDER BY f.created_at DESC;
END;
$$;

-- ============================================================
-- GRANT PERMISSIONS
-- ============================================================

GRANT EXECUTE ON FUNCTION get_user_favorites(UUID) TO authenticated;

-- ============================================================
-- VERIFY
-- ============================================================

-- Check function exists
SELECT 'Function exists' as check,
       EXISTS (
         SELECT FROM pg_proc
         WHERE proname = 'get_user_favorites'
       ) as result;
```

## Anti-Patterns

### ❌ Auto-Generated Migrations

```bash
# BAD - Unpredictable, hard to review
npx prisma migrate dev --name add_favorites
npx typeorm migration:generate

# GOOD - Manual, intentional, reviewed
# Write SQL by hand, review, test, apply
```

### ❌ Destructive Without Backup Plan

```sql
-- BAD - Irreversible data loss
DROP TABLE user_favorites;
ALTER TABLE users DROP COLUMN preferences;

-- GOOD - Rename instead of drop, backup first
ALTER TABLE user_favorites RENAME TO user_favorites_deprecated;
-- Keep for 30 days, then drop after confirming no issues
```

### ❌ Missing Indexes on Foreign Keys

```sql
-- BAD - Slow JOINs
CREATE TABLE favorites (
  user_id UUID REFERENCES auth.users(id),
  program_id UUID REFERENCES programs(id)
);

-- GOOD - Index foreign keys
CREATE TABLE favorites (
  user_id UUID REFERENCES auth.users(id),
  program_id UUID REFERENCES programs(id)
);
CREATE INDEX idx_favorites_user ON favorites(user_id);
CREATE INDEX idx_favorites_program ON favorites(program_id);
```

### ❌ Forgetting RLS

```sql
-- BAD - Table accessible to all
CREATE TABLE user_secrets (
  user_id UUID,
  secret TEXT
);

-- GOOD - RLS enabled immediately
CREATE TABLE user_secrets (...);
ALTER TABLE user_secrets ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users read own" ON user_secrets FOR SELECT
  USING (auth.uid() = user_id);
```

## Proven Benefits

From CoreWOD production:

1. **Full Control**: Know exactly what runs against prod
2. **Easy Review**: Team can review SQL before execution
3. **Clear Rollback**: Every migration has a reversal
4. **Documentation**: Migration history is human-readable
5. **No Surprises**: No ORM generating unexpected changes

## Related Skills

- `tech/supabase-backend` - Supabase patterns
- `architecture/service-layer-pattern` - Service updates for new tables
- `process/prompt-driven-dev` - Documentation updates

## Source Projects

- **CoreWOD**: 15+ manual migrations
  - User preferences schema evolution
  - Programs and catalogs addition
  - Movement library creation
  - Multiple RPC additions

## Version

Last updated: 2026-02-01
Based on: CoreWOD production migrations (2025-2026)
