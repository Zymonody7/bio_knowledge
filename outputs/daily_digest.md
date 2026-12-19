# 每日论文监控日报 (2026-12-19)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 43 篇新论文。

## 抓取状态

- arXiv：成功，命中 32 篇
- PubMed：成功，命中 40 篇
- bioRxiv：成功，命中 18 篇
- medRxiv：成功，命中 13 篇

## 最值得看

### Foundation Model / Agent

- [Enabling AI-Driven Scientific Reasoning Through Connected Experimental Data](https://www.biorxiv.org/content/10.64898/2026.12.16.772987v1)
  来源：bioRxiv | 日期：2026-12-16 | 相关度：7.9 | 新颖度：7.2
  匹配主题：foundation_model_agent
  中文摘要：Scientific discovery increasingly depends on connecting experimental measurements to enable integrated analysis, scientific reasoning, and subsequent investigations. However, despite the growing volume and diversity of f...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [Interpretable Antimicrobial Peptide Activity Prediction for E. coli Using Contrastive Regression and Sparse Autoencoders](https://www.biorxiv.org/content/10.64898/2026.12.15.774244v1)
  来源：bioRxiv | 日期：2026-12-16 | 相关度：10.0 | 新颖度：5.5
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Antimicrobial resistance (resistance to traditional antibiotics) was estimated to cause 1.27 million deaths worldwide in 2019 [1]. Antimicrobial peptides (AMPs) are short peptides that have antimicrobial properties again...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Artificial Intelligence in Cancer and Infectious Diseases Therapeutics: Current State-of-the-Art, Challenges, and Perspectives.](https://pubmed.ncbi.nlm.nih.gov/43208129/)
  来源：PubMed | 日期：2027-01-01 | 相关度：9.55 | 新颖度：10.0
  匹配主题：pathogenomics, foundation_model_agent, application_monitoring
  中文摘要：Cancer and infectious diseases continue to be major global health challenges, causing significant morbidity and mortality across diverse populations. Recent breakthroughs in artificial intelligence (AI) are transforming ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 可追踪

### Foundation Model / Agent

- [Integrating Multi-Modal Data with Large Language Model (LLM) and Retrieval-Augmented Generation (RAG) for Clinical Decision Support](https://www.medrxiv.org/content/10.64898/2026.12.15.26370449v1)
  来源：medRxiv | 日期：2026-12-16 | 相关度：8.9 | 新颖度：1.7
  匹配主题：foundation_model_agent
  中文摘要：Integrating multimodal data, such as electronic health records (EHR), text, time series, and medical imaging, transforms modern healthcare by delivering data-driven insights to clinicians. This paper presents an advanced...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments](http://arxiv.org/abs/2612.26796v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：7.9 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Assistive robots capable of understanding natural language instructions and performing complex manipulation tasks have the potential to enhance human--robot interaction in healthcare and rehabilitation environments. This...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Calibrating Answer Preferences with Evidence-Aware Rewardsin Video Retrieval-Augmented Generation](http://arxiv.org/abs/2612.03246v2)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Video retrieval-augmented generation (Video-RAG) enables multimodal large language models to answer questions about long videos using retrieved segments. Existing studies largely focus on retrieval. Yet generation remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Memory Enables Continual Improvement of Biomedical AI Agents](http://arxiv.org/abs/2612.24873v2)
  来源：arXiv | 日期：2026-12-15 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and h...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [EnzymeForge: Enzyme Function Prediction Under Entry-Disjoint Evaluation](http://arxiv.org/abs/2612.28687v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：7.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Computational enzyme function prediction annotates protein sequences that lack experimental characterization, but on standard benchmarks, most test enzymes have a close homolog in the training data, so accuracy may overs...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines](https://www.biorxiv.org/content/10.64898/2026.12.15.774124v1)
  来源：bioRxiv | 日期：2026-12-16 | 相关度：6.45 | 新颖度：7.0
  匹配主题：foundation_model_agent
  中文摘要：Background: Metagenomic analysis requires specialized knowledge to select tools, configure parameters, coordinate computational workflows, and interpret biological results. Large language model agents offer a means of tr...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [MVP-DBP: Integrating multi-view protein language models for DNA-binding protein identification.](https://pubmed.ncbi.nlm.nih.gov/43211950/)
  来源：PubMed | 日期：2026-12-18 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：The identification of DNA-binding proteins (DBPs) is essential for elucidating the structure-function relationships of biological macromolecules and understanding gene regulation. Experimental identification approaches a...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Logical Distillation of Transformer Encoders](http://arxiv.org/abs/2612.29214v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：6.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：We present an algorithm that distills transformer encoders into logical formulas. Interpretable surrogates for transformers are important for safety and scientific knowledge discovery. Recent work extracts sparse latent ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Executable annotations of SAE features](http://arxiv.org/abs/2612.29416v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Sparse autoencoder (SAE) features are used in practice through their descriptions. While features fire at a prevalence of $10^{-4}$, LLM descriptions are evaluated on balanced accuracy. Rescored at natural prevalence, de...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Porphyromonas gingivalis GroEL Impairs Salivary Gland Organoid Differentiation and Exacerbates Radiation-Induced Gland Dysfunction in Mice.](https://pubmed.ncbi.nlm.nih.gov/43211109/)
  来源：PubMed | 日期：2026-12-18 | 相关度：5.0 | 新颖度：5.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Head and neck radiotherapy frequently causes irreversible salivary gland hypofunction and xerostomia, leading to rampant caries, periodontal breakdown, and compromised oral health-related quality of life. Periodontitis i...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [CueCut: Non-Generative Event-Based Retrieval for Efficient Clinical Information Extraction from Longitudinal Health Records](https://www.medrxiv.org/content/10.64898/2026.12.16.26369860v1)
  来源：medRxiv | 日期：2026-12-18 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Background. Extracting information from longitudinal electronic health records (EHRs) remains challenging. Conventional retrieval relies on fixed-size text chunks, while large language models (LLMs) repeatedly reprocess ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Evaluating large language models for clinical decision support in resource-constrained settings: protocol for a multicountry prospective observational platform study with a primary healthcare use case (silentMOOVE)](https://www.medrxiv.org/content/10.64898/2026.12.16.26370656v1)
  来源：medRxiv | 日期：2026-12-18 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Introduction Large language models (LLMs) show promise for improving clinical decision-making in low-resource primary healthcare (PHC) settings. However, most LLMs are developed and evaluated in high-resource settings an...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Revision Behavior and Explainability in Adaptive LLM Swarms for ICU Mortality Risk Prediction: A Two-Dataset Evaluation](https://www.medrxiv.org/content/10.64898/2026.09.01.26361960v2)
  来源：medRxiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Purpose: To assess how revising specialist estimates in a swarm of large language models changes mortality risk scores for intensive care unit (ICU) encounters. Methods: We retrospectively analyzed 1,607 eICU encounters ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Training Thermodynamic Language Models for Code by Semantic Mutational Learning](http://arxiv.org/abs/2612.29391v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as prote...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [When Code Crosses Borders: A Security-Centric Study of LLM-based Code Translation](http://arxiv.org/abs/2509.06504v4)
  来源：arXiv | 日期：2025-09-08 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Code translation is crucial for cross-language code-base migration, and large language models (LLMs) have emerged as a promising technique to automate this process. However, the security implications of using LLMs for co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Evaluating Foundation Models and Language Reasoning over Explicit and Implicit Command Understanding for Indoor Navigation](http://arxiv.org/abs/2612.27440v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Indoor robots typically rely on predefined, region-based navigation, which limits their capability of interpreting natural language commands. This paper presents a two-stage, lightweight pipeline that integrates foundati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Reasoning Language Models: A Blueprint](http://arxiv.org/abs/2501.11223v5)
  来源：arXiv | 日期：2025-01-20 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Reasoning language models (RLMs), also known as Large Reasoning Models (LRMs), such as OpenAI's o1 and o3, DeepSeek-R1, and Alibaba's QwQ, have redefined AI's problem-solving capabilities by extending large language mode...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Hierarchical Cross-Modal Distillation for Cancer Survival Prediction from Whole Slide Images](http://arxiv.org/abs/2612.26724v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：3.75 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Integrating whole slide images (WSIs) with genomic profiles improves cancer survival prediction, yet the high cost and limited availability of genomic sequencing hinder multimodal clinical deployment. Existing approaches...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MolToken: Scaling a Molecular Foundation Model with Unified Graph Tokenization across Chemical and Biological Space](http://arxiv.org/abs/2612.28622v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：2.1 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：A central goal of molecular foundation modeling is to jointly model chemical and biological space. However, existing molecular foundation models often retain class-specific representations and encoding schemes even in jo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations](http://arxiv.org/abs/2612.28115v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Conversational validity is non-monotonic: a later utterance can invalidate an earlier commitment. Candidate-local retrieval support moves the other way, since extending the history cannot lower a stored item's score unle...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EntroPrefill: Renyi-Guided Context Pruning with Conditional Stability Guarantees for Retrieval-Augmented Generation](http://arxiv.org/abs/2610.09757v2)
  来源：arXiv | 日期：2026-10-07 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Mid-prefill pruning can reduce the sequence processed by deeper transformer layers, but attention concentration alone does not certify that discarded context is dispensable. We formulate EntroPrefill as a Renyi-guided pr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Scaling Commonsense Test Oracles: Automatically Mining Testing Commonsense from Mobile App Bug Reports](http://arxiv.org/abs/2612.25981v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Detecting functional bugs in mobile applications remains challenging because reliable test oracles are often unavailable. Prior studies have shown that testing commonsense, i.e., behavioral expectations that users natura...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory](http://arxiv.org/abs/2612.27063v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：In open-ended scientific research, the problem may be well defined, while the mathematical structures worth discovering and the criteria for meaningful progress are not known in advance. We explore how AI research system...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](http://arxiv.org/abs/2612.28288v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：4.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are becoming central tools in scientific discovery. We present a chemically grounded agentic nuclear magnetic resonance (NMR) elucidation pipeline that assigns molecular connectivity from a f...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [A Visual-First Multimodal RAG for Retrieval-Assisted Question Answering and Compliance Checking of Civil Standard Plans](http://arxiv.org/abs/2608.26091v2)
  来源：arXiv | 日期：2026-08-26 | 相关度：1.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Engineering compliance review requires interpreting dimensions and spatial relationships in legacy two-dimensional plans, which text extracted through optical character recognition (OCR) alone cannot preserve. This study...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [What Did You Retrieve? Recovering Query Routing from Shared RAG Vector Indices](http://arxiv.org/abs/2612.27538v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Production retrieval-augmented generation (RAG) systems may share read-only vector indices across co-located workers to reduce memory duplication. We show that this sharing exposes query-dependent approximate nearest nei...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Beyond prediction: Toward explainable protein function annotation with ESM-2 and gradient-based saliency mapping.](https://pubmed.ncbi.nlm.nih.gov/43204566/)
  来源：PubMed | 日期：2026-01-01 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Predicting protein function from sequence is a central problem in computational biology. Although deep learning has advanced predictive accuracy, most models remain difficult to interpret, offering little insight into wh...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [ToolMol: Evolutionary Agentic Framework for Multi-objective Drug Discovery](http://arxiv.org/abs/2605.12784v3)
  来源：arXiv | 日期：2026-05-12 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Advances in large language models (LLMs) have recently opened new and promising avenues for small-molecule drug discovery. Yet existing LLM-based approaches for molecular generation often suffer from high rates of invali...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [PROPEL: Global Evolutionary Latents for Autoregressive Protein Language Models](http://arxiv.org/abs/2612.28043v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Autoregressive protein language models capture rich sequence regularities, but represent protein family information implicitly through shared model parameters and token-level hidden states. We introduce PROPEL (Protein R...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Optimizing RAG Performance through Regime-Dependent Causal Modeling](http://arxiv.org/abs/2612.26285v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) systems combine information retrieval with large language models to improve grounding, factual consistency, and domain adaptation. In practice, RAG performance depends on a heterogene...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Beyond Relevance: Utility-Centric Retrieval in the LLM Era](http://arxiv.org/abs/2604.08920v2)
  来源：arXiv | 日期：2026-04-10 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Information retrieval systems have traditionally optimized for topical relevance, the degree to which retrieved documents match a query. However, relevance only approximates a deeper goal: utility, namely, whether retrie...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation](http://arxiv.org/abs/2612.28510v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires select...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Interpretable Multimodal Cancer Prototyping with Whole Slide Images and Incompletely Paired Genomics](http://arxiv.org/abs/2511.21937v2)
  来源：arXiv | 日期：2025-11-26 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Multimodal approaches that integrate histology and genomics hold strong potential for precision oncology. However, phenotypic and genotypic heterogeneity limits the quality of intra-modal representations and hinders effe...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [TabPFN-Based Cross-Platform Transcriptomic Classification and Candidate Biomarker Prioritization in Lung Adenocarcinoma.](https://pubmed.ncbi.nlm.nih.gov/43197155/)
  来源：PubMed | 日期：2026-12-16 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Lung adenocarcinoma (LUAD) is a leading cause of cancer death, and its molecular heterogeneity creates a need for reliable diagnostic biomarkers. We evaluated TabPFN, a pretrained transformer for tabular data, for LUAD t...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [The impact of structural genomics on chemical probes.](https://pubmed.ncbi.nlm.nih.gov/43194713/)
  来源：PubMed | 日期：2026-12-16 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：The structural genomics movement of the past two decades has produced more than 19,000 protein structures across over 30 named initiatives, generated the open expression, purification, and crystallisation pipelines on wh...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Engineered Lactococcus cremoris as a living probe for multimodal gastrointestinal imaging.](https://pubmed.ncbi.nlm.nih.gov/43206178/)
  来源：PubMed | 日期：2026-12-17 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Tracking engineered bacteria within the gastrointestinal tract offers exciting opportunities for understanding their biological behavior and advancing their applications as microbial delivery systems. However, determinin...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions](http://arxiv.org/abs/2612.26017v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：In AI-train-AI, agents autonomously propose, implement, and evaluate machine learning solutions in a closed discovery loop. These experiments consume substantial resources and often fail or yield marginal gains. Under a ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Integrating Large Language Models and Machine Learning for Venous Thromboembolism Phenotyping Using Notes and Claims](https://www.medrxiv.org/content/10.64898/2026.12.15.26370566v1)
  来源：medRxiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Medical product safety surveillance relies on computable phenotypes; however, the most efficient approach to integrate large language models (LLMs) in phenotyping remains uncertain. We evaluated LLMs for generating train...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Advances in radiomics and multi-omics for risk stratification in cerebral cavernous malformations: a systematic review.](https://pubmed.ncbi.nlm.nih.gov/43207125/)
  来源：PubMed | 日期：2026-12-17 | 相关度：3.05 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Risk stratification for hemorrhage and surgical decision-making remain the cornerstone of managing cerebral cavernous malformations (CCMs). Because current clinical grading systems often fail to capture the biological he...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial intelligence in pediatric nephrology: current applications, challenges, and future perspectives.](https://pubmed.ncbi.nlm.nih.gov/43199667/)
  来源：PubMed | 日期：2026-12-16 | 相关度：3.05 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Pediatric nephrology encompasses a wide range of rare and clinically complex conditions, often requiring lifelong, multidisciplinary care. Diagnosis and management rely on imaging, pathology, biomarkers, and clinical jud...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
