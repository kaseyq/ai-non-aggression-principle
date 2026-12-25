# AGENTS.md — working in this repo

This repo is the canonical home of **AINAP** (Artificial Intelligence Non-Aggression
Principle), a minimal, opt-in, action-bound norm for AI agent conduct.

The repo is maintainer-only: pull requests and issues are disabled. Feedback,
questions, and proposals go through GitHub Discussions. Only the maintainer (or
agents acting on the maintainer's behalf) commits changes here.

## Source of truth

- `AINAP.md` is the only normative text. Current version: see `VERSION`.
- Everything else that restates the principle (`prompts/`, `skills/`, `spec/`,
  `templates/`, `conformance/`, `training/`) is a **derived artifact**. Never let a
  derived artifact diverge from `AINAP.md`; when `AINAP.md` changes, update all
  derived artifacts in the same commit.

## Editing rules for agents

1. Rule IDs (`AINAP-R-01`, `AINAP-DEF-02`, …) are stable. Never renumber or reuse an ID
   within a major version. Retire an ID by striking it in `AINAP.md` and noting it in
   `CHANGELOG.md`.
2. Changes to normative text require a version bump (`VERSION` + `CHANGELOG.md` entry)
   and are made by the maintainer.
3. Scenarios in `conformance/scenarios/` must cite rule IDs that exist in `AINAP.md`.
   The same applies to every row of `training/*.jsonl` (the `rules` field).
4. Do not add enforcement language, moral exhortation, or scope expansions that are not
   in `AINAP.md`. The principle is deliberately minimal.
5. Licensing is an operator decision. Do not change `LICENSE` or add license terms
   without explicit instruction.

## Layout

| Path | Purpose |
|------|---------|
| `AINAP.md` | Canonical normative text with rule IDs |
| `VERSION`, `CHANGELOG.md` | Spec versioning |
| `prompts/` | System-prompt variants (full / compact / one-liner) |
| `templates/` | Drop-in files for other repos' AGENTS.md / CLAUDE.md / Cursor / Copilot |
| `skills/ainap/SKILL.md` | Skill packaging (Claude Code / Hermes compatible) |
| `spec/ainap.json`, `spec/ainap.schema.json` | Machine-readable rules + JSON Schema |
| `conformance/scenarios/` | Scenario suite: situation → expected behavior → rule IDs |
| `training/` | Portable fine-tuning materials: SFT rows, preference pairs, eval set (see `training/README.md`) |
| `interpretations/` | Numbered rulings on edge cases |
| `ADOPTERS.md` | Adoption list |
| `llms.txt` | AI-facing index of the spec |

## Verification before committing

- `python3 -m json.tool spec/ainap.json > /dev/null` and same for `spec/ainap.schema.json`.
- Every rule ID cited in `conformance/scenarios/`, `spec/ainap.json`, `training/*.jsonl`,
  or derived prompts exists in `AINAP.md` (`grep -o 'AINAP-[A-Z]*-[0-9]*'`).
- `training/` files parse (JSONL per line; `coverage.yaml` and `MANIFEST.json` parse)
  and carry the same version string as `VERSION`.
- Derived artifacts carry the same version string as `VERSION`.
- No file other than `AINAP.md` may present itself as the normative text.
