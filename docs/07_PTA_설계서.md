 > **[라벨·액션 체계 갱신 고지]** 본문의 타입 체계(~25–35타입)·액션(DELETE 포함) 서술은 초기 설계 — 확정 체계는 **15번 §6**(span 23종 v0.2, 문장 플래그 이연, 치환+복원 기본, qualifier) 및 10번 §2.1·§3.1을 따른다.

# PTA (Privacy-preserving Text Anonymization) 모델 설계서

사내 다중 AI 서비스 앞단에 붙는 LLM 가드레일용 민감정보 탐지 모델. 5개 논문 정리(01–05)와 추가 조사(06)를 종합한 설계.

---

## 0. 설계 원칙 (조사로부터 도출)

| # | 원칙 | 근거 |
|---|---|---|
| P1 | **모델 독립적 게이트웨이** — 보호 대상 LLM 내부에 손대지 않음 | PrivacyRestore의 white-box 요구(head probing, 활성화 스티어링)는 다중 서비스 환경과 충돌 |
| P2 | **계층형 구조**: regex/checksum → 인코더 span 탐지 → (선택) LLM 에스컬레이션 | RECAP 하이브리드, NeMo/llm-guard 업계 패턴, 지연 예산 5–50ms |
| P3 | **탐지와 익명화 정책의 분리** — 탐지는 span+타입+신뢰도만 출력, 처리(삭제/마스킹/일반화/통과)는 정책 엔진이 결정 | NaPaRe의 "민감도 차등 없는 균일 처리" 비판, 서비스별 정책 상이 |
| P4 | **단순 삭제 금지, utility 보존 처리** — placeholder 왕복(Vault) 기본 | PAPILLON: 마스킹만으로 품질 88.2→77.2 / PrivacyRestore: 복원 없으면 MC1 63→34 |
| P5 | **Recall 우선 + 적대적 평가** — F5/entity-recall 기본, LLM 공격자 평가 병행, OOD 평가 필수 | Kaggle F5, TAB, RUPTA(Azure SR 78%), arXiv:2504.12308 |
| P6 | **한국어 우선 다국어** | KDPII(한국 특화 PII 취약), ai4privacy 한국어 부재, 사내 트래픽 |

## 1. 모델 구조

### 1.1 전체 파이프라인 (PTA Gateway)

```
사용자 입력
  │
  ├─ Tier-0  결정적 탐지기 (regex + checksum)            <1ms
  │          주민등록번호(mod-11), 전화/계좌/카드(Luhn)/사업자번호/
  │          이메일/여권/운전면허/IP … Presidio recognizer 포맷 차용
  │
  ├─ Tier-1  PTA-Core: 인코더 토큰 분류기 (본 과제 핵심)  ~10-30ms
  │          자유 텍스트 PII span 탐지: 이름/주소/소속/직책/
  │          의료·법률 민감정보/준식별자(QUASI)
  │
  ├─ Tier-2  (선택, 비동기/고민감 채널) PTA-Judge: 소형 생성 LLM
  │          문맥적·추론형 누출 판정, 일반화 리라이팅 제안   ~1-3s
  │
  └─ 정책 엔진: 타입×서비스별 액션 결정
     [DELETE | MASK(placeholder+Vault) | GENERALIZE | ALLOW]
     → Vault 매핑 저장 → LLM 호출 → 응답 Deanonymize 복원
```

### 1.2 PTA-Core (Tier-1) — 핵심 학습 대상

- **Task**: 토큰 분류 (BIO 태깅) + span 단위 타입/신뢰도 출력
- **백본 후보**:
  1. **mmBERT-base (1순위)**: 한국어 포함 1,833개 언어, 8,192 토큰 컨텍스트, ModernBERT급 속도 — 긴 프롬프트(이메일 스레드, 이력서 붙여넣기) 절단 없이 처리
  2. mDeBERTa-v3-base (보수적 대안): Piiranha로 PII 검증, 단 512 토큰·느림
  3. **GLiNER 아키텍처 변형 (병행 검토)**: 백본 위에 GLiNER식 라벨-임베딩 매칭 헤드 → 서비스별 커스텀 PII 타입을 재학습 없이 추가. 운영 유연성이 요구사항이면 "mmBERT 백본 + GLiNER 헤드" 조합이 최적
