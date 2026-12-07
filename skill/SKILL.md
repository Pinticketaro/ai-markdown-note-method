---
name: ai-markdown-note-taking
description: Generic AI-assisted Markdown note-taking workflow for Obsidian vaults synced with Google Drive. Defines the required directory layout, local-vs-cloud sync rules, Cornell-style 4-section note template, inline AI markers (@ai, @<agent>, - [?]), attribution frontmatter, and safe raw-.md update procedures across any AI agent. Use whenever the user asks to help with, supplement, summarize, or update a Markdown lecture or study note, process @ai or - [?] markers, or follow the AI markdown note-taking workflow.
---

# AI Markdown Note-Taking

A tool-agnostic workflow for supplementing Markdown lecture and study notes inside an Obsidian vault synced with Google Drive. Preserves the user's original notes, grounds supplements in course materials, aligns strictly with the vault's canonical template and marker rules, and handles both direct-edit agents and cloud-only agents safely.

## When to Use

- The user asks to help with, supplement, or complete a Markdown lecture or study note (e.g., 〇〇のノートを手伝って, ノートを補完して).
- The user adds inline markers (`@ai`, `@<agent>`, `- [?]`) or revision requests inside a `.md` note and asks to process them.
- Any AI agent needs to read, update, and safely sync a `.md` note within the Obsidian + Google Drive vault without breaking sync or altering user notes.

## Required Directory Structure and Operations

This workflow depends on a shared Obsidian Vault that is simultaneously synced with Google Drive (via Google Drive for Mac or equivalent):

```text
<Vault Root>/                         # Obsidian Vault root, synced with Google Drive
├── .obsidian/                        # Obsidian config and CSS snippets (NEVER modify)
├── AGENT.md                          # Canonical vault operating rules
├── note-template.md                  # Canonical 4-section note template
├── <Subject>/                        # Course folder (flat; only subfolder is note/)
│   ├── <Instructor Materials>.pdf    # Materials originating from instructors
│   └── note/                         # User notes and NotebookLM return notes only
│       └── MMDD_<Subject>_<NN>回.md  # One .md file per lecture (optional _topic suffix)
└── (Optional) External knowledge base # e.g., per-subject NotebookLM notebook (manual sync)
```

Operational rules that every AI must follow:

- **Ownership separation**: Place instructor-originated materials directly under `<Subject>/`. Place only the user's own notes and returned notes under `<Subject>/note/`. Do not move or rename existing files arbitrarily.
- **Two update paths (Direct Edit vs. Cloud Workaround)**:
  - **Path A (Direct edit - standard)**: If the agent can overwrite the target `.md` file directly (via local filesystem access or a Drive API that supports in-place content updates with version history), edit in place with proper frontmatter attribution (`written_by`, `instructed_by`). Rely on Drive version history for recovery and do not create `_bak` files.
  - **Path B (Cloud create-only workaround)**: If the agent's cloud integration cannot overwrite existing `.md` content in place, rename the existing file to `旧_<original_filename>` in the same `note/` folder, then upload the updated UTF-8 `.md` file with the original filename using `application/octet-stream` (or an explicit raw/non-converting binary upload mode) so it is NOT auto-converted to Google Docs.
- **No destructive deletion**: Never delete files inside a Drive-synced folder unless explicitly instructed by the user.
- **Never touch `.obsidian/`**: Treat `.obsidian/` (including CSS snippets) as read-only application state.
- **Sync conflict awareness**: If the user is actively editing the same note in Obsidian when a cloud replacement occurs, the sync client may create a duplicate such as `filename (1).md`. Remind the user to verify the synced file in Obsidian.

## Note Format and Inline Markers

Follow the canonical 4-section Cornell-style structure defined in `note-template.md` (do not add extra top-level sections beyond these four):

