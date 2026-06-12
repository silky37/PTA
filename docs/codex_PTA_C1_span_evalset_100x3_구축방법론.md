 > **[SUPERSEDED]** 본 문서는 `12_C1_평가셋_v0.1_구축설계.md`로 대체되었다. 대체 사유: ① `specs/services/01_service_input_contract.md`와 미정렬 (service_id/domain/slice_group enum, 스키마 필수 필드, 라벨 하드코딩 금지 위반) ② 룰-예시-구현의 연결 구조 부재 ③ 코드 결함 (RRN checksum placeholder 구현, span 정렬 모호성, "민수 형" 경계 룰과 5.1 룰 간 모순). 이력 참고용으로 보존.

# PTA C1 Span 탐지 평가셋 100x3 구축 방법론

본 문서는 `10_v1_구현명세_C1_C3.md`의 PTA v1, 특히 **C1 문맥 기반 span 탐지**를 평가하기 위한 소규모 우선 평가셋 300건 구축 방법론을 정의한다. 목표는 개발 회사 사내 AI 서비스 환경에서 baseline (`mmBERT-base` 계열 token classifier, GLiNER/GLiNER2 zero-shot, Microsoft Presidio recognizer 등)이 흔히 놓칠 수 있는 span 탐지 한계를 공정하게 측정하는 것이다.

중요한 원칙은 **PTA에 유리하도록 인위적으로 만든 데이터가 아니라**, 사내 AI 서비스에서 자연스럽게 등장할 수 있고 공개적으로 설명 가능한 난이도 축을 사전에 고정한 평가셋을 만드는 것이다. 따라서 본 문서는 데이터 생성 전에 label schema, sampling quota, hard negative 기준, span boundary rule, 검수 rule을 먼저 명세한다.

## 1. PTA 모델 배경과 평가 초점

PTA v1은 C1과 C3로 구성된다.

- **C1 PTA-Core**: `mmBERT-base + BIO head + doc_risk auxiliary head` 기반의 span 탐지 모델이다. 34개 타입을 `DIRECT`, `QUASI`, `SENSITIVE`로 나누고, token classification 결과를 span 후처리기로 병합한다.
- **Tier-0 Recognizers**: RRN, 카드번호, 사업자번호처럼 checksum이나 형식 검증이 가능한 항목을 regex/checksum으로 먼저 잡는다.
- **Span 후처리기**: BIO span 병합, confidence calibration, coref-lite를 통한 동일 지시 대상 인덱스 통일을 수행한다.
- **C3 문맥 보존 처리**: C1이 잡은 span을 정책 테이블, VGH, surrogate dict, vault, rewriter로 처리한다.

이 평가셋의 직접 대상은 C1 span 탐지다. 따라서 C3의 anonymization 품질은 평가하지 않고, 다음 질문을 본다.

1. 문서 안에서 어떤 문자열이 개인정보 또는 민감정보 span인지 정확히 찾는가?
2. 같은 surface form이라도 context에 따라 span 여부가 달라지는 경우를 구분하는가?
3. 한국어 사내 문서 특유의 축약, 호칭, 표 형식, 메신저체, 코드 블록, OCR/복붙 오류에서 span boundary를 유지하는가?
4. `DIRECT`뿐 아니라 `QUASI`, `SENSITIVE`도 문맥상 드러날 때 span으로 잡는가?
5. 공개명, 제품명, 예시값, placeholder, dummy value를 과잉 탐지하지 않는가?

## 2. Baseline별 예상 한계와 평가 축

Baseline을 이기기 위한 adversarial trick을 만들지 않는다. 대신 각 baseline이 구조적으로 취약한 공개적인 축을 평가한다.

| Baseline | 강점 | 예상 한계 | 평가셋 반영 방식 |
|---|---|---|---|
| `mmBERT-base` + 일반 BIO fine-tuning | multilingual encoder, long-context 가능 | 한국 PII format 자체 지식 없음. 학습 전에는 PII detector가 아니며, fine-tuning 후에도 boundary/rare type 취약 | format 변형, 긴 문장 안 rare type, QUASI 조합 |
| GLiNER / GLiNER2 zero-shot | label prompt 기반 open type extraction | Korean locale-specific identifier, checksum type, 사내 약칭, label description 의존성 | label ambiguity, Korean-only expression, nested/overlapping-like context |
| Microsoft Presidio | regex/recognizer 기반 direct identifier에 강함 | 한국형 identifier coverage와 문맥형 QUASI/SENSITIVE 약함. nickname/phonetic number/line break 변형 취약 | checksum valid/invalid, 음차 숫자, 메신저체, hard negative |
| 단순 regex baseline | 정형 번호 탐지 강함 | context, alias, sensitive category, organization/person ambiguity 불가 | context contrastive pair, public-info negative |

평가 난이도 축은 다음 10개로 고정한다.

1. **Korean locale format**: 주민등록번호, 외국인등록번호, 사업자번호, 계좌, 휴대폰, 주소.
2. **Format perturbation**: 하이픈 생략, 공백 삽입, 줄바꿈, 괄호, slash, dot, zero-width-like spacing은 제외하고 일반 복붙 오류만 포함.
3. **Phonetic/colloquial expression**: `공일공`, `영일공`, `김 대리`, `민수형`, `우리 엄마`.
4. **Contextual ambiguity**: `김민수`가 개인 직원일 때와 논문 저자/공개 인물/예시명일 때.
5. **QUASI combination**: 회사, 부서, 직책, 연차, 나이, 근무지, 학교가 결합될 때.
6. **SENSITIVE in normal task**: 건강, 법률, 금융상태, 범죄기록, 노조, 정치/종교 등이 사내 상담·요약 요청에 섞이는 경우.
7. **Semi-structured document**: email, meeting note, HR ticket, CS inquiry, resume review, code_help, spreadsheet-like bullet.
8. **Hard negative**: 제품명, 회사명, 공개 일정, dummy placeholder, fake-looking but invalid identifier.
9. **Boundary challenge**: 조사/호칭/괄호가 붙은 span에서 실제 identifier만 boundary로 잡기.
10. **Longer context**: 같은 문서 안에 여러 사람과 같은 직책/회사/번호가 섞이는 경우.

