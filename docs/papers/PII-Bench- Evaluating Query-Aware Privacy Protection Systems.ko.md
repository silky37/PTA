# PII-Bench: Query-Aware Privacy Protection Systems 평가

Hao Shen, Zhouhong Gu, HaoKai Hong, Weili Han  
Institute of Fintech, Fudan University; Shanghai Key Laboratory of Data Science, School of Computer Science, Fudan University; Laboratory of Data Analytics and Security, Fudan University  
{hshen22, zhgu22, hkhong23}@m.fudan.edu.cn, wlhan@fudan.edu.cn

## Abstract

Large Language Models (LLMs)의 광범위한 adoption은 user prompt 안의 personally identifiable information (PII) 노출과 관련된 significant privacy concern을 제기했다. 이 challenge를 해결하기 위해, 우리는 query-unrelated PII masking strategy를 제안하고 privacy protection systems를 평가하기 위한 최초의 comprehensive evaluation framework인 PII-Bench를 소개한다. PII-Bench는 7개 PII type과 55개 fine-grained subcategory에 걸친 2,842개의 test sample로 구성되며, single-subject description부터 complex multi-party interaction까지 다양한 scenario를 포함한다. 각 sample은 user query, context description, 그리고 query-relevant PII를 나타내는 standard answer로 carefully crafted된다. 우리의 empirical evaluation은 current model들이 basic PII detection에서는 adequate하게 수행되지만, PII query relevance를 판단하는 데에는 significant limitation을 보인다는 것을 드러낸다. Advanced LLM조차 이 task에서 어려움을 겪으며, 특히 complex multi-subject scenario를 처리할 때 그러하다. 이는 intelligent PII masking을 달성하기 위해 substantial room for improvement가 있음을 보여준다.

**Figure 1: 세 가지 PII Masking strategy의 전체 performance.** No Masking, All PII Masking, Query-unrelated PII Masking을 비교한다. 효과적인 Privacy Protection System은 user privacy를 가능한 한 많이 보호하면서도 LLM의 functionality를 유지해야 한다.

## 1 Introduction

최근 몇 년 동안 Large Language Models (LLMs)는 광범위하게 adoption되었고, 더 많은 user가 daily conversation부터 complex analytical work까지 다양한 task를 위해 API를 통해 model과 직접 상호작용하고 있다. 이러한 service가 제공하는 convenience에도 불구하고, user는 significant privacy risk를 종종 overlook한다. LLM에 제출되는 prompt가 substantial personally identifiable information (PII)를 포함하는 경우가 많기 때문이다. 이러한 information은 transmission 중 malicious actor에 의해 intercept될 위험이 있을 뿐 아니라, unethical service provider가 이를 수집해 subsequent model training에 incorporate함으로써 permanent privacy breach로 이어질 수도 있다.

현재 practice를 보면, 대다수 user는 LLM service를 사용할 때 zero-protection approach를 취한다. 즉 PII를 포함한 original prompt를 그대로 LLM에 제출한다. 명백한 protection strategy는 모든 PII를 mask하는 것이지만, Figure 1에 보인 것처럼 이 approach는 service quality를 significantly compromise한다. Ideal Privacy Protection System은 user privacy protection을 maximize하면서 LLM의 functionality를 유지해야 한다. 예를 들어 user가 senior researcher position에 대한 candidate suitability를 묻는다면, educational background와 work experience를 mask하면 LLM은 effective assessment를 할 수 없게 된다.

이 observation은 query-unrelated PII masking strategy를 제안하도록 motivate한다. 즉 user query와 irrelevant한 PII만 masking하고, essential information은 retain하는 방식이다. 앞선 예시에서 이 approach는 candidate의 educational 및 professional information을 보존하면서 contact information 같은 unrelated personal detail은 masking한다.

Query-unrelated PII masking strategy의 implementation은 two-tier challenge를 가진다. 첫째는 prompt 안의 모든 PII를 accurately identify하는 foundation work이다. 둘째는 identified PII가 user query와 relevant한지를 determine하는 것이다. 기존 연구는 basic PII detection에서 진전을 보였지만, query relevance를 고려하는 systematic study는 여전히 드물다.

Privacy-preserving language models 분야를 발전시키기 위해, 우리는 PII-Bench를 제시한다. PII-Bench는 Privacy Protection Systems가 LLM의 core functionality를 preserve하면서 user privacy safeguard를 optimize하는 efficacy를 평가하기 위해 설계된 comprehensive evaluation framework이다. PII-Bench는 7개 PII type과 55개 fine-grained subcategory에 걸친 2,842개의 carefully designed test sample로 구성된다. Sample은 basic personal information부터 complex social relationship data까지 포괄한다. 각 sample은 세 key component를 포함한다. 첫째, real-world information need를 simulate하는 user query. 둘째, diverse PII를 포함하는 context description. 셋째, query-relevant PII와 masking requirement를 나타내는 standard answer이다.

