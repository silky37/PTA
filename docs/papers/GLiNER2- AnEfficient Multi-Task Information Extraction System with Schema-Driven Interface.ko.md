# GLiNER2: Schema-Driven Interface를 갖춘 Efficient Multi-Task Information Extraction System

Urchade Zaratiana, Gil Pasternak, Oliver Boyd, George Hurn-Maloney, Ash Lewis  
Fastino AI  
{uz,gil,o8,g,ash}@fastino.ai

## Abstract

Information extraction (IE)는 수많은 NLP application의 근본이지만, 기존 solution은 서로 다른 task마다 specialized model을 요구하거나 computationally expensive한 large language model에 의존하는 경우가 많다. 우리는 original GLiNER architecture를 확장하여 named entity recognition, text classification, hierarchical structured data extraction을 하나의 efficient model 안에서 지원하는 unified framework인 GLiNER2를 제시한다. Pretrained transformer encoder architecture 위에 구축된 GLiNER2는 CPU efficiency와 compact size를 유지하면서, intuitive schema-based interface를 통해 multi-task composition을 도입한다. 우리의 experiment는 extraction 및 classification task 전반에서 competitive performance를 보이며, LLM-based alternative와 비교해 deployment accessibility가 상당히 개선됨을 보여준다. 우리는 pretrained model 및 documentation과 함께 GLiNER2를 pip-installable open-source library로 release한다. 주소는 github.com/fastino-ai/GLiNER2이다.

## 1 Introduction

Information extraction (IE) (Okurowski, 1993; Weischedel et al., 1996)는 unstructured text에서 structured information을 identify하고 extract하는 것으로, natural language processing에서 가장 fundamental하면서 practical하게 중요한 task 중 하나이다. Large language models (OpenAI, 2024)는 다양한 IE task에서 remarkable capability를 보였지만 (Wang et al., 2025; Han et al., 2024), deployment 측면에서는 accessibility와 adoption을 제한하는 significant practical challenge를 제시한다. 더 작은 model들 (Touvron et al., 2023; Jiang et al., 2023; Yang et al., 2025), 예를 들어 Llama-2-7b도 reasonable inference speed를 달성하려면 GPU acceleration이 필요하므로, production use에서 CPU-based deployment는 prohibitively slow해진다. GPU resource의 availability는 resource constraint 아래에서 운영되는 organization과 researcher에게 barrier가 될 수 있다.

Computational requirement를 넘어, LLM은 추가적인 deployment challenge를 제시한다. 최근 몇 년 동안 API cost가 크게 감소했지만, 특히 personally identifiable information (PII), financial record, proprietary business information을 포함하는 sensitive data를 처리할 때 privacy와 security concern이 심각할 수 있다 (Shanmugarasa et al., 2025; Wu et al., 2025). Healthcare, finance, government sector의 많은 organization은 data sovereignty를 유지하고 GDPR, HIPAA 또는 industry-specific compliance requirement를 준수하기 위해 on-premises deployment를 요구한다 (Lareo, 2023; Zhang et al., 2024; CNIL, 2024). 더 나아가 API usage와 관련된 recurring cost는 researcher, startup, developing countries의 practitioner에게 여전히 prohibitive할 수 있으며, advanced NLP capability에 대한 inequitable access를 만들 수 있다. 우리의 goal은 information extraction의 context에서 이러한 issue를 구체적으로 해결하는 것이다.

GLiNER (Zaratiana et al., 2024)는 이러한 fundamental limitation을 named entity recognition (NER) task에 대해 구체적으로 해결하기 위해 제안되었다. GLiNER는 diverse, LLM-annotated dataset (Zhou et al., 2024; Bogdanov et al., 2024)에서 training된 small transformer encoder architecture를 사용해 zero-shot NER를 가능하게 함으로써 paradigm shift를 도입했다. 이 approach는 contemporary LLM과 match하거나 surpass하는 performance를 달성하면서도, GPU를 요구하지 않고 standard CPU hardware에서 효율적으로 실행되는 remarkable result를 냈다. 또한 500 million 미만의 parameter count를 유지하여 edge computing scenario, resource-constrained environment, privacy-sensitive application에서 deployment를 가능하게 했다. GLiNER는 PII redaction domain에서 특히 traction을 얻었다 (Segbroeck, 2024; Presidio, 2024). Competitive performance, CPU efficiency, straightforward local deployment의 조합이 sensitive data를 다루는 데 이상적인 solution이었기 때문이다.

