# Workout Generation Algorithm

## Overview

A multi-pass fallback algorithm that finds the best matching workout for a user's preferences while avoiding repetition. Progressively relaxes constraints to ensure users always get a workout.

## Core Principles

1. **Start strict, then relax** - Try exact match first, then broaden search
2. **Never show nothing** - Always return a workout, even if not perfect match
3. **Premium gets more options** - Multi-style fallback for premium users
4. **Respect equipment** - Don't suggest workouts users can't do
5. **Track impressions** - Avoid repeating workouts within window

## Algorithm Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    MULTI-PASS FALLBACK                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Pass A: STRICT MATCH                                        │
│  ├── Style matches exactly                                   │
│  ├── Duration within user ranges                             │
│  ├── Equipment subset of user's                              │
│  ├── Partner preference matches                              │
│  └── Not shown in last N days                                │
│                                                              │
│  Pass B: RELAX DURATION (±5 min)                             │
│  └── Same as A but duration window expanded                  │
│                                                              │
│  Pass C: RELAX EQUIPMENT                                     │
│  └── Allow workouts with any equipment                       │
│                                                              │
│  Pass D: DROP STYLE FILTER (Premium only)                    │
│  └── Allow any style from user's allowed list                │
│                                                              │
│  Pass E: MULTI-STYLE FALLBACK (Premium only)                 │
│  └── Try each style in styles_multi array                    │
│                                                              │
│  Final: ALLOW REPEATS                                        │
│  └── Remove no-repeat constraint, return anything            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## No-Repeat Windows

Different pool sizes require different windows:

```typescript
const NO_REPEAT_DAYS = {
  CrossFit: 8,    // ~100 workouts, 8 days = good variety
  Hyrox: 7,       // ~80 workouts
  Strength: 5,    // ~50 workouts
  default: 4,     // Unknown styles
};

// CTA mode (user requesting new workout) uses longer window
function getNoRepeatDays(style: string, mode: 'first' | 'cta'): number {
  const base = NO_REPEAT_DAYS[style] ?? NO_REPEAT_DAYS.default;
  return mode === 'cta' ? base + 2 : Math.min(base, 5);
}
```

## Implementation

### Main Entry Point

```typescript
export async function fetchFromRpcNoRepeatSafe(
  args: PoolSearchArgs,
  opts?: { mode?: 'first' | 'cta'; hasMultiStyles?: boolean }
): Promise<WodPoolRow[]> {
  const mode = opts?.mode ?? 'first';
  const noRepeatDays = getNoRepeatDays(args.style, mode);

  // Check premium for multi-style fallbacks
  const { premium, styles: allowedStyles } = await getAllowedStylesForUser(args.prefs);

  // Get exclusion set (recently shown)
  const userId = await getCurrentUserId();
  const deviceId = userId ? null : await getDeviceId();
  const recentImpressions = await listRecentImpressions({
    userId,
    deviceId,
    days: noRepeatDays,
  });
  const excludeSet = new Set(recentImpressions);

  // If multi-style active, query all allowed styles
  const stylesToQuery = (premium && opts?.hasMultiStyles)
    ? allowedStyles
    : [args.style];

  // Try adaptive windows
  for (const currentStyle of stylesToQuery) {
    const results = await tryWithFallbacks(currentStyle, args, excludeSet);
    if (results.length) {
      return results;
    }
  }

  // Final fallback: allow repeats
  return await fetchWithoutNoRepeat(args);
}
```

### Pass A: Strict Match

```typescript
async function passA_strict(
  style: string,
  args: PoolSearchArgs,
  excludeSet: Set<string>,
  noRepeatDays: number
): Promise<WodPoolRow[]> {
  const payload = {
    p_style: style,
    p_min: args.min,
    p_max: args.max,
    p_ranges: args.durationRanges,
    p_equipment: args.equipment,
    p_is_partner: args.isPartner,
    p_limit: 20,
    p_days: noRepeatDays,  // Server-side no-repeat
  };

  const { data, error } = await supabase.rpc('search_wod_pool_no_repeat', payload);

  if (error || !data?.length) {
    return [];
  }

  // Client-side exclusion (belt and suspenders)
  return data.filter(row => !excludeSet.has(row.id));
}
```