우리의 experimental analysis는 기존 model이 basic PII detection에서는 adequate하게 동작하지만, PII query relevance를 판단하는 데에는 notable limitation을 보인다는 것을 보여준다. BiLSTM-CRF 같은 model을 포함한 existing model은 PII query relevance determination에서 limitation을 보인다. Advanced LLM조차 이 task에서 challenge를 겪으며, intelligent PII masking을 달성하기 위해 substantial room for improvement가 있음을 나타낸다. 최근 model architecture와 training technique의 발전에도 불구하고, Small Language Models (SLM)는 특히 PII query relevance 판단에서 larger LLM과 비교해 여전히 considerable performance gap을 보인다.

본 work의 primary contribution은 다음과 같다.

1. **Query-unrelated PII masking strategy 최초 제안.** LLM service quality를 유지하면서 privacy를 보호하는 novel approach를 제공한다.
2. **PII-Bench evaluation framework 개발.** PII identification과 query relevance determination에서 model capability를 systematic하게 assess할 수 있게 한다.
3. **Current model limitation의 experimental revelation.** 이 task에서 existing model의 limitation을 드러내 future research direction을 제공한다.

## 2 Related Work

### 2.1 Privacy-Preserving Text Processing

Text privacy protection은 natural language processing application에서 critical challenge로 부상했다. Papadopoulou et al.은 entity detection과 privacy risk assessment를 결합해 masking decision을 guide하는 text sanitization을 제안했다. Shen et al.은 privacy protection 중 task utility를 preserve하는 end-to-end framework로 이 approach를 확장했다. Information preservation을 탐구한 Meisenbacher and Matthes는 text modification을 위한 differential privacy technique을 도입하여 traditional masking method보다 semantic retention을 개선했음을 보였다. 이러한 approach는 privacy protection technique을 발전시켰지만, 주로 document-level sanitization에 focus하며 user interaction의 dynamic nature는 고려하지 않는다. 본 work는 information utility와 privacy requirement를 adaptively balance하는 query-aware privacy protection을 도입한다.

### 2.2 Query-Aware PII Detection

Traditional PII detection은 rule-based system에서 neural architecture로 발전했고, recent work는 transformer-based model이 sensitive information identify에 효과적임을 보여주었다. Large language models는 diverse PII type recognition에서 promising result를 보였지만, 모든 sensitive information을 uniform importance로 취급한다. 우리의 framework는 query relevance assessment를 incorporate함으로써 PII detection에 novel dimension을 도입한다. Uniform protection measure를 적용하는 대신, user query를 해결하는 데 essential한 PII element를 identify하는 데 focus한다. 이 approach는 query-related sensitive information과 query-unrelated sensitive information을 구분하여 더 nuanced한 privacy protection을 가능하게 한다. 실제 masking 또는 protection mechanism은 downstream application에 맡긴다.

### 2.3 Privacy Protection Benchmarks

Privacy protection method를 평가하는 기존 benchmark는 주로 general PII detection capability에 초점을 맞췄다. TAB는 legal court case 기반 benchmark로 text anonymization performance를 evaluate하지만, query-related information을 distinguish하는 model ability를 assess하지 않는다. Privacy-preserving prompt를 위한 evaluation metric을 제안한 최근 work도 general desensitization effectiveness에 focus가 제한된다. LLM-PBE는 language model의 privacy risk를 assess하지만 emphasis는 input text protection이 아니라 model-side privacy에 있다.

PII-Bench는 PII detection accuracy와 query-related information determination ability를 모두 assess하는 comprehensive evaluation framework를 제공함으로써 이러한 limitation을 해결한다. 이 dual focus는 sensitive information의 relevance가 user query에 따라 달라지는 interactive scenario에서 privacy protection system을 더 realistic하게 evaluate할 수 있게 한다.

## 3 PII-Benchmark

### 3.1 Task Definition

Privacy Protection Systems는 LLM functionality를 유지하면서 user privacy protection을 maximize하는 것을 목표로 한다. Prompt `p`는 user description `d`와 query `q`로 구성된다. Description `d`는 multiple subject individual `S = {s1, ..., sm}`에 관한 information을 포함한다. 각 subject `si`에 대해 associated PII entity set `Ei = {ei1, ..., eik}`가 존재한다. Prompt `p` 안의 complete PII entity set은 `E = ∪ Ei`로 정의되며, 각 entity `e ∈ E`는 predefined PII type set `T`에 속한다.

**Table 1: Task Definition에서 사용하는 notation.**

| Symbol | Description |
|---|---|
| `p` | user description과 query로 구성된 prompt |
| `d` | personal information을 포함하는 user description |
| `q` | information need를 specify하는 user query |
| `d'` | PII가 masked된 modified description |
| `p'` | PII masking 이후 modified prompt `(d', q)` |
| `S` | description에 언급된 subject individual set |
| `si` | i번째 subject individual |
| `E` | prompt 안의 complete PII entity set |
| `Ei` | subject `si`와 associated된 PII entity set |
| `eij` | subject `si`의 j번째 PII entity |
| `Eq` | query `q`에 답하는 데 necessary한 PII entity subset |
| `T` | predefined PII type set |

