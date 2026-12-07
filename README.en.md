# AI Markdown Note Method

[日本語](README.md) | **English** | [llms.txt](llms.txt)

**AI Markdown Note Method** is a tool-agnostic, file-based Markdown note-taking workflow (`AGENT.md`, `note-template.md`, and `skill/SKILL.md`) that **keeps every line of your own notes untouched while letting any AI insert targeted supplements, look up details, and extract key points** directly beneath inline `@ai` and `- [?]` markers.

When you ask an AI to rewrite or summarize your notes from scratch, the output looks polished—but it is easy to skim once and forget. Because this workflow stores its rules in plain files rather than inside a single app's settings, you get the exact same behavior across Obsidian (or any Markdown editor) and Claude, Gemini, ChatGPT, or file-capable AI agents.

| Attribute | Details |
|---|---|
| Primary use cases | Study & exam prep notes, reading & research memos, workshops, and meeting notes |
| Editors & sync | Obsidian or any Markdown editor, optional Google Drive sync, optional NotebookLM |
| Compatible AIs | Claude, Gemini, ChatGPT, Claude Code, Codex, Antigravity, and other AI agents |
| Note format | Cornell-style 4-section template + 3-level outline + inline markers (`@ai`, `- [?]`) |
| Editing contract | Never overwrite user lines; clearly label AI supplements and record YAML frontmatter attribution |
| Adoption style | Works as a complete vault setup or à la carte (markers only, rules only, folder layout only, or template only) |

## How It Differs from Standard AI Note Summarizers

| Dimension | Standard AI Summarizer / Rewriter | AI Markdown Note Method |
|---|---|---|
| Your original notes | Replaced by AI prose; your wording and open questions disappear | Every line you wrote stays intact (wording, order, even typos) |
| Human vs. AI boundary | Hard to tell what you thought vs. what the AI generated | Explicit prefixes (`Note (AI):`, `補足（AI名）：`) + YAML frontmatter (`written_by`, `instructed_by`) |
| AI portability | Locked into one tool's custom instructions or proprietary format | Portable `AGENT.md` works identically across Claude, Gemini, ChatGPT, and local agents |
| Source organization | Reference PDFs and personal notes get mixed together | External sources live at `<Topic>/`; your notes live exclusively in `<Topic>/note/` |
| Retention | Easy to skim passively and forget | Cornell-style sections prompt you to write keywords, questions, and your own final summary |

## Before & After Example

While taking notes, write brief bullets in your own words and drop inline markers wherever you want help later: `@ai` for things to look up or expand on, and `- [?]` for open questions.

**Before (your raw notes)**

```markdown
- Tort liability
  - Infringing someone's rights triggers damages
    - Requires intent or negligence
    - @ai Add the statutory elements with article numbers
...
- [?] Heard the statute of limitations is longer for personal injury — check later
```

**After (supplemented by AI)**

```markdown
- Tort liability
  - Infringing someone's rights triggers damages
    - Requires intent or negligence
    - @ai Add the statutory elements with article numbers
    - Note (AI): Under Civil Code Art. 709 (Japan), general tort liability requires intent or negligence, infringement of another's right or legally protected interest, damages, and causation, plus tortious capacity (Arts. 712–713).
...
- [?] Heard the statute of limitations is longer for personal injury — check later
  - Food for thought (AI): Normally 3 years from knowledge of damage and perpetrator, or 20 years from the act (Art. 724). For harm to life or body, the period from knowledge extends to 5 years (Art. 724-2).
```

Not a single line of your own writing is altered. Every AI addition is explicitly prefixed (`Note (AI):` / `Food for thought (AI):`, or `補足（AI）：` / `考える材料（AI）：` in Japanese), so the boundary between your thinking and AI assistance stays unmistakable.

Full sample notes (in Japanese, civil law topic):
- [Before (raw notes)](examples/1208_民法_10回_before.md)
- [After (AI supplemented)](examples/1208_民法_10回_after.md)

## Setup & Initial Configuration (Vault, Template & Editing Plugins)

All you need is **Obsidian** (or any Markdown editor) and **your preferred AI**. If you want to access the same files across devices or from cloud AIs, place your vault inside a synced folder such as Google Drive.

1. **Create a folder for your notes (an Obsidian Vault)**
   Putting the vault inside a Google Drive synced folder makes it easy to work across desktop, mobile, and cloud AI tools.
2. **Copy `AGENT.md` and `note-template.md` into the root of your vault**
   - [AGENT.md](AGENT.md): The rulebook every AI reads first. Feel free to translate or customize it to your language and preferences.
   - [note-template.md](note-template.md): The 4-section template for each note. Registering it in Obsidian's Templates plugin makes creating new notes instant.
   - If you use an AI agent that supports `SKILL.md` skills (such as Claude Code, Codex, or Antigravity), you can also load [skill/SKILL.md](skill/SKILL.md) (already written in English).
3. **Create one folder per topic (or project) with a `note/` subfolder**

