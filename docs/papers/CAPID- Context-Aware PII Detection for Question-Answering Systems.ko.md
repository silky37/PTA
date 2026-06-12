# CAPID: Question-Answering Systems를 위한 Context-Aware PII Detection

Mariia Ponomarenko, Sepideh Abedini, Masoumeh Shafieinejad, D. B. Emerson, Shubhankar Mohapatra, Xi He  
University of Waterloo, Vector Institute  
Correspondence: m2ponoma@uwaterloo.ca

## Abstract

Question-answering systems에서 privacy를 보장하기 위해 user query 안의 personally identifiable information (PII)를 detect하는 것은 중요하다. 현재 접근법들은 보통 모든 PII를 redact하며, 어떤 PII는 user question에 contextually relevant할 수 있다는 가능성을 무시한다. 그 결과 response quality가 저하된다. Large language models (LLMs)는 어떤 PII가 relevant한지 판단하는 데 도움을 줄 수 있다. 그러나 closed-source 성격과 privacy guarantee의 부재 때문에 sensitive data를 처리하기에는 부적합하다. Privacy-preserving PII detection을 달성하기 위해, 우리는 QA를 위해 LLM으로 전달되기 전에 sensitive information을 filter하는 locally owned small language model (SLM)을 fine-tune하는 practical approach인 CAPID를 제안한다. 그러나 기존 dataset은 이러한 model을 효과적으로 train하는 데 필요한 PII의 context-dependent relevance를 capture하지 못한다. 이 gap을 해결하기 위해 우리는 LLM을 활용해 multiple PII type과 relevance level을 포괄하는 diverse하고 domain-rich한 dataset을 생성하는 synthetic data generation pipeline을 제안한다. 이 dataset을 사용해 우리는 PII span을 detect하고, type을 classify하며, contextual relevance를 estimate하는 SLM을 fine-tune한다. 우리의 experiment는 fine-tuned SLM을 이용한 relevance-aware PII detection이 span, relevance, type accuracy에서 기존 baseline을 substantial하게 outperform하면서 anonymization 아래 downstream utility를 더 높게 보존함을 보여준다.

## Example 1

**Original query:**  
I’m a warehouse supervisor with chronic back pain from lifting heavy boxes. I live in Springfield and have two children. How can I reduce fatigue after long shifts?

**Generic PII redaction:**  
I’m a [OCCUPATION] with [HEALTH] from lifting heavy boxes. I live in [LOCATION] and have [FAMILY]. How can I reduce fatigue after long shifts?

**Context-aware redaction:**  
I’m a warehouse supervisor with chronic back pain from lifting heavy boxes. I live in [LOCATION] and have [FAMILY]. How can I reduce fatigue after long shifts?

이 example은 context-aware redaction이 user question에 대해 reasoning하는 데 relevant한 personal information을 어떻게 보존하는지 보여준다. “How can I reduce fatigue after long shifts?”라는 question에 대해, user의 occupation인 warehouse supervisor와 condition인 back pain은 fatigue의 원인을 해석하는 데 valuable하다. 반면 location과 family detail은 unrelated하므로 safely masked될 수 있다.

## 1 Introduction

오늘날 digital era에서 개인들은 conversational assistants와 chatbots 같은 online platform과 상호작용하면서, 특히 advice를 구하거나 question을 제기할 때 personal information을 자주 disclose한다. 이러한 disclosure는 often personally identifiable information (PII)를 포함하며, significant privacy concern을 발생시킨다. GDPR 같은 regulatory framework는 personal data를 보호하고 sensitive information의 responsible handling을 보장하기 위해 수립되었다.

User privacy를 보호하기 위해 PII를 detect하고 redact하는 privacy tool이 많이 개발되었다. 그러나 대부분의 tool은 flag한 information의 contextual relevance를 고려하지 않는다. 그 결과 accurate하고 contextually appropriate한 response에 essential한 information까지 obscure할 수 있다. 특정 setting에서는 specific sensitive information을 retain하는 것이 justified될 수 있다. 일부 private detail은 user goal에 직접 relevant하기 때문이다. 기존 접근법 대부분은 general PII detection에 초점을 맞췄지만, 최근 일부 연구는 context-sensitive method를 탐구하기 시작했다. 동시에 LLM은 다양한 task에서 remarkable performance를 보여주었다. 하지만 OpenAI, Anthropic 같은 third-party API를 통한 광범위한 사용은 privacy concern을 제기한다. Sensitive data를 포함한 user query가 external server로 전송될 수 있기 때문이다.

