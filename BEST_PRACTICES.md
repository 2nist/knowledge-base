# Best Practices for Knowledge Curation

> Detailed workflows, rules, and patterns for maintaining a personal knowledge base that remains useful years from now.

---

## Core Pipeline: Library → Pages → Canon

### 1. Discovery (Google Drive)

**Sources arrive as:**
- PDFs, manuals, papers
- Images or screenshots
- Video transcripts
- Web articles (copied or linked)
- Personal notes from reading

**Rule: Store in Google Drive only.** Don't copy files here.

---

### 2. Extraction (Pages Layer)

When you decide a source is worth learning from:

**Create a page in `/pages/`**

Naming convention:
```
YYYY-MM-<short-topic>.md
2026-02-midi-routing.md
2026-02-reaper-scripting.md
2026-01-chord-voicing.md
```

**Page structure:**
```markdown
# Topic Title

**Source:** [Google Drive link] | Book: Author, p. XX | URL: ...

## Summary
2-3 sentences capturing the core idea.

## Key Concepts
- Concept 1: Definition and context
- Concept 2: Definition and context

## Examples
(Code, diagrams, pseudocode, or worked examples)

## Related
- Link to related canon page (if exists)
- Link to related page in /pages

## Notes
Personal observations, connections, or uncertainties.
Mark unknowns with [TODO] or [VERIFY].

## Status
- [ ] Reviewed and verified
- [ ] Ready for canon promotion
- [ ] Needs more sources
```

**Do NOT:**
- Copy-paste verbatim from source
- Create pages without linking sources
- Write pages you haven't fully understood
- Mix multiple unrelated topics

**Why pages instead of direct canon?**
- Gives you time to verify and refine
- Lets agents assist with formatting without committing to canon
- Creates a temporal record (when you learned it)
- Separates "learning" from "stable knowledge"

---

### 3. Curation (Advancement to Canon)

**Conditions for promotion to `/canon/`:**

1. **Tested by use**
   - You've referenced this page 2+ times
   - You've applied the knowledge successfully
   - At least 1 week has passed since creation

2. **Verified claims**
   - All facts traced to sources
   - External dependencies documented
   - Errors or unknowns marked and resolved

3. **Clear structure**
   - Headings are logical
   - Examples work correctly
   - Cross-references are accurate

4. **Minimal scope**
   - One main topic per file
   - Related topics linked, not combined
   - No tangential asides

**Process:**

1. **Review the page**
   ```
   cd pages/
   cat 2026-02-midi-routing.md
   # Read carefully; verify links
   ```

2. **Update the page**
   - Fix any unclear sections
   - Add examples if missing
   - Verify all source links

3. **Decide folder placement**
   ```
   Pages like "midi-routing" → canon/tools-and-workflows/
   Pages like "chord-voicing" → canon/music-theory/
   Pages like "convolution" → canon/audio-dsp/
   ```

4. **Move file**
   ```
   mv pages/2026-02-midi-routing.md canon/tools-and-workflows/midi-routing.md
   ```

5. **Commit promotion**
   ```
   git add .
   git commit -m "canon: promote midi-routing to stable reference"
   git push
   ```

**Canon pages no longer have date prefixes.** They are timeless until they require revision.

---

## Managing Canon

Canon pages should be **stable** and **frequent-access**.

### Editing Canon

Only edit canon when:
- Correcting errors
- Adding clarifying examples
- Updating links
- Major new information

**Process:**
```
1. git pull (sync with other machines)
2. Edit the .md file carefully
3. Test examples/code
4. git commit -m "canon: clarify [topic]" OR "canon: add example [topic]"
5. git push
```

**Notify on major changes:** If you significantly revise a canon page, add a note at the top:

```markdown
# Topic Title

**Last revised:** 2026-02-02 (added DSP example)
```

### Organization Within Canon

By domain:
- `canon/music-theory/` — chord, scale, harmony knowledge
- `canon/audio-dsp/` — DSP algorithms, filters, analysis
- `canon/max-msp/` — Max for Live, Max/MSP patterns
- `canon/tools-and-workflows/` — Git, Reaper, agents, processes

