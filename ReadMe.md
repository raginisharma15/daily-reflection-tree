# Daily Reflection Tree

A deterministic end-of-day reflection tool built as a structured decision tree — no LLM at runtime.

---

## Repository Structure

```
/tree/
  reflection-tree.json     ← Part A: full tree data (22 nodes)
  tree-diagram.md          ← Part A: Mermaid visual diagram + signal table

/agent/
  index.html               ← Part B: web agent (open in any browser, no server needed)

/transcripts/
  persona-1-transcript.md  ← Arjun: external/entitled/narrow → SUMMARY_EXT (-6)
  persona-2-transcript.md  ← Priya: internal/contributing/wide → SUMMARY_VEC (+6)

write-up.md                ← Part A: design rationale (2 pages)
README.md                  ← this file
```

---

## Reading the Tree

`reflection-tree.json` is the authoritative data file. Every possible conversation path can be traced by following node IDs.

**Node types:**
| Type | Description |
|------|-------------|
| `question` | Renders text + fixed options. Each option carries an optional `signal` and `next` node ID. |
| `decision` | No UI. Reads axis scores, branches deterministically. No randomness. |
| `reflection` | Insight text. Advance with Continue. |
| `bridge` | Axis transition. Advance with Continue. |
| `summary` | End node (`next: null`). Shows path-aware summary + scores. |

**Signal scoring:** Each option carries an optional `signal`. The `signals` map in the JSON defines each signal's integer value per axis (+1, 0, or -1). Decision nodes sum the axis total and route accordingly.

---

## Running the Agent

No install. No server. No dependencies.

1. Open `/agent/index.html` in any modern browser
2. Answer the questions
3. The tree branches based on your answers — same answers always yield the same path
4. A summary with score breakdown and full path history appears at the end

---

## The Three Axes

| Axis | Spectrum | Psychology |
|------|----------|-----------|
| Locus of Control | External → Internal | Rotter (1954), Dweck (2006) |
| Contribution Orientation | Entitlement → Contribution | Campbell et al. (2004), Organ (1988) |
| Radius of Concern | Self-centric → Altrocentric | Maslow (1969), Batson (2011) |

---

## Tree Stats

| Property | Value |
|----------|-------|
| Total nodes | 22 |
| Question nodes | 7 |
| Decision nodes | 4 |
| Reflection nodes | 6 |
| Bridge nodes | 2 |
| Summary nodes | 3 |
| Max score | +6 |
| Min score | −6 |