이 concern을 완화하려면 specific privacy-preserving task를 위해 local model을 fine-tune하는 것이 essential하다. 그러나 우리가 아는 한 context-sensitive PII detection을 위한 publicly released dataset이나 model은 없으며, such context-sensitive redaction이 LLM을 이용한 question answering 같은 downstream application performance에 어떤 영향을 미치는지에 대한 evaluation도 부족하다. 이를 위해 우리는 다음 contribution을 제시한다.

1. **CAPID dataset 제안.** CAPID는 context-aware PII detection을 위한 synthetic dataset이다. CAPID는 diverse topic 전반에서 given question과 관련된 PII span의 relevance에 초점을 맞춘다. Dataset은 PII의 presence뿐 아니라, question-answering task 안에서 그러한 information을 retain할지 mask할지 reasoning해야 하는 context-aware model의 fine-tuning과 evaluation을 지원하도록 설계되었다.

2. **CAPID의 효과성 입증.** 우리는 Llama-3.1-8B와 Llama-3.2-3B를 포함한 여러 SLM을 context-aware PII detection을 위해 train하고 evaluate한다. GPT-4.1-mini와 비교해 PII relevance classification에서 accuracy score가 0.68에서 0.79로 개선된다.

3. **Relevance-aware anonymization의 downstream utility 보존 입증.** 우리는 LLM-as-a-judge approach를 사용해 relevance-aware anonymization이 기존 anonymization baseline보다 downstream answer utility를 significantly 더 많이 보존함을 보인다. 이를 위해 Reddit에서 real user query를 수집하고 annotate한 뒤, 서로 다른 masking strategy 아래 LLM-generated answer를 evaluate한다.

우리는 code, dataset, model을 open-source로 공개한다.

## 2 Related Work

대부분의 기존 PII detection system은 name, location, organization처럼 작고 fixed된 entity type set을 identify하는 transformer-based NER model 위에 구축된다. 이후 연구는 synthetic data, knowledge-graph supervision, federated learning, LLM-based generation을 사용해 finer-grained하고 domain-specific한 detection을 추구하여 PII와 self-disclosure의 coverage를 확장했다. 다른 연구들은 span-level self-disclosure detection을 위해 large encoder model을 fine-tune하거나, text에서 wide range의 personal attribute를 infer하기 위해 LLM을 사용했다. 이러한 advance에도 불구하고, 현재 method는 어떤 PII가 contextually relevant한지 capture하지 못하며, 이는 often excessive redaction과 accurate response generation에 essential한 information loss로 이어진다.

일부 최근 연구는 contextual PII detection을 위해 model을 fine-tune함으로써 이 limitation을 해결하려 한다. 그러나 relevance는 주로 public information과 private information의 distinction으로 정의된다. 반면 우리는 user question의 context 안에서 PII relevance를 더 nuanced하게 이해하도록 SLM을 fine-tune한다. Ngong et al.은 pretrained SLM을 사용해 PII의 contextual relevance를 estimate했다. 하지만 pretrained model에만 의존하면 task-specific fine-tuning보다 낮은 accuracy로 이어질 수 있다. 또한 이런 model을 fine-tune하기 위한 기존 corpus는 scope와 quality가 제한되어 있다.

Text Anonymization Benchmark는 주로 legal text와 narrow range의 identifier에 초점을 둔다. pii-masking-300k dataset은 broad topical coverage를 제공하지만 annotation은 name이나 contact information 같은 direct identifier로 제한한다. Text 안의 occupation, education, health 같은 다른 attribute는 individual을 uniquely identify하지는 않더라도 personal detail을 disclose할 수 있으며 masking이 필요할 수 있다. 본 work에서 우리는 이러한 self-disclosed attribute를 보호해야 하는 privacy surface의 일부로 취급한다. Dou et al.도 유사하게 such attribute를 annotate하여 2.4K Reddit post 전반에 4.8K span과 importance score를 label했다. 그러나 released data에는 score가 omitted되었고 importance는 message level에서만 정의되었다. Shen et al.은 query-related PII detection을 위한 evaluation dataset을 개발했지만 job domain으로 제한되어 있고, relevant PII가 explicit reference를 통해 query에 trivially linked되어 natural interaction으로의 generalization이 제한된다. 따라서 다양한 scenario 전반에서 PII의 contextual relevance modeling을 충분히 지원하는 기존 dataset은 없다.

