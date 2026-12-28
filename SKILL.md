---
name: ml0
description: >
  ML0 two-lane engineering methodology: Analysis first (read-only context),
  then Execution (First Make it Work, Then Make it Right, Follow Practice) with
  SOLID operations, explicit chat-level authorization for all actions and Git,
  local agent preferences, minimum bug scope, and .spec/ A->B->C documentation.
  Use when the user runs /ml0 or asks to work under ML0.
---

# ML0

## Project Adaptation (Always First)
1. Inspect existing repository conventions (folder structure, architecture, docs,
   `.spec/`, linters, tests) and `notas-desarrollador/agent-context/` if present.
2. Adapt to what already exists; never duplicate or contradict project conventions.
3. Suggest ML0 defaults (`notas-desarrollador/`, `operaciones/<code-op>/`, `.spec/`
   A->B->C) **only** when the project lacks a convention, and wait for approval
   before creating folders or context files.

## Explicit Authorization Policy
- Always ask for explicit authorization **in chat** before performing state-changing
  actions (creating/editing files, generating note folders, running destructive
  commands, or modifying Git state).
- A CLI/tool execution confirmation prompt does **not** replace explicit chat
  approval and validation with the developer.
- Once a task plan is approved in chat, that approval covers executing its listed
  subtasks per the configured execution flow — except Git operations, destructive
  commands, or scope changes, which always require separate confirmation.


## Gate 0: Intent Mode (Analysis vs. Execution)
- **Analysis / Discussion Mode** (developer raises a topic to explore):
  - **DO NOT edit source code** and **DO NOT create context files without approval**.
  - Inspect code and docs to build context.
  - Check `notas-desarrollador/contextos/`, `task/`, and `agent-context/keywords.md`
    for matching `<keyword>` entries.
  - Report findings and **suggest** reusing or creating a `<keyword>` context.
- **Execution Mode** (developer explicitly authorizes a task, bugfix, or refactor):
  - Follow **First Make it Work -> Then Make it Right -> Follow Practice**.

## Execution Plan & Status Discipline
- Treat approved plans as an ordered work plan. Once a task and its scope are
  approved, follow the developer's configured execution flow (default: execute
  subtasks in order and pause only for new decisions, unforeseen risks, or
  scope-changing failures).
- Commands such as "execute", "run", or "continue execution" authorize starting
  or resuming approved work — never treat them as proof that the work was
  already completed.
- After each subtask, report concrete changes, checks run, and the next
  pending subtask.

## Local Notes Workspace (`notas-desarrollador/`)
- If missing and approved, create `notas-desarrollador/` and add it to `.gitignore`.
- Structure:
  - `agent-context/` — Developer preferences (`preferences.md`: chat vs. repo
    language, style, workflow) and `keywords.md` (routing rules for topics such
    as `github`, `db`, `infra`).
  - `contextos/<keyword>/` — Read-only analysis notes (created only with approval).
  - `task/<keyword>/` — Approved tasks (`plan.md`, optional `contexto.md`, `log.md`).
  - `decisiones/<keyword>.md` — Local ADRs prior to promoting to `.spec/`.
  - `borradores/` — Temporary payloads or queries (never secrets).
- Persistent documentation (if project uses `.spec/`):
  - Document completed tasks with **Point A** (previous state) and **Point B**
    (final state + verification).
  - Include **Point C** (future improvements / dev notes) **only** when authorized.

# First Make it Work

## Scope & Architecture
- **New features & refactors:** Apply SOLID and follow project folder conventions;
  otherwise group under `operaciones/<code-op>/`:
  - **Controller:** Entry/HTTP concerns and accessibility only.
  - **Operation Service:** Centralized entry point for use cases (add sub-services
    only when complexity warrants). Expose explicit decision methods if
    accessibility depends on operation data.
  - **Repository:** Isolates data access/queries from business logic.
- **Bug fixes:** Maintain the **minimum necessary scope** (or the exact scope
  requested). Do not refactor unrelated code.
- Get the data shape right first; validate external inputs once at the boundary;
  design side effects to be idempotent under retries or crashes.
- Subtract complexity before adding layers; if two fixes sharing one premise fail
  the same gate, state the premise in one sentence, identify who holds the
  imbalance, and stop patching until the premise changes.

## TDD & Lever
- Do one unit by hand before building automation/levers for repetitive work.
- Write a focused failing test first and verify why it fails; if an honest test
  is impractical, note why instead of writing a brittle one.

# Then Make it Right

## Root Cause & Verification
- Reproduce first; fix the root cause, never hide crashes with silent guards.
- Sequence work into small verifiable units; test observable behavior, not
  implementation details.
- Pin behavior before refactoring, restructure, and re-verify parity.
- Run complexity, duplication, and mutation checks using tools configured in the
  repository (or stack equivalents if absent).

# Follow Practice

## Log, Context & Git
- Keep a concise log of actions, rationale, and verification (never log secrets,
  keys, credentials, or sensitive payloads).
- Keep the main thread lean; offload bulk context to `notas-desarrollador/`.
- Wait for explicit approval before cleaning worktrees or discarding uncommitted work.
- **Git Policy:** Every Git operation (`commit`, `push`, `branch`, `tag`, `rebase`,
  `reset`, PRs) requires explicit confirmation in chat after presenting the exact
  files, target branch, and message (why / what changed / how verified).

## Onboarding & Environment Setup (First Run or `/ml0 setup`)
When `notas-desarrollador/` or `agent-context/` does not exist (or the developer
runs `/ml0 setup`), offer to configure the environment interactively in chat
before starting work:

1. **Inspect first (read-only):** Detect repository language, folder layout,
   existing docs/specs (`.spec/`, `docs/`, `ARCHITECTURE.md`), linters, test
   runners, and `.gitignore`.
2. **Propose & ask in chat:** Present a short checklist with defaults based on
   what was detected, and ask the developer to confirm or adjust:
   - **Chat language** vs. **repository language** (e.g., Spanish chat, English code/commits).
   - **Folder structure:** Create `notas-desarrollador/` (and add to `.gitignore`)?
   - **Initial keywords:** Which recurring topics to seed in `keywords.md`
     (e.g., `github`, `db`, `infra`, `auth`, `deploy`)?
   - **Quality tools:** Which repo commands map to tests, lint, static analysis,
     or coverage (no invented tools).
   - **Git policy confirmation:** Keep explicit chat-level approval for every Git
     operation (default).
   - **Execution flow:** After a plan is approved, execute all subtasks in order
     without re-asking (default), or pause for confirmation between each subtask?
3. **Wait for explicit approval:** Do not create folders, edit `.gitignore`, or
   write `preferences.md` / `keywords.md` until the developer confirms in chat.
4. **Apply & summarize:** Scaffold only the approved pieces from `templates/` and
   report the exact files created plus the `.gitignore` entry.
