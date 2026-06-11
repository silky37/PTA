# MMBERT: Annealed Language Learning을 갖춘 Modern Multilingual Encoder

Marc Marone, Orion Weller, William Fleshman, Eugene Yang, Dawn Lawrie, Benjamin Van Durme  
Johns Hopkins University  
{mmarone1,oweller2}@jhu.edu

저자 동등 기여. Models, data, code는 https://github.com/jhu-clsp/mmBERT 에 제공된다.

## Abstract

Encoder-only language model은 classification과 retrieval을 포함한 다양한 standard machine learning task에 자주 사용된다. 그러나 encoder model, 특히 multilingual model에 대해서는 최근 연구가 부족했다. 우리는 1800개 이상의 language에서 온 multilingual text 3T token으로 pretrained된 encoder-only language model인 MMBERT를 소개한다. MMBERT를 구축하기 위해 inverse mask ratio schedule과 inverse temperature sampling ratio를 포함한 여러 novel element를 도입한다. 우리는 decay phase 동안에만 1700개가 넘는 low-resource language를 data mix에 추가하며, 이것이 performance를 dramatic하게 boost하고 상대적으로 적은 training data에서 얻는 gain을 maximize함을 보인다. 이러한 low-resource language를 짧은 decay phase에만 포함했음에도, OpenAI의 o3와 Google의 Gemini 2.5 Pro 같은 model과 유사한 classification performance를 달성한다. 전반적으로 우리는 MMBERT가 high-resource language와 low-resource language 모두에서 classification 및 retrieval task에 대해 이전 세대 model을 상당히 능가함을 보인다.

## 1 Introduction

Encoder-only language models (LMs)는 BERT (Devlin et al., 2019)와 RoBERTa (Liu et al., 2019) 같은 model을 포함하여 language model pre-training을 scaling하던 초기 시기에 개발되었다. 이러한 model 뒤에는 mBERT (Devlin et al., 2019)와 XLM-RoBERTa, 즉 XLM-R (Conneau et al., 2019) 같은 multilingual variant가 이어졌다. 그러나 이러한 model은 text를 generate할 수 없기 때문에, 더 큰 decoder-only language model (Brown et al., 2020; Achiam et al., 2023; Team et al., 2023; Dubey et al., 2024)에 밀려 popularity를 잃었다.

그럼에도 encoder-only model은 classification, clustering, retrieval을 포함한 natural language understanding (NLU) task에 여전히 자주 사용된다. 수년 동안 이러한 older model은 사용 가능한 best encoder-only model이었다. 그러나 최근에는 decoder-only language model을 위한 modern pre-training technique을 encoder-only model로 가져오는 encoder-only model pretraining의 revival이 있었다 (Nussbaum et al., 2024; Portes et al., 2023; Warner et al., 2024; Boizard et al., 2025). 또한 주어진 size에서 encoder-only model이 classification/retrieval에 대해 decoder-only model보다 상당히 좋고, 심지어 order-of-magnitude 더 큰 decoder를 능가한다는 새로운 analysis도 있었다 (Weller et al., 2025; Gisserot-Boukhlef et al., 2025).

이 encoder-only model revival에서 large-scale multilinguality는 conspicuously 부족했다. XLM-R은 6년이 넘었음에도 여전히 SOTA이며, LM field의 빠른 pace를 고려하면 특히 놀랍다. 따라서 우리는 더 최근의 improved version을 제공하는 것을 목표로 한다.

우리는 ModernBERT (Warner et al., 2024)에서 inspiration을 받은 architecture를 사용하여 3T token의 multilingual text로 새로운 model suite인 MMBERT를 pre-training함으로써 이를 수행한다. 또한 pre-training recipe에 대한 novel contribution을 제안한다. (1) inverse mask schedule learning rate (high ⇒ low), (2) annealing language schedule (more biased ⇒ more uniform), (3) 각 training phase에서 language 수를 증가시키는 것 (60→110→1833)이다. 이를 통해 더 적은 양의 data가 maximal impact를 갖도록 한다. MMBERT는 전반적으로 XLM-R보다 향상되며, low-resource language에서는 OpenAI의 o3 (OpenAI, 2025)와 Google의 Gemini 2.5 Pro (Comanici et al., 2025) 같은 model도 능가한다. 우리는 low-resource language를 decay phase에 포함하는 것이 rapid learning을 가능하게 하며, 100B token만 사용했음에도 이러한 language에서 performance를 대략 2배 boost함을 보인다. 전반적으로 MMBERT는 massively multilingual data에 대해 XLM-R보다 significant improvement를 보이는 첫 model이며, 동시에 encoder와 decoder 모두에 적용되는 multilingual LM pre-training의 새로운 technique을 도입한다.

## 2 Related Work

**Encoder-only Models**  
Encoder-only model은 초기 LM 시기 predominant language model이었다. ELMo (Peters et al., 2018), BERT (Devlin et al., 2019), RoBERTa (Liu et al., 2019)는 language model을 trillion token data range까지 scaling한 early example이다. Encoder-only model은 inference speed가 중요할 때 classification과 retrieval task에 여전히 predominant하게 사용되는 model이다. 그러나 decoder-only model은 trillion parameter scale까지 scaling된 반면, encoder model은 일반적으로 1 billion parameter 미만에 머무른다.

Encoder-only LM development의 revival은 BERT-equivalent model을 24시간 이내에 training할 수 있음을 보인 MosaicBERT 같은 work에 의해 촉발되었다 (Portes et al., 2023; Nussbaum et al., 2024). 더 최근에는 ModernBERT (Warner et al., 2024)가 이러한 recipe를 더 scale하고 performance를 크게 개선할 수 있음을 보였다. 이후 15개 language에 focus한 EuroBERT (Boizard et al., 2025), English에 focus한 NeoBERT (Le Breton et al., 2025), paired open-data encoder and decoder recipe를 보인 Ettin (Weller et al., 2025) 등 여러 model이 등장했다. 그러나 이러한 recent model 중 어느 것도 15개 language를 넘는 scale로 확장되지 않았다.

Massively multilingual setting에서는 available model이 매우 적다. 104개 language의 mBERT (Devlin et al., 2019), 100개 language의 XLM-R (Conneau et al., 2019), 74개 language의 mGTE (Zhang et al., 2024)가 있다. Multilingual DistilBERT (Sanh et al., 2019)와 multilingual MiniLM (Wang et al., 2020) 같은 work는 각각 mBERT와 XLM-R에서 distill하여 smaller variant를 만들었다. 더 최근의 mGTE는 더 긴 context를 허용하면서 XLM-R보다 약간 improved performance를 보였고, mBERT는 일반적으로 XLM-R의 improvement 때문에 잘 사용되지 않는다. XLM-R의 release date에도 불구하고, 그것은 매우 잘 aging했다. 6T training token을 사용한 design은 시대를 상당히 앞서 있었으며, 현재까지도 어떤 encoder-only model도 이보다 더 많은 token으로 training되지 않았다. 우리의 MMBERT도 포함된다. 그러나 2019년 이후 data quality가 상당히 증가했기 때문에, 우리는 절반의 token만으로도 더 높은 score를 달성할 수 있다 (Penedo et al., 2024).

**Multilingual LMs**  
Multilingual model은 machine translation system을 통해 초기에 개발되었고 (Artetxe et al., 2017; Team et al., 2022; Fan et al., 2021), 최근에는 decoder-only LM으로 개발되었다 (Gemma et al., 2024; Dubey et al., 2024). Most new LM release는 broadly accessible하기 위해 multilingual이다 (Comanici et al., 2025; Achiam et al., 2023). 그러나 이러한 model의 많은 detail, including pre-training data와 training recipe는 available하지 않다. 정보를 release하는 model에서 보면, improvement는 일반적으로 improved data quality와 parallel data의 사용에서 비롯된다 (Martins et al., 2025). 우리의 work는 더 높은 quality의 multilingual data를 사용하지만 parallel data는 사용하지 않는다. 현재 parallel text는 상대적으로 short하고 noisy하기 때문이다.