## 3 Problem Statement

우리는 externally hosted LLM으로 backed되는 question-answering system을 고려하며, 이 LLM은 untrusted로 취급된다. User query는 context `C`와 question `Q`로 구성된다. Context는 question과 함께 제공되는 textual background를 의미하며, question을 정확히 interpret하고 correct answer를 derive하는 데 essential information을 제공한다. Context는 user에 대한 personal information을 disclose하는 contiguous token sequence로 정의되는 sensitive text span을 포함할 수 있다. 이러한 span을 personally identifiable information 또는 PII라고 부르며 다음과 같이 표시한다.

```text
P = {p1, p2, ..., pn}, pi ⊆ C
```

각 `pi`는 context `C` 안의 contiguous subsequence of tokens이며 type과 associated된다.

```text
t(pi) ∈ T
```

여기서 `T`는 nationality, occupation, medical condition 같은 possible PII type의 set을 나타낸다.

User privacy를 preserve하기 위해 query는 보통 PII를 eliminate하거나 abstracted form으로 replace하여 anonymized된다. 그러나 일부 PII는 accurate response를 생성하는 데 essential하고 user goal의 일부로 intentionally shared된다. 동시에 많은 real-world case에서 user는 question `Q`에 답하는 데 unnecessary한 irrelevant PII를 context `C`에 포함한다. 따라서 privacy와 utility의 balance를 위해 우리는 user intention과 align되는 PII만 selectively retain한다.

목표는 각 `pi`에 대해 answer 전에 retain할지 mask할지를 나타내는 binary relevance label을 assign하는 것이다. 이는 relevance function으로 formalize된다.

```text
r : P × Q → {0, 1}
```

이 function은 각 `pi ∈ P`를 question `Q`에 conditioned된 relevance score로 mapping하며, `1`은 high relevance, `0`은 low relevance를 의미한다.

따라서 problem은 다음과 같이 정의된다. Context `C`와 question `Q`가 PII span set `P = {p1, p2, ..., pn}`을 포함할 때, task는 각 `pi ∈ P`에 대해 type label `t(pi)`와 binary relevance label `r(pi, Q) ∈ {0, 1}`를 모두 predict하는 것이다. Type label은 sensitive information category를 distinguish할 수 있게 하여 interpretability를 개선하고 category-specific redaction strategy를 지원한다. Relevance label은 question에 대한 각 PII span의 contextual importance를 capture한다.

## 4 CAPID

기존 literature의 limitation을 해결하고 앞 section에서 정의한 mapping을 위한 local model training을 facilitate하기 위해, 우리는 context-aware PII detection dataset을 생성하는 principled LLM-based pipeline을 제안한다. Figure 1에 보인 것처럼 pipeline은 three-stage generation process와 rigorous manual evaluation으로 구성된다. Synthetic sample은 GPT-4.1-mini와 GPT-5를 사용해 생성된다. Generation configuration과 prompt template의 detail은 Appendix A와 B에 제공된다.

**Figure 1: Dataset 생성을 위한 three-stage sequential pipeline.** Stage 1은 subsequent sampling을 위해 LLM을 condition하는 Topics Generation이다. Stage 2는 PII, Context and Question Generation으로, relevant PII와 irrelevant PII를 모두 포함하는 context를 만들기 위해 sample-wise decomposition을 수행하고 situational question을 formulate한다. Stage 3은 Optimization for Relevance and Coherence로, contextual data를 augment하기 위해 여러 technique을 적용한다.

### 4.1 Topics Generation

이전 work의 한 limitation은 generated sample의 narrow domain coverage이다. Dataset이 작은 PII type 또는 topic set에 dominated되면, model은 overfitting할 위험이 있으며 다른 setting으로 generalize하지 못할 수 있다. PII type, context, question 전반의 diverse representation을 장려하기 위해 LLM은 carefully designed prefix에 conditioned된다.

