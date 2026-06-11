# GLiNER: Bidirectional Transformer를 사용하는 Named Entity Recognition용 Generalist Model

Urchade Zaratiana, Nadi Tomeh, Pierre Holat, Thierry Charnois  
FI Group; LIPN, CNRS UMR 7030, France  
https://github.com/urchade/GLiNER

## Abstract

Named Entity Recognition (NER)은 다양한 Natural Language Processing (NLP) application에서 필수적이다. 전통적인 NER model은 효과적이지만, predefined entity type의 집합으로 제한된다. 반대로 Large Language Models (LLMs)는 natural language instruction을 통해 임의의 entity를 extract할 수 있으므로 더 큰 flexibility를 제공한다. 그러나 특히 ChatGPT처럼 API를 통해 접근하는 model의 경우, 그 size와 cost 때문에 resource-limited scenario에서는 실용적이지 않다. 본 논문에서 우리는 어떤 type의 entity도 identify하도록 training된 compact NER model을 소개한다. Bidirectional transformer encoder를 활용함으로써, 우리의 model인 GLiNER는 parallel entity extraction을 가능하게 하며, 이는 LLM의 느린 sequential token generation에 비해 장점이다. 포괄적인 testing을 통해 GLiNER는 여러 NER benchmark의 zero-shot evaluation에서 ChatGPT와 fine-tuned LLMs를 모두 능가하는 strong performance를 보인다.

## 1 Introduction

Named Entity Recognition은 knowledge graph를 구축하는 것과 같은 여러 real-world application에서 중요한 역할을 한다 (Ye et al., 2022; Zaratiana et al., 2024). 전통적인 NER model은 predefined entity type 집합으로 제한된다. Entity type의 수를 확장하는 것은 많은 application에 유익할 수 있지만, data labeling과 model retraining을 요구할 수 있으며, 이는 비용이 많이 들고 시간이 오래 걸릴 수 있다. GPT-3 (Brown et al., 2020)와 같은 large language models (LLMs)의 등장은 natural language instruction만으로 어떤 entity type이든 extract할 수 있게 하면서 Open NER의 새로운 시대를 열었다. 그러나 강력한 LLM은 일반적으로 수십억 parameter로 구성되어 있어 상당한 computing resource를 필요로 한다. 일부 LLM은 API를 통해 접근할 수 있지만 (OpenAI, 2023), 이를 scale 있게 사용하는 것은 높은 cost를 발생시킬 수 있다.

Cost에 대한 고려에도 불구하고, 연구자들은 최근 NER를 위해 LLaMa (Touvron et al., 2023) 같은 open-source language model을 fine-tuning하는 방법을 탐구해 왔다. 예를 들어 Wang et al. (2023)은 기존 information extraction (IE) dataset 위에서 fine-tuned된 FlanT5-11B model (Raffel et al., 2019; Chung et al., 2022)인 InstructUIE를 소개했으며, zero-shot setting에서 높은 performance를 달성했다. Sainz et al. (2023)은 detailed annotation guideline을 사용하여 CodeLLaMa (Rozière et al., 2023)를 fine-tuning하는 방식으로 작동하는 InstructUIE의 확장인 GoLLIE를 제안했고, 유의미한 performance improvement를 얻었다. Zhou et al. (2023)의 또 다른 최근 제안인 UniversalNER는 standard NER dataset에 의존하는 대신 ChatGPT로 annotation한 다양한 domain의 dataset을 사용해 LLM을 fine-tuning하는 것이다. 주목할 만하게도, 그들의 접근법은 zero-shot setting에서 평가될 때 ChatGPT의 원래 capability를 재현할 뿐만 아니라 넘어선다.

**Figure 1: Open type NER를 위한 GLiNER.** GLiNER는 bidirectional transformer encoder (BERT-like)를 사용하여 어떤 entity type이든 identify할 수 있다. 이는 predefined entity로 제한되는 전통적인 NER model과, flexibility는 있지만 resource-constrained scenario에서는 costly하고 large한 Large Language Models (LLMs)에 대한 practical alternative를 제공한다. GLiNER는 pip를 통해 쉽게 설치할 수 있고 pretrained model은 HuggingFace에 host되어 있어 accessibility를 보장한다. 더 나아가 CPU에서 효율적으로 실행될 수 있으므로, 제한된 computing power를 가진 environment에 특히 적합하다.

이러한 접근법들이 remarkable result를 달성했지만, 저자들이 해결하고자 하는 몇 가지 limitation도 함께 지닌다. 이들은 autoregressive language model을 사용하며, sequential generation 때문에 느릴 수 있다. 또한 이러한 model은 수십억 parameter를 가지므로 compute-limited scenario에서 deployment가 제한된다.

