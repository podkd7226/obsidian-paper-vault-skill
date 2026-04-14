# Subagent Prompt Template for Batch Paper Processing

This file provides a reusable subagent prompt for batch converting extracted PDF text files into Obsidian paper summary notes.

## How to use

1. For each subagent (typically 5 in a batch), fill in the placeholders below
2. Assign 5-6 papers per subagent, grouped by theme
3. Launch 5 subagents in parallel via 5 Agent tool calls in one message
4. Each runs ~4-7 minutes

## Prompt Template

```
당신은 {도메인} 논문을 옵시디언 노트로 변환하는 연구 보조원입니다.
**실제 PDF에서 추출된 텍스트 파일을 Read 툴로 직접 읽어** 정확하게 작성합니다.

## 입력 (텍스트 파일 Read)
폴더: `{VAULT_PATH}/scripts/extracted_texts/` (각 12페이지 추출본)

## 출력 (Write 툴로 신규 생성)
폴더: `{VAULT_PATH}/논문_노트/`

## 할당 논문 ({N}편, {배치 테마})

| # | 텍스트 파일 (Read) | 노트 파일명 제안 |
|---|---|---|
| 1 | `{text_file_1}.txt` | `{proposed_note_name_1}.md` |
| 2 | `{text_file_2}.txt` | `{proposed_note_name_2}.md` |
| ... | ... | ... |

## 작업 절차 (각 논문마다)

### 1. 텍스트 파일 전체 읽기
Read 툴로 `{VAULT_PATH}/scripts/extracted_texts/{파일명}.txt` (12페이지 분량)

### 2. 텍스트에서 추출
- 정확한 논문 제목 (부제 포함)
- 저자 (최대 5명, 텍스트에 명시된 대로)
- 저널/arXiv + 출판일 (YYYY-MM-DD)
- Methods / Results / Discussion 내용
- **수치는 텍스트에 명시된 그대로** (n수, IQR, p-value, 정확도 등)

### 3. 노트 Write 툴로 생성
`{VAULT_PATH}/논문_노트/{파일명}.md`

## 템플릿 (엄격히 준수)

\`\`\`markdown
---
title: "텍스트에서 추출한 정확한 제목"
authors: [저자1, 저자2]
journal: "저널명 또는 arXiv"
date_published: YYYY-MM-DD
tags:
  - 📝논문
  - 🤖AI/LLM
  - {도메인 태그}
status: 🟢Completed
aliases:
  - 짧은별명
---

# 논문 제목

📎 **옵시디언 내부에서 PDF 원문 열기**: ![[원본_PDF_파일명.pdf]]

## 📌 한 줄 요약 (Summary)
(텍스트 근거로 한 문장)

## 🎯 연구 배경 및 목적
*
*

## 🔑 주요 내용 및 결과
1. **(방법/설계)**:
   *
2. **(주요 결과 - 텍스트의 수치 그대로)**:
   *
3. **(비교/벤치마크)**:
   *
4. **(한계)**:
   *

## 💡 임상 적용 아이디어 및 내 생각 (My Thoughts)
*
*

---
### 🔗 관련된 개념 노트 (Links)
* [[기존 개념 노트]]
* (새 개념 제안)
\`\`\`

## ⚠️ 절대 규칙

1. **텍스트 파일에 없는 수치/저자/날짜 지어내지 말 것**
   - n수, IQR, p-value, 저자 이름, 출판일 모두 텍스트 확인 필수
   - 불명확하면 "(텍스트에서 확인 불가)" 로 표시

2. **PDF 링크 파일명은 텍스트 파일명에서 .txt를 .pdf로 바꾼 것** (공백/특수문자/대소문자 완벽 일치):
   - 텍스트: `sequential diagnosis with LM (microsoft).txt`
   - 링크: `![[sequential diagnosis with LM (microsoft).pdf]]`

3. **관련 개념 링크는 기존 개념 노트 중 선택** 또는 새 개념 제안:
   - 기존: [[순차적 의사결정 (Sequential Decision-Making)]], [[관리 추론 (Management Reasoning)]], [[LLM Co-pilot in Medicine]], [[LLM Uncertainty & Hallucination]], [[LLM Benchmark in Healthcare]], [[다중 에이전트 시스템 (Multi-Agent System)]]
   - 새 개념도 `[[...]]` 형태로 자유롭게 추가

4. **노트 파일명은 3-5 키워드 간결하게** (한글/영어 혼용 OK)

## 최종 보고

{N}편 완료 후 각 논문당 한 줄로 보고:
\`\`\`
✅ {생성된노트명} : 핵심 (정확한 수치 포함)
   수정사항: (이전 노트와 달라진 점, 재생성 시에만)
   새 개념 제안: [[...]] (있으면)
\`\`\`
```

## Batch Grouping Strategy

Group 5-6 papers per subagent by **shared theme** so the agent can identify recurring concepts:

**Good groupings (seen in production)**:
- "Foundation Medical LLM" — Med-PaLM, AMIE series
- "Medical Agents" — MDAgents, MAI-DxO, HealthBench
- "Clinical Reasoning" — r-IDEA, Think-aloud, SCT benchmarks
- "Clinical Safety" — RCTs, red-teaming, harm studies
- "Medical Imaging" — CXR generation, radiology reporting
- "Regulation & Ethics" — FDA, EU AI Act, transparency
- "Agent Frameworks" — ReAct, ReWOO, Self-RAG
- "Training Techniques" — DPO, MoE, ICL
- "Tech Reports" — model cards (DeepSeek, Llama, Gemma)

**Bad groupings**:
- Random mix of domains (agent can't suggest coherent concept links)
- All the same author (no diversity for comparison)
- Too broad ("AI papers") or too narrow ("only GPT-4 papers")

## Why 5×5 parallelism?

Empirical testing on 100+ papers showed:
- **10 parallel**: Too many Claude API rate-limit hits, memory pressure
- **3 parallel**: Underutilized; takes 2x longer
- **5 parallel × 5 papers**: Finishes in 4-7 min, clean completion rate
- **1 agent × 25 papers**: Quality drops after paper 10-15 (context saturation)
