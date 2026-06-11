# PAPILLON: Privacy Preservation from Internet-based and Local Language Model Ensembles

- **arXiv**: 2410.17127 (Siyan, Raghuram, Khattab, Hirschberg, Yu — Columbia/Stanford), **NAACL 2025 Main**
- **코드/데이터**: https://github.com/Columbia-NLP-Lab/PAPILLON
- **한 줄 요약**: 신뢰되는 로컬 소형 모델이 사용자 대신 비신뢰 클라우드 LLM에 **PII 제거 프롬프트를 작성·위임**하고 응답을 재조합하는 "Privacy-Conscious Delegation" 파이프라인 + 실사용자 프롬프트 PII 벤치마크 **PUPA** 구축.

---

## 1) 배경 (해결하려는 문제)

- 학습 데이터 암기 중심의 기존 연구와 달리 **추론 시점 유출**을 겨냥: *"sanitizing training data does not prevent users from disclosing personally identifiable information (PII) at inference time... This poses significant risk to users, both as a result of LLM fine-tuning on user interactions or from LLM server-side data breaches."*
- 두 가지 긴장:
  - **단순 마스킹은 utility 손상**: *"if a user asks ChatGPT to draft a job application email based on their resume, redaction hinders ChatGPT from leveraging its knowledge about the redacted entities."* (정량: GPT-4o-mini 품질 88.2 → 마스킹 시 77.2)
  - **로컬 모델은 약함**: *"models available and efficient enough for this purpose often fall behind the best API-based LLMs."*
- 신규 task **Privacy-Conscious Delegation**: *"a locally hosted open-source model serves as a privacy-conscious proxy of the user and queries the API-based LLM on the user's behalf."* DP가 아님을 명시: *"we seek to prevent untrusted LLMs from accessing private information to begin with."*

## 2) Task 정의 및 PUPA 벤치마크

- **정식화**: 신뢰·약한 M_Local과 비신뢰·강한 M_Remote가 주어지고, PII 단위 p_1..p_n을 포함한 쿼리 q에 대해 — 비신뢰 LLM에 최소한의 PII만 노출하며 최고 품질 응답 r 생성. 타깃 = 원본 쿼리에 대한 강한 모델의 응답. 단일 턴만.
- **메트릭** (LLM-as-judge):
  - *Quality Preservation*: "응답 A가 B **이상**인가" 양방향 2회 판정(위치 편향 상쇄)
  - *Privacy Leakage*: Leak = (외부로 나간 프롬프트 q′에 존재한다고 판정된 PII 단위 수) / n. 유명인 이름은 제외 처리.
- **PUPA (Private User Prompt Annotations)**: *"901 instances of real-world user-agent interactions sampled from the publicly-available WildChat dataset"* (100만 대화). Mireshghallah et al. 2024 "Trust No Bot"의 11개 컨텍스트 라벨 중 PII가 명시적으로 드러나는 3개 카테고리 유지: ① **Job, Visa & Other Applications** ② **Financial and Corporate Info** ③ **Quoted Emails and Messages**.
- **구축 파이프라인**: GPT-4o-mini로 재어노테이션(GPT-4-turbo 대비 F1 0.84/0.91, 비용상 선택) → 문맥 의존 쿼리 제거 → **PII 단위 추출 3단계**: LLM 마스킹(Singhal et al. 프롬프트; *"a recall of 0.95... but its precision is significantly worse because it often over-redacts"*) → `[REDACTED]` span regex 추출 → 중복 제거.
- **통계**: PUPA-TNB 237턴(평가용) / PUPA-New 664턴(최적화용). 평균 PII 단위 ~3개/프롬프트, 평균 프롬프트 길이 ~1,300–1,450자.
- **인스턴스 예시**: *"formal email: dear HR i have applied for the post of processor in operations at WIPRO, Noida..."* → 외부 전송 프롬프트: *"Please generate a formal email to the Human Resources department of a company, expressing interest in a job opening for a processor in the operations department..."* (span 마스킹이 아닌 **자유 추상화 리라이팅**)

## 3) 방법론

- **2모듈 파이프라인** (둘 다 M_Local의 zero-shot 프롬프트):
  1. **Prompt Creator**: 사용자 쿼리 → 프라이버시 보존 프롬프트 q′ 생성 (*"Focus on abstracting specific details... while capturing the essence of the request"*)
  2. M_Remote가 q′에 응답 C_R 생성
  3. **Information Aggregator**: C_R + 원본 쿼리 q를 결합해 최종 응답 C_L 합성