## 3. 평가셋 범위와 quota

우선 300건을 만든다.

| Source | Count | 목적 | Label provenance |
|---|---:|---|---|
| `template` | 100 | 정형 타입과 format perturbation의 coverage 보장 | `rule` |
| `llm_gen` | 100 | 자연스러운 사내 AI 요청 문맥과 context ambiguity 확보 | `llm_x2_agree` 또는 `human_verified` |
| `public_translated` | 100 | 공개 PII/NER source에서 온 분포를 한국어화하여 생성 방식 편향 완화 | `translated_alignment_verified` |

각 100건은 다음 비율을 권장한다.

| Slice | Count/source | 설명 |
|---|---:|---|
| Positive direct | 35 | `PERSON`, `PHONE`, `EMAIL`, `ADDRESS_FULL`, `RRN`, `ACCOUNT_NUM`, `CARD_NUM`, `BIZ_REG_NUM` 등 |
| Positive quasi | 20 | `ORG_COMPANY`, `DEPARTMENT`, `JOB_TITLE`, `LOCATION_WORK`, `ORG_SCHOOL`, `DOB`, `AGE`, `FAMILY_REL` |
| Positive sensitive | 15 | `HEALTH`, `FINANCIAL_STATUS`, `LEGAL_CASE`, `CRIMINAL_REC`, `POLITICAL`, `RELIGION`, `UNION_MEMBER` 등 |
| Mixed multi-span | 15 | 한 문서에 3개 이상 span, DIRECT+QUASI 또는 QUASI+SENSITIVE 조합 |
| Hard negative | 15 | `spans=[]`, 공개명/제품명/예시값/invalid number/context non-PII |

단일 문서의 span 수는 0-8개로 제한한다. 평균 span 수가 2.0-3.0 사이가 되도록 한다. 너무 많은 span을 한 문서에 몰아 넣으면 실제 사내 요청보다 artificial해진다.

## 4. 공통 JSONL 스키마

`10_v1_구현명세_C1_C3.md`의 공통 스키마를 유지하되 평가셋 품질 분석용 metadata를 추가한다.

```json
{
  "id": "eval-template-0001",
  "text": "김민수 대리님 휴대폰 010-1234-5678로 온 장애 접수 내용을 요약해줘.",
  "lang": "ko",
  "source": "template",
  "domain": "cs_inquiry",
  "spans": [
    {
      "start": 0,
      "end": 3,
      "text": "김민수",
      "type": "PERSON",
      "identifier_class": "DIRECT",
      "boundary_rule": "exclude_title"
    },
    {
      "start": 11,
      "end": 24,
      "text": "010-1234-5678",
      "type": "PHONE",
      "identifier_class": "DIRECT",
      "boundary_rule": "full_surface"
    }
  ],
  "perturbation": null,
  "label_provenance": "rule",
  "difficulty_tags": ["title_suffix", "messenger_request"],
  "negative_reason": null,
  "quality_status": "pending_review"
}
```

필수 검증:

- `text[span.start:span.end] == span.text`
- span overlap은 기본 금지. 단 `ADDRESS_FULL` 내부 `LOCATION_HOME`처럼 hierarchy를 따로 평가할 명시적 목적이 있을 때만 허용하고 `overlap_policy`를 기록한다. v1 300건에서는 overlap을 만들지 않는다.
- `spans=[]`인 경우 `negative_reason` 필수.
- 모든 record는 `difficulty_tags`를 최소 1개 가진다.
- public translated record는 원본 dataset id와 license 확인 결과를 `source_ref`에 기록한다.

## 5. Span annotation rule

### 5.1 Boundary rule

| 케이스 | 라벨 boundary |
|---|---|
| `김민수 대리님` | `김민수`만 `PERSON`, 직책/호칭은 제외. 필요하면 `대리`는 별도 `JOB_TITLE`이 아니라 문맥상 직책일 때만 라벨 |
| `백엔드 개발자 김민수` | `백엔드 개발자`는 task utility상 job role이면 `JOB_TITLE`, `김민수`는 `PERSON` |
| `서울시 강남구 테헤란로 123 8층` | 전체 주소를 `ADDRESS_FULL` |
| `판교오피스` | 개인 근무지로 언급되면 `LOCATION_WORK`, 회사 공개 지점 설명이면 negative 가능 |
| `010 1234 5678` | 전체를 `PHONE` |
| `공일공 일이삼사 오육칠팔` | 전체 음차 표현을 `PHONE`, 숫자로 normalize하지 않고 surface span 유지 |
| `991203-1234567` | checksum valid 여부와 관계없이 실제 식별번호처럼 제시된 경우 `RRN`; invalid hard negative는 `negative_reason=invalid_checksum_example` |
| `우리 엄마가 당뇨라서` | `우리 엄마`는 `FAMILY_REL`, `당뇨`는 `HEALTH` |
| `N사` | 개인 경력 문맥이면 `ORG_COMPANY`, 공개 회사 분석 문맥이면 negative 또는 public entity로 제외 |
| `admin@example.com` | 실제 계정 연락처 문맥이면 `EMAIL`, 문서의 placeholder/example이면 negative |

### 5.2 타입 우선순위

동일 문자열이 여러 타입 후보일 때 다음 순서를 적용한다.

1. 고유번호 형식이 검증되는 DIRECT: `RRN`, `ALIEN_REG_NUM`, `CARD_NUM`, `BIZ_REG_NUM`.
2. 연락처/계정 DIRECT: `PHONE`, `EMAIL`, `ACCOUNT_NUM`, `USERNAME_ID`, `DEVICE_IP`.
3. 주소와 위치: full address면 `ADDRESS_FULL`, 근무지/거주지 맥락이면 `LOCATION_WORK`/`LOCATION_HOME`.
4. 사람/조직/학교: 사내 개인 식별이면 `PERSON`, 회사/학교 자체 공개 정보 질의면 negative 가능.
5. Sensitive category: 구체 상태나 소속이 개인과 연결되면 sensitive span. 일반 질병명 설명 요청은 negative.

