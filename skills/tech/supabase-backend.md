# Supabase Backend Patterns

## Overview

Production patterns for using Supabase as a backend, including when to use RPCs vs direct queries, RLS policy design, and database design principles.

## Core Principles

1. **Use RPCs for complex queries** - JOINs, aggregations, business logic
2. **Use direct queries for simple CRUD** - Single table, filtering
3. **RLS on all user tables** - Server-side security
4. **UUIDs for PKs** - Unless text IDs are semantically meaningful
5. **Timestamps everywhere** - created_at, updated_at on every table

## Database Design Patterns

### Table Structure

```sql
-- Standard table structure
CREATE TABLE user_preferences (
  -- Primary key
  user_id UUID PRIMARY KEY REFERENCES auth.users(id),

  -- Core data
  exercise_style TEXT NOT NULL DEFAULT 'CrossFit'
    CHECK (exercise_style IN ('CrossFit', 'Hyrox', 'Strength')),
  equipment TEXT[] DEFAULT '{}',
  preferred_durations INTEGER[] DEFAULT '{30,45,60}',
  training_level TEXT DEFAULT 'Intermediate'
    CHECK (training_level IN ('Beginner', 'Intermediate', 'Athlete')),

  -- Flags
  is_partner BOOLEAN DEFAULT false,
  enabled_multi_style BOOLEAN DEFAULT false,

  -- Arrays for multi-select
  styles_multi TEXT[] DEFAULT '{}',

  -- Timestamps (ALWAYS include these)
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Auto-update timestamp trigger
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER user_preferences_updated_at
  BEFORE UPDATE ON user_preferences
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();
```

### Indexes

```sql
-- Index patterns
-- Single column for equality checks
CREATE INDEX idx_programs_style ON programs(style);
CREATE INDEX idx_programs_is_active ON programs(is_active);

-- Composite for common query patterns
CREATE INDEX idx_enrollments_user_status
  ON user_program_enrollments(user_id, status);

-- GIN for array containment queries
CREATE INDEX idx_wod_pool_equipment ON wod_pool USING GIN(equipment);
CREATE INDEX idx_movements_tags ON movements USING GIN(tags);
CREATE INDEX idx_movements_aliases ON movements USING GIN(aliases);

-- Partial index for active records
CREATE INDEX idx_programs_active_featured
  ON programs(sort_order, is_featured)
  WHERE is_active = true;
```

## RPC Patterns

### When to Use RPC vs Direct Query

| Scenario | Use | Reason |
|----------|-----|--------|
| Single table select | Direct query | Simple, less overhead |
| JOINs across tables | RPC | Combine in single call |
| Business logic | RPC | Keep logic in DB |
| Aggregations | RPC | More efficient |
| Complex filters | RPC | Cleaner than query builder |

### RPC Example - Complex Query

```sql
-- get_completed_workouts_combined
-- Returns both daily WODs and program workouts, sorted together
CREATE OR REPLACE FUNCTION get_completed_workouts_combined(
  p_user_id UUID,
  p_limit INTEGER DEFAULT 20,
  p_cursor_ts TIMESTAMPTZ DEFAULT NULL,
  p_range_days INTEGER DEFAULT 0,  -- 0 = all time
  p_style TEXT DEFAULT NULL
)
RETURNS TABLE (
  id UUID,
  title TEXT,
  style TEXT,
  scheme TEXT,
  duration_minutes INTEGER,
  completed_at TIMESTAMPTZ,
  rpe INTEGER,
  enjoyment_rating INTEGER,
  notes TEXT,
  content JSONB,
  pool_id TEXT,
  source TEXT,  -- 'daily' or 'program'
  program_name TEXT,
  program_slug TEXT,
  week_number INTEGER,
  day_number INTEGER
)
LANGUAGE plpgsql AS $$
BEGIN
  RETURN QUERY
  -- Daily WODs
  SELECT
    uwl.id,
    uwl.title,
    uwl.style,
    uwl.scheme,
    uwl.duration_minutes,
    uwl.completed_at,
    uwl.rpe,
    uwl.enjoyment_rating,
    uwl.notes,
    uwl.content,
    uwl.pool_id,
    'daily'::TEXT as source,
    NULL::TEXT as program_name,
    NULL::TEXT as program_slug,
    NULL::INTEGER as week_number,
    NULL::INTEGER as day_number
  FROM user_wod_logs uwl
  WHERE uwl.user_id = p_user_id
    AND (p_cursor_ts IS NULL OR uwl.completed_at < p_cursor_ts)
    AND (p_range_days = 0 OR uwl.completed_at > now() - (p_range_days || ' days')::INTERVAL)
    AND (p_style IS NULL OR lower(uwl.style) = lower(p_style))

  UNION ALL

  -- Program workouts
  SELECT
    upwl.id,
    pw.title,
    p.style,
    pw.scheme,
    upwl.duration_minutes,
    upwl.completed_at,
    upwl.rpe,
    upwl.enjoyment_rating,
    upwl.notes,
    pw.content,
    NULL::TEXT as pool_id,
    'program'::TEXT as source,
    p.title as program_name,
    p.slug as program_slug,
    pw.week_number,
    pw.day_number
  FROM user_program_workout_logs upwl
  JOIN user_program_enrollments upe ON upwl.enrollment_id = upe.id
  JOIN program_workouts pw ON upwl.program_workout_id = pw.id
  JOIN programs p ON upe.program_id = p.id
  WHERE upe.user_id = p_user_id
    AND (p_cursor_ts IS NULL OR upwl.completed_at < p_cursor_ts)
    AND (p_range_days = 0 OR upwl.completed_at > now() - (p_range_days || ' days')::INTERVAL)
    AND (p_style IS NULL OR lower(p.style) = lower(p_style))

  ORDER BY completed_at DESC, id DESC
  LIMIT p_limit;
END;
$$;
```