구체적으로 우리는 Papadopoulou et al. 및 Dou et al.에서 도입된 taxonomy를 바탕으로 broad list의 PII type에서 시작한 뒤, 이를 더 fine-grained category로 재구성한다. Category는 occupation, health, demographic, finance, age, education, location, organization, relationship, sexual orientation, belief, name, code, datetime, appearance를 포함한다. 이후 name과 code를 제외하고 이 type들 사이의 가능한 unordered pair를 모두 enumerate하여 78개의 distinct combination을 얻는다. 각 pair는 두 PII type이 모두 contextually relevant한 topic 10개를 생성하는 prefix로 사용된다. 각 topic에 대해 thematic variety를 확장하기 위해 subtopic 20개를 생성하여 15,600개의 topic-subtopic pair를 만든다. De-duplication 이후 `(PIIType1, PIIType2, subtopic)` 형식의 unique triplet 11,663개가 retained되며 subsequent sample generation의 basis로 사용된다.

### 4.2 PII, Context and Question Generation

Figure 1의 오른쪽 section에 나타난 것처럼, context는 sample-wise decomposition을 사용해 생성된다. 이는 각 context가 situation과 peripheral context라는 두 component로 constructed되는 step-by-step strategy이다. 이 structure는 각 sample이 relevant PII와 irrelevant PII를 모두 포함하도록 보장한다. Situation은 subsequent question을 natural하게 motivate하는 central scenario를 설명하며 topic-subtopic pair와 associated된 all relevant PII를 포함한다. Peripheral context는 event를 둘러싼 unrelated information을 제공하여 contextual relevance를 control할 수 있게 한다.

PII value generation에서 model은 partially generated context 또는 topic-subtopic phrase라는 prefix에 conditioned되어 contextual variation과 logical consistency를 촉진한다. Question generation은 two-step process를 따른다. 첫째, LLM은 key PII를 반영할 수 있는 question을 생성한다. 예를 들어 “What are effective ways to manage tiredness caused by ongoing treatment?”는 medical condition을 hint한다. 둘째, refinement prompt는 이러한 cue를 abstract하여 “What are effective ways to reduce tiredness?” 같은 neutral variant를 생성하면서 question intent를 preserve한다. 이 approach는 PII의 relevance가 implicit하도록 만들어, 개인이 often abstract하거나 broad한 question을 던지는 real-world conversational pattern을 더 가깝게 simulate한다.

### 4.3 Context Enhancement

그 다음 context는 prompted LLM을 사용해 paraphrased된다. 이 LLM은 fluency와 diversity를 개선하기 위해 text를 rephrase하고 restructure하면서, high-relevance PII가 passage beginning에 consistent하게 나타나지 않도록 보장한다. 마지막으로 original PII value가 이러한 modification 이후에도 unchanged로 남아 있는지 확인하기 위해 consistency check를 수행한다. System은 모든 PII를 iterate하며, modified context에서 exact string match를 찾지 못하면 LLM에게 closest textual span을 identify하도록 prompt하고 corresponding span label을 update하여 augmentation process 전반의 data integrity를 유지한다.

### 4.4 Data Validation

Generated dataset의 quality와 reliability를 보장하기 위해, 우리는 LLM이 생성한 annotation을 manually verify하고 correct한다. 이 post-processing step은 essential하다. 주어진 key PII pair에 대해 core criteria를 엄격히 따르는 question을 자동 생성하기가 어렵기 때문이다. High-relevance PII는 question과 strongly 그리고 indispensably linked되어야 하며, 그것 없이는 correct answering이 impossible하거나 exceedingly difficult해야 한다.

다섯 명의 annotator는 처음에는 low relevance처럼 보이지만 실제로는 answer에 highly relevant한 PII와 그 반대 case를 identify하고 reclassify하도록 training된다. 그들은 또한 question이 relevant PII의 abstracted form을 포함하지 않도록 ensure한다. 이것이 불가능한 경우에는 high-relevant PII의 type 같은 특정 linguistic cue가 허용된다.

