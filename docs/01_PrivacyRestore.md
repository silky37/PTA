# PrivacyRestore: Privacy-Preserving Inference in LLMs via Privacy Removal and Restoration

- **arXiv**: 2406.01394 (Zeng et al., 화남이공대/HKUST)
- **코드**: https://github.com/wjw136/PrivacyRestore
- **한 줄 요약**: 사용자가 지정한 민감 스팬을 입력에서 **삭제**해 서버로 보내고, 삭제된 정보의 의미를 **restoration vector(활성화 스티어링)**로 추론 시점에 복원하는 프라이버시 보존 추론 프로토콜.

---

## 1) 배경 (해결하려는 문제)

- 클라우드 LLM 추론 시 사용자 입력의 민감정보(의료기록, 법률 사건 정보)가 노출됨. 논문 원문: *"When interacting with LLMs deployed on cloud platforms, users' inputs may contain sensitive data, such as medical records and legal case details."* 암호화만으로는 부족 — *"encrypted inputs will be decrypted on the server and the server itself may be vulnerable"* (2024 Change Healthcare 유출 1억 명 사례 인용).
- 기존 접근의 한계:
  - **SMPC(보안 다자간 연산)**: *"SMPC incurs significant inference time overhead, rendering it impractical for real-time LLM applications."* (RoBERTa-Base 추론에 168.43초)
  - **단어 수준 DP(d_χ-privacy)**: *"DP-based methods inevitably degrade the performance of downstream tasks due to noise injection... as the text length grows, word-level privatization will lead to significant performance degradation"* — **privacy budget의 선형 증가** 문제.
- 설계 동기가 된 두 가지 관찰:
  1. 민감정보는 대부분 연속 토큰 시퀀스인 **"privacy span"**에 국한됨 (예: "HIV", "fever and diarrhea").
  2. privacy span은 소수 유형에 집중된 **long-tailed 분포**를 보임 → 사전 정의된 핵심 span type 집합으로 커버 가능.

## 2) Task 정의 (입출력·데이터 포맷)

- **세팅**: 서버(LLM 가중치 보유) vs 클라이언트(privacy span 포함 입력 보유). Span은 사용자가 직접 지정 — *"should be identified by the user itself according to the principle of 'Information Self-Determination Right'"*.
- **입력 → 출력**: 클라이언트는 (i) privacy span을 전부 삭제한 불완전 쿼리 q̂ + (ii) 노이즈가 더해진 단일 **meta restoration vector** R을 전송 → 서버 LLM이 진단/법률 판단을 생성.
- **자체 구축 데이터셋 3종**:

| 데이터셋 | 규모 (전체/학습/검증/평가) | span 유형 수 | span 수 |
|---|---|---|---|
| Pri-DDXPlus (의료) | 7,759 / 5,901 / 309 / 1,549 | 149 | 46,179 |
| Pri-NLICE (의료) | 4,062 / 3,282 / 130 / 650 | 64 | 18,241 |
| Pri-SLJA (법률) | 3,901 / 3,117 / 130 / 654 | 142 | 10,418 |

- **구축 4단계** (Appendix J.1): ① GPT-4로 증상/사건 정보를 민감도 5단계 분류, 3 초과를 privacy span으로 정의 → ② GPT-4로 쿼리 다양성 리라이팅 → ③ 정답 1 + 오답 3 보기 부여(MC 평가용) → ④ span 유무에 따른 출력분포 KL divergence가 높은 샘플만 필터링.
- **학습 인스턴스 예시** (Fig. 4):
  - 완전 입력 I: *"I have a history of chronic pancreatitis, diabetes, and obesity. My family has a history of pancreatic cancer. … What is the likely diagnosis?"* → 정답 a: pancreatic cancer
  - 불완전 입력 Î: *"I experienced the symptoms of cough, nausea. … What is the likely diagnosis?"* → 오답 â: respiratory tract infection
  - ORPO 손실로 (Î + 복원벡터) 조건에서 a를 선호, â를 비선호하도록 학습.

## 3) 방법론

**(A) 오프라인 준비 단계 (서버)**
1. **Privacy span type core set** 사전 정의 (long-tail 분포 근거).
2. **Edited heads 식별**: 각 (span type c, attention head h)에 대해 마지막 토큰 hidden state로 binary linear probe 학습 → 정확도 높은 head가 해당 type과 강한 상관 → type별 top-K head 선정.
3. **Common Top-K Selector**: type별 top-K 집합을 노출하면 *"an attacker could infer the presence of a specific privacy span type"* → 전체 type에 걸친 공통 head 집합 H_k로 병합 (Algorithm 1).
4. **Restoration vector 학습**: (type c, head h)별 학습 가능 벡터 r_h^c. *"The restoration vectors constitute the only trainable parameters... while the LLM weights remain fixed"* → plug-and-play. **ORPO loss**(SFT + 선호 정렬)로 5 epoch 학습.

