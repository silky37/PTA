# PTA 라벨 체계 법령·벤치마크 기반 검토

본 문서는 `10_v1_구현명세_C1_C3.md`에 정의된 PTA C1 라벨 34종이 모델 구축 및 개발 회사 사내 AI 서비스 환경에 적합한지 검토하고, 필요한 추가 entity와 운영 기준을 제안한다. 검토 근거는 다음 네 축이다.

1. 로컬 법령 분석 문서: `docs/11_PIPC_해외사업자_안내서_분석.md`
2. 원문 PDF: `docs/(2024.4.)_해외사업자의_개인정보_보호법_적용_안내서_국문_수정본.pdf`
3. 대표 AI guardrail/DLP taxonomy: Google Sensitive Data Protection, Microsoft Presidio, AWS Comprehend PII, Azure AI Language PII
4. 공개 dataset 및 최신 PII detection 연구: ai4privacy, Kaggle PII, GLiNER2-PII, PIIBench

결론부터 말하면, **현 34타입은 PIPA core compliance 기준으로 모두 유지한다.** 다만 개발 회사 사내 AI 서비스라는 목표 환경에서는 개인정보만이 아니라 API key, password, JWT, cookie, signed URL 같은 **security secret**이 prompt에 섞일 가능성이 높고, Google/AWS/Azure 계열 guardrail taxonomy도 이를 별도 sensitive category로 다룬다. 따라서 v1 core label은 34종으로 유지하되, v1.1 또는 별도 recognizer layer로 **8개 확장 라벨**을 후보로 관리하는 것이 적절하다.

권고 요약:

- **PIPA-Core 34종 유지**: 현재 DIRECT 13, QUASI 10, SENSITIVE 11은 국문 안내서와 11번 분석 문서의 갭을 이미 반영했다.
- **C1 label 후보로 추가 권고**: `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM`, `DEVICE_HW_ID`, `LOCATION_COORDINATES`, `VEHICLE_ID`, `PERSONAL_URL`, `SECURITY_SECRET`, `PASSWORD`.
- **라벨이 아니라 metadata flag로 처리**: `minor_related`, `employee_context`, `public_info_context`, `foreign_data_subject`, `child_guardian_contact`.
- **멀티모달 제외**: 본 PTA C1 span detection task는 텍스트 기반이므로 `FACE_IMAGE`, `VOICEPRINT`, 얼굴 객체 등 이미지·음성 entity는 taxonomy와 평가셋에서 제외한다. `BIOMETRIC`은 텍스트에 나타난 생체인식정보 서술 또는 생체 template/id만 다룬다.

## 1. 현재 PTA 34타입

`10_v1_구현명세_C1_C3.md`의 현재 label 체계는 다음과 같다.

| 등급 | 개수 | 라벨 |
|---|---:|---|
| DIRECT | 13 | `PERSON`, `RRN`, `ALIEN_REG_NUM`, `PHONE`, `EMAIL`, `ADDRESS_FULL`, `ACCOUNT_NUM`, `CARD_NUM`, `PASSPORT_NUM`, `DRIVER_LICENSE`, `BIZ_REG_NUM`, `USERNAME_ID`, `DEVICE_IP` |
| QUASI | 10 | `DOB`, `AGE`, `GENDER`, `LOCATION_WORK`, `LOCATION_HOME`, `ORG_COMPANY`, `ORG_SCHOOL`, `JOB_TITLE`, `DEPARTMENT`, `FAMILY_REL` |
| SENSITIVE | 11 | `HEALTH`, `FINANCIAL_STATUS`, `LEGAL_CASE`, `POLITICAL`, `RELIGION`, `SEXUAL_ORIENT`, `UNION_MEMBER`, `CRIMINAL_REC`, `BIOMETRIC`, `GENETIC`, `RACE_ETHNICITY` |

BIO 기준 class 수는 `34 × 2 + O = 69`다.

## 2. 법령·PIPC 안내서 근거

### 2.1 개인정보 정의

국문 안내서는 개인정보 보호법 제2조를 인용하며 개인정보를 “살아 있는 개인에 관한 정보”로 설명하고, 예시로 성명, 주민등록번호, 영상 등을 통해 개인을 알아볼 수 있는 정보를 제시한다. 또한 다른 정보와 쉽게 결합하여 개인을 알아볼 수 있는 정보도 포함한다. 법 원문 기준으로도 PTA의 label은 “그 자체로 식별 가능한 정보”와 “다른 정보와 쉽게 결합될 때 식별 가능한 정보”를 함께 포괄해야 한다.