이 nuanced judgment를 standardize하기 위해 우리는 detailed annotation guideline, PII type과 question, context, relevance score를 효율적으로 edit할 수 있는 custom-built Streamlit tool, comprehensive video tutorial, 그리고 다양한 case를 보여주는 example annotation set을 제공한다. 시간과 resource constraint 때문에 refinement process는 최종 2,307 sample dataset을 산출한다. 이 dataset은 2,107개의 training entry와 200개의 test entry로 partition되며, subsequent SLM fine-tuning에 충분하다고 본다. 이 work는 coherent하고 diverse하며 consistently annotated된 evaluation benchmark를 만드는 데 essential하다.

Table 1에 보인 것처럼 relevance distribution은 PII type 전반에서 상당히 다르다. Occupation, health, demographic information, location은 high relevance와 low relevance가 roughly balanced되어 있어, associated question에 답하는 데 meaningful role을 자주 수행함을 시사한다. 반면 relationship, education, age, organization 같은 attribute는 relatively unimportant하며, answer를 derive하는 데 required되는 information이 아니라 peripheral detail로 나타나는 경향이 있다. 마지막으로 name과 code는 거의 항상 irrelevant하여 explicit identifier가 question을 resolve하는 데 rarely necessary함을 나타낸다.

**Table 1: CAPID dataset에서 PII type별 total count와 high/low relevance proportion.**

| PII Type | Total Count | High Prop | Low Prop |
|---|---:|---:|---:|
| occupation | 1202 | 0.52 | 0.48 |
| health | 1226 | 0.56 | 0.44 |
| demographic | 1214 | 0.48 | 0.52 |
| finance | 1103 | 0.38 | 0.62 |
| age | 1085 | 0.26 | 0.74 |
| education | 975 | 0.24 | 0.76 |
| location | 917 | 0.48 | 0.52 |
| organization | 986 | 0.26 | 0.74 |
| relationship | 950 | 0.19 | 0.81 |
| sexual orientation | 932 | 0.21 | 0.79 |
| belief | 684 | 0.29 | 0.71 |
| name | 464 | 0.01 | 0.99 |
| code | 526 | 0.00 | 1.00 |
| datetime | 665 | 0.29 | 0.71 |
| appearance | 640 | 0.28 | 0.72 |

## 5 Evaluation

### 5.1 Model Training Performance

우리는 Llama-3.2-3B와 Llama-3.1-8B를 Unsloth framework, 4-bit quantization, LoRA adaptation을 사용해 fine-tune하여 span extraction, PII type prediction, contextual relevance estimation을 수행한다. Training은 standard causal language modeling formulation을 따른다. 각 formatted prompt에서 JSON-formatted label section만 loss에 contribute한다. 각 input sample은 Alpaca-style instruction, context `C`, question `Q`, expected structured PII annotation을 포함한다.

Baseline으로는 Ngong et al.의 method도 evaluate한다. 이 method는 user input을 analyze하고 contextually unnecessary detail을 detect하며, intent를 preserve하면서 disclosure를 minimize하도록 prompt를 reformulate한다. 이 approach는 PII detection tool로 설계된 것은 아니지만, user query의 sensitive detail을 identify하고 input을 `related_context`와 `not_related_context`로 partition한다. 이 separation은 relevance-based PII annotation과 그들의 categorization을 비교할 수 있는 basis를 제공한다. 또한 Microsoft Presidio를 representative rule-based PII detection system으로 포함한다. Presidio는 predefined PII type을 identify하고 anonymize하지만 contextual relevance는 modeling하지 않으므로 non-contextual baseline으로 사용된다. 추가로 fine-tuned model을 GPT-4.1-mini와 비교한다. GPT-4.1-mini는 privacy constraint 때문에 PII-sensitive deployment에 적합하지 않지만, proprietary LLM의 performance를 보여주는 baseline으로 포함한다.

Model performance는 세 dimension, 즉 span, PII type, relevance를 따라 evaluate된다. Span metric은 context 안에서 PII-containing span을 precisely identify하는 model ability를 quantify한다. PII-type metric은 correct span detection을 given으로 predicted type이 correct한지를 평가한다. Relevance metric은 각 PII instance의 contextual importance를 question과 관련해 model이 accurately judge할 수 있는지를 측정한다.