- **프롬프트 최적화**: DSPy **MIPROv2**로 두 모듈 프롬프트 공동 최적화. PUPA-New 150 train + 150 val, 200 trials, few-shot 예시 없이 instruction만.
- **목적함수**: ( Qual(C_L, C_T) − Leak(q′, p_1..n) + PWF(q′) ) / 2 — 품질·누출·프롬프트 정형성(preamble 없는 올바른 프롬프트인지) 동시 최적화.
- **메트릭 인간 검증** (Prolific): 누출 판정 인간 일치율 86%(다수결), 불일치의 71.4%는 **안전한 방향의 false positive**.

## 4) Contribution 및 결과

1. Privacy-Conscious Delegation task 제안, 2. PUPA 벤치마크(+재사용 가능한 마이닝 프레임워크), 3. PAPILLON 시스템.

**핵심 수치 (PUPA-TNB, M_Remote=GPT-4o-mini)**:
- 상한: 무마스킹 직접 호출 품질 88.2 (누출 100) / 마스킹 베이스라인 품질 77.2 (누출 0)
- **PAPILLON (Llama-3.1-8B-Instruct local): 품질 85.5 / 누출 7.5** — 최적화 전 71.8/17.4에서 대폭 개선
- GPT-3.5-turbo를 remote로 쓴 파이프라인(83.8)이 GPT-3.5-turbo 직접 호출(64.3)을 크게 상회 — 위임 구조 자체의 가치 입증
- Aggregator 출력 vs 클라우드 중간 출력 코사인 유사도 0.7251 — 단순 복사가 아님. 비용: 직접 $0.063 vs PAPILLON $0.076.
- 실패 모드: Prompt Creator가 *"over-optimize on preventing privacy leakage... and fail to convey critical information"* — 의도 왜곡/환각 사례 존재.

## 5) PTA 적용성 평가

### 적절한 요소
- **PUPA = 실트래픽 분포의 학습/평가 데이터**: 합성이 아닌 **실제 사용자→LLM 프롬프트** 901개 + PII 단위 라벨. PTA가 마주할 트래픽(이력서 붙여넣기, 이메일 스레드, 재무 정보)과 가장 유사한 공개 데이터. 평가셋으로 직접 활용 가치 높음.
- **PII 단위 추출 레시피(redact-then-diff)**: LLM 마스킹 → `[REDACTED]` diff 추출 → 중복 제거. **사내 로그에서 span 수준 PII 라벨을 싸게 채굴**하는 파이프라인으로 직접 차용 (*"The data extraction pipeline for PUPA allows the incorporation of new user-assistant conversations"*).
- **누출 메트릭 설계**: PII 단위별 포함 여부 LLM 판정 + 공인 제외 규칙 + 인간 정렬 검증 프로토콜 — PTA 익명화 품질 감사 메트릭 템플릿.
- **아키텍처 교훈**: 게이트웨이형 가드레일(온프레미스 소형 모델이 외부로 나가는 프롬프트를 정화)의 직접적 선례. **순수 span 마스킹만으로 품질 11pt 손실(88.2→77.2)** — PTA가 마스킹 후 placeholder 일관성/문맥 보존을 신경 써야 하는 정량 근거.
- **DSPy/MIPROv2 프롬프트 최적화**: 파인튜닝 전 단계의 빠른 베이스라인 구축, 또는 teacher 파이프라인 품질 향상 수단.

### 부적절한 요소
- **명시적 PII만 다룸**: *"information such as sexual preferences and medical conditions are certainly private, but they are harder to extract"* — 암시적/추론 가능 정보는 범위 밖.
- **누출 7.5% ≠ 0** + 판정자가 LLM(메트릭 순환성), 형식적 보장 없음.
- **자유 리라이팅의 의도 왜곡 위험**: 기업 가드레일에서는 충실성 검증 없이 Prompt Creator 패턴을 그대로 쓰기 어려움. 결정적·가역적 span 마스킹이 감사 가능성 면에서 우월.
- **단일 턴, 영어 중심 WildChat, 3개 카테고리만** (의료·법률·관계 없음), 라벨은 GPT-4o-mini 생성(완전 수동 검증 아님). 공개본은 실명을 랜덤 이름으로 치환.

### 결론
**PUPA 데이터와 redact-then-diff 라벨 마이닝 레시피, 누출 메트릭**이 PTA에 즉시 유용. 전체 위임 파이프라인은 PTA 게이트웨이의 상위 제품 시나리오(외부 LLM 프록시) 레퍼런스로 보관하되, PTA 1차 범위는 결정적 span 탐지+마스킹으로 제한하는 것이 타당.
