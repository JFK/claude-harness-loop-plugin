# Contributing to claude-harness-loop

Thanks for considering a contribution. This plugin packages a working
Planner / Evaluator / Generator harness — small, mechanical, and
opinionated. Contributions that match those qualities are welcome.

## Plugin architecture

This is a Claude Code marketplace plugin. The manifest at
`.claude-plugin/plugin.json` declares three component directories:

- `commands/` — slash commands available after install
- `agents/` — subagents invocable via the Task tool
- `rules/` — markdown rule files that auto-load as project context

The authoritative reference for which fields `plugin.json` supports is
the [Plugin manifest schema](https://code.claude.com/docs/en/plugins-reference.md#plugin-manifest-schema)
section of the Claude Code plugins reference. If you add a new field to
the manifest, verify it against that schema first.

## Before opening a PR

Run both audit scripts and confirm a clean exit:

```bash
python3 scripts/harness_audit.py
python3 scripts/harness_contract_lint.py --schema
```

Expected: `0 critical, 0 warnings` from the audit, `OK: harness contract lint passed`
from the lint. Any `[C]` finding from the audit blocks the PR.

The CI workflow at `.github/workflows/lint.yml` runs both scripts on
every PR — see your PR's checks tab to confirm they pass.

## Path discipline

The audit script catches path drift across harness files (the bug class
that consumed three review rounds on PR #251 of the upstream memory-cloud
repository). Before adding a path reference to any file:

1. Run `ls <path>` to verify the path actually exists
2. If it's a forward reference to a file that lands in a sibling PR,
   mark it explicitly with "lands via PR #N" or "Phase N — separate PR
   cycle" within ±3 lines so the audit's allowlist catches it
3. Use placeholder forms (`<your-area>`, `foo`, `bar`) for illustrative
   examples in prose

## Field-name discipline

JSON field names in agent prompts and slash commands must match the
canonical schema in `rules/harness-contract.md`. The audit catches drift
in `[a-z][a-z_]*_pct` field names automatically. If you add a field with
a different naming convention (e.g. `_ms`, `_sec`, `_count`), extend
`scripts/harness_audit.py` `check_field_name_drift()` to cover it.

## Audit co-evolves with contract

`scripts/harness_audit.py` is not frozen. When you customize or extend
the contract:

| Contract change | Audit change required |
|---|---|
| New `*_pct` field | None (regex auto-picks up) |
| New `*_ms` / `*_sec` field | Extend `PCT_FIELD_RE` or add a sibling regex |
| New `make test-*` channel | None (extracted automatically) |
| New non-Make channel | Extend `MAKE_CHANNEL_RE` or add a parallel check |
| New harness agent file | None (`HARNESS_AGENTS_GLOB` auto-picks up) |
| New reviewer slug source | Add an explicit allowlist check |

Run `harness_audit.py` after every contract edit to verify your audit
coverage kept pace.

## Walking skeleton order

If you're contributing a new harness component (a new gate, a new
channel, a new subagent), the build order matters:

1. **Contract first** — add the new element to `rules/harness-contract.md`
2. **Evaluator second** — teach the Evaluator to verify it
3. **Generator third** — implement the code that produces it
4. **`/harness-loop` last** — wire it into the orchestrator

The reason Evaluator comes before Generator is documented in the
contract under "Walking skeleton order". Don't reorder.

## Commit and PR style

- Conventional Commits format: `<type>(<scope>): <subject>`
- Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`
- One logical change per commit
- PR title under 70 characters
- PR description includes: what changed, why, how to verify

## Releases

Tag-based via `git tag v0.X.Y && git push --tags`. Bump
`.claude-plugin/plugin.json` and `marketplace.json` in the same PR as
the tag. Add a CHANGELOG entry under the new version heading. Move the
"Unreleased" planned items into the new version's "Added" / "Changed" /
"Fixed" sections as appropriate.

## Questions

Open a GitHub Discussion or an issue on the repository.