## 3 Training Details

### 3.1 Architecture

우리는 ModernBERT와 동일한 architecture를 사용하지만, multilingual input을 처리하기 위해 Gemma 2 tokenizer를 사용한다 (Gemma Team et al., 2024). MMBERT training 중 Gemma 3 tokenizer가 release되었다. 저자들은 future work가 prefix space를 포함하도록 pre-tokenizer를 수정한 뒤 이 tokenizer로 pre-train하기를 권장한다. 저자들은 prefix space를 사용하지 않았으며, 이는 NER와 POS task에 도움이 될 가능성이 높다. Base와 small version 모두 22 layers와 1152 intermediate dim을 사용한다. 이는 ModernBERT-base와 같다. 그러나 hidden dimension은 base에 768, small에 384를 사용한다. 공유되는 나머지 training configuration은 Appendix의 Table 8을 참조한다. Base version은 ModernBERT-base와 동일한 non-embedding parameter 수 (110M)를 가지지만, 더 큰 vocabulary 때문에 total 307M parameter를 가진다. MMBERT small은 140M total parameter와 42M non-embedding parameter를 가진다. Section 4.5에서 보이듯, 이러한 architecture는 이전 multilingual encoder model보다도 상당히 빠르다.

**Table 1: 다양한 training stage (pre-training, mid-training, decay)에 걸친 training data mixture.** Later stage는 최근 Dolmino (OLMo et al., 2025)와 FineWeb2-HQ (Messmer et al., 2025) dataset을 포함한 더 high-quality data를 사용한다. Dash는 해당 source의 data가 사용되지 않았음을 나타낸다. 저자들은 pre-training에 2.3T token, mid-training에 600B token, decay phase에 100B token을 사용했다. Training에 사용된 token count를 맞추기 위해 dataset에서 sample하고 필요에 따라 repeat 또는 under-sample한다. Decay phase에는 세 가지 서로 다른 mixture가 포함되었고 resulting weight가 merge되었으며, 이 table은 하나의 version (Decay-Cont)만 포함한다. 자세한 내용은 Appendix D를 참조한다. 명시되지 않은 경우 source는 Dolma v1.7이다.

| Category | Dataset | Pre-training Tokens (B) | Pre-training % | Mid-training Tokens (B) | Mid-training % | Decay Tokens (B) | Decay % |
|---|---|---:|---:|---:|---:|---:|---:|
| Code | Code (ProLong) | - | - | - | - | 2.8 | 2.7 |
| Code | Starcoder | 100.6 | 5.1 | 17.2 | 2.9 | 0.5 | 0.5 |
| Crawl | DCLM | 600.0 | 30.2 | 10.0 | 1.7 | - | - |
| Crawl | DCLM (Dolmino) | - | - | 40.0 | 6.7 | 2.0 | 2.0 |
| Crawl | FineWeb2 | 1196.6 | 60.2 | 506.7 | 84.3 | 78.5 | 76.0 |
| Instruction | Tulu Flan | 15.3 | 0.8 | 3.1 | 0.5 | 1.0 | 1.0 |
| Math | Dolmino Math | 11.2 | 0.6 | 4.3 | 0.7 | 0.5 | 0.5 |
| Reference | Books | 4.3 | 0.2 | 3.9 | 0.7 | 2.2 | 2.1 |
| Reference | Textbooks (ProLong) | - | - | - | - | 3.1 | 3.0 |
| Reference | Wikipedia (MegaWika) | 4.7 | 0.2 | 1.2 | 0.2 | 9.5 | 9.2 |
| Scientific | Arxiv | 27.8 | 1.4 | 5.4 | 0.9 | 3.3 | 3.2 |
| Scientific | PeS2o | 8.4 | 0.4 | 3.2 | 0.5 | - | - |
| Social | StackExchange | 18.6 | 0.9 | 3.0 | 0.5 | - | - |
| Social | StackExchange (Dolmino) | 1.4 | 0.1 | 2.8 | 0.5 | - | - |
| Total |  | 1989.0 | 100.0 | 600.8 | 100.0 | 103.3 | 100.0 |

### 3.2 Training Data

우리는 유일한 open-data ModernBERT equivalent인 Ettin recipe (Weller et al., 2025)를 따른다. 그러나 multilingual data를 고려하기 위해 web crawl source를 바꾸는 것이 중요하다. XLM-R와 mT5 (Xue et al., 2020) 같은 previous work는 English content 비율을 매우 낮게 사용했다. mT5의 경우 5.7%였다. 그러나 highest quality data, 즉 filtered DCLM (Li et al., 2024a; OLMo et al., 2025)은 English에만 존재한다. 따라서 우리는 previous work에 비해 훨씬 높은 percentage의 English를 사용하기로 했다. Stage에 따라 10%에서 34% 사이이다 (Table 9 참조). 그럼에도 training data의 상당한 portion은 non-English였다. 이를 위해 FineWeb2 (Penedo et al., 2025)와 FineWeb2-HQ (Messmer et al., 2025)라고 불리는 FineWeb2의 20 language filtered version에서 data를 모았다. 또한 Multilingual Wikipedia를 위해 MegaWika v2 (Barham et al., 2023, 2025)를 사용하고 filter했으며, 이는 60개 language, 즉 첫 stage의 language를 cover한다.

우리는 English의 several curated corpora도 포함한다. Dolma (Soldaini et al., 2024)에서는 StarCoder, Stackexchange, Arxiv, PeS2o를 사용한다. Dolmino (OLMo et al., 2025)에서는 math, filtered Stackexchange, 주로 code인 것, Tulu Flan instruction data, books를 사용한다. ProLong (Gao et al., 2024)에서는 code repository와 textbook을 사용한다. 모든 data는 HuggingFace에서 publicly available하다. 저자들은 training을 위한 new dataset을 만들지는 않았지만, dataset을 gather하고 final data mix를 만들었다. 이를 가능하게 한 open-source effort에 감사를 표한다. 따라서 우리의 data mix는 previous work보다 quality가 높고, filtered DCLM과 FineWeb2를 사용하며, content 측면에서 code, instruction, web data, paper 등 더 diverse하고, 더 다양한 language와 script를 포함한다.

**Figure 1: FineWeb2 data에서 training 전반에 걸친 inverse temperature sampling ratio.** Temperature `τ`는 0.7에서 0.5, 0.3으로 변한다. 다른 source는 이 chart에서 제외되었고 temperature sampled되지 않는다. Full language percentage detail은 Appendix D를 참조한다. Training은 high-resource language에 더 biased된 상태로 시작하지만 점점 더 uniform해진다. Mid-training에는 또 다른 50 language를, decay phase에는 시각화되지 않은 1723개 language를 추가한다.

**Cascading Annealed Language Learning (ALL)**  
Previous work가 fixed set of language와 fixed temperature를 사용해 multilingual data를 sample한 것과 달리, 우리는 training 중 temperature를 바꾸고 새로운 language를 iteratively 추가하는 novel approach를 사용한다. 즉 language에 대해 annealing한다. 우리는 lower-resource language가 더 적은 pre-training data를 가지고 있고, filter할 것이 적기 때문에 상대적으로 quality도 낮다는 것을 관찰한다. 따라서 data quality를 높게 유지하면서도 이러한 language에서 가장 impactful한 방식으로, 예를 들어 5 epoch를 넘게 반복하지 않으면서, learning하고자 한다.

