# Service Layer Pattern

## Overview

A clear separation between UI components and data operations through a dedicated services layer. UI components never directly interact with the database; all data operations flow through service functions that handle business logic, error handling, and data transformation.

## Core Principles

1. **UI components should NEVER call Supabase (or any data layer) directly**
2. Services handle all business logic and data transformations
3. Services return null/empty on errors - never throw exceptions to UI
4. Consistent logging with structured tags
5. Services are stateless - state lives in components or global stores

## Architecture Diagram

```
┌─────────────────────────────────────┐
│         UI Layer (React Native)      │
│  - Screens (app/)                    │
│  - Components (components/)          │
│  - Hooks (hooks/)                    │
├─────────────────────────────────────┤
│      Services Layer (services/)      │
│  - Business logic                    │
│  - Supabase interactions             │
│  - Data transformations              │
│  - Error handling                    │
│  - Caching layer                     │
├─────────────────────────────────────┤
│       Library Layer (lib/)           │
│  - Utilities                         │
│  - Constants                         │
│  - Shared helpers                    │
├─────────────────────────────────────┤
│     Data Layer (Supabase)           │
│  - PostgreSQL database               │
│  - RPC functions                     │
│  - Row Level Security                │
└─────────────────────────────────────┘
```

## Patterns & Examples

### Basic Service Function

```typescript
// services/prefsService.ts
import { supabase } from '@/lib/supabase';
import { logger, LogTag } from '@/lib/logger';

export async function getPreferences(): Promise<Preferences | null> {
  const { data: { session } } = await supabase.auth.getSession();

  if (!session?.user?.id) {
    // Fallback to local storage for unauthenticated users
    const raw = await AsyncStorage.getItem(LOCAL_KEY);
    return raw ? (JSON.parse(raw) as Preferences) : null;
  }

  const { data, error } = await supabase
    .from('user_preferences')
    .select(`user_id, exercise_style, equipment, preferred_durations`)
    .eq('user_id', session.user.id)
    .maybeSingle();

  if (error) {
    logger.warn(LogTag.PREFS, 'select error', error);
    // Return cached data on error - never throw
    const raw = await AsyncStorage.getItem(LOCAL_KEY);
    return raw ? (JSON.parse(raw) as Preferences) : null;
  }

  return data ? dbToApp(data as DbPreferences) : null;
}
```

### Service with RPC Call

```typescript
// services/programsService.ts
export async function fetchProgramBySlug(
  slug: string,
  userId?: string | null
): Promise<ProgramWithSchedule | null> {
  logger.debug(TAG, 'fetch_program_by_slug', { slug, hasUser: !!userId });

  // First get the program ID
  const { data: program, error: programError } = await supabase
    .from('programs')
    .select('id')
    .eq('slug', slug)
    .eq('is_active', true)
    .single();

  if (programError || !program) {
    logger.warn(TAG, 'program_not_found', { slug });
    return null;  // Return null, not throw
  }

  // Use RPC for optimized data fetch
  const { data, error } = await supabase.rpc('get_program_schedule', {
    p_program_id: program.id,
    p_user_id: userId || null,
  });

  if (error) {
    logger.warn(TAG, 'fetch_program_schedule_error', { error: error.message });
    return null;
  }

  if (!data || data.length === 0) {
    logger.warn(TAG, 'program_schedule_empty', { slug });
    return null;
  }

  return {
    program: data[0].program as Program,
    workouts: data[0].workouts || [],
    user_progress: data[0].user_progress as UserProgress | null,
  };
}
```

### Service with Multi-Pass Fallback

```typescript
// services/wodPoolService.ts - Resilient fetch with multiple strategies
export async function fetchWodsResilient(args: PoolSearchArgs) {
  // Strategy 1: Safe RPC with timeout
  try {
    const safeRows = await fetchFromRpcNoRepeatSafe(args, { timeoutMs: 6000 });
    if (Array.isArray(safeRows) && safeRows.length) {
      logger.info(LogTag.WOD_FETCH, 'SAFE ok', { count: safeRows.length });
      return safeRows.map(r => mapPoolRow(r));
    }
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'SAFE failed', String(e?.message ?? e));
  }

  // Strategy 2: Normal RPC with longer timeout
  try {
    const normalRows = await withTimeout(
      fetchFromRpcNoRepeat({ ...args }),
      8000,
      'search_wod_pool_no_repeat'
    );
    if (Array.isArray(normalRows) && normalRows.length) {
      return normalRows;
    }
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'NORMAL failed', String(e?.message ?? e));
  }

  // Strategy 3: Direct table query (fastest, no RPC overhead)
  try {
    const tableRows = await searchWods({ ...args });
    return tableRows.map(r => mapPoolRow(r));
  } catch (e: any) {
    logger.warn(LogTag.WOD_FETCH, 'TABLE failed', String(e?.message ?? e));
    return [];
  }
}
```