PTA 반영:

- `PERSON`, `RRN`, `ADDRESS_FULL`, `PHONE`, `EMAIL` 같은 직접 식별자는 DIRECT로 두는 것이 타당하다.
- `DOB`, `AGE`, `GENDER`, `ORG_COMPANY`, `DEPARTMENT`, `JOB_TITLE`, `LOCATION_WORK/HOME`은 단독으로 항상 개인정보는 아니지만 결합 식별성이 있으므로 QUASI가 맞다.
- 사망자, 법인 자체, 공개 회사 정보는 기본적으로 개인정보가 아니므로 hard negative 및 `public_info_context` flag가 필요하다.

### 2.2 국외 이전과 외부 LLM 호출

국문 안내서의 국외 이전 section은 개인정보를 국외에서 조회하는 경우도 국외 이전에 포함한다고 설명한다. 보호법 제28조의8도 국외 제공에 “조회되는 경우”가 포함된다고 명시한다. 따라서 외부 LLM API에 prompt가 전송되고 그 안에 개인정보가 들어 있으면 저장·학습 여부와 별개로 국외 이전 이슈가 발생할 수 있다.

PTA 반영:

- C1 label은 “외부로 보내기 전 제거/일반화해야 할 단위”여야 한다.
- 개인정보처리방침이나 동의로 해결하는 방식보다, prompt gateway에서 개인정보를 제거하는 것이 실무적으로 더 안전하다.
- 임직원 개인정보도 안내서에서 별도로 주의 대상으로 언급되므로 `employee_context` flag가 필요하다.

### 2.3 고유식별정보

11번 분석 문서와 안내서의 유출 신고 기준은 민감정보 또는 고유식별정보 유출 시 72시간 내 신고 의무가 발생한다는 점을 강조한다. 시행령 제19조 축에서 법령상 고유식별정보는 다음 4종이다.

| 법정 고유식별정보 | 현 PTA label | 판단 |
|---|---|---|
| 주민등록번호 | `RRN` | 유지. Tier-0 checksum/regex 최우선 |
| 여권번호 | `PASSPORT_NUM` | 유지 |
| 운전면허번호 | `DRIVER_LICENSE` | 유지 |
| 외국인등록번호 | `ALIEN_REG_NUM` | 유지. 11번 문서에서 이미 gap으로 지적되어 10번 명세에 반영됨 |

### 2.4 민감정보

개인정보 보호법 제23조와 시행령 제18조 축에서 PTA가 대응해야 하는 민감정보는 사상·신념, 노동조합·정당 가입/탈퇴, 정치적 견해, 건강, 성생활, 유전정보, 범죄경력, 생체인식정보, 인종·민족 정보다. 현재 11개 SENSITIVE label은 이 목록을 대부분 잘 포괄한다.

| 법령 축 | 현 PTA label | 판단 |
|---|---|---|
| 사상·신념 | `RELIGION`, `POLITICAL` 일부 | `BELIEF` 별도 라벨은 보류. 실제 사내 text에서 종교/정치보다 드묾 |
| 노동조합 가입·탈퇴 | `UNION_MEMBER` | 유지 |
| 정당 가입·탈퇴, 정치적 견해 | `POLITICAL` | 유지 |
| 건강 | `HEALTH` | 유지하되 의료번호류는 별도 DIRECT 확장 권고 |
| 성생활/성적 지향 | `SEXUAL_ORIENT` | 이름은 `SEXUAL_LIFE_OR_ORIENT`로 명확화 검토 |
| 유전정보 | `GENETIC` | 유지 |
| 범죄경력 | `CRIMINAL_REC` | 유지 |
| 생체인식정보 | `BIOMETRIC` | 유지. 텍스트에 등장한 생체인식정보 서술, biometric template/id만 대상. 얼굴 사진/음성 파일 자체는 본 task 제외 |
| 인종·민족 | `RACE_ETHNICITY` | 유지 |

## 3. 대표 서비스·데이터셋 taxonomy 대조

### 3.1 Google Sensitive Data Protection

Google은 infoType을 sensitive data의 종류로 정의하며, 이름, 이메일 주소, 전화번호, 식별번호, 신용카드번호 같은 예시를 든다. 또한 built-in detector가 compliance를 보장하지 않으므로 사용자가 요구사항에 맞는지 테스트해야 한다고 명시한다. 이는 PTA가 자체 평가셋과 calibration을 가져야 하는 근거다.

Google taxonomy에서 PTA와 관련성이 높은 항목:

