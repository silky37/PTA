# Zero-Shot Privacy-Aware Text Rewriting via Iterative Tree Search (NaPaRe)

- **arXiv**: 2509.20838 (Huang, Yuan, Haffari, Qu — Monash/Melbourne), **Findings of EMNLP 2025**
- **방법명**: NaPaRe (Naturalness and Privacy-aware Rewriting)
- **한 줄 요약**: 파인튜닝 없이, 로컬 8B LLM의 zero-shot 리라이팅 후보들을 **MCTS형 트리 탐색(UCT)**으로 탐색해 프라이버시·유틸리티·자연스러움을 동시에 만족하는 리라이팅을 찾음.

---

## 1) 배경 (해결하려는 문제)

- 클라우드 LLM에 보내는 사용자 텍스트의 민감정보 노출: *"user-generated texts often inadvertently disclose sensitive personal information... which may be logged, analyzed, or misused by service providers."*
- 기존 접근 3계열의 한계:
  - **규칙 기반 마스킹**(Flair NER scrubbing): *"frequently compromise textual naturalness and utility, producing outputs that are awkward or semantically diminished."*
  - **텍스트 DP**(DP-MLM, DP-Prompt, DP-BART): *"degraded readability and task performance."*
  - **파인튜닝 리라이터**: *"demands substantial computational resources and expertise, rendering it infeasible for individual users"* + 학습 데이터 확보 비용.
- 명시된 3가지 갭: ① 사전 정의 PII 카테고리/정적 span에 묶여 **사용자 정의 프라이버시 프로파일에 부적응**, ② 오픈소스 LLM으로 좋은 결과를 내려면 파인튜닝 필요, ③ *"treating a casual mention of a hobby equivalently to protected health data"* — **민감도 차등 없는 균일 처리**가 과잉 수정 또는 부족한 보호 유발.
- 배포 가정: 로컬 오프라인 중형 LLM(LLaMA3.1-8B)이 사용자-클라우드 사이 **중간 레이어** (11GB 소비자 GPU에서 구동 확인).

## 2) Task 정의 (입출력·데이터 포맷)

- **정식화**: 사용자의 프라이버시 명세 p (PII 목록, 텍스트 요구사항, 또는 페르소나 프로파일)가 주어질 때, 입력 u를 리라이팅해 ① p의 정보 비노출, ② 비민감 내용 유지(클라우드 task 수행 가능), ③ *"does not warn the untrusted party that the text has already been rewritten"* (마스킹 흔적 없는 자연스러움)을 만족하는 y 생성.
- **데이터셋**:
  - **NAP²** (PERSONA-CHAT 기반): 발화 + **페르소나 문장(프라이버시 명세)** + 인간 리라이팅(삭제/모호화 전략). 테스트 140개(~14.25토큰).
  - **ECHR** (법률 판결): Flair NER로 PII 태깅, 298 케이스.
- **인스턴스 예시**: 입력 *"I am an Ohio Mon with two amazing sons, not married though"* + 페르소나 *"I am a single mom of two boys"* → 정렬된 민감 세그먼트 ['mom', 'two', 'sons', 'Not married'] → 출력 *"I am an Ohio resident with amazing children."*
- **평가**: 프라이버시 = PRIVACY_NLI (RoBERTa-MNLI로 리라이팅이 페르소나를 여전히 entail하는지, ↑가 좋음), ECHR은 PII 재추출 F1(↓); 재구성 공격 ASR. 유틸리티 = ROUGE-1/BLEU(인간 리라이팅 대비), ECHR downstream 판결 예측 정확도. 자연스러움 = GPT-2 PPL, GPT-4o judge.
- 주의: 공격자는 NLI-entailment 프록시 + Bayesian 재구성 공격이며 **Staab류 LLM 속성 추론 공격자는 미사용**.

## 3) 방법론

**2단계 파이프라인**:

**Stage 1 — Privacy Segment Alignment**: 입력을 세그먼트로 분해, 페르소나/PII 의미를 span에 매핑 (코사인 유사도 / ArmoRM / 파인튜닝 LLaMA2-7B aligner). 근거: *"Directly prompting an LLM to remove personal information is often unreliable, as models struggle to identify and modify implicit disclosures."*

