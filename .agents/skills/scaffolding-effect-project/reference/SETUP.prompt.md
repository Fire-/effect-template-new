# Project Setup Prompt

You are setting up a new Bun+Effect project. Use `AGENTS.template.md` as your base and follow this guide to customize it for the specific project.

**IMPORTANT:** Before writing any Effect code, always consult [effect.solutions](https://www.effect.solutions) for best practices and patterns.

## Step 0: Effect Solutions CLI Setup

Before gathering project details, ensure `effect-solutions` CLI is available:

```bash
# Check if installed
effect-solutions list

# If not installed, install globally
bun add -g effect-solutions@latest
```

This provides access to Effect best practices throughout setup.

## Step 1: Gather Project Details

Ask the user (or infer from context) the following and record their answers:

1. **Project Name**: What is this project called?
2. **Project Description**: One-line description of what it does and tech stack (e.g., "A CLI tool to convert images to GIFs using TypeScript, Bun, and Effect")
3. **Project Type**: What kind of project is this?
   - CLI tool
   - HTTP server
   - Library
   - Worker/daemon
   - Other
4. **Main Dependencies**: Beyond Effect/Bun, what key libraries will it use? (e.g., ffmpeg wrapper, database client, etc.)
5. **Project Structure**: What modules/subdirectories will exist? (e.g., src/cli, src/convert, src/media)
6. **Environment Variables**: What config does this project need? (e.g., API keys, paths, timeouts, quality settings)
7. **Estimated Scope**: Rough breakdown into chunks (e.g., "5 chunks: setup, core service, CLI, integration, polish")

## Step 2: Customize AGENTS.template.md

Using the answers from Step 1, customize the template:

### Project Overview
Replace the placeholder with a 2-3 sentence description. Include:
- What the project does
- Tech stack (TypeScript, Bun, Effect)
- Main external tool/library if applicable

### Project Structure
Update the directory tree based on the project type:
- CLI tools: include `src/cli/commands.ts`, `src/cli/options.ts`
- HTTP servers: include `src/server/routes.ts`, `src/api/`
- Libraries: adjust based on exported modules
- Keep common dirs: `src/config/`, `src/lib/`, `test/unit/`, `test/integration/`

### Environment Variables
Replace the placeholder table with actual env vars. Include:
- Variable name
- Default value (or "none" if required)
- Clear description
- Group related vars together

### Key Dependencies
Update the table to reflect actual project dependencies:
- Keep core: `effect`, `@effect/platform`, `@effect/platform-bun`, `effect-env`
- Remove/replace others based on project type (e.g., `@effect/cli` for CLI tools)
- Add project-specific deps (e.g., database clients, processing libraries)

### Commands (optional)
If the project has custom commands beyond standard ones, add them to the bash section.

### Common Tasks (optional)
Add 2-3 task examples specific to the project type:
- For CLI tools: "Adding a new CLI command", "Adding a converter"
- For servers: "Adding a new endpoint", "Adding middleware"
- For libraries: "Adding a new export", "Adding a schema"

Include code examples where helpful.

### Resources (optional)
Update links to relevant documentation:
- Add project-specific docs (e.g., FFmpeg docs, database docs)
- Keep Effect/Bun links

## Step 3: Create AGENTS.md

Write the customized AGENTS.md to the project root using the updated template. Validate:
- [ ] Project name appears in title
- [ ] All placeholder sections are filled
- [ ] Code examples are relevant to project type
- [ ] Environment variables match what the project actually needs
- [ ] Dependencies list is accurate
- [ ] Effect Best Practices section includes effect-solutions markers

## Step 3.5: Effect Language Service Setup

Set up the Effect Language Service for enhanced IDE diagnostics:

```bash
# Install as dev dependency
bun add -d @effect/language-service

# Patch TypeScript for build-time diagnostics
bunx effect-language-service patch
```

Add to `tsconfig.json`:
```json
{
  "compilerOptions": {
    "plugins": [
      { "name": "@effect/language-service" }
    ]
  }
}
```

Add prepare script to `package.json` (persists patch across installs):
```json
{
  "scripts": {
    "prepare": "effect-language-service patch"
  }
}
```

For VS Code/Cursor, create `.vscode/settings.json`:
```json
{
  "typescript.tsdk": "./node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```

## Step 3.6: TypeScript Configuration

Consult `effect-solutions show tsconfig` for recommended settings. Key options:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleDetection": "force",
    "strict": true,
    "exactOptionalPropertyTypes": true,
    "noUnusedLocals": true,
    "noImplicitOverride": true,
    "verbatimModuleSyntax": true,
    "incremental": true,
    "skipLibCheck": true,
    "plugins": [{ "name": "@effect/language-service" }]
  }
}
```

## Step 3.7: Clone Effect Source Reference

Run `effect-solutions setup` in the project root. This:
- Clones the Effect monorepo to `.reference/effect/` (shallow clone)
- Adds `.reference/` to `.gitignore`

AI agents can search `.reference/effect/` for real Effect implementations when documentation isn't enough.

## Step 4: Create PLAN.md

Create an initial PLAN.md with:

1. **Overview**: 1-2 sentence description (copy from AGENTS.md Project Overview)
2. **Progress Tracker**: Break the estimated scope into chunks (from Step 1)
   - Each chunk gets: status, task list, verification steps
   - Start all chunks at ⬜ (Not Started)
3. **Current Focus**: Suggest the first chunk
4. **Session Log**: Add initial entry with date and setup note

Example chunk structure:

```
### Chunk N: [description] ⬜
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

**Verification:**
- Condition 1
- Condition 2

**Next:** Chunk N+1
```

## Step 5: Validate & Confirm

Before finishing:
- [ ] AGENTS.md reads coherently for the project type
- [ ] PLAN.md chunks are appropriately scoped (each ~2-4 hour chunks)
- [ ] Dependencies and env vars match the intended implementation
- [ ] Project structure makes sense for the feature set
- [ ] No placeholder text remains
- [ ] Git can be initialized and `bun install` would work
- [ ] Effect Language Service is configured in tsconfig.json
- [ ] `.vscode/settings.json` exists with TypeScript workspace settings
- [ ] `effect-solutions setup` has been run (or noted as first step)

## Step 6: Summary

Present the user with:
1. File paths created (AGENTS.md, PLAN.md)
2. First chunk description and tasks
3. Suggested next action (e.g., "Run `bun install` and start Chunk 1")

---

## Tips for Agents

- If project type is ambiguous, ask clarifying questions before proceeding
- For project structure, favor the documented patterns (src/config, src/lib, etc.)
- Keep PLAN.md chunks concrete and actionable—avoid vague tasks
- If environment variables are unclear, document them as required but note they can be refined during implementation
- Use code examples from AGENTS.template.md as inspiration but adapt them to the specific project
- **Always run `effect-solutions show <topic>` before writing Effect code** for the relevant patterns (services-and-layers, error-handling, data-modeling, etc.)
- The `.reference/effect/` directory is invaluable for finding real implementations—search it when docs aren't enough
- Schema lives in `effect/Schema`; do NOT install `@effect/schema` (deprecated since Effect 3.10)
