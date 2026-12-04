# 每日论文监控日报 (2026-12-04)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 79 篇新论文。

## 抓取状态

- arXiv：成功，命中 56 篇
- PubMed：成功，命中 200 篇
- bioRxiv：成功，命中 25 篇
- medRxiv：成功，命中 10 篇

## 最值得看

### 方法创新

- [Towards automated development of computational biology methods](https://www.biorxiv.org/content/10.64898/2026.12.01.770660v1)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：10.0 | 新颖度：6.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Computational method development is central to biological discovery, but struggles to keep pace with rapidly evolving and increasingly complex data types, as developing each new method requires extensive literature revie...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 可追踪

### Foundation Model / Agent

- [Disease-Gene Association Prediction via Biologically Informed Multimodal Heterogeneous Graph.](https://pubmed.ncbi.nlm.nih.gov/43117876/)
  来源：PubMed | 日期：2026-12-01 | 相关度：8.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Identifying disease-gene associations is significant for understanding disease mechanisms and enabling precision therapeutics. However, most graph-based approaches rely on a single data modality, such as interaction netw...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Artificial intelligence based multi agent multimodal large language model decision support with intra-patient retrieval for patient-level colonoscopy interpretation: a retrospective two-centre evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369325v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：7.9 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：Objective: Patient-level colonoscopy interpretation requires integrating many endoscopic images, pathology-oriented evidence, and treatment-support considerations, yet long image sets are heterogeneous and difficult to g...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LUNA-FM: a subword foundation model for long non-coding RNAs for functional inference.](https://pubmed.ncbi.nlm.nih.gov/43023405/)
  来源：PubMed | 日期：2026-12-01 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：RNA foundation models (FMs) have shown promise for RNA identification and functional annotation. However, many use single-nucleotide tokenization, which produces long input sequences and can increase computational costs ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large Language Model Agents for Evidence Based Genetic Disease Severity Classification](http://arxiv.org/abs/2609.19569v4)
  来源：arXiv | 日期：2026-09-17 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Classifying the severity of genetic conditions is subjective and slow, and screening panels vary widely in gene content. We built an artificial intelligence agent that retrieves PubMed abstracts, applies the severity tie...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation](http://arxiv.org/abs/2612.02878v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Scenario-based testing of automated driving systems must cover safety-critical corner cases, which are difficult to collect on real roads and laborious to script in simulation. Existing methods use language models to gen...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Calibrating Answer Preferences with Evidence-Aware Rewardsin Video Retrieval-Augmented Generation](http://arxiv.org/abs/2612.03246v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Video retrieval-augmented generation (Video-RAG) enables multimodal large language models to answer questions about long videos using retrieved segments. Existing studies largely focus on retrieval. Yet generation remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [What and Where: Side-Decoupled Language-Image Pre-Training](http://arxiv.org/abs/2612.02243v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [An AI Connector for Skyline Using the Model Context Protocol](https://www.biorxiv.org/content/10.64898/2026.11.26.769389v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：6.55 | 新颖度：6.2
  匹配主题：foundation_model_agent
  中文摘要：We present an AI Connector for Skyline that enables large language model (LLM) applications to interact with running Skyline instances through the Model Context Protocol (MCP). Rather than embedding AI functionality dire...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Retrieval-Augmented Large Language Model Decision-Making for Autonomous Driving Guided by Chinese Philosophical Wisdom](http://arxiv.org/abs/2610.03948v4)
  来源：arXiv | 日期：2026-10-02 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Autonomous driving decision systems must balance safety, efficiency, and social norms in complex traffic interactions. Philosophical and ethical considerations have received limited attention in existing autonomous drivi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Rethinking Document Indexing for LLM-based Analysis](http://arxiv.org/abs/2611.31679v2)
  来源：arXiv | 日期：2026-11-23 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Documents such as clinical records, legal contracts, and scientific papers are increasingly analyzed with large language models (LLMs). The naïve approach of prompting the model with the full text for every question is s...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EvoMemState: Evolving Memory State for Personal Agents](http://arxiv.org/abs/2611.03743v2)
  来源：arXiv | 日期：2026-11-02 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Long-term memory enables large language model (LLM) agents to provide continuous personalized assistance by retaining user information across interactions. Existing systems support this process through fact extraction, o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A Large Language Model-Driven Nanozyme Database Enables Machine Learning-Guided Discovery of Hydrolase Mimics](https://www.biorxiv.org/content/10.64898/2026.11.29.770096v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Nanozymes are nanomaterials with enzyme-like catalytic activities that have attracted considerable research interest and accumulated massive literature results. However, given the highly heterogeneous and scattered natur...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Evaluating genomic surveillance methods for Shigella sonnei in a high-income setting.](https://pubmed.ncbi.nlm.nih.gov/43123630/)
  来源：PubMed | 日期：2026-12-01 | 相关度：6.0 | 新颖度：5.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Shigella sonnei is a human-adapted enteric pathogen with a very low infectious dose and increasing antimicrobial resistance. In high-income settings, transmission is multimodal, including sporadic cases/outbreaks associa...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CreatiPhage-1.6: Scaling an autoregressive DNA language model for bacteriophages](https://www.biorxiv.org/content/10.64898/2026.11.30.769980v1)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：We present CreatiPhage 1.6, a 299.06M parameter autoregressive DNA language model for bacteriophages pretrained exclusively on 918,726 viral records spanning 39.90 billion bases. Built on the stabilized training recipe o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [An expert-referenced synthetic benchmark of depression-related response scoring across 20 large language models (LLMs) using Reflect-10](https://www.medrxiv.org/content/10.64898/2026.12.01.26369359v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Open-ended questionnaires allow people to describe depression-related experiences in their own words, but the ability of large language models (LLMs) to reproduce expert judgements of these responses requires evaluation....
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Public biological resources as local columnar databases for AI agents](https://www.biorxiv.org/content/10.64898/2026.11.30.770119v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Public biological resources cover nearly all genes but are mostly consulted one entry at a time. Agents built on large language models can write and run code for a scientist, yet reach a resource through interfaces built...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AMORA: a controlled AI agent for traceable multi-omics analysis](https://www.biorxiv.org/content/10.64898/2026.11.29.770075v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Natural-language agents make biomedical analysis more accessible, but their value depends on the accuracy, reproducibility and traceability of their outputs. Here we present Agent-Mediated Omics Research and Analysis too...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Generating Assignments for Domain-Specific Programming Languages with Retrieval-Augmented Generation](http://arxiv.org/abs/2612.02668v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) can help instructors quickly draft programming assignments, but it can be challenging to ensure that these assignments are fully aligned with course goals, course-specific software, and progr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Emergent Biological Capabilities in a Foundation Model for Molecular Interactions](http://arxiv.org/abs/2611.14504v2)
  来源：arXiv | 日期：2026-11-10 | 相关度：3.75 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Foundation models trained on large unlabeled corpora develop emergent capabilities, tasks that go beyond the training objective. We extend this paradigm to multimodal biology with Bonbon, a foundation model for molecular...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [DNA augmentations for semi-supervised learning in genomic sequence classification.](https://pubmed.ncbi.nlm.nih.gov/42898793/)
  来源：PubMed | 日期：2026-12-01 | 相关度：6.75 | 新颖度：0.75
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Semi-supervised learning (SSL) is a natural fit for genomics, where unlabeled sequences are abundant but high-quality labels are scarce due to costly curation. However, most SSL pipelines rely on generic perturbations th...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [RACE: Rule-evolving Agentic Context Engineering](http://arxiv.org/abs/2612.03366v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Large language model agents can solve increasingly complex tool-using tasks, yet adapting them to specialized domains remains difficult when model weights are fixed and task-specific supervision is limited. Recent contex...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](http://arxiv.org/abs/2612.03623v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：5.45 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliabil...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF](http://arxiv.org/abs/2605.29491v3)
  来源：arXiv | 日期：2026-05-28 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) are increasingly deployed in agentic and retrieval-augmented generation (RAG) systems, where they must execute user-specified tasks over externally provided reference text. In practice, such ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency](http://arxiv.org/abs/2612.01130v2)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) can condition language-model responses on external evidence, but its usefulness in legal settings depends on more than fluent text generation. This study benchmarks five small languag...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Deep generative models in biological sequence and structure analysis and design.](https://pubmed.ncbi.nlm.nih.gov/42716354/)
  来源：PubMed | 日期：2026-12-01 | 相关度：8.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Deep generative models have transformed biological sequence modeling from predictive analysis toward increasingly controllable design. Early biological applications of Variational Autoencoders (VAEs) and Generative Adver...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Discovery of microbial intergenic features with genomic language modeling and multimodal search](https://www.biorxiv.org/content/10.64898/2026.09.15.751765v2)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：7.8 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Systematic characterization of microbial noncoding regions is limited by two distinct challenges: discovery of conserved sequence features without predefined motifs and functional interpretation of newly identified eleme...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Contrastive Dual Encoders Enable Ultrafast Proteome-Wide Antigen Presentation Prediction across Population-Scale HLA Diversity](https://www.biorxiv.org/content/10.64898/2026.11.29.770000v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Nearly every human cell displays short peptides on cell surface for T cell recognition by human leukocyte antigen class I (HLA-I), the most polymophic gene in human genome. Predicting which peptide are presented at prote...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Hypergraph Reasoning and Clustering-based Aspect Enhancement for Explainable Recommendation](http://arxiv.org/abs/2612.03416v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Explainable recommendation requires identifying the aspect-level rationales that drive user preferences, yet most existing methods rely on shallow interaction graphs or coarse-grained embeddings and thus fail to capture ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Leveraging Ecological Context in Biological Foundation Models at Scale](http://arxiv.org/abs/2612.03568v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.1 | 新颖度：6.75
  匹配主题：foundation_model_agent
  中文摘要：Expert species identification is informed not only by an organism's appearance but also by its geographical location and the time at which it is observed. Yet biological foundation models are trained predominantly from i...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction](http://arxiv.org/abs/2612.04304v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Understanding and predicting protein fitness is central to basic biology and protein design. In nature, protein fitness landscapes are probed by random mutations, genetic drift, and selection. Experimentally, deep mutati...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CreatiPhage-Prot: Towards modular phage genome design with a fill-in-the-middle protein language model](https://www.biorxiv.org/content/10.64898/2026.11.29.769981v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Many phage design questions start from a genome of interest and one protein to change. We developed CreatiPhage Prot, abbreviated CP Prot, a 107.4 million parameter protein language model that fills gaps in ordered phage...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CreatiPhage-1.5: An improved DNA language model for bacteriophages](https://www.biorxiv.org/content/10.64898/2026.11.29.769972v1)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：We present CreatiPhage 1.5, a 140.27M parameter autoregressive DNA language model for bacteriophages pretrained on 787,316 viral records spanning 33.06 billion bases. Combining reduced and delayed feed forward weight dec...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Machine Learning-Driven RAG System Design](http://arxiv.org/abs/2611.36150v2)
  来源：arXiv | 日期：2026-11-26 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has become a standard approach for grounding large language models in external knowledge, yet its performance depends critically on a large number of interacting design choices. Syste...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Exploring semantic alignment and faithfulness of small language models in retrieval-augmented generation for patient-informed hearing health questions in Brazilian Portuguese](https://www.medrxiv.org/content/10.64898/2026.12.02.26369313v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Small language models (SLMs) may offer a computationally accessible approach to providing hearing-health information, but the contribution of retrieval-augmented generation (RAG) to response quality remains unclear. This...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](http://arxiv.org/abs/2612.03679v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduct...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Standing on the Shoulders of Giants: Bug-Aware Automated GUI Testing via Retrieval Augmentation](http://arxiv.org/abs/2612.04126v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：In software development, similar apps often encounter similar bugs due to shared functionalities and implementation methods. However, current automated GUI testing methods mainly focus on generating test scripts to cover...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.](https://pubmed.ncbi.nlm.nih.gov/43131103/)
  来源：PubMed | 日期：2026-12-02 | 相关度：7.8 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：We present Precious3GPT (P3GPT), a multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery that serves as a multi-task resource for hypothesis generation. It supports multiple ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents](http://arxiv.org/abs/2612.01540v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation](http://arxiv.org/abs/2612.01979v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Relation-free graph-based retrieval-augmented generation avoids complex relationship extraction and is crucial for improving large language model performance. However, while existing methods reduce offline indexing costs...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Fin-RSI: A Unified Library of Financial Skills, Checks, and Self-Improvement for LLM Agents](http://arxiv.org/abs/2611.29716v2)
  来源：arXiv | 日期：2026-11-22 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：As large language models (LLMs) become more capable, financial agents need tools they can readily discover and use. Yet financial software is fragmented across libraries with different interfaces and conventions, making ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Analyzing and Clarifying Software Change Intentions via Project Asset Dependency Mining](http://arxiv.org/abs/2612.02053v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Software changes are often initiated by Software Change Intentions (SCIs), expressed as brief natural-language statements. Developers must clarify these intentions by consulting project documents to recover the implement...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SEISMO: LLMs can be sample-efficient molecular optimisers](http://arxiv.org/abs/2602.00663v4)
  来源：arXiv | 日期：2026-01-31 | 相关度：2.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Optimising molecules to achieve desired properties is a central bottleneck across the chemical sciences, particularly in the pharmaceutical industry, where it underlies the discovery of new drugs. Since molecular propert...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LLM-Compiled Wiki versus RAG for Classroom Question Answering](http://arxiv.org/abs/2612.02851v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：2.1 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：LLMs are increasingly deployed as course-specific tutors, but their usefulness depends on grounding in vetted course materials that change during the semester. Our prior work built a multimodal retrieval-augmented genera...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Collaborative AI agents uncover compact symbolic patterns in human behaviour](http://arxiv.org/abs/2612.01742v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：2.1 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational d...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge](http://arxiv.org/abs/2612.01547v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：2.1 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From capability to context: representational debt in autonomous biomedical AI agents.](https://pubmed.ncbi.nlm.nih.gov/43123917/)
  来源：PubMed | 日期：2026-12-02 | 相关度：2.05 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Autonomous biomedical artificial intelligence (AI) agents are increasingly capable of performing complex research tasks, yet conventional capability benchmarks do not establish whether their outputs remain valid across p...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search](http://arxiv.org/abs/2611.40712v2)
  来源：arXiv | 日期：2026-11-30 | 相关度：1.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Recent advances in multimodal retrieval-augmented generation (RAG) have increased the demand for efficient out-of-distribution (OOD) vector search, in which query and base vectors follow different distributions. Mainstre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MDGYM: Benchmarking AI Agents on Molecular Simulations](http://arxiv.org/abs/2605.08941v2)
  来源：arXiv | 日期：2026-05-09 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：The promise of AI-driven scientific discovery hinges on whether AI agents can autonomously design and execute the computational workflows that underpin modern science. Molecular dynamics (MD) simulation presents a natura...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Jet-Long: Efficient Long-Context Extension with Dynamic Bifocal RoPE](http://arxiv.org/abs/2607.07740v5)
  来源：arXiv | 日期：2026-07-08 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Modern LLMs are increasingly deployed in long-context applications such as retrieval-augmented generation, repository-level coding, and agentic workflows whose accumulated reasoning and tool traces routinely push the inp...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DUET: A Dual Horizon Pipeline for Uncertainty-Aware Tumor Segmentation](http://arxiv.org/abs/2612.02849v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Reliable tumor segmentation in digital pathology demands not only high pixel-wise accuracy on target tissue, but also rigorous detection of out-of-distribution (OOD) failure modes. We present DUET, a framework that flags...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Explainable Innovation Engine: Dual-Tree Agent-RAG with Methods-as-Nodes and Verifiable Write-Back](http://arxiv.org/abs/2603.09192v2)
  来源：arXiv | 日期：2026-03-10 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) improves factual grounding, yet most systems rely on flat chunk retrieval and provide limited control over multi-step synthesis. We propose an Explainable Innovation Engine that upgra...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EvidenceTree: An Auditable Confirmation Harness for Adaptive Scientific Agents](http://arxiv.org/abs/2612.02770v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Agentic discovery systems choose experiments and revise hypotheses, making it difficult to tell whether a claim was tested on evidence that influenced its formulation. While e-processes allow sequential testing, optional...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Automating the science of mind using agent-driven theory discovery and experimentation](http://arxiv.org/abs/2606.26460v2)
  来源：arXiv | 日期：2026-06-24 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：AI-based scientific automation is increasingly possible using agents to generate hypotheses, design experiments, and analyze data. Collecting new datasets is a major bottleneck in this pipeline, however. Psychology, and ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DeltaScience: Benchmarking AI Agents on Real Scientific Problems](http://arxiv.org/abs/2611.35868v2)
  来源：arXiv | 日期：2026-11-26 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaS...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agentic Group Evolution For Frontier Scientific Discovery](http://arxiv.org/abs/2612.00750v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Protein-level representations outperform nucleotide foundation models for virulence-factor classification in an organism-level holdout benchmark.](https://pubmed.ncbi.nlm.nih.gov/42617349/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.9 | 新颖度：1.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Biosecurity screening of synthetic DNA relies on sequence-homology tools such as BLAST, motivating interest in learned, reference-database-free classifiers as a complement. We present, to our knowledge, the first benchma...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Hierarchical Conditional Transition Memory for Generative Recommendation](http://arxiv.org/abs/2612.03251v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：0.7 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Generative recommendation (GR) with Semantic-ID (SID) represents each item as a short sequence of semantic tokens. These tokens introduce dual-role dependencies: fine-grained token transitions capture reusable structures...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Can RAG-Based QA Stay Neutral? Selective Amplification of Informational Bias over Politically Framed Sources](http://arxiv.org/abs/2611.38590v2)
  来源：arXiv | 日期：2026-11-28 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Informational bias arises when media articles selectively include or emphasize facts to shape readers' interpretations. This poses risks for retrieval-augmented generation (RAG) systems: when retrieved articles present d...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Autonomous AI agents discover reverse transcriptases with tandem repeat arrays](https://www.biorxiv.org/content/10.64898/2026.10.05.755809v2)
  来源：bioRxiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Metagenomic databases hold vast quantities of unexplored genetic material that can seed tools for biotechnology and medicine, but discovery is limited by our ability to examine sequence data at scale. Here, we show that ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generative AI for Visualizing Highway Construction Hazards Through Synthetic Images and Temporal Sequences](http://arxiv.org/abs/2605.11276v2)
  来源：arXiv | 日期：2026-05-11 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Highway construction workers face a high risk of serious injury or death. Image-based training materials depicting hazardous scenarios are essential for engaging safety instruction but remain scarce due to ethical and lo...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models](http://arxiv.org/abs/2612.01614v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Equipping large language models (LLMs) with external knowledge through retrieval-augmented generation (RAG) has become standard for knowledge-intensive reasoning. Yet prevailing vector- and graph-based retrieval pipeline...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Predicting risk of ischemic stroke: A transformer model using genomic data.](https://pubmed.ncbi.nlm.nih.gov/42753319/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Ischemic stroke is a leading cause of mortality and long-term disability worldwide. Genetic factors contribute to IS susceptibility, yet conventional polygenic risk score approaches are primarily based on additive effect...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Retrieval-Augmented Large Language Models for Automated Classification of Clinical Narratives](https://www.medrxiv.org/content/10.64898/2026.11.30.26369304v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Background: Clinical narratives recorded in the National Electronic Injury Surveillance System (NEISS) are manually coded to assign diagnosis, body part, and product classifications. Although large language models (LLMs)...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Advances in influenza A and B virus detection: molecular diagnostics, biosensors, and point-of-care applications.](https://pubmed.ncbi.nlm.nih.gov/42892439/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent, application_monitoring
  中文摘要：Influenza A and B viruses remain major causes of seasonal epidemics and continue to pose substantial challenges for rapid clinical diagnosis and public-health surveillance. Conventional methods, including viral culture, ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision medicine in pediatric growth disorders: Integrating clinical phenotype, genetics, IGF-1 biology and artificial intelligence: A systematic scoping review of PubMed-indexed literature (2000-2026).](https://pubmed.ncbi.nlm.nih.gov/42628320/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：ecombinant human growth hormone (rhGH) has been used for four decades under a largely population-based dosing paradigm, yet growth response varies substantially among children with apparently similar auxological phenotyp...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Machine learning-enabled wastewater-based surveillance for emerging pathogen detection and monitoring: current applications, challenges, and future prospects.](https://pubmed.ncbi.nlm.nih.gov/42704107/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.0 | 新颖度：0.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Wastewater-based surveillance (WBS) has become an important public-health tool for tracking community-level circulation of emerging and re-emerging pathogens, but wastewater measurements are not directly interpretable pu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Medical Fine-tuning of Vision-Language Models Changes What They Expect but Not What They See](https://www.medrxiv.org/content/10.64898/2026.11.30.26369314v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Purpose: To determine whether medically fine-tuned vision-language models are less influenced by referral text than general-purpose models when differentiating brain abscess from glioma at MRI. Materials and Methods: In ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial Intelligence in Prediction and Diagnosis of Fetal Growth Restriction: A Systematic Review.](https://pubmed.ncbi.nlm.nih.gov/42862457/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：This systematic review evaluates evidence on artificial intelligence (AI) and machine learning (ML) models for prediction and diagnosis of fetal growth restriction (FGR). The authors searched PubMed, Scopus, Embase, Web ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Metagenomic-driven predictive biosafety and contamination traceability in stem cell manufacturing: Translating outbreak genomics into regenerative medicine.](https://pubmed.ncbi.nlm.nih.gov/42756829/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.45 | 新颖度：0.25
  匹配主题：pathogenomics, application_monitoring
  中文摘要：Stem cell manufacturing and regenerative medicine laboratories are highly vulnerable to microbial contamination due to complex processing workflows, extensive manipulation, prolonged culture conditions, and continuous en...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [The Next Frontier in Quantitative Co-clinical Imaging to Advance Functional Precision Oncology.](https://pubmed.ncbi.nlm.nih.gov/42776062/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.05 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Precision oncology seeks to transform cancer treatment into one tailored for individual patients. Genomic alterations have been the dominant drivers of patient-specific therapeutic strategies. Although genomic insights c...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Integration of mass spectrometry technology and clinical medical research: exploration and application of microbial volatile organic compounds as diagnostic biomarkers.](https://pubmed.ncbi.nlm.nih.gov/43116682/)
  来源：PubMed | 日期：2026-12-01 | 相关度：2.7 | 新颖度：0.25
  匹配主题：pathogenomics
  中文摘要：Microbial volatile organic compounds (mVOCs) are characteristic small-molecule metabolites released during microbial metabolism, carrying the metabolic fingerprint of microorganisms. They can penetrate biological barrier...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship](http://arxiv.org/abs/2612.03028v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：2.45 | 新颖度：5.25
  匹配主题：application_monitoring
  中文摘要：Review of positive blood cultures for treatment advice and antimicrobial stewardship (AMS) requires clinicians to combine microbiology findings with longitudinal patient records and clinical guidance. Existing clinical L...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval](http://arxiv.org/abs/2612.01945v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Retrieving relevant prior cases is a long-standing need in neuroimaging and increasingly the step that grounds retrieval-augmented medical AI in real patient data. For brain MRI, it serves two needs: finding earlier scan...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](http://arxiv.org/abs/2612.02356v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [GovernRAG: Governance of Retrieval and Response Generation](http://arxiv.org/abs/2612.02208v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieva...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering](http://arxiv.org/abs/2612.01982v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Fine-tuned encoders, generative large language models and typed decisions for classifying findings in chest CT reports: paired English-Japanese internal testing and external testing on naturally written Japanese reports](https://www.medrxiv.org/content/10.64898/2026.11.18.26368388v3)
  来源：medRxiv | 日期：2026-12-03 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：PurposeTo compare fine-tuned encoders, generative large language models (LLMs) and typed decisions (per-finding yes/no questions answered with a probability) for classifying 18 findings in chest CT reports, and to identi...
  为什么值得看：medRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [ENCORE: Private Retrieval Beyond Vector Similarity](http://arxiv.org/abs/2612.03596v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Information retrieval (IR) is widely used to obtain information relevant to a query, and a query reveals what its user intends to do; in retrieval-augmented generation (RAG), every user prompt becomes such a query. Priva...
  为什么值得看：ENCORE: Private Retrieval Beyond Vector  与你的主题有弱匹配，暂时保留作低优先级跟踪。