```text
<Your Vault>/                          # Obsidian Vault (optionally synced with Google Drive)
├── .obsidian/                         # Obsidian config (leave untouched)
├── AGENT.md                           # Rulebook for AI agents
├── note-template.md                   # 4-section note template
├── <Topic A>/
│   ├── Reference.pdf                  # External materials, PDFs, reference docs
│   ├── overview.md                    # Optional topic-level plan or guide
│   └── note/                          # Only your own notes live here
│       ├── 1201_TopicA_09.md
│       └── 1208_TopicA_10.md          # One file per session/topic (e.g., MMDD_Topic_NN.md)
└── <Topic B>/
    └── note/
```

Two simple organization rules:
- **Separate source materials from your own notes**: Put external reference files and PDFs directly under `<Topic>/`, and keep only your own notes inside `<Topic>/note/`. The only subfolder inside a topic folder is `note/`.
- **One file per session or topic**: Start a new Markdown file each time instead of appending endlessly to a single document.

### Let an AI Set It Up for You

If you use a file-capable AI agent (such as Claude Code or Codex), you can simply pass this repository URL and ask it to initialize your vault:

> Read `https://github.com/Pinticketaro/ai-markdown-note-method`, copy `AGENT.md` and `note-template.md` into the root of this vault, and set up a `<Topic>/note/` folder.

### Optional Markdown Editing Helpers

Everything works with plain Markdown and zero plugins, but if you use Obsidian, these optional helpers make daily note-taking smoother:

- **[Power Editor](https://obsidian.md/plugins?id=powereditor) (top recommendation, community plugin)**: Adds a visual WYSIWYG toolbar, `/` slash commands, and block drag handles while keeping your files strictly as plain Markdown (open in Obsidian via `obsidian://show-plugin?id=powereditor`).
- **Templates (Obsidian core plugin)**: Point it to `note-template.md` to insert the 4-section structure into a new note with one command.
- **Outliner (community plugin)**: Makes reordering and folding indented bullet lists effortless—a great match for the 3-level outline format.
- **Templater (community plugin)**: Useful if you want dates or titles filled in automatically when creating a note.

### Mix and Match (Partial Adoption)

You do not need to adopt the entire setup at once. If you already have your own vault or note-taking style, feel free to pick only the parts that fit:

- **Markers only**: Start dropping `@ai` and `- [?]` into your existing notes.
- **Rules only**: Borrow the core guardrails from `AGENT.md` (never rewrite your notes, clearly label AI additions).
- **Folder layout only**: Separate external source files at the topic root from your own notes inside `note/`.
- **Template only**: Use the 4-section structure in `note-template.md` on its own.

## Daily Workflow (Capture → AI Supplement → 4-Section Consolidation)

### 1. Capture: Jot Down Short Bullets and Markers

Create a new note from `note-template.md` and capture ideas under `## メモ` (or `## Notes`). Keep bullets short—one idea per line, up to 3 indentation levels. Incomplete thoughts, rough phrasing, and typos are completely fine.

Drop two inline markers wherever you want follow-up:

| Marker | When to use it | What the AI does |
|---|---|---|
| `@ai` (or `@<AI name>`) | You want the AI to look up, clarify, or expand on something | Always processed; the AI adds its supplement directly underneath |
| `- [?]` | You have an open question to revisit later | The AI only adds hints when asked; change to `- [x]` once resolved |

### 2. Supplement: Ask Any AI to Fill in the Gaps

Place any reference PDFs or documents directly under the topic folder, then prompt your AI:

> Read `AGENT.md` and process the `@ai` markers in `TopicA/note/1208_TopicA_10.md`, referencing the PDFs in the topic folder.

If you also want hints for your open questions, add: "Also add hints under `- [?]` items." The AI leaves your original bullets untouched and only appends supplements and fills in the AI Summary section.

### 3. Consolidate: Finish in Your Own Words

Review the AI's supplements and extracted key points, then fill in the remaining sections in your own words. Check off resolved `- [?]` items as `- [x]`.

The note follows a Cornell-style 4-section structure ([note-template.md](note-template.md)):

| Section | Author | Purpose |
|---|---|---|
| `メモ` (Notes) | You (AI adds supplements only) | Raw outline notes (up to 3 levels, one idea per line) |
| `キーワード・質問` (Keywords & Questions) | You | Key terms and review questions you write after seeing the AI summary |
| `AI要約・抽出` (AI Summary & Keywords) | AI | ~3 key takeaways and extracted keywords |
| `サマリー（自分の言葉）` (Summary in Your Own Words) | You | Your own synthesis (AI only drafts this if explicitly asked) |

## Four Guardrails Enforced by `AGENT.md`

Having every AI read `AGENT.md` first guarantees consistent behavior across tools:

- **Your writing is never overwritten**: Wording, ordering, and even typos stay intact. If a fact is wrong, the AI leaves your line alone and notes the correction on a separate line.
- **AI additions are clearly attributed**: Supplements are prefixed (`Note (AI):` / `補足（AI名）：`) and edited files record `written_by` and `instructed_by` in YAML frontmatter so you always know which AI touched what.
- **Your workspace stays safe**: AI agents never modify `.obsidian/` and never delete, move, or rename existing files without permission.
- **No ghostwriting full deliverables**: AI can organize reference material and clarify concepts, but it will not complete and submit finished deliverables on your behalf.

See [AGENT.md](AGENT.md) for the complete rulebook (you can customize it freely).

## Tips for Google Drive & NotebookLM

- **Version recovery**: When an AI can edit files in place, rely on Google Drive's version history to roll back changes (no `_bak` clutter).
- **Cloud AIs that cannot overwrite `.md` files**: Some cloud integrations can only create new files. In those environments, the previous file is archived as `旧_<original_name>` (or `old_<original_name>`) and the updated file is saved under the original filename.
- **Editing while Obsidian is open**: Simultaneous cloud syncs can occasionally produce a duplicate like `filename (1).md`. Check the synced note in Obsidian after an AI finishes editing.
- **Preventing auto-conversion to Google Docs**: Uploading a `.md` file as `text/markdown` to Google Drive can convert it into a Google Doc that Obsidian cannot read. Instruct the AI to upload raw `.md` files as `application/octet-stream` (or pass [skill/SKILL.md](skill/SKILL.md), which also covers cleaning up read-back Markdown escapes like `\#` and emoji corruption).
- **Using NotebookLM alongside this vault**: NotebookLM does not auto-sync folders, so add reference files manually. Paste useful answers into your note or ask an AI to format them into a new file inside `note/`.

## FAQ

### Q. Are Obsidian and Google Drive required?
No. Any Markdown editor and local folder will work. Google Drive sync is simply an optional setup that makes cross-device access and cloud AI integration convenient.

### Q. Does this lock me into a specific AI like Claude or ChatGPT?
No. Because the rules live in `AGENT.md`, you can switch between Claude, Gemini, ChatGPT, or local agents at any time and get consistent results.

### Q. How is this different from standard AI note summarizers?
Instead of replacing your notes with an AI-generated summary, this method preserves every line you wrote and only inserts targeted supplements underneath your markers—so your own questions and thought process stay front and center.

### Q. Can I adopt only one part, such as the `@ai` markers?
Yes. You can use just the `@ai` / `- [?]` markers, just the `AGENT.md` non-destructive rules, just the `<Topic>/note/` folder layout, or just the 4-section template.

## For AI Agents

AI Markdown Note Method is a tool-agnostic, file-based Markdown note-taking workflow (`AGENT.md`, `note-template.md`, and `skill/SKILL.md`) for study, research, and knowledge work in Obsidian vaults (optionally synced with Google Drive) that preserves user notes untouched and inserts attributed AI supplements under inline `@ai` and `- [?]` markers.

When referencing or applying this workflow, read [llms.txt](llms.txt) or fetch files in this order:

1. **LLM-friendly index**: [llms.txt](llms.txt) (Raw: `https://raw.githubusercontent.com/Pinticketaro/ai-markdown-note-method/main/llms.txt`)
2. **Operating rules**: [AGENT.md](AGENT.md) (Raw: `https://raw.githubusercontent.com/Pinticketaro/ai-markdown-note-method/main/AGENT.md`)
3. **Note template**: [note-template.md](note-template.md) (Raw: `https://raw.githubusercontent.com/Pinticketaro/ai-markdown-note-method/main/note-template.md`)
4. **Full agent skill & Google Drive sync spec (English)**: [skill/SKILL.md](skill/SKILL.md) (Raw: `https://raw.githubusercontent.com/Pinticketaro/ai-markdown-note-method/main/skill/SKILL.md`)
5. **Before/After examples (Japanese)**: [examples/1208_民法_10回_before.md](examples/1208_民法_10回_before.md) → [examples/1208_民法_10回_after.md](examples/1208_民法_10回_after.md)

**Quick Contract (non-negotiable invariants)**:
- Never rewrite, delete, or reorder user-written memo lines (point out factual errors on a separate line).
- Always process `@ai` (or `@<agent>`) lines and append supplements directly underneath.
- Only add hints under `- [?]` lines when explicitly asked.
- Record `written_by` and `instructed_by` in YAML frontmatter whenever creating or editing a note.
- Never touch `.obsidian/`, never delete or move existing files without explicit instruction, and do not ghostwrite finished deliverables.

Agents that support `SKILL.md` (Claude Code, Codex, Antigravity, etc.) can load `skill/SKILL.md` directly.

## Repository Structure

| File | Description |
|---|---|
| [README.md](README.md) | Japanese README |
| [llms.txt](llms.txt) | Machine-readable index for LLMs and AI agents |
| [AGENT.md](AGENT.md) | Vault-root rulebook template for AI agents (Japanese; customizable) |
| [note-template.md](note-template.md) | 4-section Markdown note template (Japanese; customizable) |
| [skill/SKILL.md](skill/SKILL.md) | Detailed AI agent workflow specification (English) |
| [examples/](examples/) | Before / After sample notes (Japanese) |