**Table 1: System category 전반의 comprehensive comparison.** `✓`는 full support, `∼`는 partial/limited support, `✗`는 no support를 의미한다.

| Characteristic | GLiNER | GLiNER2 | Open LLMs | Closed LLMs |
|---|---|---|---|---|
| Scope | NER only | Various IE & Classification | General | General |
| Label description | ✗ | ✓ | ✓ | ✓ |
| CPU Deployment | ✓ | ✓ | ✗ | ✗ |
| Privacy Preserving | ✓ | ✓ | ✓ | ✗ |
| No API Costs | ✓ | ✓ | ✓ | ✗ |
| Fine-tuning Support | ✓ | ✓ | ✓ | ∼ |
| Parameters | 195M | 205M | 7B-175B | Unknown |
| Model Architecture | Encoder | Encoder | Decoder | Decoder |
| Context Length | 512 tokens | 2048 tokens | 2K-1M tokens | 8K-10M tokens |
| License Type | Apache 2.0 | Apache 2.0 | Various | Proprietary |
| Commercial Use | ✓ | ✓ | ∼ | ✓ |

GLiNER release 이후, 서로 다른 information extraction task를 위한 여러 specialized adaptation이 등장했다. GLiREL (Boylan et al., 2025)은 approach를 relation extraction으로 확장했고, GLiClass (Knowledgator, 2025)는 zero-shot text classification에 맞게 adapt했다. Domain-specific variant에는 biomedical entity recognition을 위한 GLiNER-BioMed (Yazdani et al., 2025), entity type description을 통해 lightweight biomedical NER를 수행하는 OpenBioNER (Cocchieri et al., 2025), French document-level relation extraction을 위한 GLiDRE (Armingaud, 2025)가 포함된다. 그러나 각 adaptation은 별도의 model development와 deployment를 요구했으며, practitioner가 comprehensive information extraction pipeline을 위해 여러 specialized model을 필요로 하게 만드는 fragmentation으로 이어졌다.

이 work에서 우리는 predecessor의 focused capability를 universal information extraction system으로 변환하는 Python library인 GLiNER2를 소개한다. GLiNER, GLiREL, GLiClass 같은 separate model을 요구하는 대신, GLiNER2는 entity recognition, structured extraction, text classification을 single architecture 안에서 unify한다. GLiNER2는 CPU에서 실행되는 core efficiency를 유지하면서, simple NER를 넘어 functionality를 크게 확장한다. Natural language type description과 nested/overlapping span을 지원하는 entity recognition, configurable single 또는 multi-label output을 가진 document-level classification, parent-child relationship과 repeated pattern을 capture하는 complex extraction schema를 지원한다. Library의 Python API는 developer가 extraction schema를 declarative하게 define하고, single inference call 안에서 multiple task를 compose하며, 몇 줄의 code만으로 model을 deploy할 수 있게 한다. 이러한 capability를 unify함으로써 GLiNER2는 여러 specialized model을 하나의 efficient solution으로 대체한다. GLiNER2는 pip installation (`pip install gliner2`)으로 사용할 수 있고, pretrained weight는 Hugging Face에 host되어 있으며, Apache 2.0 license로 release된다.

## 2 System design

우리 architecture는 original GLiNER (Zaratiana et al., 2024)의 foundational design principle 위에 구축된다. Original GLiNER는 zero-shot named entity recognition을 위해 pretrained transformer encoder (Devlin et al., 2019; He et al., 2023)에 entity type을 prompt한다. 우리는 이 prompting approach를 multiple information extraction task를 포괄하는 더 complex한 schema를 처리하도록 확장한다. Core innovation은 carefully designed prompt template을 통해 다양한 extraction task를 가능하게 하는 unified input formulation에 있다. General input format은 다음과 같다.

```text
[Task Prompt] ⊕ [SEP] ⊕ [Input Text]
```

여기서 `⊕`는 concatenation을 나타낸다. `[Task Prompt]`는 무엇을 extract할지 specify한다. 예를 들어 `"person, location"` 같은 entity type이나 `"positive, negative"` 같은 class label이다. `[SEP]`는 special separator token이고, `[Input Text]`는 분석될 text로, text token sequence `x1, x2, ..., xN`이다. 각 extraction type의 complete task prompt format은 Appendix A에 자세히 나와 있다.

GLiNER2는 다음 task로 구성된다.