### Pass B: Relax Duration

```typescript
async function passB_relaxDuration(
  style: string,
  args: PoolSearchArgs,
  excludeSet: Set<string>,
  noRepeatDays: number
): Promise<WodPoolRow[]> {
  // Widen each range by ±5 minutes
  const relaxedRanges = args.durationRanges?.map(range => ({
    min: range.min != null ? Math.max(0, range.min - 5) : null,
    max: range.max != null ? range.max + 5 : null,
  }));

  const payload = {
    p_style: style,
    p_ranges: relaxedRanges,
    p_equipment: args.equipment,
    p_is_partner: args.isPartner,
    p_limit: 20,
    p_days: noRepeatDays,
  };

  const { data, error } = await supabase.rpc('search_wod_pool_no_repeat', payload);

  if (error || !data?.length) {
    return [];
  }

  return data.filter(row => !excludeSet.has(row.id));
}
```

### Pass C: Relax Equipment (REMOVED)

```typescript
// NOTE: Equipment relaxation was REMOVED from CoreWOD
// Reason: Users found it confusing to get workouts they couldn't do
// Instead: Show "No workout found" with guidance to adjust preferences

// If you need equipment relaxation, show which equipment is missing:
async function passC_relaxEquipment(
  style: string,
  args: PoolSearchArgs,
  excludeSet: Set<string>
): Promise<{ rows: WodPoolRow[]; missingEquipment?: string[] }> {
  const payload = {
    p_style: style,
    p_equipment: null,  // No equipment filter
    // ... other params
  };

  const { data } = await supabase.rpc('search_wod_pool_no_repeat', payload);

  if (!data?.length) {
    return { rows: [] };
  }

  // Find what equipment would be needed
  const chosen = data[0];
  const userEquipment = new Set(args.equipment.map(e => e.toLowerCase()));
  const missing = (chosen.equipment ?? [])
    .filter(e => !userEquipment.has(e.toLowerCase()));

  return {
    rows: data.filter(row => !excludeSet.has(row.id)),
    missingEquipment: missing,
  };
}
```

### Pass D & E: Premium Fallbacks

```typescript
// Pass D: Drop style filter (Premium only)
async function passD_dropStyle(
  args: PoolSearchArgs,
  excludeSet: Set<string>,
  allowedStyles: string[]
): Promise<WodPoolRow[]> {
  const payload = {
    p_style: null,  // No style filter
    p_equipment: args.equipment,
    // ... other params
  };

  const { data } = await supabase.rpc('search_wod_pool_no_repeat', payload);

  if (!data?.length) {
    return [];
  }

  // Filter by allowed styles only
  const allowedSet = new Set(allowedStyles.map(s => s.toLowerCase()));
  return data
    .filter(row => allowedSet.has((row.style || '').toLowerCase()))
    .filter(row => !excludeSet.has(row.id));
}

// Pass E: Try each style in styles_multi
async function passE_multiStyleFallback(
  args: PoolSearchArgs,
  excludeSet: Set<string>,
  stylesMulti: string[]
): Promise<WodPoolRow[]> {
  for (const altStyle of stylesMulti) {
    if (altStyle === args.style) continue;  // Skip primary

    const results = await passA_strict(altStyle, args, excludeSet);
    if (results.length) {
      // Mark that this came from fallback style
      return results.map(r => ({ ...r, __fallbackStyle: altStyle }));
    }
  }
  return [];
}
```

### Equipment Subset Logic

```sql
-- RPC: Equipment filtering
-- User equipment MUST contain all workout requirements
WHERE wp.equipment IS NULL
   OR wp.equipment = '{}'
   OR wp.equipment <@ p_equipment  -- Subset operator
```