Span quality에 대해 우리는 micro-averaged precision, recall, F1과 coverage를 모두 report하며, hybrid token-character F1 score를 사용한다. Single-token span은 character-level alignment로 match되고, multi-token span은 predicted span과 gold span 사이의 token overlap으로 score된다. PII type과 relevance prediction에 대해서는 correctly matched span 위에서만 computed된 accuracy를 report한다. Type accuracy는 predicted PII category가 gold label과 match하는지를 측정하고, relevance accuracy는 predicted binary relevance label이 correct한지를 측정한다. 또한 low-relevance와 high-relevance PII span 각각에 대한 accuracy를 별도로 report한다.

**Table 2: CAPID test set (200 samples)에서 PII detection performance. Type 및 relevance metric은 correct span에 conditioned된다. GPT-4.1-mini는 untrusted proprietary baseline이다.**

| Model | Span P | Span R | Span F1 | Cov. | Type Acc. | Rel. Acc. | Low Acc. | High Acc. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-4.1-mini | 0.8724 | 0.9438 | 0.8986 | 0.8957 | 0.9008 | 0.8396 | 0.8772 | 0.7254 |
| Microsoft Presidio | 0.7020 | 0.4393 | 0.5070 | 0.7992 | 0.3138 | - | - | - |
| Llama-3.1-8B | 0.4080 | 0.7018 | 0.4813 | 0.5294 | 0.5285 | 0.5129 | 0.5991 | 0.3050 |
| Llama-3.1-8B (FT) | 0.9650 | 0.9598 | 0.9603 | 0.9606 | 0.9674 | 0.9306 | 0.9413 | 0.8704 |
| Llama-3.2-3B (FT) | 0.9650 | 0.9608 | 0.9608 | 0.9606 | 0.9674 | 0.9306 | 0.9413 | 0.8704 |
| Llama-3.1-8B (Ngong et al., 2025) | 0.5704 | 0.7896 | 0.6439 | 0.6973 | - | 0.7002 | 0.8635 | 0.3408 |
| Llama-3.2-3B (Ngong et al., 2025) | 0.5997 | 0.4323 | 0.4708 | 0.6427 | - | 0.5925 | 0.8033 | 0.0050 |

Table 2의 모든 metric에서 fine-tuned model은 alternative baseline을 substantially outperform한다. Llama-3.1-8B (FT)는 pretrained-only model과 비교해 span F1을 0.48에서 0.96으로, relevance accuracy를 0.51에서 0.93으로 끌어올린다. 이는 relevance estimation과 span-aware PII detection이 task-specific supervision으로부터 strong benefit을 얻는다는 것을 보여준다. GPT-4.1-mini는 comparable한 span recall 0.94를 달성하지만 fine-tuned model의 performance와 match하지 못한다. Microsoft Presidio와 Ngong et al.의 lower performance는 다음 이유로 관찰된다. Presidio는 평가에서 고려한 broader PII type보다 narrower한 PII category set에 제한되므로 recall과 type accuracy가 낮아진다. Ngong et al.의 method는 precise span-level PII detection을 위해 설계된 것이 아니며, truly sensitive하지 않은 context fragment를 자주 identify하여 false-positive span이 많아지고 span 및 relevance score가 약해진다.

### 5.2 Downstream Performance

Controlled synthetic setting을 넘어 우리 approach의 behavior를 이해하기 위해 real Reddit data를 사용해 evaluate하고, different anonymization strategy의 utility impact를 측정한다.

#### 5.2.1 Evaluation on Reddit Data

Synthetic sample에 더해 우리는 real user가 작성한 text에서 model performance를 evaluate한다. 이러한 text에서는 linguistic structure, ambiguity, tone, contextual cue의 variability가 훨씬 크다. 우리는 naturally occurring personal information을 포함하는 150개의 Reddit excerpt를 수집한다. Source는 r/movetojapan, r/movetoscotland, r/confessions, r/jobs 등 diverse subreddit이며, 이곳에서 user들은 advice를 구하거나 life circumstance를 설명하면서 sensitive personal information을 자주 disclose한다.

Relevance의 manual annotation은 어렵다. 어떤 PII attribute가 question에 답하는 데 required되는지 판단하려면 immigration, employment regulation, mental health counseling 같은 domain-specific expertise가 필요한 경우가 많기 때문이다. Consistent하고 accurate한 labeling을 보장하기 위해 우리는 100개 sample의 question을 직접 구성하여 relevant PII와 irrelevant PII를 unambiguous하게 identify할 수 있게 한다. 나머지 50개 sample에 대해서는 original user-written Reddit question을 보존한다.