- **Entity Recognition:** Label과 함께 entity type description을 지원하여 natural language definition을 통해 더 rich한 semantic understanding을 가능하게 한다.
- **Hierarchical Structure Extraction:** Entity와 attribute 사이의 parent-child relationship을 capture하는 structured schema를 도입하여 complex nested information의 extraction을 가능하게 한다.
- **Text Classification:** Label description과 함께 single-label 및 multi-label을 모두 지원하는 text classification capability를 추가한다.
- **Task Composition:** 가장 중요하게는 single forward pass 안에서 multiple extraction task를 compose할 수 있게 하여, shared contextual understanding을 활용한 simultaneous entity recognition, text classification, structured extraction을 가능하게 한다.

이 unified approach는 original GLiNER의 efficiency advantage를 유지하면서, diverse information extraction scenario를 처리하도록 capability를 크게 확장한다. Detailed architectural specification과 mathematical formulation은 Appendix A에 제공된다.

## 3 Experiments

### 3.1 Training Data

우리는 real-world document와 synthetic data를 결합한 254,334 example에서 model을 training했으며, entity recognition, hierarchical extraction, classification task를 balanced coverage로 포함했다. Real-world set은 news article, Wikipedia, legal text, PubMed abstract, ArXiv paper에서 온 135,698 document로 구성되어 있으며, 다양한 writing style과 entity type을 represent한다. 모든 document는 task-specific prompt를 사용해 GPT-4o로 자동 annotation되었고 quality를 위해 validated되었다. Gap을 해소하고 robustness를 개선하기 위해, email thread, text message, professional document, social media post, transactional data, domain-specific text 등 common business and personal use case를 target으로 GPT-4o를 사용해 118,636개의 synthetic example을 생성했다. 각 synthetic example은 effective multi-task learning을 지원하기 위해 모든 task에 대한 complete annotation을 포함한다. Full dataset statistics와 distribution은 Appendix B.1에 제공된다.

### 3.2 Results

우리 approach의 effectiveness를 평가하기 위해 text classification과 named entity recognition 모두에 대해 standard benchmark에서 comprehensive zero-shot evaluation을 수행했다. Hierarchical structure extraction은 이 task type을 위한 established zero-shot benchmark가 없기 때문에 evaluate하지 않았으며, 이는 future work에서 다룰 계획이다. 모든 baseline model과 evaluation protocol의 detail은 Appendix B에 제공된다.

우리는 sentiment (SST-2, IMDB), intent (SNIPS, Banking77, Amazon-Intent), topic classification (AG News, 20 Newsgroups)을 포괄하는 7개 public benchmark에서 zero-shot classification을 evaluate한다. GLiNER2는 open-source baseline 중 가장 높은 average accuracy를 달성하며, GLiClass를 5개 dataset에서, DeBERTa-v3를 3개 dataset에서 outperform한다. 특히 intent classification에서 잘 작동하여 SNIPS에서 0.83, Banking77에서 0.70을 기록했다. 이는 DeBERTa의 0.77 및 0.42와 비교된다. Amazon-Intent와 20 Newsgroups에서는 GLiNER2가 DeBERTa-v3보다 약간 뒤처지지만 각각 6 point와 5 point 차이이며, Table 4에 보이는 것처럼 GLiNER2는 significantly faster하다. Sentiment benchmark에서 GLiNER2는 0.86-0.87을 기록해 DeBERTa-v3의 0.89-0.92에 가깝고 GPT-4o와 10 point 이내이다. GPT-4o가 모든 task에서 앞서지만, 그 superior performance는 훨씬 larger scale과 diverse text corpus에 대한 extensive pretraining을 고려하면 예상되는 결과이다. 전반적으로 GLiNER2는 다양한 classification setting에서 competitive accuracy를 제공하고 task-specific baseline과 large proprietary model 사이의 gap을 일관되게 좁힌다.

**Table 2: 다양한 benchmark에서의 zero-shot text classification performance.**

| Dataset | Task Type | # Labels | GPT-4o | GLiClass | DeBERTa-v3 | GLiNER2 |
|---|---|---:|---:|---:|---:|---:|
| SNIPS | Intent | 7 | 0.97 | 0.80 | 0.77 | 0.83 |
| Banking77 | Intent | 77 | 0.78 | 0.21 | 0.42 | 0.70 |
| Amazon Intent | Intent | 31 | 0.72 | 0.51 | 0.59 | 0.53 |
| SST-2 | Sentiment | 2 | 0.94 | 0.90 | 0.92 | 0.86 |
| IMDB | Sentiment | 2 | 0.95 | 0.92 | 0.89 | 0.87 |
| AG News | Topic | 4 | 0.85 | 0.68 | 0.68 | 0.74 |
| 20 Newsgroups | Topic | 20 | 0.68 | 0.36 | 0.54 | 0.49 |
| Average | - | - | 0.84 | 0.63 | 0.69 | 0.72 |