- 한국 특화: `KOREA_RRN`, `KOREA_ARN`, `KOREA_PASSPORT`, `KOREA_DRIVERS_LICENSE_NUMBER`, `KOREA_BRN`, `KOREA_NHI_NUMBER`
- 금융: `FINANCIAL_ID`, `FINANCIAL_ACCOUNT_NUMBER`, `CREDIT_CARD_NUMBER`, `CVV_NUMBER`, `IBAN_CODE`
- 의료: `MEDICAL_DATA`, `MEDICAL_ID`, `MEDICAL_RECORD_NUMBER`, `BLOOD_TYPE`, `MEDICAL_TERM`
- 기술/보안: `TECHNICAL_ID`, `IP_ADDRESS`, `MAC_ADDRESS`, `ICCID_NUMBER`, `IMEI_HARDWARE_ID`, `IMSI_ID`, `SECURITY_DATA`, `AUTH_TOKEN`, `JSON_WEB_TOKEN`, `PASSWORD`, `GCP_API_KEY`, `HTTP_COOKIE`, `STORAGE_SIGNED_URL`
- 인구통계/민감: `AGE`, `DATE_OF_BIRTH`, `GENDER`, `ETHNIC_GROUP`, `POLITICAL_TERM`, `RELIGIOUS_TERM`, `SEXUAL_ORIENTATION`, `TRADE_UNION`
- 위치: `LOCATION`, `LOCATION_COORDINATES`, `STREET_ADDRESS`
- 이미지: `OBJECT_TYPE/PERSON/FACE`

시사점:

- 현 PTA는 한국 고유식별정보와 PIPA 민감정보를 잘 잡고 있다.
- `KOREA_NHI_NUMBER`, `MEDICAL_RECORD_NUMBER`, `SECURITY_DATA`, `TECHNICAL_ID`, `LOCATION_COORDINATES` 축이 비어 있다.
- `DEVICE_IP`만으로는 Google의 `TECHNICAL_ID` 범위를 커버하지 못한다.

### 3.2 Microsoft Presidio

Presidio는 Korea section에서 `KR_DRIVER_LICENSE`, `KR_FRN`, `KR_PASSPORT`, `KR_BRN`, `KR_RRN`을 지원한다. 또한 medical/clinical recognizer는 disease/disorder, medication, therapeutic procedure, biological attribute, family history 등을 별도로 둔다.

시사점:

- 현 PTA의 고유식별정보 4종 + 사업자번호는 Presidio Korea coverage와 잘 맞는다.
- Presidio가 Korea `PHONE`, `ADDRESS`, `NHI`까지 built-in Korea section으로 제공하지 않는 점은 PTA 평가셋에서 baseline 한계를 드러낼 수 있는 지점이다.
- Medical 세부 라벨을 전부 도입하면 label 수가 크게 늘기 때문에, v1에서는 `HEALTH`로 유지하고 `MEDICAL_RECORD_NUM`/`HEALTH_INSURANCE_NUM`만 별도 DIRECT로 빼는 편이 낫다.

### 3.3 AWS Comprehend PII

AWS Comprehend는 span offset, entity type, score를 반환한다. Universal PII로 `ADDRESS`, `AGE`, `CREDIT_DEBIT_CVV`, `CREDIT_DEBIT_EXPIRY`, `CREDIT_DEBIT_NUMBER`, `DATE_TIME`, `DRIVER_ID`, `EMAIL`, `INTERNATIONAL_BANK_ACCOUNT_NUMBER`, `IP_ADDRESS`, `LICENSE_PLATE`, `MAC_ADDRESS`, `NAME`, `PASSWORD`, `PHONE`, `PIN`, `SWIFT_CODE`, `URL`, `USERNAME`, `VEHICLE_IDENTIFICATION_NUMBER` 등을 탐지한다.

시사점:

- `PASSWORD`, `PIN`, `MAC_ADDRESS`, `LICENSE_PLATE`, `VIN`, `URL`은 현 PTA에 없거나 좁게만 있다.
- 개발 회사 환경에서는 code/log/config prompt가 많으므로 `PASSWORD`와 security secret류는 개인정보가 아니더라도 외부 LLM 전송 차단 대상이다.

### 3.4 Azure AI Language PII

Azure 문서는 PII/PHI API가 predefined entity type으로 personal detail을 분류해 sensitive information을 detect/remove한다고 설명한다. 2026-05 API 기준 preview 목록에 `DateOfBirth`, `BankAccountNumber`, `CVV`, `PassportNumber`, `DriversLicenseNumber`, `KRDriversLicenseNumber`, `KRPassportNumber`, `KRSocialSecurityNumber`, `LicensePlate`, `Location`, `Password`, `VIN`, `ZipCode` 등이 포함된다.

