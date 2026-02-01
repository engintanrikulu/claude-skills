# Prompt-Driven Development

## Overview

A structured approach to AI-assisted software development that emphasizes analysis, planning, clear prompts, verification, and documentation. This workflow maximizes AI effectiveness while maintaining code quality.

## Core Principles

1. **Analyze before acting** - Understand the codebase before making changes
2. **Plan explicitly** - Write out steps before implementation
3. **Structured prompts** - Clear context, constraints, and expectations
4. **Verify incrementally** - Test each change before moving on
5. **Document as you go** - Update docs while context is fresh

## Development Cycle

```
┌─────────────────────────────────────────────────────────────┐
│                  PROMPT-DRIVEN DEVELOPMENT                   │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. ANALYZE                                                  │
│     ├── Read existing code and documentation                 │
│     ├── Identify patterns and conventions                    │
│     ├── Note dependencies and constraints                    │
│     └── Ask clarifying questions                             │
│                                                              │
│  2. PLAN                                                     │
│     ├── Break task into steps                                │
│     ├── Identify files to create/modify                      │
│     ├── Note potential risks                                 │
│     └── Define acceptance criteria                           │
│                                                              │
│  3. PROMPT                                                   │
│     ├── Provide context (files, patterns, constraints)       │
│     ├── State clear goal                                     │
│     ├── Specify output format                                │
│     └── Include examples if helpful                          │
│                                                              │
│  4. VERIFY                                                   │
│     ├── Review generated code                                │
│     ├── Run build/lint/tests                                 │
│     ├── Manual testing if needed                             │
│     └── Fix issues iteratively                               │
│                                                              │
│  5. DOCUMENT                                                 │
│     ├── Update CLAUDE_REFERENCE.md                           │
│     ├── Add inline comments for complex logic                │
│     ├── Update type definitions                              │
│     └── Create feature-specific docs if needed               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Prompt Structure Template

```markdown
## Context
[Current state of the codebase/feature]
[Relevant file locations]
[Existing patterns to follow]

## Goal
[What needs to be accomplished]
[Clear acceptance criteria]

## Constraints
[Technical limitations]
[Patterns that must be followed]
[Things to avoid]

## Output
[Expected files/changes]
[Format requirements]

## Examples (optional)
[Similar existing code]
[Expected behavior]
```

## Patterns & Examples

### Effective Feature Prompt

```markdown
## Context
CoreWOD is a React Native fitness app using Expo SDK 52 and Supabase.
The app follows a service layer pattern where UI never calls DB directly.
See: services/programsService.ts for the pattern.

## Goal
Add ability for users to "favorite" workout programs.
- Users can toggle favorite status from program detail page
- Favorites appear in a new "Favorites" tab in Discover
- Persist favorites in Supabase with RLS

## Constraints
- Follow existing service layer pattern (see prefsService.ts)
- Use existing Button and Icon components
- Return null on errors, never throw
- Include proper TypeScript types

## Output
1. SQL migration for user_program_favorites table
2. services/favoritesService.ts with add/remove/list functions
3. UI hook useFavorites() for components
4. Update to ProgramDetailScreen to show favorite button

## Example Pattern
// From prefsService.ts
export async function savePreferences(p: Preferences): Promise<void> {
  const { error } = await supabase
    .from('user_preferences')
    .upsert(payload, { onConflict: 'user_id' });

  if (error) {
    logger.warn(LogTag.PREFS, 'upsert error', error);
  }
}
```

### Debugging Prompt

```markdown
## Context
Users report that workouts sometimes repeat within the same week.
No-repeat logic is in wodPoolService.ts:fetchFromRpcNoRepeatSafe()
Impressions are tracked in user_wod_impressions table.

## Issue
Expected: No workout should repeat within 8 days for CrossFit
Actual: Some users seeing repeats after 3-4 days

## What I've Checked
- RPC is being called with p_days=8
- Impressions are being written (checked via Supabase dashboard)
- User IDs match in impressions vs RPC call

## Questions
1. Could there be a timezone issue with shown_on_date?
2. Is the exclusion happening server-side or client-side?
3. Are we handling the case where impression write fails?

## Relevant Code
[paste the relevant function]
```

### Refactoring Prompt

```markdown
## Context
wodPoolService.ts is 1400 lines and handles too many concerns.
Want to extract equipment-related logic to a separate module.