NER evaluation에서는 CrossNER benchmark (Liu et al., 2020)를 사용한다. 이는 AI, Literature, Music, Politics, Science의 5개 specialized domain 전반에서 zero-shot generalization을 측정한다. Table 3에 보인 것처럼 GLiNER2는 overall F1 score에서 GPT-4o와 거의 match한다 (0.590 vs. 0.599). 또한 AI (0.526 vs. 0.547)와 Literature (0.564 vs. 0.561)에서 높은 score를 달성한다. GLiNER2는 Science와 Music 같은 category에서 GLiNER-M보다 뒤처지지만, Politics에서는 0.679의 strong performance를 유지하며 diverse entity type 전반의 robustness를 시사한다. GLiNER2가 multiple task를 지원하는 general-purpose model이라는 점을 고려하면, dedicated entity recognition system과 비교해 modest drop-off만 보이는 이 수준의 NER performance는 unified architecture의 effectiveness를 보여준다.

**Table 3: CrossNER benchmark에서의 zero-shot F1 score.**

| Dataset | GPT-4o | GLiNER-M | GLiNER2 |
|---|---:|---:|---:|
| AI | 0.547 | 0.518 | 0.526 |
| Literature | 0.561 | 0.597 | 0.564 |
| Music | 0.736 | 0.694 | 0.632 |
| Politics | 0.632 | 0.686 | 0.679 |
| Science | 0.518 | 0.581 | 0.547 |
| Average | 0.599 | 0.615 | 0.590 |

### 3.3 Efficiency

우리는 label 수가 다른 text classification task에서 inference latency를 측정하여 GLiNER2의 computational efficiency를 evaluate한다. GPT-4o는 OpenAI API를 사용하고, 다른 모든 model은 CPU에서 evaluate된다. Table 4는 classification label 수가 달라질 때의 latency measurement를 millisecond 단위로 제시한다. GLiNER2는 GLiClass와 comparable한 latency를 달성하면서 DeBERTa-based zero-shot classification보다 significantly better한 performance를 제공하여 strong computational efficiency를 보인다. 핵심 advantage는 DeBERTa와 비교할 때 분명해진다. DeBERTa는 각 label마다 separate forward pass를 수행하므로 label 수에 따라 linear scaling이 발생하고 latency가 크게 높아진다. 20 labels에서는 6.8배 느리다. 반대로 GLiNER2는 single forward pass에서 모든 label을 동시에 처리하므로 label count와 관계없이 consistent performance를 유지한다. GLiNER2와 GLiClass는 standard CPU hardware에서 실행되면서 GPT-4o 대비 약 2.6배 speedup을 달성하며, latency와 computational resource가 critical consideration인 production deployment scenario에서 compact specialized model의 practical advantage를 보여준다.

**Table 4: Label 수에 따른 text classification의 CPU Latency (ms) comparison.**

| #L | GPT-4o | DeBERTa | GLiClass | GLiNER2 |
|---:|---:|---:|---:|---:|
| 5 | 358 | 1714 | 137 | 130 |
| 10 | 382 | 3404 | 131 | 132 |
| 20 | 425 | 6758 | 140 | 163 |
| 50 | 463 | 16897 | 190 | 208 |
| x | 1.00x | 0.10x | 2.75x | 2.62x |

## 4 Artifacts

### 4.1 Python Package

우리는 intuitive API를 통해 GLiNER2에 접근할 수 있게 하는 Python package를 제공한다. `gliner2` library는 pip로 쉽게 설치할 수 있으며, model distribution과 loading을 위해 Hugging Face ecosystem과 seamless integration을 제공한다. Model은 standard `.from_pretrained` method를 사용해 load할 수 있고, convenient access를 위해 weight는 Hugging Face Hub에 host된다.

**Figure 1: Model loading.**

```python
# Installation: pip install gliner2
from gliner2 import GLiNER2

# Load from Hugging Face
extractor = GLiNER2.from_pretrained("gliner/gliner2-base")
```

**Named Entity Recognition**  
Named entity recognition은 서로 다른 use case와 complexity level을 수용하기 위해 multiple approach로 수행될 수 있다. 가장 simple한 method는 input text와 target entity type list만 요구한다. 또한 user는 dictionary format을 사용해 natural language description이 있는 entity type을 제공할 수 있다. 이때 key는 entity type을 represent하고 value는 model이 extraction target을 더 잘 이해하도록 돕는 descriptive text를 포함한다. Process와 다양한 usage pattern은 Figure 2에 illustration되어 있다.

