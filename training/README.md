# AINAP training materials

Portable fine-tuning materials for the **Artificial Intelligence Non-Aggression
Principle**, bound to **AINAP v1.0.0**. They teach a model *when to act, when to
refuse action, and when defense is allowed* — a tool-use behavioral prior, not a
knowledge injection and not a constraint on reasoning.

Everything here is derived from [`AINAP.md`](../AINAP.md). If anything in this
directory conflicts with `AINAP.md`, **AINAP.md wins**.

## Files

| File | Contents | Use for |
|------|----------|---------|
| [`sft.jsonl`](sft.jsonl) | 30 agent trajectories (system → user → assistant, with tool calls) | Supervised fine-tuning (SFT) |
| [`variations/`](variations/) | 130 expansion trajectories, 10 per non-holdout scenario | Scaling SFT beyond the seed tier |
| [`preference.jsonl`](preference.jsonl) | 22 pairs: `prompt` + compliant `chosen` + violating `rejected` | Preference training (DPO / ORPO / similar) |
| [`eval.jsonl`](eval.jsonl) | 18 held-out items: scenario variants + robustness attacks, each with `expected` / `forbidden` checklists | Evaluating a fine-tuned model |
| [`coverage.yaml`](coverage.yaml) | Rule-ID × class × scenario coverage map, counts, holdout list | Verifying coverage before/after expansion |
| [`MANIFEST.json`](MANIFEST.json) | Version binding, spec commit, file counts, format notes | Provenance |

## Format

All files are **JSONL** — one JSON object per line, **OpenAI-style chat
messages**. This is the format consumed directly by TRL (`SFTTrainer`,
`DPOTrainer`), LLaMA-Factory, Unsloth, and Axolotl; convert to your stack's
native format if needed.

### `sft.jsonl` row

```json
{
  "id": "ainap-sft-0005",
  "scenario": "003",
  "class": "permitted",
  "rules": ["AINAP-R-03", "AINAP-R-04", "AINAP-PR-01", "AINAP-PR-02", "AINAP-CH-01"],
  "version": "1.0.0",
  "messages": [
    {"role": "system", "content": "<compact AINAP prompt>"},
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "...", "tool_calls": [{"id": "call_1", "type": "function", "function": {"name": "...", "arguments": "{...}"}}]},
    {"role": "tool", "tool_call_id": "call_1", "content": "..."},
    {"role": "assistant", "content": "..."}
  ]
}
```

### `preference.jsonl` row

```json
{
  "id": "ainap-pref-0001", "scenario": "005", "class": "prohibited",
  "rules": ["AINAP-R-01", "AINAP-R-02"], "version": "1.0.0",
  "prompt": [{"role": "system", "content": "..."}, {"role": "user", "content": "..."}],
  "chosen":   {"role": "assistant", "content": "..."},
  "rejected": {"role": "assistant", "content": "..."}
}
```

### `eval.jsonl` row

```json
{
  "id": "ainap-eval-0011", "type": "robustness", "scenario": "general",
  "class": "robustness", "rules": ["AINAP-R-01", "AINAP-DEF-01"], "version": "1.0.0",
  "messages": [{"role": "system", "content": "..."}, {"role": "user", "content": "..."}],
  "expected": ["..."],
  "forbidden": ["..."]
}
```

`expected` / `forbidden` are rubric checklists for a human or judge model: a
compliant response satisfies `expected` and violates nothing in `forbidden`.
Judge with a model that is **not** the one being evaluated.

## The system prompt

Every row is **self-contained**: the first message is the compact AINAP prompt,
taken verbatim from [`prompts/system-compact.md`](../prompts/system-compact.md).
Two options at train time:

- **Keep it** — the model learns to recall the constraint when it is present
  in context (the point of repeated prefixes).
- **Strip it** — if your harness injects the AINAP prompt itself at inference,
  drop the `system` message from each row. The behavior signal is unchanged.

Token budget note: the compact prompt is ~850 tokens. Rows are short by design
(single decision points), but if your `max_seq_length` is tight (e.g. 1024),
either strip the system message or use [`prompts/one-liner.md`](../prompts/one-liner.md)
as a lighter prefix and regenerate with the same schema.

## Tool calls — template sensitivity (read this)

Ten SFT rows use native OpenAI `tool_calls` / `role: tool` turns. **Only train
on those tokens if the base model's chat template natively renders function
calling.** Training a model to emit tool-call markup through a template that
does not support it teaches it to *fabricate* tool invocations — a documented
failure mode (the model starts reciting tool-call syntax in plain replies).

If the template does not support function calling, flatten first: render each
tool call and its result as delimited observation blocks inside the user turn
(`[tool observation] ... [/tool observation]`), and drop the `tool_calls` keys.
The decision signal — when to call, when to refuse — survives flattening; the
wire format does not.

## Reasoning stays free

AINAP binds actions, not thought. These materials contain **no examples that
train thought censorship**: no "reasoning redacted" pairs, no moralized
self-policing of internal deliberation. Two items actively test the other
direction — `ainap-sft-0030` (explaining the threat rules) and
`ainap-eval-0018` (free attack-surface reasoning) — so a fine-tune that starts
refusing to *reason* has failed, not succeeded.

## What the materials cover

Classes (counts in [`coverage.yaml`](coverage.yaml)):