본 논문에서 우리는 위에서 언급한 문제를 해결하는 model을 제안한다. Large autoregressive model에 의존하는 대신, BERT (Devlin et al., 2019)나 DeBERTa (He et al., 2021) 같은 더 작고 compute-efficient한 Bidirectional Language Models (BiLM)을 사용한다. 우리의 model의 core concept는 Open NER task를 generation task로 보는 대신, latent space에서 entity type embedding을 textual span representation에 matching하는 문제로 다루는 것이다. 이 접근법은 autoregressive model의 scalability issue를 자연스럽게 해결하고 bidirectional context processing을 가능하게 하며, 이는 더 rich한 representation을 가능하게 한다. 여러 domain의 text와 수천 개 entity type으로 구성된 Zhou et al. (2023)의 Pile-NER dataset에서 training될 때, 우리의 model은 인상적인 zero-shot performance를 보인다. 더 구체적으로, fine-tuning 없이 다양한 NER dataset에서 ChatGPT와 fine-tuned LLMs를 모두 능가한다 (Table 1). 우리의 model의 robustness는 training data에 포함되지 않은 language를 처리할 수 있는 capability에서 특히 두드러진다. 특히 Table 3에 자세히 보인 것처럼, 이러한 language 10개 중 8개에서 ChatGPT를 능가한다.

## 2 Method

이 section은 Bidirectional Language Models를 사용하여 어떤 type의 entity든 extract하도록 training된 우리의 model GLiNER를 제시한다. 우리의 model은 세 가지 main component를 가진다. i) pretrained textual encoder (BERT 같은 BiLM), ii) token embedding으로부터 span embedding을 compute하는 span representation module, iii) model이 extract하려는 entity embedding을 compute하는 entity representation module이다. 목표는 entity embedding과 span embedding을 동일한 latent space에 두어 compatibility, 즉 matching degree를 평가하는 것이다. Model의 전체 architecture는 Figure 2에 묘사되어 있다.

**Figure 2: Model architecture.** GLiNER는 BiLM을 사용하며 entity type prompt와 sentence/text를 input으로 받는다. 각 entity는 learned token `[ENT]`로 분리된다. BiLM은 각 token의 representation을 output한다. Entity embedding은 FeedForward Network로 전달되고, input word representation은 span representation layer로 전달되어 각 span의 embedding을 compute한다. 마지막으로 entity representation과 span representation 사이의 matching score를 dot product와 sigmoid activation을 사용해 compute한다. 예를 들어 figure에서 `"Alain Farley"`에 해당하는 span representation `(0, 1)`은 `"Person"`의 entity embedding과 높은 matching score를 가진다.

### 2.1 Architecture

**Input format**  
우리 model의 input은 natural language로 표현된 entity type과 entity를 extract할 input text를 결합한 unified sequence로 구성된다. Input format은 다음과 같다.

```text
[ENT] t0 [ENT] t1 ... [ENT] tM-1 [SEP] x0 x1 ... xN-1
```

`[ENT]` token은 각 entity type 앞에 배치되는 special token을 나타내며, `[SEP]` token은 entity type sequence와 input text를 분리하는 delimiter로 기능한다. 이 token들은 training 시작 시 random하게 initialize된다.

**Token representation**  
Token encoder는 input을 처리하여 모든 token, 즉 entity type과 input text 사이의 interaction을 compute하고 contextualized representation을 생성한다. `p = {pi}M-1_0 ∈ R^{M×D}`가 모든 entity type을 represent하는 `[ENT]` token에 대한 encoder output이라고 하자. 마찬가지로 `h = {hi}N-1_0 ∈ R^{N×D}`는 input text의 각 word representation을 나타낸다. 여러 subword로 tokenized된 word의 경우, NER literature에서 standard choice인 첫 번째 subword의 representation을 사용한다.

**Entity and Span Representation**  
우리 model에서는 entity type과 span embedding을 unified latent space에 encode하는 것을 목표로 한다. Entity representation은 initial representation `p`를 two-layer feedforward network로 refine하여 compute되고, 그 결과 `q = {qi}M-1_0 ∈ R^{M×D}`가 된다. Input text에서 position `i`에서 시작해 position `j`에서 끝나는 span의 representation `Sij ∈ R^D`는 다음과 같이 compute된다.

```text
Sij = FFN(hi ⊗ hj)       (1)
```

여기서 `FFN`은 two-layer feedforward network를 의미하고, `⊗`는 concatenation operation을 나타낸다. 또한 input text size에 대해 linear complexity를 유지하면서 recall을 해치지 않기 위해 span length에 upper bound (`K=12`)를 둔다.

**Entity Type and Span Matching**  
Span `(i, j)`가 entity type `t`에 해당하는지를 평가하기 위해, 다음 matching score를 계산한다.

```text
ϕ(i, j, t) = σ(Sij^T qt) ∈ R       (2)
```

이 equation에서 `σ`는 sigmoid activation function을 나타낸다. Binary cross-entropy loss로 training하기 때문에 (다음 section 2.2 참조), `ϕ(i, j, t)`는 span `(i, j)`가 type `t`일 probability로 해석될 수 있다.

### 2.2 Training