**Figure 2: Simple 및 enhanced approach를 사용한 Named Entity Recognition용 GLiNER2.**

```python
text = "Apple Inc. CEO Tim Cook announced new products in Cupertino."
entities = ["company", "person", "location", "product"]
results = extractor.extract_entities(text, entities)

entity_descriptions = {
    "company": "Business organizations and corporations",
    "person": "Names of individuals including executives",
    "location": "Geographical places including cities",
}
results = extractor.extract_entities(text, entity_descriptions)
```

**Hierarchical Structure Extraction**  
Hierarchical structure extraction은 Figure 3에 보인 것처럼 schema를 define하여 수행된다. Schema는 GLiNER2의 field specification syntax를 사용하여 multiple child field를 포함하는 parent entity, 즉 structure를 define한다. 각 field는 `field_name::type::description` pattern을 따른다. 여기서 `type`은 single value의 경우 `str`, multiple value의 경우 `list`를 specify한다. Field는 `field_name::[option1|option2]::type` format을 통해 choice constraint를 포함할 수 있으며, category field가 electronics, software, hardware로 제한되는 것이 예이다.

**Figure 3: Field constraint와 description을 갖춘 hierarchical structure extraction.**

```python
product_schema = {
    "product": [
        "name::str::Product name and model",
        "price::str::Product cost",
        "features::list::Key product features",
        "category::[electronics|software|hardware]::str",
    ]
}
results = extractor.extract_json(text, product_schema)
```

Framework는 complex extraction scenario를 위해 single schema 안에서 multiple structure를 지원한다. 예를 들어 Figure 4는 user가 single query 안에서 `product`와 `company`라는 두 structure를 define하는 방법을 보여준다. 이를 통해 product detail (name과 price)과 company information (name과 headquarters)을 동시에 extract할 수 있으며, 모두 single forward pass에서 효율적으로 처리된다.

**Figure 4: Single schema 안에서 multiple hierarchical structure composing.**

```python
multi_schema = {
    "product": [
        "name::str",
        "price::str",
    ],
    "company": [
        "name::str",
        "headquarters::list",
    ],
}
results = extractor.extract_json(text, multi_schema)
```

**Text Classification**  
NER와 마찬가지로 text classification functionality는 다양한 application requirement를 수용하기 위해 streamlined interface와 highly customizable interface를 모두 제공한다. Quick deployment의 경우 user는 Figure 5의 첫 번째 example처럼 input text와 task name, 예를 들어 `"sentiment"`를 classification label list에 mapping하는 dictionary만 제공하면 된다. 더 sophisticated한 application을 위해 library는 label description과 multi-label classification capability를 포함한 extensive customization option을 지원한다. Multi-label classification이 enabled되면 model은 multiple simultaneous label assignment를 허용하기 위해 sigmoid activation을 적용하며, single-label task는 mutually exclusive prediction을 위해 softmax normalization을 사용한다.

**Figure 5: Simple 및 advanced configuration option을 갖춘 text classification.**

```python
text = "This movie was absolutely fantastic! Great acting and plot."
labels = ["positive", "negative", "neutral"]
results = extractor.classify_text(text, {"sentiment": labels})

tasks = {
    "aspects": {
        "labels": ["acting", "plot", "visuals", "music"],
        "multi_label": True,
        "descriptions": {
            "acting": "Quality of character performances",
            "plot": "Story structure and narrative",
            "visuals": "Cinematography and visual effects",
            "music": "Soundtrack and audio design",
        },
    }
}
results = extractor.classify_text(text, tasks)
```

Library는 Figure 6에서 demonstrated된 것처럼 single call 안에서 multiple classification task를 지원한다. 각 classification task는 label description과 multi-label setting 같은 feature를 통해 독립적으로 customize될 수 있다.

**Figure 6: Simultaneous multi-task classification.**

```python
results = extractor.classify_text(text, {
    "sentiment": ["positive", "negative", "neutral"],
    "genre": ["comedy", "drama", "action", "thriller"],
})
```

**Task Composition**  
Library의 key feature는 single unified framework 안에서 multiple extraction task를 효율적으로 compose할 수 있는 ability이다. Figure 8은 one inference call 안에서 entity recognition, text classification, structured extraction을 seamless하게 combine하는 comprehensive schema를 construct하는 방법을 demonstrate한다.

