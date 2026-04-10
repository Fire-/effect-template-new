# AGENTS.md - [PROJECT NAME]

Guidelines for AI agents working on this codebase.

## Project Overview

[Brief description of project, tech stack, and main purpose]

## Bun-First Approach

This project prioritizes Bun's built-in features:

- **HTTP**: `@effect/platform-bun` wraps `Bun.serve`
- **Processes**: `@effect/platform` Command wraps `Bun.spawn`  
- **Testing**: Use `bun test` (built-in, Jest-compatible)
- **Building**: Use `bun build` for production
- **UUIDs**: Use `crypto.randomUUID()` (Web Crypto API)
- **Env vars**: Access via `Bun.env`, validated with effect-env

Avoid Node.js-specific APIs (`node:http`, `node:child_process`, etc.).

## Commands

```bash
# Development
bun install              # Install dependencies
bun run dev              # Run with watch mode
bun run src/main.ts      # Run directly

# Build & Check
bun run build            # Build for production
bun run check            # Type check (tsc --noEmit)

# Testing
bun test                 # Run all tests
bun test --watch         # Watch mode
bun test src/[dir]       # Run tests in specific directory

# Linting (if biome is added)
bun run lint             # Lint code
bun run format           # Format code

# Effect Solutions (patterns & best practices)
effect-solutions list                    # List all topics
effect-solutions show <topic>...         # Show specific topic(s)
effect-solutions setup                   # Clone Effect source to .reference/effect/
```

## Project Structure

```
src/
├── main.ts              # Entry point
├── config/              # Environment configuration (effect-env)
└── lib/                 # Utilities

test/
├── unit/                # Unit tests
└── integration/         # Integration tests
```

## Code Style

### Effect Patterns

This project uses [Effect](https://effect.website/) extensively. Follow these patterns:

1. **Services**: Use `Effect.Service` for dependencies
   ```typescript
   class MyService extends Effect.Service<MyService>()("MyService", {
     effect: Effect.gen(function* () { ... }),
     dependencies: [OtherServiceLive],
   }) {}
   ```

2. **Errors**: Use tagged errors with `Data.TaggedError`
   ```typescript
   class MyError extends Data.TaggedError("MyError")<{
     message: string
     cause?: unknown
   }> {}
   ```

3. **Schemas**: Use `effect/Schema` for validation
   ```typescript
   const MySchema = Schema.Struct({
     field: Schema.String,
   })
   type MyType = Schema.Schema.Type<typeof MySchema>
   ```

4. **Generators**: Prefer `Effect.gen` over `.pipe` chains for complex logic
   ```typescript
   Effect.gen(function* () {
     const a = yield* getA()
     const b = yield* getB(a)
     return b
   })
   ```

5. **Layers**: Compose services with layers
   ```typescript
   const MainLive = Layer.mergeAll(
     ServiceALive,
     ServiceBLive,
   ).pipe(Layer.provide(ConfigLive))
   ```

### TypeScript

- Strict mode enabled
- Prefer `const` over `let`
- Use explicit return types on exported functions
- No `any` - use `unknown` and narrow with Schema

### Imports

```typescript
// Effect ecosystem first
import { Effect, Layer, Stream, Schema } from "effect"
import { HttpRouter, HttpServerResponse } from "@effect/platform"
import { BunRuntime } from "@effect/platform-bun"

// Then local imports
import { MyService } from "./my-service"
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `ENV_VAR_NAME` | `default_value` | Description |

## Testing

- Use Bun's built-in test runner
- Unit tests go in `test/unit/`
- Integration tests go in `test/integration/`

```typescript
import { describe, it, expect } from "bun:test"
import { Effect } from "effect"

describe("MyService", () => {
  it("should do something", async () => {
    const result = await Effect.runPromise(myEffect)
    expect(result).toBe(expected)
  })
})
```

## Key Dependencies

| Package | Purpose |
|---------|---------|
| `effect` | Core Effect runtime, Schema, Stream |
| `@effect/platform` | Platform-agnostic APIs |
| `@effect/platform-bun` | Bun-specific implementations |
| `@effect/language-service` | LSP for better IDE support (dev dependency) |
| `effect-solutions` | CLI for Effect best practices (global or dev) |

## Common Tasks

### Adding a New Service

1. Define interface and implementation in appropriate directory
2. Export `Live` layer
3. Add to main layer composition in `src/main.ts`
4. Provide test layer for testing

### Debugging

```typescript
// Add logging
yield* Effect.logDebug("Processing request", { body })

// Add spans for tracing
yield* myEffect.pipe(Effect.withSpan("operation-name"))
```

## Progress Tracking

**IMPORTANT**: This project uses a progress tracking system in [PLAN.md](./PLAN.md) to maintain state across context windows.

### At Session Start

1. Read `PLAN.md` → "Progress Tracker" section
2. Check the "Current Focus" to see what's next
3. Review "Session Log" for recent context
4. Run `bun run check` and `bun test` to verify current state

### During Work

1. Update chunk status to 🟡 when starting work
2. Follow the chunk's tasks and verification steps
3. Commit frequently with descriptive messages

### At Session End (or before context exhaustion)

1. Update chunk status in Progress Tracker:
   - ✅ Complete (with date)
   - 🟡 In Progress (note where you stopped)
   - ⚠️ Blocked (explain why)
2. Update "Current Focus" → "Next Chunk"
3. Add entry to "Session Log" with date and notes
4. Commit changes to PLAN.md

### Status Legend

| Symbol | Meaning |
|--------|---------|
| ⬜ | Not Started |
| 🟡 | In Progress |
| ✅ | Complete |
| ⚠️ | Blocked |

### Git Commit Convention

```
chunk(N): description

# Examples:
chunk(1): initialize bun project with effect deps
chunk(3): add core service implementations
chunk(5): implement CLI interface
```

## Effect Best Practices

<!-- effect-solutions:start -->
**IMPORTANT:** Always consult effect-solutions before writing Effect code.

1. Run `effect-solutions list` to see available guides
2. Run `effect-solutions show <topic>...` for relevant patterns (supports multiple topics)
3. Search `.reference/effect/` for real implementations (run `effect-solutions setup` first)

Topics: quick-start, project-setup, tsconfig, basics, services-and-layers, data-modeling, error-handling, config, testing, cli.

Never guess at Effect patterns - check the guide first.
<!-- effect-solutions:end -->

## Local Effect Source

The Effect repository is cloned to `.reference/effect/` for reference. Use this to explore APIs, find usage examples, and understand implementation details when the documentation isn't enough.

## Resources

- [Effect Solutions](https://www.effect.solutions) - Best practices and patterns
- [Effect Docs](https://effect.website/docs) - Official documentation
- [Bun API Reference](https://bun.sh/docs)
