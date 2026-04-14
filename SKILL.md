---
name: obsidian-paper-vault
description: Build and maintain an Obsidian "second brain" vault from research PDFs (medical/AI/scientific literature). Converts batches of PDF papers into consistently-formatted markdown summary notes with frontmatter metadata, PDF embed links, and cross-referenced atomic concept notes. Make sure to use this skill whenever the user mentions converting PDFs to Obsidian notes, building a research paper vault, summarizing medical/academic papers, organizing literature, processing a batch of papers, or creating a "second brain" — even if they don't explicitly say "Obsidian". Triggers on phrases like "PDF를 Obsidian 노트로", "논문 요약 노트 만들어줘", "이 폴더의 PDF 정리해줘", "batch process papers", "add papers to vault", "extract concepts from papers".
---

# Obsidian Paper Vault Builder

This skill turns a folder of research PDFs into a structured Obsidian knowledge vault with two layers: **paper summary notes** (1층 Capture) and **atomic concept notes** (2층 Atomic). Designed around hard-won lessons from processing 100+ medical AI papers.

## When to Use

Invoke this skill when the user:
- Has a folder of PDF research papers and wants Obsidian notes
- Wants to summarize papers into a consistent template
- Mentions "논문 노트", "paper vault", "second brain", "research notes"
- Asks to process a batch of papers
- Wants concept notes extracted from multiple papers
- Is building or extending an Obsidian-based research knowledge base

## Prerequisites Check

Before starting, verify:

1. **Python with PyMuPDF** installed:
   ```bash
   python -c "import fitz; print(fitz.__version__)"
   ```
   If missing: `pip install PyMuPDF`

2. **Target Obsidian vault** has these folders (create if absent):
   - `논문_노트/` (or `paper_notes/`) — summary notes go here
   - `개념노트/` (or `concept_notes/`) — atomic concept notes
   - Source PDF folder (typically inside or alongside vault)

3. **Working directory for text extraction** (intermediate cache):
   - `scripts/extracted_texts/` — text files pre-extracted from PDFs

## Core Workflow

### Step 1: Pre-extract PDF text with PyMuPDF

**CRITICAL RULE**: Do NOT use the Read tool on PDF files directly.

**Why**: On Windows, Claude Code's Read tool requires `pdftoppm` (poppler-utils) which is typically absent. Without it, PDF reads fail silently and subagents fall back to hallucinating from training data. This produced incorrect patient counts, IQR values, author names, and p-values in early runs.

**Solution**: Always run `scripts/extract_pdfs.py` first to create `.txt` files from all PDFs, then pass the **text file paths** (not PDF paths) to subagents.

```bash
python scripts/extract_pdfs.py <pdf_folder> <output_folder>
```

Default extracts 12 pages per PDF (covers abstract + intro + methods + results + discussion for most papers).

### Step 2: Launch parallel subagents

For batch processing, use **5 subagents × 5 papers = 25 papers per batch**. This is the sweet spot:
- Enough parallelism to finish ~20min batches
- Small enough per-agent load to maintain quality
- Matches typical subagent context budgets

**Group papers thematically per subagent** (e.g., "Clinical Reasoning", "Medical Agents", "Tech Reports") so each agent produces coherent output and can suggest related concept notes.

For the subagent prompt, give each subagent:
1. A list of assigned text files (path → destination note filename)
2. The exact template from `references/templates.md`
3. List of existing concept notes for linking
4. Absolute rules (no hallucination, exact PDF filename preservation)

See `references/subagent-prompt.md` for the reusable subagent prompt template.

### Step 3: Track progress via queue file

Maintain `PAPER_QUEUE.md` with status markers:
- ✅ completed
- ⬜ pending
- ⏭️ skipped (supplement/duplicate/non-PDF)
- 🟡 in progress

Update after each batch. This enables resumable work across multiple sessions.

### Step 4: Extract concept notes (after 10+ paper notes)

Once 10+ paper notes exist, look for concepts appearing in 3+ papers. These become atomic concept notes in `개념노트/`. See `references/concept-extraction.md` for the criteria and template.

## Paper Note Template

Full template in `references/templates.md`. Key structural elements:

```yaml
---
title: "Exact paper title from PDF text"
authors: [author1, author2, ...]  # max 5
journal: "Journal name or arXiv"
date_published: YYYY-MM-DD
tags:
  - 📝논문
  - 🤖AI/LLM  # or relevant tech tag
  - 🏥ClinicalReasoning  # or relevant domain
status: 🟢Completed
aliases:
  - Short alias
---
```

