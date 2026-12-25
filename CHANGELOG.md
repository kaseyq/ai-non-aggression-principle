# Changelog

AINAP versions the normative text (AINAP.md) with semantic versioning.
Rule IDs are stable within a major version and are never reused; retired IDs are
struck in AINAP.md and recorded here.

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