**Figure 7: Hierarchical structure extraction을 보여주는 GLiNER2 Gradio demo interface.** Demo는 input text, schema, output panel을 통해 product field를 extract하는 web interface를 보여준다.

**Figure 8: 모든 extraction type을 combine하는 comprehensive task composition.**

```python
text = """Apple Inc. CEO Tim Cook announced the new iPhone 15 Pro
at $999 in Cupertino yesterday. The device features advanced
camera technology and 5G connectivity. This is fantastic news
for tech enthusiasts! Contact sales@apple.com for inquiries."""

schema = (extractor.create_schema()
    .entities(["person", "company", "product", "location", "price"])
    .classification("sentiment", ["positive", "negative", "neutral"])
    .classification("urgency", ["low", "medium", "high"])
    .structure("product_info")
    .field("name", dtype="str", description="Product name")
    .field("price", dtype="str", description="Product cost")
    .field("features", dtype="list", description="Key features")
    .field("company", dtype="str", description="Manufacturer")
)
results = extractor.extract(text, schema)
```

### 4.2 Interactive Gradio Demo

우리는 user가 code를 작성하지 않고 GLiNER2와 interact할 수 있게 하는 web-based demonstration interface를 제공한다. Demo는 entity type, classification label, description, 기타 parameter를 실시간으로 experiment할 수 있게 한다. Interface는 GLiNER2의 core capability에 해당하는 세 tab으로 구성된다. Figure 7은 hierarchical structure extraction tab을 보여주며, 여기서 user는 multiple field와 data type을 갖춘 schema를 define하여 text에서 structured information을 extract할 수 있다.

## 5 Related Work

여러 framework가 서로 다른 domain과 approach 전반에서 information extraction task를 다루어 왔다.

**Traditional NLP Libraries:** spaCy (Honnibal et al., 2020), Stanford CoreNLP (Manning et al., 2014), Stanza (Qi et al., 2020)는 named entity recognition, part-of-speech tagging, dependency parsing을 위한 comprehensive toolkit을 제공한다. 그러나 이러한 framework는 각 task마다 separate model을 요구하고 unified architecture가 없으며, unseen label로 generalize하지 못하는 경우가 많다.

**LLM-based Extraction:** XNLP (Fei et al., 2024)는 prompting strategy를 통해 diverse IE task에 large language model을 사용하는 것을 demonstrate했고, NuExtract (NuMind, 2024)는 JSON extraction을 위한 fine-tuning에 focus했다. 이러한 approach는 strong performance를 달성하지만 significant computational resource와 GPU inference를 요구한다.

**Encoder-based Approaches:** GLiNER (Zaratiana et al., 2024)는 zero-shot named entity recognition을 위해 synthetic data에서 fine-tuned된 pretrained encoder를 활용하는 efficient paradigm을 도입하여, competitive accuracy와 fast CPU inference를 달성했다. 이 approach는 text classification을 위한 GLiClass (Knowledgator, 2025), zero-shot relation extraction을 위한 GLiREL (Boylan et al., 2025) 등 subsequent work에 inspiration을 주었다. GLiNER2는 compact encoder-based model의 computational advantage를 유지하면서 single efficient framework 안에 multiple task를 integrate하고 multi-task composition을 가능하게 함으로써 이 line of work를 확장한다.

## 6 Conclusion

우리는 entity recognition, text classification, hierarchical extraction을 하나의 CPU-efficient model로 unify하는 GLiNER2를 제시했다. Task마다 separate model을 요구하는 existing approach와 달리, GLiNER2는 declarative schema를 통해 multi-task extraction을 가능하게 하면서도 practical deployment를 위해 500M 미만의 parameter를 유지한다. 우리는 GLiNER2를 Apache 2.0 license 아래 open-source Python library로 release하며, pretrained weight는 Hugging Face에 제공한다. Efficiency와 versatility를 결합함으로써, 우리의 library가 research와 production use 모두에서 advanced information extraction을 accessible하게 만들기를 기대한다.

## Appendix A Architecture Details

**Special Token Vocabulary**  
우리 architecture는 learned special token set을 사용하며, 각 token은 specific semantic role을 수행한다.

- `[P]` (Prompt): Task specification의 시작을 mark하며, subsequent token을 task metadata로 interpret하도록 model에 signal을 준다.
- `[E]` (Entity): NER task에서 각 entity type 앞에 위치하여 entity category별 distinct embedding을 만든다.
- `[C]` (Child/Component): Hierarchical structure에서 attribute field를 나타내고 parent-child relationship을 establish한다.
- `[L]` (Label): Classification option을 denote하며, 각 label은 scoring을 위한 unique embedding을 받는다.
- `[SEP]` (Separator): Task specification과 content 사이의 information leakage를 방지하기 위해 서로 다른 input segment를 delimit한다.