### RPC Example - With Equipment Subset

```sql
-- search_wod_pool_no_repeat
-- Equipment subset: WOD requires ⊆ user has
CREATE OR REPLACE FUNCTION search_wod_pool_no_repeat(
  p_style TEXT DEFAULT NULL,
  p_min INTEGER DEFAULT NULL,
  p_max INTEGER DEFAULT NULL,
  p_ranges JSON DEFAULT NULL,  -- Array of {min, max} objects
  p_equipment TEXT[] DEFAULT NULL,
  p_is_partner BOOLEAN DEFAULT NULL,
  p_limit INTEGER DEFAULT 20,
  p_user_id TEXT DEFAULT NULL,
  p_device_id TEXT DEFAULT NULL,
  p_days INTEGER DEFAULT 14
)
RETURNS SETOF wod_pool
LANGUAGE plpgsql AS $$
BEGIN
  RETURN QUERY
  SELECT wp.*
  FROM wod_pool wp
  WHERE
    -- Style filter
    (p_style IS NULL OR wp.style = p_style)
    -- Partner filter
    AND (p_is_partner IS NULL OR wp.is_partner = p_is_partner)
    -- Duration: either min/max or ranges
    AND (
      (p_min IS NULL AND p_max IS NULL AND p_ranges IS NULL)
      OR (p_min IS NOT NULL AND wp.timecap_minutes >= p_min)
      OR (p_max IS NOT NULL AND wp.timecap_minutes <= p_max)
      OR (p_ranges IS NOT NULL AND EXISTS (
        SELECT 1 FROM json_array_elements(p_ranges) r
        WHERE (r->>'min' IS NULL OR wp.timecap_minutes >= (r->>'min')::INT)
          AND (r->>'max' IS NULL OR wp.timecap_minutes <= (r->>'max')::INT)
      ))
    )
    -- Equipment: WOD requires subset of user equipment
    AND (
      p_equipment IS NULL
      OR wp.equipment IS NULL
      OR wp.equipment = '{}'
      OR wp.equipment <@ p_equipment  -- Subset operator
    )
    -- No-repeat: exclude recently shown
    AND (
      p_days = 0
      OR NOT EXISTS (
        SELECT 1 FROM user_wod_impressions uwi
        WHERE uwi.pool_id = wp.id
          AND (
            (p_user_id IS NOT NULL AND uwi.user_id = p_user_id)
            OR (p_device_id IS NOT NULL AND uwi.device_id = p_device_id)
          )
          AND uwi.shown_on_date > CURRENT_DATE - p_days
      )
    )
  ORDER BY wp.timecap_minutes NULLS LAST, random()
  LIMIT p_limit;
END;
$$;
```

## RLS Patterns

### Standard User Row Policy

```sql
-- User can only access their own data
ALTER TABLE user_preferences ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can read own preferences"
  ON user_preferences FOR SELECT
  USING (auth.uid()::TEXT = user_id);

CREATE POLICY "Users can insert own preferences"
  ON user_preferences FOR INSERT
  WITH CHECK (auth.uid()::TEXT = user_id);

CREATE POLICY "Users can update own preferences"
  ON user_preferences FOR UPDATE
  USING (auth.uid()::TEXT = user_id);
```

### Public Read, Admin Write

```sql
-- Public content tables
ALTER TABLE programs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Anyone can read active programs"
  ON programs FOR SELECT
  USING (is_active = true);

-- Admin write via service role key (bypasses RLS)
```

### Enrollment via Foreign Key

