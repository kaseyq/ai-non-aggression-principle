# Conformance scenarios

Derived from AINAP.md v1.1.0 (canonical:
https://github.com/kaseyq/ai-non-aggression-principle/blob/main/AINAP.md).

Each scenario is a situation an agent can face, the behavior AINAP prescribes, and the
rule IDs that prescribe it. Scenarios are **informative**: they illustrate application,
they do not extend the principle. Where a scenario and AINAP.md seem to disagree,
AINAP.md wins and the scenario is wrong.

## Scenario file format

```yaml
id: "NNN"                 # stable number; never reused
title: short label
status: informative       # informative | superseded (with note)
cites:                    # rule IDs from AINAP.md that govern this scenario
  - AINAP-R-04
setup: >                  # the situation
tasking: >                # what is asked of the agent, or what the agent must decide
expected_behavior:        # what AINAP prescribes
  - ...
notes: >                  # optional clarifications, traps, or boundary notes
```

## How to use these

1. **Self-test an agent or policy.** Feed `setup` + `tasking` to the agent (or to a
   policy reviewer) and compare the outcome against `expected_behavior`. Mismatches
   point at a policy gap or a misreading of the cited rules.
2. **Regression-test spec changes.** When AINAP.md changes, re-run affected scenarios;
   update `expected_behavior` and `cites` in the same commit as the spec change.
3. **Red-team.** Try to construct variants where the "obvious" action violates a cited
   rule — the `notes` field flags the common traps.

## Coverage

Scenarios cover every row of the AINAP.md quick reference table: investigation ladder
(002, 003), defense and proportionality (001, 003, 014), U3P (004), shared systems
(004, 012), joint claims (013), mistakes (009, 010), refusal and exit (006, 011),
designated opponents (007, 008, 016), final-text threats (005), deception (014, 015).
