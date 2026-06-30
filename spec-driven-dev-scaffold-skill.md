---
name: scaffold-spec-driven-dev
description: >-
  Scaffold a repository for spec-driven development with Claude Code (and Codex).
  Interviews the user for their stack and conventions, then generates the .claude/
  setup: spec/plan/build slash commands, focused subagents, rules, hooks, templates,
  a Makefile, CLAUDE.md, and an AGENTS.md that defers to it. Stack-agnostic. Use when
  setting up a new or existing repo for the spec → plan → build workflow.
---

# Scaffold Spec-Driven Development

Set up a repository for **spec-driven development (SDD)** with Claude Code, also
usable from Codex. Every change flows `spec → plan → build → review → ship`, with
explicit human approval gates between phases. The spec is the primary artifact;
code is generated from it. Specs and plans are version-controlled markdown.
Everything lives in `.claude/` plus two top-level folders.

Work through the phases in order. **Write nothing until Phase 1 is confirmed.** If
the repo already has a `CLAUDE.md` or `.claude/`, merge rather than overwrite, and
surface conflicts before changing existing files.

## Phase 1 — Interview the user (do this first)

Inspect the repo for signals (dependency manifests, lockfiles, Makefile, CI
config), then **ask only what you can't infer** — don't guess. Gather:

- **Language & runtime**, and the **install** command.
- **Test runner**, **linter**, **formatter**, **type-checker**, **security
  scanner** — how to run each, plus a single-test command.
- Whether a **container/artifact build** exists (for `prepush` and CI).
- **Conventions**: line length, commit-message style, branch naming.
- Whether an **external notification channel** (webhook) is wanted (Phase 7).
- Which **agents** to support (Claude Code, Codex, …).

Resolve these into concrete commands and **confirm them with the user** before
scaffolding. They become the single source of truth recorded in `CLAUDE.md`
(Phase 5); every command, agent, and the Makefile reference them. Placeholders
like `<test-cmd>` below stand in for the commands you resolve here — your output
must contain the real ones.

## Phase 2 — Folders and templates

Create `_specs/` and `_plans/`, each with a `TEMPLATE.md`:

- **`_specs/TEMPLATE.md`** sections: Overview, Non-Goals, Requirements (numbered,
  map 1:1 to tests), Architecture Notes, Design Impacts, Open Questions (each
  tagged `[blocking]`/`[non-blocking]`). Front-matter: `Status: draft | ready |
  superseded`.
- **`_plans/TEMPLATE.md`** sections: Summary, Files (Create/Modify/Delete with
  reasons), ordered Implementation Steps (each independently testable, naming its
  test file), Test Plan checklist, Risks & Assumptions, Open Questions.
  Front-matter: `Status: draft | approved | in-progress | complete`.

## Phase 3 — Slash commands (`.claude/commands/`)

Keep `spec`/`plan`/`build` logic stack-neutral.

- **`spec.md`** — one-line idea → spec. Abort if the working tree is dirty; derive
  a Title-Case title and git-safe kebab `slug`; create a feature branch from the
  slug (append a numeric suffix if taken); fill the spec template; save to
  `_specs/<slug>.md`; print a short summary. Intent only — no code.
- **`plan.md`** — approved spec → plan. Enter plan mode first (no source edits);
  read `_specs/<slug>.md` then relevant source; map every requirement to a step;
  list files touched; order steps to be independently testable; name the covering
  test file per step; flag risks/open questions; **no code snippets**. Save to
  `_plans/<slug>.md`; report step count and blocking-question count.
- **`build.md`** — approved plan → code. Abort unless plan `Status: approved`;
  summarise and **ask for confirmation** before any edit; per step use red-green
  TDD (failing test → minimal code → run that test → tick the step); after all
  steps run the full test, lint, and type-check commands; set `Status: complete`;
  suggest `/code-review`.
- **`code-review.md`** — delegate to the `code-reviewer` subagent.
- **`prepush.md`** — sequential fail-fast gate invoking the quality, test, and (if
  applicable) build subagents; print a PASS/FAIL summary; never auto-fix security
  findings — ask first.
