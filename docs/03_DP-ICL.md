# Privacy-Preserving In-Context Learning for Large Language Models (DP-ICL)

- **arXiv**: 2305.01639 (Wu, Panda, Wang, Mittal — Princeton), **ICLR 2024**
- **한 줄 요약**: ICL 데모(exemplar) 데이터셋을 차등 프라이버시(DP)로 보호 — exemplar를 분리된 부분집합으로 나눠 병렬 추론 후 **노이즈 합의(private aggregation)**로 답을 집계.

---

## 1) 배경 (해결하려는 문제)

- ICL/RAG는 기관의 비공개 데이터를 프롬프트에 exemplar로 넣는데, *"LLM's responses may leak the sensitive private information contained in in-context exemplars."*
- 시나리오 (Fig. 1): 의료기관이 임상기록을 exemplar로 쓰는 QA 시스템에서, *"a malicious user can design a specific prompt that bypasses system instructions and directly extracts the private data contained in the prompt"* — **prompt leaking attack**. 실제 사례(Bing 프롬프트 추출)와 ICL 대상 membership inference (Duan et al. 2023b) 인용.
- 목표: ICL 알고리즘이 (ε, δ)-DP를 만족하면 *"it should generate similar outputs even when the in-context exemplars vary. Consequently, this prohibits the generation of private information, such as replicating the in-context exemplars."*

## 2) Task 정의 (입출력·데이터 포맷)

| Task | 데이터셋 | 모델 | 포맷 예시 |
|---|---|---|---|
| 텍스트 분류 | SST-2(2cls), Amazon(2cls), AGNews(4cls), TREC(6cls) | GPT-3 Babbage~Davinci | `Review: {text} Sentiment: {label}`, 4-shot, logit bias 100으로 라벨 토큰 강제 |
| 문서 QA | PFL-DocVQA (OCR 토큰 텍스트화) | OpenLLaMA-13B | `Extracted OCR tokens...: Question: ... Answer with short term:`, 1-shot |
| 대화 요약 | SAMSum | GPT-3 Davinci | 대화 + `Summarize the above dialogue:`, 4-shot |

- 보호 대상은 **쿼리가 아니라 exemplar 데이터베이스**. 쿼리는 모든 앙상블 멤버에 그대로 들어감.
- 평가: 분류 정확도, QA는 ROUGE-1/BLEU/Levenshtein, 요약은 ROUGE-1/2/L. ε ∈ {1, 3, 8}.

## 3) 방법론

**Sample-and-aggregate 패러다임** (PATE의 예측 수준 사촌). 4단계 (Fig. 2):
1. **Partition**: exemplar 전체를 분리된(disjoint) 부분집합으로 분할
2. **Pairing**: 각 부분집합 + 쿼리 결합
3. **Prompting**: 각 쌍을 LLM API에 전송 → 답변 앙상블 획득
4. **Private Aggregation**: DP 방식으로 집계 — *"a noisy consensus among an ensemble of LLM's responses based on disjoint exemplar sets."*

- **분류**: 투표 히스토그램 + Gaussian 노이즈 argmax (**Report-Noisy-Max**). Poisson subsampling으로 privacy 증폭, PRV accountant로 누적 추적.
- **생성**(고차원 출력 문제 — 토큰별 투표는 *"will quickly destroy the privacy-utility tradeoff"*):
  - **ESA(Embedding Space Aggregation)**: 앙상블 출력을 임베딩(ada-002)으로 → 노이즈 평균 임베딩 공개 → zero-shot 후보 문장 중 코사인 최근접 선택 (후보 생성은 post-processing이라 budget 무료).
  - **KSA(Keyword Space Aggregation)**: 출력들에서 키워드 빈도 집계 → private top-K 공개 → 키워드로 LLM 재프롬프트해 답 재구성. top-K 메커니즘 2종: **joint EM**(중간 도메인, 빈도 순위까지 공개) / **PTR**(초대형 도메인, K번째-K+1번째 득표차 > 2면 무노이즈 공개).

## 4) Contribution 및 결과

- 헤드라인: *"under a privacy budget of ε = 3 on the SST-2 dataset, DP-ICL reaches an impressive accuracy of 95.80%, showing zero performance degradation compared to all non-private baselines."*
- SST-2 (Davinci): ε=3에서 95.80 vs non-private 95.49~95.73. AGNews (Babbage): zero-shot 52.6 → ε=1에서 75.49.
- DocVQA: KSA-PTR ε=1 ROUGE-1 59.92 — **non-private 1-shot(50.68)을 상회**. SAMSum: KSA-jointEM ε=1 ROUGE-1 40.02 (non-private 집계 42.40 대비 ~1% 손실).
- vs DP-SGD: SST-2 ε=3에서 95.80 vs 94.60 (DP-SGD RoBERTa-large) — black-box API만으로 SOTA. 단, **쿼리마다 budget 소모** (분류 10⁴ 쿼리, 요약 10³ 수준 한계).

## 5) PTA 적용성 평가

### 핵심 판단: 직접 이식 불가 — 배경/참고 문헌 성격

- **보장 대상 미스매치**: DP-ICL의 (ε,δ)-DP는 **exemplar DB의 인접 데이터셋**에 대한 보장. 사용자 쿼리는 의도적으로 비보호(모든 프롬프트에 원문 포함). PTA의 보호 대상은 정반대로 **추론 시점에 도착하는 임의 사용자 텍스트**이며, 이는 DP의 "데이터셋 인접성" 의미론 자체가 성립하지 않음 — 탐지하려면 PII를 읽어야 함.
- **위협 모델 미스매치**: DP-ICL은 배포자가 보유한 고정 exemplar 집합의 추출/멤버십 공격을 막음. PTA는 시스템을 통과하는 데이터 주체의 PII를 보호.
- **운영 미스매치**: 쿼리당 N=10~100회 병렬 LLM 호출 + 유한 쿼리 budget → 고처리량 인라인 가드레일에 부적합. 토큰 단위 span 라벨링 출력은 논문 스스로 지적한 "고차원 출력 = DP 붕괴" 영역.

### 그래도 가져갈 요소
- **PTA 자체가 실제 PII exemplar로 few-shot 프롬프팅을 쓴다면 직접 적용 대상**: 가드레일 프롬프트 내 실제 고객 레코드 데모는 prompt-leaking 공격면이 되며, PII 탐지는 작은 라벨 공간 분류라 private voting(고성능 케이스)이 맞음.
- **학습 데이터 보호 관점**: PTA 파인튜닝 데이터에 실제 PII가 들어간다면 DP-SGD 또는 DP 합성 데이터 생성(Tang et al. 2023) 같은 인접 기법이 더 적합 — DP-ICL의 Appendix C 논거(우측 망각 용이성 등)는 설계 문서 인용용으로 유용.
- **앙상블 노이즈 합의**: DP 없이도 단일 오염/비대표 example의 영향을 줄이는 강건성 기법으로 참고.
- **위협 분류 체계**(prompt leaking, membership inference)는 PTA 설계 문서의 "왜 가드레일 프롬프트/RAG 콘텐츠도 유출면인가" 근거 인용에 활용.

### 결론
PTA 방법론에는 미채택. 단, (1) PTA 학습/캘리브레이션 데이터에 실 PII 포함 시 프라이버시 처리 원칙, (2) 가드레일 자체의 프롬프트 유출면 인식이라는 두 가지 설계 고려사항을 남김.
