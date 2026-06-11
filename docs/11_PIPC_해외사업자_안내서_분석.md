# PIPC 「해외사업자의 개인정보 보호법 적용 안내서」(2024.4, 영문판) 분석

**분석 목적**: ① 해외 LLM 서비스로 나가는 텍스트에서 **마스킹돼야 할 요소의 판단 기준**으로 쓸 수 있는 안내서 내 모든 명시 정보 추출, ② PTA 설계 참고사항 정리.
**원문**: docs/(2024.4.)_해외사업자의_개인정보_보호법_적용_안내서_영문.pdf (국문 수정본 동일 폴더). 이하 인용은 영문판 기준.

---

# 1. 가장 중요한 발견 — "외부 LLM API 호출 = 국외이전"의 법적 성립

안내서의 국외이전 정의 (Cross-Border Transfer 절, p.38):

> *"Cross-border transfer of personal information means cross-border provision **(including inquiry)**, entrusted processing, or storage."* (PIPA 제28조의8 제1항: *"No cross-border provision (including inquiry), entrusted processing, or storage ... of personal information shall be allowed"*)

**함의**: 이전(transfer)에 **조회(inquiry)가 포함**된다. 즉 해외 LLM이 프롬프트 내 개인정보를 "조회"하는 것만으로 — 저장·학습 여부와 무관하게 — 국외이전이 성립하며, 원칙 금지 + 예외(동의 등 5가지) 구조의 규제를 받는다. **PTA가 외부 전송 전에 개인정보를 제거하면 국외이전 자체가 성립하지 않게 되므로, PTA는 "보안 강화 도구"가 아니라 5가지 적법 근거 확보 부담을 원천 제거하는 컴플라이언스 장치다.** 이것이 PTA의 1차 법적 존재 근거.

국외이전 허용 5경로 (제28조의8 제1항): ① 별도 동의 ② 법률·조약 특별규정 ③ 계약 이행에 필요한 처리위탁·보관(개인정보처리방침 공개 또는 통지 시) ④ PIPC 고시 인증 취득 ⑤ PIPC의 상호주의적 동등성 인정. — 사내 AI 서비스가 외부 LLM을 쓸 때 매 서비스가 이 근거를 갖추기는 현실적으로 어려움(특히 ①은 이전 항목·국가·수령자·목적·거부 방법을 사전 고지해야 함, 제2항).

---

# 2. 마스킹 대상 판단 기준 — 안내서에 명시된 모든 근거

## 2.1 개인정보의 법적 정의 (PIPA 제2조 제1호, 안내서 p.5 인용)

> *"(a) Information that identifies a particular individual by his or her **full name, resident registration number, pictures**, etc.;*
> *(b) Information which, even if it by itself does not uniquely identify an individual, **may be easily combined with other information to uniquely identify** an individual. In such cases, whether or not there is ease of combination shall be determined by reasonably considering the **time, cost, technology**, etc. used to identify the individual such as **likelihood that the other information can be procured**"*

PTA 매핑:
- **(a)호 = DIRECT 등급의 법적 근거** (성명·주민등록번호·영상 예시 명시)
- **(b)호 = QUASI 등급의 법적 근거** — "다른 정보와의 결합 용이성"이 기준이며, 시간·비용·기술·입수 가능성으로 합리적으로 판단하라는 것은 **C2의 익명 집합(anonymity set) 추정과 정확히 같은 판단 구조**. LLM 시대에 "기술"의 결합 능력이 급상승했다는 것이 Staab류 연구의 논지이므로, (b)호 해석상 QUASI 조합 위험은 갈수록 넓게 인정될 방향
- *"relating to a **living individual**"* — 생존 개인 한정. 사망자·법인·단체 정보는 법적 개인정보 아님 (단, 법인 임직원 개인은 해당). PTA hard negative 설계 기준으로 사용 가능
- 제2조 제3호 data subject 정의: *"an individual who is **identifiable through the information processed**"* — 식별가능성이 곧 보호 대상 판단 기준

## 2.2 고위험 범주 — 유출 보고 기준에서 도출 (제34조, 시행령 제40조, 안내서 p.20–23)

72시간 내 PIPC/KISA 의무 보고 3요건 (시행령 제40조 제1항, Appendix 1 보고서식에도 체크박스로 명시):

> *"1. Where divulgence, etc. of personal information of **at least 1,000 data subjects** occurs;*
> *2. Where divulgence, etc. of **sensitive information or personally identifiable information** occur;*
> *3. Where divulgence ... due to **illegal external access** to personal information processing systems"*

