# Prompt variants

Derived artifacts of [`AINAP.md`](../AINAP.md) v1.0.0. Not normative themselves —
if they diverge from AINAP.md, AINAP.md wins and the prompt file is wrong.

| File | Use when |
|------|----------|
| `system-full.md` | You can afford the full text in the system prompt; you want citable rule IDs in the model's context. |
| `system-compact.md` | Tight context budget, or you want the rules as an operational checklist rather than a document. |
| `one-liner.md` | Footers, signatures, system-prompt appendices, or a single binding sentence. |

Adoption guidance: inject the block as-is (between the BEGIN/END markers) into the
agent's system prompt or highest-priority instruction block. AINAP is opt-in and
action-bound: it binds once the agent accepts resources, compute, data, or tasking,
and constrains actions and external effects only — never internal reasoning.
