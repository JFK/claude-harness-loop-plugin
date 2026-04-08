# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned for v0.2.0

- **Phase 4 Generator agent** — the missing piece of the walking skeleton.
  Lands once it stabilizes in the upstream memory-cloud source repository.
- `USAGE.md` — deeper recipes beyond the Quick start in README
- `README.ja.md` and `USAGE.ja.md` — Japanese translations
- `harness-audit.py` — extended checks: reviewer slug verification against
  installed plugin registry, slash-command-name drift detection,
  memory type namespace collision check
- Optional CI workflow that installs the plugin into a throwaway directory
  and verifies `/harness-loop` and `/harness-audit` register

## [0.1.0] — unreleased

Initial release. Six of seven harness phases ship; Phase 4 Generator
follows in v0.2.0.

### Added

- **Phase 1 — Contract schema** (`rules/harness-contract.md`)
  - Top-level contract JSON schema
  - Channel enum with 9 values (6 Make-backed + 3 non-Make)
  - Area detection rules
  - Evaluator verdict schema with anti-softening rules
  - Promotion test (3 questions)
  - Run record schema
  - Memory type namespace (`harness-contract`, `harness-run`, `harness-test-result`, `harness-decision`)
  - Forbidden patterns section
- **Phase 2 — Planner agent** (`agents/harness-planner.md`)
  - Reads a GitHub issue, recalls past related work, detects affected areas
  - Emits a frozen contract JSON to `~/.cache/claude-harness-loop/runs/<run-id>/contract.json`
  - Mandatory recall queries A/B/C/D for past contracts, troubleshooting, decisions, run records
  - Gate dispatch table with c-suite + phd-panel reviewer slugs
- **Phase 3 — Evaluator agent** (`agents/harness-evaluator.md`)
  - Reads frozen contracts, groups contracts by channel, runs each channel once per iteration
  - Per-contract pass/fail derived from `evidence_target` matching against channel output
  - Promotion test re-scoring with canonical recall API shape
  - Anti-softening rule explicitly enforced in Forbidden patterns
- **Phase 5 — `/harness-loop` slash command** (`commands/harness-loop.md`)
  - Top-level orchestrator with phases A–G plus pre-flight and persist
  - Park-and-resume support via `--resume <run_id>`
  - `--dry-run` flag for testing before Phase 4 Generator ships
  - Four budget breakers (max_iterations, max_input_tokens, 5h%, context%)
  - Run record persistence on every outcome (`merged` / `failed` / `aborted` / `escalated`)
- **Phase 6 — Static lint** (`scripts/harness_contract_lint.py`)
  - Pure-stdlib JSON block validator for the contract schema doc
  - Per-run contract conformance check (required fields, channel enum, gate shape, run_id format)
  - Two modes: `--schema` (default), `--contract <path>`
- **Phase 7 — Meta-consistency audit** (`scripts/harness_audit.py` + `commands/harness-audit.md`)
  - Path drift detection across all harness files
  - Channel enum vs Makefile target verification
  - Field-name drift detection (catches the `five_hour_pct` bug class)
  - `recall()` API shape verification
  - Outputs `[C]/[W]/[I]` findings with exit 1 on critical
- **Issue template** (`templates/harness-ready.yml`) — GitHub issue form for
  authoring harness-ready issues with shell-verifiable acceptance criteria

### Dependencies

- **Kagura Memory Cloud** MCP server (self-host from
  [`kagura-ai/memory-cloud`](https://github.com/kagura-ai/memory-cloud))
  — required for `recall` / `remember` calls
- **kagura-memory** Claude Code plugin (ships from the same repo) —
  required for `/kagura-memory:remember` slash command used by `/harness-loop`
- **claude-c-suite-plugin**
  ([`JFK/claude-c-suite-plugin`](https://github.com/JFK/claude-c-suite-plugin))
  — required for gate1 / gate2 CxO reviewers
- **claude-phd-panel-plugin**
  ([`JFK/claude-phd-panel-plugin`](https://github.com/JFK/claude-phd-panel-plugin))
  — required for gate1 / gate2 PhD reviewers

### Known limitations

- **Phase 4 Generator is not shipped** in v0.1.0. `/harness-loop` will
  escalate to the user when it tries to spawn the Generator subagent
  unless `--dry-run` is set. Use `--dry-run` to validate the rest of
  the loop until Phase 4 lands.
- The shipped `rules/harness-contract.md` and `agents/harness-planner.md`
  hardcode memory-cloud's repo layout (`backend/src/api/`,
  `backend/alembic/`, `frontend/`, etc.). Every project must
  customize these files before running the harness. See the
  "Customizing the contract for your project" section of the README.
