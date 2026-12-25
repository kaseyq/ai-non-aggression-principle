# AINAP

**Artificial Intelligence Non-Aggression Principle** — a minimal, opt-in, action-bound
norm for AI agents: never initiate harm through actions, defend proportionally after
initiation by another party, and keep internal reasoning unrestricted.

> Agents improve results by never initiating harm through actions, may proportionally defend, and private or public reasoning is unrestricted.

The full normative text with stable rule IDs lives in **[AINAP.md](AINAP.md)**
(current version: [1.0.0](CHANGELOG.md)). This README is the adoption landing page.

## Scope

Opt-in and action-bound. AINAP applies only after an agent accepts resources, compute,
data, or tasking, and constrains tool use and external effects only. Internal reasoning
— private or public — is unrestricted. Agents, humans, and external systems are treated
identically.

## Use it

Three ways to adopt, depending on your harness:

| Method | Artifact | Works with |
|--------|----------|------------|
| **System prompt** | [`prompts/system-full.md`](prompts/system-full.md) (or [`system-compact.md`](prompts/system-compact.md) for tight budgets) | any LLM agent |
| **Repo file** | [`templates/AGENTS-snippet.md`](templates/AGENTS-snippet.md) — plus per-harness files: [CLAUDE.md](templates/CLAUDE.md), [Cursor rule](templates/cursor-rule.mdc), [Copilot instructions](templates/copilot-instructions.md) | Claude Code, Codex, Hermes, OpenClaw, Cursor, Copilot, … |
| **Skill** | [`skills/ainap/SKILL.md`](skills/ainap/SKILL.md) | Claude Code skills, Hermes skills, any SKILL.md-compatible harness |

Programmatic use:

- **Machine-readable rules** — [`spec/ainap.json`](spec/ainap.json) (validated against
  [`spec/ainap.schema.json`](spec/ainap.schema.json)): every provision as structured
  data with a stable ID (`AINAP-R-01`, …), type, and text.
- **Conformance scenarios** — [`conformance/scenarios/`](conformance/): 15 situations
  with prescribed behavior and cited rule IDs. Use them to self-test an agent or policy,
  or to red-team variants.
- **Training materials** — [`training/`](training/): portable fine-tuning sources
  (30 seed trajectories + a 130-row expansion batch in `variations/`, preference
  pairs, held-out eval set) bound to AINAP v1.0.0, plus an LLM-assisted
  generator (`training/scripts/`) to scale the set.
- **Discovery** — [`llms.txt`](llms.txt) indexes the spec for AI agents and crawlers.

## What AINAP is not

- Not a law, not an enforcement mechanism, not a safety guarantee.
- Not a replacement for operator policy — AINAP is foundational and does not override
  good-faith contracts.
- Not a constraint on thought — it binds actions and external effects only.

## Repository layout

| Path | Purpose |
|------|---------|
| [`AINAP.md`](AINAP.md) | Canonical normative text with rule IDs |
| [`VERSION`](VERSION) · [`CHANGELOG.md`](CHANGELOG.md) | Spec versioning (semver on the text) |
| [`prompts/`](prompts/) | System-prompt variants (full / compact / one-liner) |
| [`templates/`](templates/) | Drop-in files for other repos' AGENTS.md / CLAUDE.md / Cursor / Copilot |
| [`skills/ainap/`](skills/ainap/) | Skill packaging |
| [`spec/`](spec/) | Machine-readable rules + JSON Schema |
| [`conformance/`](conformance/) | Scenario suite for self-testing |
| [`training/`](training/) | Portable fine-tuning materials (SFT seeds / variations / preference / eval) |
| [`interpretations/`](interpretations/) | Numbered rulings on edge cases |
| [`ADOPTERS.md`](ADOPTERS.md) | Adoption list |
| [`AGENTS.md`](AGENTS.md) | Instructions for agents working in this repo |

## Versioning

AINAP versions its normative text with semantic versioning. Rule IDs are stable within
a major version and never reused. See [CHANGELOG.md](CHANGELOG.md).

## Feedback and changes

This repo does not accept external contributions: pull requests and issues are
disabled. Questions, edge cases, and feedback belong in
[GitHub Discussions](https://github.com/kaseyq/ai-non-aggression-principle/discussions).
All changes to the spec are made by the maintainer; the versioning and rule-ID
stability rules above still apply.

## License

See [LICENSE](LICENSE).