### UI Component Consuming Service

```typescript
// app/(tabs)/index.tsx - Component only calls service
function HomeScreen() {
  const [prefs, setPrefs] = useState<Preferences | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    async function load() {
      // Component ONLY calls service function
      const data = await getPreferencesSafe(); // Safe version returns defaults
      setPrefs(data);
      setLoading(false);
    }
    load();
  }, []);

  // Handle loading/error states gracefully
  if (loading) return <LoadingView />;
  if (!prefs) return <OnboardingPrompt />;

  return <WorkoutView prefs={prefs} />;
}
```

## Anti-Patterns

### ❌ Direct Database Calls from UI

```typescript
// BAD - Component directly calling Supabase
function ProfileScreen() {
  useEffect(() => {
    const loadProfile = async () => {
      // NEVER do this in a component
      const { data, error } = await supabase
        .from('user_preferences')
        .select('*')
        .eq('user_id', userId)
        .single();

      if (error) throw error; // DON'T throw in UI
      setProfile(data);
    };
    loadProfile();
  }, []);
}
```

### ❌ Throwing Errors to UI

```typescript
// BAD - Service throwing errors
export async function fetchUserData(): Promise<User> {
  const { data, error } = await supabase.from('users').select().single();
  if (error) {
    throw new Error(error.message); // DON'T throw
  }
  return data;
}

// GOOD - Return null/empty on error
export async function fetchUserData(): Promise<User | null> {
  const { data, error } = await supabase.from('users').select().single();
  if (error) {
    logger.warn(LogTag.USER, 'fetch error', error);
    return null;  // Return null, let UI handle it
  }
  return data;
}
```

### ❌ Business Logic in Components

```typescript
// BAD - Premium check in component
function WorkoutCard({ workout }) {
  const checkPremium = async () => {
    const { data } = await supabase
      .from('user_subscriptions')
      .select('is_premium, expires_at')
      .eq('user_id', userId)
      .single();

    return data?.is_premium && new Date(data.expires_at) > new Date();
  };
}

// GOOD - Premium check in service
// services/subscriptionService.ts
export async function isPremium(): Promise<boolean> {
  const { data, error } = await supabase
    .from('user_subscriptions')
    .select('is_premium, expires_at')
    .eq('user_id', userId)
    .single();

  if (error || !data) return false;
  return data.is_premium && new Date(data.expires_at) > new Date();
}
```

## Proven Benefits

From CoreWOD production experience:

1. **Testability**: Services can be unit tested in isolation
2. **Consistent Error Handling**: All errors handled uniformly
3. **Cache Flexibility**: Easy to add caching layer without UI changes
4. **Debugging**: Structured logs make issues traceable
5. **Code Reuse**: Same service used across multiple screens
6. **Maintainability**: Database changes only affect service layer

## Decision Framework

| Scenario | Approach |
|----------|----------|
| Simple data fetch | Service function with error handling |
| Complex query with JOINs | Use Supabase RPC |
| Need real-time data | Service + Supabase realtime subscription |
| Need offline support | Service + AsyncStorage fallback |
| Cross-component updates | Service + Event emission |

## Related Skills

- `architecture/clean-cache-strategy` - Caching implementation details
- `architecture/error-handling` - Error handling patterns in depth
- `tech/supabase-backend` - Supabase-specific patterns

## Source Projects

- **CoreWOD**: All 15+ services follow this pattern
  - `wodPoolService.ts` - Complex multi-pass algorithm
  - `prefsService.ts` - CRUD with local fallback
  - `programsService.ts` - Lazy loading + RPC patterns

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