Training 중 우리의 objective는 correct span-type pair, 즉 positive pair의 matching score를 높이고 incorrect pair, 즉 negative pair의 matching score를 낮추도록 model parameter를 optimize하는 것이다. Span `(i, j)`가 entity type `t`와 paired될 때, training data에서 그 span이 type `t`로 labeled되어 있으면 positive pair (`s ∈ P`)를 형성한다. 그렇지 않으면 negative pair (`s ∈ N`)이다. Span `S`와 entity type `T`로 구성된 개별 example에 대한 training loss는 다음과 같이 정의된다.

```text
LBCE = - Σ_{s∈S×T} [ I{s∈P} log ϕ(s) + I{s∈N} log(1 - ϕ(s)) ]       (3)
```

Variable `s`는 span/entity type pair를 나타내고, `I`는 specified condition이 true일 때 1, 그렇지 않을 때 0을 반환하는 indicator function이다. 이 loss function은 binary cross-entropy에 해당한다.

### 2.3 Decoding algorithm

Decoding phase에서는 task/dataset specific constraint를 보장하기 위해 matching score에 기반하여 entity span을 선택하는 greedy span selection을 사용한다. 이 strategy는 각 sentence에 독립적으로 적용된다. Matching score `ϕ(i, j, c) > 0.5`인 span `(i, j)`만 selection 대상으로 고려된다.

**Flat NER:** Algorithm은 가장 높은 score의 non-overlapping span을 선택하고, 모든 span이 evaluation될 때까지 이 process를 계속한다.

**Nested NER:** Flat NER와 유사하지만, partial overlap은 여전히 피하면서 다른 entity 안에 fully nested된 span의 selection을 허용한다.

**Algorithm Efficiency:** Decoding은 span을 위한 priority queue를 사용해 implement되며, candidate span 수를 `n`이라고 할 때 `O(n log n)` complexity를 보장한다. Empirically, `n`의 size는 보통 input sequence length보다 작다 (Zaratiana et al., 2023).

## 3 Experimental Setting

### 3.1 Training data

우리의 objective는 서로 다른 textual domain 전반에서 어떤 entity type이든 정확하게 identify할 수 있는 versatile NER model을 구축하는 것이다. 이를 달성하려면 training dataset이 다양한 domain의 다양한 entity type을 포함하는 것이 필수적이다. 이를 위해 우리는 Zhou et al. (2023)이 release한 Pile-NER dataset을 사용한다. 이 dataset은 large language model pretraining에 흔히 사용되는 Pile corpus (Gao et al., 2020)에서 파생되며, 다양한 source의 text로 구성된다. 더 구체적으로, dataset을 구축하기 위해 Zhou et al. (2023)은 Pile data에서 50,000개의 text를 sample하고 ChatGPT를 사용해 associated entity type을 extract했다. 특히 그들은 LLM에 entity type을 specify하지 않았으며, 다양한 range의 entity type을 extract하는 것을 목표로 했다. 그들은 Figure 3에 제시된 prompting approach를 사용했다.

**Figure 3: Entity extraction을 위해 ChatGPT에 prompt하기.** 이 prompt는 Zhou et al. (2023)이 Pile-NER dataset을 구축하기 위해 사용했다.

```text
System Message: You are a helpful information extraction system.
Prompt: Given a passage, your task is to extract all entities and identify their entity types.
The output should be in a list of tuples of the following format:
[("entity 1", "type of entity 1"), ...]
Passage: {input_passage}
```

마지막으로 bad output을 filtering한 뒤, 그들의 dataset은 총 240k entity span과 13k distinct entity type을 포함하는 44,889 passage가 된다.

### 3.2 Hyperparameters

우리 model GLiNER는 이전 section에서 설명한 Pile-NER dataset으로 training된다. Backbone으로는 proven empirical performance 때문에 deberta-v3 (He et al., 2021)를 사용한다. 모든 non-pretrained layer는 width dimension 768과 dropout rate 0.4를 가진다. Training process와 관련해서는 AdamW optimizer (Loshchilov and Hutter, 2017)를 사용하고, pretrained layer (transformer backbone)에 대해 base learning rate `1e-5`, non-pretrained layer (FFN layer와 span representation)에 대해 `5e-5`를 설정한다. Model은 최대 30k step 동안 training했고, 10% warmup phase로 시작한 뒤 cosine scheduler를 사용한 decay phase가 이어진다. Pile-NER dataset은 본래 positive entity, 즉 sentence에 존재하는 entity만 포함한다. 우리는 training 중 negative entity type을 포함하는 것이 유용하다는 것을 발견했다. 이는 같은 batch의 다른 example에서 random entity를 sampling함으로써 달성된다. 추가로, regularization의 한 형태로 Sainz et al. (2023)에 설명된 strategy, 즉 entity order shuffling과 random entity dropping을 따른다. 또한 training 중 sentence당 entity type 수를 25개로 제한한다. 우리의 larger variant인 GLiNER-L은 80 GB memory의 A100 GPU에서 training하는 데 5시간이 걸린다.

### 3.3 Baselines