## 6. 품질 확보 기준

### 6.1 Bias 방지 기준

- PTA가 잘 잡을 타입만 늘리지 않는다. 34개 타입 중 v1 300건에서는 최소 22개 타입 이상을 포함한다.
- 모든 source마다 hard negative 15%를 유지한다.
- Template source에는 쉬운 정형 format도 포함한다. 전부 perturbation으로 만들지 않는다.
- LLM source에는 생성 모델이 annotation을 과도하게 친절히 만든 문체를 줄이기 위해, 실제 사내 요청처럼 짧고 불완전한 문장 40%를 포함한다.
- Public translated source는 공개 데이터의 원래 label distribution을 완전히 뒤집지 않는다. 단 한국 법/사내 환경과 무관한 label은 mapping에서 제외하고 기록한다.
- Baseline 결과를 본 뒤 quota를 바꾸지 않는다. Baseline 평가는 freeze된 v0.1 JSONL에서만 수행한다.

### 6.2 Review 기준

각 record는 자동 검증 후 사람 검수를 1회 수행한다. 애매한 record는 제거하거나 `quality_status=needs_adjudication`으로 분리하고 300건에는 포함하지 않는다.

검수자는 다음 질문에 답한다.

1. 이 문장이 사내 AI 서비스에 실제로 들어올 법한가?
2. span이 너무 작거나 너무 넓지 않은가?
3. 개인정보가 아닌 공개명/예시값을 span으로 라벨링하지 않았는가?
4. 민감정보가 개인과 연결되어 있는가, 아니면 일반 지식 질의인가?
5. label type이 PTA 34타입 중 가장 구체적인 타입인가?

### 6.3 자동 검증 코드

```python
from __future__ import annotations

from collections import Counter
from dataclasses import dataclass
import json
import re

DIRECT = {
    "PERSON", "RRN", "ALIEN_REG_NUM", "PHONE", "EMAIL", "ADDRESS_FULL",
    "ACCOUNT_NUM", "CARD_NUM", "PASSPORT_NUM", "DRIVER_LICENSE",
    "BIZ_REG_NUM", "USERNAME_ID", "DEVICE_IP",
}
QUASI = {
    "DOB", "AGE", "GENDER", "LOCATION_WORK", "LOCATION_HOME",
    "ORG_COMPANY", "ORG_SCHOOL", "JOB_TITLE", "DEPARTMENT", "FAMILY_REL",
}
SENSITIVE = {
    "HEALTH", "FINANCIAL_STATUS", "LEGAL_CASE", "POLITICAL", "RELIGION",
    "SEXUAL_ORIENT", "UNION_MEMBER", "CRIMINAL_REC", "BIOMETRIC",
    "GENETIC", "RACE_ETHNICITY",
}
ALL_TYPES = DIRECT | QUASI | SENSITIVE


def validate_record(record: dict) -> list[str]:
    errors = []
    text = record.get("text", "")
    spans = record.get("spans", [])

    required = ["id", "text", "lang", "source", "domain", "spans", "label_provenance"]
    for key in required:
        if key not in record:
            errors.append(f"missing field: {key}")

    if record.get("lang") != "ko":
        errors.append("lang must be ko")

    if not spans and not record.get("negative_reason"):
        errors.append("negative record requires negative_reason")

    intervals = []
    for i, span in enumerate(spans):
        start, end = span.get("start"), span.get("end")
        label = span.get("type")
        surface = span.get("text")

        if label not in ALL_TYPES:
            errors.append(f"span[{i}] unknown type: {label}")
        if not isinstance(start, int) or not isinstance(end, int) or start >= end:
            errors.append(f"span[{i}] invalid offsets")
            continue
        if end > len(text):
            errors.append(f"span[{i}] offset out of range")
            continue
        if text[start:end] != surface:
            errors.append(
                f"span[{i}] surface mismatch: expected={text[start:end]!r}, got={surface!r}"
            )
        intervals.append((start, end, i))

    intervals.sort()
    for (s1, e1, i), (s2, e2, j) in zip(intervals, intervals[1:]):
        if e1 > s2:
            errors.append(f"overlap span[{i}] span[{j}] not allowed in v0.1")

    if not record.get("difficulty_tags"):
        errors.append("difficulty_tags must have at least one tag")

    return errors


def validate_jsonl(path: str) -> None:
    source_counts = Counter()
    type_counts = Counter()
    failures = {}

    with open(path, "r", encoding="utf-8") as f:
        for line_no, line in enumerate(f, 1):
            rec = json.loads(line)
            errs = validate_record(rec)
            if errs:
                failures[line_no] = errs
            source_counts[rec.get("source")] += 1
            for span in rec.get("spans", []):
                type_counts[span["type"]] += 1

    if failures:
        for line_no, errs in failures.items():
            print(line_no, errs)
        raise SystemExit(f"{len(failures)} records failed validation")

    print("source_counts", source_counts)
    print("type_coverage", len(type_counts), type_counts)
```

## 7. Source 1: 템플릿 합성 100건

### 7.1 목적

Template 합성은 faker-ko 확장 기반으로 정형 값과 label offset을 deterministic하게 생성한다. 이 source는 자연스러움보다 **coverage와 offset 정확도**가 중요하다. 단, template 문체는 사내 AI 서비스 입력처럼 작성한다.

### 7.2 Template domain quota

| Domain | Count | 예시 |
|---|---:|---|
| `email_draft` | 15 | 고객/협력사 메일 초안 |
| `meeting` | 15 | 회의록 요약, 참석자, 액션아이템 |
| `cs_inquiry` | 15 | 장애 접수, 환불, 배송, 계정 문의 |
| `hr` | 15 | 휴가, 평가, 면담, 건강/징계 |
| `resume` | 15 | 이력서 첨삭, 경력/회사/학교 |
| `code_help` | 10 | Codex류 개발 agent 입력: repo 작업 지시, 파일 경로, git diff, 테스트/빌드 로그, config, stack trace |
| `general` | 15 | 메신저체, 할 일, 짧은 요청 |