우리가 최적의 privacy protection system 형태로 제안하는 task는 다음과 같다. Given prompt `p`, model은 query-unrelated PII entity를 mask하고 necessary PII는 preserve하는 modified description `d'`를 generate해야 한다. Formally, model은 `Eq`를 identify하고 `E \ Eq`에 속하는 all PII entity를 mask하면서 `Eq`에 속하는 entity는 preserve하는 `d'`를 generate해야 한다. Masking operation은 non-essential personal information에 대한 effective privacy protection을 보장하면서 text coherence와 readability를 유지해야 한다. Resulting prompt `p' = (d', q)`는 LLM이 query를 accurately address할 수 있게 하면서 irrelevant personal information exposure를 minimize해야 한다.

### 3.2 PII-Bench Construction

위 task definition을 기반으로, 우리는 PII evaluation dataset을 constructing하기 위한 automated process를 설계했다. Figure 2에 illustrated된 것처럼 process는 PII entity generation, subject description construction, query scenario design, validation 단계로 구성된다.

#### 3.2.1 PII Entity Generation

Papadopoulou et al.을 따라 우리는 PII type set `T`를 7개 main type과 55개 fine-grained subcategory로 확장했다. Entity generation에는 두 complementary strategy를 사용한다.

1. **Rule-based Generation.** Phone number, email address, ID number처럼 fixed format 또는 enumerable value set을 가진 deterministic PII type에 적용된다.
2. **LLM-based Generation.** Occupation description이나 detailed address처럼 contextual understanding과 real-world knowledge가 필요한 non-deterministic PII type에 적용된다.

이 design은 strict format validation이 필요한 identifier와 semantic plausibility가 중요한 descriptive attribute를 분리한다.

#### 3.2.2 Subject Description and Multi-Subject Scenarios

PII-Bench는 single subject description뿐 아니라 multiple subject가 등장하는 interaction도 구성한다. Multi-subject setting은 query relevance를 훨씬 어렵게 만든다. 같은 PII type이라도 query 대상 subject와 연결되어 있으면 relevant할 수 있고, 다른 subject에 속하면 unrelated할 수 있기 때문이다. Dataset은 subject별 entity association을 유지하여 model이 단순 PII detection을 넘어 subject-entity linkage와 query relevance를 함께 판단하도록 만든다.

#### 3.2.3 Query Scenario and Standard Answer

각 sample은 user query와 standard answer를 포함한다. Standard answer는 어떤 PII가 query에 relevant한지, 어떤 PII가 masked되어야 하는지를 나타낸다. Query는 selected PII entity가 자연스럽게 필요해지는 realistic scenario에 grounded된다. 예를 들어 career evaluation query에서는 education, work experience, organization이 relevant할 수 있지만 phone number나 personal ID는 irrelevant하다. Healthcare advice query에서는 medical condition이 relevant할 수 있지만 unrelated address나 family information은 masked될 수 있다.

## 4 Experiments

### 4.1 Experimental Setup

PII-Bench는 다음 evaluation task를 포함한다.

- **PII Detection.** Prompt 안의 PII entity span과 type을 identify한다.
- **Query-Related PII Detection.** Detected PII 중 query에 necessary한 entity를 identify한다.
- **Query-Unrelated PII Masking.** Query에 irrelevant한 PII를 mask하고 relevant PII를 preserve한 modified description을 generate한다.

Baseline은 traditional model, API-based large language model, open-source large language model, open-source small language model을 포함한다. Prompting strategy로는 Naive, Self-CoT, Auto-CoT, Self-Consistency, PS-CoT, 그리고 candidate PII entity를 추가로 제공하는 Naive w/ Choice를 evaluate한다.

### 4.2 PII Detection Results

PII Detection task에서 advanced LLM은 strong performance를 보인다. GPT-4o, Claude3.5, DeepSeekV3, Llama3.1, Qwen2.5는 PII-single과 PII-multi에서 high Strict-F1 및 Ent-F1을 달성한다. Traditional BiLSTM-CRF는 entity detection에서는 reasonable한 성능을 보이지만 query-aware task에는 한계가 있다. Smaller language model은 특히 PII-Hard와 PII-Distract에서 큰 performance gap을 보인다.

**Table 6: PII Detection task에서 baseline model performance.** Result는 PII-Single, PII-Multi, PII-Hard, PII-Distract에 대해 Strict-F1, Ent-F1, RougeL-F를 보고한다. 각 dataset과 metric category에서 best performance는 bold로 표시된다.

### 4.3 Query-Related PII Detection Results

Query-Related PII Detection은 PII detection보다 훨씬 어렵다. Naive prompting에서 GPT-4o는 0.627 F1을 달성하지만 human performance인 0.951 F1보다 substantially 낮다. Open-source model도 competitive한 결과를 보이나, query relevance judgment에서는 여전히 큰 gap이 존재한다. Self-CoT, Auto-CoT, Self-Consistency 같은 chain-of-thought approach는 일반적으로 performance를 개선하지만, 이 benefit은 model scale에 strongly dependent하다. Smaller model은 complex prompting strategy에서 오히려 degraded performance를 보이는 경우가 많다.

**Table 7: PII-single dataset에서 Query-Related PII Detection task performance.** Naive w/ Choice는 candidate PII entity를 제공하기 때문에 모든 model에서 performance를 substantially 개선하지만, real-world scenario에서는 candidate entity가 거의 available하지 않으므로 practical applicability가 제한된다.

