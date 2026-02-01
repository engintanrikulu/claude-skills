# Error Handling Patterns

## Overview

Graceful degradation over hard failures. Services return null/empty values instead of throwing exceptions. UI components handle missing data with fallbacks. Users should never see raw error messages or blank screens.

## Core Principles

1. **Services never throw** - Return null, empty array, or default values
2. **UI handles null gracefully** - Show fallbacks, not error screens
3. **Log with structure** - Use tags and context for debugging
4. **Fail open for non-critical** - Feature flags default to enabled
5. **Network-aware fallbacks** - Use cached data when offline

## Patterns & Examples

### Service Error Handling

```typescript
// services/programsService.ts
export async function fetchProgramById(
  programId: string
): Promise<Program | null> {
  logger.debug(TAG, 'fetch_program_by_id', { programId });

  const { data, error } = await supabase
    .from('programs')
    .select('*')
    .eq('id', programId)
    .eq('is_active', true)
    .single();

  if (error) {
    // Log the error with context - but don't throw
    logger.warn(TAG, 'fetch_program_by_id_error', {
      error: error.message,
      programId
    });
    return null;  // Return null instead of throwing
  }

  return data as Program;
}
```

### Safe Wrapper Pattern

```typescript
// services/prefsService.ts
/**
 * Get preferences with guaranteed non-null result
 * - Returns defaults if no preferences found
 * - Merges with defaults to fill any null fields
 * - Catches errors and returns defaults
 */
export async function getPreferencesSafe(): Promise<Preferences> {
  try {
    const prefs = await getPreferences();

    if (!prefs) {
      logger.info(LogTag.PREFS, 'No preferences found, using defaults');
      return sanitizePreferences(null);
    }

    // Merge with defaults to fill any null fields
    return sanitizePreferences(prefs);
  } catch (e) {
    logger.error(LogTag.PREFS, 'Error fetching preferences, using defaults', e as Error);
    return sanitizePreferences(null);
  }
}

function sanitizePreferences(prefs: Partial<Preferences> | null): Preferences {
  const base = prefs ?? {};
  return {
    exercise_style: base.exercise_style ?? DEFAULT_PREFERENCES.exercise_style,
    equipment: Array.isArray(base.equipment) && base.equipment.length > 0
      ? base.equipment
      : [...DEFAULT_PREFERENCES.equipment],
    is_partner: Boolean(base.is_partner),
    preferred_durations: Array.isArray(base.preferred_durations)
      ? base.preferred_durations
      : [...DEFAULT_PREFERENCES.preferred_durations],
    // ... other fields with defaults
  };
}
```

### Timeout with AbortController

```typescript
// services/wodPoolService.ts
import { abortSignalWithTimeout } from '@/lib/netTimeout';

export async function fetchFromRpcNoRepeatSafe(
  args: PoolSearchArgs,
  opts?: { timeoutMs?: number }
) {
  const timeoutMs = Math.max(2000, Math.min(12000, opts?.timeoutMs ?? 6000));
  const { signal, clear, started } = abortSignalWithTimeout(timeoutMs, 'search_wod_pool');

  try {
    // Pass signal to fetch for abort capability
    const result = await supabase.rpc('search_wod_pool_no_repeat', params, { signal });

    if (result.error) {
      logger.warn(LogTag.DB_CALL, 'rpc_error', result.error.message);
      return [];
    }

    return result.data ?? [];
  } catch (e: any) {
    const dur = Date.now() - started;

    if (e?.name === 'AbortError') {
      // Timeout - expected for slow network
      logger.warn(LogTag.WOD_FETCH, 'request aborted (timeout)', { dur });
    } else {
      // Unexpected error
      logger.warn(LogTag.WOD_FETCH, 'request failed', {
        error: String(e?.message ?? e),
        dur
      });
    }

    return []; // Return empty, don't throw
  } finally {
    clear(); // Clean up timeout
  }
}
```