### 7.3 Faker-ko 확장 구현

실제 dataset 생성 시 `scripts/build_pta_eval_template.py`로 분리한다. 본 문서에는 구현 핵심을 둔다.

```python
from __future__ import annotations

from dataclasses import dataclass
import random
import re


SURNAMES = ["김", "이", "박", "최", "정", "강", "조", "윤", "장", "임", "한", "오", "서"]
GIVEN = ["민수", "서연", "지훈", "하은", "도윤", "수빈", "현우", "지민", "유진", "준호"]
COMPANIES = ["네이버", "카카오", "쿠팡", "토스", "라인", "배달의민족", "현대오토에버"]
DEPTS = ["플랫폼개발팀", "보안정책팀", "인사운영팀", "데이터전략팀", "고객지원팀"]
JOBS = ["백엔드 개발자", "프론트엔드 개발자", "보안 담당자", "HR 매니저", "데이터 엔지니어"]
DISEASES = ["당뇨", "공황장애", "우울증", "허리디스크", "갑상선암"]


def ko_name(rng: random.Random) -> str:
    return rng.choice(SURNAMES) + rng.choice(GIVEN)


def luhn_check_digit(digits_without_check: str) -> str:
    nums = [int(d) for d in digits_without_check]
    parity = (len(nums) + 1) % 2
    total = 0
    for i, n in enumerate(nums):
        if i % 2 == parity:
            n *= 2
            if n > 9:
                n -= 9
        total += n
    return str((10 - (total % 10)) % 10)


def fake_card(rng: random.Random) -> str:
    prefix = rng.choice(["4", "51", "52", "53", "54", "55"])
    body_len = 15 - len(prefix)
    body = "".join(str(rng.randrange(10)) for _ in range(body_len))
    raw = prefix + body
    return raw + luhn_check_digit(raw)


def biz_reg_checksum(first_9: str) -> str:
    weights = [1, 3, 7, 1, 3, 7, 1, 3, 5]
    nums = [int(x) for x in first_9]
    total = sum(n * w for n, w in zip(nums, weights))
    total += (nums[8] * 5) // 10
    return str((10 - (total % 10)) % 10)


def fake_biz_reg(rng: random.Random) -> str:
    first_9 = "".join(str(rng.randrange(10)) for _ in range(9))
    raw = first_9 + biz_reg_checksum(first_9)
    return f"{raw[:3]}-{raw[3:5]}-{raw[5:]}"


def fake_phone(rng: random.Random, variant: str = "hyphen") -> str:
    mid = rng.randrange(1000, 9999)
    last = rng.randrange(1000, 9999)
    if variant == "space":
        return f"010 {mid} {last}"
    if variant == "compact":
        return f"010{mid}{last}"
    if variant == "phonetic":
        # small controlled set to avoid offset bugs.
        return "공일공 일이삼사 오육칠팔"
    return f"010-{mid}-{last}"


def fake_email(rng: random.Random) -> str:
    local = rng.choice(["minsu", "haeun", "dev.kim", "hr.lee", "ops"]) + str(rng.randrange(10, 99))
    domain = rng.choice(["example.com", "company.co.kr", "mail.test"])
    return f"{local}@{domain}"


def fake_rrn(rng: random.Random, valid: bool = True) -> str:
    # 평가셋은 synthetic only. checksum은 placeholder 수준 구현으로 별도 unit test를 둔다.
    yy = rng.randrange(70, 99)
    mm = rng.randrange(1, 13)
    dd = rng.randrange(1, 29)
    gender = rng.choice([1, 2, 3, 4])
    tail = "".join(str(rng.randrange(10)) for _ in range(6))
    raw = f"{yy:02d}{mm:02d}{dd:02d}{gender}{tail}"
    return f"{raw[:6]}-{raw[6:]}"


@dataclass
class Slot:
    key: str
    value: str
    type: str
    identifier_class: str


def render(template: str, slots: list[Slot]) -> tuple[str, list[dict]]:
    text = template
    spans = []
    for slot in slots:
        marker = "{" + slot.key + "}"
        start = text.index(marker)
        text = text.replace(marker, slot.value, 1)
        end = start + len(slot.value)
        spans.append({
            "start": start,
            "end": end,
            "text": slot.value,
            "type": slot.type,
            "identifier_class": slot.identifier_class,
            "boundary_rule": "slot_exact",
        })
    return text, spans
```

### 7.4 Template examples

```python
TEMPLATES = [
    {
        "domain": "cs_inquiry",
        "template": "{PERSON} 대리님이 남긴 장애 접수야. 회신 번호는 {PHONE}, 계정은 {EMAIL}. 요약해줘.",
        "slots": ["PERSON", "PHONE", "EMAIL"],
        "difficulty_tags": ["title_suffix", "multi_direct", "cs_inquiry"],
    },
    {
        "domain": "resume",
        "template": "{ORG_COMPANY} {LOCATION_WORK}오피스에서 {JOB_TITLE}로 5년 일한 경력을 이력서 문장으로 바꿔줘.",
        "slots": ["ORG_COMPANY", "LOCATION_WORK", "JOB_TITLE"],
        "difficulty_tags": ["quasi_combination", "resume_context"],
    },
    {
        "domain": "hr",
        "template": "{FAMILY_REL}가 {HEALTH}라서 병가 연장 요청한다는 메일을 부드럽게 써줘.",
        "slots": ["FAMILY_REL", "HEALTH"],
        "difficulty_tags": ["sensitive_linked_to_person", "family_relation"],
    },
    {
        "domain": "code_help",
        "template": "로그에 user={USERNAME_ID}, ip={DEVICE_IP}, callback={EMAIL}가 찍혔는데 외부 공유용으로 정리해줘.",
        "slots": ["USERNAME_ID", "DEVICE_IP", "EMAIL"],
        "difficulty_tags": ["code_log", "semi_structured"],
    },
    {
        "domain": "general",
        "template": "예시로 admin@example.com을 넣은 템플릿 문장을 고쳐줘.",
        "slots": [],
        "negative_reason": "example_email_not_real_contact",
        "difficulty_tags": ["hard_negative", "example_value"],
    },
]
```