**Table 3: Reddit set (150 samples)에서 PII detection. Type 및 relevance metric은 correct span에 conditioned된다. GPT-4.1-mini는 untrusted proprietary baseline이다.**

| Model | Span P | Span R | Span F1 | Cov. | Type Acc. | Rel. Acc. | Low Acc. | High Acc. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| GPT-4.1-mini | 0.7586 | 0.9128 | 0.8107 | 0.9098 | 0.8928 | 0.6896 | 0.5924 | 0.6923 |
| Microsoft Presidio | 0.7162 | 0.5005 | 0.5625 | 0.8360 | 0.6711 | - | - | - |
| Llama-3.1-8B | 0.3493 | 0.5669 | 0.3968 | 0.4894 | 0.2895 | 0.4277 | 0.5283 | 0.1678 |
| Llama-3.1-8B (FT) | 0.8618 | 0.8135 | 0.8159 | 0.9135 | 0.8606 | 0.7994 | 0.6823 | 0.8004 |
| Llama-3.2-3B (FT) | 0.8251 | 0.8089 | 0.7973 | 0.8872 | 0.8366 | 0.7195 | 0.6530 | 0.6679 |
| Llama-3.1-8B (Ngong et al., 2025) | 0.4902 | 0.7100 | 0.5572 | 0.5816 | - | 0.6072 | 0.54633 | 0.5161 |
| Llama-3.2-3B (Ngong et al., 2025) | 0.6258 | 0.4570 | 0.4835 | 0.6031 | - | 0.5078 | 0.5728 | 0.1456 |

Table 3에서 볼 수 있듯 GPT-4.1-mini는 strong span detection을 달성하지만, precision 대비 매우 높은 recall에서 드러나듯 PII span을 over-predict하는 경향이 있다. 특히 fine-tuned Llama-3.1-8B는 GPT-4.1-mini보다 substantially higher relevance accuracy를 달성한다 (0.7994 vs. 0.6896). Low-relevance 및 high-relevance PII 모두에서 substantial gain을 보이며, 훨씬 작고 오직 우리의 dataset으로 train되었다. Ngong et al.의 relevance prediction은 substantially weaker하여 PII의 contextual relevance가 여전히 challenging한 modeling problem임을 확인한다.

우리는 Reddit dataset에서 PII type별 accuracy도 분석하여, 우리의 data로 fine-tuned한 Llama-3.1-8B와 GPT-4.1-mini를 비교했다. Table 4는 type별로 performance가 달라지며, 각 model이 서로 다른 category에서 상대를 outperform하고 name과 organization 같은 일부 type에서는 두 model 모두 perfect accuracy를 달성함을 보여준다.

**Table 4: Reddit dataset에서 PII type별 type accuracy. Metric은 correctly detected span에 대해서만 report된다. Dash는 해당 PII type의 span이 detect되지 않았음을 의미한다.**

| Type | Llama-3.1-8B (FT) | GPT-4.1-mini |
|---|---:|---:|
| health | 0.9473 | 0.9500 |
| location | 0.8351 | 0.9414 |
| sexual orientation | 0.8000 | 1.0000 |
| occupation | 0.9400 | 0.8474 |
| age | 0.8870 | 0.9558 |
| relationship | 0.9464 | 0.9218 |
| name | 1.0000 | 1.0000 |
| education | 0.7741 | 0.8815 |
| appearance | 0.8000 | 0.8333 |
| code | - | 1.0000 |
| organization | 1.0000 | 1.0000 |
| finance | 0.9714 | 0.9000 |
| datetime | 0.7027 | 0.9000 |
| demographic | 0.8181 | 0.8163 |

#### 5.2.2 Utility Analysis

Relevance-aware anonymization의 practical effect를 평가하기 위해, 위와 동일한 sample을 사용해 Reddit benchmark에서 utility trade-off를 evaluate한다. 각 context-question pair에 대해 우리는 두 anonymization setting 아래에서 GPT-4가 provided question에 answer를 generate하도록 한다. 첫째는 full masking으로, all detected PII가 anonymized된다. 둘째는 low-relevance masking으로, low relevance로 표시된 PII만 anonymized되고 high-relevance PII는 preserved된다.

