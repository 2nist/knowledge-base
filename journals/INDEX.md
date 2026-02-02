# Session Journals Index

This folder contains ephemeral session notes and thinking-in-progress.

Journals are intentionally temporary. Delete old journals liberally after extracting key insights to `/pages/`.

## Purpose

- Record learning progress and questions
- Capture agent-assisted brainstorming
- Connect new ideas to existing knowledge
- Temporary thinking space (not canonical)

## Rules

- One file per session or day
- Format: `YYYY-MM-DD-topic.md` or `YYYY-MM-topic-session.md`
- Delete or archive journals older than 6 months
- DO NOT reference journals from canon pages
- Extract useful insights to pages before deleting

## Do NOT Store Here

❌ Canonical knowledge (→ use `/pages/` or `/canon/`)
❌ Long-term references (→ use `/pages/` or `/canon/`)
❌ Archive-worthy content (→ move to `/pages/` when stable)

## When to Create a Journal Entry

✅ Recording a learning session
✅ Brainstorming connections between concepts
✅ Capturing questions to investigate
✅ Working through an idea with an agent's help
✅ Session summary before extracting to pages

## Example

```markdown
# 2026-02-02 DSP and MIDI Integration Session

## Questions
- How do I map MIDI CC values to filter cutoff?
- What's the relationship between note velocity and amplitude?

## Insights
- MIDI CC (0–127) maps to continuous parameters
- Exponential mapping for musical relevance (more info needed)

## Connections
- Relates to chord voicing (controlling which notes)
- Also affects audio DSP (filter control)

## Follow-up
- [ ] Create page on MIDI-to-DSP mapping
- [ ] Verify exponential scaling formula
- [ ] Ask agent to help structure
```

Then, later in the week:
- Extract key insights to `/pages/2026-02-midi-dsp-mapping.md`
- Verify the formula
- Delete this journal entry

---

## Maintenance

**Monthly:** Review journals, extract insights, delete old entries
**Quarterly:** Aggressive cleanup; archive anything older than 6 months