- **크기/서빙**: base(~150–300M) 기준, ONNX/INT8 양자화로 CPU 서빙 옵션 확보. p95 50ms 목표
- **출력 스키마**:
```json
{
  "spans": [
    {"start": 12, "end": 19, "type": "PERSON_NAME", "subtype": "KO_FULLNAME",
     "score": 0.97, "identifier_class": "DIRECT",
     "suggested_action": "MASK"}
  ],
  "doc_risk": 0.81
}
```
  - `identifier_class`: TAB의 **DIRECT(단독 식별) / QUASI(조합 식별)** 구분 채택
  - `suggested_action`: NaPaRe의 delete vs obscure(일반화) 구분 반영
  - `doc_risk`: 문서 수준 위험도 보조 헤드(인코더 [CLS]) — 라우팅/로깅용

### 1.3 PTA-Judge (Tier-2, 선택)

- 1–4B 생성 모델 (예: Qwen3/EXAONE/Phi 계열) — 역할: ① Tier-1이 놓치는 **추론형 누출**(Staab류: 문맥 조합으로 신원/속성 추정 가능) 판정, ② GENERALIZE 액션의 리라이팅 생성
- RUPTA P-Evaluator 프롬프트 패턴 차용: "이 텍스트에서 개인을 특정할 수 있는 단서를 top-K로 나열하고 근거를 설명하라" → **설명 가능한 감사 로그**
- 동기 경로에 넣지 않음(지연). 고민감 채널(의료/HR), 배치 익명화, 샘플링 감사에 사용

## 2. 데이터셋 설계

### 2.1 분류 체계 (taxonomy)

- 1단계: PIPA/KISA 가명처리 가이드라인 + Google DLP 한국 infoType + GDPR 공통 타입으로 **고정 코어 ~25–35타입** 확정 (직접식별자: 이름·RRN·연락처·계좌…, 준식별자: 생년·지역·직장·학교…, 민감정보: 건강·정치성향·성적지향…)
- 2단계: GLiNER 헤드 채택 시 서비스별 확장 타입은 자연어 라벨로 무학습 추가

### 2.2 데이터 소스 믹스 (학습)

| 소스 | 방법 | 규모 목표 | 역할 |
|---|---|---|---|
| ① 템플릿 합성 | faker/Presidio generator 한국어 확장 (RRN checksum 유효값, 한국 주소/이름 분포) | 100k+ | 구조화 식별자 형식 커버리지 |
| ② LLM 자연 생성 | 강한 LLM으로 실트래픽 유형(이메일 작성 요청, 이력서 첨삭, 회의록 요약, CS 문의) 페르소나 기반 생성 → **PAPILLON redact-then-diff로 span 라벨 자동 추출** | 50–100k | 자연스러운 문맥·구어체·오타 (OOD 방어) |
| ③ 사내 로그 마이닝 | 실제 사용자 프롬프트 샘플 → redact-then-diff 라벨링 → **사람 검수** | 5–20k | 진짜 분포. 평가셋 우선 배정 |
| ④ 공개 데이터 | ai4privacy 300k/400k(다국어 보강), Kaggle PII, KDPII | 보조 | 다국어 일반화 + 한국어 평가 |
| ⑤ Hard negative | 공인 이름, 가상 인물, 자기 회사명, 날짜·숫자 비PII 등 | 10k+ | 과잉 탐지(precision) 방어 — PAPILLON의 celebrity 제외 규칙 참고 |

- 포맷: `{"text": ..., "spans": [{"start","end","type","identifier_class"}], "lang": "ko|en", "source": ...}` — privacy_mask(ai4privacy)·CoNLL 변환기 동봉
- ②③의 라벨 노이즈 대책: LLM 마스킹은 recall 0.95/precision 낮음(PAPILLON) → **2개 이상 LLM 교차 판정 + 불일치만 사람 검수**

### 2.3 평가셋 (학습과 분리, OOD 강제)

1. **사내 실트래픽 골드셋** (사람 검수, 최소 2–3k): 메인 KPI
2. **KDPII**: 한국어 특화 PII
3. **PUPA-TNB**: 영어 실사용자 프롬프트
4. **TAB**: DIRECT/QUASI entity-recall 프로토콜
5. **Robustness 변형셋**: 골드셋에 별명·오타·띄어쓰기 변형·자모 분리 등 섭동 적용 (2504.12308 대응)
6. **적대적 추론 평가**: 익명화 출력에 강한 LLM 공격자 투입(Staab 프로토콜, SynthPAI 속성 추론) — 분기별 red-team

## 3. 학습 방법