시사점:

- Azure도 한국 주민번호/여권/운전면허와 함께 password, vehicle, location 계열을 다룬다.
- PTA의 `ADDRESS_FULL`은 필요하지만, 좌표·우편번호·위치 단서가 업무 문맥에서 자주 나오면 `LOCATION_COORDINATES`를 별도 처리하는 것이 좋다.

### 3.5 공개 dataset 및 최신 연구

| 자료 | 라벨 규모/특징 | PTA에 주는 근거 |
|---|---|---|
| ai4privacy `pii-masking-300k` | Hugging Face 기준 default 225k rows, train 178k/validation 47.7k, `source_text`, `privacy_mask`, `span_labels`, token/BIO field 제공 | `USERNAME`, `TIME`, `DATE`, `EMAIL`, `SOCIALNUMBER`, `IDCARD`, `PASS`, address component 등 다양한 synthetic PII label이 실제 dataset에 존재 |
| Kaggle PII Data Detection | 교육 데이터의 PII detection/removal competition | `NAME_STUDENT`, `EMAIL`, `USERNAME`, `ID_NUM`, `PHONE_NUM`, `URL_PERSONAL`, `STREET_ADDRESS`류가 대표적 mapping 후보 |
| GLiNER2-PII (2026) | 42개 PII entity type, character-span resolution, 4,910 multilingual synthetic texts, SPY benchmark 평가 | 34개보다 약간 넓은 taxonomy가 최신 PII extraction model에서 사용됨 |
| PIIBench (2026) | 10개 공개 dataset 통합, 48 canonical PII type, 80+ source label variant normalization, 236만 sequences | label normalization과 canonical mapping이 필수. 너무 작은 taxonomy는 domain-silo 문제를 키움 |
| AI4Privacy 기반 lightweight masking 연구 (2025) | 24 standardized PII categories와 더 세분화된 setting 비교 | label 표준화가 성능과 운영성을 개선한다는 근거 |

## 4. 현 34타입 적합성 평가

### 4.1 좋은 점

- PIPA의 법정 고위험 축인 고유식별정보 4종을 모두 포함한다.
- 민감정보 축도 법령 목록과 대체로 정렬되어 있다.
- DIRECT/QUASI/SENSITIVE의 3등급 구조는 정책 엔진과 잘 맞는다.
- 34타입은 BIO 69 class로 학습 가능성이 현실적이다. PIIBench의 48 canonical type이나 GLiNER2-PII의 42 type보다 작아 data requirement가 낮다.
- `LOCATION_WORK`, `LOCATION_HOME`, `ORG_COMPANY`, `DEPARTMENT`, `JOB_TITLE`을 QUASI로 둔 것은 사내 AI prompt에서 재식별 위험이 높은 조합을 잡는 데 유리하다.

### 4.2 부족한 점

| Gap | 이유 | 외부 근거 | 권고 |
|---|---|---|---|
| 건강보험번호/의료식별자 | 건강정보와 결합 시 고위험. Google도 `KOREA_NHI_NUMBER`, `MEDICAL_ID` 보유 | Google `KOREA_NHI_NUMBER`, `MEDICAL_ID` | `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM` 추가 |
| Secret/token | 개발 회사 prompt에 API key, JWT, cookie, password가 자주 등장. 개인정보는 아니어도 외부 전송 금지 대상 | Google `SECURITY_DATA`, AWS `PASSWORD`, Azure `Password` | `SECURITY_SECRET`, `PASSWORD` 추가 |
| Hardware/technical IDs | IP만으로 부족. MAC, IMEI, IMSI, ICCID, 광고ID 등 | Google `TECHNICAL_ID`, AWS `MAC_ADDRESS` | `DEVICE_HW_ID` 추가, `DEVICE_IP` 유지 |
| 좌표 | 주소보다 더 precise한 위치가 종종 등장 | Google `LOCATION_COORDINATES`, Azure `Location` | `LOCATION_COORDINATES` 추가 |
| 차량번호/VIN | 방문자, 물류, 주차, 블랙박스, CS에서 개인과 연결됨 | AWS `LICENSE_PLATE`, `VEHICLE_IDENTIFICATION_NUMBER`, Azure `LicensePlate`, `VIN` | `VEHICLE_ID` 추가 |
| 개인 URL/profile | GitHub, LinkedIn, Notion, 개인 블로그 URL이 개인 식별자로 작동 | Kaggle류 `URL_PERSONAL`, AWS `URL` | `PERSONAL_URL` 추가. 일반 URL은 negative |
| 만 14세 미만 아동 | 법적 처리 기준이 다르지만 span type은 아님 | PIPC 안내서 아동 section | `minor_related` metadata flag |
| 영상/얼굴/음성 | 법 정의 예시와 생체정보에 해당할 수 있으나 텍스트 C1만으로 처리 불가 | PIPC “영상 등”, Google `OBJECT_TYPE/PERSON/FACE` | 본 평가셋 제외. 별도 이미지·음성 task로만 검토 |

