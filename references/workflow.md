# Full Workflow: 3-Layer Second Brain Architecture

This skill builds a vault with 3 conceptual layers. Understanding the architecture helps explain design decisions to the user.

## The Three Layers

```
┌─────────────────────────────────────────────────┐
│  3층 Thought  (생각노트/)                        │
│  User's own questions, hypotheses, connections   │
│  USER-AUTHORED. Skill doesn't touch this.        │
├─────────────────────────────────────────────────┤
│  2층 Atomic  (개념노트/)                         │
│  Cross-paper concepts, user's synthesis          │
│  SKILL DRAFTS, USER REFINES.                     │
├─────────────────────────────────────────────────┤
│  1층 Capture  (논문_노트/ + reference논문/)      │
│  Paper summaries + PDF originals                 │
│  SKILL GENERATES from PDF text.                  │
└─────────────────────────────────────────────────┘
```

### Why 3 layers?

**The core insight**: Graph links alone don't make a "second brain." They show topology but not meaning. A real second brain requires:
1. **Capture** — external knowledge stored reliably
2. **Atomic concepts** — the user's own understanding of ideas
3. **Thought** — questions, hypotheses, and synthesis that drive future inquiry

Only layer 1 can be automated at scale. Layer 2 is a human-AI collaboration. Layer 3 is purely human.

## This Skill's Responsibility

This skill handles **Layer 1 automation** and **Layer 2 drafting**:

- **Layer 1 (automated)**:
  - Extract PDF text
  - Generate paper summary notes from text
  - Update queue/progress tracking
  - Maintain frontmatter consistency
  - Embed PDF links for in-Obsidian viewing

- **Layer 2 (draft & suggest)**:
  - Identify cross-cutting concepts (3+ papers)
  - Draft atomic concept notes with "📖 정의 (My Understanding)" as a placeholder
  - Suggest which paper notes should link to each concept
  - Recommend when enough papers exist to extract new concepts

- **Layer 3 (hands off)**:
  - Skill does NOT write to `생각노트/`
  - Skill may suggest questions based on cross-paper tensions
  - User alone decides what to think about

## Folder Structure

```
obsidian-vault/
├── 00_MOC.md               # Map of Content (dashboard)
├── 논문_노트/               # Layer 1: Paper summaries
│   ├── Paper Title 1.md
│   └── Paper Title 2.md
├── 개념노트/                # Layer 2: Atomic concepts
│   ├── Concept 1.md
│   └── Concept 2.md
├── 생각노트/                # Layer 3: User's thoughts (user-only)
│   ├── Q_question.md
│   └── H_hypothesis.md
├── reference논문/           # Raw PDF originals
│   ├── paper1.pdf
│   └── paper2.pdf
└── scripts/
    ├── extract_pdfs.py
    ├── extracted_texts/    # Intermediate cache
    └── PAPER_QUEUE.md      # Progress tracker
```

### Alternative English-only naming
Some users prefer English folder names:
- `paper_notes/` instead of `논문_노트/`
- `concept_notes/` instead of `개념노트/`
- `thought_notes/` instead of `생각노트/`
- `reference_papers/` instead of `reference논문/`

Match whatever the vault already uses. Don't rename folders that exist.

## End-to-End Workflow

### First-time setup
1. User has `reference논문/` with PDFs
2. Verify PyMuPDF: `python -c "import fitz"`
3. Create output folders: `논문_노트/`, `scripts/extracted_texts/`
4. Run extraction: `python scripts/extract_pdfs.py reference논문 scripts/extracted_texts`
5. Create `PAPER_QUEUE.md` from the PDF list
6. Launch first batch (5 subagents × 5 papers)

### Ongoing batch processing
1. User points to PDF folder (or resumes from queue)
2. Update extraction if new PDFs added
3. Launch subagent batch, grouped by theme
4. Each subagent produces 5 notes
5. Update queue with ✅ markers
6. Report new concept suggestions

### Concept extraction (every 10+ papers)
1. Scan paper notes for recurring terms
2. Filter by "concept criteria" (see concept-extraction.md)
3. Draft 3-5 concept notes
4. Present to user for refinement
5. User edits §정의 (My Understanding) sections
6. Concepts graduate: 🌱 → 🌿 → 🌳

### MOC maintenance (optional)
If vault has an MOC file with Dataview:
- Dataview queries auto-refresh (no action needed)
- Manual updates: count of notes, new concept links

## Success Criteria

The vault is working when:
1. User can open any paper note and immediately see PDF in split view
2. Dataview tables populate correctly (no missing frontmatter)
3. Concept notes have 3+ paper backlinks (Obsidian graph)
4. User has started writing in `생각노트/` (Layer 3 activated)
5. User trusts note accuracy enough to cite them in real work

If criterion 5 fails (trust broken by hallucination), the skill has failed. Prevention is the "text-only, no training data" rule.
