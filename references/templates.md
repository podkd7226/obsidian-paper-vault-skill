# Note Templates

This file contains the exact templates to use for paper summary notes (1층) and atomic concept notes (2층). Match these exactly for Dataview compatibility.

## 1. Paper Summary Note Template (1층 Capture)

Save to `논문_노트/{short_descriptive_title}.md`

```markdown
---
title: "정확한 논문 원제목 (부제 포함)"
authors: [저자1, 저자2, 저자3]
journal: "저널명 또는 arXiv:XXXX.XXXXX"
date_published: YYYY-MM-DD
tags:
  - 📝논문
  - 🤖AI/LLM
  - 🏥ClinicalReasoning
status: 🟢Completed
aliases:
  - ShortAlias
  - 한글별명
---

# 논문 제목 (한글 의역 또는 원제)

📎 **옵시디언 내부에서 PDF 원문 열기**: ![[정확한_원본_PDF_파일명.pdf]]

## 📌 한 줄 요약 (Summary)
한 문장으로 이 논문의 핵심 주장(누가, 무엇을, 어떻게, 얼마나).

## 🎯 연구 배경 및 목적
* 기존 연구의 한계
* 이 논문이 해결하려는 문제
* 연구 가설 (있으면)

## 🔑 주요 내용 및 결과
1. **(방법/설계)**:
   * n수, 데이터셋, 평가 방법 (텍스트 인용)
2. **(주요 결과)**:
   * 구체적 수치 (텍스트에 명시된 것만)
   * 예: "Accuracy 91.1%", "p<0.001", "median 10 (IQR 9-10)"
3. **(비교/벤치마크)**:
   * 경쟁 모델 또는 baseline 대비
4. **(한계/향후 방향)**:
   * 저자가 명시한 한계

## 💡 임상 적용 아이디어 및 내 생각 (My Thoughts)
* **(독자 관점 시사점 1)**: (저자가 쓴 것이 아닌 독자 입장에서의 함의)
* **(시사점 2)**:

---
### 🔗 관련된 개념 노트 (Links)
* [[기존 개념 노트]]
* [[새 개념 제안]] (처음 등장 시)
```

### Critical Rules for Paper Notes

1. **Frontmatter field names are fixed** — `title`, `authors`, `date_published`, `journal`, `tags`, `status`, `aliases`. Don't rename.

2. **`authors` is a YAML list**: `[A, B, C]` — max 5 entries, add `et al.` if more.

3. **`date_published` format**: `YYYY-MM-DD`. If only year, use `YYYY-01-01` with a note.

4. **`tags` use emoji prefixes** (see tag-vocabulary.md).

5. **Status**: Always `🟢Completed` when the note is fully written with verified text content.

6. **PDF embed link is MANDATORY**: `![[exact_pdf_filename.pdf]]` — first line after the H1 title. Exact filename from source, including spaces and special characters.

7. **Numeric values must come from extracted text** — never from training data knowledge.

---

## 2. Atomic Concept Note Template (2층 Atomic)

Save to `개념노트/{개념 이름}.md`

```markdown
---
title: "개념 이름 (한글/영문 혼용 가능)"
type: concept
tags:
  - 🧠개념
  - (도메인 태그)
aliases:
  - 다른이름
  - AlternativeName
related_papers:
  - "[[논문노트1]]"
  - "[[논문노트2]]"
  - "[[논문노트3]]"
status: 🌱Seedling | 🌿Growing | 🌳Mature
---

# 개념 이름

## 📖 정의 (My Understanding)
(내 말로 정리한 이 개념의 핵심. 교과서 정의가 아니라 독자가 이해한 방식.)

## 🌐 왜 중요한가
(해당 도메인에서 이 개념이 왜 중요한지. 저자의 주장이 아닌 독자의 판단.)

## 📚 논문별 관점
- **[[논문A]]**: 이 논문에서 개념을 어떻게 다루는가 (구체적 인용 포함)
- **[[논문B]]**: 다른 각도/방법론
- **[[논문C]]**: 상반된 주장이나 보완 관점

## 🔗 관련 개념
- [[다른 atomic 개념]] — 연결 방식 설명
- [[또 다른 개념]] (미작성) — 아직 만들지 않았지만 관련됨

## ❓ 열린 질문 (Open Questions)
- (이 개념과 관련해 아직 답이 없는 질문)
- (후속 논문에서 답을 찾아야 할 것)

## 📝 업데이트 로그
- YYYY-MM-DD: 초안 ({N}개 논문 기반)
- YYYY-MM-DD: (업데이트 내용)
```

### Critical Rules for Concept Notes

1. **`type: concept`** in frontmatter distinguishes from paper notes.

2. **Status lifecycle**:
   - 🌱Seedling: 초안, 3개 논문 기반
   - 🌿Growing: 5+ 논문 기반, 독자 관점 추가됨
   - 🌳Mature: 10+ 논문 통합, 독자적 해석 확립

3. **정의는 반드시 독자의 언어로** — 논문에서 복사 금지. 이것이 2층의 본질.

4. **`related_papers`는 YAML 리스트의 Obsidian 링크 형식**: `"[[paper note title]]"` (따옴표 필수).

5. **열린 질문 섹션은 빈 채로 두지 말 것** — 최소 1-2개 작성 (이것이 3층 생각노트의 씨앗).

---

## 3. Note Filename Conventions

### Paper notes (`논문_노트/`)
- Format: 3-5 keyword concepts, space-separated
- Korean/English mix OK
- Examples:
  - ✅ `Clinical reasoning GenAI vs physicians.md`
  - ✅ `MAIRA-2 grounded radiology report.md`
  - ✅ `순차 진단 Microsoft MAI-DxO.md`
  - ❌ `towards accurate differential diagnosis with LLM clinicopathological NEJM.md` (PDF 원제 그대로)
  - ❌ `paper_001.md` (의미 없는 이름)

### Concept notes (`개념노트/`)
- Format: 개념명 (한글 우선)
- Include English alias in parentheses if common
- Examples:
  - ✅ `순차적 의사결정 (Sequential Decision-Making).md`
  - ✅ `관리 추론 (Management Reasoning).md`
  - ✅ `LLM Co-pilot in Medicine.md` (영문 주도 개념)
  - ❌ `Decision Making.md` (너무 일반적)
  - ❌ `SDM.md` (약어만)
