# Claude Skills Repository

A personal AI development knowledge base containing reusable knowledge modules (skills), specialized agents, and project templates extracted from real-world projects.

## Purpose

This repository captures proven patterns, architectural decisions, and domain expertise from production projects. It serves as a versioned, modular knowledge base that can be loaded into AI-assisted development sessions.

## Repository Structure

```
claude-skills/
├── README.md                           # This file
├── CHANGELOG.md                        # Version history
├── .gitignore                          # Git ignore patterns
├── skills/                             # Reusable knowledge modules
│   ├── tech/                           # Technology-specific patterns
│   │   ├── react-native-expo.md        # RN + Expo best practices
│   │   ├── supabase-backend.md         # Supabase patterns
│   │   └── typescript-patterns.md      # TypeScript guidelines
│   ├── architecture/                   # Architecture patterns
│   │   ├── service-layer-pattern.md    # Service layer abstraction
│   │   ├── clean-cache-strategy.md     # Multi-layer caching
│   │   └── error-handling.md           # Error handling patterns
│   ├── domain/                         # Domain knowledge
│   │   ├── fitness-app-patterns.md     # Fitness domain concepts
│   │   └── workout-generation.md       # Workout generation algorithm
│   └── process/                        # Development processes
│       ├── prompt-driven-dev.md        # AI-assisted development workflow
│       └── database-migrations.md      # Safe DB migration strategy
├── agents/                             # Specialized AI roles
│   ├── mobile-app-developer.md         # Mobile dev specialist
│   ├── backend-architect.md            # Backend/DB specialist
│   └── product-strategist.md           # Product planning specialist
├── templates/                          # Project boilerplates (future)
│   └── fitness-app/                    # Fitness app starter
└── examples/                           # Real usage examples
    └── corewod-usage.md                # How CoreWOD uses these skills
```

## Usage

### Loading Skills

Reference skills in your prompts or system instructions:

```
Load the following skills for this session:
- architecture/service-layer-pattern
- tech/supabase-backend
- process/prompt-driven-dev
```

### Using Agents

Agents combine multiple skills for specific roles:

```
Act as the mobile-app-developer agent with loaded skills.
```

## Skills Overview

### Architecture Skills

| Skill | Description |
|-------|-------------|
| `service-layer-pattern` | UI → Service → Data layer abstraction with consistent error handling |
| `clean-cache-strategy` | Three-tier caching: Memory (TTL) → AsyncStorage → Supabase |
| `error-handling` | Graceful degradation with null returns and fallbacks |

### Tech Stack Skills

| Skill | Description |
|-------|-------------|
| `react-native-expo` | Expo Router, performance patterns, floating tab bar handling |
| `supabase-backend` | RPC patterns, RLS policies, database design principles |
| `typescript-patterns` | Strict typing, service interfaces, type inference |

### Domain Skills

| Skill | Description |
|-------|-------------|
| `fitness-app-patterns` | WOD, programs, movement library, logging patterns |
| `workout-generation` | Multi-pass fallback algorithm with no-repeat logic |

### Process Skills

| Skill | Description |
|-------|-------------|
| `prompt-driven-dev` | Analysis → Planning → Implementation → Documentation cycle |
| `database-migrations` | Manual SQL, copy-paste ready scripts, rollback strategy |

## Agents Overview

| Agent | Role | Loaded Skills |
|-------|------|---------------|
| `mobile-app-developer` | Build RN apps with clean architecture | tech/rn-expo, tech/supabase, arch/service-layer |
| `backend-architect` | Design schemas, write RPCs, optimize queries | tech/supabase, arch/cache, process/migrations |
| `product-strategist` | Plan features, write specs, prioritize | domain/fitness, process/prompt-driven |

## Source Projects

Skills in this repository are extracted from:

- **CoreWOD** (Jan 2026) - React Native functional fitness app
  - Tech stack: Expo SDK 52, TypeScript, Supabase, Zustand
  - 230+ workouts, 106 movements, programs with enrollment system
  - AI Coach with GPT integration

## Version

**Current Version:** 0.1.0

See [CHANGELOG.md](./CHANGELOG.md) for version history.

## Contributing

This is a personal knowledge base. Skills are added/updated as new patterns are discovered and validated in production projects.

### Adding a New Skill

1. Create a new `.md` file in the appropriate `skills/` subdirectory
2. Follow the skill file format (see existing skills for template)
3. Include real code examples with annotations
4. Document anti-patterns with reasoning
5. Link to source projects

### Updating Skills

1. Document changes in CHANGELOG.md
2. Update the "Last updated" date in the skill file
3. Note breaking changes if patterns significantly change

## License

Private repository - personal use only.
