# Recommended VS Code Extensions

> A minimal set of extensions optimized for Markdown authoring, knowledge curation, and agent collaboration.

---

## Core Extensions (Recommended)

### 1. **Markdown All in One**
- **Publisher:** Yu Zhang
- **ID:** `yzhang.markdown-all-in-one`
- **Why:** 
  - Keyboard shortcuts for headers, lists, formatting
  - Preview pane
  - Table of contents generation
  - Consistent keybindings across platforms
- **URL:** https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one

### 2. **Git Graph**
- **Publisher:** mhutchie
- **ID:** `mhutchie.git-graph`
- **Why:**
  - Visual git history and branching
  - Easy commit viewing
  - Helps avoid conflicts with multi-machine work
- **URL:** https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph

### 3. **GitHub Copilot**
- **Publisher:** GitHub
- **ID:** `GitHub.copilot`
- **Why:**
  - Agent assistance for summarization and formatting
  - Code/pseudocode completion
  - Chat interface for brainstorming
- **URL:** https://marketplace.visualstudio.com/items?itemName=GitHub.copilot

---

## Optional Enhancements (Not Required)

### 4. **Markdown Preview Enhanced** (Optional)
- **Publisher:** Yiyi Wang
- **ID:** `shd101wyy.markdown-preview-enhanced`
- **Why:**
  - Better preview rendering
  - Mermaid diagram support
  - Code syntax highlighting in preview
- **When to add:** If you use Mermaid diagrams or want richer preview
- **Note:** Can conflict with Markdown All in One preview; disable one

### 5. **Foam for VS Code** (Optional, Wiki-style)
- **Publisher:** foam.foam/foam-core
- **ID:** `foam.foam-vscode`
- **Why:**
  - Wiki-style link navigation (`[[filename]]`)
  - Graph view of connections
  - Backlink suggestions
- **When to add:** If you want Obsidian-like linking
- **Note:** Requires Foam extension and supports Markdown natively
- **URL:** https://marketplace.visualstudio.com/items?itemName=foam.foam-vscode

### 6. **Peacock** (Optional, Visual Organization)
- **Publisher:** John Papa
- **ID:** `johnpapa.vscode-peacock`
- **Why:**
  - Color-code workspace folders (canon vs pages vs journals)
  - Visual separation without switching workspaces
- **When to add:** If you frequently context-switch between sections
- **URL:** https://marketplace.visualstudio.com/items?itemName=johnpapa.vscode-peacock

### 7. **Word Count** (Optional, Metadata)
- **Publisher:** VS Code Marketplace
- **ID:** `ms-vscode.wordcount`
- **Why:**
  - Word/character/line counts in status bar
  - Helps estimate page maturity
- **When to add:** If tracking page length matters to you

---

## NOT Recommended

### ❌ Obsidian
- Why not: Special format, requires plugin ecosystem
- Better: Use VS Code Markdown directly

### ❌ Logseq
- Why not: Over-engineered for a simple knowledge base
- Better: Use folder structure + Markdown

### ❌ Zotero/Mendeley Extensions
- Why not: Knowledge base integrates Google Drive, not citation managers
- Better: Use `/SOURCES.md` format

### ❌ Complex Note-Taking Plugins
- Why not: Reduces portability and tool-agnosticism
- Better: Keep it boring and Markdown-native

---

## Installation

### Quick Install (Copy-Paste in VS Code Terminal)

```bash
code --install-extension yzhang.markdown-all-in-one
code --install-extension mhutchie.git-graph
code --install-extension GitHub.copilot
```

### Or Manually

1. Open VS Code
2. Go to Extensions (`Ctrl+Shift+X`)
3. Search for extension name or ID
4. Click Install

---

## Settings (Optional Tweaks)

### Markdown All in One

In `settings.json`:

```json
"markdown.extension.preview.autoShow": true,
"markdown.extension.toc.omitIndex": false,
"markdown.extension.toc.levels": "1..3"
```

### Git Graph

```json
"git-graph.repository.ignoreSubmodules": true,
"git-graph.commitDetailsView.enabled": true
```

### GitHub Copilot

```json
"github.copilot.enable": {
  "markdown": true,
  "plaintext": true
}
```

---

## Workflow Shortcuts

### Markdown All in One Keybindings

| Action | Windows/Linux | Mac |
|--------|---------------|-----|
| Bold | `Ctrl+B` | `Cmd+B` |
| Italic | `Ctrl+I` | `Cmd+I` |
| Comment/Toggle | `Ctrl+Shift+/` | `Cmd+Shift+/` |
| Heading | `Ctrl+Shift+[` | `Cmd+Shift+[` |
| Unordered list | `Ctrl+Shift+]` | `Cmd+Shift+]` |

### Git Graph

- **View**: Open Command Palette → "Git Graph: View Git Graph"
- **Keyboard**: Can bind to custom shortcut in Preferences

---

## A Note on Tool Minimalism

This extension set is intentionally small:

✅ **What's included:**
- Markdown editing (standard)
- Git visibility (team safety)
- AI assistance (productivity)

❌ **What's excluded:**
- Special link formats (keep Markdown portable)
- Syntax extensions (keep compatible with GitHub)
- Heavy plugins (keep simple)

**If you think "I need a plugin," ask:**
- Does this reduce friction or add complexity?
- Will it work across machines and future tools?
- Can I do this with standard Markdown + Git?

---

## Troubleshooting

### Preview conflicts
If Markdown All in One and Markdown Preview Enhanced both show previews:
1. Disable one: `Ctrl+Shift+X` → find extension → Disable
2. Keep the one you prefer

### Copilot not responding
1. Ensure you're logged in: `GitHub: Sign In` from Command Palette
2. Check that you have Copilot access
3. Restart VS Code

### Git conflicts showing incorrectly
1. Force refresh: `Ctrl+Shift+P` → Git: Refresh
2. Check that your repo is correctly initialized

---

## Moving Forward

This recommends a minimal, boring set that works **today** and **years later.**

If you need something not on this list, ask:
- Is it for **reading** (markdown extensions)?
- Is it for **safety** (git)?
- Is it for **efficiency** (AI)?

Anything else is probably optional.

---

## See Also

- [README.md](README.md) — System overview
- [BEST_PRACTICES.md](BEST_PRACTICES.md) — Workflows
- [GitHub Copilot SOP](../agent-sop/README.md) — Working with agents