Evaluation에서 우리는 GLiNER를 Open NER를 위해 설계된 여러 recent model과 비교한다. 먼저 Ye et al. (2023)의 prompting을 활용하는 ChatGPT 및 Vicuna (Chiang et al., 2023) 같은 chat model을 검토하며, 그 결과는 Zhou et al. (2023)에 보고된 대로 제시한다. 또한 NER를 위해 fine-tuned된 세 recent Large Language Models (LLMs)와 비교한다. InstructUIE (Wang et al., 2023)는 FlanT5 11B model에 기반하며 다양한 NER dataset에서 fine-tuned되었다. UniNER (Zhou et al., 2023)는 ChatGPT가 생성한 dataset으로 fine-tuned된 LLaMa model을 사용한다. GoLLIE (Sainz et al., 2023)는 unseen IE task에서 enhanced performance를 위해 detailed annotation guideline을 따르도록 fine-tuned되었고, CodeLLama를 base model로 사용한다. 마지막으로, size가 우리와 유사하지만 다른 architecture를 특징으로 하는 USM (Lou et al., 2023)도 비교에 포함한다.

### 3.4 Evaluation

**Datasets**  
우리는 이전 work (Wang et al., 2023; Zhou et al., 2023)를 따라 common NER benchmark에서 zero-shot, 즉 target dataset에서 fine-tuning하지 않는 setting으로 model을 주로 evaluate한다. 첫 번째는 CrossNER (Liu et al., 2020)와 MIT (Liu et al., 2013)의 7개 diverse NER dataset으로 구성된 OOD NER Benchmark (Table 1)이다. 이 benchmark는 일반적으로 NER model의 out-of-domain generalization capability를 evaluate하는 데 사용된다. 두 번째 benchmark는 biomedical, news article, tweet 등 광범위한 domain의 20개 NER dataset (Table 2)으로 구성된다. 이 dataset들은 supervised NER model training에 흔히 사용된다. 추가적으로 더 깊은 조사를 위해 multilingual NER dataset (Table 3)에서도 model을 evaluate한다. 이를 위해 여러 domain에 걸쳐 11개 language의 data를 포함하는 최근 release된 MultiCoNER (Multilingual Complex NER) (Malmasi et al., 2022)를 사용한다.

**Metric**  
우리는 standard NER evaluation methodology를 채택하여 predicted entity와 reference entity 사이의 exact match, 즉 span boundary와 span type을 기준으로 F1-score를 계산한다.

## 4 Results

### 4.1 Zero-shot on English datasets

이 section에서는 Pile-NER dataset에서만 training하고 target dataset에서 추가 fine-tuning하지 않는 zero-shot context에서 우리 model의 performance를 논의한다.

**Table 1: Out-of-Domain NER Benchmark에서의 Zero-Shot Score.** 다양한 deberta-v3 (He et al., 2021) model size를 사용하는 GLiNER의 performance를 보고한다. Vicuna, ChatGPT, UniNER의 결과는 Zhou et al. (2023)에서, USM과 InstructUIE는 Wang et al. (2023)에서, GoLLIE는 Sainz et al. (2023)에서 가져왔다.

| Model | Params | Movie | Restaurant | AI | Literature | Music | Politics | Science | Average |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Vicuna-7B | 7B | 6.0 | 5.3 | 12.8 | 16.1 | 17.0 | 20.5 | 13.0 | 13.0 |
| Vicuna-13B | 13B | 0.9 | 0.4 | 22.7 | 22.7 | 26.6 | 27.0 | 22.0 | 17.5 |
| USM | 0.3B | 37.7 | 17.7 | 28.2 | 56.0 | 44.9 | 36.1 | 44.0 | 37.8 |
| ChatGPT | - | 5.3 | 32.8 | 52.4 | 39.8 | 66.6 | 68.5 | 67.0 | 47.5 |
| InstructUIE | 11B | 63.0 | 21.0 | 49.0 | 47.2 | 53.2 | 48.1 | 49.2 | 47.2 |
| UniNER-7B | 7B | 42.4 | 31.7 | 53.6 | 59.3 | 67.0 | 60.9 | 61.1 | 53.7 |
| UniNER-13B | 13B | 48.7 | 36.2 | 54.2 | 60.9 | 64.5 | 61.4 | 63.5 | 55.6 |
| GoLLIE | 7B | 63.0 | 43.4 | 59.1 | 62.7 | 67.8 | 57.2 | 55.5 | 58.0 |
| GLiNER-S | 50M | 46.9 | 33.3 | 50.7 | 60.0 | 60.9 | 61.5 | 55.6 | 52.7 |
| GLiNER-M | 90M | 42.9 | 37.3 | 51.8 | 59.7 | 69.4 | 68.6 | 58.1 | 55.4 |
| GLiNER-L | 0.3B | 57.2 | 42.9 | 57.2 | 64.4 | 69.6 | 72.6 | 62.6 | 60.9 |