```markdown
---
course:
date:
source:
written_by:
instructed_by:
---

# 第◯回 テーマ

## メモ
<User's original notes in indented outline (up to 3 levels) and inline markers>

## キーワード・質問
- キーワード｜一言で定義
- Q｜（AI要約・抽出を見て、自分で作る）

## AI要約・抽出
- 要点
  - 要点1
  - 要点2
  - 要点3
- 抽出キーワード｜キーワード1／キーワード2／キーワード3

## サマリー（自分の言葉）
（ここは自分で書く。AIの下書きは頼んだときだけ）
```

Inline markers supported inside `## メモ`:

- `@ai` or `@<agent>` (e.g., `@claude`) at the start of a line: Request for AI to investigate, summarize, explain, list, or revise content. Always process `@` lines when handling a note.
- `- [?]`: Question or open item to check later (changed to `- [x]` once resolved). The user decides whether to resolve `- [?]` themselves or hand it to AI; only answer `- [?]` items when asked or when clearly routed to AI.
- Legacy note: Leading `!` and standalone `?` are deprecated because `!` conflicts with Obsidian's embed syntax (`![[...]]`). Do not use or advertise them.

## Workflow

1. **Locate the note and source materials**

   Find the target `.md` note under `<Subject>/note/` and the matching lecture materials under `<Subject>/` (plus any linked subject notebook if available). Read the full note and full source materials before editing.

2. **Preserve the user's original notes**

   The user's writing is their own learning artifact. Never rewrite, delete, reorganize, or reformat the user's original memo lines, wording, or marker lines. Restrict edits to adding supplements and answering `@` instructions directly underneath each marker. If a factual error is found in the user's note, leave the original line untouched and point it out on a separate line or note. If the user appends a revision instruction next to an earlier marker (such as asking to make the previous supplement more concise), rewrite only the AI-generated block beneath it while keeping all user lines intact.

3. **Generate grounded supplements**

   - Base every explanation and list on the retrieved lecture materials rather than guessing.
   - Follow explicit formatting requests in the marker strictly (for example, normal font size without `#` headings, leftmost indentation with zero leading spaces, or concise one-line bullets).
   - Mark AI-added supplements clearly where appropriate so the boundary between user notes and AI additions stays obvious.
   - Respect the user's writing style rules (for example, avoid Japanese quotation marks except for direct quotes and spoken utterances).

4. **Populate canonical frontmatter and sections**

   - Record `course`, `date`, and `source` (names of referenced lecture files or notebooks) in YAML frontmatter instead of adding an unapproved reference section at the bottom.
   - Add attribution in frontmatter (`written_by: <AI name>`, `instructed_by: <requester>`) whenever AI creates or edits a note.
   - Populate `## AI要約・抽出` with concise key points (around 3 bullets) and slash-separated extracted keywords.
   - Leave `## キーワード・質問` and `## サマリー（自分の言葉）` untouched for the user unless explicitly asked to draft them.

5. **Save and sync back cleanly**

   - Reconstruct clean UTF-8 Markdown before writing (strip any read-back backslash escapes such as `\#`, `\-`, `\_` or garbled emoji bytes introduced by cloud read APIs).
   - Apply **Path A** (direct in-place edit with attribution) by default, or **Path B** (`旧_` rename + raw `application/octet-stream` upload) if the environment cannot overwrite `.md` files in place.

6. **Report concisely**

   Report the updated file location (and the archived `旧_` file if Path B was used), briefly list which markers were processed, and ask the user to verify the result in Obsidian.

## Gotchas

- **Google Docs auto-conversion on `text/markdown`**: Uploading or creating a new file in Google Drive with MIME type `text/markdown` can auto-convert it into a Google Doc (`application/vnd.google-apps.document`), creating duplicate unreadable files for Obsidian and other agents. Always upload raw `.md` files as `application/octet-stream` (or with Workspace conversion explicitly disabled) and verify the saved file keeps the `.md` extension and is not a Google Doc.
- **Escaped Markdown on read-back**: Cloud text-extraction endpoints sometimes escape Markdown syntax or corrupt UTF-8 emojis. Clean the text before writing back.
- **Do not solve assignments for submission**: Gathering and organizing reference material is allowed, but do not complete and submit assignments on the user's behalf.
