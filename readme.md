# Bun+Effect Project Scaffolding Skill

An agent skill that scaffolds new Bun+Effect projects with best practices from [effect.solutions](https://www.effect.solutions).

## Install

Copy or symlink the skill into your global skills directory:

```bash
ln -s /path/to/new/.agents/skills/scaffolding-effect-project ~/.config/agents/skills/scaffolding-effect-project
```

## Usage

The skill triggers when you ask to set up or create a new Effect project. Or load it explicitly and say:

> "Set up this new project: [description]"

## Structure

```
.agents/skills/scaffolding-effect-project/
├── SKILL.md                        # Skill entry point
└── reference/
    ├── SETUP.prompt.md             # Step-by-step setup workflow
    └── AGENTS.template.md          # Base AGENTS.md template
```

Based on guidance from https://www.effect.solutions/quick-start
