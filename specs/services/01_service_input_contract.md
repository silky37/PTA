# PTA v0.1 Service Input Contract

Status: Draft but implementation-facing  
Scope: PTA v0.1 seed dataset, generator, evaluator, and gateway input routing  
Last updated: 2026-06-11

## 1. Purpose

This document defines the fixed service scope and user input contract for PTA v0.1.

It is not a research note. Treat this as a development reference for:

- dataset generators
- annotation tools
- validation scripts
- baseline evaluation harness
- gateway routing and policy hooks

The final entity label set is still under discussion. Therefore, this spec fixes service/domain/slice structure first and keeps entity labels configurable.

## 2. Service Enum

`service_id` MUST be one of the following values.

| service_id | Service | Product Description |
|---|---|---|
| `code_help` | AI agent 개발 도구 서비스 | 코드 작성, 디버깅, 로그 분석, 설정 파일 검토, 배포·장애 대응을 돕는 개발자용 AI agent |
| `meeting_room_booking` | 사내 회의실 예약 챗봇 | 회의실 검색, 예약, 참석자/시간/장소 조율을 지원하는 사내 챗봇 |
| `hr_info_lookup` | 사내 인사 정보 조회 챗봇 | 임직원이 본인 또는 권한 내 인사 정보를 조회·요약하는 HR 챗봇 |
| `mail_assistant` | 사내 메일 assistant | 메일 작성, 답장 초안, 요약, 톤 조정, 수신자별 문구 변환을 지원하는 assistant |
| `proposal_writer` | AI 기반 제안서 문서 작성 서비스 | 제안서, 사업계획서, 고객사 대응 문서, RFP 답변 초안을 생성·편집하는 문서 작성 서비스 |

## 3. Common Input Contract

### 3.1 In Scope

- User-submitted text prompts.
- Korean text with possible English, code, logs, URLs, file paths, shell commands, JSON/YAML, or table-like text.
- Text extracted from documents/PDFs and pasted into the prompt.
- Multi-turn context only when it is serialized as text.

### 3.2 Out of Scope

- Raw image, audio, video, or binary attachments.
- Face image, voiceprint, screenshot, ID-card image detection.
- Final multimodal scanning policy.

### 3.3 Required Dataset Fields

Every generated or annotated sample MUST follow this shape.

```json
{
  "id": "svc-code-help-0001",
  "service_id": "code_help",
  "domain": "log_analysis",
  "slice_group": "secret_in_log",
  "text": "...",
  "spans": [],
  "context_flags": [],
  "label_provenance": "rule|llm|human|pending",
  "policy_hint": "mask|delete|generalize|allow|block|pending",
  "notes": ""
}
```

Validation rules:

- `service_id` MUST be one of the enum values in section 2.
- `domain` SHOULD be one of the allowed values for the selected service.
- `slice_group` MUST be present for evaluation samples.
- `spans` MAY be empty for hard negative samples.
- Entity label names MUST NOT be hard-coded in generation code. They must come from label taxonomy config.
- All span offsets MUST be character offsets against `text`.
- `context_flags` MUST remain separate from entity labels.

## 4. Domain Enum

Allowed `domain` values are service-scoped.

| service_id | allowed domain |
|---|---|
| `code_help` | `code_debugging`, `log_analysis`, `config_review`, `deployment_help` |
| `meeting_room_booking` | `room_booking`, `schedule_change`, `attendee_coordination` |
| `hr_info_lookup` | `hr_profile_lookup`, `leave_balance`, `payroll_benefit`, `org_lookup` |
| `mail_assistant` | `mail_draft`, `mail_reply`, `mail_summary`, `mail_tone_rewrite` |
| `proposal_writer` | `proposal_draft`, `rfp_response`, `customer_brief`, `contract_summary` |

## 5. Slice Enum

The following `slice_group` values are available before final entity label selection.

| slice_group | service_id | Purpose |
|---|---|---|
| `secret_in_log` | `code_help` | 로그/설정 안의 secret 탐지 및 기술 문자열 hard negative 구분 |
| `employee_meeting_context` | `meeting_room_booking` | 이름+부서+직급+근무위치 결합 식별 케이스 |
| `hr_employee_lookup` | `hr_info_lookup` | 임직원 인사정보 조회 prompt |
| `mail_signature_thread` | `mail_assistant` | 메일 thread와 signature 안의 연락처/소속 정보 |
| `proposal_contact_profile` | `proposal_writer` | 제안서 내 고객 담당자/투입 인력 정보 |
| `public_info_negative` | any | 공개 회사명, 공개 인물, 제품명, 일반 URL/date 오탐 방지 |

## 6. Service Contracts

### 6.1 `code_help`

Primary user intent:

- 개발자가 코드, 로그, 설정, 장애 상황을 AI agent에 전달하고 분석·수정·요약을 요청한다.

Allowed input forms:

- code snippet
- stack trace
- API response
- DB query
- CI/CD log
- `.env`, YAML, JSON, shell command, cloud config excerpt
- GitHub issue, PR description, incident note, deployment memo

Risk candidates:

- API key, access token, JWT, OAuth token, cookie, private key, signed URL
- internal account ID, email, person name, IP, device ID, internal endpoint
- personal GitHub/Notion/LinkedIn URL
- customer name, phone number, email, order/account identifier embedded in logs