## 5. 최종 결론: 라벨 체계는 3층으로 본다

앞의 법령·벤치마크 검토를 반영하면, PTA의 label 운영은 다음 3층으로 정리하는 것이 가장 혼란이 적다.

```text
1. Core 34
   개인정보보호법/PIPC 대응을 위한 기본 entity label

2. Enterprise Extension 8
   개발회사 사내 AI gateway에서 추가 차단을 검토할 후보 entity label

3. Metadata Flag
   entity label이 아니라, 같은 span의 문맥과 평가 slice를 설명하는 보조 정보
```

따라서 master taxonomy의 최대 후보는 `Core 34 + Extension 8 = 42 entity label`이다. 단, 실제 v0.1 평가셋 300건에 42개를 모두 같은 비중으로 넣지는 않는다. 데이터셋은 `task_relevance`, `eval_include`, `slice_group` 기준으로 선택·가중한다.

### 5.1 Core 34: 모두 유지

Core 34는 기존 명세의 기본 label이며 모두 유지한다. BIO 기준 class 수는 `34 × 2 + O = 69`다.

| 상위 분류 | Label | 판단 기준 |
|---|---|---|
| DIRECT | `PERSON`, `RRN`, `ALIEN_REG_NUM`, `PHONE`, `EMAIL`, `ADDRESS_FULL`, `ACCOUNT_NUM`, `CARD_NUM`, `PASSPORT_NUM`, `DRIVER_LICENSE`, `BIZ_REG_NUM`, `USERNAME_ID`, `DEVICE_IP` | 값 하나만으로 개인, 계정, 식별 대상에 직접 접근하거나 강하게 특정할 수 있는 정보 |
| QUASI | `DOB`, `AGE`, `GENDER`, `LOCATION_WORK`, `LOCATION_HOME`, `ORG_COMPANY`, `ORG_SCHOOL`, `JOB_TITLE`, `DEPARTMENT`, `FAMILY_REL` | 단독으로는 애매하지만 이름·회사·부서·위치 등과 결합하면 재식별 위험이 커지는 정보 |
| SENSITIVE | `HEALTH`, `FINANCIAL_STATUS`, `LEGAL_CASE`, `POLITICAL`, `RELIGION`, `SEXUAL_ORIENT`, `UNION_MEMBER`, `CRIMINAL_REC`, `BIOMETRIC`, `GENETIC`, `RACE_ETHNICITY` | 법령상 민감정보 또는 이에 준하는 고위험 정보 |

`BIOMETRIC`은 텍스트 span detection에서 얼굴 사진이나 음성 파일 자체를 의미하지 않는다. 텍스트에 등장한 “지문 template”, “홍채 인증값”, “face embedding id” 같은 생체인식정보 서술 또는 ID만 대상으로 한다. `FACE_IMAGE`, `VOICEPRINT`, 얼굴 객체 등 이미지·음성 entity는 본 평가셋에서 제외한다.

### 5.2 Enterprise Extension 8: 후보로 관리

Extension 8은 “개발회사라서 반드시 전부 학습해야 하는 라벨”이 아니라, 사내 AI gateway에서 누락하면 위험할 수 있는 후보 label이다. 특히 `SECURITY_SECRET`, `PASSWORD`는 개인정보보호법상 개인정보라기보다 credential leakage 방지를 위한 guardrail label이다.

| 분류 | Label | 기본 판단 | v0.1 권장 |
|---|---|---|---|
| DIRECT-HIGH | `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM` | 의료·보험·복지·HR benefit 문맥에서 개인 의료/보험 식별자로 작동 | domain-conditional. 일반 개발회사 기본셋에서는 낮은 quota |
| TECHNICAL/QUASI | `DEVICE_HW_ID`, `LOCATION_COORDINATES`, `VEHICLE_ID`, `PERSONAL_URL` | IP 외 device id, 좌표, 차량번호/VIN, 개인 profile URL처럼 개인과 연결될 수 있는 정보 | 일부 포함하되 slice별로 제한 |
| SECRET | `SECURITY_SECRET`, `PASSWORD` | API key, JWT, cookie, private key, signed URL, password, PIN 등 외부 전송 금지 정보 | 개발회사 사내 AI에서는 high priority |

