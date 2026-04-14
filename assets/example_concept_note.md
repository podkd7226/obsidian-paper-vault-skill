---
title: "순차적 의사결정 (Sequential Decision-Making)"
type: concept
tags:
  - 🧠개념
  - 🏥ClinicalReasoning
  - 📊Benchmark
aliases:
  - Sequential Decision-Making
  - 순차적 임상 의사결정
  - SDM
related_papers:
  - "[[Agentclinic a multimodal agent benchmark]]"
  - "[[GPT-4 assistance for improvement of physician performance]]"
  - "[[Sequential diagnosis MAI-DxO Microsoft]]"
status: 🌱Seedling
---

# 순차적 의사결정 (Sequential Decision-Making)

## 📖 정의 (My Understanding)
한 번의 객관식 선택이 아니라, **불확실한 정보 속에서 여러 단계에 걸쳐 정보를 수집·평가·결정하는 과정**. 실제 임상의 본질 — 환자 문진 → 검사 선택 → 결과 해석 → 추가 검사/치료 결정 → 경과 관찰 → 재평가가 연속되는 구조.

정적 QA(MedQA, USMLE)와 결정적으로 다른 점:
- 정보가 **한 번에 주어지지 않음** (의사가 능동적으로 캐내야 함)
- 이전 단계의 결정이 다음 단계의 선택지를 제약함 (path-dependent)
- **무엇을 묻지 않았는지**가 성과를 좌우함 (asymmetric information gathering)

## 🌐 왜 중요한가
의료 AI 벤치마크의 "USMLE 90점 신화"를 무너뜨리는 핵심 개념. AI가 객관식에서 아무리 잘해도, 정보를 **스스로 수집**하고 **순차적으로 누적**하며 결정해야 하는 실제 진료에서는 성능이 **최대 1/10 수준까지 급락**.

즉, **벤치마크 성능 ≠ 임상 성능** 차이를 설명하는 가장 강력한 프레임.

## 📚 논문별 관점
- **[[Agentclinic a multimodal agent benchmark]]**: 동일 MedQA 문제를 정적/순차적 두 방식으로 풀게 했을 때, 순차적 형태에서 진단 정확도가 **최대 10배 저하**. 다중 에이전트(환자/의사/측정/중재자) 환경으로 이 현상을 정량화.
- **[[GPT-4 assistance for improvement of physician performance]]**: RCT 설계 시 "실제 환자 사례를 **순차적으로** 제공"을 명시. 데이터를 한 번에 주지 않고 단계별로 공개한 것 자체가 관리 추론 평가의 전제.
- **[[Sequential diagnosis MAI-DxO Microsoft]]**: NEJM-CPC 304케이스를 순차적 질문·검사 게임(SDBench)으로 변환. MAI-DxO 오케스트레이터가 o3와 결합 시 85.5% 정확도 (일반의 20%의 4배).

## 🔗 관련 개념
- [[관리 추론 (Management Reasoning)]] — 순차적 의사결정이 누적되어 만들어지는 상위 역량
- [[LLM Benchmark in Healthcare]] — 정적 QA 벤치마크의 한계를 드러내는 잣대
- [[LLM Uncertainty & Hallucination]] — 단계마다 불확실성이 누적됨

## ❓ 열린 질문 (Open Questions)
- 순차적 환경에서 LLM이 약해지는 **정확한 원인**은? (컨텍스트 유지 실패? 능동적 질문 생성 약함? 사전확률 업데이트 미흡?)
- MAI-DxO가 의사의 4배 성능을 낸 메커니즘 vs AgentClinic에서 LLM이 10배 떨어진 이유 — 오케스트레이션 유무가 결정적인가?
- 인간 의사도 순차적 의사결정에서 체계적 오류(premature closure, anchoring)를 보이는데, LLM의 오류 패턴과 **겹치는가 다른가**?

## 📝 업데이트 로그
- 2026-04-05: 초안 (AgentClinic, GPT-4 assistance, MAI-DxO 3편 기반)
