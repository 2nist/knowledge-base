# Source Attribution & Reference Standards

> How to cite, link, and credit the sources that inform your knowledge base pages.

---

## Principle

**Every page in this knowledge base traces back to a source.**

Not all knowledge is original. Most of what we learn comes from books, documentation, videos, conversations, or other work. This page establishes how we acknowledge and organize those sources.

---

## Google Drive as Primary Library

### Why Google Drive?

All raw source documents live in a shared **[Google Drive folder](https://drive.google.com/drive/folders/1dW062VQV_xjY_ikT6uuK_nsjKnFgqRM3):**

- **Centralized:** One location for PDFs, manuals, books, transcripts
- **Linked:** Pages in this repo reference back to Drive
- **Persistent:** Files don't disappear when websites change
- **Organized:** Folders match the structure of canon domains

### Never Import Files

```
❌ DO NOT: Copy PDFs into this repo
✅ DO: Link to the file in Google Drive
```

This keeps the repo lightweight and respects copyright/file size limits.

---

## Source Reference Format

### At the Top of Every Page

```markdown
# Topic Title

**source**
- [REAPER Scripting Guide](https://drive.google.com/file/d/...) (PDF)
- Book: "Music Production Fundamentals" by Author Name, pp. 45-67, 2020
- Video: https://www.youtube.com/watch?v=...
- Course: "Max for Live Mastery" by Instructor, 2024
- Personal notes: Interview with expert, Feb 2026
```

### Google Drive Links

**Format:**
```
https://drive.google.com/file/d/<FILE_ID>/view
```

**How to get the link:**
1. Right-click file in Google Drive
2. Share → Copy link
3. Check permissions (Viewer access minimum)

**In Markdown:**
```markdown
[File Name](https://drive.google.com/file/d/1234567890/view)
```

### Books

**Format:**
```
Author Name, "Book Title", Edition, Year, pp. XX–YY
```

**Examples:**
```
- David Huron, "Music Expectancy by the Listening Brain", MIT Press, 2006
- Allen Gersho & Robert M. Gray, "Vector Quantization and Signal Compression", Kluwer, 1992, pp. 101–150
```

### Videos

**Format:**
```
Platform: "Title" by Creator/Channel, accessed YYYY-MM-DD, URL
```

**Examples:**
```
- YouTube: "REAPER Scripting Basics" by X Raym, accessed 2026-02-02, https://www.youtube.com/watch?v=...
- Vimeo: "Spectral Analysis Deep Dive" by Signal Processing Academy, 2024, https://vimeo.com/...
```

### Websites & Articles

**Format:**
```
Website: "Article Title", accessed YYYY-MM-DD, <minimal URL>
```

**Examples:**
```
- Guthrie Lowe Blog: "VOICINGS IN CONTEMPORARY JAZZ", accessed 2026-02-02, https://guththrie.com/voicing-jazz
- REAPER Documentation: "EEL2 Language Reference", https://www.reaper.fm/sdk/eel2/eel2.php
```

**Note:** Avoid tracking parameters (`?utm_source=...`). Use the canonical link.

### Courses & Tutorials

**Format:**
```
Platform, "Course Title", Instructor, Year, URL (if available)
```

**Examples:**
```
- Udemy, "Max for Live Complete Masterclass", by Ableton Trainer, 2023, https://www.udemy.com/course/...
- Coursera, "Digital Signal Processing", MIT OpenCourseWare, 2024, https://ocw.mit.edu/...
```

### Personal Sources

**Format:**
```
Personal: mode, source, date
```

**Examples:**
```
- Personal: Conversation with Max Mueller (synthesis engineer, Ableton), 2026-02-02
- Personal: Workshop notes, "Max for Live Architecture Patterns", Dave Hill, 2025-11-15
- Personal: Recording transcription, "Drum Synthesis Q&A", Rich Ames, 2026-01-20
```

---

## When Sources Disappear

### If a Link Dies

**In your page, update the citation:**

```markdown
[ORIGINAL] Book: "Topic by Author", 2020, pp. 45–60

[STATUS] Source moved or deleted 2026-02-15
[ARCHIVE] Stored in Google Drive: [Link to archived version]
```

**Add context:**
```markdown
*Note: The original online article was archived on 2026-02-02 
before the source was removed. See Google Drive link above.*
```

### Archiving Ephemeral Sources

**For web articles or videos that might disappear:**
1. Save a copy to Google Drive (PDF, screenshot, transcript)
2. Link to both the original AND your archive
3. Note the date you archived it

```markdown
Original: https://example.com/article (accessed 2026-02-02, archived as PDF)
Archive: [Google Drive Link]
```

---

## Avoiding Plagiarism & Respecting Attribution

### Paraphrase, Don't Copy

✅ **Good:**
> The fundamental frequency of a plucked string depends on its length, tension, and mass per unit length.
> See [source].

❌ **Bad:**
> "The fundamental frequency of a plucked string is dependent upon the length of the string, its tension, and its mass per unit length." — [Just copied from source]

---

### When You Must Quote

Use block quotes sparingly; always cite:

```markdown
> Original quoted text from the source material.
>
> — Author Name, *Book Title*, p. XX
```

Or:

```markdown
> "Exact quote from source."
> 
> [Source: Book by Author, pp. XX]
```

### Building on Others' Work

If an idea is clearly derivative:

```markdown
## Filtered Impulse Response

Based on [Source: "Digital Filtering" by Smith, 1997], 
the impulse response of a Butterworth filter can be computed as follows:

[Explanation in your own words]

### See Also
- [Canon page on IIR Filters](../canon/audio-dsp/iir-filters.md)
```

---

## Linking Back to Related Pages

### Internal Links

Within the knowledge base, link to related pages:

```markdown
## Related Concepts

See also:
- [Chord Voicing Principles](../canon/music-theory/chord-voicing.md)
- [Scale Modes](../canon/music-theory/scales-modes.md)
- [MIDI Note Mapping](../../canon/tools-and-workflows/midi-mapping.md)

For implementation examples, see:
- [Pages: Reaper Scripting](../pages/2026-02-reaper-scripting.md)
```

### Don't Duplicate Content

If two pages cover the same topic:
- Decide which is canonical
- Merge the better one into canon
- Delete or archive the duplicate
- Link from archive note to the current page

---

## Source Organization in Google Drive

### Recommended Folder Structure

Mirror the canon structure:

```
Google Drive/Knowledge-Base-Sources/
├── Music Theory/
│   ├── Chord-Voicing-and-Harmony.pdf
│   ├── Scales-and-Modes-Reference.pdf
│   └── Interval-Rules.pdf
├── Audio DSP/
│   ├── Digital-Filters-Smith.pdf
│   ├── Convolution-Algorithms.pdf
│   └── Spectral-Analysis-Notes.pdf
├── Max-MSP/
│   ├── Max-Reference-Manual-2024.pdf
│   ├── Max-for-Live-Device-Skeleton.zip
│   └── Message-Passing-Patterns.txt
├── Tools-and-Workflows/
│   ├── REAPER-Scripting-API.pdf
│   ├── Git-Workflows.pdf
│   └── Agent-Collaboration-Patterns.txt
└── Unsorted/
    └── [Items to organize later]
```

### Naming Convention

**Format:**
```
<Topic>-<Descriptor>-<Year>.ext
```

**Examples:**
```
Chord-Voicing-Principles-2020.pdf
Butterworth-Filters-Smith-DSP.pdf
Max-for-Live-Device-Lifecycle-2024.txt
REAPER-Lua-API-Reference-2025.pdf
```

---

## Special Cases

### Hallmarked or Verified Sources

If you've fact-checked a source against multiple other sources:

```markdown
**source** (verified against multiple references)
- [Primary source](link)
- Cross-verified with: [Source B](link), [Source C](link)
```

### When You Can't Find a Source

If you remember learning something but lost the source:

```markdown
[UNVERIFIED] This concept came from reading material circa 2025, 
source misremembered. [TODO: Relocate source or verify from other references]
```

Then investigate:
- Search your Google Drive
- Search your browser history
- Ask colleagues or AI agents to help you locate the source
- Once found, update the page

### Synthesized from Multiple Sources

When a page synthesizes ideas across many sources:

```markdown
**sources**
This page synthesizes concepts from:
- [Source A](link) — Core concept
- [Source B](link) — Applied example
- [Source C](link) — Algorithm reference
- [Personal notes](link) — Implementation experience
```

---

## When Referencing This Repo

If someone asks "What's the source for X?":

**Answer:** "It's documented in [our knowledge base](repo-link), including sources."

**Example:**
```
Q: Where did you learn about chord voicings?
A: Our knowledge base has this covered: 
   [Canon: Chord Voicing](link-to-page)
   
   Sources are cited at the top of the page:
   - David Huron's work
   - Interview with jazz theorist
   - REAPER documentation for implementation
```

This makes the knowledge base **transparent and trustworthy**.

---

## Tools & Integration (Optional)

### If You Use Tools Later

If you eventually adopt **Obsidian**, **Logseq**, or **Zotero:**

- These tools can *enhance* source management
- But they should not replace the simple link format above
- Keep Markdown exports portable
- Maintain Google Drive as authoritative library

### Stay Tool-Agnostic

This system works in:
- Plain Markdown + VS Code
- GitHub (no special plugins)
- Obsidian (if you choose to use it)
- Logseq (if you choose to use it)
- Plain text editor (worst case)

**The system is the content, not the tool.**

---

## Summary

| Element | Format | Example |
|---------|--------|---------|
| **Google Drive PDF** | Full share link | https://drive.google.com/file/d/1a2b.../view |
| **Book** | Author, "Title", Year, pp. XX–YY | Huron, "Music Expectancy", 2006, pp. 45–60 |
| **Video** | Platform: "Title", Creator, URL | YouTube: "REAPER Scripting" by X Raym, https://...  |
| **Website** | Site: "Article", accessed DATE, URL | Reaper Docs: "EEL2 Reference", https://reaper.fm/... |
| **Personal** | Personal: type, source, date | Personal: Conversation with engineer, 2026-02-02 |
| **Quote** | > "text" — Source, p. XX | > "Text here." — Author, *Book*, p. 45 |

---

## See Also

- [README.md](README.md) — System overview
- [BEST_PRACTICES.md](BEST_PRACTICES.md) — Workflows and curation
- [Google Drive Library](https://drive.google.com/drive/folders/1dW062VQV_xjY_ikT6uuK_nsjKnFgqRM3) — Raw sources