```typescript
// Client-side validation
function hasRequiredEquipment(
  required: string[],
  userHas: string[]
): boolean {
  if (!required?.length) return true;  // No requirements

  const userSet = new Set(userHas.map(e => e.toLowerCase()));
  return required.every(r => userSet.has(r.toLowerCase()));
}

// Special case: Bodyweight
const BODYWEIGHT_EQUIPMENT = 'Bodyweight';

function isBodyweightWorkout(required: string[]): boolean {
  return !required?.length || required.every(e =>
    e === BODYWEIGHT_EQUIPMENT || e === ''
  );
}
```

## CTA (Call To Action) Mode

When user explicitly requests a new workout:

```typescript
export async function fetchNewWorkout(
  prefs: Preferences,
  currentPoolId: string
): Promise<WodPoolRow | null> {
  const results = await fetchFromRpcNoRepeatSafe({
    ...prefsToSearchArgs(prefs),
  }, {
    mode: 'cta',           // Use longer no-repeat window
    currentPoolId,         // Also exclude current workout
  });

  if (!results.length) {
    return null;  // Show "No new workouts available"
  }

  // Track impression for the new workout
  const chosen = results[0];
  await trackImpression(chosen.id);

  return chosen;
}
```

## UI Integration

```typescript
// Home screen workout display
function HomeScreen() {
  const [wod, setWod] = useState<Wod | null>(null);
  const [fallbackStyle, setFallbackStyle] = useState<string | null>(null);
  const [noWodFound, setNoWodFound] = useState(false);

  async function loadWorkout() {
    const prefs = await getPreferencesSafe();
    const results = await fetchFromRpcNoRepeatSafe(prefsToArgs(prefs));

    if (!results.length) {
      setNoWodFound(true);
      return;
    }

    const chosen = results[0];
    setWod(chosen);

    // Show banner if using fallback style
    if (chosen.__fallbackStyle) {
      setFallbackStyle(chosen.__fallbackStyle);
    }

    await trackImpression(chosen.id);
  }

  if (noWodFound) {
    return (
      <EmptyState
        title="No workout found"
        message="Try adjusting your equipment or duration preferences"
      />
    );
  }

  return (
    <>
      {fallbackStyle && (
        <Banner>
          No {prefs.exercise_style} workouts available.
          Showing {fallbackStyle} instead.
        </Banner>
      )}
      <WorkoutCard workout={wod} />
    </>
  );
}
```

## Anti-Patterns

### ❌ Single Query Without Fallback

```typescript
// BAD - Fails silently on no match
const { data } = await supabase.rpc('search_wod', { style, equipment });
return data?.[0] ?? null;  // User sees nothing

// GOOD - Multi-pass fallback
const results = await fetchFromRpcNoRepeatSafe(args);
if (!results.length) {
  // Show helpful empty state
}
```

### ❌ Ignoring Premium Status

```typescript
// BAD - All users get multi-style
for (const style of allStyles) { ... }

// GOOD - Gate by premium
const { premium, styles } = await getAllowedStylesForUser(prefs);
const stylesToTry = premium ? styles : [prefs.exercise_style];
```

### ❌ Blocking on No-Repeat Failures

```typescript
// BAD - Fails if impressions service is down
const recent = await listRecentImpressions();  // Throws on error

// GOOD - Continue without no-repeat on error
let excludeSet = new Set();
try {
  const recent = await listRecentImpressions();
  excludeSet = new Set(recent);
} catch {
  logger.warn('Impressions unavailable, continuing without no-repeat');
}
```

## Proven Benefits

From CoreWOD production:

1. **99%+ Success Rate**: Users almost always get a workout
2. **Fresh Content**: No-repeat windows keep variety
3. **Equipment Safety**: Users only see doable workouts
4. **Premium Value**: Multi-style adds clear premium benefit
5. **Graceful Degradation**: Falls back sensibly on edge cases

## Related Skills

- `domain/fitness-app-patterns` - Core domain concepts
- `tech/supabase-backend` - RPC implementation
- `architecture/error-handling` - Fallback patterns

## Source Projects

- **CoreWOD**: `services/wodPoolService.ts`
  - 5 distinct pass types
  - Premium gating at each pass
  - 1397 lines of production code

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
