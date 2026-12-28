# ML0

Two-lane engineering methodology for AI coding agents: **Analysis first** (read-only context before touching code), then **Execution** (*First Make it Work → Then Make it Right → Follow Practice*) with SOLID operations, explicit chat-level authorization for every action and Git command, local developer preferences, and `.spec/` A → B → C documentation.

Read the full reasoning behind these rules in [`PHILOSOPHY.md`](./PHILOSOPHY.md).

## Structure
```text
ml0/
├── SKILL.md
├── README.md
└── PHILOSOPHY.md
```

## Quick Start (Agent-Assisted Install)

The easiest way to install **ML0** is to let your coding agent do it for you:

1. Copy the contents of [`SKILL.md`](./SKILL.md).
2. Paste it into your agent chat and ask:
   > *"Help me install this skill in my environment and run `/ml0 setup`."*
3. The agent will inspect your repository (read-only), propose your `notas-desarrollador/` and `agent-context/` configuration, and wait for your explicit approval in chat before creating any files or updating `.gitignore`.

### Manual Install (Optional)
If you prefer to install it manually, copy or symlink the `ml0/` folder into your agent's skills directory and run `/ml0 setup` inside your project.

## Inspiration & Attribution

**ML0** builds on the core sequence (*First Make it Work → Then Make it Right → Follow Practice*) and reduced engineering principles popularized by **ub-mode**, extending them into a full two-lane workflow with read-only analysis, explicit chat-level authorization for actions and Git, local agent preferences (`notas-desarrollador/`), SOLID operation architecture, and A→B→C `.spec/` documentation.