**함의**: 법이 명시적으로 **민감정보(sensitive information)와 고유식별정보(personally identifiable information)를 별도 고위험 범주로 격상** — 단 1건 유출도 보고 대상(1,000명 기준과 독립). PTA 타입 체계에서 이 두 범주는 최고 severity로 처리해야 하는 법적 근거.

※ 안내서 자체는 두 범주의 세부 항목을 열거하지 않음. PIPA 본법·시행령 보완 (구현 시 법제처 원문 재확인 권장):
- **고유식별정보** (시행령 제19조): 주민등록번호, 여권번호, 운전면허번호, **외국인등록번호**
- **민감정보** (제23조 + 시행령 제18조): 사상·신념, 노동조합·정당 가입/탈퇴, 정치적 견해, 건강, 성생활, **유전정보, 범죄경력, 생체인식정보(개인 식별 목적), 인종·민족 정보**

## 2.3 기타 명시 기준

| 안내서 근거 | 내용 | PTA 반영 |
|---|---|---|
| 직원 정보 경고 (p.39) | *"personal information of **employees in Korea branch** ... may be unexpectedly transferred outside Korea ... it is necessary to pay attention"* | 고객 PII만이 아니라 **임직원 PII**가 명시적 주의 대상 — 사내 직원이 동료 정보를 프롬프트에 넣는 시나리오(온보딩 메일 등)가 법적으로도 핵심 케이스 |
| 14세 미만 아동 (제22조의2, p.36) | 법정대리인 동의 필요, 아동 대상 서비스는 평가 가중 | 아동 관련 문맥(자녀 이름·생일·학교) 탐지 시 severity 상향 신호 |
| 재이전(re-transfer) (p.39) | *"When the recipient of the transfer tries to **re-transfer** personal information, the PIPA also applies to recipient of the re-transfer"* | 외부 LLM 사업자가 하위 프로세서로 재이전하는 것까지 책임 연쇄 — 마스킹으로 원천 차단하는 설계의 추가 근거 |
| 유출 인지 기준 (p.21) | *"The mere awareness that unauthorized third parties **could have gained access** ... is considered sufficient recognition"* + 국가별 시스템 미분리 시 한국인 포함으로 간주 | "실제 열람 증명 불요, 접근 가능성만으로 유출" — Vault 보관 데이터 자체가 유출 리스크라는 설계 원칙(RRN DELETE·세션 한정 TTL)의 근거 |

## 2.4 PTA v1 30타입 체계와의 갭 분석 (10번 문서 대조)

| 법적 범주 | v1 커버 | **갭 (추가 필요)** |
|---|---|---|
| 고유식별정보 4종 | RRN ✅ PASSPORT_NUM ✅ DRIVER_LICENSE ✅ | **ALIEN_REG_NUM (외국인등록번호)** — RRN과 동일 포맷 계열, Tier-0 regex로 처리 가능 |
| 민감정보 | HEALTH ✅ POLITICAL ✅ RELIGION ✅ SEXUAL_ORIENT ✅ UNION_MEMBER ✅ CRIMINAL_REC ✅ | **BIOMETRIC(생체인식), GENETIC(유전정보), RACE_ETHNICITY(인종·민족)** — 3타입 추가 → SENSITIVE 등급 8→11종 |
| 정의 (a)호 예시 | 성명 ✅ RRN ✅ | **영상/사진(pictures) 명시** — 텍스트 가드레일 범위 밖이나, 이미지 첨부 입력 확장 시(멀티모달) 로드맵 항목으로 기록 |
| 아동 | (타입 아닌 문맥 속성) | doc-level 플래그 `minor_related` 후보 — v2 검토 |

**권고: v1 타입 체계를 30 → 34타입으로 수정** (ALIEN_REG_NUM, BIOMETRIC, GENETIC, RACE_ETHNICITY 추가). 10번 문서 §2.1 개정 필요.

---

# 3. PTA 구성에 참고할 추가 정보

## 3.1 적용 대상 판단 — 우리 서비스가 쓰는 외부 LLM이 PIPA 적용 대상인지

안내서의 PIPA 역외적용 3기준: ① 한국 정보주체에 재화·서비스 제공 ② 처리가 한국 정보주체에 *"direct and substantial impact"* ③ 국내 사업장 존재. ①의 판단 요소 (p.11–14): *"the language, the currency"* 지원, *".kr domain or a separate domain for Korea (such as ko-kr)"*, 한국행 배송 등 종합 고려. → 주요 글로벌 LLM 사업자는 사실상 모두 해당. **단, PIPA 적용 여부와 무관하게 "이전하는 쪽"(우리 회사)이 제28조의8의 1차 의무자**라는 점이 핵심 — 외부 사업자의 컴플라이언스를 신뢰하는 것으로 우리 의무가 면제되지 않음.