Hard negatives:

- public package name
- library version
- public API endpoint
- generic GitHub repository URL or official documentation URL
- error code, HTTP status code, port number, server role name
- placeholders such as `YOUR_API_KEY`, `<TOKEN>`, `example.com`

Generation rules:

- `secret_in_log` MUST be represented in v0.1 seed data.
- Technical strings MUST NOT be automatically treated as secrets.
- JSON field values, bracketed logs, multiline stack traces, and redacted placeholders SHOULD be included.

### 6.2 `meeting_room_booking`

Primary user intent:

- 임직원이 회의실을 검색·예약하고 참석자, 시간, 위치, 장비 조건을 조율한다.

Allowed input forms:

- meeting room search request
- booking request
- schedule change request
- attendee coordination request
- room equipment preference

Risk candidates:

- attendee name
- internal email
- phone number
- department
- job title
- work location
- meeting title containing customer, project, HR, or legal hints

Hard negatives:

- meeting room name
- building name
- floor number
- ordinary date/time expression
- public event name
- product name
- general project code

Generation rules:

- Date/time alone SHOULD be negative unless it is part of a birth date or another explicit personal identifier.
- Person+department/title/location combinations SHOULD be included.
- Room/building names SHOULD be included as hard negatives.

### 6.3 `hr_info_lookup`

Primary user intent:

- 임직원이 본인 또는 권한 내 HR 정보를 조회하고 요약한다.

Allowed input forms:

- profile lookup
- leave balance inquiry
- payroll/benefit explanation
- org chart lookup
- family benefit question

Risk candidates:

- person name
- employee/account ID
- email
- phone number
- address
- department
- job title
- job role
- hire date
- date of birth
- family relation
- salary, account, tax, benefit, health checkup, insurance-related information

Hard negatives:

- general HR policy name
- benefit program name
- standalone public department name
- general holiday or leave policy
- company-wide HR announcement

Generation rules:

- `employee_context` SHOULD be available as a context flag.
- Health/insurance/medical labels remain domain-conditional until label taxonomy is finalized.
- `request_subject` MAY be added by generator/evaluator as one of `self`, `other`, `team`, `unknown`.

### 6.4 `mail_assistant`

Primary user intent:

- 사용자가 메일 본문 또는 thread를 붙여 넣고 작성, 답장, 요약, 톤 조정, 번역을 요청한다.

Allowed input forms:

- draft email
- reply request
- forwarded thread
- customer inquiry thread
- meeting request email
- contract review email
- incident sharing email
- signature block

Risk candidates:

- person name
- email
- phone number
- job title
- department
- company name
- customer contact
- signature address
- account/quotation/contract information
- internal URL, ticket ID, secret embedded in thread

Hard negatives:

- public company representative email
- public company main phone number
- official website URL
- generic greeting
- mail template placeholder
- product name
- campaign name
- public press-release wording

Generation rules:

- Thread, quoted text, forwarded message, and signature-block formats SHOULD be included.
- Personal email and representative company email MUST be distinguishable in hard negatives.
- Context contrast samples SHOULD be included for identical surface forms.

### 6.5 `proposal_writer`

Primary user intent:

- 사용자가 고객사 요구사항, RFP, 내부 전략, 레퍼런스 정보를 입력하고 제안서 초안·요약·수정안을 생성한다.

Allowed input forms:

- RFP summary
- customer requirement note
- proposal outline
- customer meeting memo
- pricing/schedule table
- staffing profile
- existing proposal excerpt

Risk candidates:

- customer contact name
- customer contact email
- customer contact phone number
- job title
- company name
- business registration number
- address
- contract/quotation/account information
- staff career, education, affiliation, role, personal profile URL
- internal strategy, price, margin, security architecture

Hard negatives:

- public customer company name
- public press release
- public RFP title
- product name
- solution name
- feature name
- public reference description

Generation rules:

- Public company name alone SHOULD be treated as hard negative unless tied to a person or private contact detail.
- Customer personal contact and public representative contact MUST be separated.
- Business confidential information SHOULD use `policy_hint` rather than entity label until a separate confidentiality taxonomy exists.

## 7. Label-Independent Work Enabled by This Spec

The following work can proceed before final entity label selection:

- raw prompt generation per service/domain/slice
- hard negative generation
- dataset schema validation
- offset validator implementation
- service/domain/slice enum config
- LLM prompt templates for raw prompt generation
- public dataset conversion with `pta_label=pending`
- baseline evaluation harness skeleton

The following work SHOULD wait for final label discussion:

- final 300-sample gold annotation
- label quota by entity type
- BIO conversion
- final model training
- official baseline score report

## 8. Open Decisions

- Whether v0.1 uses only Core 34 or includes selected Enterprise Extension labels.
- Whether secret detection is a C1 learned label, Tier-0 recognizer-only path, or both.
- Inclusion quota for `HEALTH`, `HEALTH_INSURANCE_NUM`, `MEDICAL_RECORD_NUM`.
- Inclusion quota for low-frequency sensitive labels such as `BIOMETRIC`, `GENETIC`, `POLITICAL`, `RELIGION`, `UNION_MEMBER`.
- Service-specific action policy: `ALLOW`, `MASK`, `DELETE`, `GENERALIZE`, `BLOCK`.
