# Clean Cache Strategy

## Overview

A three-tier caching strategy that balances performance, freshness, and reliability. Each layer serves a specific purpose: Memory for speed, AsyncStorage for persistence, Supabase for truth.

## Core Principles

1. **Supabase is always the source of truth** - Local caches are convenience, not authority
2. **Memory cache for hot data** - Short TTL (1-5 minutes), session-scoped
3. **AsyncStorage for warm data** - Longer TTL, survives app restart
4. **Fail gracefully** - If cache fails, fall through to next layer
5. **Invalidate on mutations** - Clear caches when data changes

## Cache Layer Hierarchy

```
┌──────────────────────────────────────────────────┐
│              Memory Cache (fastest)               │
│  - JavaScript Map/Set/Object                      │
│  - TTL: 1-5 minutes                              │
│  - Session-scoped (cleared on app restart)       │
│  - Use for: styles, equipment lists, flags       │
├──────────────────────────────────────────────────┤
│           AsyncStorage (persistent)               │
│  - Key-value with JSON serialization             │
│  - TTL: 5-30 minutes (configurable)              │
│  - Survives app restart                          │
│  - Use for: user prefs, last session data        │
├──────────────────────────────────────────────────┤
│        Supabase (source of truth)                │
│  - PostgreSQL database                           │
│  - RPC function caching                          │
│  - Always fresh, always authoritative            │
│  - Use for: all writes, authoritative reads      │
└──────────────────────────────────────────────────┘
```

## Patterns & Examples

### Memory Cache with TTL

```typescript
// services/stylesService.ts
let stylesCache: { data: WorkoutStyle[]; ts: number } | null = null;
const CACHE_TTL_MS = 5 * 60 * 1000; // 5 minutes

export async function getWorkoutStyles(): Promise<WorkoutStyle[]> {
  // Check memory cache first
  if (stylesCache && Date.now() - stylesCache.ts < CACHE_TTL_MS) {
    return stylesCache.data;
  }

  // Fetch from Supabase
  const { data, error } = await supabase
    .from('workout_styles')
    .select('*')
    .eq('active', true)
    .order('sort_order');

  if (error || !data) {
    // Return stale cache if available, empty array if not
    return stylesCache?.data ?? [];
  }

  // Update cache
  stylesCache = { data, ts: Date.now() };
  return data;
}

// Clear cache when needed (e.g., on logout)
export function clearStylesCache() {
  stylesCache = null;
}
```

### AsyncStorage with TTL

```typescript
// services/homeDataCache.ts
import AsyncStorage from '@react-native-async-storage/async-storage';

const CACHE_KEY = 'home_progress_v1';
const CACHE_TTL_MS = 5 * 60 * 1000; // 5 minutes

interface CachedData<T> {
  data: T;
  ts: number;
  userId: string; // Track which user's data this is
}

export async function getHomeProgressCached(
  userId: string
): Promise<HomeProgress | null> {
  try {
    const raw = await AsyncStorage.getItem(CACHE_KEY);
    if (!raw) return null;

    const cached: CachedData<HomeProgress> = JSON.parse(raw);

    // Check user match (don't return other user's data)
    if (cached.userId !== userId) {
      await AsyncStorage.removeItem(CACHE_KEY);
      return null;
    }

    // Check TTL
    if (Date.now() - cached.ts > CACHE_TTL_MS) {
      return null; // Stale
    }

    return cached.data;
  } catch {
    return null;
  }
}

export async function setHomeProgressCache(
  userId: string,
  data: HomeProgress
): Promise<void> {
  try {
    const cached: CachedData<HomeProgress> = {
      data,
      ts: Date.now(),
      userId,
    };
    await AsyncStorage.setItem(CACHE_KEY, JSON.stringify(cached));
  } catch {
    // Ignore cache write failures
  }
}

export async function clearHomeProgressCache(): Promise<void> {
  try {
    await AsyncStorage.removeItem(CACHE_KEY);
  } catch {
    // Ignore
  }
}
```

### Combined Multi-Layer Cache

```typescript
// services/prefsService.ts
const LOCAL_KEY = 'prefs_local_v1';
let memoryCache: Preferences | null = null;

export async function getPreferences(): Promise<Preferences | null> {
  // Layer 1: Memory cache (instant)
  if (memoryCache) {
    return memoryCache;
  }

  const { data: { session } } = await supabase.auth.getSession();

  if (!session?.user?.id) {
    // Layer 2: AsyncStorage for unauthenticated users
    const raw = await AsyncStorage.getItem(LOCAL_KEY);
    const prefs = raw ? (JSON.parse(raw) as Preferences) : null;
    memoryCache = prefs;
    return prefs;
  }

  // Layer 3: Supabase for authenticated users
  const { data, error } = await supabase
    .from('user_preferences')
    .select('*')
    .eq('user_id', session.user.id)
    .maybeSingle();

  if (error) {
    logger.warn(LogTag.PREFS, 'select error', error);
    // Fall back to AsyncStorage on Supabase error
    const raw = await AsyncStorage.getItem(LOCAL_KEY);
    return raw ? (JSON.parse(raw) as Preferences) : null;
  }

  const prefs = data ? dbToApp(data) : null;

  // Update all cache layers
  memoryCache = prefs;
  if (prefs) {
    await AsyncStorage.setItem(LOCAL_KEY, JSON.stringify(prefs));
  }

  return prefs;
}

export async function savePreferences(p: Partial<Preferences>): Promise<void> {
  // ... save to Supabase ...

  // Invalidate ALL cache layers on mutation
  memoryCache = null;
  await AsyncStorage.removeItem(LOCAL_KEY);

  // Emit event for other components
  emit({ type: 'PREFS_CHANGED' });
}
```

