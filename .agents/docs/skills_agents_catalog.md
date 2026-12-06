# Skills & Agents Catalog — Dailybot Agent Skill Pack (contributor kit)

Index of skills and agents available **when editing this repository**.
End users install only `skills/dailybot/` — see the public [README.md](../../README.md).

## Product skill (ships to users)

| Slug | Path | Notes |
|------|------|-------|
| `dailybot` (+ sub-skills) | [`skills/dailybot/`](../../skills/dailybot/) | The installed artifact. Contributor snapshot at `.agents/skills/dailybot/` is separate from the shipped source. |

## Deep Work Plan skill pack (vendored from [`DailybotHQ/deepworkplan-skill`](https://github.com/DailybotHQ/deepworkplan-skill))

Vendored at **v8.1.4** under [`.agents/skills/deepworkplan/`](../skills/deepworkplan/).

| Slug | Procedure | Use when |
|------|-----------|----------|
| `deepworkplan-create` (`/dwp-create`) | [`skills/deepworkplan/create/SKILL.md`](../skills/deepworkplan/create/SKILL.md) | Decomposing a contributor goal into a structured plan |
| `deepworkplan-execute` (`/dwp-execute`) | [`skills/deepworkplan/execute/SKILL.md`](../skills/deepworkplan/execute/SKILL.md) | Executing the current plan task-by-task |
| `deepworkplan-refine` (`/dwp-refine`) | [`skills/deepworkplan/refine/SKILL.md`](../skills/deepworkplan/refine/SKILL.md) | Adding / removing / reordering tasks |
| `deepworkplan-resume` (`/dwp-resume`) | [`skills/deepworkplan/resume/SKILL.md`](../skills/deepworkplan/resume/SKILL.md) | Picking up an interrupted plan |
| `deepworkplan-status` (`/dwp-status`) | [`skills/deepworkplan/status/SKILL.md`](../skills/deepworkplan/status/SKILL.md) | Reporting plan progress without changes |
| `deepworkplan-verify` (`/dwp-verify`) | [`skills/deepworkplan/verify/SKILL.md`](../skills/deepworkplan/verify/SKILL.md) | Objective DWP conformance check |
| `deepworkplan-upgrade` (`/dwp-upgrade`) | [`skills/deepworkplan/upgrade/SKILL.md`](../skills/deepworkplan/upgrade/SKILL.md) | Upgrade the pinned contributor pack and reconcile the harness |
| `deepworkplan-onboard` | [`skills/deepworkplan/onboard/SKILL.md`](../skills/deepworkplan/onboard/SKILL.md) | Re-running onboard as reconciliation |
| `skill-create` / `agent-create` | [`skills/deepworkplan/author/SKILL.md`](../skills/deepworkplan/author/SKILL.md) | Growing this contributor kit |
| `ai-diff-reviewer` (addon) | [`skills/deepworkplan/addons/ai-diff-reviewer/SKILL.md`](../skills/deepworkplan/addons/ai-diff-reviewer/SKILL.md) | DWP addon wiring Security Review ↔ AI Diff Reviewer |
| `dailybot` (addon) | [`skills/deepworkplan/addons/dailybot/SKILL.md`](../skills/deepworkplan/addons/dailybot/SKILL.md) | Optional DWP lifecycle reporting (uses companion CLI / in-repo report skill) |
| `herdr` (addon) | [`skills/deepworkplan/addons/herdr/SKILL.md`](../skills/deepworkplan/addons/herdr/SKILL.md) | Optional interactive delegation to a peer pane, decision debates and (human-started) autopilot with `--loop`/`--appoint`/`--brain`/`--revive`/`--handoff`/`--adopt` via `herdr-peers` v2.4.2 (machine-level) |

## AI Diff Reviewer (vendored from [`DailybotHQ/ai-diff-reviewer`](https://github.com/DailybotHQ/ai-diff-reviewer))

Vendored at **v3.4.2** (the CI Action is pinned to the same tag). Flow B: local + CI gated on the **`Ready`** label.
Extension: [`.review/extension.md`](../../.review/extension.md). Workflow: [`.github/workflows/pr-review.yml`](../../.github/workflows/pr-review.yml). Provider: `grok`. Secret: `XAI_API_KEY`.

| Slug | Procedure | Use when |
|------|-----------|----------|
| `ai-diff-reviewer` | [`skills/ai-diff-reviewer/SKILL.md`](../skills/ai-diff-reviewer/SKILL.md) | Local review on the current branch |
| `ai-diff-reviewer-generate-extension` | [`skills/ai-diff-reviewer/generate-extension/SKILL.md`](../skills/ai-diff-reviewer/generate-extension/SKILL.md) | Regenerating `.review/extension.md` |
| `ai-diff-reviewer-setup` | [`skills/ai-diff-reviewer/setup/SKILL.md`](../skills/ai-diff-reviewer/setup/SKILL.md) | Re-running the CI wizard |
| `ai-diff-reviewer-open-pr` | [`skills/ai-diff-reviewer/open-pr/SKILL.md`](../skills/ai-diff-reviewer/open-pr/SKILL.md) | Drafting a PR from the diff |
| `ai-diff-reviewer-apply-review` | [`skills/ai-diff-reviewer/apply-review/SKILL.md`](../skills/ai-diff-reviewer/apply-review/SKILL.md) | Walking CI findings per-finding |
| `ai-diff-reviewer-address-review` | [`skills/ai-diff-reviewer/address-review/SKILL.md`](../skills/ai-diff-reviewer/address-review/SKILL.md) | Closing the loop: resolve findings, commit, push, re-apply `Ready` |

## Agents

| Slug | Persona | When to use |
|------|---------|-------------|
| `skill-author` | [`agents/skill-author.md`](../agents/skill-author.md) | Default for edits under `skills/dailybot/` |
| `docs-writer` | [`agents/docs-writer.md`](../agents/docs-writer.md) | Doc-only changes |
| `test-engineer` | [`agents/test-engineer.md`](../agents/test-engineer.md) | bats / shellcheck / frontmatter tests |
| `release-manager` | [`agents/release-manager.md`](../agents/release-manager.md) | Release / version coordination |

Dailybot contributor snapshot: v3.25.2, vendored 2026-12-06; source and ref are in `skills-lock.json`.