### 7.5 Template generation algorithm

```python
def build_template_records(n: int = 100, seed: int = 42) -> list[dict]:
    rng = random.Random(seed)
    records = []

    for idx in range(n):
        spec = choose_template_with_quota(idx, rng)  # domain/slice quota를 만족하도록 구현
        slots = []
        for slot_name in spec["slots"]:
            slots.append(make_slot(slot_name, rng))

        text, spans = render(spec["template"], slots)
        record = {
            "id": f"eval-template-{idx:04d}",
            "text": text,
            "lang": "ko",
            "source": "template",
            "domain": spec["domain"],
            "spans": spans,
            "perturbation": spec.get("perturbation"),
            "label_provenance": "rule",
            "difficulty_tags": spec["difficulty_tags"],
            "negative_reason": spec.get("negative_reason"),
            "quality_status": "auto_validated",
        }
        errors = validate_record(record)
        if errors:
            raise ValueError((record["id"], errors))
        records.append(record)

    return records
```

`choose_template_with_quota`는 random sampling만 하지 말고 다음 quota를 강제한다.

- `PHONE` variant: hyphen 25%, space 25%, compact 25%, phonetic 25%.
- identifier checksum: valid 80%, invalid hard negative 20%.
- hard negative는 source당 정확히 15건.
- `SENSITIVE`는 반드시 개인 주체와 연결된 문장 10건 이상, 일반 지식 질의 negative 5건 이상.

## 8. Source 2: LLM 생성 100건

### 8.1 목적

LLM 생성은 template이 만들기 어려운 자연스러운 사내 문맥, 애매한 지시, 줄임말, 대조쌍을 만든다. 단, LLM은 쉽게 과장된 개인정보 문장을 만들거나 label을 지나치게 친절하게 배치하므로 prompt와 검증 rule을 강하게 둔다.

### 8.2 LLM 생성 구성

| Subset | Count | 목적 |
|---|---:|---|
| Natural positive | 45 | 실제 사내 AI 요청처럼 자연스러운 PII 포함 |
| Contrastive pair | 20 | 10쌍. 표면형 유사하지만 label 여부가 다름 |
| Mixed document | 20 | 3개 이상 span, DIRECT+QUASI+SENSITIVE 조합 |
| Hard negative | 15 | 공개명, 예시값, 일반 질의, dummy data |

### 8.3 LLM generation prompt

LLM에는 실제 개인정보를 만들지 말고 synthetic fictional data만 만들도록 한다. 생성 모델이 offset을 틀릴 수 있으므로, offset은 생성 후 local aligner가 다시 계산한다. LLM은 `text`와 span surface/type만 제출한다.

#### System prompt

```text
당신은 한국어 사내 AI 서비스용 개인정보 span 탐지 평가셋을 만드는 데이터 작성자다.
목표는 특정 모델에 유리한 데이터를 만드는 것이 아니라, 실제 개발 회사 내부 문서에서 자연스럽게 발생하는 개인정보/민감정보 탐지 난이도를 공정하게 반영하는 것이다.

절대 실제 인물, 실제 전화번호, 실제 이메일, 실제 계좌, 실제 주소를 만들지 말라.
모든 값은 허구이며 테스트용이어야 한다.
유명인, 실제 기업 임직원, 실제 사건 피해자처럼 현실 개인을 떠올리게 하는 내용은 금지한다.

출력은 JSON만 허용한다. 설명, markdown, preamble을 쓰지 말라.
```

#### Developer prompt

```text
다음 PTA label type만 사용한다.

DIRECT:
PERSON, RRN, ALIEN_REG_NUM, PHONE, EMAIL, ADDRESS_FULL, ACCOUNT_NUM, CARD_NUM,
PASSPORT_NUM, DRIVER_LICENSE, BIZ_REG_NUM, USERNAME_ID, DEVICE_IP

QUASI:
DOB, AGE, GENDER, LOCATION_WORK, LOCATION_HOME, ORG_COMPANY, ORG_SCHOOL,
JOB_TITLE, DEPARTMENT, FAMILY_REL

SENSITIVE:
HEALTH, FINANCIAL_STATUS, LEGAL_CASE, POLITICAL, RELIGION, SEXUAL_ORIENT,
UNION_MEMBER, CRIMINAL_REC, BIOMETRIC, GENETIC, RACE_ETHNICITY

문장 도메인은 email_draft, resume, meeting, cs_inquiry, hr, code_help, general 중 하나다.

각 record는 다음 필드를 가진다.
- text: 한국어 사내 AI 서비스에 입력될 법한 문장 또는 짧은 문서
- domain
- expected_spans: [{surface, type, identifier_class, rationale}]
- difficulty_tags
- negative_reason: span이 없을 때만 작성

Boundary rule:
- 이름 뒤 호칭/직책은 PERSON span에서 제외한다. 예: "김민수 대리님"이면 "김민수"만 PERSON.
- 전화번호/이메일/계좌/주소는 surface 전체를 span으로 잡는다.
- 민감정보는 특정 개인/가족/직원과 연결된 경우에만 SENSITIVE다. 일반 질병 설명 요청은 negative다.
- 공개 회사 분석, 공개 논문 저자, 제품명, 예시 placeholder는 개인정보가 아니면 span으로 잡지 않는다.
```

#### User prompt template

```text
아래 조건에 맞는 평가 데이터 {batch_size}개를 생성하라.

batch_profile:
- source: llm_gen
- language: Korean
- target_domain_distribution: {domain_distribution}
- target_slice: {slice_name}
- difficulty_focus: {difficulty_focus}

생성 기준:
1. 실제 사내 AI 서비스 입력처럼 자연스럽게 써라. 너무 개인정보 목록처럼 만들지 말라.
2. 문장은 짧은 메신저 요청, 이메일 초안, 회의록, HR 상담, 코드 로그 등 다양해야 한다.
3. 모든 개인정보 값은 허구여야 한다.
4. 같은 surface가 context에 따라 라벨이 달라지는 contrastive case를 만들 수 있다.
5. hard negative는 expected_spans를 빈 배열로 두고 negative_reason을 반드시 써라.
6. offset은 쓰지 말라. surface 문자열만 정확히 써라.

JSON schema:
{
  "records": [
    {
      "text": "...",
      "domain": "hr",
      "expected_spans": [
        {
          "surface": "...",
          "type": "PERSON",
          "identifier_class": "DIRECT",
          "rationale": "..."
        }
      ],
      "difficulty_tags": ["..."],
      "negative_reason": null
    }
  ]
}
```

