# claude-code-scaffold-skill
A skill to use when scaffolding out a new repo for Claude Code

This repo is set up Claude Code for **spec-driven development (SDD)** with Claude Code (and Codex). Every change flows through explicit, human-approved phases:

> **spec → plan → build → review → ship**

The spec is the primary artifact; code is generated from it. Specs and plans are version-controlled markdown, so the *intent* behind every change is reviewable and lives in git.

This setup is **opinionated** — it deliberately trades flexibility for consistency and guardrails. If you want an agent that improvises, this isn't it; the point is that nothing reaches code without an approved plan behind it.

### Key features

- **Phase gates with approval** — status fields (`ready` / `approved` / `complete`) and a build-time confirmation stop the agent jumping straight to code.
- **Thin commands, focused agents, shared rules** — `/spec`, `/plan`, `/build`, `/code-review`, `/prepush`, `/setup` orchestrate; single-purpose subagents do the work; `.claude/rules/` holds conventions everything defers to.
- **`CLAUDE.md` is the single source of truth** — stack commands, principles, and the SDD loop live here; nothing is duplicated.
- **Works in Claude Code *and* Codex** — `AGENTS.md` defers to `CLAUDE.md`, so either agent can drive any phase.
- **Hooks enforce the non-negotiables** — audit logging and ignore-list guards run on a path the model can't skip (prompts are advisory; hooks aren't).
- **One entry point for quality** — a `Makefile` (`make ci` = check + secops + test) shared by humans, agents, and CI.
- **TDD by default, never auto-commit** — red-green tests per step; commits are always intentional.

## How to use

Start a new repo.  Then point your Claude Code at [this skill](spec-driven-dev-scaffold-skill.md) and ask it to scaffold out your repo for Claude Code.