이를 위해 high-resource language로 시작하고 training 전반에 걸쳐 language를 천천히 추가한다. 각 change point에서는 ratio도 다시 sample하여 distribution을 high-resource biased에서 more uniform으로 가져간다. 이는 lower-resource data에서 많은 epoch를 수행하는 것을 피하게 하고, 새로운 language가 기존 language set에서 이미 strong base를 가지므로 더 빠르게 learning할 수 있게 한다. 예를 들어 Icelandic으로 시작한 뒤 Faroese를 빠르게 learning하는 식이다.

우리는 broad range의 language family와 script를 cover하는 60 language set과 code로 시작한다. 그런 다음 이를 110 language로 늘려, 200 million token 이상의 data를 가진 더 많은 mid-resource language를 cover한다. 마지막으로 FineWeb2에 포함된 모든 language/script, 즉 1833 language와 1895 language/script variant를 포함한다. Language sampling temperature는 0.7에서 0.5, 0.3으로 이동한다 (Figure 1 참조). 마지막에 모든 language를 포함하는 것은 decay phase learning을 활용하여 performance를 rapidly increase할 수 있게 한다. 이것이 Section 4.4에서 validate됨을 볼 수 있다.

### 3.3 Training Recipe

우리는 ModernBERT와 Ettin과 동일한 three phase approach를 사용하지만, novel inverse masking rate learning schedule을 채택한다. Boizard et al. (2025)와 Weller et al. (2025)가 보인 것처럼 단순히 training 끝에서 lower masking ratio를 사용하는 대신, 각 stage에서 mask rate를 progressively 낮춘다. Pre-training scale 때문에 decay phase를 제외하고는 ablate하지 못했다. 그러나 저자들은 training의 decay phase에서는 masking rate가 작을수록 더 좋다는 것을 발견했다. MMBERT small의 경우 strided sampling (Sanh et al., 2019)을 사용해 base에서 weight를 initialize한다.

**Base Pre-training**  
이 stage는 trapezoidal learning rate의 warmup 및 stable phase를 포함하며 2.3T token 동안 training한다. Learning rate와 batch size warmup을 모두 사용한다. 이 stage의 data는 filtered FineWeb2 data나 higher quality DCLM을 포함하지 않는다. Training의 이 stage에서는 60 language와 code language만 사용하고, 시작 시 30% masking rate를 사용한다. MMBERT small은 learning이 멈춘 1.2T token 이후 mask rate를 20%로, learning rate를 `4e-4`로 낮췄다.

**Context Extension / Mid-Training**  
여기서는 dataset의 filtered higher-quality version으로 전환하여 data quality를 높인다 (Table 1). 또한 global 및 local layer에 대해 최대 8192 token을 처리하도록 RoPE value (Su et al., 2024)를 변경한다. 즉 theta를 160k로 설정한다. Language 수는 110개 language와 code로 더 늘린다. 600B token 동안 training하고 stable phase를 계속하며, mask rate는 15%로 낮춘다.

**Decay Phase**  
마지막으로 inverse square root learning rate schedule을 사용해 100B token 동안 peak LR의 0.02까지 decay한다. ModernBERT와 Ettin과 달리 우리는 5% mask rate로 decay하기로 선택하고, 세 가지 다른 dataset을 사용해 세 가지 variant를 만든다. English-focused (Decay-Eng), 110 language (mid-training phase와 동일, Decay-Cont), 1833 language variant (모든 FineWeb2 language, Decay-All)이다. 각 mixture의 specific detail은 Appendix D를 참조한다.

**Model Merging**  
그 다음 각 decay mixture의 best quality를 combine하기 위해 model merging을 사용한다. Base version의 경우 각 mixture에서 best checkpoint를 select하고 TIES-merging (Yadav et al., 2023)을 사용해 parameter interference를 완화한다. Small model에서는 mixture 전반의 merging이 ineffective했다. 이는 더 작은 weight space에서 parameter agreement가 적었기 때문일 가능성이 높다. 따라서 저자들은 Decay-All checkpoint의 exponential weighting을 merge했으며, 그 merged mixture가 best performance를 보였다.

## 4 Results

### 4.1 Benchmark Scores

**Datasets**  
우리는 MMBERT를 NLU와 retrieval을 위한 existing encoder benchmark에서 benchmark한다. GLUE (Wang et al., 2018), XTREME (Hu et al., 2020), MTEB (Enevoldsen et al., 2025)를 사용한다. Early encoder work와 달리, XTREME의 retrieval section은 제외한다. MTEB에 improved retrieval benchmark가 존재하기 때문이다. 또한 code가 MMBERT의 primary focus는 아니지만 code retrieval benchmark인 CoIR (Li et al., 2024b)를 포함한다.

**Baselines**  
우리는 다양한 baseline을 사용한다. Base size에 대해서는 older but still ubiquitous한 XLM-R (Conneau et al., 2019), mGTE (Zhang et al., 2024), EuroBERT-210m (Boizard et al., 2025)를 사용하고, small size에 대해서는 mDistilBERT (Sanh et al., 2019)와 Multilingual MiniLM (Wang et al., 2020)을 사용한다. English에 대해서는 upper bound로 ModernBERT (Warner et al., 2024)의 result도 보인다. 각 model에 대해 여러 hyperparameter를 sweep하며, detail은 Appendix B를 참조한다. RTD model은 비교하지 않는다. 이러한 model은 embedding에 대해 지속적으로 significantly worse하다고 나타났으며, Appendix C에서 mDeBERTa를 통해 이를 validate한다. mDeBERTa는 11 point 이상 낮다.

**Table 2: GLUE (English) benchmark result.** MMBERT는 size별로 모든 다른 model을 outperform하며, base version은 ModernBERT의 performance에 근접한다.

| Model Name | CoLA | SST-2 | MRPC | STS-B | QQP | MNLI | QNLI | RTE | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mDistilBERT | 34.7 | 89.4 | 90.5 | 87.5 | 86.6 | 79.0 | 87.5 | 73.3 | 77.5 |
| Multilingual MiniLM | 25.4 | 91.6 | 91.3 | 88.6 | 87.7 | 82.1 | 89.7 | 75.8 | 78.3 |
| MMBERT Small | 61.8 | 93.1 | 91.6 | 90.3 | 88.6 | 85.8 | 91.9 | 81.9 | 84.7 |
| EuroBERT 210m | 36.8 | 90.6 | 92.4 | 89.8 | 88.3 | 85.3 | 91.3 | 78.3 | 81.2 |
| XLM-R Base | 54.2 | 93.1 | 92.2 | 89.4 | 88.5 | 85.0 | 90.6 | 78.7 | 83.3 |
| mGTE Base | 54.7 | 93.3 | 92.7 | 89.9 | 89.0 | 85.3 | 91.1 | 82.3 | 84.0 |
| MMBERT Base | 61.9 | 94.0 | 91.9 | 91.0 | 89.4 | 87.7 | 93.3 | 85.6 | 86.3 |
| ModernBERT Base | 65.3 | 95.3 | 90.9 | 91.5 | 89.4 | 88.8 | 93.7 | 87.7 | 87.4 |

**Table 3: XTREME benchmark result.** EuroBERT는 이 benchmark에서 test되는 많은 language를 제외하므로 제외한다. EuroBERT와의 fair comparison은 Section 4.2를 참조한다.

