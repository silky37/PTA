# PTA: Privacy-preserving Text Anonymization

PTA는 기업 내 다중 AI 서비스 환경에서 외부 LLM 또는 사내 AI 서비스로 전달되는 텍스트 prompt에 포함된 개인정보, 민감정보, 보안 secret을 탐지하고 문맥을 보존한 상태로 마스킹·일반화·삭제하기 위한 privacy guardrail 모델 프로젝트다.

목표는 단순 regex 기반 PII masking이 아니라, 한국어 사내 업무 문맥에서 재식별 위험이 있는 span을 찾고, 서비스 정책에 맞게 안전한 입력으로 변환하는 것이다.

## 배경

외부 LLM API에 개인정보가 포함된 prompt가 전송되면 저장·학습 여부와 별개로 개인정보 국외이전 이슈가 생길 수 있다. PIPC 해외사업자 안내서와 개인정보 보호법 기준에서 이름, 주민등록번호, 연락처 같은 직접 식별자뿐 아니라 다른 정보와 결합해 개인을 알아볼 수 있는 정보도 관리 대상이다.

개발 회사의 사내 AI 서비스에서는 개인정보뿐 아니라 API key, JWT, cookie, password, signed URL 같은 credential leakage 위험도 함께 다뤄야 한다. 따라서 PTA는 개인정보 탐지와 security secret 탐지를 같은 gateway 안에서 처리하되, 리포팅과 정책 등급은 분리한다.

## 최종 모델 구성

v1은 C1과 C3를 우선 구축한다. C2는 후속 단계로 남기되, 나중에 붙일 수 있도록 인터페이스를 열어둔다.

| 구성 | 역할 | 구현 방향 |
|---|---|---|
| Tier-0 Recognizers | 명확한 형식 기반 식별자 탐지 | regex, checksum, Luhn, 사업자번호 검증식 |
| PTA-Core (C1) | 문맥 기반 span 탐지 | `mmBERT-base` + BIO token classification + doc risk 보조 head |
| Span 후처리기 | BIO 결과를 span으로 병합 | confidence calibration, 중복/인접 span 정리 |
| 정책 엔진 | 탐지 결과를 action으로 변환 | type, risk, service, channel 기반 YAML rule |
| VGH / Surrogate Dict | 일반화·대리값 치환 | 주소·회사·날짜 일반화, seed 고정 surrogate |
| Vault / De-anonymizer | 세션 한정 복원 | placeholder와 원문 mapping을 세션 범위에서 암호화 저장 |
| PTA-Rewriter (C3-SLM) | 문맥 보존 리라이팅 | 1-4B SLM, VGH 미커버 GENERALIZE 케이스에 제한적으로 사용 |
| 출력 안전장치 | 변환 후 누출 재검사 | C1 재스캔, intent preservation check, fallback |

## 라벨 체계

기본 taxonomy는 Core 34를 유지한다. 추가로 개발 회사 사내 AI gateway에서 필요한 Enterprise Extension 8을 후보로 관리한다.

```text
Core 34
  DIRECT 13
  QUASI 10
  SENSITIVE 11

Enterprise Extension 8
  DIRECT-HIGH 2
  TECHNICAL/QUASI 4
  SECRET 2
```

Core 34:

```text
DIRECT:
PERSON, RRN, ALIEN_REG_NUM, PHONE, EMAIL, ADDRESS_FULL, ACCOUNT_NUM,
CARD_NUM, PASSPORT_NUM, DRIVER_LICENSE, BIZ_REG_NUM, USERNAME_ID, DEVICE_IP

QUASI:
DOB, AGE, GENDER, LOCATION_WORK, LOCATION_HOME, ORG_COMPANY, ORG_SCHOOL,
JOB_TITLE, DEPARTMENT, FAMILY_REL

SENSITIVE:
HEALTH, FINANCIAL_STATUS, LEGAL_CASE, POLITICAL, RELIGION, SEXUAL_ORIENT,
UNION_MEMBER, CRIMINAL_REC, BIOMETRIC, GENETIC, RACE_ETHNICITY
```

Enterprise Extension 8:

```text
HEALTH_INSURANCE_NUM, MEDICAL_RECORD_NUM,
DEVICE_HW_ID, LOCATION_COORDINATES, VEHICLE_ID, PERSONAL_URL,
SECURITY_SECRET, PASSWORD
```

실제 v0.1 평가셋은 모든 라벨을 같은 비중으로 넣지 않는다. 개발회사 사내 AI에서 자주 등장하는 라벨, 법적 고위험 식별자, optional label, low quota 민감정보, domain-conditional label로 나누어 slice quota를 조절한다.

## 데이터셋 구축 방향

초기 평가는 baseline 모델의 한계가 드러날 수 있는 300건 규모의 seed 평가셋부터 만든다.

| 소스 | 목표 | 목적 |
|---|---:|---|
| 템플릿 합성 | 100건 | faker-ko 확장 기반 format coverage와 정확한 span offset 확보 |
| LLM 생성 | 100건 | 자연스러운 사내 업무 prompt, hard negative, 대조쌍 생성 |
| 공개셋 번역·변환 | 100건 | 공개 PII benchmark label을 PTA taxonomy로 mapping |

샘플 생성은 `domain/slice 선택 -> entity 후보 선택 -> quota 조정 -> span annotation -> metadata flag 부여` 순서로 진행한다.

## 평가 관점

PTA는 recall 중심 guardrail이다. 다만 과잉 마스킹은 업무 유용성을 낮추므로 hard negative precision도 함께 본다.

| 평가 축 | 기준 |
|---|---|
| DIRECT recall | 고유식별정보와 직접 식별자 누락 최소화 |
| QUASI/SENSITIVE recall | 결합 식별 및 민감정보 누락 최소화 |
| Secret detection | API key, JWT, password 등 credential leakage 차단 |
| Hard negative precision | 공개 인물, 회사명, 일반 날짜, 일반 URL 과잉 탐지 억제 |
| Context contrast | 같은 표면형이라도 문맥에 따라 label 여부가 달라지는 케이스 평가 |
| Robustness | 오타, 띄어쓰기, 음차 숫자, 자모 분리 등 변형 대응 |

## 문서 구조

| 문서 | 내용 |
|---|---|
| `docs/00_README.md` | 전체 문서 인덱스 |
| `docs/07_PTA_설계서.md` | 종합 설계 |
| `docs/08_전체시스템_구성_및_접근법조합.md` | C1-C3 전체 시스템 구성 |
| `docs/09_C1-C3_구축방법_상세.md` | 기능별 구축 방법 |
| `docs/10_v1_구현명세_C1_C3.md` | v1 구현 명세 |
| `docs/11_PIPC_해외사업자_안내서_분석.md` | PIPC 안내서 분석 |
| `docs/12_PTA_C1_span_evalset_100x3_구축방법론.md` | 300건 평가셋 구축 방법론 |
| `docs/13_PTA_라벨체계_법령_벤치마크_검토.md` | 라벨 taxonomy와 데이터셋 운영 기준 |
| `specs/README.md` | 구현 참조 명세 인덱스 |
| `specs/services/01_service_input_contract.md` | v0.1 서비스 범위, user input contract, service/domain/slice enum |

## 현재 상태

이 저장소는 PTA 모델 구현 전 설계·조사·데이터셋 구축 방법론 문서 저장소다. 다음 단계는 C1 seed 평가셋 300건 구축, label schema 확정, baseline 평가, PTA-Core 학습 파이프라인 구현이다.
