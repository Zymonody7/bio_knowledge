# 每日论文监控日报 (2026-12-11)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 59 篇新论文。

## 抓取状态

- arXiv：成功，命中 53 篇
- PubMed：成功，命中 62 篇
- bioRxiv：成功，命中 14 篇
- medRxiv：成功，命中 25 篇

## 最值得看

### Foundation Model / Agent

- [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](http://arxiv.org/abs/2612.15808v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：8.9 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a sho...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MetaAlign: A multimodal foundation model for microbiome representation learning and host phenotype prediction](https://www.biorxiv.org/content/10.64898/2026.12.04.771530v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：7.45 | 新颖度：7.0
  匹配主题：sequencing_bioinformatics, foundation_model_agent, application_monitoring
  中文摘要：The gut microbiome is associated with host health and disease pathogenesis, providing a valuable basis for microbiome-based disease diagnosis and treatment response prediction. However, existing microbiome representation...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](http://arxiv.org/abs/2612.16089v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：9.6 | 新颖度：5.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Protein Language Models (pLMs) such as Evolutionary Scale Modeling-2 (ESM-2) have become widely used tools to predict how mutations affect protein stability ($ΔΔG$). They are assumed to be uniformly accurate for all muta...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 可追踪

### Foundation Model / Agent

- [TongGuOCR: A Layout-Aware and Token-Augmented OCR MLLM for Chinese Historical Documents](http://arxiv.org/abs/2608.07917v3)
  来源：arXiv | 日期：2026-08-08 | 相关度：7.5 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Chinese historical documents preserve valuable cultural heritage, but many collections remain accessible only as scanned page images, preventing full-text retrieval, collation, and computational analysis. Optical charact...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding](http://arxiv.org/abs/2612.14382v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：7.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on uni...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Out-of-distribution audit and post-hoc calibration of the CellGemma single-cell foundation model](https://www.biorxiv.org/content/10.64898/2026.12.06.771668v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Single-cell foundation models built on large language model backbones have been proposed to predict transcriptional responses to perturbations, yet their out-of-distribution (OOD) reliability remains largely untested. He...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [The CNeuroMod Dataset: Intensive Neuroimaging Across Diverse Tasks to Build Omnimodal Models of Individual Brains and Behaviour](https://www.biorxiv.org/content/10.64898/2026.12.02.770826v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：6.8 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Artificial neural networks can be trained to imitate both the brain activity and the behaviour of an individual, a framework to study how the brain processes information and a possible route toward more robust AI. Imitat...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery](http://arxiv.org/abs/2612.09490v2)
  来源：arXiv | 日期：2026-12-06 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence (AI) now excels on dry-lab benchmarks, raising expectations that AI scientists can design and run real experiments. Yet such benchmarks provide cheap, deterministic, resettable feedback, whereas p...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches](http://arxiv.org/abs/2612.14920v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：6.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection](http://arxiv.org/abs/2612.14246v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on Gra...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MRC-MMAgent: Reinforcement Learning for Multi-Role Collaboration in Multimodal Tool-Using Agents](http://arxiv.org/abs/2610.39324v3)
  来源：arXiv | 日期：2026-10-29 | 相关度：6.1 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Multimodal tool-using agents augment vision-language models with access to external information and capabilities, enabling them to solve knowledge-intensive and visually complex tasks that cannot be addressed using visua...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](http://arxiv.org/abs/2612.16148v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：6.1 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temp...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [HeveaDB V2: An Integrated Multi-omics Database for Rubber Tree with HeveaMind-Powered Intelligence](https://www.biorxiv.org/content/10.64898/2026.12.05.771561v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：The rubber tree (Hevea brasiliensis), as the primary source of natural rubber (NR), holds a significant economic significance. Rubber tree genomic, transcriptomic, and metabolomic data are distributed across repositories...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge](http://arxiv.org/abs/2612.15914v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) enable agents that can accelerate research in formally verifiable domains, but their utility in empirical or noisy settings such as drug discovery remains less well characterized. We examine ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data](http://arxiv.org/abs/2612.14150v2)
  来源：arXiv | 日期：2026-12-09 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Vision Language Models (VLMs) have extensive clinical applications, resulting in an increasing demand for medical VLMs. Despite their promising results, VLMs are susceptible to hallucinations that are clinically dangerou...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Authored skills improve accuracy in agentic pharmacogenomics but do not establish end-to-end clinical validation.](https://pubmed.ncbi.nlm.nih.gov/43166489/)
  来源：PubMed | 日期：2026-12-10 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：AI agents are becoming infrastructure for genomic analysis, but their output can scale faster than human validation. We used pharmacogenomics to test how trust can be engineered into one codifiable decision boundary. We ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](http://arxiv.org/abs/2612.17203v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：6.27
  匹配主题：foundation_model_agent
  中文摘要：Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Trimming antigen space for T cell receptors through conditional peptide generation](https://www.biorxiv.org/content/10.64898/2026.12.07.771801v2)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Identifying the natural peptide ligands recognized by a given T-cell receptor (TCR) in its restricting major histocompatibility complex (MHC) context remains a central obstacle in adaptive immunology, autoimmune target d...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes containing non-canonical amino acids using AlphaFold 3 Framework.](https://pubmed.ncbi.nlm.nih.gov/43168463/)
  来源：PubMed | 日期：2026-12-11 | 相关度：5.75 | 新颖度：7.03
  匹配主题：foundation_model_agent
  中文摘要：Cyclic peptides are promising candidates as therapeutics. While the design and modeling of peptides in general have seen rapid advances since the advent of modern machine learning methods, existing deep learning models c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Designing de-novo proteins with low host-cell toxicity through protein language model screening](https://www.biorxiv.org/content/10.64898/2026.12.04.771467v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：De-novo protein-design pipelines currently do not account for host-cell toxicity that may arise during and after expression of designed constructs. As a consequence, toxicity of designed constructs can lead to otherwise ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [BadRoute: Content-Agnostic Backdoor Attacks on Vision-Language Retrieval-Augmented Generation](http://arxiv.org/abs/2612.16247v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Vision-language retrieval-augmented generation (VL-RAG) pipelines are widely adopted to improve the performance of vision-language models (VLMs) on knowledge-intensive tasks. However, the addition of an external vision-l...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments](http://arxiv.org/abs/2612.17109v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：5.37
  匹配主题：foundation_model_agent
  中文摘要：We present our system for the GermEval 2025 Shared Task on Candy Speech Detection, which focuses on identifying and categorizing positive expressions in German YouTube comments. To address the task, we apply a Retrieval-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [AI-Assisted Pneumonia Detection, Localisation and Report Generation from Chest X-rays](https://www.medrxiv.org/content/10.64898/2026.03.20.26348879v2)
  来源：medRxiv | 日期：2026-12-08 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Pneumonia detection in chest X-rays (CXRs) is complicated by high inter-observer variability and overlapping radiographic patterns. While deep learning (DL) solutions show promise, limitations in generalisability and exp...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [A Modular Multiagent AI Explanation Framework and Causal Association Study for Risk Analysis of Alzheimer's Disease](https://www.medrxiv.org/content/10.64898/2026.12.05.26369743v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：ImportanceAlzheimers disease (AD) is the leading cause of dementia worldwide and represents a major public health challenge. Although machine learning (ML) models can achieve strong predictive performance, prediction alo...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing](http://arxiv.org/abs/2612.16054v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-stu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [SimpleFold2: Efficient Biomolecular Co-folding with Transformers](http://arxiv.org/abs/2612.08478v2)
  来源：arXiv | 日期：2026-12-05 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Biomolecular co-folding models jointly predict the 3D atomic structure of systems where a protein interacts with other proteins, ligands, and nucleic acids. Most modern co-folding models build on the AlphaFold architectu...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Personalized Language Models Encode Suicidal Ideation Even When They Do Not Express It](https://www.medrxiv.org/content/10.64898/2026.06.04.26354928v3)
  来源：medRxiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Fine-tuning a language model on one persons everyday text messages, then placing the resulting agent in standardized conversations, surfaces suicide risk signal more sharply than the persons own messages do. In 79 adults...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [VERITUM: An agentic workflow for complete, reproducible, and citation-verified evidence reports on tumor variants](https://www.medrxiv.org/content/10.64898/2026.12.06.26369774v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are increasingly used to write evidence reports for somatic mutations in cancer, but such reports can miss curated evidence, misstate what they cite, and change from run to run. We present VE...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A genomic foundation model for interpreting human genetic diversity](https://www.biorxiv.org/content/10.64898/2026.10.19.760276v2)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：4.6 | 新颖度：1.25
  匹配主题：pathogenomics, sequencing_bioinformatics
  中文摘要：Interpreting human genomes requires models that recognize shared biological functions while accounting for variation underlying traits, disease susceptibility and adaptation. Here we present hEVO, a genomic foundation mo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AI-Steered Experimentation Scales Discovery and Design of TCR Mimetic Antibodies](https://www.biorxiv.org/content/10.64898/2026.12.04.771381v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：3.1 | 新颖度：6.75
  匹配主题：未命中具体主题
  中文摘要：Therapeutic protein design is bottlenecked by insufficient data linking sequence to biological activity. Here we report a system to synthesize sequences from a defined distribution at massive scale and then profile their...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EcoXAI: Autonomous Agentic Ecosystem for Explainable Artificial Intelligence and Biomedical Discovery.](https://pubmed.ncbi.nlm.nih.gov/43158317/)
  来源：PubMed | 日期：2026-12-09 | 相关度：3.1 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：As biomedical datasets and knowledge graphs continue to grow in size, complexity, and heterogeneity, navigating and extracting actionable insights from them presents a major bottleneck for researchers. There is a clear n...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GENERator: A Long-Context Generative Genomic Foundation Model](http://arxiv.org/abs/2502.07272v6)
  来源：arXiv | 日期：2025-02-11 | 相关度：2.5 | 新颖度：2.0
  匹配主题：未命中具体主题
  中文摘要：Genomic foundation models hold promise for prediction and sequence design, yet key assumptions underlying their development remain insufficiently tested. We introduce GENERator, an autoregressive genomic foundation model...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A Semantically Enhanced Generative Foundation Model Improves Pathological Image Synthesis](http://arxiv.org/abs/2512.13164v3)
  来源：arXiv | 日期：2025-12-15 | 相关度：2.4 | 新颖度：1.5
  匹配主题：未命中具体主题
  中文摘要：The development of clinical-grade artificial intelligence in pathology is limited by the scarcity of diverse, high-quality annotated datasets. Generative models offer a potential solution but suffer from semantic instabi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](http://arxiv.org/abs/2612.17124v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：1.4 | 新颖度：5.64
  匹配主题：未命中具体主题
  中文摘要：LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly sh...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation](http://arxiv.org/abs/2612.17026v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Shadows Bypassing the Perimeter: An Empirical Study of an Unauthorized LLM Agent Deployment and Privilege Abuse in AI4Science HPC](http://arxiv.org/abs/2612.13458v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：While global industry and academia are racing to harness artificial intelligence to accelerate scientific discovery and productivity, AI Agents are quietly acquiring unprecedented operational privileges. When such immens...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era](http://arxiv.org/abs/2612.14701v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning, decision-making, and execution capabilities. Meanwhile, the service of ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DeltaScience: Benchmarking AI Agents on Real Scientific Problems](http://arxiv.org/abs/2611.35868v3)
  来源：arXiv | 日期：2026-11-26 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaS...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A Task-Level Analysis of Terminal-Bench-Science](http://arxiv.org/abs/2612.11203v3)
  来源：arXiv | 日期：2026-12-07 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combinati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Rapid Improvement in Brain Tumour Spatial Localisation Across Generations of General-Purpose Vision-Language Models](https://www.medrxiv.org/content/10.64898/2026.12.05.26369750v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：ObjectiveTo compare brain tumour detection and spatial localisation performance across general-purpose vision-language models (VLMs) evaluated in 2025 and 2026. MethodsThis retrospective study evaluated ten commercially ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Autonomous de novo protein binder design with Claude](https://www.biorxiv.org/content/10.64898/2026.11.29.770055v1)
  来源：bioRxiv | 日期：2026-12-08 | 相关度：2.4 | 新颖度：6.5
  匹配主题：未命中具体主题
  中文摘要：Deep-learning methods for protein structure generation, sequence design, and structure prediction now enable de novo binder design against many targets using only tens of designs. A design campaign nonetheless demands ex...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification](http://arxiv.org/abs/2612.14537v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：1.5
  匹配主题：未命中具体主题
  中文摘要：As AI-assisted writing becomes common, checking whether cited sources truly support scientific claims is increasingly important. Existing tools can detect non-existent references, but they do not address claim-source mis...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Context Access Divide: Interaction-Level Architecture as a Complementary Dimension of Agentic Inequality](http://arxiv.org/abs/2607.08495v2)
  来源：arXiv | 日期：2026-07-09 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Sharp et al. (2025) introduce "agentic inequality" as a framework for analyzing disparities in access to AI agents across three dimensions: availability, quality, and quantity. These person- and organization-level dimens...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Pointing the Way, Hiding the Destination: Practical Private Dense Retrieval at Scale](http://arxiv.org/abs/2608.25735v4)
  来源：arXiv | 日期：2026-08-26 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Hosted retrieval-augmented generation (RAG) and semantic search let users query proprietary corpora under two competing requirements: hiding each query and selection while revealing only the k authorized documents. Exist...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](http://arxiv.org/abs/2612.14996v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieva...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Bi-TEAM: A Unified Cross-Scale Representation Learning Framework for Chemically Modified Biomolecules.](https://pubmed.ncbi.nlm.nih.gov/43155856/)
  来源：PubMed | 日期：2026-12-08 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Representation learning for biomolecules faces a critical trade-off: protein language models capture long-range biological semantics but miss fine-grained chemical details, whereas chemical models encode atomic informati...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools](http://arxiv.org/abs/2612.14857v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：It is inefficient and expensive to have clinicians manually pull information from electronic medical records (EMRs) and decide the inputs for systems like surgical risk calculators, such as extracting relevant informatio...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.15364v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Anchor Where the Student Goes: Teacher-Regularized RL for English-Evidence Cross-Lingual RAG](http://arxiv.org/abs/2607.02966v3)
  来源：arXiv | 日期：2026-07-03 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Cross-lingual retrieval-augmented generation (RAG) must often answer non-English questions from English passages. In this English-evidence regime, LLMs tend to drift into English and use the evidence unreliably. Both fai...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LipidBoltz: fine-tuning a co-folding method for structure prediction of non-annular lipid-protein complexes](https://www.biorxiv.org/content/10.64898/2026.12.05.771604v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Lipids can bind to well-defined protein pockets to form non-annular lipid--protein complexes that regulate immune recognition, lipid transport, cell signaling, metabolism, and other biological processes. However, existin...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [HeteroLLM: Efficient Deployment Framework for Fine-grained Disaggregated LLM Inference](http://arxiv.org/abs/2612.15731v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Long-context techniques in agentic LLM workloads, such as sparse attention, retrieval-augmented generation (RAG), and recurrent models, introduce computational heterogeneity across fine-grained sub-computations, while em...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [GRIPS: Evidence-grounded RAG for Sustainable Public Procurement](http://arxiv.org/abs/2612.14742v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Sustainable public procurement requires evidence-based sustainability criteria, yet drafting them remains manual, time-consuming, and difficult to standardize across groups of goods and services. We present GRIPS (Ground...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization](http://arxiv.org/abs/2612.14550v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Legal retrieval-augmented generation (RAG) has become an effective paradigm for answering domain-grounded legal questions. However, existing legal RAG systems remain limited in two aspects: (i) reasoning follows a query-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Patient-Reported Listening Needs, Audiometry, Age, and Sex Among Hearing Aid Candidates in France](https://www.medrxiv.org/content/10.64898/2026.12.08.26369953v1)
  来源：medRxiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Importance : Hearing aid fitting is planned mainly from the audiogram, yet patients seek help for specific listening situations. Whether audiometry predicts these situations is unknown. Objective : To quantify how much a...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Shape engineered gold nanoparticle platforms for specific and sensitive detection of bacterial infections.](https://pubmed.ncbi.nlm.nih.gov/43159461/)
  来源：PubMed | 日期：2026-12-09 | 相关度：3.8 | 新颖度：0.25
  匹配主题：foundation_model_agent, application_monitoring
  中文摘要：Rapid and precise identification of bacterial pathogens is crucial for timely infection management and for reducing the inappropriate use of broad-spectrum antibiotics. However, conventional culture-based detection metho...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](http://arxiv.org/abs/2612.09303v2)
  来源：arXiv | 日期：2026-12-06 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Radiogenomics for precision radiotherapy: current resources, classification frameworks, and infrastructure gaps.](https://pubmed.ncbi.nlm.nih.gov/43153167/)
  来源：PubMed | 日期：2026-12-08 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Radiogenomics in radiation oncology requires patient-level molecular data (tumour-derived or germline) used with radiotherapy-relevant imaging, dose, or outcome; studies without that substrate are radiomics or dosiomics....
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Biomarker-Guided Management of Oligometastatic and Oligoprogressive Prostate Cancer.](https://pubmed.ncbi.nlm.nih.gov/43153978/)
  来源：PubMed | 日期：2026-12-08 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Oligometastatic and oligoprogressive prostate cancer represent clinically actionable but biologically heterogeneous disease states in which lesion count alone does not fully capture metastatic potential or treatment sens...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.14597v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：A document update can make a previously correct answer obsolete even when a retrieval-augmented generation (RAG) system sends the generator exactly the same request. We evaluate a retesting procedure that rebuilds the po...
  为什么值得看：Exact Request Reuse for Regression Testi 与你的主题有弱匹配，暂时保留作低优先级跟踪。