| Model Name | XNLI | PAWS-X | XCOPA | XQuAD | MLQA | TyDiQA | WikiANN | UDPOS | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mDistilBERT | 60.8 | 80.2 | 52.7 | 49.4 | 43.5 | 44.2 | 54.5 | 67.1 | 56.5 |
| Multilingual MiniLM | 71.2 | 84.6 | 59.2 | 68.2 | 56.8 | 63.0 | 59.2 | 74.2 | 67.1 |
| MMBERT small | 73.6 | 86.7 | 61.8 | 73.0 | 62.5 | 66.7 | 54.3 | 70.6 | 68.6 |
| XLM-R base | 74.6 | 85.9 | 61.2 | 73.4 | 62.1 | 70.5 | 61.4 | 74.3 | 70.4 |
| mGTE Base | 73.9 | 86.4 | 63.6 | 75.7 | 64.3 | 69.9 | 60.7 | 74.3 | 71.1 |
| MMBERT Base | 77.1 | 87.7 | 67.5 | 77.6 | 66.0 | 74.5 | 58.2 | 74.0 | 72.8 |

**Table 4: MTEB v2 English result.** Average는 category over average이다. Sweep detail은 Appendix B를 참조한다. 두 MMBERT model 모두 모든 multilingual model을 significantly outperform하며, MMBERT base는 ModernBERT와도 tie한다.

| Model Name | Pair Class. | Class. | STS | Retrieve | Cluster | Rerank | Summ. | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Multilingual MiniLM | 77.3 | 59.3 | 71.9 | 35.0 | 36.9 | 42.4 | 19.3 | 48.9 |
| mDistilBERT | 75.9 | 59.0 | 72.4 | 38.4 | 38.3 | 42.7 | 19.4 | 49.4 |
| MMBERT small | 78.9 | 62.1 | 74.1 | 40.7 | 40.8 | 44.1 | 23.6 | 52.1 |
| EuroBERT 210m | 79.5 | 62.3 | 73.6 | 43.0 | 40.3 | 43.3 | 21.5 | 51.9 |
| XLM-R base | 79.3 | 63.9 | 73.4 | 39.8 | 39.3 | 44.2 | 24.2 | 52.0 |
| mGTE base | 79.9 | 64.3 | 74.4 | 43.7 | 40.2 | 43.7 | 23.0 | 52.7 |
| ModernBERT base | 80.5 | 65.6 | 75.5 | 44.8 | 43.3 | 44.1 | 22.6 | 53.8 |
| MMBERT base | 80.2 | 64.8 | 74.8 | 44.9 | 41.7 | 44.9 | 26.0 | 53.9 |

**Table 5: MTEB v2 multilingual result.** Average는 category over average이다. 두 MMBERT model 모두 size별로 모든 다른 model을 significantly outperform한다.

| Model Name | Bitext Mining | Pair Class. | Class. | STS | Retrieve | Multilabel Class. | Cluster | Rerank | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mDistilBERT | 37.2 | 76.6 | 50.3 | 62.1 | 36.7 | 14.6 | 37.5 | 62.2 | 47.1 |
| Multilingual MiniLM | 46.6 | 76.7 | 51.0 | 64.6 | 35.6 | 14.0 | 34.9 | 64.1 | 48.4 |
| MMBERT small | 50.5 | 77.4 | 50.4 | 64.8 | 41.9 | 15.5 | 38.7 | 66.1 | 50.7 |
| XLM-R base | 56.6 | 78.2 | 54.5 | 66.0 | 43.0 | 15.5 | 38.1 | 67.6 | 52.4 |
| mGTE base | 52.6 | 78.5 | 53.1 | 66.2 | 46.4 | 17.2 | 38.8 | 69.1 | 52.7 |
| MMBERT base | 59.2 | 79.2 | 53.6 | 67.1 | 45.8 | 17.5 | 40.2 | 69.9 | 54.1 |

**Table 6: CoIR Benchmark의 retrieval score.** MMBERT model은 EuroBERT를 제외한 모든 model을 outperform한다. EuroBERT는 더 high quality이지만 publicly accessible하지 않은 Stack v2 training data를 사용했다.

| Model | Apps | CosQA | Text2sql | CodeSearchNet | Synthetic-Contest | CodeTrans-DL | StackOverFlow | CodeFeedBack-ST | CodeFeedBack-MT | SN-CCR | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| mDistilBERT | 2.7 | 8.4 | 35.2 | 69.4 | 31.0 | 27.5 | 21.0 | 45.8 | 37.4 | 22.8 | 30.1 |
| Multilingual MiniLM | 2.2 | 7.6 | 22.7 | 59.8 | 21.8 | 24.9 | 22.4 | 40.4 | 35.6 | 22.6 | 26.0 |
| MMBERT small | 4.3 | 19.5 | 41.5 | 64.1 | 38.4 | 56.3 | 32.9 | 60.3 | 52.4 | 40.7 | 41.0 |
| XLM-R base | 3.1 | 13.2 | 30.5 | 75.6 | 30.7 | 34.4 | 22.1 | 51.2 | 47.3 | 28.1 | 33.6 |
| mGTE base | 3.8 | 13.2 | 33.8 | 74.8 | 39.1 | 45.2 | 30.6 | 58.0 | 50.3 | 39.9 | 38.9 |
| MMBERT base | 6.1 | 24.6 | 48.1 | 63.8 | 41.7 | 54.9 | 33.0 | 62.1 | 55.5 | 32.4 | 42.2 |
| EuroBERT 210m | 5.6 | 20.3 | 43.0 | 77.0 | 43.8 | 62.2 | 35.0 | 64.4 | 57.2 | 44.6 | 45.3 |

**NLU Results**  
우리는 Table 2의 English GLUE부터 시작한다. MMBERT small은 다른 small variant보다 significantly better하다. Average 84.7로 MiniLM의 78.3을 크게 앞서며, XLM-R을 포함한 previous base-sized model 모두도 outperform한다. MMBERT base는 모든 다른 multilingual model을 outperform하고, majority non-English data를 사용했음에도 ModernBERT의 English performance에도 접근한다. MMBERT는 86.3, ModernBERT는 87.4이다.

XTREME의 multilingual performance (Table 3)에서도 MMBERT base는 average에서 다른 모든 model을 outperform한다. XLM-R의 70.4에 비해 72.8이다. 단 structured prediction에서는 POS에서 뒤처지고 NER에서 tie한다. 이는 ModernBERT와 동일한 문제, 즉 pre-training 중 consistent prefix whitespace token이 부족한 것 때문일 가능성이 높다. 저자들은 future work가 이 문제를 해결하기를 권장한다. 그러나 MMBERT base는 classification, 예를 들어 XLM-R의 74.6 대비 77.1 XNLI accuracy, question-answering, 예를 들어 XLM-R의 70.5 대비 TyDiQA 74.5 F1에서 significant improvement를 보인다. MMBERT small도 smaller variant를 outperform한다. XNLI에서 Multilingual MiniLM의 71.2 대비 73.6이며, non-embedding parameter가 약 1/3임에도 XLM-R의 74.6에 근접한다.

**Retrieval Results**  
우리는 모든 model을 MS MARCO (English, Appendix B)에서 train하고 English와 multilingual benchmark를 MMTEB v2에서 evaluate한다. 또한 CoIR benchmark로 code를 evaluate한다. English MTEB v2 (Table 4)에서도 큰 gain을 다시 확인한다. MMBERT small조차 mGTE와 XLM-R을 outperform한다. MMBERT는 average 53.9로 가장 가까운 mGTE의 52.7을 outperform하며, ModernBERT의 53.8 average와도 유사하게 수행한다.

Multilingual MTEB v2 (Table 5)에서는 두 MMBERT가 similarly sized counterpart보다 average 약 1.5 point 높게 score한다. 예를 들어 MMBERT base는 54.1 average, XLM-R은 52.4이다. Code retrieval task (CoIR, Table 6)에서는 MMBERT가 massively multilingual model 중 어떤 model보다도 significantly better하게 수행한다. MMBERT base average 42.2는 XLM-R의 33.6보다 높다. 다만 EuroBERT-210m의 45.3 average보다는 낮다. 이는 EuroBERT가 저자들이 access하지 못한 higher quality Stack v2 corpus를 사용했기 때문일 가능성이 있다.