### Multi-Strategy Fallback

```typescript
// services/wodPoolService.ts
export async function fetchWodsResilient(args: PoolSearchArgs) {
  // Strategy 1: Safe RPC (6s timeout)
  try {
    const safeRows = await fetchFromRpcNoRepeatSafe(args, { timeoutMs: 6000 });
    if (safeRows.length) {
      logger.info(LogTag.WOD_FETCH, 'SAFE strategy succeeded', { count: safeRows.length });
      return safeRows;
    }
    logger.warn(LogTag.WOD_FETCH, 'SAFE strategy returned empty');
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'SAFE strategy failed', String(e?.message ?? e));
  }

  // Strategy 2: Normal RPC (8s timeout)
  try {
    const normalRows = await withTimeout(fetchFromRpcNoRepeat(args), 8000);
    if (normalRows.length) {
      logger.info(LogTag.WOD_FETCH, 'NORMAL strategy succeeded');
      return normalRows;
    }
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'NORMAL strategy failed');
  }

  // Strategy 3: Direct table query (fastest, no RPC)
  try {
    const tableRows = await searchWods(args);
    logger.info(LogTag.WOD_FETCH, 'TABLE fallback succeeded', { count: tableRows.length });
    return tableRows;
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'All strategies failed');
    return []; // Final fallback: empty array
  }
}
```

### Feature Flag Fail-Open

```typescript
// services/featureFlagService.ts
let flagsCache: Map<string, boolean> | null = null;
const CACHE_TTL = 5 * 60 * 1000; // 5 minutes
let cacheTime = 0;

// Fail-open defaults for critical features
const FAIL_OPEN_DEFAULTS: Record<string, boolean> = {
  'AI_COACH': true,
  'AI_COACH_WEEKLY': true,
  'AI_COACH_MONTHLY': true,
  'MULTI_STYLE': true,
  'PUSH_NOTIFICATIONS': false, // Non-critical, fail closed
};

export async function isFeatureEnabled(key: string): Promise<boolean> {
  // Check cache first
  if (flagsCache && Date.now() - cacheTime < CACHE_TTL) {
    return flagsCache.get(key) ?? FAIL_OPEN_DEFAULTS[key] ?? false;
  }

  try {
    const { data, error } = await supabase
      .from('feature_flags')
      .select('key, enabled')
      .eq('key', key)
      .single();

    if (error || !data) {
      // Network/DB error - use fail-open default
      logger.warn(LogTag.FLAGS, 'Feature flag fetch failed, using default', { key });
      return FAIL_OPEN_DEFAULTS[key] ?? false;
    }

    // Update cache
    if (!flagsCache) flagsCache = new Map();
    flagsCache.set(key, data.enabled);
    cacheTime = Date.now();

    return data.enabled;
  } catch {
    // Any error - fail open
    return FAIL_OPEN_DEFAULTS[key] ?? false;
  }
}
```

### UI Component Error Handling

```typescript
// app/(tabs)/index.tsx
function HomeScreen() {
  const [wod, setWod] = useState<Wod | null>(null);
  const [prefs, setPrefs] = useState<Preferences | null>(null);
  const [loading, setLoading] = useState(true);
  const [noWodFound, setNoWodFound] = useState(false);

  useEffect(() => {
    async function load() {
      // Use safe version that never fails
      const preferences = await getPreferencesSafe();
      setPrefs(preferences);

      const workout = await fetchTodayWod(preferences);

      if (!workout) {
        // No workout found - show friendly message, not error
        setNoWodFound(true);
      } else {
        setWod(workout);
      }

      setLoading(false);
    }
    load();
  }, []);

  if (loading) {
    return <LoadingView />;
  }

  if (noWodFound) {
    // Friendly empty state, not error screen
    return (
      <EmptyState
        icon="dumbbell"
        title="No workout found"
        message="Try adjusting your equipment or duration preferences"
        action={{ label: 'Update Preferences', onPress: goToPrefs }}
      />
    );
  }

  return <WorkoutView wod={wod!} />;
}
```