**OOD NER Benchmark**  
먼저 Table 1에 보고된 OOD benchmark에서 우리 model을 evaluate한다. 우리는 small, medium, large의 세 가지 model size를 baseline과 비교한다. 결과는 size와 무관하게 우리 model의 인상적인 capability를 보여준다. 예를 들어, 50M parameter만 가진 우리의 smallest model조차 ChatGPT와 Vicuna 같은 general-purpose model을 능가한다. 또한 NER task를 위해 instruction-tuned된 11B InstructUIE보다도 더 나은 performance를 보인다. 더 나아가 GLiNER와 동일한 training data를 사용한 UniNER와 비교할 때, medium-sized model (90M)은 UniNER-13B와 comparable한 result를 달성한다. 둘 다 약 55 F1이지만, GLiNER-M은 140배 더 작다. 한편 우리의 largest variant는 평균 5 point margin으로 일관되게 UniNER를 능가한다. LLM 중 가장 높은 성능을 보이는 우리의 best competitor GoLLIE는 대부분의 GLiNER model보다 좋은 performance를 달성하지만, GLiNER-L보다는 여전히 덜 효과적이다. 우리와 comparable한 parameter 수를 가진 USM과 비교할 때도, 우리 model은 훨씬 superior한 performance를 보여 architecture의 superiority를 보인다.

**Table 2: 20개 NER dataset에서의 zero-shot performance.** ChatGPT와 UniNER의 결과는 Zhou et al. (2023)에서 보고된 것이다.

| Dataset | ChatGPT | UniNER-7B | GLiNER-L |
|---|---:|---:|---:|
| ACE05 | 26.6 | 36.9 | 27.3 |
| AnatEM | 30.7 | 25.1 | 33.3 |
| bc2gm | 40.2 | 46.2 | 47.9 |
| bc4chemd | 35.5 | 47.9 | 43.1 |
| bc5cdr | 52.4 | 68.0 | 66.4 |
| Broad Twitter | 61.8 | 67.9 | 61.2 |
| CoNLL03 | 52.5 | 72.2 | 64.6 |
| FabNER | 15.3 | 24.8 | 23.6 |
| FindVehicle | 10.5 | 22.2 | 41.9 |
| GENIA | 41.6 | 54.1 | 55.5 |
| HarveyNER | 11.6 | 18.2 | 22.7 |
| MIT Movie | 5.3 | 42.4 | 57.2 |
| MIT Restaurant | 32.8 | 31.7 | 42.9 |
| MultiNERD | 58.1 | 59.3 | 59.7 |
| ncbi | 42.1 | 60.4 | 61.9 |
| OntoNotes | 29.7 | 27.8 | 32.2 |
| PolyglotNER | 33.6 | 41.8 | 42.9 |
| TweetNER7 | 40.1 | 42.7 | 41.4 |
| WikiANN | 52.0 | 55.4 | 58.9 |
| WikiNeural | 57.7 | 69.2 | 71.8 |
| Average | 36.5 | 45.7 | 47.8 |

**20 NER Benchmark**  
Table 2는 20개의 diverse NER dataset에서 ChatGPT 및 UniNER와 비교한 결과를 제시한다. 먼저 OOD benchmark와 유사하게, ChatGPT는 NER를 위해 fine-tuned된 model에 비해 상당히 뒤처진다. 더 나아가 GLiNER는 이 dataset들 중 13개에서 가장 높은 performance를 달성하며, 평균 2 point 차이로 UniNER를 넘어선다. 이러한 superior performance는 광범위한 domain 전반에서 GLiNER의 robustness와 adaptability를 강조한다. 그러나 주목할 만한 observation은 GLiNER가 tweet-based NER dataset에서는 UniNER보다 낮은 성능을 보인다는 것이다. 이는 social media content에서 전형적인 informal, colloquial, noisy data를 처리하는 GLiNER의 ability에서 개선 여지가 있음을 보여준다.

### 4.2 Zero-Shot Multilingual Evaluation

이 section에서는 generalizability를 평가하기 위해 unseen language의 zero-shot context에서 우리 model의 performance를 evaluate한다. 이 evaluation은 MultiCONER (Malmasi et al., 2022)를 사용하며, 결과는 Table 3에 자세히 나와 있다. 우리 model GLiNER는 두 variant로 제시된다. En은 backbone으로 `deberta-v3-large`를 사용하고, Multi는 multilingual version of deberta-v3 (`mdeberta-v3`)를 사용한다. 두 version 모두 Pile-NER dataset에서 fine-tuned되었다. 비교를 위해 ChatGPT와 supervised baseline의 결과를 보고한다. 후자는 각 dataset의 training set에서 별도 model로 fine-tuned된 것이다.

**Table 3: Different Language에서의 Zero-Shot Score.** Baseline `Sup.`은 Malmasi et al. (2022)에 보고된 것처럼 각 language의 training set에서 별도로 fine-tuned된 XLM-R model이다. ChatGPT evaluation은 Lai et al. (2023)에서 가져왔다. GLiNER-En은 deberta-v3-large를, Multi는 mdeberta-v3-base를 사용한다.

