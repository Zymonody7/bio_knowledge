# 每日论文监控日报 (2026-12-07)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 16 篇新论文。

## 抓取状态

- arXiv：成功，命中 11 篇
- PubMed：成功，命中 25 篇
- bioRxiv：成功，命中 13 篇
- medRxiv：成功，命中 7 篇

## 最值得看

### 方法创新

- [H2O: A Foundation Model Bridging Histopathology to Spatial Multi-Omics Profiling](https://www.biorxiv.org/content/10.64898/2026.04.21.717342v2)
  来源：bioRxiv | 日期：2026-12-04 | 相关度：7.15 | 新颖度：7.25
  匹配主题：foundation_model_agent
  中文摘要：Spatial omics technologies have revolutionized the molecular profiling of tissues but remain constrained by high costs and limited scalability. While hematoxylin and eosin (H&E) staining is ubiquitous, it lacks molecular...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 可追踪

### Foundation Model / Agent

- [CassavaLLM 1.0: a large language model for cassava biological research and genomic breeding](https://www.biorxiv.org/content/10.64898/2026.12.02.770671v1)
  来源：bioRxiv | 日期：2026-12-04 | 相关度：7.55 | 新颖度：1.7
  匹配主题：foundation_model_agent
  中文摘要：Cassava (Manihot esculenta Crantz) serves as a critical tropical staple sustaining nearly one billion people, yet advances in cassava functional genomics and breeding are hindered by fragmented literature and heterogeneo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Single-Call versus Multi-Agent Large Language Models for Differential Diagnosis Across Clinical Input Types: An Offline Diagnostic Evaluation](https://www.medrxiv.org/content/10.64898/2026.09.24.26363897v5)
  来源：medRxiv | 日期：2026-12-04 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Objective. Multi-agent large language model (LLM) systems are increasingly proposed for diagnostic support. We asked whether multi-agent prompting improves differential-diagnosis recall over a single model call, which co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From RAGs to rich responses. Enhancing LLM reliability through retrieval-augmented generation](http://arxiv.org/abs/2612.07324v1)
  来源：arXiv | 日期：2026-12-04 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：How can Large Language Models (LLMs) be made reliable for historical research? This article tests a retrieval-augmented generation (RAG) pipeline combining models with vector-based retrieval from a corpus of the German n...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Operon-aware graph models for bacterial stress dynamics, epistasis, and cross-species benchmarking](http://arxiv.org/abs/2612.07818v1)
  来源：arXiv | 日期：2026-12-04 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Forecasting how bacteria remodel gene expression across unseen environments and newly se- quenced genomes remains difficult because prokaryotic regulation couples local promoter se- quence with polycistronic operon organ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF](http://arxiv.org/abs/2605.29491v4)
  来源：arXiv | 日期：2026-05-28 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) are increasingly deployed in agentic and retrieval-augmented generation (RAG) systems, where they must execute user-specified tasks over externally provided reference text. In practice, such ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Embedding Metagenomes via Parameter-Efficient Fine-Tuning](http://arxiv.org/abs/2612.07352v1)
  来源：arXiv | 日期：2026-12-04 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Predicting clinical conditions from metagenomes typically relies on heuristic pipelines that reconstruct species-level abundance tables from raw reads against DNA reference databases, discarding signal from organisms abs...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Atlas: Efficient Verifiable Semantic Search](http://arxiv.org/abs/2609.11841v2)
  来源：arXiv | 日期：2026-09-10 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Semantic search is a core primitive of modern applications, powering recommender systems, web search, and retrieval-augmented generation for language models. However, since the client only sees the final result and never...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Structural changes in autism reflect atypical brain network organization and phenotypical heterogeneity: a deep network approach](https://www.biorxiv.org/content/10.1101/2025.11.02.686152v4)
  来源：bioRxiv | 日期：2026-12-06 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Autism Spectrum Disorder (ASD) is a developmental disorder characterized by heterogeneity in social and emotional responses, language, and behavior. Assessments such as the Social Responsiveness Scale (SRS) can quantify ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [An AI-driven epistemic knowledge graph maintains an adjudicated claim state, not just retrieved evidence, as clinical trial and regulatory records evolve](https://www.biorxiv.org/content/10.64898/2026.12.02.770764v1)
  来源：bioRxiv | 日期：2026-12-05 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Records of scientific knowledge change as new evidence arrives, and each change can narrow, replace or leave intact earlier claims. Retrieval makes evidence accessible, but maintaining knowledge also requires preserving ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [SiliCatrix: Closed-Loop Structure Discovery and Agent-Guided Doping Design](http://arxiv.org/abs/2612.07165v1)
  来源：arXiv | 日期：2026-12-04 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Generative models expand the structural space accessible to materials discovery, while exploration of unfamiliar configurations requires energy evaluation models to improve as new data become available. Here we present S...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Augmented Clinical Reasoning with a Graph-Based Systems Model of Health](https://www.medrxiv.org/content/10.64898/2026.12.03.26369578v1)
  来源：medRxiv | 日期：2026-12-05 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Background. Large language models (LLMs) struggle with the complexity of real-world end-to-end diagnostic reasoning despite performing well on curated medical licensing examinations. We evaluate a novel graph architectur...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Measuring the information budget of cross-target antibody affinity generalization: a robust cross-target wall, and why structure reaches developability but not affinity](https://www.biorxiv.org/content/10.64898/2026.11.17.767172v2)
  来源：bioRxiv | 日期：2026-12-06 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Structure-based machine learning is widely expected to advance antibody engineering, yet it is unclear how far affinity predictions transfer to new targets, and why. We introduce a noise-corrected, censoring-aware estima...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [AutoScreen: AI Co-Scientist System for Target Discovery in Functional Genomics](https://www.biorxiv.org/content/10.64898/2026.09.06.749678v2)
  来源：bioRxiv | 日期：2026-12-04 | 相关度：2.4 | 新颖度：1.5
  匹配主题：未命中具体主题
  中文摘要：Target discovery in functional genomics remains largely manual and time-consuming, lacking systematic tools for efficient and reproducible gene-level hypothesis generation. We introduce AutoScreen, an AI co-scientist sys...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Role of Biological Technology and Information Technology Integration in Lung Cancer.](https://pubmed.ncbi.nlm.nih.gov/43140810/)
  来源：PubMed | 日期：2026-01-01 | 相关度：4.45 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：The integration of biological technology and information technology (BT - IT) is rapidly reshaping the landscape of lung cancer research and clinical practice. This perspective focuses on the BT-IT in lung cancer researc...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [EdgeVDB: A 324 KB Vector Database for Sub-Millisecond On-Device RAG](http://arxiv.org/abs/2612.07423v1)
  来源：arXiv | 日期：2026-12-04 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation is moving onto phones and other edge devices, where the retrieval layer must fit in a small binary, run without a server, and perform well on mobile processors. We present EdgeVDB, an open-...
  为什么值得看：EdgeVDB: A 324 KB Vector Database for Su 与你的主题有弱匹配，暂时保留作低优先级跟踪。
