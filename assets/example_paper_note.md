---
title: "Clinical Reasoning of a Generative Artificial Intelligence Model Compared With Physicians"
authors: [Stephanie Cabral, Daniel Restrepo, Zahir Kanjee, Philip Wilson, Adam Rodman]
journal: "JAMA Internal Medicine"
date_published: 2024-04-01
tags:
  - 📝논문
  - 🤖AI/LLM
  - 👨‍⚕️ClinicalReasoning
  - 📊HeadToHead
status: 🟢Completed
aliases:
  - GenAI-vs-Physicians-Reasoning
  - r-IDEA
---

# Clinical Reasoning of a Generative Artificial Intelligence Model Compared With Physicians

📎 **옵시디언 내부에서 PDF 원문 열기**: ![[clinical reasoning of a generative AI model compared with physicians.pdf]]

## 📌 한 줄 요약 (Summary)
수정된 IDEA 평가도구(R-IDEA)를 활용한 단면 연구에서, **GPT-4의 임상 추론 점수(중앙값 10/10)가 지도전문의(9/10) 및 전공의(8/10)보다 통계적으로 유의미하게 우수**하나, '부정확한 추론(incorrect clinical reasoning)' 비율은 오히려 전공의보다 높았다는 JAMA Internal Medicine 단면 연구.

## 🎯 연구 배경 및 목적
* LLM이 최종 진단 정답 맞추기(Final Diagnosis)에서 우수함은 입증되었으나, **추론 과정(Reasoning Process) 자체의 질을 의사와 직접 비교한 연구는 부족**.
* 감별진단 생성 단계, 사후 검사 전략 단계 등 IDEA 프레임워크의 세부 단계에서 GPT-4가 어떻게 수행하는지 확인하고자 함.

## 🔑 주요 내용 및 결과
1. **연구 설계**:
   * 20개의 임상 사례 (iterative clinical vignettes)를 기반으로 단면 연구 (cross-sectional).
   * Boston 2개 academic medical centers에서 **지도전문의(attendings) 21명 + 전공의(residents) 18명** 모집 (2023.7-8).
   * 총 232개 섹션 응답 수집, 평가자 3명이 blinded 채점 (Cohen weighted κ = 0.61).
2. **주요 결과 (R-IDEA)**:
   * **Chatbot 중앙값: 10점** (IQR 9-10)
   * **지도전문의 중앙값: 9점** (IQR 6-10)
   * **전공의 중앙값: 8점** (IQR 4-9)
   * Chatbot vs 지도전문의 **P = .002**, vs 전공의 **P < .001**
3. **부정확 추론 비율 (중요한 반전)**:
   * **Chatbot 13.8% > 전공의 2.8% (P = .04)**
   * Chatbot vs 지도전문의 12.5% (P = .89, 차이 없음)
   * 즉, GPT-4는 "평균 우수 + 개별 오류 상존"의 이중 얼굴.
4. **Cannot-miss 진단 포함률**:
   * Chatbot 66.7% (50-100%), 지도전문의 50.0% (27.1-100%), 전공의 66.7% (33.3-81.2%)

## 💡 임상 적용 아이디어 및 내 생각 (My Thoughts)
* **"점수"와 "안전성"의 분리**: 평균 점수는 GPT-4가 높지만, 부정확 추론 비율은 전공의보다 오히려 높다는 것은 **LLM의 이중적 얼굴**을 보여줌. 교육용 시뮬레이터로는 유용하나, 독립 판단자로는 위험.
* **R-IDEA 프레임워크의 가치**: 단순 최종 진단이 아닌 **추론 과정 단계별 평가**라는 접근법은 향후 LLM 검증의 표준이 되어야 함.
* **표본의 한계**: 각 의사 1명당 1 케이스, 챗봇은 20 케이스 전부 응답 — 이 비대칭성이 통계 결과에 어떤 영향을 줬는지 추가 분석 필요.

---
### 🔗 관련된 개념 노트 (Links)
* [[관리 추론 (Management Reasoning)]]
* [[LLM Benchmark in Healthcare]]
* [[LLM Co-pilot in Medicine]]
* [[r-IDEA 평가도구]]
