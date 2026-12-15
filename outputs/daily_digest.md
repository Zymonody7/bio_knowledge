# 每日论文监控日报 (2026-12-15)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 34 篇新论文。

## 抓取状态

- arXiv：成功，命中 35 篇
- PubMed：成功，命中 37 篇
- bioRxiv：成功，命中 15 篇
- medRxiv：成功，命中 5 篇

## 最值得看

今天这一档没有命中论文。

## 可追踪

### Foundation Model / Agent

- [Boltzmann Is All You Need](http://arxiv.org/abs/2612.22072v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Boltzmann defined entropy as the logarithm of physical microstates (1877), Shannon derived the same form for message uncertainty (1948), and Jaynes proved that maximizing Shannon entropy at fixed mean energy yields the B...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A health world model for quantitative reasoning on longitudinal health profiles](https://www.medrxiv.org/content/10.64898/2026.10.03.26364142v3)
  来源：medRxiv | 日期：2026-12-13 | 相关度：7.15 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：Medical large language models have shown promise in medical knowledge retrieval and clinical reasoning but remain limited in quantitative reasoning over longitudinal health data, partly due to the lack of effective data ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Right Genes, Wrong Experiment: How Much Do LLM Gene Rankings Depend on the Assay?](http://arxiv.org/abs/2612.18285v2)
  来源：arXiv | 日期：2026-12-11 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Language models can now rank the genes most likely to matter in a CRISPR screen, and their rankings beat chance by a wide margin. It is unclear how much of that score comes from reading the experiment and how much from k...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Hierarchical Sim-GraphRAG for LLM-Assisted Conceptual Design of a Dual-Arm Space Robot Capturing Tumbling Targets](http://arxiv.org/abs/2612.22023v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Conceptual design of a free-flying dual-arm space robot for tumbling-target capture requires multibody dynamics (MBD) simulations across diverse mission conditions. High solver cost restricts the number of design of expe...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Rethinking In-Context Learning for Emotion Recognition in Conversations: From Prompting to Demonstration-Augmented Instruction Tuning](http://arxiv.org/abs/2508.11889v2)
  来源：arXiv | 日期：2025-08-16 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Emotion recognition in conversations (ERC) requires identifying the emotion of each utterance by jointly considering dialogue history and speaker interactions. Despite recent advances in large language models (LLMs) for ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AI agents can edit a simulated biological brain connectome](https://www.biorxiv.org/content/10.64898/2026.12.08.772413v1)
  来源：bioRxiv | 日期：2026-12-14 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Complete wiring diagrams (connectomes) of biological brains are becoming available, and they can be turned into computer simulations. We built a method in which a general-purpose large language model edits such a wiring ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Benchmarking large language models for antibody binding prediction with BaGround](http://arxiv.org/abs/2612.21346v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Antibody discovery outpaces lab testing, making computational screening essential. To test whether general-purpose large language models (LLMs) can predict antibody-antigen binding from sequence alone, BaGround benchmark...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Subtext: Condensing and Serving Knowledge for Data Agents at Tencent WeData](http://arxiv.org/abs/2612.21432v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：At Tencent, we deploy data agents that use large language models (LLMs) to interpret natural language queries, autonomously retrieve, analyze, and process data in the enterprise data warehouse, and directly generate busi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [BioScout: Agentic Evidence Navigation for Biomedical Knowledge Graph Link Prediction](http://arxiv.org/abs/2612.20542v1)
  来源：arXiv | 日期：2026-12-13 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Link prediction over biomedical knowledge graphs (KGs) supports drug repurposing, drug-drug interaction prediction, and target discovery. Compared with general KGs, biomedical KGs involve specialized relation semantics, ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](http://arxiv.org/abs/2612.22469v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingl...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [In-Context Learning with Tabular Foundation Models and Problem Transformations for Multilabel Antimicrobial Prediction](http://arxiv.org/abs/2608.30337v3)
  来源：arXiv | 日期：2026-08-31 | 相关度：4.7 | 新颖度：6.5
  匹配主题：sequencing_bioinformatics, foundation_model_agent
  中文摘要：Antimicrobial peptides (AMPs) often act against multiple pathogen classes, making multi-label activity prediction a more realistic screening target than binary antimicrobial classification. The ESCAPE benchmark formalize...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [MAP4CS: A Multi-dimensional Data Pruning Framework for Efficient Code Retriever Fine-tuning](http://arxiv.org/abs/2610.11727v2)
  来源：arXiv | 日期：2026-10-08 | 相关度：6.15 | 新颖度：6.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has become a cornerstone in software engineering for enhancing Large Language Models (LLMs) with domain-specific knowledge. However, adapting code retrievers to evolving repositories ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Guiding AAV capsid library design without new viability data](https://www.biorxiv.org/content/10.64898/2026.06.11.731521v2)
  来源：bioRxiv | 日期：2026-12-13 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Peptide insertion can redirect adeno-associated virus (AAV) vectors toward new tissues and clinical applications, but the modified capsid must remain viable: able to fold, assemble, and stay stable. Previous studies have...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Dissecting cellular remodeling and molecular responses in human immune aging with PRIMORA](https://www.biorxiv.org/content/10.64898/2026.12.10.773106v1)
  来源：bioRxiv | 日期：2026-12-14 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Single-cell atlases are a common reference for human immune aging, yet annotating new data directly, separating proportion shifts from continuous within-type changes, and linking gene changes to aging states remain diffi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [DriveMCP: An Agentic AI framework for Advanced Driver Assistance System](http://arxiv.org/abs/2609.17247v2)
  来源：arXiv | 日期：2026-09-15 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：An agentic AI driver-assistance framework that integrates perception, compliance reasoning, vehicle-state interpretation, and safety arbitration into a modular and auditable pipeline. The architecture, referred to as Dri...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Large Language Models for Statistical Analysis in Electronic Health Record-Based Real-World Evidence Generation](https://www.medrxiv.org/content/10.64898/2026.12.11.26370269v1)
  来源：medRxiv | 日期：2026-12-15 | 相关度：4.75 | 新颖度：6.37
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) have the potential to automate statistical analysis for real-world evidence (RWE) generation from electronic health records. We developed BioStatLLM, a structured zero-shot prompting framewor...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 低优先级

### Foundation Model / Agent

- [Extended analysis of EIN-RECAP: Evidence-Grounded Multi-Agent Summarization and Retrieval of Infectious-Disease Expert Discussions](https://www.medrxiv.org/content/10.64898/2026.11.05.26367381v2)
  来源：medRxiv | 日期：2026-12-14 | 相关度：2.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Infectious disease experts exchange practical knowledge through clinical discussions, but identifying relevant information across years of conversations is difficult. These discussions often contain differing opinions an...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [TabOmics: A Small, Open Tabular Foundation Model for Wide Omics Data](http://arxiv.org/abs/2611.15329v2)
  来源：arXiv | 日期：2026-11-11 | 相关度：1.7 | 新颖度：6.75
  匹配主题：未命中具体主题
  中文摘要：Omics studies often produce tables with thousands to tens of thousands of molecular features and few samples. Tabular foundation models use diverse strategies to predict labels for such tables, with some relying on in-co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Looped Transformers Share One Feature Space and Repair Removed Features](http://arxiv.org/abs/2612.21288v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：1.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Looped transformers run the same block of layers several times, and pretrained looped models now exist for text (Ouro) and proteins (recAMPLIFY). Sparse autoencoders (SAEs), which split activations into interpretable fea...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ARM-RSPA: Augmented Reality Meeting with Real-Time Summarization and Playback Assistant](http://arxiv.org/abs/2612.20534v1)
  来源：arXiv | 日期：2026-12-13 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Augmented Reality (AR) meetings enable immersive collaboration but impose high cognitive load because speech, visual context, and 3D spatial interactions aretransientanddifficulttoreview.Thisworkinvestigateswhetherreal- ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SORCERER: A Systematic Methodology For Deriving Contextual Legal Requirements](http://arxiv.org/abs/2612.20907v1)
  来源：arXiv | 日期：2026-12-13 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：As AI agents increasingly support users in everyday tasks with legal implications, such as tax filing and estate planning, there is a growing need to capture legal requirements that apply to users' specific circumstances...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Literature-Grounded Bayesian Optimization for Sample-Efficient Molecular and Materials Discovery](http://arxiv.org/abs/2612.06661v2)
  来源：arXiv | 日期：2026-12-04 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Bayesian optimisation (BO) can find better molecules and materials from fewer costly experiments, but it ignores what decades of chemical literature already know about which molecular features drive a target property. We...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization](http://arxiv.org/abs/2612.22237v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Artificial intelligence (AI) has enabled major scientific discoveries across disciplines, driven by billion-parameter domain models and high-throughput inference pipelines. However, existing acceleration efforts focus ma...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [How Ground Truth Shapes Retrieval Scores: Evidence-Aware Evaluation of a Retrieval-Augmented Generation System for Breast Lesions](http://arxiv.org/abs/2610.31606v3)
  来源：arXiv | 日期：2026-10-22 | 相关度：1.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval scores for clinical RAG are usually reported against one annotated chunk per query, mixing retriever quality with annotation coverage. We describe RAG-MAMA, an evidence-aware evaluation protocol for question an...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [DynaKRAG: A Unified Framework for Learnable Evidence Control in Multi-Hop Retrieval-Augmented Generation](http://arxiv.org/abs/2607.06507v3)
  来源：arXiv | 日期：2026-07-07 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation (RAG) acquires evidence sequentially, with each document contributing supporting facts, bridge entities, query refinements, or sufficient evidence for answering. We introduce Dyna...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [High-throughput mapping of kinase-substrate interactions with protein language models and phospho-PCA](https://www.biorxiv.org/content/10.64898/2026.10.26.762004v2)
  来源：bioRxiv | 日期：2026-12-13 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Protein phosphorylation is a key regulator of cellular physiology, yet major gaps remain in our understanding of the human kinome. A substantial fraction of measured human phosphosites lacks an assigned upstream kinase, ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Future directions and challenges of drug development and non-human primate models.](https://pubmed.ncbi.nlm.nih.gov/42988150/)
  来源：PubMed | 日期：2026-12-15 | 相关度：5.75 | 新颖度：0.87
  匹配主题：foundation_model_agent
  中文摘要：Gene and cell therapy are transforming therapeutic approaches for genetic diseases and malignancies. This review examines the current role and future directions of non-human primate (NHP) models in preclinical safety eva...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CreatiPhage-1.6: Scaling an autoregressive DNA language model for bacteriophages](https://www.biorxiv.org/content/10.64898/2026.11.30.769980v2)
  来源：bioRxiv | 日期：2026-12-13 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：We present CreatiPhage-1.6, a 299.06M-parameter autoregressive DNA language model for bacteriophages pretrained exclusively on 918,726 viral records spanning 39.90 billion bases. Building on the stabilized training recip...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [An Interpretable and Invertible Structure-Chemistry Distance for Crystals](http://arxiv.org/abs/2612.22052v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Evaluating generative models of crystals relies on a distance between structures, but the learned featurisers give distances that cannot be decomposed and representations that cannot be inverted. The augmented average mi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Self-supervised deep learning methods for medical image analysis](http://arxiv.org/abs/2612.20710v1)
  来源：arXiv | 日期：2026-12-13 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Deep learning has been widely applied across many domains, mainly for its ability to learn representations from raw data. However, its success has largely depended on the availability of large annotated datasets, a requi...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [From mechanistic simulation to agentic operational intelligence for adaptive and sustainable wastewater treatment](http://arxiv.org/abs/2612.21545v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Wastewater treatment plants face increasing pressure to meet stringent effluent standards while reducing energy consumption and greenhouse gas (GHG) emissions. Although mechanistic process models provide a rigorous basis...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [VetoRAG: Claim-Graph Defense against Misinformation in Long-Form RAG](http://arxiv.org/abs/2607.05069v2)
  来源：arXiv | 日期：2026-07-06 | 相关度：0.7 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-Augmented Generation (RAG) improves factuality by grounding LLMs in external evidence, but topically relevant passages may contain plausible misinformation that undermines long-form answers. We introduce VetoRA...
  为什么值得看：VetoRAG: Claim-Graph Defense against Mis 与你的主题有弱匹配，暂时保留作低优先级跟踪。

- [Enhancing Transition Pattern Memorization and Generalization in Generative Recommendation](http://arxiv.org/abs/2612.21865v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Autoregressive generative recommendation (AGR) based on semantic IDs (SIDs) promotes knowledge sharing and generalization via shared tokens but may hinder transition pattern memorization due to weaker item distinctions. ...
  为什么值得看：Enhancing Transition Pattern Memorizatio 与你的主题有弱匹配，暂时保留作低优先级跟踪。

- [Policy-Gated Verifiable Inference for GraphRAG](http://arxiv.org/abs/2612.20492v1)
  来源：arXiv | 日期：2026-12-13 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Deploying retrieval-augmented generation (RAG) in high-risk, audit-critical environments requires verifiable evidence provenance and immutable state. Standard textual citations provide surface-level attribution but fail ...
  为什么值得看：Policy-Gated Verifiable Inference for Gr 与你的主题有弱匹配，暂时保留作低优先级跟踪。