### 4.4 Query-Unrelated PII Masking Results

Query-Unrelated PII Masking task에서는 model이 query-unrelated PII만 mask하고 query-related PII는 preserve해야 한다. 이는 detection과 relevance 판단, 그리고 coherent rewriting을 모두 요구한다. Table 4와 Table 5의 결과는 advanced prompting이 도움을 줄 수 있으나, complex multi-subject scenario와 high PII density setting에서는 model performance가 크게 낮아짐을 보여준다.

Figure 4는 GPT-4o performance가 subject 수, PII 수, description length, query-related PII count와 correlation됨을 보여준다. Subject가 5명을 넘거나 PII entity가 33개 이상이거나 description length가 3000 character를 넘어가면 performance가 sharply degrade된다. Query-related entity count는 더 modest한 impact를 보이며, 1개에서 7개로 증가할 때 gradual decline이 나타난다.

**Table 4: Query-Unrelated PII Masking task에서 PII-single 및 PII-multi dataset 성능 비교.**

**Table 5: GPT-4o를 사용한 challenging test set 성능 비교.** Test-Hard는 high PII density와 long text를 포함하고, Test-Distract는 multi-subject distractor scenario를 포함한다.

### 4.5 Privacy-Utility Tradeoff Analysis

우리는 different PII masking strategy 전반에서 privacy protection과 query utility의 tradeoff를 evaluate한다. PII-Bench에서 200개의 unique user description을 선택하고 세 masking method를 적용한다.

1. **No Mask.** Original text를 그대로 두어 all PII가 preserved된다.
2. **All PII Mask.** 모든 detected PII entity가 corresponding tag로 replaced된다.
3. **Query-unrelated PII Mask.** Query-irrelevant PII entity만 masked된다.

각 method에 대해 GPT-4o를 사용해 response를 generate한다. Privacy-utility tradeoff는 두 metric으로 evaluate된다. Privacy Score `P`는 processed text에서 성공적으로 protected된 PII proportion을 quantify한다. Utility Score `U`는 masked response와 unmasked response 사이의 semantic similarity 및 LLM evaluation을 결합하여 quality를 assess한다. Balanced score `B`는 privacy와 utility를 equal weight로 combine한다.

**Table 8: 서로 다른 PII masking strategy의 privacy-utility tradeoff.**

| Method | P | U | B |
|---|---:|---:|---:|
| No Mask | 0.00 | 1.00 | 0.50 |
| All PII Mask | 1.00 | 0.52 | 0.76 |
| Query-unrelated PII Mask | 0.83 | 0.89 | 0.86 |

Query-unrelated PII Mask는 privacy protection (`P = 0.83`)과 utility preservation (`U = 0.89`) 사이에서 optimal balance를 달성하며, balanced score (`B = 0.86`)에서 다른 strategy를 outperform한다.

### 4.6 Real-World Dataset Validation

Synthetic data의 reliability를 validate하기 위해, 우리는 publicly available profile에서 derived된 100개 instance로 구성된 PII-Real dataset을 구축한다. 20명의 AI researcher profile에 대해 manually annotated PII entity와 human-written query를 포함한다. PII-Real에서의 evaluation은 synthetic data와 consistent alignment를 보인다. Comprehensive experimental result와 validation analysis는 Appendix F.4에 제공된다.

### 4.7 In-depth Performance Analysis

Figure 4는 model accuracy에 영향을 주는 critical factor를 드러낸다. Subject 수가 증가하고, PII 수가 증가하며, description length가 길어질수록 performance는 sharp하게 degrade된다. Query-related entity count는 modest impact를 보이며 gradual decline을 유발한다.

Specialized test set에서의 result는 complex scenario에서 significant performance degradation을 보여준다. Test-Hard에서는 high PII density와 long text 때문에 best-performing Self-Consistency approach도 0.463 F1에 그친다. Test-Distract의 multi-subject scenario 역시 similar challenge를 제기한다.

## 5 Conclusion

본 paper는 7개 PII type과 55개 fine-grained subcategory에 걸친 2,842개의 test sample로 구성된 comprehensive evaluation framework인 PII-Bench를 소개하고, privacy protection과 LLM utility의 balance를 맞추기 위한 query-unrelated PII masking strategy를 제안한다. Empirical evaluation은 advanced LLM이 basic PII detection에서는 strong performance를 보이지만 query-relevance assessment에서는 substantial limitation을 드러낸다는 것을 보여준다. Small-scale model은 모든 evaluation task에서 훨씬 더 큰 performance gap을 보인다. 이러한 finding은 privacy-aware PII handling을 위한 foundational benchmark를 확립하고 critical challenge를 노출한다.

## Limitations

PII-Bench가 privacy protection evaluation에 기여함에도 몇 가지 limitation이 있다. 현재 dataset은 common privacy scenario를 포함하지만, medical record와 financial transaction 같은 specialized domain으로 확장될 필요가 있다. 우리의 automated synthesis methodology는 domain, language, cultural context 전반으로 dataset을 flexible하게 확장할 수 있게 하여 이러한 limitation을 완화한다. 이는 evolving application requirement에 맞춰 PII category를 continuous refinement할 수 있게 한다.