### Event-Based Cache Invalidation

```typescript
// services/homeDataCache.ts
import { subscribe } from '@/lib/events';

// Auto-invalidate cache when workout is logged
subscribe('LOG_CREATED', async () => {
  await clearHomeProgressCache();
});

// Auto-invalidate when preferences change
subscribe('PREFS_CHANGED', async () => {
  await clearHomeProgressCache();
});

// Also check user change on app foreground
let lastUserId: string | null = null;

export async function validateCacheUser(currentUserId: string | null) {
  if (lastUserId !== currentUserId) {
    // User changed - clear all user-specific caches
    await clearHomeProgressCache();
    lastUserId = currentUserId;
  }
}
```

### Session-Level Exclusion Set

```typescript
// services/wodPoolService.ts
// Memory-only set to track shown workouts within a session
export const sessionSeen = new Set<string>();

export async function fetchWorkout(params: SearchParams): Promise<Wod | null> {
  // Exclude workouts already shown this session
  const candidates = await fetchCandidates(params);
  const filtered = candidates.filter(w => !sessionSeen.has(w.id));

  if (filtered.length === 0) {
    // All candidates seen - clear session and try again
    sessionSeen.clear();
    return candidates[0] ?? null;
  }

  const chosen = filtered[0];
  sessionSeen.add(chosen.id);
  return chosen;
}
```

## Anti-Patterns

### ❌ Caching Without TTL

```typescript
// BAD - Cache lives forever, data gets stale
let userDataCache: UserData | null = null;

async function getUserData() {
  if (userDataCache) return userDataCache; // Never refreshes!
  const data = await fetchFromApi();
  userDataCache = data;
  return data;
}
```

### ❌ Not Checking User on Cache Read

```typescript
// BAD - Returns previous user's data after logout/login
async function getCachedData() {
  const cached = await AsyncStorage.getItem('user_data');
  if (cached) return JSON.parse(cached); // Wrong user!
}
```

### ❌ Not Invalidating on Mutations

```typescript
// BAD - Cache is stale after update
async function updateProfile(data: Profile) {
  await supabase.from('profiles').update(data);
  // Cache still has old data!
}

// GOOD
async function updateProfile(data: Profile) {
  await supabase.from('profiles').update(data);
  profileCache = null; // Invalidate
  await AsyncStorage.removeItem('profile_cache');
  emit({ type: 'PROFILE_UPDATED' });
}
```

### ❌ Blocking UI on Cache Miss

```typescript
// BAD - Shows loading while fetching non-critical data
function SettingsScreen() {
  const [styles, setStyles] = useState<Style[] | null>(null);

  if (!styles) return <LoadingSpinner />; // Unnecessary loading state
}

// GOOD - Use cached data immediately, update in background
function SettingsScreen() {
  const [styles, setStyles] = useState<Style[]>(cachedStyles ?? []);

  useEffect(() => {
    fetchFreshStyles().then(setStyles);
  }, []);

  // Render immediately with potentially stale data
  return <StylePicker styles={styles} />;
}
```

## Proven Benefits

From CoreWOD production:

1. **Instant Home Screen**: Progress data loads in <100ms from cache
2. **Offline Resilience**: Preferences available without network
3. **Reduced API Calls**: 80% reduction in redundant Supabase calls
4. **Clean User Switching**: No data leakage between accounts
5. **Real-time Freshness**: Events trigger cache refresh when needed

## Decision Framework

| Data Type | Memory TTL | AsyncStorage TTL | Strategy |
|-----------|------------|------------------|----------|
| User preferences | Session | 30 min | Write-through, invalidate on change |
| Workout styles | 5 min | - | Memory only, read-only data |
| Feature flags | 5 min | - | Memory only, fail-open |
| Progress stats | - | 5 min | AsyncStorage + events |
| Session exclusions | Session | - | Memory Set, clear on empty |

## Related Skills

- `architecture/service-layer-pattern` - Where caching fits in
- `tech/supabase-backend` - Supabase query caching
- `architecture/error-handling` - Graceful fallbacks

## Source Projects

- **CoreWOD**: Multiple cache implementations
  - `stylesService.ts` - 5-min memory cache
  - `prefsService.ts` - Multi-layer with local fallback
  - `homeDataCache.ts` - AsyncStorage with events
  - `wodPoolService.ts` - Session-level exclusion set

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
