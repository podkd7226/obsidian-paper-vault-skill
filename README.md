# obsidian-paper-vault

Build and maintain an Obsidian "second brain" vault from research PDFs.

## What this skill does

Converts a folder of PDF research papers into Obsidian markdown notes with:
- Consistent frontmatter (Dataview-compatible)
- PDF embed links (`![[paper.pdf]]`) for in-Obsidian viewing
- Template-based summaries (요약, 배경, 결과, 내 생각, 관련 개념)
- Atomic concept note extraction (cross-paper synthesis)
- Queue-tracked batch processing (resumable)

## How to install

### Option 1: Local (this machine only)
Copy this folder to `~/.claude/skills/` or wherever your Claude installation reads skills.

### Option 2: Shared via OneDrive
This skill is designed to be portable. Keep it in your OneDrive shared folder:
```
OneDrive/obsidian/skills/obsidian-paper-vault/
```
Then reference its path when invoking, or symlink to `~/.claude/skills/`.

## Prerequisites

- Python 3.8+
- PyMuPDF (`pip install PyMuPDF`)
- An Obsidian vault (or plain markdown folder)
- Claude Code with subagent access

## Quick start

1. Place PDFs in a folder (e.g., `reference_papers/`)
2. Ask Claude: "Process these PDFs into Obsidian paper notes"
3. The skill will:
   - Pre-extract PDF text with PyMuPDF
   - Launch 5 parallel subagents to generate notes
   - Update progress tracker
   - Suggest atomic concept notes after 10+ papers

## Why this design?

Based on 100+ papers processed. Key lessons encoded:

1. **Don't trust Read tool on PDFs** — Windows lacks `pdftoppm`, causing silent failures and hallucination
2. **Pre-extract to text files** — PyMuPDF is the reliable path
3. **5 parallel × 5 papers** — optimal batch size (empirically verified)
4. **Text-only enforcement** — agents must only use extracted text, never training data
5. **Exact filename matching** — Obsidian `![[...]]` links are case/space sensitive

## File structure

```
obsidian-paper-vault/
├── SKILL.md                           # Main skill instructions
├── README.md                          # This file
├── scripts/
│   └── extract_pdfs.py                # PyMuPDF text extraction
├── references/
│   ├── templates.md                   # Paper + concept note templates
│   ├── subagent-prompt.md             # Reusable subagent prompt
│   ├── concept-extraction.md          # How to extract 2층 concepts
│   ├── tag-vocabulary.md              # Tag conventions
│   └── workflow.md                    # 3-layer architecture
└── assets/
    ├── example_paper_note.md          # Reference output
    ├── example_concept_note.md        # Reference output
    └── example_queue.md               # Progress tracker template
```

## License

Personal use, shared freely with collaborators via OneDrive.
