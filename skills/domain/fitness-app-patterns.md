# Fitness App Patterns

## Overview

Domain knowledge for building fitness applications, including core concepts like workouts, programs, movements, and user tracking patterns.

## Core Concepts

### Glossary

| Term | Definition |
|------|------------|
| **WOD** | Workout of the Day - a single workout session |
| **Program** | Multi-week training plan with structured workouts |
| **Movement** | Individual exercise (e.g., squat, pull-up) |
| **Scheme** | Workout format (AMRAP, For Time, EMOM, etc.) |
| **Style** | Training methodology (CrossFit, Hyrox, Strength) |
| **Enrollment** | User's registration in a program |
| **Impression** | Record of workout shown to user |
| **RPE** | Rate of Perceived Exertion (1-10 scale) |

### Data Model Overview

```
┌─────────────────────────────────────────────────────────────┐
│                      CONTENT TABLES                          │
├─────────────────────────────────────────────────────────────┤
│  wod_pool         - Daily workout templates                  │
│  programs         - Training programs                        │
│  program_workouts - Workouts within programs                 │
│  movements        - Exercise library                         │
│  workout_movements - Links workouts to movements             │
│  program_catalogs - Program collections                      │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                       USER TABLES                            │
├─────────────────────────────────────────────────────────────┤
│  user_preferences          - Style, equipment, duration      │
│  user_subscriptions        - Premium status                  │
│  user_wod_impressions      - Shown workouts (no-repeat)      │
│  user_wod_logs             - Completed daily workouts        │
│  user_program_enrollments  - Program registrations           │
│  user_program_workout_logs - Completed program workouts      │
└─────────────────────────────────────────────────────────────┘
```

## Core Patterns

### User Preferences Structure

```typescript
type Preferences = {
  // Training style
  exercise_style: 'CrossFit' | 'Hyrox' | 'Strength';
  styles_multi?: string[];           // Additional styles (premium)
  enabled_multi_style?: boolean;     // Multi-style toggle

  // Equipment available
  equipment: string[];               // ['Barbell', 'Rower', 'Pull-up Bar']

  // Duration preferences
  preferred_durations: number[];     // [30, 45, 60, 61] (61 = 60+)

  // Other settings
  training_level: 'Beginner' | 'Intermediate' | 'Athlete';
  is_partner: boolean;               // Partner workout preference
  days_per_week: number;             // Training frequency
};
```

### Workout Template Structure

```typescript
type Workout = {
  id: string;
  style: 'CrossFit' | 'Hyrox' | 'Strength';
  scheme: string;              // 'AMRAP', 'For Time', 'EMOM', '5x5'
  timecap_minutes: number;     // Estimated duration
  equipment: string[];         // Required equipment
  is_partner: boolean;
  content: {
    title?: string;
    blocks: WorkoutBlock[];    // warmup, main, finisher
  };
};

type WorkoutBlock = {
  type: 'warmup' | 'main' | 'finisher';
  rounds?: number;
  timecap?: number;
  movements: Movement[];
};
```

### Workout Logging

```typescript
type WorkoutLog = {
  id: string;
  user_id: string;
  pool_id: string;            // Reference to workout template

  // Performance data
  duration_minutes: number;   // Actual time spent
  rpe: number;                // 1-10 scale
  enjoyment_rating: number;   // 1-5 scale
  dose: 'too_easy' | 'just_right' | 'too_hard';
  notes: string;

  // Snapshot of workout content
  title: string;
  style: string;
  scheme: string;
  content: object;            // Full workout content at time of completion

  completed_at: timestamp;
};
```

### Program Structure

```typescript
type Program = {
  id: string;
  slug: string;               // URL-friendly identifier
  title: string;
  style: string;
  duration_weeks: number;
  days_per_week: number;
  total_workouts: number;
  difficulty: number;         // 1-5 scale
  skill_level: 'Beginner' | 'Intermediate' | 'Advanced';
  equipment: string[];
  is_premium: boolean;
  thumbnail_url: string;
};

type ProgramWorkout = {
  id: string;
  program_id: string;
  week_number: number;        // 1-based
  day_number: number;         // 1-based (day within week)
  day_index: number;          // 0-based (overall day in program)
  title: string;
  is_rest_day: boolean;
  content: object;            // Workout structure
};

type Enrollment = {
  id: string;
  user_id: string;
  program_id: string;
  status: 'active' | 'paused' | 'completed' | 'abandoned';
  current_day_index: number;  // Progress tracker
  completed_workout_count: number;
  started_at: timestamp;
  last_workout_at: timestamp;
};
```

### Movement Library