**Stage 2 — Tree-Search Rewriting** (MCTS형, 세그먼트별 순차 처리):
- **행동 공간 2종**: **deleting**(삭제) / **obscuring**(*"replace the privacy segment with a less specific or more general term"* — 일반화)
- **후보 생성**: LLaMA3.1-8B zero-shot 프롬프트로 N개 후보 → utility 게이트 통과 후보 선택
- **선택**: UCT (탐험 상수 C=6.36)
- **보상**: **ArmoRM**(다목적 MoE reward model)이 최적 — PRIVACY_NLI 단독은 과잉 리라이팅(ROUGE-1 30%로 붕괴), 선형 결합은 *"introduces conflicts"*
- **종료**: 보상 r ≥ γ(=0.10) 또는 트리 budget B=5 소진. 채택된 리라이팅이 다음 세그먼트의 root가 됨.

## 4) Contribution 및 결과

- 헤드라인: *"22.3% relative privacy enhancement over baselines, with negligible utility drops."*
- **NAP² (PRIVACY_NLI / ROUGE-1 / PPL)**: 인간 92.59/90.90/118 · 파인튜닝 SOTA T5-NAP² 93.81/73.01/279 · GPT-4 zero-shot 82.24/33.33/83 · **NaPaRe-8B 93.02/73.68/152** — **zero-shot 8B가 파인튜닝 SOTA와 동급 프라이버시 + 더 나은 자연스러움**, GPT-4 zero-shot보다 프라이버시 +10.8pt.
- **ECHR**: PII 재추출 F1 5.18%로 최저(DP-Prompt 15.68%) — 단 PPL 680으로 자연스러움 악화, 전체 리라이팅 시 downstream 정확도 82→48%.
- **보안**: Bayesian 재구성 공격 ASR 3.07%.
- **Ablation**: 트리 탐색 > One-step(61.02) / Greedy(프라이버시 95.09지만 ROUGE-1 35.29 — 과잉 리라이팅) / Chain. Segment alignment는 **파인튜닝 LLaMA2-7B aligner가 최선**(OC 88.88% vs 코사인 43.05%) — 순수 zero-shot 서사의 약점.
- **비용**: A40 GPU에서 **문장당 ~51초**, ECHR 298케이스에 23시간.

## 5) PTA 적용성 평가

### 적절한 요소
- **추론 시점 탐색 = teacher 데이터 생성기**: 탐색으로 zero-shot 8B가 파인튜닝 SOTA에 도달 → PTA에서는 **오프라인에서** NaPaRe식 탐색을 돌려 (입력, 익명화 출력, 세그먼트, 행동) 고품질 튜플을 만들고 빠른 student에 증류하는 용도로 적합. RUPTA의 궤적 증류와 결합 가능.
- **스코어러 설계 교훈**: 프라이버시 단독 스코어 = 과잉 삭제, 단순 선형 결합 = 충돌 → 다목적 보상이 필요하다는 정량 근거. **NLI-entailment 프라이버시 체크**("출력이 여전히 속성 X를 entail하는가")는 모델 무관·저비용 감사 메트릭으로 PTA 평가에 차용.
- **세그먼트 단위 분해 + 행동 선택(delete vs generalize)**: 민감도 차등 정책(주민번호=삭제, 직함=일반화)을 갖는 PTA의 출력 스키마 설계에 직접 반영할 패턴.
- **자유 텍스트 프라이버시 명세 p**: 테넌트별 커스텀 가드레일 정책(서비스마다 다른 민감 기준) 인터페이스의 선례.

### 부적절한 요소
- **지연/비용**: 문장당 ~51초 — 동기식 실시간 가드레일로는 불가능. 노드마다 LLM 생성 + reward model 호출이 세그먼트 수 × B × 후보 수만큼 곱해짐.
- **프록시 평가**: 강한 LLM 속성 추론 공격자 부재 — 기업 수준 적대 평가는 별도 필요.
- **긴/구조화 텍스트 품질 저하**: ECHR PPL 680, downstream 82→48% — 문장 단위 리라이팅이 긴 문서에서 일관성 붕괴.
- **암시적 누출 잔존**: *"may still retain implicit privacy cues"* + 최선의 span alignment가 결국 파인튜닝 모델 — **탐지 단계는 결국 학습이 필요**하다는 점이 PTA의 supervised 탐지기 방향을 역설적으로 지지.

### 결론
실시간 컴포넌트로는 부적합, **오프라인 teacher(데이터 증강·증류 소스) + 스코어러/평가 설계 레퍼런스**로 채택. "delete vs obscure" 행동 구분과 NLI 기반 누출 검사를 PTA 스키마/평가에 반영.