전반적으로 MMBERT는 XLM-R의 improved drop-in replacement이며, MMBERT small조차 XLM-R의 performance에 가까워질 수 있음을 볼 수 있다.

### 4.2 Comparison to EuroBERT

EuroBERT는 15개 language에만 training되었기 때문에 massively multilingual evaluation에서는 disadvantage를 가지며, 낮은 performance 때문에 제외되었다. 대신 저자들은 EuroBERT가 training된 language에서만 직접 비교한다. Selected language에 대해 XNLI와 PAWS-X score를 보인다. Official EuroBERT model에는 `ForQuestionAnswering` 또는 `ForMultipleChoice` class가 available하지 않으므로, classification에 작동하는 두 task를 선택한다. Table 7은 이러한 language에서도 MMBERT base와 small이 EuroBERT-210m을 outperform함을 보여준다. 예를 들어 Arabic XNLI에서 MMBERT base는 74.5 F1이고 EuroBERT는 66.8 F1이다.

**Table 7: EuroBERT의 in-distribution language에서 EuroBERT와 MMBERT 비교.** XNLI와 PAWS-X에서 다른 language는 제외한다. Dash는 benchmark에서 test되지 않은 language를 나타낸다. Average는 이 language들에 대해서만 계산된다.

| XNLI Model | ar | de | en | es | fr | hi | ja | ru | tr | vi | zh | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EuroBERT 210m | 66.8 | 72.5 | 84.7 | 76.7 | 75.9 | 60.6 | - | 72.6 | 66.4 | 70.1 | 72.7 | 71.9 |
| MMBERT small | 71.4 | 77.0 | 85.8 | 79.9 | 79.0 | 67.9 | - | 75.6 | 72.6 | 75.3 | 73.2 | 75.8 |
| MMBERT base | 74.5 | 79.6 | 85.9 | 81.2 | 80.2 | 71.1 | - | 77.0 | 73.8 | 76.2 | 77.7 | 77.7 |

| PAWS-X Model | ar | de | en | es | fr | hi | ja | ru | tr | vi | zh | Avg |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| EuroBERT 210m | - | 87.8 | 94.9 | 89.6 | 90.0 | - | 77.6 | - | - | - | 80.2 | 86.7 |
| MMBERT small | - | 89.8 | 95.3 | 90.5 | 90.6 | - | 80.7 | - | - | - | 82.9 | 88.3 |
| MMBERT base | - | 90.7 | 95.8 | 90.2 | 92.0 | - | 81.8 | - | - | - | 83.6 | 89.0 |

### 4.3 Comparison to Similar-Sized SOTA Decoder Models

수많은 previous work (Weller et al., 2025; Gisserot-Boukhlef et al., 2025)가 encoder-only model이 같은 size range, 또는 심지어 one order-of-magnitude bigger한 decoder model보다 significantly outperform함을 보였지만, 저자들은 recent Gemma 3 270M (Team et al., 2025) model을 동일한 classification task에서 실행해 이를 test한다. 이전에 상세히 설명한 same hyperparameter sweep을 사용했을 때, Gemma 3 270M은 XNLI에서 69.0을 기록하고 GLUE에서 average 82.9를 기록한다. 이는 MMBERT small보다도 훨씬 낮으며, 이러한 task에서 encoder-only model의 benefit을 다시 보여준다. 저자들은 Gemma 3 270M의 embedding version인 EmbeddingGemma가 MTEB에서 다른 model을 outperform하지만, 결정적으로 proprietary 320 billion token training set을 사용해 model을 fine-tune한다는 점을 note한다. 같은 data로 MMBERT를 단순히 fine-tune한다면 GemmaEmbeddings보다 향상된 performance를 볼 가능성이 높다. 그러나 data가 publicly available하지 않으므로 이 comparison은 실행할 수 없다.

### 4.4 Annealing Language Learning

저자들은 decay phase에서 더 많은 language를 포함하기로 한 결정이 model performance를 significantly improve하는지 test한다. 이를 위해 decay phase 동안에만 learned된 language에서 model을 test하는 evaluation dataset을 select한다. 그러나 이러한 language는 low-resource이므로 high-quality evaluation dataset이 많지 않다. 따라서 commonly used이며 high-quality evaluation data가 있는 두 language만 test한다. Tigray에 대해서는 TiQuaD (Gaim et al., 2023), Faroese에 대해서는 FoQA (Simonsen et al., 2025)를 사용한다. XQuAD와 같은 방식, 즉 English SQuAD에서 zero-shot으로 evaluate하고, 서로 다른 decay mixture 및 final merged model의 score를 비교한다.

**Figure 2: Decay phase에서만 추가된 두 language (Tigray와 Faroese)에 대해 서로 다른 decay phase를 사용한 model의 performance.** 1833 language decay phase를 가진 MMBERT가 training의 마지막 100B token에서만 language를 포함했음에도 rapid performance improvement를 보인다. Final MMBERT model은 checkpoint merging을 통해 improvement를 보인다.

| Model Variant | TiQuAD Small F1 | FoQA Small F1 | TiQuAD Base F1 | FoQA Base F1 |
|---|---:|---:|---:|---:|
| English Focus | 15.7 | 57.0 | 17.3 | 59.0 |
| 110 langs | 15.5 | 53.7 | 17.8 | 60.4 |
| 1833 langs | 20.1 | 70.8 | 29.9 | 76.0 |
| Merged | 20.1 | 72.8 | 26.8 | 73.5 |

Figure 2는 language를 포함한 variant에서 significant jump가 있음을 보여준다. Tigray에서 base는 110 language에서 1833 language로 갈 때 68% increase, absolute F1 12.1을 보이며, Faroese에서는 26% increase, absolute F1 15.4를 보인다. Larger LM을 benchmark한 FoQA에서는 Google의 Gemini 2.5 Pro보다 6 point (69.8), OpenAI의 o3보다 8.3 point (67.7) 더 높다. MMBERT small조차 이러한 giant LM을 outperform한다. 따라서 저자들은 annealing language learning이 low-resource language performance를 significantly boost한다고 본다. 또한 model merging이 English 및 higher-resource focused version과 merge했음에도 대부분의 performance를 retain하게 했음을 볼 수 있다.

### 4.5 Efficiency

MMBERT model은 이전의 어떤 multilingual encoder-only model보다도 significantly faster하다. Figure 3은 `transformers` implementation (Wolf et al., 2020)을 사용해 각 model에서 available한 best setting으로 이를 benchmark한다. 예를 들어 helpful할 때 xformers 또는 flash-attention을 설치한다. 저자들은 MMBERT base가 variable sequence에서 2배 이상 빠르고, long context length에서는 significantly faster, 약 4배 빠르다는 것을 발견했다. MMBERT small result는 MMBERT base보다 대략 2배 빠르고, similarly-sized 다른 multilingual model보다도 다시 약 2배 빠르다. MiniLM과 XLM-R 같은 previous multilingual model은 512 token을 넘을 수 없지만, MMBERT는 최대 8192 token까지 수행할 수 있으며, 다른 model이 512에서 수행하는 속도만큼 빠르게 할 수 있다.

**Figure 3: 다양한 sequence length와 variable input length에 대한 throughput efficiency.** Top row는 small model, bottom row는 base model이다. MMBERT는 ModernBERT에서 inherit한 Flash Attention 2와 unpadding technique 사용 때문에 더 efficient하다. Empty bar는 해당 model이 512보다 큰 sequence length를 사용할 수 없음을 나타낸다. Error bar는 five seed에 대한 standard error를 나타낸다.

## 5 Conclusion

