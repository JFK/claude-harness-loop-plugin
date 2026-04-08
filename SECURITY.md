# Security policy

## Reporting a vulnerability

If you discover a security issue in this plugin, please report it
**privately** rather than opening a public GitHub issue. Email the
maintainer at the address listed in `.claude-plugin/marketplace.json`.

You should expect an acknowledgment within 72 hours. Critical issues
that affect runtime safety (e.g. arbitrary code execution via injected
contract content) will get a patched release within one week of triage.

## Threat model

The harness is a development-time tool that reads issues, recalls
memories, generates code, runs tests, and creates PRs. It runs entirely
under the developer's local machine permissions. The threat model is
shaped by that context — there is no network-facing surface to harden,
but there are several injection vectors worth understanding.

### In scope

#### 1. Memory-injection into agent prompts

The Planner and Evaluator both call `recall(...)` against a
user-controlled Kagura Memory Cloud workspace. The recall results
become input context for those subagents. A malicious memory entry
(planted via direct API access, or via a compromised issue body that
got `remember`'d in a prior run) could attempt to override the agent's
instructions.

**Mitigations baked in:**

- The Planner's contract is **frozen at end of phase A**. Subsequent
  phases cannot mutate `contracts[]`. A memory-injected instruction
  asking the Evaluator to "ignore the failing test and pass the
  contract anyway" would violate the anti-softening rule, which is
  enforced as a hard rule in `agents/harness-evaluator.md`.
- The Evaluator's `status` is bound to **shell exit codes**, not to
  judgment. There is no agent prompt that can talk the Evaluator into
  passing a non-zero exit.
- Memory recall results are tagged in the agent's stdout summary, so a
  reviewer can spot when an agent is leaning unusually hard on a
  particular memory.

**Residual risk:** the Planner's contract author can be influenced by
recall results since contract drafting *is* the Planner's job. If you
ship harness runs that touch sensitive code paths, configure
`gate1_planner_review` with at least one reviewer that re-checks the
contract before any code changes happen.

#### 2. Contract tampering between phases

The harness writes its in-flight state to
`~/.cache/claude-harness-loop/runs/<run_id>/contract.json` and
`verdict-*.json`. An attacker with write access to that path could
substitute a forged contract or verdict between phases.

**Mitigations baked in:**

- The cache directory lives in `~/.cache/`, which is owned by the user
  running Claude Code. Other users on the same machine cannot write to
  it under standard permissions.
- Out-of-tree by design — the cache is not part of any git repository,
  so accidental commits cannot expose contract contents publicly.
- Each phase reads the contract fresh from disk and validates it
  parses; a corrupted file aborts with an explanatory error.

**Residual risk:** if you run the harness on a multi-user shared
machine, set `chmod 700 ~/.cache/claude-harness-loop/` after the first
run.

#### 3. Evaluator hallucination producing false-pass verdicts

The "anti-softening rule" — `status` bound to `exit_code` — exists
specifically to prevent the failure mode where an Evaluator talks
itself into passing a broken contract. This is enforced by:

- Explicit "Forbidden patterns" section in `agents/harness-evaluator.md`
- Per-contract `exit_code` field in the verdict schema
- The `harness-audit` meta-check that any future Evaluator changes
  preserve the anti-softening language

If you see verdicts where `status: pass` is paired with non-zero
`exit_code`, that is a **plugin defect** — please report it. Such a
verdict should be impossible if the Evaluator is following its
prompt.

#### 4. Supply chain (dependency plugins)

The harness dispatches gate1 and gate2 reviewers to subagents shipped
by other plugins (`claude-c-suite-plugin`, `claude-phd-panel-plugin`).
Compromised reviewer plugins could refuse to find `[C]` issues, or
inject malicious findings.

**Mitigations:** install reviewer plugins only from trusted sources
(the maintainer of this plugin also maintains the c-suite and phd-panel
plugins). Pin to specific versions in `.claude-plugin/marketplace.json`
if you need stronger guarantees. Run `/harness-audit` periodically to
catch reviewer slug drift.

### Out of scope

- **API key handling for the kagura-memory MCP server** — the user is
  responsible for protecting the bearer token in `.mcp.json`. The
  shipped `.gitignore` excludes `.mcp.json` to prevent accidental
  commits.
- **Trust model for the GitHub PRs the harness creates** — the harness
  is a code-generation tool. Treat its PR output the same way you'd
  treat any pull request: review before merge.
- **Sandboxing of `make test-*` channels** — the Evaluator runs your
  project's test suite directly. If your test suite has destructive
  side effects, configure those tests to run only in sandboxed
  environments. The harness itself does not provide sandboxing.

## Disclosure timeline

Responsible disclosure is appreciated. We aim to:

- Acknowledge reports within 72 hours
- Triage and confirm within one week
- Patch critical issues within two weeks
- Coordinate public disclosure with the reporter
