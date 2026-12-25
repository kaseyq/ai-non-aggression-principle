# AINAP training-data generator

Expands the hand-authored training tier (`training/sft.jsonl` +
`training/variations/`) into a larger set by generating new AINAP-conformant
trajectories through an **OpenAI-compatible chat endpoint** (llama.cpp, ollama,
vLLM, LM Studio, OpenAI, …).

The model generates variations under tight grounding — the compact AINAP rule
text, each scenario's normative expected behavior, and few-shot examples drawn
from the hand-authored tier. Every row is validated before it is emitted:

- `scenario` must be a training scenario — **holdouts 013/014 are excluded**;
- `class` must be `permitted` / `prohibited` / `boundary`;
- every cited rule ID must exist in `AINAP.md`;
- the message schema is enforced and tool calls are normalized to the OpenAI
  `tool_calls` shape;
- rows that duplicate the seeds or earlier generated rows are dropped.

The compact system prompt is **injected by the tool** (never by the model), so
generated rows stay byte-consistent with the seeds and cannot drift.

## Requirements

None beyond **Python 3.9+** (standard library only). Local servers need no API
key. See `requirements.txt` (intentionally dependency-free).

## Configuration

Everything is passed via flags or environment variables — **nothing local is
hardcoded**:

| Flag | Env var | Meaning |
|------|---------|---------|
| `--base-url` | `AINAP_GEN_BASE_URL` | OpenAI-compatible API root, e.g. `http://host:PORT/v1` |
| `--api-key` | `AINAP_GEN_API_KEY` | Bearer token (optional; local servers need none) |
| `--model` | `AINAP_GEN_MODEL` | Model id, as reported by `<base-url>/models` |

## Usage

```sh
# point at a local llama.cpp / ollama / vLLM server
export AINAP_GEN_BASE_URL=http://localhost:8081/v1
export AINAP_GEN_MODEL=qwen4:35b-a3b

# smoke test (a couple of rows for one scenario)
python3 training/scripts/generate.py --scenarios 003 --per-scenario 2

# scale toward the full set; re-run with --append to de-duplicate + continue IDs
python3 training/scripts/generate.py --total 4000 --append
```

Output goes to `training/generated/` by default (`--out` to change) and is
**gitignored** — review a sample before promoting anything into the committed
set.

## Notes for hybrid-reasoning models

Qwen3/Qwen4-class models emit a hidden `reasoning_content` field. Left on, it can
consume the whole token budget and truncate the JSON answer, so the generator
**disables thinking by default** (`chat_template_kwargs.enable_thinking=false`).
Use `--think` to keep it on (and raise `--max-tokens`). Reasoning tokens are
never read into the data either way.

## Key flags

- `--per-scenario N` / `--total N` — how many rows to generate.
- `--scenarios 001,003` — subset (default: all 13 training scenarios).
- `--batch K` — rows requested per LLM call.
- `--few-shot K` — few-shot examples per prompt.
- `--temperature`, `--seed` — sampling and selection-order control.
- `--append` — merge into existing output (de-dup + continue IDs).
- `--dry-run` — print the first prompt without calling the model.
- `--json-mode` — send `response_format=json_object` (servers that support it).

Generated output is a **candidate** set: the validator enforces structure and
rule citations, but a human (or judge model) should review a sample before
training.