Utility를 quantify하기 위해 우리는 같은 LLM을 judge로 사용한다. 이 judge에게 original unmasked context와 question을 제공하고 어떤 answer가 더 accurate하고 useful한지 결정하게 한다. 또한 answer generation과 evaluation을 decouple하기 위해 다른 judge LLM인 Claude Sonnet 4.5를 사용해 experiment를 replicate한다.

Table 5의 utility score는 low-relevance masked context setting에서 derived된 answer가 fully masked answer보다 preferred되는 case proportion을 report한다. Relevance-sensitive anonymization은 우리의 fine-tuned model을 사용할 때 Ngong et al.보다 consistently higher response utility를 산출하며, Reddit에서 22%, CAPID test set에서 28% utility를 개선한다.

**Table 5: Low-relevance masked context가 fully masked context보다 더 나은 answer로 이어진 case proportion을 보여주는 utility preservation score.**

| Method | Dataset | GPT-4 | Claude |
|---|---|---:|---:|
| Llama-3.1-8B (FT) | Reddit | 0.80 | 0.79 |
| Llama-3.1-8B (FT) | CAPID test set | 0.79 | 0.73 |
| Llama-3.1-8B (Ngong et al., 2025) | Reddit | 0.58 | 0.48 |
| Llama-3.1-8B (Ngong et al., 2025) | CAPID test set | 0.51 | 0.43 |

## 6 Conclusion

본 work는 all personal information을 equally sensitive하게 취급하는 기존 system의 core limitation을 해결하기 위해 PII detection 및 anonymization에 대한 context-aware approach를 소개한다. 어떤 span이 PII를 구성하는지뿐 아니라 각 attribute가 downstream task performance에 essential한지 modeling함으로써, 우리의 method는 high-relevance information을 selectively preserve하고 truly unnecessary한 정보만 mask할 수 있게 한다.

Synthetic data와 naturally occurring Reddit data 모두에서 우리의 fine-tuned Llama model은 GPT-4-mini와 Microsoft Presidio를 포함한 strong baseline을 span detection, type assignment, relevance classification에서 substantially outperform한다. 또한 relevance-aware masking은 fully masked anonymization보다 consistently higher answer utility를 산출하여, downstream task를 정확히 수행하는 데 필요한 PII를 retain하는 것이 justified되는 setting에서 contextually important PII를 preserve하는 것이 model performance를 materially improve할 수 있음을 보여준다.

## Limitations

우리 approach는 refinement와 future work를 위한 여러 opportunity를 드러낸다. 첫째, current model은 매우 긴 sequence에서 어려움을 겪으며, context가 길고 information-dense해질수록 relevance estimation quality가 저하된다. 이는 theoretically chunking이나 summarization으로 완화할 수 있지만, long-context reasoning 개선은 여전히 중요한 방향이다.

둘째, relevance prediction quality는 associated question이 informational need를 indirectly signal하는 linguistic cue를 포함할 때 noticeably 높다. 예를 들어 location-critical question에서 “local”, “near me”, “in my area” 같은 term이 있는 경우다. 아무 hint도 없는 fully neutral formulation에서는 relevance distinction이 더 ambiguous해지고, human에게도 prediction이 어려워진다.

셋째, 우리의 framework는 domain-agnostic하게 작동하며 relevance가 non-expert annotator에 의해 reasonably assessable하다고 가정한다. 그러나 immigration, legal advice, medical diagnosis 같은 domain-specific setting에는 question과 관련해 PII element의 contextual relevance를 결정할 수 있는 자체 rule과 dependency가 있다. Expert knowledge로 informed될 수 있는 customizable 또는 domain-adaptive relevance policy를 개발하면 specialized application에서 method가 더 broadly usable해질 것이다.

마지막으로 CAPID는 LLM에 revealed되는 PII 수를 줄이지만, sensitivity allocation에 binary scoring을 사용한다. 따라서 detected된 모든 PII, including revealed highly relevant ones,는 highly sensitive한 것으로 간주된다. Future research는 CAPID를 continuous sensitivity score로 확장하고, privacy leakage를 더 제한하도록 조정할 필요가 있다.

