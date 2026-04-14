# 📋 Paper Processing Queue

> Tracks PDF → paper note conversion status. Enables resumable batches.
> 상태: ✅완료 / 🟡진행중 / ⬜대기 / ⏭️스킵

**작업 지시**: Claude에게 "PAPER_QUEUE.md에서 ⬜ N개를 subagent로 처리해줘"

---

## 📊 전체 현황
- 총 PDF: N개
- ✅ 완료: M개
- ⏭️ 스킵: S개 (supplement/중복/non-PDF)
- ⬜ 대기: P개

---

## 🟢 Priority 1: Core Papers (예: 의료 LLM 핵심)

| 상태 | PDF 파일명 | 비고 |
|---|---|---|
| ✅ | paper1.pdf | 핵심 요약 |
| ⬜ | paper2.pdf | |
| ⬜ | paper3.pdf | |

## 🟢 Priority 2: Specialty Papers

| 상태 | PDF 파일명 | 비고 |
|---|---|---|
| ⬜ | specialty1.pdf | |

## 🟢 Priority 3: Supporting Literature

| 상태 | PDF 파일명 | 비고 |
|---|---|---|
| ⬜ | supporting1.pdf | |

---

## ⏭️ 스킵 대상

**Supplements (본 논문 부록):**
- paper1-supplement.pdf

**중복:**
- paper1_v2.pdf (원본 이미 처리)

**Non-PDF:**
- data.xlsx

---

## 🔄 작업 프로세스

1. 이 파일에서 ⬜ 상태 N개 선택 (우선순위대로)
2. 테마별로 5-6편씩 그룹화
3. 5개 subagent 병렬 투입 (각 5-6편)
4. 완료 후 상태를 ✅로 업데이트
5. 새 개념은 `개념노트/`에 제안

## 📝 배치 로그

- YYYY-MM-DD: Batch 1 (25편) — {테마}
- YYYY-MM-DD: Batch 2 (25편) — {테마}
