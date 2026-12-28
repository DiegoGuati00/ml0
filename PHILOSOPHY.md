# ML0 Philosophy

**ML0** is built on one core belief: **AI coding agents should amplify engineering judgment, never bypass it.**

Most agent workflows optimize for speed of code generation. ML0 optimizes for **clarity, control, and maintainability** over the lifetime of a repository.

---

## 1. Understand Before Acting (Two-Lane Workflow)
Jumping straight into editing code wastes context and creates unnecessary churn. ML0 separates **Analysis** from **Execution**:
- When a developer raises a topic, the agent reads, maps context, and surfaces risks — without touching files.
- Execution only begins once the developer explicitly authorizes the scope.

## 2. Explicit Human Control
Tool-level execution prompts are easy to approve blindly. Real engineering accountability happens in conversation.
- Every state-changing action, note file, and Git operation requires **explicit confirmation in chat** with clear intent, impact, and verification.
- The developer always holds the steering wheel.

## 3. Adapt to the Project, Never Fight It
A methodology should respect the history of the codebase it enters.
- ML0 inspects existing conventions, documentation, and tooling first.
- It only proposes default structures (`notas-desarrollador/`, `operaciones/<code-op>/`, `.spec/` A → B → C) when the project lacks a convention — and only creates them with approval.

## 4. Keep Context Clean and Portable
Long chat threads degrade agent reasoning. ML0 separates ephemeral thinking from persistent truth:
- **`notas-desarrollador/`** (gitignored) holds local preferences, keyword routing, drafts, and in-progress context.
- **`.spec/`** (versioned) holds the durable record of what changed (**Point A → Point B**, and **Point C** only when authorized).

## 5. Minimum Scope for Fixes, Solid Structure for Growth
- **Bug fixes** stay as small as possible. A bugfix is not an excuse to reorganize unrelated code.
- **New features and approved refactors** follow SOLID principles and centralize business logic in cohesive operation services and repositories, leaving controllers focused strictly on entry concerns and accessibility.

## 6. Make It Work → Make It Right → Follow Practice
Quality is sequenced, not skipped:
1. **Make it Work:** Lock the data shape, respect boundaries, keep changes small and testable.
2. **Make it Right:** Fix root causes, verify observable behavior, and use the repo's own quality tools.
3. **Follow Practice:** Leave a redacted log, keep context lean, and commit/push only with explicit approval.

## 7. Language Independence & Efficiency
`SKILL.md` is written in English to reduce token overhead and maximize compatibility across coding agents. However, developer communication adapts to each person via `agent-context/preferences.md` — allowing you to discuss in your native language while keeping the repository in its own.