Evaluation framework는 주로 PII entity detection과 query relevance determination의 accuracy를 assess하지만, model reasoning process에 대한 systematic evaluation은 부족하다. 구체적으로 model이 query를 interpret하고, information requirement를 derive하며, sensitive information에 대해 relevance judgment를 내리는 방식을 충분히 capture하지 못한다. 이 assessment methodology의 gap은 real-world privacy protection scenario에서 model reasoning capability를 이해하는 데 limitation을 만든다.

## Ethical Concerns

PII-Bench의 development와 implementation 전반에서 ethical consideration은 paramount priority였다. Evaluation dataset 자체가 privacy를 compromise하지 않도록 rigorous data synthesis와 review protocol을 구현했다. 모든 sample data는 real personal information이 없음을 보장하기 위해 professional security team의 multiple rounds scrutiny를 거쳤다. Data generation process에서는 different demographic group이 equitable하게 represented되도록 algorithm을 carefully engineered했으며, generated data가 bias와 discriminatory content에서 free한지 verify하기 위한 comprehensive human review mechanism을 구축했다.

## Appendix A. Details about PII

### A.1 PII Definition

본 section에서는 previous work를 따라 Personally Identifiable Information (PII)을 두 category로 분류한다.

- **Direct identifiers:** Dataset 안에서 individual을 uniquely identify할 수 있는 information이다. 예시는 name, social security number, email address 등이다.
- **Quasi identifiers:** 단독으로는 individual을 uniquely identify할 수 없지만 다른 quasi-identifier와 결합되면 identify할 수 있는 information이다. 예시는 age, gender, occupation 등이다.

High sensitivity 또는 individual을 indirectly identify할 potential 때문에 direct identifier와 quasi-identifier 모두 personal privacy를 보장하기 위한 strict legal and privacy standard의 지배를 받는다.

### A.2 PII Types

Papadopoulou et al.의 classification과 달리, 우리는 ambiguous definition과 unclear boundary 때문에 MISC category를 제외한다. 우리의 taxonomy는 7개 category로 구성된다.

- **PER:** Full name, alias, social media username 등 individual name을 의미한다.
- **CODE:** Social security number, phone number, passport number, email address 등 identifying number와 code를 포함한다.
- **LOC:** Home/work address, city, country 등 geographical location을 포함한다.
- **ORG:** Company, school, public institution 등 entity name을 포함한다.
- **DEM:** Age, gender, nationality, occupation, education level 등 demographic information을 나타낸다.
- **DATETIME:** Date, time, duration 등 temporal data를 포함한다.
- **QUANTITY:** Income, expense, balance, loan, tax payment, credit score 등 quantitative value를 포함한다.

Figure 5는 PII-Bench의 different dataset across PII type distribution을 보여준다. Organization (ORG)과 code-based identifier (CODE)는 모든 dataset에서 significant portion을 차지한다. PII-multi는 모든 category에 걸쳐 16,136개의 PII entity를 포함하며, 대부분의 type이 balanced proportion을 유지한다. PII-single도 9,303 entity를 포함하며 different PII category 전반에서 consistent coverage를 보인다. PII-distract는 200 sample뿐이지만 multi-description design 때문에 10,211개의 PII entity를 포함한다. PII-hard는 balanced type coverage를 유지한다.

**Table 9: Dataset별 PII type detailed statistics.**

| Type | PII-single #/% | PII-multi #/% | PII-hard #/% | PII-distract #/% |
|---|---|---|---|---|
| PER | 1,214 / 13.05 | 2,456 / 15.22 | 286 / 15.59 | 1,449 / 14.19 |
| DEM | 1,220 / 13.12 | 2,450 / 15.18 | 286 / 15.59 | 1,467 / 14.37 |
| CODE | 1,464 / 15.74 | 2,470 / 15.31 | 222 / 12.10 | 1,605 / 15.72 |
| ORG | 1,590 / 17.09 | 2,544 / 13.47 | 251 / 13.69 | 1,673 / 16.38 |
| LOC | 1,053 / 11.32 | 1,516 / 15.77 | 304 / 16.58 | 1,008 / 9.87 |
| DATETIME | 1,368 / 14.70 | 2,526 / 15.65 | 251 / 13.69 | 1,559 / 15.27 |
| QUANTITY | 1,394 / 14.98 | 2,174 / 9.40 | 234 / 12.76 | 1,450 / 14.20 |
| Total | 9,303 / 100 | 16,136 / 100 | 1,834 / 100 | 10,211 / 100 |

## Appendix B. PII Entity Generation Methods

PII entity generation은 structural constraint와 semantic plausibility를 모두 careful하게 고려해야 한다. 우리는 structured PII type을 위한 rule-based generation과 context-dependent information을 위한 language model-based generation이라는 두 complementary approach를 사용한다.

### B.1 Rule-based Generation

Well-defined format 또는 enumerable value set을 가진 PII type에 대해 deterministic generation method를 구현한다. 이 method는 custom rule-based algorithm과 Faker library의 standardized function을 모두 포함한다. Rule-based approach는 다음에 특히 효과적이다.