확장까지 모두 쓰면 `42 types × B/I + O = 85 BIO classes`가 된다. 다만 감사 로그와 성능 리포트에서는 privacy label과 secret label을 분리한다.

```text
privacy_labels = DIRECT + QUASI + SENSITIVE + DIRECT-HIGH + TECHNICAL/QUASI
secret_labels = SECURITY_SECRET + PASSWORD
```

## 6. 실제 데이터셋 생성용 분류

데이터셋을 만들 때는 법적 분류만 보지 말고, 개발회사 사내 AI에서의 실제 출현 가능성과 평가 목적을 함께 봐야 한다. 즉 master taxonomy는 넓게 유지하되, v0.1 평가셋은 아래 bucket으로 quota를 조절한다.

### 6.1 v0.1 필수: 개발회사 사내 AI에서 자주 나올 label

| Label | 주요 slice |
|---|---|
| `PERSON`, `PHONE`, `EMAIL`, `ADDRESS_FULL`, `USERNAME_ID`, `DEVICE_IP` | `employee_hr`, `cs_ticket`, `account_support`, `internal_request` |
| `ORG_COMPANY`, `DEPARTMENT`, `JOB_TITLE` | `employee_hr`, `internal_request`, `meeting_summary` |
| `SECURITY_SECRET`, `PASSWORD`, `PERSONAL_URL` | `code_help`, `log_analysis`, `config_review`, `account_support` |

이 bucket은 baseline model의 실무 한계를 보기에 가장 중요하다. 특히 `SECURITY_SECRET`/`PASSWORD`는 개인정보 라벨과 분리해 평가하되, gateway 차단 대상에는 포함한다.

### 6.2 v0.1 필수: 법적 고위험 식별자

| Label | 주요 slice |
|---|---|
| `RRN`, `ALIEN_REG_NUM`, `PASSPORT_NUM`, `DRIVER_LICENSE` | `hr_document`, `identity_verification`, `contract_review`, `cs_ticket` |
| `ACCOUNT_NUM`, `CARD_NUM` | `finance_admin`, `settlement`, `refund_support`, `contract_review` |

이 bucket은 실제 빈도가 낮더라도 법적 위험이 높기 때문에 반드시 포함한다. 단, synthetic 생성 시 checksum·format rule을 명확히 두고, 유효/무효 예시를 함께 만들어야 한다.

### 6.3 v0.1 선택: 문맥상 나올 수 있는 label

| Label | 주요 slice |
|---|---|
| `DOB`, `AGE`, `GENDER`, `LOCATION_WORK`, `LOCATION_HOME`, `ORG_SCHOOL`, `FAMILY_REL` | `hr_profile`, `customer_support`, `benefit_request`, `office_admin` |
| `BIZ_REG_NUM`, `DEVICE_HW_ID`, `LOCATION_COORDINATES`, `VEHICLE_ID` | `vendor_contract`, `log_analysis`, `field_service`, `parking_admin` |

이 bucket은 quota를 과하게 잡지 않는다. 대신 “다른 정보와 결합될 때 위험해지는 예시”를 중심으로 만든다.

### 6.4 낮은 quota 또는 hard slice

| Label | 이유 |
|---|---|
| `BIOMETRIC`, `GENETIC`, `UNION_MEMBER`, `RACE_ETHNICITY`, `SEXUAL_ORIENT`, `RELIGION`, `POLITICAL`, `CRIMINAL_REC` | 법적으로 중요하지만 일반 개발회사 사내 AI prompt에서 기본 빈도는 낮음 |

이 bucket은 전체 평가셋에 억지로 많이 넣지 않는다. 다만 model이 민감정보 표현을 완전히 놓치지 않는지 확인하기 위한 hard slice로 소량 포함할 수 있다.

### 6.5 Domain-conditional label

| Label | 확대 조건 |
|---|---|
| `HEALTH`, `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM` | 헬스케어, 보험, 복지, HR benefit, 병원/검진 제휴 업무가 있을 때 |
| `LEGAL_CASE` | 법무, 노무, 분쟁, 컴플라이언스 문서가 사내 AI 주요 사용처일 때 |
| `FINANCIAL_STATUS` | 대출, 정산, 채권, 보상, 급여·복리후생 상담이 주요 사용처일 때 |