## Goal
Create lib/equipment.ts with:
- normalizeEquipment() - alias resolution
- hasRequiredEquipment() - subset check
- expandWithInterchangeable() - Treadmill ↔ Running
- isBodyweightWorkout() - check for no equipment

## Constraints
- Keep backward compatibility (export from original locations)
- No behavior changes, pure refactor
- Add JSDoc comments to public functions
- Include unit test examples in comments

## Current Code
[paste functions being extracted]
```

## Documentation Patterns

### CLAUDE_REFERENCE.md Structure

```markdown
# Project - Claude Reference Document

## Project Overview
[Tech stack, purpose, key features]

## Architecture
[Diagram and layer explanation]

## Core User Flows
[Numbered list with file locations and services]

## Key Database Tables
[Table with columns: Table | Purpose]

## Key Services
[Table with columns: Service | Purpose]

## Common Patterns
[Code examples with explanations]

## File Structure
[Tree diagram with descriptions]

## Quick Reference
[Table with columns: Action | File]
```

### Feature Documentation

```markdown
# Feature: [Name]

## Overview
[What the feature does]

## User Flow
1. [Step-by-step user journey]

## Implementation
- **Screen:** app/[path].tsx
- **Service:** services/[name]Service.ts
- **Types:** types/[name].ts

## Database
[Tables and RPCs used]

## Edge Cases
[Known limitations and handling]

## Future Improvements
[Planned enhancements]
```

## Anti-Patterns

### ❌ Vague Prompts

```markdown
# BAD
Fix the workout bug.

# GOOD
## Context
Home screen shows "No workout found" when user has valid preferences.
Error occurs after user completes a workout and refreshes.
Relevant code: app/(tabs)/index.tsx loadWorkout() function

## Expected
After completing a workout, home screen should show next available workout.

## Steps to Reproduce
1. Complete today's workout
2. Go back to home
3. See "No workout found" error
```

### ❌ No Context

```markdown
# BAD
Add a favorites feature.

# GOOD
## Context
CoreWOD is a React Native Expo app. We use:
- Supabase for backend (see lib/supabase.ts)
- Service layer pattern (see services/prefsService.ts for example)
- Zustand for global state (see store/coachAdvice.ts)

## Goal
Add ability to favorite programs...
[detailed requirements]
```

### ❌ Skipping Verification

```markdown
# BAD
The code looks good, ship it!

# GOOD
## Verification Checklist
- [ ] TypeScript compiles without errors
- [ ] ESLint passes
- [ ] Tested on iOS simulator
- [ ] Tested on Android emulator
- [ ] Tested with premium account
- [ ] Tested with free account
- [ ] Edge case: empty state
- [ ] Edge case: network error
```

### ❌ Documentation Debt

```markdown
# BAD
Feature works, moving on to next task.

# GOOD
## Before Closing
1. Updated CLAUDE_REFERENCE.md with:
   - New service in Key Services table
   - New table in Database Tables
   - New flow in Core User Flows
2. Added JSDoc to public functions
3. Created docs/features/favorites.md
4. Updated types/programs.ts with FavoriteProgram type
```

## Proven Benefits

From CoreWOD development:

1. **Fewer Iterations**: Clear prompts get better first-pass results
2. **Consistent Code**: Patterns are followed when specified
3. **Knowledge Retention**: Documentation preserves context
4. **Easier Debugging**: Structured analysis finds issues faster
5. **Team Alignment**: Docs enable async collaboration

## CLAUDE_REFERENCE as Single Source

The project's `docs/CLAUDE_REFERENCE.md` serves as:
- Starting point for any AI session
- Overview of architecture and patterns
- Map of services and their responsibilities
- Quick reference for common tasks

Keep it updated with every significant change.

## Related Skills

- `architecture/service-layer-pattern` - Pattern documentation
- `tech/supabase-backend` - Database documentation
- `process/database-migrations` - Migration documentation

## Source Projects

- **CoreWOD**: Comprehensive documentation
  - CLAUDE_REFERENCE.md (450+ lines)
  - docs/architecture/ (data model, overview)
  - docs/features/ (per-feature docs)
  - docs/specs/ (technical specifications)

## Version

Last updated: 2026-02-01
Based on: CoreWOD development workflow (2025-2026)
