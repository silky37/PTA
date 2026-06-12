# CAPID vs PII-Bench 비교 정리

CAPID와 PII-Bench는 같은 문제의식에서 출발한다.

> 모든 PII를 무조건 masking하면 privacy는 좋아지지만 LLM answer utility가 낮아진다.  
> 반대로 PII를 그대로 보내면 privacy leakage가 생긴다.  
> 따라서 query 또는 task에 필요한 PII만 남기고, 불필요한 PII만 가리는 query-aware privacy protection이 필요하다.

다만 두 논문의 역할은 다르다.

- **CAPID**는 이 문제를 해결하기 위한 **학습용 dataset + fine-tuned local SLM 방법론**에 가깝다.
- **PII-Bench**는 이 문제를 평가하기 위한 **benchmark + evaluation framework**에 가깝다.

## 1. 해결하려는 기존 한계

| 구분 | CAPID | PII-Bench |
|---|---|---|
| 핵심 문제 | QA system에서 contextually relevant한 PII와 irrelevant한 PII를 구분하지 못함 | Privacy protection system이 query와 관련 있는 PII를 보존하면서 irrelevant PII만 masking하는지 평가할 benchmark가 부족함 |
| 기존 PII masking 한계 | 모든 PII를 redact하면 answer quality 저하 | All PII Masking은 privacy는 보호하지만 LLM이 답을 못하는 경우가 많음 |
| 기존 model 한계 | LLM은 relevance 판단을 잘할 수 있지만 sensitive query를 외부 LLM에 보내는 것 자체가 위험 | LLM도 query-relevance 판단에서 아직 부족하고, 특히 multi-subject/long context에서 약함 |
| 기존 dataset 한계 | context-dependent PII relevance를 학습할 dataset이 부족 | PII detection benchmark는 있어도 query-aware privacy protection benchmark는 부족 |
| 기존 label 한계 | name/contact뿐 아니라 occupation, health, education 같은 self-disclosed attribute도 privacy surface로 봐야 함 | 7개 main PII type, 55개 subcategory로 더 넓은 PII taxonomy 필요 |

## 2. CAPID의 방법론

CAPID는 **context `C` + question `Q`**가 주어졌을 때, context 안의 각 PII span에 대해 두 가지를 예측한다.

```text
1. 이 span의 PII type은 무엇인가?
2. 이 span은 question에 답하기 위해 relevant한가?
```

Formal하게는 다음과 같다.

```text
P = {p1, p2, ..., pn}, pi ⊆ C

각 pi에 대해:
t(pi) = PII type
r(pi, Q) ∈ {0, 1}
```

`r=1`이면 high relevance라서 유지할 수 있고, `r=0`이면 low relevance라서 masking 대상이다.

### 2.1 Learning example

```text
Context:
나는 무거운 상자를 드는 warehouse supervisor이고 chronic back pain이 있다.
Springfield에 살고 아이가 둘 있다.

Question:
긴 shift 이후 fatigue를 줄이려면 어떻게 해야 하나?
```

CAPID 관점 annotation:

| Span | Type | Relevance | 이유 |
|---|---|---:|---|
| warehouse supervisor | occupation | high | 피로 원인을 해석하는 데 필요 |
| chronic back pain | health | high | 답변 품질에 직접 필요 |
| Springfield | location | low | 피로 관리 답변에는 불필요 |
| two children | relationship/family | low | 질문과 무관 |

따라서 CAPID식 masking은 다음과 같다.

```text
나는 warehouse supervisor이고 chronic back pain이 있다.
[LOCATION]에 살고 [FAMILY]가 있다.
긴 shift 이후 fatigue를 줄이려면 어떻게 해야 하나?
```

### 2.2 CAPID pipeline

```text
1. PII type pair 기반 topic/subtopic 생성
2. relevant PII가 들어간 central situation 생성
3. irrelevant PII가 들어간 peripheral context 생성
4. question 생성 후 더 neutral하게 refine
5. context paraphrase 및 span consistency check
6. human validation
7. Llama-3.1-8B / Llama-3.2-3B fine-tuning
```

CAPID는 결과적으로 **local SLM이 PII span, type, relevance를 동시에 예측**하도록 학습한다.

## 3. PII-Bench의 방법론

PII-Bench는 model 자체를 제안하기보다, **query-aware privacy protection system을 평가하기 위한 benchmark**를 제안한다.

Task는 다음과 같다.

```text
Prompt p = (description d, query q)

description d 안에는 여러 subject와 PII entity가 있음.
E = 전체 PII entity set
Eq = query q에 답하는 데 필요한 PII subset

목표:
E \ Eq 는 masking하고,
Eq 는 보존한 d'를 생성한다.
```

PII-Bench는 세 가지 privacy strategy를 비교한다.

| 전략 | 동작 | 문제 |
|---|---|---|
| No Mask | 모든 PII 유지 | privacy leakage |
| All PII Mask | 모든 PII masking | utility 하락 |
| Query-unrelated PII Mask | query와 무관한 PII만 masking | privacy와 utility 균형 |

### 3.1 Learning example

```text
Description:
Ozer는 23세이고 Master degree가 있으며 TikTok에서 employee ID EP001로 일한다.

Query:
최신 company policy를 찾아줘.
```

PII-Bench 관점:

| PII | Query relevance | 처리 |
|---|---:|---|
| Ozer | irrelevant | mask |
| 23세 | irrelevant | mask |
| Master degree | irrelevant | mask |
| TikTok | relevant | preserve |
| EP001 | irrelevant | mask |

Output:

```text
<Name>은 <Age>이고 <Degree>를 보유했다.
TikTok에서 <ID>로 일한다.
최신 company policy를 찾아줘.
```

Company policy를 찾으려면 `TikTok`은 필요하지만 이름, 나이, 학위, employee ID는 필요하지 않다.

### 3.2 PII-Bench dataset 구성

```text
2,842 test samples
7 main PII types
55 fine-grained subcategories
PII-single
PII-multi
PII-hard
PII-distract
PII-Real
```

핵심은 multi-subject와 distractor이다. 여러 사람이 등장할 때, query 대상 인물의 경력은 relevant하지만 다른 사람의 경력은 irrelevant할 수 있다.

## 4. Contribution 비교

| 항목 | CAPID | PII-Bench |
|---|---|---|
| 주된 산출물 | Context-aware PII detection dataset + fine-tuned SLM | Query-aware privacy protection benchmark |
| 모델 학습 | 직접 fine-tune 수행 | 주로 benchmark/evaluation, 다양한 baseline 비교 |
| 예측 단위 | PII span, type, relevance | PII detection, query-related detection, query-unrelated masking |
| 평가 데이터 | CAPID synthetic + Reddit real user query | PII-single/multi/hard/distract + PII-Real |
| 핵심 성과 | Fine-tuned Llama가 GPT-4.1-mini, Presidio보다 relevance-aware detection에서 우수 | Advanced LLM도 query relevance 판단에서 한계가 크다는 점을 체계적으로 입증 |
| Utility 평가 | full masking vs low-relevance masking answer utility 비교 | No Mask / All PII Mask / Query-unrelated PII Mask privacy-utility tradeoff 비교 |

## 5. 핵심 차이

가장 큰 차이는 다음과 같다.

```text
CAPID = 어떻게 학습시킬 것인가?
PII-Bench = 어떻게 평가할 것인가?
```

CAPID는 local SLM을 fine-tune해서 실제로 PII span과 relevance를 예측하게 만드는 방향이다. PTA의 C1/C2 학습 데이터 관점에 가깝다.

PII-Bench는 다양한 model과 prompting strategy가 query-aware masking을 얼마나 잘하는지 측정하는 benchmark이다. PTA의 평가셋, hard slice, metric 설계에 더 직접적이다.

## 6. 장단점

### 6.1 CAPID 장점

- Local SLM을 fine-tune하므로 privacy-sensitive deployment에 더 적합하다.
- Span detection + type classification + relevance prediction을 통합한다.
- Reddit real user query로 downstream utility까지 검증한다.
- PTA의 문맥 기반 탐지와 relevance 판단 학습 설계에 직접 참고할 수 있다.

### 6.2 CAPID 단점

- Dataset 규모가 비교적 작다. 최종 2,307 samples이다.
- Binary relevance라 sensitivity 정도를 세밀하게 반영하지 못한다.
- Long context에서 relevance estimation이 약해진다.
- Legal, medical, immigration처럼 domain-specific expertise가 필요한 영역에서는 relevance 판단이 모호할 수 있다.

### 6.3 PII-Bench 장점

- Benchmark 규모와 구조가 더 체계적이다. 2,842 samples, 7 types, 55 subcategories를 제공한다.
- Single/multi/hard/distract로 difficulty slice가 잘 나뉜다.
- Privacy-utility tradeoff를 정량화한다.
- Multi-subject, long context, high PII density, distractor scenario처럼 실제 서비스에서 어려운 case를 잘 드러낸다.

### 6.4 PII-Bench 단점

- 주로 evaluation framework라서 자체 학습 모델 제안은 약하다.
- Synthetic 중심이라 실제 사내 서비스 prompt와 distribution gap이 있을 수 있다.
- Query relevance 판단의 reasoning process 자체를 깊게 평가하지는 못한다.
- 7개 coarse taxonomy는 한국 PIPA 및 사내 AI 서비스 label과 바로 1:1 mapping되지는 않는다.

## 7. PTA 적용 관점

PTA에는 두 논문을 다음처럼 사용하는 것이 적절하다.

```text
CAPID:
C1 span detection + relevance prediction 학습 방법론 참고

PII-Bench:
v0.1/v0.2 평가셋 slice, metric, hard case 설계 참고
```

PTA v1이 C1+C3 중심이라면, 당장 CAPID의 full relevance prediction을 바로 학습하지 않더라도 dataset schema에 다음 field를 남겨두는 것이 좋다.

```text
query_relevance
slice_group
service_id
context_flags
policy_hint
```

또한 평가셋에는 PII-Bench식 hard case를 반드시 포함해야 한다.

```text
multi-subject
long prompt
high PII density
query-relevant vs query-unrelated contrast
public info negative
same entity surface, different relevance
```

한 줄로 정리하면 다음과 같다.

> CAPID는 “query에 필요한 PII만 남기도록 local model을 학습시키는 방법”이고,  
> PII-Bench는 “그런 query-aware privacy protection이 진짜 잘 되는지 평가하는 기준”이다.