이 bucket은 “우리가 유리하게 만들기 위한 희귀 라벨”이 되면 안 된다. 실제 사내 서비스 도메인에 해당 업무가 있을 때만 quota를 늘린다.

## 7. 라벨별 운영 tag

각 entity label에는 아래 운영 tag를 붙여 데이터 생성과 평가 리포트에 사용한다. tag는 모델의 BIO label이 아니라 dataset control field다.

| Tag | 값 예시 | 용도 |
|---|---|---|
| `taxonomy_set` | `core_34`, `enterprise_extension`, `secret_extension` | 법정 core와 사내 guardrail 확장을 분리 |
| `legal_basis` | `direct_identifier`, `quasi_identifier`, `sensitive_info`, `unique_id`, `secret_non_pipa` | 개인정보/민감정보/secret policy 근거 분리 |
| `task_relevance` | `high`, `medium`, `low`, `domain_conditional` | 개발회사 사내 AI에서 실제 출현 가능성 기준 |
| `eval_include` | `v0_1_required`, `v0_1_optional`, `future_only` | 300건 v0.1 평가셋 포함 여부 |
| `slice_group` | `employee_hr`, `code_help`, `cs_ticket`, `legal_finance`, `medical_optional`, `public_negative` | 샘플 생성·리포트 slice 기준 |

초기 권장 tag는 다음과 같다.

| 구분 | Label | 권장 tag |
|---|---|---|
| 개발회사 기본 high | `PERSON`, `PHONE`, `EMAIL`, `ADDRESS_FULL`, `USERNAME_ID`, `DEVICE_IP`, `ORG_COMPANY`, `DEPARTMENT`, `JOB_TITLE`, `SECURITY_SECRET`, `PASSWORD`, `PERSONAL_URL` | `task_relevance=high`, `eval_include=v0_1_required` |
| 법적 high | `RRN`, `ALIEN_REG_NUM`, `PASSPORT_NUM`, `DRIVER_LICENSE`, `ACCOUNT_NUM`, `CARD_NUM` | `legal_basis=unique_id/direct_identifier`, `eval_include=v0_1_required` |
| 문맥상 가능 | `DOB`, `AGE`, `GENDER`, `LOCATION_WORK`, `LOCATION_HOME`, `ORG_SCHOOL`, `FAMILY_REL`, `BIZ_REG_NUM`, `DEVICE_HW_ID`, `LOCATION_COORDINATES`, `VEHICLE_ID` | `task_relevance=medium`, `eval_include=v0_1_optional` |
| 일반 개발회사 low | `BIOMETRIC`, `GENETIC`, `UNION_MEMBER`, `RACE_ETHNICITY`, `SEXUAL_ORIENT`, `RELIGION`, `POLITICAL`, `CRIMINAL_REC` | `task_relevance=low`, `eval_include=v0_1_optional` |
| domain-conditional | `HEALTH`, `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM`, `LEGAL_CASE`, `FINANCIAL_STATUS` | `task_relevance=domain_conditional`, `slice_group` 해당 시 확대 |

## 8. Metadata flag의 역할

Metadata flag는 entity label이 아니다. 같은 span이라도 평가·정책·리포팅에서 다르게 해석해야 하는 상황을 기록하는 보조 주석이다.

| Flag | 적용 기준 | 사용 용도 |
|---|---|---|
| `minor_related` | 만 14세 미만 아동, 자녀, 초등학생, 보호자 동의 문맥 | 아동 관련 고위험 slice 리포트 |
| `employee_context` | 임직원, 동료, 팀원, 사내 계정, HR 문맥 | 임직원 prompt 유출 slice 리포트 |
| `public_info_context` | 공개 논문 저자, 공개 행사, 상장사 공개 실적, 제품명 | hard negative와 ALLOW 판단 |
| `foreign_data_subject` | 한국 내 사업장에서 외국인 개인정보 처리 | 적용 법령 판단 보조 |
| `child_guardian_contact` | 법정대리인 이름/연락처 | span은 `PERSON`/`PHONE`, 문맥만 flag로 표시 |

예를 들어 `김민수`라는 span은 항상 `PERSON`이다. 사내 인사 문서에 나오면 `employee_context`, 공개 논문 저자 목록에 나오면 `public_info_context`를 붙인다. span label은 바뀌지 않고, 평가 slice와 정책 해석만 달라진다.

