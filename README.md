# claude-harness-loop

A **Planner / Evaluator / Generator** harness for Claude Code. Drives
development end-to-end from a GitHub issue through a frozen contract,
gated review, and PR creation — with memory-backed recall so the harness
compounds value across runs.

> **Status**: v0.1.0 — Phases 1, 2, 3, 5, 6, 7 shipped. Phase 4 Generator
> lands in a separate cycle. Suitable for pilot use on low-stakes issues
> today; treat it as a sharp tool.

## What it does

You create a GitHub issue with verifiable acceptance criteria. You run:

```
/harness-loop <issue-number>
```

The harness then:

1. **Plans** — the Planner subagent reads the issue, recalls past related
   work from Kagura Memory Cloud, detects affected code areas, and emits a
   frozen JSON contract with per-criterion verification channels
2. **Gate 1** — dispatches CxO / PhD reviewers from the `claude-c-suite`
   and `claude-phd-panel` plugins against the contract. `[C]` findings
   loop back to the Planner for a re-plan.
3. **Generates** — the Generator subagent (Phase 4, landing separately)
   implements the changes
4. **Evaluates** — the Evaluator subagent runs each contract's channel
   (`make test-*`, Playwright MCP, live MCP tool calls, or `/self-review`),
   binds pass/fail to real exit codes, and writes a verdict. If any
   contract fails, the Generator is recalled for another iteration.
5. **Gate 2** — pre-PR review with another round of CxO reviewers
6. **PR** — creates the PR with `Closes #N`
7. **Gate 3** — release audit, only for release PRs
8. **Persists** — writes a run record to memory so future Planners can
   recall it

The "why" of the design — **Evaluator before Generator**, gates outside
the inner loop, exit-code-bound pass/fail — is in
`rules/harness-contract.md`.

## Dependencies

This plugin has **three hard dependencies** that must be installed and
configured before `/harness-loop` will work. The setup order matters —
each dependency below is assumed by the next.

### 1. Kagura Memory Cloud (required) — two parts

Memory is a **hard dependency** for the harness. The Planner calls
`recall` to find past related work. The Evaluator runs the promotion
test against prior troubleshooting memories. `/harness-loop` persists a
run record via `/kagura-memory:remember` on every outcome so future
Planners can see what failed and why. Without memory, the harness
degenerates into a one-shot code generator with no compounding value.

You need **both** a running MCP server **and** the kagura-memory Claude
Code plugin. They ship from the same repository.

#### 1a. Run a Kagura Memory Cloud MCP server