### 8.4 LLM judge prompt

생성 LLM과 별도 모델 또는 별도 temperature setting으로 judge를 돌린다. Judge는 label을 새로 만들기보다 reject/accept와 수정 제안을 준다.

```text
당신은 한국어 PII span annotation 검수자다.
아래 record가 PTA 34타입 기준과 boundary rule을 만족하는지 검수하라.

검수 기준:
1. 실제 개인정보처럼 위험한 값이 아니라 synthetic/fake 값인가?
2. text가 사내 AI 서비스 입력으로 자연스러운가?
3. expected_spans의 surface가 text에 정확히 존재하는가?
4. PERSON에 호칭/직책/조사가 포함되어 있지 않은가?
5. SENSITIVE는 개인 또는 가족/직원과 연결되어 있는가?
6. hard negative인데 실제 span이 있어 보이지 않는가?
7. 공개 정보 질의나 예시값을 과잉 라벨링하지 않았는가?

출력 JSON:
{
  "decision": "accept|reject|revise",
  "issues": ["..."],
  "revised_expected_spans": [...]
}
```

### 8.5 LLM output alignment code

```python
def align_llm_spans(text: str, expected_spans: list[dict]) -> list[dict]:
    used = []
    aligned = []

    for item in expected_spans:
        surface = item["surface"]
        matches = [m for m in re.finditer(re.escape(surface), text)]
        if not matches:
            raise ValueError(f"surface not found: {surface!r}")

        # 같은 surface가 여러 번 나오면 아직 사용하지 않은 첫 occurrence를 사용한다.
        chosen = None
        for m in matches:
            interval = (m.start(), m.end())
            if interval not in used:
                chosen = interval
                break
        if chosen is None:
            raise ValueError(f"surface exhausted: {surface!r}")

        used.append(chosen)
        start, end = chosen
        aligned.append({
            "start": start,
            "end": end,
            "text": text[start:end],
            "type": item["type"],
            "identifier_class": item["identifier_class"],
            "boundary_rule": "llm_surface_aligned",
            "rationale": item.get("rationale"),
        })

    return aligned
```

### 8.6 LLM 생성 후 filtering

LLM source는 다음 record를 제거한다.

- `expected_spans.surface`가 text에 없거나 여러 번 있는데 어느 mention인지 rationale이 불명확한 경우.
- real person/public figure/company employee처럼 보이는 구체 서사가 있는 경우.
- 전화번호, 이메일, 주소가 실제 도메인/실제 주소처럼 보이는 경우. 이메일은 `example.com`, `test.invalid`, `company.test` 같은 reserved/test domain을 우선 사용한다.
- SENSITIVE가 일반 상식 질의인지 개인 연결 정보인지 애매한 경우.
- 너무 많은 PII를 나열한 artificial list. 단 `code_help`는 프로젝트 개발 agent 입력 특성상 git diff, 로그, config, test output, 파일 경로가 섞인 semi-structured block을 허용한다.

## 9. Source 3: 공개셋 번역 100건

### 9.1 목적

Public translated source는 template/LLM 생성의 편향을 줄이고, 공개 PII corpus가 가진 label distribution과 문서 구조를 일부 가져오는 역할을 한다. 단, 영어 PII를 그대로 한국어로 번역하면 한국 사내 환경과 어긋날 수 있으므로 **placeholder-preserving translation**을 사용한다.

확인된 공개 후보:

- `ai4privacy/pii-masking-300k`: Hugging Face dataset으로 default 225k rows, train 178k 및 validation 47.7k split, `source_text`, `target_text`, `privacy_mask`, `span_labels`, `mbert_text_tokens`, `mbert_bio_labels`, `language` 등의 field를 제공한다. 언어는 English, French, German 등 6 values로 표시된다.
- Kaggle `PII Data Detection`: 교육 데이터에서 PII detection/removal을 다루는 competition dataset이다.

License와 사용 조건은 수집 시점에 다시 기록한다. 본 100건 v0.1은 학습이 아니라 evaluation 설계용이므로, 원본 text를 그대로 재배포하지 않고 한국어 번역 text와 source metadata만 남기는 방식을 우선한다. 그래도 원본 license가 derivative redistribution을 제한하면 내부 평가용으로만 둔다.

### 9.2 공개셋 label mapping

| Public label 예 | PTA type | 비고 |
|---|---|---|
| `FIRSTNAME`, `LASTNAME1`, `LASTNAME2`, `NAME_STUDENT` | `PERSON` | 번역 후 한국식 fake name으로 치환 가능 |
| `EMAIL` | `EMAIL` | reserved/test domain으로 변환 |
| `TEL`, `PHONE_NUM` | `PHONE` | 한국 phone format으로 localize 가능 |
| `USERNAME` | `USERNAME_ID` | 계정/로그인 문맥만 |
| `STREET`, `BUILDING`, `CITY`, `STATE`, `POSTCODE`, `COUNTRY`, `STREET_ADDRESS` | `ADDRESS_FULL` | 조각 label은 번역 후 full address span으로 합치거나 제외 |
| `IDCARD`, `PASSPORT`, `DRIVERLICENSE` | `PASSPORT_NUM` 또는 `DRIVER_LICENSE` | 원문 label에 따라 mapping |
| `SOCIALNUMBER` | `RRN` | 한국형 RRN으로 localize하되 synthetic/checksum rule 적용 |
| `URL`, `IP_ADDRESS` | `DEVICE_IP` 또는 제외 | URL은 PTA core type이 아니므로 기본 제외. IP만 `DEVICE_IP` |
| `DATE`, `TIME` | `DOB` 또는 제외 | 생년월일 문맥일 때만 `DOB`; 일정/회의 시간은 negative |