우리는 3T token과 1833 language에서 training된 modern multilingual encoder인 MMBERT를 소개한다. Training에는 inverse masking schedule과 multilingual data를 위한 cascading annealed language learning schedule이라는 여러 novel element를 도입한다. MMBERT는 XLM-R 같은 이전 세대 multilingual encoder보다 개선되며 drop-in replacement로 사용할 수 있다. 또한 low-resource language를 decay phase까지 제외해 두는 것이 minute amount of data로 language를 rapidly learn하게 하며, OpenAI의 o3와 Google의 Gemini 2.5 Pro 같은 SoTA large LM을 넘어서는 수준까지 performance를 개선한다는 점을 보인다. 저자들은 model, data, checkpoint를 open-source로 공개한다.

## 6 Limitations

MMBERT가 low-resource language에서 significant improvement를 보이지만, 여전히 매우 작은 양의 data만 가진 language가 많고, 전혀 data가 없는 language도 있다. 이는 edu-style filtering (Lozhkov et al., 2024) 같은 high-quality data에서 특히 두드러진다. 저자들은 이 영역의 improvement를 future work로 남기며, 이는 low-resource language의 score를 더욱 개선할 것이다.

## Acknowledgments

이 work는 DARPA SciFy와 grant 2204926 아래 U.S. National Science Foundation의 지원을 받았다. 이 article에 표현된 모든 opinion, finding, conclusion 또는 recommendation은 저자의 것이며, National Science Foundation 또는 DARPA의 view를 반드시 반영하지는 않는다. OW는 NSF GRFP fellowship의 지원을 받는다. 저자들은 model development에 대한 helpful discussion을 해준 Neha Verma에게 감사한다. 또한 이 research를 지원한 compute를 제공한 Databricks와 Johns Hopkins Data Science and AI Institute에 감사한다.

## Appendix A Architecture Details

Common architecture detail은 Table 8에 있다. 두 model 사이의 또 다른 차이는 MMBERT small이 4B token의 learning rate warmup과 100B token의 batch size warmup을 사용했다는 것이다. MMBERT base는 3B token의 learning rate warmup과 60B token의 batch size warmup을 가졌다.

**Table 8: Common Configuration Parameters.** MMBERT small은 early plateau 때문에 1.2T token 이후 LR/WD를 initial value의 절반으로 낮춰야 했다.

| Parameter | Value |
|---|---|
| Learning Rate | 8e-4 |
| Weight Decay | 8e-5 |
| Training Batch Size | 4.7M tokens |
| Vocabulary Size | 256,000 |
| Max Sequence Length | 1024 -> 8192 |
| Tokenizer | Gemma 2 |
| Attention Layer | RoPE |
| Attention Dropout | 0.0 |
| Attention Output Bias | false |
| Attention Output Dropout | 0.1 |
| Attention QKV Bias | false |
| Transformer Layer | prenorm |
| Embedding Dropout | 0.0 |
| Embedding Norm | true |
| Final Norm | true |
| Skip First PreNorm | true |
| MLP Dropout | 0.0 |
| MLP Input Bias | false |
| MLP Layer Type | GLU |
| MLP Output Bias | false |
| Normalization | LayerNorm |
| Norm Epsilon | 1e-12 |
| Norm Bias | false |
| Hidden Activation | GELU |
| Head Pred Activation | GELU |
| Activation Function | GELU |
| Padding | unpadded |
| Rotary Embedding Base | 10k -> 160k |
| Rotary Embedding Interleaved | false |
| Allow Embedding Resizing | true |
| Sliding Window | 128 |
| Global Attention Every N Layers | 3 |
| Unpad Embeddings | true |

## Appendix B Hyperparameter and Compute Details

**Compute**  
Training과 inference에는 H100과 L40s의 mix를 사용하고, L40s는 주로 smaller model inference에 사용한다. Small version training에는 8xH100을 약 10일 사용하고, base version에는 8xH100을 약 40일 사용한다. Evaluation에서는 각 experiment가 given setting에 대해 약 1-2시간 걸린다.

**NLU Sweep**  
저자들은 seven LR `{2e-5, 3e-5, 4e-5, 5e-5, 6e-5, 7e-5, 8e-5}`와 four epoch option `{1, 2, 3, 5, 10}`을 sweep한다. Batch size는 32이고 warmup ratio는 mGTE를 따라 0.06이다. 각 model의 각 task에서 best result를 oracle fashion으로 select한다. 대부분의 model은 task에 따라 varying epoch 수를 가지며, 2e-5 또는 3e-5 range에서 best score를 보였다.

**Embedding Sweep**  
Weller et al. (2025)를 따라 four LR `{1e-4, 3e-4, 5e-4, 7e-4}`를 sweep하고 best one을 사용한다. SentenceTransformers (Reimers and Gurevych, 2019)를 사용해 MS MARCO data (Bajaj et al., 2016)에서 1 epoch 동안 1.25M hard triplet으로 train한다. Data는 `sentence-transformers/msmarco-co-condenser-margin-mse-sym-mnrl-mean-v1`에서 온다. 그 다음 MTEB (Enevoldsen et al., 2025)를 사용해 evaluate하고 best performance를 낸 LR을 select한다. 모든 경우 best는 1e-4 LR이었다. MiniLM만 5e-4였다.

**FoQA and TiQuAD**  
NLU section의 partial sweep을 사용한다. Original sweep에서 best였던 두 LR, `2e-5`와 `3e-5`만 사용하면서 epoch도 vary한다.

## Appendix C Comparison with DeBERTa

Ettin과 ModernBERT 모두 comparable RTD-trained model이 embedding task에서 significantly worse performance를 보인다는 것을 발견했다. 따라서 저자들은 main analysis에서 이를 제외한다.

저자들은 MTEB task에서 mDeBERTa를 실행하여 이를 validate한다. Multilingual benchmark에서 mDeBERTa는 average 42.5를 기록하며, MMBERT의 54.1보다 11 point 이상 낮다. English MTEB v2에서는 48.6을 기록하며, 다시 어떤 comparable model보다도 훨씬 낮다. 우리의 MMBERT small을 포함해도 그렇다. 따라서 RTD-trained model은 classification에서는 잘할 수 있지만, encoder-only model의 main use case인 embedding task를 희생하면서 그렇게 하는 것일 수 있다.

## Appendix D Language Distributions

Language별 data는 Table 9에 있다. 저자들은 각각 0.7, 0.5, 0.3의 값을 갖는 inverse temperature sampling을 사용한다. Page에 90 row만 들어갈 수 있었기 때문에, full data는 GitHub에서 CSV form으로 available하다.

**Table 9: 처음 90개 included language에 대한 language data.** 단위는 billion이고 nearest 100M으로 rounded되었으며, stage percentage를 함께 제시한다. 더 많은 language는 page에 들어가지 않아 GitHub의 full CSV를 참조한다.

