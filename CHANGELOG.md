# Changelog

All notable changes to this repository will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-02-01

### Added

Initial extraction from CoreWOD project (Jan 2026 production codebase).

#### Architecture Skills
- `service-layer-pattern.md` - UI → Service → Data layer abstraction
- `clean-cache-strategy.md` - Three-tier caching with TTL
- `error-handling.md` - Graceful degradation patterns

#### Tech Stack Skills
- `react-native-expo.md` - Expo Router, performance, floating tab bar
- `supabase-backend.md` - RPC patterns, RLS, database design

#### Domain Skills
- `fitness-app-patterns.md` - WOD, programs, movement library concepts
- `workout-generation.md` - Multi-pass fallback algorithm

#### Process Skills
- `prompt-driven-dev.md` - AI-assisted development workflow
- `database-migrations.md` - Manual SQL migration strategy

#### Agents
- `mobile-app-developer.md` - Mobile development specialist
- `backend-architect.md` - Backend/database specialist
- `product-strategist.md` - Product planning specialist

#### Examples
- `corewod-usage.md` - How CoreWOD uses these skills

### Source
- CoreWOD v1.0 (Jan 2026)
  - React Native + Expo SDK 52
  - Supabase backend
  - 230+ workouts, 106 movements
  - Programs with enrollment system
  - AI Coach integration
