# CoreWOD Skills Usage Example

## Overview

This document demonstrates how the skills in this repository are applied in the CoreWOD project - a React Native functional fitness app with 230+ workouts, 106 movements, and a programs system.

## Project Context

**Tech Stack:**
- React Native + Expo SDK 52
- TypeScript (strict mode)
- Supabase (Auth, Database, RPC)
- Zustand (state management)
- OpenAI GPT (AI Coach)

**App Structure:**
```
Home | Discover | Progress | AI Coach | You
 🏠      🧭         📊        🤖       👤
```

## Skills Applied

### architecture/service-layer-pattern

CoreWOD has 15+ services, all following the pattern:

```typescript
// services/programsService.ts
export async function fetchActiveEnrollment(
  userId: string
): Promise<ActiveEnrollmentWithWorkout | null> {
  logger.debug(TAG, 'fetch_active_enrollment', { userId: userId.substring(0, 8) + '...' });

  const { data, error } = await supabase
    .from('user_program_enrollments')
    .select(`id, program_id, current_day_index, programs (*)`)
    .eq('user_id', userId)
    .eq('status', 'active')
    .order('started_at', { ascending: false })
    .limit(1)
    .maybeSingle();

  if (error) {
    logger.warn(TAG, 'fetch_active_enrollment_error', { error: error.message });
    return null;  // Never throws
  }

  // ... transform and return
}
```

**Key aspects:**
- UI never calls Supabase directly
- Services return null on errors
- Structured logging with tags
- Data transformation in service layer

### architecture/clean-cache-strategy

Multiple cache layers in CoreWOD:

```typescript
// services/homeDataCache.ts - AsyncStorage with TTL
const CACHE_KEY = 'home_progress_v1';
const CACHE_TTL_MS = 5 * 60 * 1000;

// services/stylesService.ts - Memory cache
let stylesCache: { data: WorkoutStyle[]; ts: number } | null = null;

// services/wodPoolService.ts - Session-level exclusion
export const sessionSeen = new Set<string>();
```

**Event-based invalidation:**
```typescript
subscribe('LOG_CREATED', async () => {
  await clearHomeProgressCache();
});
```

### architecture/error-handling

Safe wrapper pattern used throughout:

```typescript
// services/prefsService.ts
export async function getPreferencesSafe(): Promise<Preferences> {
  try {
    const prefs = await getPreferences();
    return prefs ? sanitizePreferences(prefs) : sanitizePreferences(null);
  } catch (e) {
    logger.error(LogTag.PREFS, 'Error fetching preferences', e as Error);
    return sanitizePreferences(null);  // Always returns valid defaults
  }
}
```

### tech/react-native-expo

Floating tab bar implementation:

```typescript
// app/(tabs)/_layout.tsx
<Tabs
  screenOptions={{
    tabBarStyle: {
      position: 'absolute',
      bottom: Platform.OS === 'ios' ? 25 : 15,
      height: 76,
      borderRadius: 38,
    },
  }}
>
```

With BottomFade for content clipping:

```typescript
// components/ui/BottomFade.tsx
<LinearGradient
  colors={['transparent', 'rgba(0,0,0,0.8)', '#000']}
  style={StyleSheet.absoluteFill}
/>
```

### tech/supabase-backend

Complex RPC for workout generation:

```sql
-- search_wod_pool_no_repeat
CREATE FUNCTION search_wod_pool_no_repeat(
  p_style TEXT, p_ranges JSON, p_equipment TEXT[],
  p_user_id TEXT, p_days INTEGER
) RETURNS SETOF wod_pool AS $$
  SELECT * FROM wod_pool
  WHERE (p_style IS NULL OR style = p_style)
    AND equipment <@ p_equipment
    AND NOT EXISTS (
      SELECT 1 FROM user_wod_impressions
      WHERE pool_id = wod_pool.id
        AND user_id = p_user_id
        AND shown_on_date > CURRENT_DATE - p_days
    )
  ORDER BY random() LIMIT 20;
$$;
```

### domain/workout-generation

Multi-pass fallback algorithm:

```typescript
// services/wodPoolService.ts - 1397 lines
export async function fetchFromRpcNoRepeatSafe(args, opts) {
  // Pass A: Strict match
  let rows = await passA_strict(args);
  if (rows.length) return rows;

  // Pass B: Relax duration ±5 min
  rows = await passB_relaxDuration(args);
  if (rows.length) return rows;

  // Pass D: Drop style (premium only)
  if (premium && hasMultiStyles) {
    rows = await passD_dropStyle(args);
    if (rows.length) return rows;
  }

  // Final: Allow repeats
  return await fetchWithoutNoRepeat(args);
}
```

### domain/fitness-app-patterns

Data model implementation:

```typescript
// types/programs.ts
export type Enrollment = {
  id: string;
  user_id: string;
  program_id: string;
  status: 'active' | 'paused' | 'completed' | 'abandoned';
  current_day_index: number;
  completed_workout_count: number;
  started_at: string;
  last_workout_at: string | null;
};
```

Workout logging with snapshot:

```typescript
// services/logsService.ts
await supabase.from('user_wod_logs').insert({
  user_id: userId,
  pool_id: workout.id,
  title: workout.title,        // Snapshot
  content: workout.content,    // Snapshot
  duration_minutes: actual,
  rpe: rating,
  completed_at: new Date().toISOString(),
});
```

### process/prompt-driven-dev

Documentation structure:

```
docs/
├── CLAUDE_REFERENCE.md       # 450+ lines, quick reference
├── architecture/
│   ├── overview.md           # Architecture layers
│   └── data-model.md         # 950+ lines, full schema
├── features/
│   ├── home/                 # Home tab docs
│   ├── discover/             # Programs, catalogs
│   ├── progress/             # History, stats
│   └── ai-coach/             # AI integration
└── specs/
    ├── navigation.md
    ├── workout-generation.md
    └── preferences.md
```

### process/database-migrations

Migration approach:

```sql
-- docs/migrations/2026-01-15_add_programs/01_up.sql
CREATE TABLE programs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug TEXT UNIQUE NOT NULL,
  title TEXT NOT NULL,
  -- ... fields
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

ALTER TABLE programs ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Anyone can read active programs"
  ON programs FOR SELECT USING (is_active = true);
```

## Agent Usage Examples

### Using mobile-app-developer

```
Load: mobile-app-developer agent

Task: Add program completion celebration screen

Context:
- When user completes final workout of a program
- Currently just shows "Program Completed" text
- Want confetti animation + stats summary

Follow existing patterns in:
- components/workout/CompletionModal.tsx
- services/programsService.ts:completeProgramWorkout
```

### Using backend-architect

```
Load: backend-architect agent

Task: Add program ratings feature

Requirements:
- Users can rate programs 1-5 stars after completion
- Calculate average rating per program
- Show ratings on program cards

Consider:
- RLS policies
- Index strategy
- RPC for fetching with ratings
```

### Using product-strategist

```
Load: product-strategist agent

Task: Plan "Workout Streak" feature

Current state:
- We track workout history
- No streak visualization
- Feature flag exists but disabled

Questions:
1. What counts as maintaining a streak?
2. How to handle rest days?
3. What motivates users more: long streaks or consistency?
```

## Lessons Learned

### What Worked Well

1. **Service layer pattern** - Made testing and debugging much easier
2. **Multi-pass fallback** - Users always get a workout
3. **Event-based cache invalidation** - Real-time UI updates without complexity
4. **CLAUDE_REFERENCE.md** - Single source of truth for AI sessions
5. **Manual migrations** - Full control, clear rollback path

### What We'd Do Differently

1. **Start with types** - Define TypeScript interfaces before implementation
2. **RPC earlier** - Some complex queries started as direct queries
3. **Feature flags from day 1** - Kill switches save you in production
4. **More granular services** - Some services grew too large (wodPoolService)

## Metrics

- **Services**: 15+
- **Database tables**: 15+
- **RPCs**: 10+
- **Documentation**: 2000+ lines
- **Code coverage of patterns**: ~95% (most code follows documented patterns)

## Version

Last updated: 2026-02-01
Based on: CoreWOD production (Jan 2026)
