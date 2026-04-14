# Atomic Concept Note Extraction

This file describes how to extract atomic concept notes (2층) from a body of paper summary notes (1층).

## When to Extract Concepts

**After** 10+ paper notes exist in the vault. Before this threshold, there's not enough cross-reference material.

**Triggers for extraction**:
- User asks "what concepts should I extract?"
- User just finished a batch and wants to level up the vault
- You notice 3+ paper notes reference the same unlinked idea
- User wants to prepare for writing/research/exam

## Criteria for a Concept Note

A phrase/idea qualifies as an atomic concept note if:

1. **Appears in 3+ paper notes** (cross-cutting)
2. **Has pedagogical value** — a student could learn something from the note
3. **Has multiple perspectives** — different papers treat it differently
4. **Is stable** — not a transient trend term
5. **Requires synthesis** — not just a definition lookup

### Good concept candidates
- `순차적 의사결정 (Sequential Decision-Making)` — cross-cuts benchmarks, agents, reasoning
- `관리 추론 (Management Reasoning)` — distinct from diagnostic reasoning
- `LLM Co-pilot in Medicine` — usage pattern seen across many papers
- `LLM Uncertainty & Hallucination` — technical safety concept
- `다중 에이전트 시스템 (Multi-Agent System)` — architecture pattern

### Bad concept candidates (stub pages, not concepts)
- `GPT-4` — just a model reference, no synthesis needed
- `MedQA` — dataset stub, not a concept
- `Claude 3.5` — entity, not a concept
- `Nature Medicine` — journal, not a concept
- `chain of thought` — technique name (borderline — OK if user wants it)

## Extraction Process

### Step 1: Scan paper notes for common terms

```bash
# Count tag/concept mentions across all paper notes
grep -h "\[\[" 논문_노트/*.md | sort | uniq -c | sort -rn | head -30
```

Or launch a subagent to read all paper notes and report concept frequency.

### Step 2: Filter by criteria

Eliminate entity references (models, datasets, journals). Keep concepts that pass all 5 criteria above.

### Step 3: Draft concept notes in batches

For each candidate concept, create a draft following the template in `templates.md`. Include:
- 3+ papers that mention it
- Synthesized definition in user's own words
- Comparison of how different papers treat it
- 2-3 open questions

### Step 4: User review and refinement

Present drafts to user. User modifies **§ 📖 정의 (My Understanding)** and **§ 💡 My Thoughts**-equivalent sections to reflect their own thinking. This is essential — without user modification, it's not truly a 2nd layer atomic note.

## Concept Note Growth Stages

```
🌱 Seedling  →  🌿 Growing  →  🌳 Mature
  (draft)      (refined)       (authoritative)
  3 papers     5-10 papers     10+ papers
  AI-written   User-edited     User-authored
  intro        synthesis       stance
```

When a concept note is first created by this skill, it should be 🌱 Seedling. Users transform it to 🌿/🌳 through their own edits.

## Avoiding Concept Sprawl

Not every mention = new concept. Signs of sprawl:
- 50+ concept notes exist but user hasn't edited any → slow down
- Many concepts have only 1 paper link → wait for more papers
- Concepts overlap heavily (e.g., "CoT", "CoT reasoning", "Chain-of-Thought") → merge

**Rule of thumb**: 1 new concept note per 5-7 new paper notes is healthy. More than that = concept inflation.

## Example: Extraction from 10 Medical AI Papers

Given 10 papers about medical LLMs, typical concept extraction:

| Paper Note | Concepts Mentioned |
|---|---|
| AgentClinic | sequential decision-making, multi-agent, bias simulation |
| GPT-4 RCT | management reasoning, LLM co-pilot, clinical trial |
| Med-Gemini | uncertainty-guided search, multimodal, RAG |
| AMIE DDx | differential diagnosis, OSCE, self-play |
| MAI-DxO | sequential diagnosis, cost-aware, multi-agent |
| R-IDEA | clinical reasoning, physician comparison |
| Medprompt | prompt engineering, few-shot, ensemble |
| MAIRA-2 | radiology report, grounded generation |
| HealthBench | physician rubric, LLM-as-judge |
| Superhuman o1 | reasoning LLM, NEJM CPC |

**Extracted concepts** (appearing 3+ times):
1. 순차적 의사결정 (Sequential Decision-Making) — AgentClinic, MAI-DxO, clinical reasoning notes
2. 관리 추론 (Management Reasoning) — GPT-4 RCT, management empirical, clinical reasoning
3. LLM Co-pilot in Medicine — GPT-4 RCT, HealthBench, Medprompt
4. LLM Uncertainty & Hallucination — Med-Gemini, Medprompt, AMIE
5. LLM Benchmark in Healthcare — AgentClinic, HealthBench, NEJM CPC
6. 다중 에이전트 시스템 (Multi-Agent System) — AgentClinic, MAI-DxO, MDAgents

**Not extracted** (entity references):
- GPT-4, o1, Med-PaLM 2 (models)
- MedQA, NEJM CPC (datasets)
- OSCE (evaluation format)
- Google, Microsoft (orgs)