```markdown
# [Paper Title]

📎 **옵시디언 내부에서 PDF 원문 열기**: ![[exact_pdf_filename.pdf]]

## 📌 한 줄 요약 (Summary)
## 🎯 연구 배경 및 목적
## 🔑 주요 내용 및 결과
## 💡 임상 적용 아이디어 및 내 생각 (My Thoughts)

---
### 🔗 관련된 개념 노트 (Links)
* [[concept note 1]]
* [[concept note 2]]
```

## Hard-Won Rules (Non-Negotiable)

These rules come from real failures observed in production:

### 1. NEVER pass PDF paths to subagents

Pass **text file paths** (post-extraction). If a subagent has to "open" a PDF, it can't, and will fall back to training data → hallucination.

### 2. NEVER let subagents write from training data

Even famous papers have subtle variations across versions. Subagents must write **only from extracted text content**. Enforce in the prompt:
> "텍스트 파일에 없는 숫자/저자/날짜 지어내지 말 것"
> "Never invent numbers, authors, or dates not in the text file"

### 3. Preserve EXACT PDF filenames in embed links

Obsidian `![[filename.pdf]]` is case/space/special-char sensitive. If the PDF is `MDagent.pdf`, the link must be `![[MDagent.pdf]]` — not `![[MDAgent.pdf]]` or `![[MDagent.PDF]]`.

The rule: take the text filename, replace `.txt` with `.pdf`, use exactly that string.

### 4. Match the template exactly for Dataview compatibility

The vault's MOC typically has a Dataview query like:
```dataview
TABLE authors AS "저자", date_published AS "출판일", status AS "상태"
FROM "논문_노트"
WHERE contains(tags, "📝논문")
```
Frontmatter field names must match exactly: `title`, `authors`, `date_published`, `status`, `tags`, `aliases`.

### 5. Use consistent tag vocabulary

See `references/tag-vocabulary.md`. Emoji tags keep Obsidian's tag panel scannable. Don't invent new top-level tags without reason.

### 6. File naming: short, descriptive, avoid original PDF name

Good: `MAIRA-2 grounded radiology report.md`, `Clinical reasoning GenAI vs physicians.md`
Bad: `maira-2 grounded radiology report generation.md` (full PDF name, too long)

Keep note titles 3-5 keyword concepts. Korean/English mix is fine.

## Batch Processing Patterns

### Single paper (interactive)
User points to one PDF → extract text → read text → write note. No subagents needed.

### Small batch (5-10 papers)
1 subagent with all papers. Simple.

### Medium batch (15-30 papers)
5 subagents × 5-6 papers. Launch in parallel via 5 Agent calls in one message.

### Large batch (50+ papers)
Multiple batches of 25. After each batch, update queue, pause for user review, then continue.

## Concept Note Extraction

Atomic concept notes (2층) are the real "second brain" — where the user's understanding lives. These are NOT summaries but **synthesized understanding across papers**.

Criteria for a concept note:
- Appears in 3+ paper notes
- Not already a concept note
- Has pedagogical value (someone could learn from it)

Template in `references/templates.md`. Structure:
1. Definition (in user's own words, not copied)
2. Why it matters (domain-specific relevance)
3. How different papers treat it (comparison table or bullets)
4. Related concepts (internal links)
5. Open questions (for future research)

See `references/concept-extraction.md` for detailed extraction process.

## When to Consult Reference Files

- `references/templates.md` — When writing any paper or concept note
- `references/subagent-prompt.md` — When launching subagents for batch processing
- `references/concept-extraction.md` — When extracting atomic concept notes
- `references/tag-vocabulary.md` — When choosing tags for a new note
- `references/workflow.md` — When user asks about the full 3-layer architecture
- `assets/example_paper_note.md` — When unsure about paper note formatting
- `assets/example_concept_note.md` — When unsure about concept note formatting

## Troubleshooting

**Problem**: Subagent wrote "I couldn't extract PDF text"
**Cause**: Agent was given PDF path instead of text file path
**Fix**: Run `extract_pdfs.py` first, then pass text file paths

**Problem**: Dataview query shows empty table
**Cause**: Frontmatter field name mismatch (e.g., `date` vs `date_published`)
**Fix**: Match exact field names in template

**Problem**: PDF link shows broken red tile in Obsidian
**Cause**: Filename mismatch between `![[...]]` and actual PDF
**Fix**: Verify filename character-by-character, including case and spaces

**Problem**: Subagent produced mostly generic content
**Cause**: Text file too short (abstract only) or PDF OCR quality poor
**Fix**: Increase extraction pages (20+) or manually verify the text file
