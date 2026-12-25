# Contributing to AINAP

AINAP is versioned normative text. Changes to the principle itself are deliberate and
rare; most useful contributions are clarifications, scenarios, and interpretations.

## What can change, and how

| Change | Version impact | Process |
|--------|---------------|---------|
| Typo / formatting, no meaning change | patch | PR directly |
| New conformance scenario (illustrates existing rules) | none | PR citing rule IDs |
| New interpretation (explains existing rules) | none | Issue first → discussion → PR in `interpretations/` |
| Change to normative text (AINAP.md) | minor or major | Issue first → discussion → version bump → PR |

Normative changes (renaming or rewording a provision that changes its meaning, adding
or removing a rule, changing scope) require:

1. An issue describing the change and why the current text is wrong or insufficient.
2. A version bump in `VERSION` and an entry in `CHANGELOG.md`.
3. Updates to **all derived artifacts in the same PR**: `prompts/`, `skills/ainap/`,
   `spec/ainap.json`, `templates/`, and any affected `conformance/scenarios/`.
4. Rule ID stability: never renumber or reuse an ID within a major version. A removed
   rule's ID is struck in AINAP.md and recorded as retired in CHANGELOG.md.

## Derived-artifact discipline

`AINAP.md` is the only normative file. If a derived artifact (`prompts/`, `skills/`,
`spec/`, `templates/`) diverges from it, the artifact is wrong. When you touch
`AINAP.md`, grep for the old wording across the repo and update every occurrence.

## Conformance scenarios

- One file per scenario in `conformance/scenarios/`, numbered, never reused.
- `cites` must reference rule IDs that exist in AINAP.md.
- Scenarios are informative — they must not extend or contract the principle.

## Issues and PRs

Use the templates in `.github/`. Questions about how AINAP applies to a case belong in
an issue (they may become interpretations); bugs in a scenario's expected behavior are
scenario-bug issues.