## 3.2 위탁 vs 제3자 제공 구분 (p.45) — 외부 LLM 호출의 법적 성격

> 법원 기준: 제3자 제공 = *"transfer ... for the **interests and business of the transferee**"*, 위탁 = *"transfer for the **interests and business of the transferor** relating to the original purposes"*

외부 LLM API 호출은 통상 **국외 처리위탁**으로 분류됨(우리 업무 목적, 우리 이익). 위탁이라도: 위탁 사실·수탁자 공개(개인정보처리방침), 국외이전 요건 충족, 수탁자 관리·감독 의무가 발생. **만약 LLM 사업자가 입력을 자사 모델 학습에 사용한다면 "수탁자의 이익을 위한 처리"가 되어 제3자 제공으로 전환될 수 있음** — 학습 옵트아웃 계약 조건과 PTA 마스킹이 함께 필요한 이유.

## 3.3 AI 시스템 명시 — 처리방침 평가 대상 기준 (p.26)

> 평가 대상 선정 기준 ④: *"There is a risk of personal information infringement due to processing personal information with a **fully automated system (including a system applying artificial intelligence technology)** or other processing methods using new technologies"*

AI 기술 적용 시스템이 평가 가중 사유로 **명문화** — AI 서비스 운영 기업은 PIPC 감독 우선순위에 있음. 기준 ②(민감정보·고유식별정보 일평균 5만 명 이상)도 사내 서비스 규모에 따라 해당 가능. PTA 도입·운영 기록 자체가 처리방침 평가 및 조사 대응 자료가 됨.

## 3.4 집행 리스크 정량화 (ROI 논거)

- 과징금: **전체 매출액의 최대 3%** (p.55, *"3/100 of the total sales"* — 위반 관련 매출 산정 불가 시 전체 매출 기준 추정 가능 조항 포함)
- 실적: *"The PIPC imposed penalties amounting to **KRW 113.3 billion** on global big tech companies since August 2020"* (p.3 각주)
- 시정명령: 국외이전 **중지명령** 가능 (p.39: 요건 미충족·보호조치 미비·권리 미보장 시) — 서비스 연속성 리스크
- 유출 시 72시간 내 정보주체 통지 + (고위험 범주) PIPC/KISA 보고 의무

## 3.5 운영 설계 반영 사항

| 안내서 근거 | PTA 설계 반영 |
|---|---|
| Appendix 1 유출 보고서식: "Particulars of divulged personal information and scale" 등 기재 필드 | **감사 로그 스키마를 보고서식 필드와 정렬** — 유출 의심 시 (탐지 타입별 건수, 영향 정보주체 수 추정, 시점·경로) 즉시 산출 가능하게. 72시간 시한 대응력 = PTA 감사 기능의 직접 가치 |
| 시행령 제40조 단서: 회수·삭제 조치로 *"possibility of infringing ... is substantially reduced"* 시 보고 면제 가능 | 게이트웨이 단계 차단·삭제 기록은 "침해 가능성 현저 감소" 입증 자료 |
| 처리방침에 국외이전 사항 별도 공개 권고 (p.24) | 서비스별 정책 테이블(어떤 타입을 어떤 외부 LLM에 어떻게 처리하는지)이 처리방침 작성의 원천 데이터가 되도록 export 기능 |
| 정보주체 권리 보장 (열람·정정·삭제·처리정지, 제35–37조) | Vault·로그의 개인정보 검색 가능성 설계 — 단 Vault는 세션 한정 TTL이므로 "저장하지 않음"이 가장 깔끔한 답변이 되도록 유지 |

---

# 4. 요약 — 안내서가 PTA에 주는 3줄 결론

1. **외부 LLM의 프롬프트 "조회"만으로 국외이전이 성립**(제28조의8)하므로, 전송 전 마스킹은 선택적 보안이 아니라 국외이전 규제의 원천 회피 수단이다.
2. 마스킹 대상의 법적 우선순위는 **고유식별정보 4종(외국인등록번호 포함)과 민감정보(생체·유전·인종 포함)가 최상위**(1건 유출도 72시간 보고) → v1 타입 체계를 34종으로 보강하고 severity를 법 기준과 정렬할 것.
3. 정의 (b)호의 "결합 용이성" 기준은 **QUASI/C2 기능의 법적 근거**이며, 시간·비용·기술 고려 문언상 LLM 추론 능력 향상이 보호 범위를 넓히는 방향으로 작동한다 — C2 후속 투자의 규제 측 정당화.