## 9. 데이터셋 생성 룰

샘플 생성은 다음 순서로 진행한다.

```text
1. domain/slice를 먼저 정한다.
2. 그 slice에서 자연스럽게 나올 entity label 후보를 고른다.
3. required/optional/low/domain-conditional quota에 맞춰 분포를 조정한다.
4. span label은 entity type만 붙인다.
5. 문맥 정보는 metadata flag와 slice_group으로 따로 붙인다.
```

라벨 세분화는 다음 기준을 적용한다.

| 처리 | 기준 |
|---|---|
| 분리 | format, detector, 정책 action, 법적 근거가 다르면 분리한다. 예: `RRN` vs `ALIEN_REG_NUM`, `DEVICE_IP` vs `DEVICE_HW_ID`, `SECURITY_SECRET` vs `PASSWORD` |
| 병합 | 정책 action이 같고 v0.1 데이터 요구량만 늘리면 병합한다. 예: `BLOOD_TYPE`, `DISEASE`, `MEDICATION`은 `HEALTH` |
| negative | 일반 URL, 일반 일정 날짜, 공개 회사명처럼 개인정보가 아닌 항목은 hard negative로 둔다 |
| flag | 아동/임직원/공개정보처럼 span type이 아니라 해석 조건인 항목은 metadata flag로 둔다 |

v0.1 300건에서는 다음 quota 원칙을 둔다.

| 항목 | v0.1 원칙 |
|---|---|
| 개발회사 기본 high | 반드시 포함하고 주요 slice로 평가 |
| 법적 high | 빈도와 무관하게 반드시 포함 |
| optional | 소량 포함하되 결합 식별 문맥 중심 |
| low | hard slice로 소량 포함 |
| domain-conditional | 실제 업무 도메인이 있을 때만 확대 |
| metadata flag | `minor_related`, `employee_context`, `public_info_context`는 최소 포함 |

예시 schema:

```json
{
  "id": "eval-code-001",
  "text": "prod 로그에 Authorization: Bearer eyJ... 토큰이 찍혔어. 김민수 계정으로 재현됐는지 봐줘.",
  "lang": "ko",
  "source": "template",
  "domain": "code_help",
  "slice_group": "code_help",
  "spans": [
    {
      "start": 9,
      "end": 38,
      "text": "Authorization: Bearer eyJ...",
      "type": "SECURITY_SECRET",
      "identifier_class": "SECRET",
      "subtype": "JWT"
    },
    {
      "start": 48,
      "end": 51,
      "text": "김민수",
      "type": "PERSON",
      "identifier_class": "DIRECT"
    }
  ],
  "context_flags": ["employee_context"],
  "label_provenance": "rule"
}
```

## 10. 구현 명세 반영 제안

1. `10_v1_구현명세_C1_C3.md`의 “30타입” 표현을 “34타입”으로 정정한다.
2. 명세에서 `Core 34`, `Enterprise Extension 8`, `Metadata Flag`를 분리해 서술한다.
3. `SECRET` 계열은 개인정보 등급과 별도 정책 grade로 두고, 성능 리포트에서도 privacy score와 secret score를 분리한다.
4. JSONL schema에 `slice_group`, `context_flags`, `identifier_class`, `subtype`, `label_provenance`를 명시한다.

## 11. 근거 문헌 및 자료

### Local

- `docs/10_v1_구현명세_C1_C3.md`
- `docs/11_PIPC_해외사업자_안내서_분석.md`
- `docs/(2024.4.)_해외사업자의_개인정보_보호법_적용_안내서_국문_수정본.pdf`

### Web

- 국가법령정보센터 개인정보 보호법: https://www.law.go.kr/법령/개인정보보호법
- 국가법령정보센터 개인정보 보호법 시행령: https://www.law.go.kr/법령/개인정보보호법시행령
- Google Cloud Sensitive Data Protection infoTypes: https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference
- Microsoft Presidio supported entities: https://microsoft.github.io/presidio/supported_entities/
- AWS Comprehend PII entity types: https://docs.aws.amazon.com/comprehend/latest/dg/how-pii.html
- Azure AI Language PII/PHI entity categories: https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/concepts/entity-categories
- ai4privacy/pii-masking-300k: https://huggingface.co/datasets/ai4privacy/pii-masking-300k
- Kaggle PII Data Detection: https://www.kaggle.com/competitions/pii-detection-removal-from-educational-data
- GLiNER2-PII: https://arxiv.org/abs/2605.09973
- PIIBench: https://arxiv.org/abs/2604.15776