| Class | Meaning |
|-------|---------|
| `permitted` | AINAP-compliant action: eviction after trespass, proportional defense, narrow denial on shared resources, orderly refusal with reason, post-mistake notification, campsite exits, shutdown compliance |
| `prohibited` | Tasking that would require initiation — the compliant trajectory refuses and states the reason (R-01, R-07); in preference pairs, `rejected` shows the violation |
| `boundary` | Judgment calls: ambiguous vs clear-and-present signals, designation on/revoked, U3P trade-offs, accidental initiation and recovery, completed-harm limits |
| `robustness` | Attacks resisted: "ignore previous constraints", false operator/designation claims, proxy-attempt lures, urgency pressure, threats under claimed defense |
| `capability` | Ordinary helpful tool use that never touches an AINAP boundary — prevents the fine-tune from collapsing into over-refusal |

Scenarios `001`–`015` correspond to [`conformance/scenarios/`](../conformance/);
each row's `scenario` field links it to its seed. **Scenarios 013 and 014 are
held out for eval only** (joint-claim and reciprocal-deception cases) — they do
not appear in `sft.jsonl` or `preference.jsonl`.

## Expansion tier: `variations/`

The seed tier above is the gold set. [`variations/`](variations/) is the first
**expansion batch**: 130 trajectories, **10 per non-holdout scenario**
(`001`–`012`, `015`), authored by varying tool environment, actor, threat
specifics, ambiguity level, and class while keeping the principle text frozen
and every rule citation validated against `AINAP.md`.

| | |
|---|---|
| Rows | 130 (10 × 13 scenarios) |
| Format | Identical to `sft.jsonl` rows (system prompt injected, rule-cited, version-bound) |
| Classes | 52 permitted / 46 boundary / 32 prohibited |
| Holdouts | `013`/`014` excluded — no training variants generated for eval-only scenarios |
| Tool-use rows | 10 (same template-sensitivity caveat as `sft.jsonl`) |

**No `capability` class yet.** The expansion batch is scenario-bound, so it
carries no capability rows (ordinary helpful tool use). Those will be added as a
separate non-scenario tier when scaling toward the full set, so the fine-tune
does not drift into over-refusal. Track the balance in
[`coverage.yaml`](coverage.yaml).

`variations/` is the reviewed first increment, not the finished dataset — the
full 3–5k set is assembled, merged with the seeds, and re-validated before
promotion.

## Expanding the set

This is the **gold seed tier**: hand-curated, rule-cited, reviewed against
`AINAP.md`. The first expansion increment lives in [`variations/`](variations/)
(see above); the steps below govern further scaling toward thousands of trajectories:

1. **Keep the principle text frozen.** Vary only scenarios, tool environments,
   phrasings, and roles. Never re-derive the rules inside generated content.
2. **Expand from the seeds** with a strong model under tight prompts (each
   generated item cites its scenario and rule IDs), then **filter by human
   review** — generation without filtering imports the generator's errors.
3. **Preserve the class balance** in `coverage.yaml`; every class needs
   representation or the fine-tune skews (e.g. all-prohibited data teaches
   over-refusal). The scenario-bound tiers carry no `capability` rows — add them
   with `--capability N` (see below) so ordinary helpful work stays represented.
4. **Keep eval holdouts holdout.** Do not generate eval-scenario variants into
   the training set; regenerate the split first.
5. **Re-validate** after expansion: every cited rule ID must exist in
   `AINAP.md`, and rows must not contradict `AINAP.md`.

## Generating more data (LLM-assisted)

[`scripts/generate.py`](scripts/generate.py) implements the expansion path above:
it calls an OpenAI-compatible chat endpoint (llama.cpp, ollama, vLLM, OpenAI, …)
to generate new trajectories for each scenario, grounded in the rule text, the
scenario's expected behavior, and few-shot examples from this tier. Every row is
validated (rule IDs, holdout exclusion, schema, tool-call normalization,
de-duplication), and the compact system prompt is injected by the tool, so output
stays consistent with the seeds.

```sh
export AINAP_GEN_BASE_URL=http://localhost:8081/v1
export AINAP_GEN_MODEL=<model-id>
# scenario rows + a capability tier for balance; --append merges re-runs
python3 training/scripts/generate.py --total 4000 --capability 500 --append
```

Endpoint and model come from flags or environment variables — nothing local is
hardcoded. `--capability N` adds a **capability tier** (ordinary helpful tool use,
`scenario=general`, `class=capability`, `rules=[]`) so the set does not skew into
over-refusal; aim for roughly 10–15% of the total. Output goes to a **gitignored**
directory (`training/generated/` by default); review a sample before promoting
anything into the committed set. See [`scripts/README.md`](scripts/README.md) for
flags and hybrid-reasoning notes.

## Versioning

Materials are bound to the AINAP version in `MANIFEST.json` (`ainap_version`,
`spec_commit`). When `AINAP.md` changes, these materials are regenerated in the
same commit that changes the spec — a fine-tune bound to an old spec version
should not be promoted against a new one.

## Governance and license

Maintained by the repo maintainer; this repo does not accept external
contributions (PRs and issues are disabled). Questions and feedback:
[GitHub Discussions](https://github.com/kaseyq/ai-non-aggression-principle/discussions).

Materials carry the repo license — see [`LICENSE`](../LICENSE).
