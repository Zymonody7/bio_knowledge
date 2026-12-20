# 每日论文监控日报 (2026-12-20)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 29 篇新论文。

## 抓取状态

- arXiv：成功，命中 16 篇
- PubMed：成功，命中 18 篇
- bioRxiv：成功，命中 14 篇
- medRxiv：成功，命中 13 篇

## 最值得看

今天这一档没有命中论文。

## 可追踪

### 方法创新

- [Interpretable Antimicrobial Peptide Activity Prediction for E. coli Using Contrastive Regression and Sparse Autoencoders](https://www.biorxiv.org/content/10.64898/2026.12.15.774244v2)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：10.0 | 新颖度：0.5
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Antimicrobial resistance (resistance to traditional antibiotics) was estimated to cause 1.27 million deaths worldwide in 2019 [1]. Antimicrobial peptides (AMPs) are short peptides that have antimicrobial properties again...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [EnzymeForge: Enzyme Function Prediction Under Entry-Disjoint Evaluation](http://arxiv.org/abs/2612.28687v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：7.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Computational enzyme function prediction annotates protein sequences that lack experimental characterization, but on standard benchmarks, most test enzymes have a close homolog in the training data, so accuracy may overs...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Family-Specific Protein Language Model Fine-Tuning Enables the Generation of Functional PET-Degrading Enzymes](https://www.biorxiv.org/content/10.64898/2026.12.01.769756v2)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：The discovery and engineering of polyethylene terephthalate (PET)-degrading enzymes are constrained by the limited diversity of experimentally characterized PET hydrolases and the vast protein sequence space available fo...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Protein language model enables metagenomic-scale reconstruction of viral structural evolution](https://www.biorxiv.org/content/10.64898/2026.12.16.774483v1)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Structural phylogenetics promises to resolve deeper evolutionary relationships across the vast, rapidly evolving virosphere, but viral proteins are underrepresented in existing sequence-to-structure inference models. We ...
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

### 产品应用 / 监测落地

- [Translating Virtual Cells into Drug Discovery: A Regulatory-Program-Based Cell State Language for Target Identification and Intervention Planning](https://www.biorxiv.org/content/10.64898/2026.12.02.770721v3)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：AI-driven virtual cells promise to accelerate target identification and preclinical validation by forecasting cellular responses to genetic and chemical perturbations in silico. Yet current single-cell foundation models ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Revision Behavior and Explainability in Adaptive LLM Swarms for ICU Mortality Risk Prediction: A Two-Dataset Evaluation](https://www.medrxiv.org/content/10.64898/2026.09.01.26361960v2)
  来源：medRxiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Purpose: To assess how revising specialist estimates in a swarm of large language models changes mortality risk scores for intensive care unit (ICU) encounters. Methods: We retrospectively analyzed 1,607 eICU encounters ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Multi-model LLM assessment of Quality Control Circle methodological quality: a designed-anchor reliability study](https://www.medrxiv.org/content/10.64898/2026.08.12.26360276v3)
  来源：medRxiv | 日期：2026-12-19 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Background: Quality Control Circle (QCC) reports are often reviewed qualitatively, but reviewer workload and inter-rater variability make large-scale assessment difficult. We evaluated whether multiple large language mod...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Training Thermodynamic Language Models for Code by Semantic Mutational Learning](http://arxiv.org/abs/2612.29391v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Code large language models (LLMs) learn single-sequence (one-body) distributions of syntactic plausibility, yet token likelihood cannot separate specification-satisfying programs from fluent hallucinations, just as prote...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Reasoning Language Models: A Blueprint](http://arxiv.org/abs/2501.11223v5)
  来源：arXiv | 日期：2025-01-20 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Reasoning language models (RLMs), also known as Large Reasoning Models (LRMs), such as OpenAI's o1 and o3, DeepSeek-R1, and Alibaba's QwQ, have redefined AI's problem-solving capabilities by extending large language mode...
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

### 数据集 / Benchmark

- [Chemically Grounded Agentic Molecular Structure Elucidation from Experimental NMR Data](http://arxiv.org/abs/2612.28288v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：4.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are becoming central tools in scientific discovery. We present a chemically grounded agentic nuclear magnetic resonance (NMR) elucidation pipeline that assigns molecular connectivity from a f...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [MVP-DBP: Integrating multi-view protein language models for DNA-binding protein identification.](https://pubmed.ncbi.nlm.nih.gov/43211950/)
  来源：PubMed | 日期：2026-12-18 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：The identification of DNA-binding proteins (DBPs) is essential for elucidating the structure-function relationships of biological macromolecules and understanding gene regulation. Experimental identification approaches a...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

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

- [Porphyromonas gingivalis GroEL Impairs Salivary Gland Organoid Differentiation and Exacerbates Radiation-Induced Gland Dysfunction in Mice.](https://pubmed.ncbi.nlm.nih.gov/43211109/)
  来源：PubMed | 日期：2026-12-18 | 相关度：5.0 | 新颖度：0.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Head and neck radiotherapy frequently causes irreversible salivary gland hypofunction and xerostomia, leading to rampant caries, periodontal breakdown, and compromised oral health-related quality of life. Periodontitis i...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [QMMR: Quantum-Inspired Redundancy Control for Retrieval-Augmented Generation](http://arxiv.org/abs/2612.28510v1)
  来源：arXiv | 日期：2026-12-17 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation has rapidly emerged as a cornerstone for grounding Large Language Models (LLMs) in domain-specific knowledge. In this context, query-focused retrieval over related documents requires select...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Genomint-GKG Fungus Edition: an integrative omics system built on a GFA Knowledge Graph to explore the diversity of whole annotated pangenomes](https://www.biorxiv.org/content/10.64898/2026.12.15.774339v1)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：3.65 | 新颖度：5.25
  匹配主题：pathogenomics, sequencing_bioinformatics
  中文摘要：The construction of pangenome graphs has become a common practice, yet their use in biological research remains challenging. Each physical assembly is annotated with its own coordinates, and there is no standard format f...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [dbGIST: A Multi-Omics Resource for Target Exploration and Cross-Dataset Validation in Gastrointestinal Stromal Tumors](https://www.biorxiv.org/content/10.64898/2026.05.22.727292v2)
  来源：bioRxiv | 日期：2026-12-17 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Gastrointestinal stromal tumors (GISTs) are the most common mesenchymal neoplasms of the gastrointestinal tract, yet GIST-specific omics evidence remains scattered across small cohorts and is not represented as a dedicat...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Interpretable Multimodal Cancer Prototyping with Whole Slide Images and Incompletely Paired Genomics](http://arxiv.org/abs/2511.21937v2)
  来源：arXiv | 日期：2025-11-26 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Multimodal approaches that integrate histology and genomics hold strong potential for precision oncology. However, phenotypic and genotypic heterogeneity limits the quality of intra-modal representations and hinders effe...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Engineered Lactococcus cremoris as a living probe for multimodal gastrointestinal imaging.](https://pubmed.ncbi.nlm.nih.gov/43206178/)
  来源：PubMed | 日期：2026-12-17 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Tracking engineered bacteria within the gastrointestinal tract offers exciting opportunities for understanding their biological behavior and advancing their applications as microbial delivery systems. However, determinin...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [CueCut: Non-Generative Event-Based Retrieval for Efficient Clinical Information Extraction from Longitudinal Health Records](https://www.medrxiv.org/content/10.64898/2026.12.16.26369860v1)
  来源：medRxiv | 日期：2026-12-18 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Background. Extracting information from longitudinal electronic health records (EHRs) remains challenging. Conventional retrieval relies on fixed-size text chunks, while large language models (LLMs) repeatedly reprocess ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Integrating Large Language Models and Machine Learning for Venous Thromboembolism Phenotyping Using Notes and Claims](https://www.medrxiv.org/content/10.64898/2026.12.15.26370566v1)
  来源：medRxiv | 日期：2026-12-17 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Medical product safety surveillance relies on computable phenotypes; however, the most efficient approach to integrate large language models (LLMs) in phenotyping remains uncertain. We evaluated LLMs for generating train...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Evaluating large language models for clinical decision support in resource-constrained settings: protocol for a multicountry prospective observational platform study with a primary healthcare use case (silentMOOVE)](https://www.medrxiv.org/content/10.64898/2026.12.16.26370656v1)
  来源：medRxiv | 日期：2026-12-18 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Introduction Large language models (LLMs) show promise for improving clinical decision-making in low-resource primary healthcare (PHC) settings. However, most LLMs are developed and evaluated in high-resource settings an...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Advances in radiomics and multi-omics for risk stratification in cerebral cavernous malformations: a systematic review.](https://pubmed.ncbi.nlm.nih.gov/43207125/)
  来源：PubMed | 日期：2026-12-17 | 相关度：3.05 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Risk stratification for hemorrhage and surgical decision-making remain the cornerstone of managing cerebral cavernous malformations (CCMs). Because current clinical grading systems often fail to capture the biological he...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