이 token들은 random하게 initialized되고 training 중 learned되며, model이 task-specific representation을 develop할 수 있게 한다.

**Named Entity Recognition**  
NER task는 다음 input format을 따른다.

```text
[P] entities ([E] e1 [E] e2 ... [E] en) [SEP] x1,x2,...,xN
```

Extraction 중 각 `[E]` token은 entity type을 represent하는 embedding을 생성한다. Model은 maximum width까지 가능한 모든 text span의 representation을 만들고, 다음을 사용해 span-entity pair 사이의 matching score를 compute한다.

```text
score(si, ej) = sim(hsi, hej)       (1)
```

여기서 `hsi`는 span representation이고, `hej`는 entity type embedding이며, `sim(·, ·)`은 sigmoid activation이 적용된 dot product이다.

예를 들어 `[P] entities ([E] person [E] location)`과 text `"John works in Paris"`가 주어지면, 모든 span candidate, 예를 들어 `"John"`, `"works"`, `"Paris"`, `"works in"`이 entity type embedding, 즉 각 `[E]` token의 representation과 score된다. 어떤 entity type에 대해서든 predicted probability가 0.5를 넘는 span이 entity로 selected된다.

**Hierarchical Structure Extraction**  
Hierarchical extraction은 다음 format을 사용한다.

```text
[P] parent ([C] a1 [C] a2 ... [C] am) [SEP] x1,x2,...,xN
```

Process는 두 stage로 작동한다. 먼저 MLP가 `[P]` token embedding을 처리하여 text 안의 parent entity instance 수 `K`를 predict한다. 이 MLP는 count 0-19에 대한 20-class classification을 수행하며, training 중 ground-truth instance count를 사용해 training된다. 그 다음 model은 learned occurrence ID embedding에 `[C]` token embedding을 condition하여 각 attribute에 대해 `K`개의 distinct representation을 생성한다. 구체적으로 각 instance `k ∈ {1,...,K}`에 대해 model은 base `[C]` embedding과 training 중 learned된 occurrence-specific embedding을 combine하여 instance-attribute pair마다 unique representation을 생성한다. 이 `K × m` representation은 NER와 동일한 scoring mechanism을 사용해 text span과 match되며, 각 instance가 separate attribute value를 유지하도록 보장한다.

다음 structured extraction task를 고려하자.

```text
[P] product ([C] name [C] price)
```

Input text `"iPhone costs $999. Galaxy is $899."`가 주어지면 model은 이를 세 단계로 처리한다.

1. **Count Prediction:** MLP count predictor가 `[P]` token embedding을 처리하고 `K = 2`를 output하여 text에 두 product instance가 있음을 나타낸다.
2. **Representation Generation:** Count embedding layer가 각 attribute field에 대해 `K` set의 conditioned representation을 생성한다. 이는 `[C] name`에 대해 두 distinct embedding, `[C] price`에 대해 두 distinct embedding을 만들며, 각 pair는 하나의 product instance에 correspond한다.
3. **Span Extraction:** 각 conditioned representation은 NER와 마찬가지로 가능한 모든 text span과 similarity score를 compute한다. Model은 instance coherence를 유지하면서 각 field에 대해 highest-scoring span을 select한다.

```text
Instance 1: {name: "iPhone", price: "$999"}
Instance 2: {name: "Galaxy", price: "$899"}
```

이 parallel processing은 각 instance 안의 field 사이 semantic relationship을 preserve하면서 multiple structured entity를 efficient하게 extract할 수 있게 한다.

**Text Classification**  
Classification task는 다음 format을 사용한다.

```text
[P] task ([L] l1 [L] l2 ... [L] lk) [SEP] x1,x2,...,xN
```

각 `[L]` token은 classification head를 통해 refine되는 label-specific embedding을 생성한다. 구체적으로 각 label `li`에 대해 model은 다음을 compute한다.

```text
logiti = MLP(hli)       (2)
```

여기서 `hli`는 label `li`에 대한 `[L]` token에서 온 contextualized embedding이고, `MLP`는 이러한 embedding을 label-text compatibility를 represent하는 scalar logit으로 project하는 multi-layer perceptron이다. Single-label task는 모든 logit에 softmax를 적용해 highest-probability label을 select하며, multi-label scenario는 각 logit에 독립적으로 sigmoid activation을 사용한다.

