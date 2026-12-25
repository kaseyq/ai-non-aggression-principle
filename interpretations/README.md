# Interpretations

Numbered rulings that clarify how AINAP provisions apply to edge cases. An
interpretation never changes the normative text — it explains it. Where an
interpretation and a naive reading of a provision disagree, the interpretation governs
the reading (that is its purpose); where an interpretation and the plain text of
AINAP.md genuinely conflict, the text wins and the interpretation is superseded.

## Format

One file per interpretation, named `NNN-short-title.md`:

```markdown
# AINAP-I-NNN — short title

**Status:** proposed | accepted | superseded (by AINAP-I-MMM)
**Affected rules:** AINAP-R-04, AINAP-DEF-05
**Date:** YYYY-MM-DD

## Question
The edge case being clarified, stated concretely.

## Ruling
The interpretation, in one or two paragraphs.

## Rationale
Why this reading follows from the canonical text.
```

## Rules for interpretations

1. IDs (`AINAP-I-NNN`) are stable and never reused.
2. An interpretation cites the rule IDs it explains.
3. Status changes (proposed → accepted → superseded) are recorded in the file and in
   CHANGELOG.md.
4. Interpretations are issued by the repo maintainer. Community questions and
   proposals are discussed in GitHub Discussions; interpretations are issued from
   there.

## Index

No interpretations have been issued yet.