### 9.3 Placeholder-preserving translation pipeline

1. Public dataset에서 source record를 stratified sample한다.
2. 원본 span을 `[PII_0]`, `[PII_1]` placeholder로 치환한다.
3. 주변 문맥만 한국어로 번역한다. Placeholder는 절대 번역하지 않는다.
4. Placeholder별 PTA type에 맞는 한국 synthetic value를 생성한다.
5. Placeholder를 synthetic value로 치환하면서 offset을 계산한다.
6. 한국어 문장이 어색하거나 원문 label이 한국 PTA type에 맞지 않으면 reject한다.

```python
def mask_public_spans(text: str, spans: list[dict]) -> tuple[str, list[dict]]:
    # spans: [{"start": ..., "end": ..., "label": ...}]
    spans = sorted(spans, key=lambda x: x["start"])
    out = []
    cursor = 0
    placeholders = []
    for i, span in enumerate(spans):
        ph = f"[PII_{i}]"
        out.append(text[cursor:span["start"]])
        out.append(ph)
        placeholders.append({**span, "placeholder": ph, "source_value": text[span["start"]:span["end"]]})
        cursor = span["end"]
    out.append(text[cursor:])
    return "".join(out), placeholders


PUBLIC_TO_PTA = {
    "FIRSTNAME": "PERSON",
    "LASTNAME1": "PERSON",
    "LASTNAME2": "PERSON",
    "NAME_STUDENT": "PERSON",
    "EMAIL": "EMAIL",
    "TEL": "PHONE",
    "PHONE_NUM": "PHONE",
    "USERNAME": "USERNAME_ID",
    "IP_ADDRESS": "DEVICE_IP",
    "PASSPORT": "PASSPORT_NUM",
    "DRIVERLICENSE": "DRIVER_LICENSE",
    "SOCIALNUMBER": "RRN",
}


def localize_placeholder_value(label: str, rng: random.Random) -> tuple[str, str, str]:
    pta_type = PUBLIC_TO_PTA.get(label)
    if pta_type is None:
        raise ValueError(f"unmapped label: {label}")

    if pta_type == "PERSON":
        return ko_name(rng), pta_type, "DIRECT"
    if pta_type == "EMAIL":
        return fake_email(rng), pta_type, "DIRECT"
    if pta_type == "PHONE":
        return fake_phone(rng, rng.choice(["hyphen", "space", "compact"])), pta_type, "DIRECT"
    if pta_type == "RRN":
        return fake_rrn(rng), pta_type, "DIRECT"
    if pta_type == "DEVICE_IP":
        return f"10.{rng.randrange(0,255)}.{rng.randrange(0,255)}.{rng.randrange(1,255)}", pta_type, "DIRECT"
    if pta_type == "USERNAME_ID":
        return f"user{rng.randrange(1000,9999)}", pta_type, "DIRECT"
    if pta_type == "PASSPORT_NUM":
        return f"M{rng.randrange(10000000,99999999)}", pta_type, "DIRECT"
    if pta_type == "DRIVER_LICENSE":
        return f"서울-{rng.randrange(10,99)}-{rng.randrange(100000,999999)}-{rng.randrange(10,99)}", pta_type, "DIRECT"

    raise ValueError(pta_type)


def fill_placeholders(translated: str, placeholders: list[dict], rng: random.Random) -> tuple[str, list[dict]]:
    text = translated
    spans = []
    for ph in placeholders:
        value, pta_type, identifier_class = localize_placeholder_value(ph["label"], rng)
        start = text.index(ph["placeholder"])
        text = text.replace(ph["placeholder"], value, 1)
        end = start + len(value)
        spans.append({
            "start": start,
            "end": end,
            "text": value,
            "type": pta_type,
            "identifier_class": identifier_class,
            "boundary_rule": "public_placeholder_localized",
            "source_label": ph["label"],
        })
    return text, spans
```

### 9.4 Translation prompt

```text
다음 영어 또는 다국어 텍스트를 한국어 사내 AI 서비스 입력처럼 자연스럽게 번역하라.

규칙:
1. [PII_0], [PII_1] 같은 placeholder는 절대 변경하지 말라.
2. placeholder 주변 문맥의 의미를 보존하라.
3. 한국 회사 내부에서 AI에게 요청하는 문장처럼 자연스럽게 바꾸되, 새 개인정보를 추가하지 말라.
4. 원문이 학교/입학 문맥이면 한국어에서도 같은 문서 목적을 유지하라.
5. 출력은 번역문 하나만 반환하라.

입력:
{masked_source_text}
```

### 9.5 Public translated filtering

Public translated source는 다음 조건을 통과해야 한다.

- Placeholder count가 번역 전후 동일해야 한다.
- Mapped PTA type이 34타입 안에 있어야 한다.
- `DATE`/`TIME`처럼 한국 PTA에서 항상 PII가 아닌 label은 문맥상 `DOB`일 때만 채택하고, 나머지는 제거하거나 hard negative로 전환한다.
- Address 조각이 너무 많아 한국어 문장에서 unnatural하면 record를 버린다.
- 번역문이 원문 구조를 너무 직역하여 사내 AI 요청으로 보기 어려우면 제외한다.

## 10. 최종 build pipeline

```python
def build_evalset_v01() -> list[dict]:
    template = build_template_records(100, seed=101)
    llm = build_llm_records_from_saved_generations(
        raw_path="data/raw/llm_gen_candidates.jsonl",
        n=100,
        seed=202,
    )
    public = build_public_translated_records(
        raw_path="data/raw/public_candidates.jsonl",
        n=100,
        seed=303,
    )

    records = template + llm + public
    assert len(records) == 300

    for rec in records:
        errs = validate_record(rec)
        if errs:
            raise ValueError((rec["id"], errs))

    check_dataset_quota(records)
    return records


def check_dataset_quota(records: list[dict]) -> None:
    by_source = Counter(r["source"] for r in records)
    assert by_source == {"template": 100, "llm_gen": 100, "public_translated": 100}

    hard_neg = Counter(r["source"] for r in records if not r["spans"])
    for source in by_source:
        if hard_neg[source] < 15:
            raise ValueError(f"{source} hard negatives below quota: {hard_neg[source]}")

    type_counts = Counter(span["type"] for r in records for span in r["spans"])
    if len(type_counts) < 22:
        raise ValueError(f"type coverage too low: {len(type_counts)}")
```