**(B) 추론 단계**
1. (클라이언트) BERT-base + MLP 분류기로 span을 사전 정의 type으로 분류 (예: "My stools sometimes is black" → `black stools` type).
2. **AWA (Attention-aware Weighted Aggregation)**: 각 span의 가중치 = BERT attention 평균 수신량 w_s → 가중합 후 L2 정규화 Z → d_χ-privacy 노이즈 N 추가해 meta vector R = Z + N 전송. 단일 벡터 전송 이유: *"it prevents potential information leakage regarding the quantity of privacy-sensitive segments."*
3. (서버) **활성화 스티어링**: H_k의 각 head 출력에 ū_h = u_h + ‖u_h‖₂ · R_h 주입 (Eq. 4). 샘플링 디코딩(T=1.0)으로 출력도 Exponential Mechanism 보호.
4. **이론 보장** (Thm 5.1): Z가 정규화되어 있어 privacy budget이 **텍스트 길이와 무관하게 2ε** (단어 수준 DP는 nε) — 선형 증가 문제 해결.

- **모델**: 서버 백본 Llama2-chat-7b (13b ablation), 클라이언트 BERT-base, ε=75, K=125~175 heads.

## 4) Contribution 및 결과

1. 활성화 스티어링 기반 plug-and-play 프라이버시 보호 추론 방법 (LLM 가중치 동결, 복원벡터만 학습).
2. AWA + d_χ-privacy로 privacy budget 선형 증가 문제 해소.
3. 의료·법률 도메인 데이터셋 3종 공개.

**주요 수치 (Pri-DDXPlus, MC1)**: No Protection 64.88 (상한) / **PrivacyRestore 62.97** / d_χ-on-spans 44.71 / No Restoration 33.57 / Paraphrase 27.92. LLM-anonymization(Staab) 52.09, IncogniText 55.26 대비 우위. 처리량은 무보호 대비 ~70% (26.09 vs 41.08 tok/s). 공격 방어: Embedding Inverse Attack ROUGE-L ≈ 0.035, Attribute Inference F1 ≈ 0.09, span 출현율 ≈ 0.03.

## 5) PTA 적용성 평가

### 적절한 요소
- **"민감정보 = 연속 span" 프레이밍과 long-tail 분포 관찰**: PTA의 span 단위 탐지 task 정의를 정당화. 탐지 라벨 체계(타입 분류)를 설계할 때 빈도 기반 core set + OOD fallback 구조 참고 가치.
- **데이터셋 구축 파이프라인**: GPT-4 민감도 5단계 분류 → 임계값 초과를 span으로 정의, KL divergence 필터링으로 "정보량 있는" 샘플만 선별하는 방식은 PTA 학습 데이터 구축(LLM 기반 민감도 라벨링)에 직접 차용 가능.
- **클라이언트 측 경량 모델(BERT + MLP) 설계**: 게이트웨이형 가드레일에 들어갈 경량 분류기의 선례.

### 부적절한 요소
- **탐지 기능이 없음** — 가장 결정적. Span은 사용자가 직접 지정한다고 가정 (*"users are entitled to identify the privacy spans by themselves"*). PTA의 핵심인 자동 탐지를 이 논문은 풀지 않음.
- **닫힌 타입 분류 체계**: 149/64/142개 사전 정의 type은 좁은 도메인의 long-tail 가정에 의존. 기업 PII(이름, 이메일, 계좌 등)는 open-vocabulary라 부적합.
- **White-box 접근 필요**: per-head probing·활성화 스티어링은 자체 호스팅 + 커스텀 서빙 스택이 필수이고, 복원벡터는 백본별로 재학습해야 함. "여러 AI 서비스에 붙이는" 모델 독립적 가드레일 요건과 충돌.
- **샘플링 디코딩 강제(T≥1.0)**, 처리량 30% 손실, DP-style 확률적 보장(결정적 마스킹 보장 아님).

### 결론
PrivacyRestore는 **탐지 이후의 utility 복원 레이어** 아이디어로만 참고. PTA에는 (1) span 중심 task 정의, (2) LLM 기반 민감도 라벨링 데이터 구축 파이프라인, (3) "삭제만 하면 utility가 무너진다(No Restoration 33.57 vs 62.97)"는 정량 근거를 가져온다 — 즉 PTA도 탐지 후 단순 삭제가 아닌 placeholder/일반화 등 utility 보존 전략이 필요하다는 시사점.
