# Tag Vocabulary

Consistent tags keep the Obsidian vault's graph view and Dataview queries clean. Use these emoji-prefixed tags rather than inventing new ones.

## Paper Type (always add one)
- `📝논문` — academic paper (main marker)
- `📰Article` — blog post, news article, whitepaper
- `📘Guide` — tutorial, how-to, reference guide
- `🧪TechReport` — model technical report / system card

## Note Type
- `🧠개념` — atomic concept note (2층)
- `💭생각` — thought note (3층)
- `🗺️MOC` — Map of Content
- `📚Reference` — reference/glossary

## AI Technology
- `🤖AI/LLM` — general LLM papers
- `🤖AI/GPT4` — GPT-4 specific
- `🤖AI/Claude` — Claude specific
- `🤖AI/Gemini` — Gemini specific
- `🤖AI/Llama` — Llama family
- `🤖AI/DeepSeek` — DeepSeek family
- `🤖AI/AMIE` — Google AMIE

## Clinical Domain
- `🏥ClinicalSimulation` — simulated clinical environments
- `🏥ClinicalReasoning` — diagnostic/management reasoning
- `🏥ClinicalTrial` — RCTs, controlled trials
- `🏥ClinicalApplication` — real-world deployment studies
- `🏥DifferentialDiagnosis` — DDx-focused
- `🏥NEJM` — NEJM CPC or similar case conferences

## Technical Approach
- `🧬RAG` — retrieval-augmented generation
- `🤝MultiAgent` — multi-agent systems
- `🤝Agent` — single-agent frameworks
- `🔤Prompting` — prompt engineering
- `🎓Training` — pre/post-training techniques
- `🧠Reasoning` — reasoning models (CoT, o1, R1)
- `👁️Multimodal` — vision-language, audio

## Evaluation / Safety
- `📊Benchmark` — benchmark-focused
- `📊Evaluation` — evaluation methodology
- `📊HeadToHead` — model A vs model B
- `🏆SoTA` — claims state-of-the-art
- `⚠️Safety` — safety-focused
- `🛡️RedTeam` — red-teaming, adversarial
- `⚖️Regulation` — FDA, EU AI Act, regulatory

## Specific Capability
- `🤔ManagementReasoning` — 관리 추론
- `👨‍⚕️ClinicalReasoning` — 임상 추론 (alternate)

## Adding New Tags

Before creating a new tag:
1. Check if an existing tag covers it
2. If truly new, keep the emoji+PascalCase convention: `📊NewConcept`
3. Avoid redundancy: `🏥Medicine` is implied — don't add to every medical paper
4. Maximum 4-5 tags per note (quality over quantity)

## Tag Organization Principle

Tags should help **discover** and **filter** notes. They're not metadata dumps.

**Good**: 3 well-chosen tags that let Dataview slice the vault productively
**Bad**: 10 tags that just describe every aspect of the paper (that's what the summary is for)