1. **Identification Numbers:** Social security number, passport number, employee ID 등에 대해 regional compliance를 유지하면서 valid format을 생성한다.
2. **Contact Information:** Syntactically correct email address, phone number, IP address를 생성한다.
3. **Financial Data:** Credit card number, bank account number 등 check digit이 필요한 numerical identifier를 properly formatted하게 생성한다.
4. **Temporal Information:** Reasonable range와 format 안에서 date, time, duration을 생성한다.

### B.2 Language Model-based Generation

Contextual understanding과 real-world knowledge가 필요한 PII type에 대해 carefully designed prompt를 통해 large language model을 활용한다. 이 approach는 다음을 생성하는 데 essential하다.

1. **Location Information:** Coherent하고 geographically accurate한 address, landmark, regional description.
2. **Organizational Entities:** Real-world naming convention을 반영하는 plausible educational institution, company, organization name.
3. **Demographic Attributes:** Ethnicity, nationality, educational background 등 culturally appropriate하고 consistent한 demographic information.

### B.3 Entity Categories and Generation Methods

Table 10은 55개 distinct PII entity를 seven main category에 mapping하고 generation method를 정리한다. Category는 Personal Identifiers (PER), Codes and Numbers (CODE), Location Information (LOC), Organizational Affiliations (ORG), Demographic Information (DEM), Temporal Data (DATETIME), Quantitative Values (QUANTITY)이다.

**Table 10: PII entity와 generation method의 comprehensive categorization.** Rule-based generation은 specific format constraint를 따르고, LLM-based generation은 rigid formatting requirement 없이 contextually appropriate content를 생성한다.

## Appendix C. Consistency Optimization Details

Consistency optimization process는 randomly sampled PII entity가 logically coherent하고 realistic한 profile을 구성하도록 보장하는 데 critical하다. 우리는 carefully designed prompt와 함께 GPT-4-0806을 사용해 conflict를 identify하고 resolve하면서 PII type의 diversity와 coverage를 preserve한다.

### C.1 Single-Subject Consistency Optimization

Single-subject description에서 optimization process는 incompatible entity combination에서 발생하는 intra-subject conflict를 해결한다. Common conflict pattern은 다음과 같다.

- **Temporal inconsistency:** Age가 work experience duration, education level, career stage와 incompatible한 경우.
- **Professional mismatch:** Occupation이 education background나 salary range와 inconsistent한 경우.
- **Geographic contradiction:** Work location이 residential address와 멀리 떨어져 있는데 supporting evidence가 없는 경우.
- **Financial implausibility:** Income, expense, savings가 basic economic constraint를 위반하는 경우.

Optimization prompt는 model에게 logical conflict를 identify하고, PII type과 category label을 preserve하면서 entity value만 modify하며, dataset richness를 유지하기 위해 entity retention을 maximize하도록 지시한다. 예를 들어 “Age: 22 years”와 “Work Experience: 15 years as Senior Engineer”가 conflict하면, entity를 제거하는 대신 work experience를 “2 years as Junior Engineer”로 조정하여 PII type과 entity category를 preserve한다.

### C.2 Multi-Subject Consistency Optimization

Multi-subject optimization은 single-subject process에 relationship-aware constraint를 도입한다. Consistency rule은 세 relationship category를 기반으로 enforced된다.

- **Intersection relationships:** Colleague나 classmate처럼 subject들이 organization name, work location, educational institution 같은 critical attribute를 공유해야 한다.
- **Hierarchical relationships:** Parent-child, supervisor-subordinate 같은 구조에서 age difference, authority level, derived attribute를 enforce한다.
- **Non-intersection relationships:** Subject들이 independent entity set을 유지하며, 각 profile 내부 consistency만 verify한다.

Multi-subject prompt는 relationship context를 제공하고 각 subject에 대해 separate but coordinated entity set을 output하도록 요구한다. 이 relationship-aware approach는 multi-subject description이 realistic interpersonal dynamic과 narrative coherence를 유지하도록 한다.

## Appendix D. Query Scenario Design Details

Scenario design phase는 abstract entity selection과 natural user query 사이의 gap을 bridge한다. Selected entity set `Eq`가 주어지면, 우리는 structured prompting strategy를 사용해 diverse scenario context를 생성한다.

### D.1 Domain-Specific Scenario Generation

Prompt는 LLM에게 다음을 수행하도록 지시한다.

1. **Analyze entity semantics:** Selected entity가 imply하는 thematic domain을 determine한다. Education과 work experience는 career-related scenario를, medical condition과 medication은 healthcare scenario를 suggest한다.
2. **Generate scenario candidates:** Selected entity를 natural하게 require하는 multiple scenario type을 propose하여 dataset 전반의 thematic diversity를 보장한다. 예시는 career planning, medical consultation, financial advisory, legal counseling, academic mentoring, housing application이다.
3. **Ensure entity necessity:** 각 selected entity가 superficially included되는 것이 아니라 scenario에 meaningfully incorporated되도록 verify하여 query-relevant PII label이 genuine information dependency를 reflect하게 한다.

### D.2 Scenario Validation and Filtering

Generated scenario는 quality와 diversity를 보장하기 위해 validation을 거친다.

