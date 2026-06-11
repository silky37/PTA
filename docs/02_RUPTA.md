# RUPTA: Robust Utility-Preserving Text Anonymization Based on Large Language Models

- **arXiv**: 2407.11770 (Yang, Zhu, Gurevych — TU Darmstadt UKP Lab / Queen's Univ.), **ACL 2025 Main**
- **코드**: https://github.com/UKPLab/acl2025-rupta
- **한 줄 요약**: 프라이버시 평가자(P-Evaluator) / 유틸리티 평가자(U-Evaluator) / 옵티마이저의 3-LLM 반복 루프로 사전식(lexicographic) 최적화 익명화를 수행하고, 그 결과를 **SFT+DPO로 소형 모델에 증류**.

---

## 1) 배경 (해결하려는 문제)

- **LLM에 의한 재식별 위협**: *"Existing techniques face the emerging challenges of the re-identification ability of large language models (LLMs), which have shown advanced capability in memorizing detailed information and reasoning over dispersed pieces of patterns to draw conclusions."* Staab et al. (2024a)이 LLM의 고정밀 재식별을 최초 입증.
- **프라이버시-유틸리티 트레이드오프**: 당시 SoTA인 Adversarial Feedback(AF, Staab et al. 2024b)은 재식별은 잘 막지만 *"it may eliminate the information crucial for the downstream task"* — 과잉 익명화.
- 기존 접근별 한계 (논문 주장):
  - **NER/시퀀스 라벨링** (Azure AI Language 등): *"do not account for non-predefined sensitive information and apply uniform masking to all detected data, lacking flexibility"* — LLM 공격에 무력 (Azure SR 78.24).
  - **PPDP** (k-anonymity 등): 민감 엔터티가 이미 탐지됐다고 비현실적으로 가정.
  - **DP 리라이팅**: fidelity 손상 과다.
  - **LLM 마스킹** (DEID-GPT, Self-Disclosure): *"not able to adequately defend against re-identification attacks from LLMs."*
- 공통 한계 자인: *"a critical limitation of our method, as well as all NLP-based anonymization approaches, is the absence of formal guarantees of the privacy protection level."*

## 2) Task 정의 (입출력·데이터 포맷)

- **정식화**: 사전식 최적화 — `lex max F(x) = [f_p(x), f_u(x)]` (프라이버시 f_p가 유틸리티 f_u보다 엄격히 우선). 입력: 원문 x₀ (+최적화 중 정답 신원 y, downstream 라벨 c 사용). 출력: **리라이팅된**(마스킹이 아닌) 익명화 텍스트.
- **데이터셋**:
  - **DB-bio** (신규 구축): DBpedia Classes 기반 유명인 전기. 24개 3단계 직업 라벨(Chess Player, Astronaut, Chef 등) = utility 분류 task. 200–700단어, 영어. **1,938 train / 243 val / 239 test**. 인물 이름 = 정답 신원. LLM이 위키 인물을 암기했으므로 공격 성공률의 **상한**을 제공.
  - **PersonalReddit (PR)** (Staab et al.): 525개 human-verified 합성 Reddit 댓글 + 사용자 프로필 (318 train / 207 test). occupation = task 라벨, gender/location 등 = 민감 속성 (암시적).
- **인스턴스 형태**: 평균 234토큰 전기 단락 (이름·날짜·장소·소속 포함) → 신원 특정 요소는 일반화/제거하되 직업 단서는 보존한 유창한 리라이팅. 예 (Fig. 6): "father" → "family member"로 일반화하며 직업 관련 구문 유지.
- **평가**:
  - 프라이버시: **SR**(Success Rate; 적대 LLM이 유사 후보들 중 정답 신원 선택, ↓), **CS**(confidence score, ↓)
  - 유틸리티: **원본으로 학습한 분류기(BERT/RoBERTa-large)를 익명화 테스트셋에 적용**한 Acc/F1 하락폭 (OOD-shift 측정 프레임)
  - 인간 평가: 의미 보존·유창성 5점 척도

## 3) 방법론

**3-컴포넌트 반복 루프** (T=5 iterations, K=10, 백본 GPT-4):

1. **P-Evaluator**: LLM이 top-K 재식별 후보 생성 → 정답이 K 내에 있으면 그 **순위가 privacy score p_t**, 없으면 K+1(최대). 추가로 *"provide natural language feedback f_t, detailing the clues that led to the correct inference"* — 재식별 단서를 자연어 피드백으로 출력. **K가 민감도 조절 다이얼**: *"the value of K serves as a parameter that adjusts the sensitivity of the privacy evaluation."*
2. **U-Evaluator**: 익명화 텍스트 + 정답 라벨 c를 받아 라벨 연결 가능성에 대한 confidence u_t 산출. 모듈식: *"the U-Evaluator can be instantiated with the actual model employed in the downstream task."*
3. **Optimizer**: 과거 (x_i, p_i, u_i) 이력의 **memory module** + P-Evaluator 피드백을 받아 리라이팅. **2모드**: privacy 미달이면 익명화 강화(I_pr), privacy가 최대치에 도달하면 *"optimize the utility level without compromising the achieved privacy objective value"* (I_ur)로 전환.

**SLM 증류** (비용 문제: 단락당 76.38초, 3,846 prompt + 697 completion 토큰):
1. GPT-4 teacher로 RUPTA 실행, 최적화 **궤적(trajectory)** 수집.
2. **SFT**: 최종 익명화 결과로 instruction tuning ("Please anonymize the following biography:").
3. **DPO**: *"intermediate optimization results... can be assumed less preferred than the final optimization result"* — 중간 결과(rejected) vs 최종 결과(chosen) 선호쌍 구성.
- Student: **Llama-3-8B-Instruct, Phi-3 Mini**. QLoRA (r=32, α=64, 4-bit, 7 epochs, A100 80GB 1장).

## 4) Contribution 및 결과

1. LLM 세팅에서 익명화-유틸리티를 종합 연구한 최초 작업 (주장).
2. RUPTA 프레임워크 + SLM 증류 레시피.
3. DB-bio 벤치마크 공개.

**DB-bio 핵심 수치 (SR↓ / Acc↑)**: Original 100/99.58 · Azure 78.24/92.47 · AF 52.91/**92.02** · **RUPTA(GPT-4) 52.67/96.02** — AF와 같은 프라이버시에서 **유틸리티 +4pt**. **PR**: AF는 SR 35.40이지만 Acc 21.26으로 붕괴, RUPTA는 SR 35.75에 Acc 35.75.

**증류 결과 (DB-bio)**: Llama-3-8b zero-shot SR 69.38 → **+SFT 56.90 (Acc 96.33)** → **+DPO 51.03** (teacher 52.67보다 나은 프라이버시, 단 Acc 93.28로 하락). 교훈: **DPO는 프라이버시를 더 조이지만 utility를 해칠 수 있음** ("could harm the downstream task performance").

**Method transfer**: DEID-GPT/SD를 RUPTA optimizer로 감싸면 SR 77→53 — **평가자-피드백 루프 자체가 핵심 성분**임을 입증.

## 5) PTA 적용성 평가

### 적절한 요소 (5편 중 가장 직접적으로 재사용 가능)
- **증류 레시피**: "강한 LLM의 반복 최적화 궤적 → SFT(최종 결과) + DPO(중간 vs 최종 선호쌍)"는 **사람 라벨 없이** 선호 데이터를 만드는 방법으로, PTA 학습 데이터 구축의 핵심 후보. 3.8B(Phi-3 Mini)급 소형 모델이 GPT-4 수준에 근접함을 정량 입증 — 가드레일 크기 모델의 실현 가능성 근거.
- **LLM-as-privacy-evaluator**: top-K 순위 기반 graded risk score + "재식별 단서를 설명하라"는 피드백 프롬프트 → PTA의 **설명 가능한 리스크 스코어링 / 감사 로그** 컴포넌트, 그리고 평가(red-team) 프로토콜로 차용.
- **평가 프로토콜**: "원본 학습 분류기를 익명화 출력에 적용해 utility 하락 측정" + "LLM 공격자 SR" 조합은 PTA 평가 체계의 골격으로 적합.
- **핵심 실증 교훈**: NER/regex급 도구(Azure류, Presidio 포함)는 GPT-4 공격자 앞에서 SR 77–78%를 허용하고 암시적 PII는 거의 못 잡음 — **PTA는 entity recall만이 아니라 LLM 추론 공격 기준으로 평가해야 한다**는 근거.

### 부적절한 요소
- **도메인 미스매치**: DB-bio는 공격자 LLM이 **암기한** 유명인 전기 — 기업 텍스트(고객/직원/티켓)는 비암기 대상이라 SR 메트릭과 위협 모델이 직접 이전 불가. 저자 자인: 공격 성공률의 "upper bound"일 뿐.
- **런타임에 정답 필요**: P-Evaluator는 정답 신원 y, U-Evaluator는 task 라벨 c를 요구 — 신규 입력엔 없음. 속성 추론 프록시로 대체 필요.
- **비용/지연**: 234토큰 단락에 ~76초 — 인라인 가드레일로는 불가. 증류된 student의 single-pass만 운영 가능.
- **span 어노테이션 부재**: 문서 단위 리라이팅 task라 span 탐지기 학습 라벨은 안 나옴.

### 결론
PTA에 가장 많이 기여하는 논문. **(a) teacher 루프 → SFT+DPO 증류, (b) top-K 순위형 프라이버시 평가자, (c) train-on-original/test-on-anonymized 평가**를 가져오되, 벤치마크는 자체 도메인 데이터로 재구축하고 SR 대신 속성 추론 공격을 사용.
