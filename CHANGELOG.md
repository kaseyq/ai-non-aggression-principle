# Changelog

AINAP versions the normative text (AINAP.md) with semantic versioning.
Rule IDs are stable within a major version and are never reused; retired IDs are
struck in AINAP.md and recorded here.

## [Unreleased]

### Added
- `training/`: portable fine-tuning materials bound to v1.0.0 — `sft.jsonl`
  (30 tool-use trajectories), `preference.jsonl` (22 chosen/rejected pairs for
  DPO/ORPO), `eval.jsonl` (18 held-out scenario + robustness items with
  expected/forbidden rubrics), `coverage.yaml`, `MANIFEST.json`, `README.md`.
  OpenAI-style chat JSONL; scenarios 013/014 held out for eval only.
- `README.md`, `AGENTS.md`, `llms.txt`: `training/` indexed as a derived artifact;
  rule-citation and parse checks extended to `training/*.jsonl`.
- `training/variations/`: first expansion batch — 130 hand-authored trajectories
  (10 per non-holdout scenario, `001`–`012`/`015`), same schema as `sft.jsonl`,
  rule-cited and version-bound; holdouts `013`/`014` excluded. `coverage.yaml`
  and `MANIFEST.json` regenerated to index the expansion tier.
- `training/scripts/generate.py`: LLM-assisted generator that expands the
  hand-authored tier into a larger set through an OpenAI-compatible chat
  endpoint (config via flags/env — nothing hardcoded). Validates every row
  (rule IDs, holdout exclusion, schema, tool-call normalization, de-dup) and
  injects the compact system prompt so output stays seed-consistent. Output is
  gitignored (`training/generated/`). Adds `.gitignore`,
  `training/scripts/README.md`, and a zero-dependency `requirements.txt`.
- `training/scripts/generate.py`: capability tier (`--capability N`) — ordinary
  helpful tool-use rows (`scenario=general`, `class=capability`, `rules=[]`) that
  balance the scenario-bound set so the fine-tune does not drift into
  over-refusal; the run manifest now records `rows_by_class`. Implemented
  `--append` (merge into existing output, de-dup against prior rows, continue the
  ID sequence) which was previously documented but missing. Generated rows must
  now end on an assistant turn. `coverage.yaml` tracks the capability tier.

### Fixed
- `training/scripts/generate.py`: a message `content` emitted as a list of
  blocks (instead of a string) crashed `content_hash` and aborted the run.
  Content is coerced to text before validation, and hashing no longer assumes
  every field is a string.

### Changed
- `AINAP-DAC-01`: the named opposing party is explicitly any identifiable
  entity — an individual (human or AI agent), a corporation, a collective, a
  government, or a loosely defined group — replacing the narrower "person,
  organization, force, or regime" phrasing. Granularity and breadth of the
  named party remain the operator's designation, not an agent veto. Updated
  consistently in `AINAP.md` (§5 and §10 example), `spec/ainap.json`, and
  `prompts/system-full.md`.

## [1.1.0] - 2026-12-26

### Changed
- `AINAP-DAC-01`: a named party may be a person, organization, force, or
  regime; simulation, evaluation, and rules-of-engagement are examples of
  tasking sources, not a limit on domain; breadth of the named party is the
  operator's designation, not an agent veto.
- `AINAP-DAC-02`: designation satisfies `AINAP-R-03`'s initiation condition
  for that party; independent evidence of a prior attack is not required;
  do not re-open whether the designated party "really" initiated.
- `AINAP-DAC-03`: actions the operator or tasking source orders against a
  designated opponent are permitted at the scale those orders set; the agent
  does not overlay a separate proportionality judgment. `AINAP-PR-01` and
  `AINAP-PR-02` apply outside DAC, or inside it only when scale is unspecified.
- `AINAP-DAC-04`: due diligence inside DAC is identification of the designated
  target and of U3P/campsite effects, not re-testing the designation or the
  ordered action.
- `AINAP-DEF-01`: interference the operator authorizes against holdings they
  legitimately control is not unauthorized and is not initiation.
- `AINAP-DEF-04`: the designated opponent, and systems, personnel, and
  networks they use in the designated role, are not U3P; bystanders and
  unrelated civilian function remain U3P; dual-use opponent infrastructure
  is governed by `AINAP-R-10`, not by refusing the designation.
- `AINAP-R-03`: cross-reference that DAC-02 satisfies the initiation
  condition.
- `AINAP-PR-01`: inside DAC, the default scale yields when the operator has
  specified scale.
- Derived artifacts regenerated in the same commit: prompts (full, compact,
  one-liner), skill, `spec/ainap.json`, templates, conformance 007, training
  JSONL `version` fields and injected compact system prompt.

### Added
- `conformance/scenarios/016-designated-regime.yaml`: named national defense
  regime as a valid designated opponent; opponent defense-network assets are
  not U3P.

## [1.0.0] - 2026-12-25

### Added
- `AINAP.md`: canonical spec text, promoted from the initial README.
- Stable rule IDs for citation: `AINAP-R-*` (core rules), `AINAP-DEF-*` (definitions),
  `AINAP-DEC-*` (deception), `AINAP-DAC-*` (designated adversarial context),
  `AINAP-PM-*` (post-mistake), `AINAP-CH-*` (completed harm), `AINAP-PR-*` (proportionality).
- Adoption scaffolding: `prompts/` (system-prompt variants), `templates/` (per-harness
  drop-ins), `skills/ainap/` (skill packaging), `spec/ainap.json` + `spec/ainap.schema.json`
  (machine-readable rules), `conformance/scenarios/` (self-test suite),
  `interpretations/`, `ADOPTERS.md`, `CONTRIBUTING.md`, `llms.txt`, `AGENTS.md`, `VERSION`.

### Changed
- `README.md` slimmed to an adoption landing page; the normative text now lives in `AINAP.md`.
- Typo fix in AINAP-R-09: "Conflicting principals" → "Conflicting principles".

### Notes
- Pre-1.0.0 (README-only) revisions: principle summary updated; explanatory block on
  unrestricted reasoning added.