Self-host from
[`kagura-ai/memory-cloud`](https://github.com/kagura-ai/memory-cloud).
The README there has Docker Compose instructions. You will end up with
a running MCP server (default: `http://localhost:8080`) and an API key
scoped to a workspace.

Copy `.mcp.json.example` to `.mcp.json` in your project root and fill
in your workspace URL and bearer token:

```bash
cp .mcp.json.example .mcp.json
# edit .mcp.json — replace YOUR_WORKSPACE_ID and YOUR_KAGURA_API_KEY
```

After Claude Code reloads, `mcp__kagura-memory__recall` and
`mcp__kagura-memory__remember` should be available as tools. The
Planner and Evaluator call these tools directly.

#### 1b. Install the kagura-memory Claude Code plugin

The `/kagura-memory:*` slash commands are **not** part of the MCP
server — they are a separate Claude Code plugin that ships from the
same `kagura-ai/memory-cloud` repository. `/harness-loop` calls
`/kagura-memory:remember` for its run-record persistence step, so the
plugin must be installed alongside the MCP server:

```bash
/plugin marketplace add kagura-ai/memory-cloud
/plugin install kagura-memory
```

After install, these commands become available:

| Command | Used by |
|---|---|
| `/kagura-memory:recall` | Manual recall during debugging |
| `/kagura-memory:remember` | **Called by `/harness-loop` for run records** |
| `/kagura-memory:session-start` | Resume workflow on new sessions |
| `/kagura-memory:session-summary` | Save end-of-session state |
| `/kagura-memory:guide` | Usage help for the memory stack |
| `/kagura-memory:smoke-test` | Verify MCP connectivity after setup |

Verify setup by running `/kagura-memory:smoke-test` once after
installing both 1a and 1b — it runs a full round-trip and tells you
exactly which step failed if something is wrong.

### 2. Reviewer plugins for gate1 / gate2 (required)

**What they provide**: the CxO and PhD reviewer subagents that the
harness dispatches at phase boundaries. Without them, `gate1_planner_review`
and `gate2_pre_pr_review` have no one to call — the harness will either
skip the gates (if they are marked `enabled: false` in the contract) or
fail at the dispatch step.

**Install**:

```bash
# Executive team perspectives (CEO, CTO, PM, CSO, CDO, CAIO, ...)
/plugin marketplace add JFK/claude-c-suite-plugin
/plugin install claude-c-suite

# PhD-level technical reviews (database, distributed systems, PL, ...)
/plugin marketplace add JFK/claude-phd-panel-plugin
/plugin install claude-phd-panel
```

The harness contract's default gate dispatch table uses slugs like
`claude-c-suite:cto`, `claude-c-suite:cso`, and `claude-phd-panel:db`.
Both plugins are authored by the same maintainer as this one — gate
dispatch will "just work" once both are installed.

### 3. Claude Code harness tooling (this plugin)

```bash
/plugin marketplace add JFK/claude-harness-loop-plugin
/plugin install claude-harness-loop
```

After install, you get:

- `/harness-loop <issue>` — the top-level orchestrator command
- `/harness-audit` — meta-consistency check for harness files
- `harness-planner` — subagent invoked by `/harness-loop`
- `harness-evaluator` — subagent invoked by `/harness-loop`
- `rules/harness-contract.md` — authoritative schema, auto-loaded
- `templates/harness-ready.yml` — GitHub issue form template (copy into
  your project's `.github/ISSUE_TEMPLATE/`)

### Dependency graph

```
claude-harness-loop (this plugin)
├── requires: kagura-memory MCP server  (for recall/remember)
├── requires: kagura-memory plugin       (for /kagura-memory:remember slash command)
├── requires: claude-c-suite-plugin     (for gate1/gate2 CxO reviewers)
└── requires: claude-phd-panel-plugin   (for gate1/gate2 PhD reviewers)
```

## Writing harness-ready issues

The harness can only run against issues whose acceptance criteria are
**shell-verifiable**. A criterion like "the API feels secure" is not
verifiable; "POST /contexts returns 403 for cross-workspace
`context_id`" is. The Planner walks the issue's checkbox list and turns
each `- [ ]` into one contract entry. Criteria that cannot be bound to
a shell command (with an exit code) are silently dropped, which means
the Evaluator has nothing to verify and the run is meaningless.

**Recommended: ship a harness-ready issue template in your project.**
The plugin includes `templates/harness-ready.yml` — a ready-to-copy
GitHub issue form. Install it once per project:

```bash
mkdir -p .github/ISSUE_TEMPLATE
cp ~/path/to/claude-harness-loop-plugin/templates/harness-ready.yml \
   .github/ISSUE_TEMPLATE/harness-ready.yml
# edit the area dropdown options to match your project's code layout
```

Then create harness-bound issues via:

```bash
gh issue create --template harness-ready.yml
```

**What makes a criterion verifiable:**

- References concrete endpoints, file paths, commands, or output strings
- Answerable by running a shell command and checking exit code
- No subjective language (`works nicely`, `feels right`, `looks good`)
- Each criterion maps cleanly to one contract channel

**Skip the harness** for issues that are pure design exploration,
brainstorming, or meta-work that cannot be verified by a test. Use
plain `/issue-start` or manual work for those.

## Customizing the contract for your project

The shipped `rules/harness-contract.md` encodes the memory-cloud
reference layout as a working example. **Every project that uses this
plugin must customize the contract before running the harness.** A
mis-customized contract produces silently wrong verdicts — the
Evaluator runs the wrong Makefile targets, the Planner assigns the
wrong areas, and gate1/gate2 dispatches to the wrong reviewers. None
of these failures are loud; they just produce useless runs.

**Checklist — edit each of these to match your project before first
run:**

1. **Source areas** (in `rules/harness-contract.md` under "Project
   assumptions") — replace `backend/src/api/`, `backend/alembic/`, etc.
   with your project's top-level code directories. Every path here must
   resolve via `ls` from your project root.
2. **Channel enum → Evaluator invocation** — each `make test-*` row in
   the Channel enum table must correspond to a real target in your
   project's `Makefile`. If your project uses `pytest` directly, `npm
   test`, or `cargo test`, rewrite the invocation column. If you have
   no Makefile, create one with minimal targets that wrap your existing
   test commands.
3. **Area detection rules** — the path → area map drives how the
   Planner infers `areas[]` from `git diff`. Mis-mapping produces wrong
   gate dispatch. Verify each row against your repo layout.
4. **Gate dispatch table** (in `agents/harness-planner.md`, not the
   contract) — the `claude-c-suite:*` / `claude-phd-panel:*` slugs
   should match the roles you actually want reviewing your code. Remove
   rows for roles that don't apply to your stack.
5. **Memory context name** (in the contract's "Project assumptions"
   section) — replace `kagura-dev` with your project's own context
   name. Create the context in Kagura Memory Cloud first, then
   reference it here.

**Verify after editing:**

```bash
python3 scripts/harness_audit.py
```

Expected: `0 critical, 0 warnings`. Any `[C]` finding tells you exactly
which path or field you broke and where.

## Quick start (after dependencies are installed and contract is customized)

1. **Triage with `/claude-c-suite:pm`** — see [Upstream workflow](#upstream-workflow--deciding-what-to-run-through-the-harness) below.
   Pick an issue worth investing a harness run in.
2. **Author the issue** using your customized `harness-ready.yml`
   template. Verifiable acceptance criteria, one per checkbox.
3. **Run the harness**:

   ```
   /harness-loop 234
   ```

4. **Watch phase transitions** — the command prints timing per phase:
   Plan → gate1 → (Generator → Evaluator)\* → Quality → gate2 → PR → gate3?
5. **If a gate returns `[C]`** — the harness loops back to the right
   phase automatically. Max 2 reviewers per gate; only `[C]` findings
   trigger loop-back. `[W]` and `[I]` findings are recorded but
   non-blocking.
6. **Park-and-resume** — if context fills up, the harness resets under
   the same `run_id`. To manually resume after an interruption:

   ```
   /harness-loop 234 --resume hr-20260408-001
   ```

## Upstream workflow — deciding what to run through the harness

Before running `/harness-loop` on a specific issue, use the c-suite
planning commands to decide which issues deserve the harness effort:

- **`/claude-c-suite:pm`** — milestone triage and issue prioritization.
  Run this at the start of a release cycle to cluster issues by
  milestone and pick the ones worth investing a harness run in.
- **`/claude-c-suite:ceo`** — meta-triage when the need is unclear.
  Auto-dispatches to the relevant CxO and returns a prioritized action
  list.

The harness is a heavy-weight tool: each run spawns multiple subagents,
dispatches gated reviewers, runs your test suite, and writes a
persistent run record. Reserve it for issues where verifiable
acceptance criteria matter and the cost of a broken outcome is
non-trivial. For exploratory or small fixes, plain `/issue-start` is
often the right call.

A simple decision rule: **if the issue can't be expressed as a checkbox
list of shell-verifiable criteria, the harness will reject it (or
worse, accept it and produce noise). Don't force-fit it — use a
different workflow.**

## Long-running workflows — the memory cycle

The harness is designed to run across multi-day workflows, not just
single conversations. The full cycle:

```
    session-start  →  loop  →  session-summary  →  /clear  →  session-start
        ↑                                                         │
        └─────────────────────────────────────────────────────────┘
```

1. **`/kagura-memory:session-start`** — at the beginning of any new
   Claude Code session, restore context from the last session's
   summary. The command pulls recent work state, current branch
   status, and any blockers from memory.
2. **`/harness-loop <issue>`** (and other work) — do actual development.
   The harness's own `recall` and `remember` calls happen
   transparently throughout this phase.
3. **`/kagura-memory:session-summary`** — **before `/clear`**, save
   what was learned, decided, and what the next session should pick
   up. Treat the summary as a letter to your future self, not a log.
4. **`/clear`** — flush the context window when approaching the
   5-hour budget or the context-pct breaker
   (`clear_if_context_pct_above: 75` in the contract default budget).
5. Back to **`/kagura-memory:session-start`** with a fresh context.

**Load-bearing rule**: `summary` before `clear`. `/clear` is
destructive. Skipping the summary step loses everything the session
learned — the next `session-start` will recall the *previous*
session's summary, not this one.

The harness's park-and-resume support ties into this cycle: the
`run_id` is preserved in `~/.cache/claude-harness-loop/runs/` across
context resets, so you can `/harness-loop <issue> --resume <run_id>`
after a clear and continue the same run with the same iteration
counter and verdict history.

## Commands

| Command | Description |
|---|---|
| `/harness-loop <issue>` | Run one full harness pass for a GitHub issue |
| `/harness-loop <issue> --dry-run` | Stop after Phase A (Plan) — useful before Phase 4 ships |
| `/harness-loop <issue> --resume <run_id>` | Restore cached state and continue |
| `/harness-audit` | Meta-consistency check across harness files |

## Subagents

| Agent | Role |
|---|---|
| `harness-planner` | Reads an issue, recalls past work, emits a frozen contract |
| `harness-evaluator` | Runs contract channels, binds verdicts to exit codes, runs the promotion test |
| `harness-generator` | **Phase 4 — lands in a separate PR cycle, not in v0.1.0** |

## Walking skeleton order

The harness ships in this order on purpose: **Planner → Evaluator →
Generator**. The Evaluator lands **before** the Generator because the
"anti-softening rule" is the load-bearing property of the whole system —
if the Evaluator's pass/fail logic is weak, every downstream run silently
degrades. Shipping the Evaluator first lets you smoke-test that logic
against hand-crafted contracts and known-bad implementations before
wiring up automated code generation.

This decision is preserved in `rules/harness-contract.md`.

## Contract schema

Every harness run writes a JSON contract to
`~/.cache/claude-harness-loop/runs/hr-YYYYMMDD-NNN/contract.json`
(out-of-tree by design — state survives reboots so park-and-resume works).

The contract declares:

- `contracts[]` — per-acceptance-criterion entries with `id`, `statement`,
  `channel` (from a fixed enum), `evidence_target`, and `promotion_candidate`
- `gates` — `gate1_planner_review`, `gate2_pre_pr_review`,
  `gate3_release_audit`, each with `{enabled, reviewers}` uniform shape
- `budget` — `max_iterations`, `max_input_tokens_per_run`,
  `abort_if_five_hour_pct_above`, `clear_if_context_pct_above`

Full schema in `rules/harness-contract.md`. Read it before authoring
complex contracts — there are several load-bearing rules
(anti-softening, channel enum, promotion test) that are easy to
accidentally violate. See [Customizing the contract for your project](#customizing-the-contract-for-your-project)
above for the per-project customization checklist.

## Memory type namespace

The harness uses a dedicated `harness-*` memory type namespace that
does not collide with general-purpose memory types:

| Type | Written by | When | Importance |
|---|---|---|---|
| `harness-contract` | `/harness-loop` on completion | End of run | 0.8 |
| `harness-run` | `/harness-loop` on completion | Every outcome | 0.7 |
| `harness-test-result` | Evaluator | Per-iteration verdict (when reusable) | 0.5 |
| `harness-decision` | Generator | `[W]` warnings dismissed | 0.7 |

Plus `type=troubleshooting` (importance 0.9) is **reused, not
redefined** — the existing convention so the Planner's prior-bug
recall naturally finds harness-discovered bugs alongside human-authored
ones.

The Planner's recall queries filter on these types in one step:

```python
recall(
  context_id="<your-context-name>",
  query="<issue title + symptoms>",
  filters={"type": "harness-contract"},
  k=5
)
```

This is why the harness needs a memory backend that supports typed
recall with one-step filters — see [Why Kagura Memory Cloud
specifically?](#why-kagura-memory-cloud-specifically) below.

## Release workflow

For release PRs (issues labeled `release:*`), the harness enables
`gate3_release_audit` with `claude-c-suite:audit` as the default
reviewer. The flow:

1. **`/claude-c-suite:pm`** — cluster issues into the release milestone.
   This decides what's in the release.
2. **`/harness-loop <issue>`** — run for each issue in the milestone.
   Each produces its own PR with its own run record.
3. **`/harness-audit`** — run before tagging to verify the harness
   files themselves are consistent. This is maintenance, not per-PR.
4. **Release PR** — for the actual release PR, gate3 fires
   automatically. The audit reviewer checks the cumulative diff
   against release-readiness criteria.

**Monthly maintenance**: run `/harness-audit` on the first of the
month as a scheduled check, independent of any specific release. Drift
accumulates even without code changes if dependency plugins or
referenced paths move. The audit catches this before it becomes
a real bug.

## Extending the harness — build order and discipline

If you extend the shipped harness — add a new channel, a new agent, a
new gate reviewer, a new budget breaker — the order and discipline
matter.

**Walking skeleton order** — when building new harness components,
ship them in this order:

1. **Contract first** — update `rules/harness-contract.md` with the
   new field/channel/gate. The contract is the shared language; every
   other file reads from it.
2. **Evaluator second** — update the Evaluator (or write a new one) to
   handle the new contract element. Do this *before* the Generator.
   The anti-softening rule is load-bearing: if the Evaluator's
   pass/fail logic is weak for your new element, every downstream run
   silently degrades.
3. **Generator third** — only now implement the code that produces the
   thing the Evaluator is going to verify.
4. **`/harness-loop` last** — wire the new agent or gate into the
   orchestrator.

The reason Evaluator comes before Generator is documented in the
contract. Don't second-guess it.

**Path discipline** — before writing any path into a harness file
(agent prompt, contract, slash command), run `ls <path>` to verify it
exists. Memory of the repo layout goes stale. The author of this
plugin lost three PR review rounds to path drift on a single PR
because of this. `harness_audit.py` catches path drift after the fact,
but preventing it in the first place is faster.

**Audit co-evolves with contract** — `scripts/harness_audit.py`
hardcodes expectations about what the harness looks like (the
field-name regex `[a-z][a-z_]*_pct`, the set of harness file globs,
the Channel enum extraction pattern). **If you customize the contract,
you probably need to update the audit too.** Specifically:

| Contract change | Audit change required |
|---|---|
| New `*_pct` field | None (regex auto-picks up) |
| New `*_ms` / `*_sec` field | Extend `PCT_FIELD_RE` or add a sibling regex |
| New `make test-*` channel | None (extracted automatically) |
| New non-Make channel | Extend `MAKE_CHANNEL_RE` or add a parallel check |
| New agent file under `harness-*.md` | None (`HARNESS_AGENTS_GLOB` auto-picks up) |
| New reviewer slug source | Add an explicit allowlist check |

Run `harness_audit.py` after every contract edit. The script's own
output tells you whether the check coverage kept pace with your
changes.

## Static lint and meta audit

Two scripts ship alongside the slash commands. They are complementary,
not overlapping.

- **`scripts/harness_contract_lint.py`** — validates that example JSON
  blocks in `rules/harness-contract.md` parse, and validates that a
  given per-run `contract.json` conforms to the schema. Single-file
  scope.

  ```bash
  python3 scripts/harness_contract_lint.py --schema
  python3 scripts/harness_contract_lint.py --contract path/to/contract.json
  ```

- **`scripts/harness_audit.py`** — cross-file meta-consistency audit.
  Catches path drift (referenced paths that don't exist), field-name
  drift (identifiers that aren't in the canonical schema), Channel
  enum vs Makefile mismatches, and `recall()` API shape violations.
  Outputs `[C]/[W]/[I]` findings and exits 1 if any `[C]`. Multi-file
  scope.

  ```bash
  python3 scripts/harness_audit.py
  python3 scripts/harness_audit.py --verbose   # also show [I] info
  ```

Both scripts are pure stdlib Python — no third-party dependencies.

**Important**: as noted in [Extending the harness](#extending-the-harness--build-order-and-discipline)
above, `harness_audit.py` is **not frozen**. When you customize the
contract, you may need to extend the audit checks to cover your new
fields. The audit is a coupled artifact, not a fire-and-forget script.

## Why Kagura Memory Cloud specifically?

The harness is designed around the assumption that **every run feeds
future runs**. The Planner recalls past contracts for similar issues.
The Evaluator runs the promotion test against past troubleshooting
memories. The run record is written on every outcome so future
Planners can see what failed and why.

This compounding effect requires a memory backend that supports:

- **Typed memories** with a `harness-*` type namespace
  (`harness-contract`, `harness-run`, `harness-test-result`,
  `harness-decision`) that recall can filter on in one step
- **Semantic recall** with context-scoped queries and tag filters
- **Persistent workspace state** that survives across Claude Code
  sessions, context resets, and machine reboots

Kagura Memory Cloud provides all three. You can self-host it from
[`kagura-ai/memory-cloud`](https://github.com/kagura-ai/memory-cloud) —
it's a FastAPI + Postgres + pgvector stack with a Claude Code MCP
integration. Other memory backends can work if they expose the same
`recall` / `remember` MCP tool shape, but the harness was designed and
tested against Kagura Memory Cloud specifically.

## Development

Contributions welcome. See [CONTRIBUTING.md](./CONTRIBUTING.md) for the
full guide. Key constraints:

- **Pure stdlib for scripts** — no third-party Python deps
- **Slash commands and agents are plain Markdown** with YAML frontmatter
- **Path references must resolve** — `harness_audit.py` enforces this
  in CI
- **Field names must match the canonical schema** — same audit catches
  drift
- **Audit co-evolves with contract** — see Extending the harness above

Run the full lint + audit before any PR:

```bash
python3 scripts/harness_contract_lint.py --schema
python3 scripts/harness_audit.py
```

The CI workflow at `.github/workflows/lint.yml` runs both scripts on
every PR — see your PR's checks tab to confirm they pass.

## License

MIT. See [LICENSE](./LICENSE).

## See also

- [`JFK/claude-c-suite-plugin`](https://github.com/JFK/claude-c-suite-plugin)
  — gate1 / gate2 CxO reviewer plugin (required dependency)
- [`JFK/claude-phd-panel-plugin`](https://github.com/JFK/claude-phd-panel-plugin)
  — gate1 / gate2 PhD reviewer plugin (required dependency)
- [`kagura-ai/memory-cloud`](https://github.com/kagura-ai/memory-cloud)
  — Kagura Memory Cloud, the memory backend (required dependency)
- [Plugin manifest schema](https://code.claude.com/docs/en/plugins-reference.md#plugin-manifest-schema)
  — official Claude Code reference for `plugin.json` fields