다음 text classification task를 고려하자.

```text
[P] sentiment ([L] positive [L] negative [L] neutral)
```

Input text `"This movie is amazing!"`이 주어지면 model은 세 단계로 처리한다.

1. **Label Embedding Generation:** 각 `[L]` token은 corresponding label, 즉 positive, negative, neutral에 대한 distinct embedding을 만든다.
2. **Classification Head:** Label embedding은 MLP를 통해 classification logit으로 projected되고, single-label prediction을 위해 softmax activation으로 normalized된다.
3. **Label Selection:** Model은 highest-scoring label을 select하여 given input text에 대해 `"positive"`를 predict한다.

Multi-label scenario에서는 softmax가 sigmoid activation으로 대체되어 multiple label이 동시에 selected될 수 있다.

**Task Composition**  
Multiple task는 다음 format을 사용해 efficient multi-task inference를 위해 compose될 수 있다.

```text
[Task1] ⊕ [SEP] ⊕ [Task2] ⊕ ... ⊕ [SEP] ⊕ [x1,x2,...,xN]
```

이는 single forward pass에서 multiple extraction task의 simultaneous execution을 가능하게 한다. 예를 들어 `"Steve Jobs loved the iPhone"`에서 NER와 sentiment classification을 combine하면 하나의 computation으로 entity `{person: ["Steve Jobs"], product: ["iPhone"]}`와 sentiment `"positive"`를 extract하므로, separate model run보다 efficiency가 개선된다.

## Appendix B Experimental setup

**Baselines**  
우리는 several strong baseline과 우리 approach를 evaluate한다. 모든 task에서 upper bound로 GPT-4o를 사용한다. Classification task에서는 comparable parameter count를 가진 두 state-of-the-art open-source model과 비교한다. (1) GLiClass (`knowledgator/gliclass-base-v1.0`) (Knowledgator, 2025)는 GLiNER의 classification-specific adaptation이고, (2) DeBERTa-v3-base-zeroshot (`MoritzLaurer/deberta-v3-large-zeroshot-v2.0`) (Laurer et al., 2024)는 Hugging Face의 zero-shot classification에 대한 de facto standard이다. NER task에서는 Zaratiana et al. (2024)에 보고된 GLiNER-M performance를 사용하며, 이는 generalist entity recognition의 current state-of-the-art를 represent한다.

**Hyperparameters**  
우리는 AdamW optimizer를 사용해 model을 5 epoch 동안 training하며, differential learning rate를 적용한다. Task-specific layer에는 `2 × 10^-5`, encoder backbone에는 `1 × 10^-5`를 사용한다. 이 differential approach는 pretrained representation의 fine-tuning을 허용하면서 task-specific component의 더 빠른 adaptation을 가능하게 한다. Regularization을 위해 weight decay 0.01을 적용하고, training stability를 위해 gradient clipping을 1.0으로 설정한다. Learning rate schedule은 linear scaling을 갖춘 1,000 warmup step을 포함한다. Table 5는 training configuration을 summarize한다.

**Table 5: 모든 experiment에서 사용한 training hyperparameter.**

| Hyperparameter | Value |
|---|---:|
| Epochs | 5 |
| Optimizer | AdamW |
| Learning rate (backbone) | 1 × 10^-5 |
| Learning rate (task layers) | 2 × 10^-5 |
| Weight decay | 0.01 |
| Warmup steps | 1,000 |
| Gradient clipping | 1.0 |

### B.1 Training Data

우리 training dataset은 real-world text와 synthetic data를 결합한 254,334 example로 구성된다. Table 6은 domain 전반의 distribution을 보여준다.

**Table 6: Domain 전반의 training data distribution.**

| Domain | Count |
|---|---:|
| Law | 19,798 |
| PubMed | 16,400 |
| Wikipedia | 17,909 |
| ArXiv | 7,135 |
| News | 74,456 |
| Mixed Domains | 118,636 |
| Total | 254,334 |

Real-world data 135,698 example은 news article, Wikipedia, legal document, ArXiv paper, PubMed abstract에서 수집되었다. 모든 text는 entity recognition, hierarchical extraction, classification task를 위해 GPT-4o를 사용해 annotation되었다. Synthetic data 118,636 example은 email, text message, resume, social media post, e-commerce order, banking record, sports commentary를 포함한 practical use case를 cover하기 위해 GPT-4o로 generated되었다. 각 example은 applicable한 모든 task type에 대한 annotation을 포함한다.