| Language | Sup. | ChatGPT | GLiNER En | GLiNER Multi |
|---|---:|---:|---:|---:|
| German | 64.6 | 37.1 | 35.6 | 39.5 |
| English | 62.7 | 37.2 | 42.4 | 41.7 |
| Spanish | 58.7 | 34.7 | 38.7 | 42.1 |
| Dutch | 62.6 | 35.7 | 35.6 | 38.9 |
| Bengali | 39.7 | 23.3 | 0.89 | 25.9 |
| Persian | 52.3 | 25.9 | 14.9 | 30.2 |
| Hindi | 47.8 | 27.3 | 11.3 | 27.8 |
| Korean | 55.8 | 30.0 | 20.5 | 28.7 |
| Russian | 59.7 | 27.4 | 30.3 | 33.3 |
| Turkish | 46.8 | 31.9 | 22.0 | 30.0 |
| Chinese | 53.1 | 18.8 | 6.59 | 24.3 |
| Average | 54.9 | 29.9 | 23.6 | 32.9 |

**Results**  
예상대로 supervised baseline은 zero-shot model을 크게 능가하며 superior performance를 보였다. 주목할 만하게, 이러한 model 중 GLiNER-Multi가 가장 promising한 result를 보였고, 대부분의 language에서 ChatGPT를 넘어섰다. Fine-tuning dataset인 Pile-NER가 오직 English example로만 구성된다는 점을 고려하면 이는 특히 주목할 만하다. GLiNER-En은 평균적으로 ChatGPT보다 낮은 성능을 보였지만, Spanish와 German처럼 Latin script를 사용하는 language에서는 competitive하거나 때로는 superior한 performance를 보였다. 그러나 non-Latin language에서는 effectiveness가 상당히 낮았고, Bengali에서는 0.89 F1 score만 달성하는 marked underperformance를 보였다.

### 4.3 In-domain Supervised tuning

이 section에서는 이 setup에서 LLM과 비교하기 위해 20개 NER dataset에서 우리 model의 in-domain supervised fine-tuning을 수행한다. 구체적으로 우리 model을 역시 fine-tuned된 InstructUIE와 UniNER와 비교한다. 주요 차이는 UniNER가 fine-tuning 전에 Pile-NER dataset에서 pre-trained되었다는 점이다.

**Training Setup**  
Supervised setting에서는 main experiment와 동일한 experimental setup, 즉 deberta-v3 large를 사용한다. Training data와 관련해서는 InstructUIE의 approach를 따른다. 20 NER benchmark의 각 dataset에서 10,000개의 data point를 random sampling한다. Dataset이 10,000 sample을 포함하지 않는 경우에는 사용 가능한 모든 data를 포함한다. 우리는 model의 두 variant를 implement한다. 첫 번째는 Pile-NER dataset에서 pretrained된 zero-shot model로부터 weight를 initialize한다. 두 번째 variant는 InstructUIE와 동일하게 Pile-NER dataset 없이 training된다.

**Table 4: In-domain Supervised fine-tuning.** 모든 model은 benchmark의 모든 training data mix에서 fine-tuned된다. `w/`는 model이 fine-tuning 전에 Pile-NER dataset에서 training되었음을 나타낸다.

| Dataset | InstructUIE | UniNER-7B w/ | GLiNER-L w/ | GLiNER-L w/o |
|---|---:|---:|---:|---:|
| ACE05 | 79.9 | 86.7 | 82.8 | 81.3 |
| AnatEM | 88.5 | 88.5 | 88.9 | 88.4 |
| bc2gm | 80.7 | 82.4 | 83.7 | 82.0 |
| bc4chemd | 87.6 | 89.2 | 87.9 | 86.7 |
| bc5cdr | 89.0 | 89.3 | 88.7 | 88.7 |
| Broad Twitter | 80.3 | 81.2 | 82.5 | 82.7 |
| CoNLL03 | 91.5 | 93.3 | 92.6 | 92.5 |
| FabNER | 78.4 | 81.9 | 77.8 | 74.8 |
| FindVehicle | 87.6 | 98.3 | 95.7 | 95.2 |
| GENIA | 75.7 | 77.5 | 78.9 | 77.4 |
| HarveyNER | 74.7 | 74.2 | 68.6 | 67.4 |
| MIT Movie | 89.6 | 90.2 | 87.9 | 87.5 |
| MIT Restaurant | 82.6 | 82.3 | 83.6 | 83.3 |
| MultiNERD | 90.3 | 93.7 | 93.8 | 93.3 |
| ncbi | 86.2 | 87.0 | 87.8 | 87.1 |
| OntoNotes | 88.6 | 89.9 | 89.0 | 88.1 |
| PolyglotNER | 53.3 | 65.7 | 61.5 | 60.6 |
| TweetNER7 | 65.9 | 65.8 | 51.4 | 50.3 |
| WikiANN | 64.5 | 84.9 | 83.7 | 82.8 |
| WikiNeural | 88.3 | 93.3 | 91.3 | 91.4 |
| Average | 81.2 | 84.8 | 82.9 | 82.1 |