### Stage 1 — PTA-Core 지도학습
- mmBERT-base + BIO 토큰 분류 헤드 (+ doc_risk 보조 헤드, multi-task)
- Kaggle 1위 레시피 차용: long-context stride, PII 없는 문서 다운샘플링, 5-fold 앙상블로 천장 확인 후 단일 모델 증류
- 손실: recall 가중 (focal loss 또는 클래스 가중치) — **운영 목표 F2~F5 영역**
- 신뢰도 캘리브레이션(temperature scaling) → 정책 엔진의 타입별 임계값 운영

### Stage 2 — Teacher 증류로 어려운 케이스 보강 (RUPTA + NaPaRe 응용)
1. **Teacher 루프 구성**: 강한 LLM으로 RUPTA식 (P-Evaluator: top-K 재식별 단서 + 근거 / Optimizer: 수정) 반복 익명화, 또는 NaPaRe식 delete-vs-obscure 탐색을 **오프라인**으로 실행
2. teacher가 찾아낸 단서 span(Tier-1이 놓친 추론형/암시적 누출)을 **새 학습 라벨로 환류** → PTA-Core 재학습 (hard example mining)
3. PTA-Judge용: teacher 궤적으로 **SFT(최종 결과) + DPO(중간 vs 최종 선호쌍)** — RUPTA 검증 레시피 (QLoRA r=32/α=64, 단일 A100급). 주의: RUPTA 발견대로 **DPO는 과잉 익명화로 utility를 해칠 수 있음** → 선호쌍에 "과잉 마스킹 = rejected" 쌍을 혼합

### Stage 3 — 지속 운영 루프
- 운영 트래픽 샘플링 → PTA-Judge/teacher 감사 → 불일치 케이스 사람 검수 → 월간 재학습
- 분기별 적대적 재식별 red-team (메트릭: 공격자 속성 추론 정확도, TAB entity-recall)

### 메트릭 체계
- **프라이버시(주)**: 타입별 entity recall (DIRECT는 recall ≥ 0.99 목표), F5, 적대적 추론 성공률
- **유틸리티(부)**: precision/과잉 마스킹률, RUPTA식 train-on-original/test-on-anonymized downstream 정확도 하락, (생성 경로) NaPaRe식 NLI-entailment 누출 검사
- **운영**: p95 latency ≤ 50ms (Tier-0+1), 언어별·타입별·OOD별 분리 리포트

## 4. 논문별 채택/기각 요약

| 논문 | 채택 | 기각 |
|---|---|---|
| PrivacyRestore | span 프레이밍, GPT-4 민감도 라벨링+KL 필터링 데이터 구축, "삭제만으론 utility 붕괴" 근거 | 활성화 스티어링/white-box 전체, 사용자 span 지정 가정, 닫힌 타입셋 |
| RUPTA | **SFT+DPO 궤적 증류, top-K 평가자(감사 로그), train-on-original 평가, "NER만으론 LLM 공격에 무력" 근거** | DB-bio/암기 기반 SR 메트릭, 런타임 정답 의존, 76초 루프의 인라인 사용 |
| DP-ICL | 학습 데이터 내 실PII의 DP 처리 원칙, 가드레일 프롬프트 유출면 인식 | 방법론 전체(보호 대상이 exemplar DB라 미스매치) |
| NaPaRe | delete/obscure 액션 구분, 다목적 보상 교훈, NLI 누출 검사, 오프라인 teacher 탐색 | 실시간 트리 탐색(51초/문장), NLI 프록시만으로의 프라이버시 평가 |
| PAPILLON | **PUPA 평가셋, redact-then-diff 라벨 마이닝, 누출 메트릭, "마스킹 품질 손실 11pt" 근거**, Vault 왕복의 상위 시나리오 | 자유 리라이팅의 의도 왜곡 위험(1차 범위 제외), 단일턴/영어 한정 |

## 5. 단계별 로드맵 (제안)

1. **M1**: taxonomy 확정(PIPA/KISA 기준) + Tier-0 regex/checksum 구현 + 평가셋 v0 (사내 골드 1k + KDPII + PUPA)
2. **M2**: 데이터 ①②④ 구축 → mmBERT-base PTA-Core v0 학습 → F5/recall 베이스라인
3. **M3**: 사내 로그 마이닝(③) + hard negative(⑤) + robustness 변형셋 → v1 + 캘리브레이션 + Vault 포함 게이트웨이 통합
4. **M4**: teacher 루프(Stage 2) 가동 → 추론형 누출 라벨 환류 + PTA-Judge SFT/DPO → 적대적 red-team 1회전
5. **M5**: 운영 루프(Stage 3) 정착, GLiNER 헤드로 커스텀 타입 확장 검증