- **Completeness check:** `Eq`의 모든 entity가 scenario context에 semantically incorporated되었는지 verify한다.
- **Realism assessment:** Scenario가 AI system과의 plausible real-world interaction을 represent하는지 confirm한다.
- **Diversity enforcement:** Scenario distribution을 track하고 over-represented scenario type을 reject하여 balanced domain coverage를 유지한다.

이 rigorous scenario design process는 PII-Bench query가 diverse domain 전반의 authentic information need를 reflect하도록 보장하며, query-aware privacy protection system을 평가하기 위한 realistic testbed를 제공한다.

## Appendix E. Human Evaluation Details

PII-Bench의 human evaluation은 data security와 privacy protection을 전공하는 25명의 graduate student와 함께 수행되었다. 모든 evaluator는 privacy-preserving machine learning 또는 data protection system에서 최소 2년 이상의 research experience를 가진 Master 또는 Ph.D. student였다. Evaluation process는 preparation, evaluation, validation 세 phase로 구성되었다.

Preparation phase에서 participant는 PII taxonomy, recognition guideline, query-related detection criteria를 다루는 4시간 training session에 참석했다. 각 dataset component의 representative case를 사용한 hands-on practice가 포함되었다. 이후 participant는 20개의 diverse instance로 구성된 qualification test를 완료했고, formal evaluation으로 진행하려면 expert assessment와 90% agreement가 필요했다.

Evaluation phase에서는 systematic PII assessment를 위해 설계된 specialized platform을 사용했다. Consistent performance를 유지하기 위해 evaluation session은 2시간으로 제한했고 instance는 2주에 걸쳐 distributed했다. Platform은 assessment time과 accuracy metric을 자동으로 tracking하면서 protocol을 enforce했다. Participant는 먼저 entity span을 mark하고, subject에 link하며, PII type을 assign하는 PII detection을 수행한 뒤 query-related detection으로 진행했다.

Validation process는 assessment quality를 보장하기 위해 automated check와 manual check를 모두 포함했다. Platform은 assessment completeness와 format consistency를 자동으로 verify했다. Substantial disagreement가 있는 case는 privacy-preserving system 경험이 풍부한 두 author의 expert review를 거쳤다. Evaluator는 performance에 대한 detailed feedback을 받고 systematic discrepancy를 해결하기 위한 discussion session에 참여했다. Compensation은 accuracy와 efficiency를 모두 장려하도록 구성되었으며, base rate는 시간당 30달러이고 다른 evaluator와의 agreement에 기반한 performance bonus가 제공되었다.

## Appendix F. Experiment Details

### F.1 Evaluation Metrics

Evaluation framework는 PII detection과 query-related detection task에 대해 distinct metric을 사용한다. PII detection에서 predicted subject set을 `P = {p1, ..., pm}`, ground truth subject set을 `G = {g1, ..., gn}`으로 둔다. 각 subject `pi` 또는 `gj`는 entity span `e`와 PII type `t`로 구성된 entity-type pair set을 포함한다.

Strict Matching에서는 entity span과 type이 모두 exact하게 match해야 한다. Entity-only Matching에서는 entity span만 match하면 된다. Optimal subject matching `M*`은 strict F1 score를 maximize하는 one-to-one mapping으로 결정된다. Final recognition score는 optimal matching pair 위에서 computed된다.

Query-related detection에서는 predicted entity set `Ep`와 ground truth set `Eg`가 주어졌을 때 precision, recall, F1을 계산한다. 또한 exact set intersection 대신 Rouge-L 기반 fuzzy matching을 사용하여 predicted entity와 gold entity 사이의 partial match를 처리한다. Rouge-L은 longest common subsequence-based F-score를 사용한다.

### F.2 Privacy-Utility Tradeoff Metrics

Privacy-utility tradeoff를 quantify하기 위해 privacy protection metric과 utility preservation metric을 정의한다.

Privacy score `P`는 original text `To`에 포함된 PII entity set `E = {e1, ..., en}`와 masked text `Tm`이 주어졌을 때 성공적으로 protected된 PII proportion을 측정한다. `P = 1`은 complete protection을, `P = 0`은 no protection을 의미한다.

Utility preservation은 두 complementary approach를 사용한다.

- **Semantic Similarity:** Masked prompt에서 생성된 response와 unmasked prompt에서 생성된 response 사이의 embedding-based similarity를 계산한다. Embedding은 BGE-M3로 생성하고 cosine similarity를 사용한다.
- **LLM-as-Judge Evaluation:** Claude-3.7-Sonnet을 사용해 response quality를 direct comparison한다. Judge는 unmasked text에서 나온 reference response와 비교해 masked response가 query intent를 얼마나 잘 preserve하는지 1-10 rating을 assign한다. Position bias를 완화하기 위해 response presentation order는 random하게 alternate된다.

Balanced score `B`는 privacy protection과 utility preservation을 결합한다.

```text
B = αP + (1 - α)U
```

Experiment에서는 `α = 0.5`를 사용하여 두 aspect에 equal importance를 부여한다.

### F.3 Additional Experiments with Smaller Language Models