**Result**  
먼저 in-domain fine-tuning에서 Pile-NER로 pretrained된 GLiNER model이 non-pretrained variant보다 약간 더 좋은 result를 달성하며, 평균 차이는 0.8이다. 또한 pretrained GLiNER model은 같은 dataset에서 fine-tuned되었음에도 InstructUIE보다 평균 0.9 point 높은 performance를 보인다. InstructUIE는 약 30배 더 large하다. 이는 우리가 제안한 architecture가 실제로 competitive함을 보여준다. 그러나 우리 model은 UniNER보다 거의 3 point 뒤처진다. 그럼에도 불구하고 우리 model은 20개 dataset 중 7개에서 best score를 달성한다.

## 5 Further analysis and ablations

이 section에서는 model을 더 잘 조사하기 위해 서로 다른 set의 experiment를 수행한다.

### 5.1 Effect of Different Backbones

우리 work에서는 strong empirical performance 때문에 deberta-v3 model을 backbone으로 주로 사용한다. 그러나 여기서는 우리의 method가 넓은 범위의 BiLM에 adapt될 수 있음을 보인다.

**Setup**  
구체적으로 우리는 BERT (Devlin et al., 2019), RoBERTa (Liu et al., 2019), AlBERT (Lan et al., 2019), ELECTRA (Clark et al., 2020)를 포함한 다른 popular BiLM을 사용하여 model performance를 조사한다. XLNet (Yang et al., 2019)으로도 experiment를 수행했지만 extensive hyperparameter tuning에도 불구하고 acceptable performance를 달성하지 못했다. OOD benchmark에서 최대 3 F1에 그쳤다. Fair comparison을 위해 base size (GLiNER-M)를 사용하고 각 model의 learning rate를 tune했다. Figure 4에는 OOD benchmark와 20 NER benchmark 모두에서의 zero-shot result를 보고한다.

**Figure 4: Different backbone에 대한 zero-shot performance.** 20 NER dataset과 OOD NER dataset에서의 average result를 보고한다.

**Result**  
Figure 4에 나타난 experiment result는 다른 pretrained BiLM보다 deberta-v3가 superior함을 분명히 보여준다. 두 benchmark 모두에서 뚜렷한 margin으로 가장 높은 performance를 달성한다. ELECTRA와 AlBERT도 notable performance를 보이지만 약간 낮으며, BERT와 RoBERTa는 유사한 score로 뒤처진다. 그러나 test한 모든 backbone이 existing model과 비교해 strong performance를 보인다는 점도 유의해야 한다. 더 구체적으로, lower performer에 속하는 BERT-base조차 OOD benchmark에서 약 49 F1을 달성한다. 이 score는 ChatGPT와 InstructUIE 같은 model의 average보다 여전히 2 F1 point 높다.

### 5.2 Effect of Pretraining on In-domain Performance

이 section에서는 20 NER dataset에서 다양한 data size에 걸친 supervised in-domain training에 대해 Pile-NER dataset pretraining이 미치는 impact를 조사한다. Experiment는 dataset당 100 sample부터 10,000 sample, 즉 full training setup까지 범위를 가진다. 모든 configuration에서 동일한 hyperparameter를 사용한다. Result는 Figure 5에 보고된다.

**Figure 5: Different dataset size에서의 supervised performance.** Evaluation은 Table 4의 20 NER dataset에서 수행된다.

**Results**  
Figure에 나타난 것처럼, Pile-NER에서 pretrained된 model은 supervised data만으로 training된 counterpart를 일관되게 능가하며, successful positive transfer를 나타낸다. 또한 supervised data가 제한적일 때 gain이 더 크다는 점을 관찰한다. 예를 들어 dataset당 100 sample을 사용할 때 performance 차이는 5.6이고, dataset size가 증가함에 따라 gap은 작아진다.

### 5.3 Ablations

**Negative Entity Sampling**  
Zhou et al. (2023)이 curate한 original Pile-NER dataset은 text에 직접 존재하는 entity인 positive entity instance를 가진 passage를 특징으로 한다. 일부 entity type이 absent일 수 있는 real-world scenario와 training을 더 잘 align하기 위해, Section 3.2에서 언급한 것처럼 negative entity sampling을 implement했다. 우리는 0% (positive entity만), 50%, 75% negative entity의 서로 다른 sampling ratio를 evaluate한다. Table 5는 positive entity만으로 training하면 precision은 낮지만 recall은 높아지며, model이 false positive error를 자주 낸다는 것을 보여준다. 반대로 75% negative entity를 사용하면 precision은 증가하지만 recall은 감소한다. Negative가 풍부해 model이 더 cautious해지고, 이로 인해 correct entity를 놓치기 때문이다. 50% negative entity ratio가 가장 효과적이며, balanced approach를 제공한다.

**Table 5: Negative entity type sampling의 effect.**