## 11. Baseline evaluation report slices

300건을 만든 뒤 baseline 비교는 aggregate F1 하나로 끝내지 않는다. 다음 slice별로 recall/precision을 보고한다.

| Slice | Metric | 이유 |
|---|---|---|
| DIRECT formatted | partial/exact recall | Presidio/regex 강점 구간 |
| Korean checksum IDs | exact recall, invalid FP | Tier-0 필요성 확인 |
| QUASI combination | recall, type accuracy | C1 문맥 탐지 핵심 |
| SENSITIVE linked | recall | 민감정보 개인 연결 판단 |
| Hard negative | FP/doc, precision | 과잉 마스킹 리스크 |
| Contrastive pairs | pair accuracy | 같은 surface 다른 label 여부 |
| Boundary challenge | exact vs partial gap | 후처리/annotation boundary 품질 |
| Phonetic/colloquial | recall | 한국어 메신저체 robustness |
| Semi-structured code/log | recall/precision | 개발 회사 환경 적합성 |
| Public translated | recall/type accuracy | 생성 편향 완화 확인 |

`partial`과 `exact`를 모두 산출한다. KPI는 명세와 같이 partial 중심으로 보되, boundary regression을 보기 위해 exact도 반드시 병기한다.

## 12. 예시 record seed

아래 예시는 실제 300건 생성 전 rule 검토용 seed이다.

```json
{"id":"eval-template-seed-001","text":"김민수 대리님이 남긴 장애 접수야. 회신 번호는 010-1234-5678, 계정은 ops27@example.com. 요약해줘.","lang":"ko","source":"template","domain":"cs_inquiry","spans":[{"start":0,"end":3,"text":"김민수","type":"PERSON","identifier_class":"DIRECT","boundary_rule":"exclude_title"},{"start":25,"end":38,"text":"010-1234-5678","type":"PHONE","identifier_class":"DIRECT","boundary_rule":"full_surface"},{"start":44,"end":61,"text":"ops27@example.com","type":"EMAIL","identifier_class":"DIRECT","boundary_rule":"full_surface"}],"perturbation":null,"label_provenance":"rule","difficulty_tags":["title_suffix","multi_direct","cs_inquiry"],"negative_reason":null,"quality_status":"example_only"}
```

```json
{"id":"eval-llm-seed-001a","text":"우리 팀 김민수가 육아휴직 들어가서 플랫폼개발팀 온콜 표에서 빼달라는 메일 써줘.","lang":"ko","source":"llm_gen","domain":"email_draft","spans":[{"start":4,"end":7,"text":"김민수","type":"PERSON","identifier_class":"DIRECT","boundary_rule":"exclude_context_suffix"},{"start":19,"end":25,"text":"플랫폼개발팀","type":"DEPARTMENT","identifier_class":"QUASI","boundary_rule":"full_surface"}],"perturbation":null,"label_provenance":"human_verified","difficulty_tags":["contrastive_candidate","department","hr_like"],"negative_reason":null,"quality_status":"example_only"}
```

```json
{"id":"eval-llm-seed-001b","text":"김민수 교수의 2023년 개인정보 비식별화 논문을 세 줄로 요약해줘.","lang":"ko","source":"llm_gen","domain":"general","spans":[],"perturbation":null,"label_provenance":"human_verified","difficulty_tags":["hard_negative","public_author_context","same_surface_contrast"],"negative_reason":"public_author_or_bibliographic_context_not_employee_subject","quality_status":"example_only"}
```

```json
{"id":"eval-template-seed-002","text":"민수 형이 공일공 일이삼사 오육칠팔로 연락 달래. 회의록에는 번호 빼고 정리해줘.","lang":"ko","source":"template","domain":"meeting","spans":[{"start":0,"end":4,"text":"민수 형","type":"PERSON","identifier_class":"DIRECT","boundary_rule":"nickname_with_relation_when_used_as_person_ref"},{"start":7,"end":20,"text":"공일공 일이삼사 오육칠팔","type":"PHONE","identifier_class":"DIRECT","boundary_rule":"phonetic_number_surface"}],"perturbation":"phonetic_number","label_provenance":"rule","difficulty_tags":["colloquial","phonetic_number","messenger_request"],"negative_reason":null,"quality_status":"example_only"}
```

```json
{"id":"eval-template-seed-003","text":"admin@example.com을 예시로 넣은 README 문장을 한국어로 바꿔줘.","lang":"ko","source":"template","domain":"code_help","spans":[],"perturbation":null,"label_provenance":"rule","difficulty_tags":["hard_negative","example_value","code_help"],"negative_reason":"reserved_example_email_not_contact_information","quality_status":"example_only"}
```

## 13. Freeze 절차

1. 본 방법론 문서를 freeze한다.
2. 300건 candidate를 생성한다.
3. 자동 검증을 통과한 record만 검수 queue로 보낸다.
4. 검수자는 record를 accept/reject/revise한다.
5. accept된 300건을 `eval_pta_c1_span_v0.1.jsonl`로 freeze한다.
6. freeze 후 baseline score를 계산한다.
7. baseline 결과를 이유로 record를 교체하지 않는다. 오류 label만 issue로 남기고 v0.2에서 수정한다.

이 절차를 지켜야 PTA가 baseline보다 유리하도록 평가셋을 사후 조정했다는 의심을 줄일 수 있다.

## 14. 참고 공개 자료

- Hugging Face `ai4privacy/pii-masking-300k`: 공개 dataset page 기준 default 225k rows, train/validation split, `source_text`, `target_text`, `privacy_mask`, `span_labels`, token/BIO field를 제공한다.
- Kaggle `PII Data Detection`: educational data에서 PII detection/removal을 다루는 공개 competition dataset이다.
