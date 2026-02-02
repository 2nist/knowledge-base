# Personal Knowledge Base

> A clean, long-term, agent-friendly personal knowledge system that integrates Google Drive (raw library), GitHub Markdown (canonical knowledge), and VS Code + Copilot (curation interface).

---

## System Architecture

### Three Layers

```
Google Drive (Library)
    ↓ (extract & distill)
VS Code (Curation)
    ↓ (review & promote)
GitHub (Canon)
```

**Google Drive:** Raw documents, PDFs, manuals, specs, books, recordings
- Authoritative storage for source material
- Never modified or imported directly into this repo
- Linked from Markdown pages for reference

**This Repo (GitHub Markdown):** Distilled understanding, processed knowledge
- **canon/** — Stable, trusted, frequently-used knowledge
- **pages/** — Working notes extracted from sources
- **journals/** — Optional session notes (ephemeral, often pruned)

**VS Code + Copilot Agent:** Integration layer
- Read and write Markdown
- Summarize, format, and organize pages
- Flag pages for promotion to canon
- Assist in curation without overstepping

---

## What Belongs Here

✅ **DO create:**
- Markdown summaries of sources (paraphrased and distilled)
- Extracted diagrams, pseudocode, algorithms
- Personal interpretations and connections
- Curated reference lists with brief annotations
- Working notes and learning logs (in `/pages`)
- Session thinking (in `/journals`, temporary)

❌ **DO NOT:**
- Embed or import raw PDFs
- Copy-paste verbatim from sources without attribution
- Store video files or large binaries
- Create pages without linking to their sources
- Commit incomplete thoughts to `/canon`
- Hallucinate facts or references
- Import web pages in bulk

---

## Folder Structure

```
knowledge-base/
├── README.md                 # This file
├── BEST_PRACTICES.md         # Workflows and rules
├── SOURCES.md                # Reference standards
│
├── canon/                    # Stable, trusted knowledge
│   ├── music-theory/
│   │   ├── chord-progression.md
│   │   ├── scales-modes.md
│   │   └── interval-rules.md
│   ├── audio-dsp/
│   │   ├── filters.md
│   │   ├── convolution.md
│   │   └── spectral-analysis.md
│   ├── max-msp/
│   │   ├── dict-operations.md
│   │   ├── message-passing.md
│   │   └── ui-objects.md
│   └── tools-and-workflows/
│       ├── reaper-lua.md
│       ├── git-workflows.md
│       └── agent-collaboration.md
│
├── pages/                    # Working notes (distilled from sources)
│   ├── 2026-02-midi-routing.md
│   ├── 2026-02-reaper-scripting.md
│   └── ...
│
├── journals/                 # Session notes (temporary, often pruned)
│   └── 2026-02-session-log.md
│
└── .gitignore
```

---

## How to Use This Repo

### For Humans: Create → Curate → Promote

1. **Start in Google Drive** — Find or create a source document
2. **Read and understand** — Don't skim; internalize the material
3. **Write a page** in `/pages/` — Distill it into your own words
   - Include source link(s) at the top
   - Use clear headings and examples
   - Keep it concise
4. **Review** — Re-read your summary; improve clarity
5. **When ready:** Move to `/canon/` if this is stable, frequently-used knowledge
6. **Commit** — Push to GitHub with a clear message

### For Agents: Read, Assist, Ask for Judgment

**Allowed:**
- Summarize source material (given text or link)
- Format and organize existing Markdown
- Suggest structure improvements
- Flag pages for promotion with reasoning
- Help with cross-linking

**NOT allowed:**
- Bulk import documents
- Generate facts without sources
- Move pages to canon without human decision
- Create pages just to have content
- Rewrite human-authored content without asking

**Always ask before:**
- Deleting or archiving pages
- Changing folder structure
- Modifying `/canon` pages significantly
- Adding new top-level categories

---

## For Agents: Behavioral Expectations

### Input Example

When asked to summarize a source:

```
Context: User has shared a Google Drive link to a REAPER scripting guide

Objective: Create a working page summarizing key patterns

Constraints:
- Do not copy text verbatim
- Include the source link at the top
- Focus on practical examples
- Organize by concept, not book chapter

Output:
- Filename: pages/2026-02-reaper-scripting-patterns.md
- Content: ~500 words, structured with headings
- Ask before promoting to canon
```

### Your Responsibilities

1. **Preserve Attribution** — Always cite sources
2. **Paraphrase, Don't Copy** — Use your own words
3. **Flag Unknowns** — Mark claims you cannot verify
4. **Ask for Judgment** — Don't auto-promote to canon
5. **Respect Scope** — Stay within the request; don't bulk-import

---

## Multi-Machine Workflow

**Every session:**

1. **Start:** `git pull` (sync latest changes)
2. **Work:** Create or edit pages
3. **Review:** Read your changes carefully
4. **Commit:** `git add . && git commit -m "topic: brief description"`
5. **Push:** `git push` (before switching machines)

**Example commits:**
```
music-theory: add chord voicing patterns
reaper: update scripting best practices
canon: promote midi-routing to stable
journals: session notes 2026-02-02
```

**Conflict avoidance:**
- One `/canon` page per concept
- Use `/pages` for temporary work
- Use `/journals` for thinking, not shared knowledge
- Commit before context-switching machines

---

## Git Rules

**Commit message format:**
```
<category>: <brief description>

Optional longer explanation if needed.

Source: Google Drive link (if applicable)
```

**Categories:**
- `music-theory`, `audio-dsp`, `max-msp`, `reaper-lua`, etc.
- `canon` (promotion or major edits)
- `pages` (new working notes)
- `journals` (session work)
- `refactor` (reorganization, no content change)

**What to commit:**
- New or updated `.md` files
- Folder structure changes
- This README if it changes

**What NOT to commit:**
- PDFs, videos, audio files
- `.DS_Store`, `Thumbs.db`, or editor temp files
- Large binary assets

---

## Promotion to Canon

A page moves from `/pages` to `/canon` when:

1. ✓ It answers a real, recurring question
2. ✓ You've verified the core claims
3. ✓ It's written clearly and completely
4. ✓ You've linked all sources
5. ✓ You reference it often (or expect to)

**Process:**
1. Draft in `/pages/`
2. Use and refine for at least one week
3. Request agent review if helpful
4. Move file to appropriate `/canon/` subfolder
5. Update internal links if needed
6. Commit with message: `canon: promote [topic]`

---

## Maintenance

**Monthly:**
- Scan `/pages/` for outdated or stale notes
- Consider promoting stable pages to `/canon/`
- Archive old `/journals/` entries (or delete)

**Quarterly:**
- Review `/canon/` index for gaps or conflicts
- Update `/SOURCES.md` if new source types appear
- Check links to Google Drive for accuracy

**If this README grows faster than your canon,** you are over-documenting. Keep it minimal.

---

## License

MIT. See LICENSE file.

---

## See Also

- [BEST_PRACTICES.md](BEST_PRACTICES.md) — Detailed workflows and rules
- [SOURCES.md](SOURCES.md) — How to reference external sources
- [Google Drive Library](https://drive.google.com/drive/folders/1dW062VQV_xjY_ikT6uuK_nsjKnFgqRM3) — Raw source documents