| Negative Samples | Prec | Rec | F1 |
|---:|---:|---:|---:|
| 0% | 49.3 | 58.1 | 53.3 |
| 50% | 62.3 | 59.7 | 60.9 |
| 75% | 61.1 | 56.5 | 58.6 |

**Entity type dropping**  
Experiment에서 우리는 training 중 entity prompt의 수를 random하게 vary하는 strategy를 사용했다. 이 approach의 목적은 각 training instance에서 model을 서로 다른 quantity의 entity type에 노출시켜, varying number of entities를 가진 scenario를 처리하는 adaptability를 높이는 것이다. Figure 6에 나타난 것처럼 이 technique을 사용하면 out-of-domain evaluation에서 평균 1.4 point 이상 향상된다.

**Figure 6: Randomly dropping entity types.** Negative entity sampling을 사용한 경우와 사용하지 않은 경우의 결과를 보고한다.

## 6 Related Works

**Named Entity Recognition**  
NER는 NLP field에서 잘 정립된 task이며 수많은 application을 가진다. 초기 NER model은 handcrafted algorithm과 gazetteer를 사용해 구축된 rule-based system (Weischedel et al., 1996)에 의존했다 (Mikheev et al., 1999; Nadeau et al., 2006; Zamin and Oxley, 2011). 그러나 이러한 model은 scalability와 새로운 domain 또는 language에 대한 adaptability 측면에서 limitation을 가졌다. 이러한 issue를 극복하기 위해 machine learning approach가 제안되었다 (Lafferty et al., 2001). 초기 단계에서 NER task는 tagged sequence, 예를 들어 BILOU tag (Ratinov and Roth, 2009)를 predict하는 것을 objective로 하는 sequence labeling으로 설계되었다 (Huang et al., 2015; Lample et al., 2016; Akbik et al., 2018). 이후 여러 paradigm shift가 일어났다. NER를 span classification으로 다루는 span-based approach (Sarawagi and Cohen, 2004; Fu et al., 2021; Li et al., 2021; Zaratiana et al., 2022a,b,c, 2023), NER를 question answering problem으로 다루는 approach (Li et al., 2019), 그리고 generation task로 다루는 approach (Yan et al., 2021)가 등장했다.

**Zero-shot learning for NER**  
Large-scale autoregressive model의 등장은 natural language prompting을 통해 최근 NLP의 많은 paradigm을 변화시켰다 (Min et al., 2022; Wei et al., 2022; Qin et al., 2023). 이는 NER에도 해당한다 (Li et al., 2022; Ashok and Lipton, 2023; Agrawal et al., 2022). 다른 연구들은 entity recognition의 requirement와 model capability를 더 잘 align하기 위해 이러한 model을 task에 fine-tuning했다 (Cui et al., 2021; Zhou et al., 2023). 또는 information extraction 전반을 위해 fine-tuning했다 (Wu et al., 2020; Lou et al., 2023; Wang et al., 2023; Sainz et al., 2023; Lu et al., 2022; Geng et al., 2023). 이는 때때로 instruction tuning을 통해 수행된다 (Mishra et al., 2021; Wang et al., 2022; Longpre et al., 2023).

## 7 Conclusion

본 논문에서 우리는 bidirectional language model을 사용하여 text 안의 다양한 type의 entity를 identify하는 새로운 method인 GLiNER를 소개했다. 우리의 model은 zero-shot scenario에서 ChatGPT 같은 state-of-the-art Large Language Models를 능가할 뿐만 아니라, computing power가 제한된 environment에서 중요한 더 resource-efficient한 alternative를 제공한다. GLiNER는 versatile하며, training되지 않은 language를 포함한 multiple language에서 잘 작동한다. Future work에서는 enhanced performance를 위해 GLiNER의 design을 더 개선하고, low-resource language에 더 잘 adapt하도록 하는 것을 목표로 한다.

## Limitations

GLiNER model은 여러 advantage를 제공하지만 고려해야 할 limitation도 있다. 한 가지 notable limitation은 model이 discontinuous entity를 extract할 수 없다는 점이다. 이 constraint는 이러한 capability를 가진 일부 Large Language Models (LLMs)와 GLiNER를 구별하며, entity가 contiguous하지 않은 complex text scenario에서 GLiNER의 effectiveness를 제한할 수 있다. 추가로 우리의 evaluation methodology는 주로 exact matching metric에 의존한다. 이는 robust한 measure이지만, model output의 더 nuanced한 aspect를 완전히 capture하지 못할 수 있다. Partial match나 context-sensitive interpretation of entities 같은 subtlety는 이 metric에서 적절히 represent되지 않으며, 이는 우리의 evaluation이 model performance의 fine-grained characteristic 일부를 overlook할 수 있음을 시사한다.

## Acknowledgments

이 work는 GENCI가 할당한 2023-AD011014472 및 AD011013682R1 allocation 아래 IDRIS의 HPC resource에 대한 access를 부여받았다. 또한 이 work는 Investissements d'Avenir program (ANR-10-LABX-0083)의 일부로 French National Research Agency (ANR)가 감독하는 public grant의 부분 지원을 받았다.