Within each folder, name clearly:
```
canon/music-theory/
├── chord-progression.md
├── scales-modes.md
└── interval-rules.md
```

---

## Working Notes & Journals

### Pages (Working Notes)

Use `/pages/` for:
- Notes *while learning* a source
- Temporary exploration of half-formed ideas
- Quick summaries that aren't ready for canon yet
- Experiments with new knowledge organization

**Lifecycle:**
- Created: `pages/2026-02-topic.md`
- Refined: (iterative editing over days/weeks)
- Promoted: Move to `/canon/` when stable
- Archived: Delete or move to `_archive/` if unused for 3 months

### Journals (Session Thinking)

Use `/journals/` ONLY for:
- Session logs ("Today I learned X, which connects to Y")
- Thinking in progress
- Questions to follow up on
- Transcripts of agent-assisted brainstorming

**Rules:**
- One file per session/day
- Format: `journals/YYYY-MM-DD-session.md` or `journals/YYYY-MM-topic-session.md`
- Journals are **not canonical**; they're thinking
- **Delete or archive old journals liberally** (after extracting useful insights to pages)
- Do NOT reference journals from canon pages

---

## Linking & Cross-References

### Internal Links

Link to other pages using relative paths:

```markdown
See also: [Chord Voicing](../canon/music-theory/chord-voicing.md)
Relates to: [Filter Design](../canon/audio-dsp/filters.md)
From pages: [MIDI Routing Notes](../pages/2026-02-midi-routing.md)
```

### Source Links

**Every page must link back to its source(s):**

```markdown
**Source:** 
- [Google Drive](https://drive.google.com/file/d/.../view)
- Book: "Music Theory for Producers" by XXX, pp. 45-67
- Video: https://www.youtube.com/watch?v=...
```

**Format:**
- Google Drive links: Full share URL
- Books: Author, title, page range
- Web URLs: Minimal URL (no tracking params)
- Video: Platform + brief title

### No Dead Links

**What to do if a source disappears:**
- Archive the Google Drive copy (if possible)
- Update the link in the page to reflect status
- Add a note: `[Source no longer accessible; verified 2026-02-02]`

---

## Multi-Machine Safety

### Always Start with `git pull`

Before editing ANY page:
```bash
cd ~/path/to/knowledge-base
git pull
```

This prevents conflicts when switching between machines.

### Commit Before Context Switch

Before closing VS Code or switching machines:
```bash
git status                    # See what changed
git add .
git commit -m "topic: description"
git push
```

**Example commits:**
```
music-theory: add chord inversion examples
pages: draft on spectral analysis
journals: 2026-02-02 learning session
canon: clarify filter types
refactor: reorganize dsp examples
```

### Conflict Resolution

If `git pull` reports conflicts:
```bash
git status
# Shows conflicting files
# Open in VS Code, resolve manually
git add <resolved-file>
git commit -m "resolve: merge from [other-machine]"
git push
```

---

## Agents: How to Help

### Allowed Assistance

**Summarization**
- Agent reads a Google Drive link
- Creates a draft page in `/pages/`
- Includes source attribution
- Structures with headings and examples

**Formatting**
- Fix Markdown syntax
- Improve readability (better headings, lists)
- Reorganize into clearer structure
- Add missing citations

**Cross-Linking**
- Suggest related pages
- Update See Also sections
- Ensure bidirectional links

**Promotion Review**
- Check compliance with canon standards
- Flag errors or unverified claims
- Suggest refinements before move to canon
- Recommend folder placement

---

### NOT Allowed

❌ **Do NOT:**
- Bulk-import Google Drive folders
- Generate facts without attributed sources
- Move pages to canon without human decision
- Rewrite human-authored content without asking
- Delete or archive pages without approval
- Create pages just to have "complete coverage"
- Assume hallucinated facts are correct

---

### Agent Prompt Template