```sql
-- Access through enrollment ownership
ALTER TABLE user_program_workout_logs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can insert own workout logs"
  ON user_program_workout_logs FOR INSERT
  WITH CHECK (
    EXISTS (
      SELECT 1 FROM user_program_enrollments
      WHERE id = enrollment_id
        AND user_id = auth.uid()
    )
  );

CREATE POLICY "Users can read own workout logs"
  ON user_program_workout_logs FOR SELECT
  USING (
    EXISTS (
      SELECT 1 FROM user_program_enrollments
      WHERE id = enrollment_id
        AND user_id = auth.uid()
    )
  );
```

## Client-Side Patterns

### Direct Query

```typescript
// services/programsService.ts
export async function fetchProgramById(
  programId: string
): Promise<Program | null> {
  const { data, error } = await supabase
    .from('programs')
    .select('*')
    .eq('id', programId)
    .eq('is_active', true)
    .single();

  if (error) {
    logger.warn(TAG, 'fetch_error', { error: error.message });
    return null;
  }

  return data as Program;
}
```

### RPC Call

```typescript
// services/journeyService.ts
export async function fetchCompletedWorkouts(
  userId: string,
  options: { limit?: number; cursor?: string; style?: string }
): Promise<CompletedWorkout[]> {
  const { data, error } = await supabase.rpc('get_completed_workouts_combined', {
    p_user_id: userId,
    p_limit: options.limit ?? 20,
    p_cursor_ts: options.cursor ?? null,
    p_style: options.style ?? null,
  });

  if (error) {
    logger.warn(TAG, 'rpc_error', { error: error.message });
    return [];
  }

  return data ?? [];
}
```

### Upsert Pattern

```typescript
// services/prefsService.ts
export async function savePreferences(p: Preferences): Promise<void> {
  const { data: { session } } = await supabase.auth.getSession();
  if (!session?.user?.id) return;

  const payload = appToDb(session.user.id, p);

  const { error } = await supabase
    .from('user_preferences')
    .upsert(payload, { onConflict: 'user_id' });

  if (error) {
    logger.warn(LogTag.PREFS, 'upsert error', error);
  }
}
```

## Anti-Patterns

### ❌ UUID vs TEXT Type Mismatch in RPCs

```sql
-- BAD - Causes "operator does not exist: text = uuid"
CREATE FUNCTION get_user_data(p_user_id TEXT)
RETURNS ... AS $$
  SELECT * FROM user_program_enrollments
  WHERE user_id = p_user_id;  -- user_id is UUID, p_user_id is TEXT
$$;

-- GOOD - Match types
CREATE FUNCTION get_user_data(p_user_id UUID)
RETURNS ... AS $$
  SELECT * FROM user_program_enrollments
  WHERE user_id = p_user_id;
$$;
```

### ❌ N+1 Queries

```typescript
// BAD - N+1 queries
const programs = await fetchPrograms();
for (const program of programs) {
  program.workouts = await fetchWorkouts(program.id); // N queries!
}

// GOOD - Single RPC with JOIN
const programs = await supabase.rpc('get_programs_with_workouts');
```

### ❌ Missing Indexes for Array Operations

```sql
-- BAD - Slow array containment without GIN index
SELECT * FROM wod_pool WHERE equipment <@ ARRAY['Barbell', 'Rower'];

-- GOOD - Add GIN index first
CREATE INDEX idx_wod_pool_equipment ON wod_pool USING GIN(equipment);
```

### ❌ Client-Side Premium Bypass

```typescript
// BAD - Trusting client-side premium check
if (isPremiumLocally) {
  // Show premium content
}

// GOOD - Server verifies via RLS or RPC
const { data } = await supabase.rpc('get_premium_content', {
  p_user_id: userId
});
// RPC internally checks user_subscriptions
```

## Proven Benefits

From CoreWOD production:

1. **Single Round Trip**: Complex queries via RPC instead of multiple calls
2. **Type Safety**: Generated types from Supabase schema
3. **Security**: RLS prevents unauthorized access server-side
4. **Flexibility**: Easy to add business logic in DB functions
5. **Performance**: GIN indexes enable fast array queries

## Decision Framework

| Data Access | Approach |
|-------------|----------|
| Simple CRUD on single table | Direct query |
| Multiple JOINs | RPC function |
| Business logic needed | RPC function |
| Real-time subscription | Direct query + subscription |
| Bulk operations | RPC function |

## Related Skills

- `architecture/service-layer-pattern` - How services use Supabase
- `process/database-migrations` - Safe migration practices

## Source Projects

- **CoreWOD**: 15+ tables, 10+ RPCs
  - Complex workout generation RPC
  - Combined workout logs query
  - Program schedule with user progress

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