### Structured Logging

```typescript
// lib/logger.ts
export enum LogTag {
  AUTH = 'AUTH',
  PREFS = 'PREFS',
  WOD_FETCH = 'WOD_FETCH',
  WOD_RPC = 'WOD_RPC',
  DB_CALL = 'DB_CALL',
  WORKOUT = 'WORKOUT',
  FLAGS = 'FLAGS',
}

export const logger = {
  debug: (tag: LogTag, message: string, context?: Record<string, unknown>) => {
    if (__DEV__) console.log(`[${tag}] ${message}`, context ?? '');
  },

  info: (tag: LogTag, message: string, context?: Record<string, unknown>) => {
    console.log(`[${tag}] ${message}`, context ?? '');
  },

  warn: (tag: LogTag, message: string, context?: unknown) => {
    console.warn(`[${tag}] ${message}`, context ?? '');
  },

  error: (tag: LogTag, message: string, error: Error) => {
    console.error(`[${tag}] ${message}`, error.message, error.stack);
  },
};
```

## Anti-Patterns

### ❌ Throwing Errors to UI

```typescript
// BAD
async function fetchUser(): Promise<User> {
  const { data, error } = await supabase.from('users').select().single();
  if (error) throw new Error(error.message); // Crashes UI
  return data;
}

// GOOD
async function fetchUser(): Promise<User | null> {
  const { data, error } = await supabase.from('users').select().single();
  if (error) {
    logger.warn(LogTag.USER, 'fetch failed', error);
    return null;
  }
  return data;
}
```

### ❌ Swallowing Errors Silently

```typescript
// BAD - No logging, hard to debug
async function saveData(data: Data) {
  try {
    await supabase.from('data').insert(data);
  } catch {
    // Silent failure - data lost, no way to know
  }
}

// GOOD - Log but don't crash
async function saveData(data: Data): Promise<boolean> {
  try {
    const { error } = await supabase.from('data').insert(data);
    if (error) {
      logger.warn(LogTag.DATA, 'save failed', { error: error.message });
      return false;
    }
    return true;
  } catch (e) {
    logger.error(LogTag.DATA, 'save crashed', e as Error);
    return false;
  }
}
```

### ❌ Fail-Closed for Non-Critical Features

```typescript
// BAD - Kill entire feature on flag fetch error
async function shouldShowBadge(): Promise<boolean> {
  const { data, error } = await fetchFlag('SHOW_BADGE');
  if (error) return false; // Badge never shown if flag fetch fails
}

// GOOD - Fail open for non-critical
async function shouldShowBadge(): Promise<boolean> {
  const { data, error } = await fetchFlag('SHOW_BADGE');
  if (error) return true; // Show badge by default
}
```

## Proven Benefits

From CoreWOD production:

1. **Zero Crash Rate**: No unhandled exceptions reaching users
2. **Graceful Degradation**: App works with poor network
3. **Easy Debugging**: Structured logs identify issues quickly
4. **User Trust**: No error screens, always shows something useful
5. **Feature Resilience**: Flag service outage doesn't kill features

## Decision Framework

| Scenario | Strategy |
|----------|----------|
| Network timeout | Return cached/empty, log warning |
| Missing data | Return null, UI shows empty state |
| Critical feature fails | Log error, show retry option |
| Non-critical feature fails | Fail open, hide feature |
| Validation error | Return with error field, don't throw |

## Related Skills

- `architecture/service-layer-pattern` - Where error handling lives
- `architecture/clean-cache-strategy` - Fallback to cache on error

## Source Projects

- **CoreWOD**: Comprehensive error handling
  - `wodPoolService.ts` - Multi-strategy fallback
  - `prefsService.ts` - Safe wrapper pattern
  - `featureFlagService.ts` - Fail-open defaults

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