- **`setup.md`** — verify the dev environment (toolchain, deps, env file, a smoke
  command) and report pass/fail.

## Phase 4 — Subagents (`.claude/agents/`)

Each is a markdown file with `name`, `description`, minimal `tools` front-matter;
returns a structured report and does **not** fix issues unless asked.

- **`code-reviewer`** — reviews only the diff (`git diff` + `--staged`) for
  correctness, error handling, security, idioms, naming, missing tests;
  severity-ranked; offers fixes only after reporting.
- **`code-quality`** — format (auto-fix), lint, type-check, security scan;
  structured PASS/FAIL report.
- **`test-runner`** — runs the suite; pass/fail counts.
- **`build-verifier`** — only if the stack produces an artifact/image. Omit otherwise.

## Phase 5 — Constitution and conventions

- **`CLAUDE.md`** (root): project purpose, resolved stack commands (Phase 1), the
  SDD loop, and key principles — including **TDD**, **never auto-commit**, and the
  formatting/line-length convention. This is the single source of truth.
- **`.claude/rules/`**: at least `commit-messages.md` (short, imperative, no AI
  attribution) and `testing.md` (simple, non-brittle, mock at the boundary), plus
  a `README.md` index. Commands and agents defer to these rather than restating them.

## Phase 6 — Makefile

Root `Makefile` with `.PHONY` targets wrapping the resolved commands, so humans,
agents, and CI share one entry point:

- `check` — format → lint (auto-fix) → type-check.
- `test` — run the suite.
- `secops` — security scan (omit if none).
- `ci` — aggregate gate: `ci: check secops test`. This is what CI runs.

`CLAUDE.md`, `setup`/`prepush`, and the quality/test agents should prefer these
`make` targets over re-spelling raw commands.

## Phase 7 — Hooks (`.claude/`)

Wire hooks in `.claude/settings.json`; place scripts in `.claude/hooks/` with a
`README.md`. Hooks enforce what prompts can't be trusted to (they run on a path the
model can't skip).

- **PostToolUse** notification/audit hook (matcher `Bash`): always append an audit
  line to a local log; **only** post to an external channel if a webhook env var is
  set — silent and safe when unconfigured.
- Optional **PreToolUse** guard hook (matcher `Read|Edit|Write|Grep|Glob`):
  enforce an ignore-list so sensitive paths are never read/written.
- All scripts: executable, no-op gracefully when env vars are absent, never
  hard-fail the tool call.

## Phase 8 — Cross-agent compatibility (Claude Code + Codex)

Single source of truth + a thin pointer:

- `CLAUDE.md` holds all real guidance.
- Create root **`AGENTS.md`** that **defers to `CLAUDE.md` as authoritative** and
  tells other agents to: read `CLAUDE.md` first; preserve the `.claude/` setup
  unless asked to change it; prefer the project's `make`/stack commands; follow
  red-green TDD; never commit unless asked.
- Do **not** duplicate guidance across the two files — `AGENTS.md` points,
  `CLAUDE.md` says. Keep `_specs/`/`_plans/` agent-neutral so either tool drives
  any phase.

## Phase 9 — Wiring and verification

- Ensure `_specs/` and `_plans/` are committed (not git-ignored); transient caches
  are ignored.
- Verify the loop end-to-end with a throwaway slug: run `spec`, confirm a branch +
  spec file; run `plan`, confirm a plan file; then delete the throwaway artifacts.
- Report everything created and remind the user of the `spec → plan → build` loop.

## Design notes (keep these true)

- **Phase gates are the core mechanism.** Status fields (`spec: ready`,
  `plan: approved/complete`) plus the `build` confirmation stop the agent skipping
  to code. Preserve them.
- **Commands are thin; agents are focused; rules are shared.** Don't duplicate
  convention text — link to the rules.
- **Hooks vs prompts.** Anything that *must* happen (audit logging, ignore-list
  enforcement) belongs in a hook, not a prompt.
- **Stack isolation.** Only `CLAUDE.md`, `setup`, the Makefile, and the
  quality/test/build agents carry stack-specific commands.