| Lang | Pretrain Value | Pretrain % | Mid Value | Mid % | Decay-Eng Value | Decay-Eng % | Decay-Cont Value | Decay-Cont % | Decay-All Value | Decay-All % | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| eng | 686.4 | 34.51 | 73.0 | 12.14 | 18.7 | 17.89 | 13.6 | 13.19 | 11.6 | 10.15 | 803.3 |
| code | 102.0 | 5.13 | 20.0 | 3.33 | 3.3 | 3.12 | 3.3 | 3.15 | 6.3 | 5.51 | 134.8 |
| rus | 115.4 | 5.80 | 30.2 | 5.02 | 2.8 | 2.72 | 3.1 | 2.98 | 3.0 | 2.61 | 154.5 |
| deu | 87.3 | 4.39 | 24.7 | 4.11 | 2.5 | 2.44 | 2.8 | 2.75 | 2.8 | 2.46 | 120.2 |
| spa | 89.8 | 4.51 | 25.2 | 4.19 | 2.5 | 2.38 | 2.7 | 2.62 | 2.7 | 2.37 | 122.8 |
| fra | 79.8 | 4.01 | 23.1 | 3.85 | 2.4 | 2.28 | 2.6 | 2.50 | 2.6 | 2.23 | 110.4 |
| cmn | 103.7 | 5.21 | 27.9 | 4.65 | 2.5 | 2.38 | 2.6 | 2.47 | 2.5 | 2.21 | 139.2 |
| ita | 57.3 | 2.88 | 18.3 | 3.05 | 2.0 | 1.96 | 2.2 | 2.12 | 2.1 | 1.88 | 82.0 |
| por | 46.9 | 2.36 | 16.5 | 2.75 | 1.9 | 1.83 | 2.0 | 1.98 | 2.0 | 1.76 | 69.4 |
| jpn | 58.6 | 2.95 | 18.6 | 3.10 | 2.0 | 1.87 | 2.0 | 1.96 | 2.0 | 1.75 | 83.2 |
| nld | 37.2 | 1.87 | 13.4 | 2.23 | 1.8 | 1.68 | 2.0 | 1.90 | 1.9 | 1.70 | 56.2 |
| pol | 36.5 | 1.84 | 13.2 | 2.20 | 1.7 | 1.65 | 1.9 | 1.86 | 1.9 | 1.68 | 55.3 |
| swe | 18.6 | 0.94 | 8.1 | 1.36 | 1.4 | 1.37 | 1.7 | 1.62 | 1.6 | 1.42 | 31.5 |
| ind | 32.5 | 1.63 | 12.2 | 2.03 | 1.5 | 1.47 | 1.6 | 1.56 | 1.6 | 1.41 | 49.4 |
| kor | 28.4 | 1.43 | 11.1 | 1.84 | 1.5 | 1.39 | 1.5 | 1.47 | 1.5 | 1.31 | 43.9 |
| arb | 21.2 | 1.07 | 9.0 | 1.50 | 1.4 | 1.30 | 1.5 | 1.43 | 1.7 | 1.48 | 34.7 |
| ces | 22.7 | 1.14 | 9.4 | 1.57 | 1.4 | 1.32 | 1.5 | 1.41 | 1.4 | 1.24 | 36.4 |
| tur | 24.9 | 1.25 | 10.1 | 1.68 | 1.4 | 1.32 | 1.4 | 1.40 | 1.4 | 1.25 | 39.3 |
| ukr | 17.5 | 0.88 | 7.8 | 1.30 | 1.3 | 1.22 | 1.4 | 1.39 | 1.4 | 1.25 | 29.4 |
| fas | 23.3 | 1.17 | 9.6 | 1.60 | 1.4 | 1.30 | 1.4 | 1.39 | 1.4 | 1.24 | 37.1 |
| vie | 22.2 | 1.12 | 9.3 | 1.54 | 1.3 | 1.27 | 1.4 | 1.37 | 1.4 | 1.23 | 35.6 |
| ron | 22.4 | 1.12 | 9.3 | 1.55 | 1.3 | 1.26 | 1.4 | 1.32 | 1.4 | 1.25 | 35.8 |
| nob | 20.9 | 1.05 | 8.9 | 1.48 | 1.3 | 1.22 | 1.3 | 1.30 | 1.3 | 1.17 | 33.8 |
| hun | 20.2 | 1.02 | 8.7 | 1.45 | 1.3 | 1.20 | 1.3 | 1.27 | 1.3 | 1.14 | 32.8 |
| fin | 14.9 | 0.75 | 7.0 | 1.16 | 1.2 | 1.12 | 1.3 | 1.24 | 1.3 | 1.10 | 25.5 |
| dan | 19.2 | 0.96 | 8.4 | 1.40 | 1.2 | 1.15 | 1.2 | 1.20 | 1.2 | 1.08 | 31.2 |
| tha | 18.2 | 0.92 | 8.1 | 1.34 | 1.2 | 1.14 | 1.2 | 1.19 | 1.2 | 1.06 | 29.9 |
| ell | 16.4 | 0.83 | 7.5 | 1.25 | 1.2 | 1.12 | 1.2 | 1.19 | 1.2 | 1.05 | 27.5 |
| bul | 12.9 | 0.65 | 6.3 | 1.05 | 1.0 | 0.99 | 1.1 | 1.04 | 1.1 | 0.93 | 22.4 |
| slk | 12.2 | 0.61 | 6.1 | 1.01 | 1.0 | 0.96 | 1.0 | 0.99 | 1.0 | 0.89 | 21.3 |
| hrv | 11.3 | 0.57 | 5.8 | 0.96 | 1.0 | 0.92 | 1.0 | 0.96 | 1.0 | 0.87 | 20.0 |
| srp | 0.0 | 0.00 | 3.8 | 0.63 | 1.0 | 0.92 | 1.0 | 0.93 | 0.9 | 0.82 | 6.7 |
| heb | 8.3 | 0.42 | 4.6 | 0.77 | 0.9 | 0.85 | 0.9 | 0.92 | 0.9 | 0.81 | 15.7 |
| hin | 10.0 | 0.50 | 5.3 | 0.88 | 0.9 | 0.87 | 0.9 | 0.90 | 1.2 | 1.04 | 18.3 |
| lit | 8.8 | 0.44 | 4.8 | 0.80 | 0.9 | 0.83 | 0.9 | 0.86 | 0.9 | 0.78 | 16.2 |
| ekk | 7.0 | 0.35 | 4.1 | 0.68 | 0.8 | 0.79 | 0.9 | 0.84 | 0.8 | 0.74 | 13.7 |
| slv | 7.9 | 0.40 | 4.5 | 0.74 | 0.8 | 0.80 | 0.9 | 0.83 | 0.8 | 0.74 | 14.9 |
| uzn | 0.0 | 0.00 | 2.4 | 0.40 | 0.8 | 0.80 | 0.8 | 0.81 | 0.7 | 0.63 | 4.8 |
| bos | 0.0 | 0.00 | 4.7 | 0.78 | 0.8 | 0.79 | 0.8 | 0.80 | 0.8 | 0.72 | 7.2 |
| ben | 6.5 | 0.33 | 3.9 | 0.64 | 0.8 | 0.74 | 0.8 | 0.79 | 0.9 | 0.78 | 12.8 |
| cat | 0.0 | 0.00 | 4.4 | 0.74 | 0.8 | 0.77 | 0.8 | 0.77 | 0.8 | 0.70 | 6.8 |
| zsm | 6.3 | 0.32 | 3.8 | 0.63 | 0.7 | 0.72 | 0.8 | 0.75 | 0.8 | 0.73 | 12.4 |
| lvs | 6.2 | 0.31 | 3.7 | 0.62 | 0.8 | 0.72 | 0.8 | 0.75 | 0.8 | 0.66 | 12.2 |
| azj | 4.8 | 0.24 | 3.1 | 0.52 | 0.7 | 0.66 | 0.7 | 0.69 | 0.7 | 0.65 | 10.0 |
| als | 0.0 | 0.00 | 2.9 | 0.49 | 0.7 | 0.65 | 0.7 | 0.65 | 0.6 | 0.54 | 4.9 |
| kaz | 3.0 | 0.15 | 2.2 | 0.37 | 0.6 | 0.56 | 0.6 | 0.61 | 0.6 | 0.54 | 7.0 |
| tam | 3.1 | 0.15 | 2.3 | 0.38 | 0.6 | 0.56 | 0.6 | 0.60 | 0.7 | 0.61 | 7.2 |
| urd | 3.6 | 0.18 | 2.6 | 0.43 | 0.6 | 0.58 | 0.6 | 0.60 | 0.9 | 0.74 | 8.3 |
| kat | 2.5 | 0.13 | 1.9 | 0.32 | 0.5 | 0.51 | 0.6 | 0.56 | 0.6 | 0.50 | 6.1 |
| isl | 0.0 | 0.00 | 2.1 | 0.35 | 0.6 | 0.53 | 0.6 | 0.53 | 0.5 | 0.44 | 3.7 |
| mkd | 2.6 | 0.13 | 2.0 | 0.33 | 0.5 | 0.50 | 0.5 | 0.53 | 0.5 | 0.47 | 6.2 |
| afr | 2.7 | 0.13 | 2.1 | 0.34 | 0.5 | 0.50 | 0.5 | 0.52 | 0.5 | 0.46 | 6.3 |
| tel | 2.1 | 0.10 | 1.7 | 0.29 | 0.5 | 0.48 | 0.5 | 0.52 | 0.6 | 0.49 | 5.4 |
| mya | 1.8 | 0.09 | 1.6 | 0.26 | 0.5 | 0.48 | 0.5 | 0.51 | 0.5 | 0.42 | 4.9 |
| ary | 0.0 | 0.00 | 2.1 | 0.35 | 0.5 | 0.51 | 0.5 | 0.51 | 0.5 | 0.45 | 3.7 |
| bel | 0.0 | 0.00 | 1.8 | 0.29 | 0.5 | 0.50 | 0.5 | 0.51 | 0.4 | 0.39 | 3.3 |
| mar | 2.6 | 0.13 | 2.0 | 0.34 | 0.5 | 0.48 | 0.5 | 0.50 | 0.5 | 0.48 | 6.2 |
| fil | 2.6 | 0.13 | 2.0 | 0.34 | 0.5 | 0.48 | 0.5 | 0.50 | 0.5 | 0.44 | 6.1 |
| glg | 2.2 | 0.11 | 1.8 | 0.30 | 0.5 | 0.47 | 0.5 | 0.49 | 0.5 | 0.44 | 5.5 |
| mal | 2.0 | 0.10 | 1.7 | 0.28 | 0.5 | 0.45 | 0.5 | 0.49 | 0.6 | 0.49 | 5.2 |
| npi | 2.5 | 0.13 | 2.0 | 0.33 | 0.5 | 0.47 | 0.5 | 0.49 | 0.5 | 0.44 | 6.0 |
| lat | 0.0 | 0.00 | 1.4 | 0.24 | 0.5 | 0.45 | 0.5 | 0.45 | 0.4 | 0.34 | 2.7 |
| bod | 0.0 | 0.00 | 0.8 | 0.13 | 0.5 | 0.45 | 0.5 | 0.45 | 0.2 | 0.21 | 1.9 |
| khk | 1.7 | 0.08 | 1.5 | 0.24 | 0.4 | 0.43 | 0.5 | 0.44 | 0.4 | 0.37 | 4.4 |
| pan | 0.0 | 0.00 | 1.2 | 0.20 | 0.4 | 0.43 | 0.4 | 0.44 | 0.4 | 0.33 | 2.5 |
| gmh | 0.0 | 0.00 | 1.6 | 0.26 | 0.4 | 0.43 | 0.4 | 0.43 | 0.4 | 0.37 | 2.9 |
| guj | 1.7 | 0.09 | 1.5 | 0.26 | 0.4 | 0.41 | 0.4 | 0.43 | 0.5 | 0.39 | 4.6 |
| anp | 0.0 | 0.00 | 1.6 | 0.27 | 0.4 | 0.42 | 0.4 | 0.42 | 0.4 | 0.38 | 2.9 |
| hye | 0.0 | 0.00 | 1.2 | 0.19 | 0.4 | 0.41 | 0.4 | 0.41 | 0.3 | 0.30 | 2.4 |
| rmy | 0.0 | 0.00 | 1.0 | 0.17 | 0.4 | 0.40 | 0.4 | 0.41 | 0.3 | 0.28 | 2.2 |
| eus | 0.0 | 0.00 | 1.4 | 0.23 | 0.4 | 0.40 | 0.4 | 0.40 | 0.4 | 0.34 | 2.6 |
| kan | 0.0 | 0.00 | 1.4 | 0.23 | 0.4 | 0.39 | 0.4 | 0.39 | 0.4 | 0.35 | 2.6 |
| cym | 0.0 | 0.00 | 1.1 | 0.18 | 0.4 | 0.39 | 0.4 | 0.39 | 0.3 | 0.30 | 2.2 |
| khm | 1.4 | 0.07 | 1.3 | 0.21 | 0.4 | 0.38 | 0.4 | 0.39 | 0.4 | 0.34 | 3.9 |
| swh | 1.3 | 0.06 | 1.2 | 0.20 | 0.4 | 0.37 | 0.4 | 0.38 | 0.4 | 0.33 | 3.7 |
| sin | 1.2 | 0.06 | 1.1 | 0.19 | 0.4 | 0.36 | 0.4 | 0.38 | 0.8 | 0.66 | 3.9 |
| ars | 0.0 | 0.00 | 1.2 | 0.20 | 0.4 | 0.37 | 0.4 | 0.37 | 0.4 | 0.32 | 2.3 |
| nno | 0.0 | 0.00 | 1.1 | 0.19 | 0.4 | 0.35 | 0.4 | 0.35 | 0.3 | 0.30 | 2.2 |
| bew | 0.0 | 0.00 | 1.1 | 0.19 | 0.4 | 0.35 | 0.4 | 0.35 | 0.3 | 0.30 | 2.2 |
| ory | 0.0 | 0.00 | 0.9 | 0.15 | 0.4 | 0.34 | 0.4 | 0.35 | 0.3 | 0.26 | 1.9 |
| kir | 0.0 | 0.00 | 1.0 | 0.17 | 0.4 | 0.34 | 0.4 | 0.34 | 0.3 | 0.28 | 2.1 |
| arz | 0.0 | 0.00 | 1.1 | 0.18 | 0.3 | 0.33 | 0.3 | 0.33 | 0.3 | 0.30 | 2.1 |
| gle | 1.0 | 0.05 | 1.0 | 0.17 | 0.3 | 0.32 | 0.3 | 0.33 | 0.3 | 0.30 | 3.0 |
| tgk | 0.0 | 0.00 | 1.0 | 0.17 | 0.3 | 0.32 | 0.3 | 0.33 | 0.3 | 0.28 | 2.0 |
| som | 0.0 | 0.00 | 1.0 | 0.17 | 0.3 | 0.32 | 0.3 | 0.32 | 0.3 | 0.28 | 2.0 |
| amh | 0.0 | 0.00 | 0.7 | 0.11 | 0.3 | 0.32 | 0.3 | 0.32 | 0.2 | 0.21 | 1.6 |
| pbt | 0.9 | 0.04 | 0.9 | 0.16 | 0.3 | 0.31 | 0.3 | 0.32 | 0.3 | 0.29 | 2.8 |
| gsw | 0.0 | 0.00 | 0.9 | 0.15 | 0.3 | 0.31 | 0.3 | 0.32 | 0.3 | 0.25 | 1.8 |
| tat | 0.0 | 0.00 | 0.9 | 0.15 | 0.3 | 0.31 | 0.3 | 0.31 | 0.3 | 0.29 | 1.9 |
| hif | 0.0 | 0.00 | 0.8 | 0.14 | 0.3 | 0.30 | 0.3 | 0.31 | 0.3 | 0.26 | 1.8 |
| Total | 1989.0 | 100.00 | 600.8 | 100.00 | 104.4 | 100.00 | 103.3 | 100.00 | 114.2 | 100.00 | 2911.8 |