When asking an agent to help:

```
Context: I'm building a personal knowledge base.
Raw materials are in Google Drive.

Objective: Summarize [topic] from the Google Drive link below

Constraints:
- Paraphrase, don't copy verbatim
- Include source link at the top
- Focus on practical examples
- Format as Markdown with clear headings
- Flag any unverified or unclear claims

Out of scope:
- Bulk importing other documents
- Moving to canon or deleting
- Changing folder structure

Output:
- Filename suggestion: pages/YYYY-MM-<topic>.md
- Full Markdown content ready to paste
- Source attribution
- Any notes or [TODO] flags

Source Link: [Google Drive URL]
```

---

## Versioning & Archiving

### When to Archive

Move a page to an `_archive/` folder when:
- It's outdated and replaced by newer information
- You've extracted its value into canon
- It's no longer useful (but keep for history)

**Command:**
```bash
mkdir -p _archive/pages _archive/journals
mv pages/old-topic.md _archive/pages/
```

**Commit:**
```bash
git add .
git commit -m "archive: move outdated page to historical record"
```

### Keeping Journals Lean

**Quarterly cleanup:**
- Delete journals older than 6 months (unless exceptional)
- Extract key insights to pages before deleting
- Keep one master "index of insights from journals" if helpful

---

## Review Checklist

Before committing any page:

**Accuracy**
- [ ] All sources cited
- [ ] No copy-paste (all paraphrased)
- [ ] Claims are verifiable
- [ ] Links to Google Drive are valid

**Clarity**
- [ ] Headings are clear
- [ ] Examples work
- [ ] Jargon is explained
- [ ] Structure is logical

**Completeness**
- [ ] Related pages linked
- [ ] [TODO] or [VERIFY] flags added for gaps
- [ ] Status section filled in

**Appropriateness**
- [ ] In correct folder (/pages or /canon)
- [ ] Filename is clear
- [ ] Scope is focused (one main topic)

---

## Maintenance Checklist

**Monthly:**
- Review recent `/pages/` for stale content
- Consider promoting stable pages
- Update outdated links in canon

**Quarterly:**
- Clean `/journals/` (delete old, extract insights)
- Scan `/canon/` for missing topics or gaps
- Check all source links for validity

**Annually:**
- Full review of canon structure
- Update BEST_PRACTICES.md if workflow changed
- Archive outdated pages
- Consider reorganizing by new patterns if needed

---

## Examples

### Example: From Discovery to Canon

**Week 1: Discovery**
- Find a REAPER scripting guide in Google Drive
- Read it carefully

**Week 1: Create Page**
- Create `pages/2026-02-reaper-scripting.md`
- Summarize patterns you learned
- Link to Google Drive source
- Mark uncertain sections with [VERIFY]

**Week 2-3: Refine**
- Use the knowledge in a real project
- Update page with practical examples
- Verify claims in [VERIFY] sections
- Improve clarity

**Week 4: Promote**
- Page met all criteria for canon
- Move to `canon/tools-and-workflows/reaper-scripting.md`
- Remove date prefix
- Commit: `canon: promote reaper scripting patterns`

**Future: Maintenance**
- Weeks/months later: Fix incorrect example (minor edit)
- Years later: Add new pattern discovered (canon edit)
- Commit: `canon: add real-time rendering optimization`

---

## When in Doubt

**Is this ready for canon?** NO if:
- You haven't used it yet
- You're not 100% confident in the claims
- You'd need to rewrite it from scratch later

Move it to canon ONLY when:
- You can teach it to someone else
- You've verified the sources
- You know you'll reference it often

---

## Keep It Boring

This system is working if:
- Canon is stable and rarely changes
- Pages naturally graduate to canon
- You delete old journals without guilt
- The structure stays simple
- No special tools required

This system is over-engineered if:
- You spend more time organizing than learning
- Folders keep multiplying
- BEST_PRACTICES.md grows every month
- You use plugins or special workflows

**Boring is good.** Boring is sustainable.