```typescript
type Movement = {
  id: string;
  slug: string;               // URL-friendly (e.g., "db-snatch")
  name: string;               // Display name
  category: 'Weightlifting' | 'Gymnastics' | 'Cardio' | 'Core' | 'Accessory';
  equipment: string[];        // Required equipment
  difficulty: number;         // 1-5 scale
  skill_level: string;

  // Media
  thumbnail_url: string;
  video_url?: string;

  // Coaching
  cues: string[];             // Coaching points
  common_faults: string[];    // What to avoid
  scaling_options: string[];  // Easier alternatives

  // Search
  tags: string[];
  aliases: string[];          // Alternative names
};
```

## Feature Patterns

### No-Repeat Logic

Prevent showing the same workout twice within a window:

```typescript
// Impression tracking
type Impression = {
  user_id?: string;           // For authenticated users
  device_id?: string;         // For anonymous users
  pool_id: string;            // Workout shown
  shown_on_date: date;
};

// No-repeat windows vary by style (pool size)
const NO_REPEAT_DAYS = {
  CrossFit: 8,   // Larger pool
  Hyrox: 7,      // Medium pool
  Strength: 5,   // Smaller pool
};

// Query excludes recently shown
WHERE pool_id NOT IN (
  SELECT pool_id FROM impressions
  WHERE shown_on_date > CURRENT_DATE - {days}
)
```

### Premium Gating

```typescript
// Features by subscription tier
const PREMIUM_FEATURES = {
  multi_style: true,           // Multiple workout styles
  ai_coach: true,              // AI insights
  unlimited_history: true,     // Full workout history
  all_programs: true,          // Access all programs
};

// Check pattern
async function canAccessFeature(feature: string): Promise<boolean> {
  const premium = await isPremium();
  return !PREMIUM_FEATURES[feature] || premium;
}
```

### Progress Tracking

```typescript
// Weekly progress
type WeeklyProgress = {
  goal: number;               // days_per_week from prefs
  completed: number;          // Workouts this week
  dates: string[];            // Dates with workouts
};

// Achievements based on workout count
const ACHIEVEMENT_TIERS = [
  { count: 10, tier: 'bronze' },
  { count: 50, tier: 'silver' },
  { count: 100, tier: 'gold' },
];
```

### Workout Scheme Types

```typescript
const WORKOUT_SCHEMES = {
  // Time-based
  AMRAP: 'As Many Rounds As Possible',
  EMOM: 'Every Minute On the Minute',
  TABATA: '20s work / 10s rest',

  // Task-based
  'For Time': 'Complete as fast as possible',
  'For Quality': 'Focus on form, not speed',

  // Strength
  '5x5': '5 sets of 5 reps',
  '3x10': '3 sets of 10 reps',
  'AHAP': 'As Heavy As Possible',
};
```

## Anti-Patterns

### ❌ Hardcoded Duration Values

```typescript
// BAD
if (duration === '30min') { ... }
if (duration === '45min') { ... }

// GOOD - Use ranges
const DURATION_RANGES = {
  30: { min: 25, max: 40 },
  45: { min: 40, max: 55 },
  60: { min: 55, max: 70 },
  61: { min: 61, max: null },  // 60+ (open-ended)
};
```

### ❌ Not Storing Workout Snapshot

```typescript
// BAD - Only store reference
{ pool_id: 'abc123', completed_at: now }
// If template changes, history is wrong

// GOOD - Store full snapshot
{
  pool_id: 'abc123',
  title: 'Death by Burpees',
  content: { /* full workout */ },
  completed_at: now
}
```

### ❌ Client-Only Premium Check

```typescript
// BAD - Can be bypassed
const showPremium = localPremiumFlag;

// GOOD - Server verifies
const { data } = await supabase
  .from('user_subscriptions')
  .select('is_premium, expires_at')
  .eq('user_id', userId)
  .single();

return data?.is_premium && (!data.expires_at || new Date(data.expires_at) > new Date());
```

## Proven Benefits

From CoreWOD production:

1. **Personalization**: Users get workouts matching their equipment/time
2. **Variety**: No-repeat logic keeps workouts fresh
3. **Progress Visibility**: Weekly goals and achievements motivate users
4. **Flexibility**: Programs can be paused/resumed
5. **History Integrity**: Snapshots preserve workout details

## Decision Framework

| Feature | Consideration |
|---------|---------------|
| Workout generation | Filter by user prefs, exclude recent, fallback on empty |
| Program enrollment | Check premium, prevent duplicates, track progress |
| Logging | Store snapshot, calculate stats, emit events |
| Search | GIN indexes on tags/aliases, fuzzy match |

## Related Skills

- `domain/workout-generation` - Detailed generation algorithm
- `tech/supabase-backend` - Database patterns
- `architecture/service-layer-pattern` - Service design

## Source Projects

- **CoreWOD**: Full fitness app implementation
  - 230+ workouts across 3 styles
  - 106 movements with coaching cues
  - Programs with enrollment tracking
  - AI Coach integration

## Version

Last updated: 2026-02-01
Based on: CoreWOD production codebase (Jan 2026)
