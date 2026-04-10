---
name: scaffolding-effect-project
description: "Scaffolds a new Bun+Effect project with AGENTS.md, PLAN.md, tsconfig, Effect Language Service, and effect-solutions CLI. Use when setting up a new project, asked to create a new Effect project, or bootstrapping a Bun+Effect app."
---

# Scaffolding a Bun+Effect Project

Sets up a new Bun+Effect project with best practices from [effect.solutions](https://www.effect.solutions).

## Workflow

1. Read `reference/SETUP.prompt.md` for the full step-by-step process
2. Read `reference/AGENTS.template.md` for the base template
3. Follow the steps in SETUP.prompt.md, which covers:
   - Installing `effect-solutions` CLI
   - Gathering project details (name, type, deps, structure, env vars, scope)
   - Customizing the AGENTS.template.md for the specific project
   - Setting up the Effect Language Service
   - Configuring TypeScript per effect.solutions recommendations
   - Cloning the Effect source reference via `effect-solutions setup`
   - Creating AGENTS.md and PLAN.md

## Quick Reference

```bash
# Install effect-solutions CLI
bun add -g effect-solutions@latest

# Core Effect deps
bun add effect @effect/platform @effect/platform-bun
bun add -d @effect/language-service

# Language service patch (add "prepare" script to package.json too)
bunx effect-language-service patch

# Clone Effect source for agent reference
effect-solutions setup

# Check available patterns
effect-solutions list
effect-solutions show <topic>...
```

## Key Reminders

- Schema lives in `effect/Schema` — do NOT install `@effect/schema` (deprecated)
- Use `Context.Tag` for services, not `Effect.Service` (better for service-driven development)
- Use `Effect.fn` for traced, named effects
- Always add `.reference/` to `.gitignore`