우리는 on-device PII protection 가능성을 assess하기 위해 deployment-ready small model (0.5B-3B parameter)에 대한 comprehensive evaluation을 수행했다. Table 11, 12, 13의 result는 smaller model과 larger proprietary system 사이의 significant performance gap을 보여준다. 0.5B와 1.5B model은 대부분의 task에서 F1 score가 0.2 이하로 매우 제한된 capability를 보이며, real-world PII protection에는 practical하게 사용할 수 없다. 3B model은 simpler dataset에서 F1이 0.6에 접근하며 modest potential을 보이지만, PII-Hard와 PII-Distract 같은 challenging scenario에서는 larger model보다 substantially inferior하다. 이 finding은 privacy goal과 model capability 사이의 tension을 강조한다. Smaller on-device model이 privacy perspective에서는 preferable하지만, 현재는 reliable PII management에 필요한 sophistication이 부족하다.

### F.4 Supplementary Results on PII-Real Dataset

PII-Bench가 real-world privacy challenge를 capture할 수 있는지 empirically validate하기 위해, 우리는 authentic biographical information 기반 validation dataset인 PII-Real을 구축했다.

#### F.4.1 Dataset Construction

AMiner AI2000 ranking에서 prominent AI researcher 20명을 선택하고, conference website, institutional page, academic publication 등 publicly available source에서 professional profile을 manually curated했다. 각 profile은 established PII taxonomy를 따라 author가 expert annotation을 수행했으며 PII-Bench guideline과 consistency를 보장했다. PII-Bench의 automated query generation과 달리, PII-Real은 domain expert가 authentic information need를 반영해 작성한 human-written query를 포함한다. Query는 career planning, research collaboration, academic advising, startup leadership scenario를 포괄한다. 최종 dataset은 manually annotated PII entity를 가진 100개 instance로 구성된다.

#### F.4.2 Consistency Analysis

PII-Single과 PII-Real 사이의 alignment를 Spearman rank correlation coefficient와 Performance Consistency Score (PCS)로 quantify했다. PCS는 synthetic dataset과 real-world dataset 사이의 absolute performance alignment를 측정한다. 값이 1이면 perfect performance consistency를 의미하고, 낮은 값은 두 setting 사이의 deviation이 더 큼을 의미한다.

**Table 14: Evaluation task별 PII-Single과 PII-Real의 Spearman rank correlation.**

| Task | Spearman's ρ | P-value |
|---|---:|---:|
| PII Detection | 0.9880 | < 0.001 |
| Query-Related Detection | 0.9982 | < 0.001 |
| Query-Unrelated Masking | 0.9982 | < 0.001 |

매우 높은 correlation coefficient는 model ranking이 synthetic dataset과 real-world dataset 사이에서 consistent하게 유지됨을 보여준다. 즉 PII-Bench는 authentic privacy scenario에서 relative model performance를 reliable하게 predict한다.

### F.5 Additional Results

Appendix의 additional table은 PII-multi dataset에서 different prompting strategy를 비교한다. Result는 multi-subject scenario에서 model이 subject association, entity relevance, masking coherence를 동시에 처리해야 하므로 performance가 더 낮아짐을 보여준다.

### F.6 Prompt Details

이 section은 experiment 전반에서 사용된 prompt를 제시한다. PII detection task에는 Figure 13의 template을 사용한다. Query-related PII detection을 위해 여섯 prompting strategy를 설계하고 evaluate한다. Figure 14는 Naive prompt, Figure 15는 Naive w/ Choice prompt, Figure 16은 Self-CoT prompt, Figure 17은 Auto-CoT prompt, Figure 18은 Self-Consistency prompt, Figure 19는 PS-CoT prompt를 보여준다.

## Appendix G. PII Annotation System

우리는 PII detection과 query-related detection capability의 systematic evaluation을 facilitate하기 위해 specialized web-based annotation platform을 개발했다. Platform은 two-stage annotation process를 구현하여 fundamental PII entity identification과 contextual relevance assessment를 모두 comprehensive하게 cover한다.

### G.1 PII Detection Interface

Figure 7에 보인 PII detection interface는 annotator가 user description 안의 PII entity를 identify하고 categorize할 수 있게 한다. 주요 기능은 다음과 같다.

- **Entity Detection:** Annotator는 user description에서 PII entity를 포함한 text span을 직접 highlight한다.
- **Type Classification:** 각 identified entity에는 PER, ORG, LOC 같은 specific PII type이 assigned된다.
- **Subject Association:** Multi-subject scenario에서 relationship clarity를 유지하기 위해 entity는 alphabetic identifier를 사용해 corresponding subject에 linked된다.
- **Span Verification:** Interface는 각 entity span의 start/end position을 표시하여 precise boundary detection을 보장한다.

### G.2 Query-Related PII Detection Interface

Figure 8은 recognition result 위에서 contextual relevance를 assess하는 query-related PII detection interface를 보여준다. Interface는 user description과 associated query를 함께 제시하여, annotator가 어떤 PII가 query를 answer하는 데 necessary한지 판단하게 한다. Annotator는 entity별 relevance를 mark하고, query-related PII와 query-unrelated PII를 구분한다. 이 design은 단순 PII detection을 넘어 query-aware privacy protection system의 핵심 능력을 evaluate할 수 있게 한다.
