# 每日论文监控日报 (2026-12-12)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 33 篇新论文。

## 抓取状态

- arXiv：成功，命中 24 篇
- PubMed：成功，命中 59 篇
- bioRxiv：成功，命中 15 篇
- medRxiv：成功，命中 15 篇

## 最值得看

### Foundation Model / Agent

- [Knowledge-Data-Driven Multimodal Fusion Framework for Pathogen-Category Classification in Pediatric Community-Acquired Pneumonia: Development and Validation Study.](https://pubmed.ncbi.nlm.nih.gov/43170401/)
  来源：PubMed | 日期：2026-12-10 | 相关度：10.0 | 新颖度：6.7
  匹配主题：sequencing_bioinformatics, foundation_model_agent
  中文摘要：The treatment of pediatric community-acquired pneumonia (CAP) is challenged by difficulties in accurately identifying causative pathogens. Existing clinical prediction approaches, many of which rely on conventional stati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [CellDev-LLM: A Multimodal Large Language Model Framework for Predicting Cellular Dynamics during Caenorhabditis elegans Embryogenesis](http://arxiv.org/abs/2612.15808v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：8.9 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Here we ask whether representations from a pretrained multimodal large language model can predict the behavior of individual cells during Caenorhabditis elegans embryogenesis. Our framework, CellDev-LLM, serializes a sho...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data](http://arxiv.org/abs/2612.14150v2)
  来源：arXiv | 日期：2026-12-09 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Vision Language Models (VLMs) have extensive clinical applications, resulting in an increasing demand for medical VLMs. Despite their promising results, VLMs are susceptible to hallucinations that are clinically dangerou...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Diagnosing and Correcting Structural Deficiencies in Protein Language Model-Based Mutation Stability Predictions](http://arxiv.org/abs/2612.16089v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：9.6 | 新颖度：0.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Protein Language Models (pLMs) such as Evolutionary Scale Modeling-2 (ESM-2) have become widely used tools to predict how mutations affect protein stability ($ΔΔG$). They are assumed to be uniformly accurate for all muta...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [FARM: Forecasting Antibiotic Resistance in Mycobacterium tuberculosis using biophysics and machine learning](https://www.biorxiv.org/content/10.64898/2026.07.23.740359v2)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：7.8 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Antibiotic-resistant tuberculosis remains a major public health challenge, and rapid diagnosis of resistant infections based on genomic markers holds promise for improving time to effective treatment. However, the vast m...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](http://arxiv.org/abs/2612.17203v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Graph-Residual: Controlled Relational Adaptation of Protein Language Model Embeddings with Heterogeneous Biological Context](https://www.biorxiv.org/content/10.64898/2026.12.06.771805v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Pretrained protein language models (PLMs) capture sequence-derived regularities but do not directly encode heterogeneous biological relationships. Here we introduce Graph-Residual, a controlled relational adaptation fram...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Genome-based prioritization of probiotic candidates with L2b-Probiotics](https://www.biorxiv.org/content/10.64898/2026.12.07.771955v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Identifying candidate probiotic strains from microbial genomes remains challenging: existing computational tools typically model genome sequences without learning which genes drive probiotic function, and their accuracy ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Empowering Pharmacogenomics With Artificial Intelligence and Its Significance in Personalized Medicine.](https://pubmed.ncbi.nlm.nih.gov/43169082/)
  来源：PubMed | 日期：2026-01-01 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Advances in personalized medicine and the falling cost of next-generation sequencing have made it feasible to adjust drug therapy according to an individual's genetic constitution. For a defined set of drug-gene pairs su...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Using GPT-5.1 to Automate the Generation of Lay Summaries for Cancer Publications: Human-centric Quantitative and Qualitative Evaluation](https://www.biorxiv.org/content/10.64898/2025.12.11.693290v2)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Background: Cancer research literature is often riddled with technical jargon that limits its comprehension by laypersons. Individuals interested in research studies find the relevant literature overwhelming, which may l...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Personalized Language Models Encode Suicidal Ideation Even When They Do Not Express It](https://www.medrxiv.org/content/10.64898/2026.06.04.26354928v3)
  来源：medRxiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Fine-tuning a language model on one persons everyday text messages, then placing the resulting agent in standardized conversations, surfaces suicide risk signal more sharply than the persons own messages do. In 79 adults...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MRC-MMAgent: Reinforcement Learning for Multi-Role Collaboration in Multimodal Tool-Using Agents](http://arxiv.org/abs/2610.39324v3)
  来源：arXiv | 日期：2026-10-29 | 相关度：6.1 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Multimodal tool-using agents augment vision-language models with access to external information and capabilities, enabling them to solve knowledge-intensive and visually complex tasks that cannot be addressed using visua...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adaptive Memory-Augmented Large Multimodal Model for Unified Video Segmentation and Understanding](http://arxiv.org/abs/2612.16148v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：6.1 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Multimodal large language models exhibit powerful open-ended reasoning for images and short videos. Yet for video segmentation and understanding, existing approaches mostly depend on instant observations or implicit temp...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Accelerating QSAR Modeling with Human-AI Collaboration: A Case Study from a Computational Blind Challenge](http://arxiv.org/abs/2612.15914v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) enable agents that can accelerate research in formally verifiable domains, but their utility in empirical or noisy settings such as drug discovery remains less well characterized. We examine ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AI-Steered Experimentation Scales Discovery and Design of TCR Mimetic Antibodies](https://www.biorxiv.org/content/10.64898/2026.12.04.771381v2)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：3.1 | 新颖度：1.75
  匹配主题：未命中具体主题
  中文摘要：Therapeutic protein design is bottlenecked by insufficient data linking sequence to biological activity. Here we report a system to synthesize sequences from a defined distribution at massive scale and then profile their...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EcoXAI: Autonomous Agentic Ecosystem for Explainable Artificial Intelligence and Biomedical Discovery.](https://pubmed.ncbi.nlm.nih.gov/43158317/)
  来源：PubMed | 日期：2026-12-09 | 相关度：3.1 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：As biomedical datasets and knowledge graphs continue to grow in size, complexity, and heterogeneity, navigating and extracting actionable insights from them presents a major bottleneck for researchers. There is a clear n...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Taxonomy-Augmented Synthetic Training Improves Dense Candidate-Job Retrieval: An ESCO Fine-Tuning Study with Multi-Judge LLM Evaluation](http://arxiv.org/abs/2612.17026v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：We compare ESCO-augmented Cached-MNRL fine-tuning with the Source encoder from our companion study on semantic candidate-job matching. Source is that study's iteration-3 MNRL EmbeddingGemma checkpoint, trained on 110,483...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [RoMem: Role-Owned Memory with Collaboration Traces for Multi-Agent Systems](http://arxiv.org/abs/2612.17124v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：LLM-based multi-agent systems (MAS) solve complex tasks through role specialization and collaboration, but continual improvement requires reusing past collaborative experience. Existing MAS memory designs are commonly sh...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Authored skills improve accuracy in agentic pharmacogenomics but do not establish end-to-end clinical validation.](https://pubmed.ncbi.nlm.nih.gov/43166489/)
  来源：PubMed | 日期：2026-12-10 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：AI agents are becoming infrastructure for genomic analysis, but their output can scale faster than human validation. We used pharmacogenomics to test how trust can be engineered into one codifiable decision boundary. We ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Pointing the Way, Hiding the Destination: Practical Private Dense Retrieval at Scale](http://arxiv.org/abs/2608.25735v4)
  来源：arXiv | 日期：2026-08-26 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Hosted retrieval-augmented generation (RAG) and semantic search let users query proprietary corpora under two competing requirements: hiding each query and selection while revealing only the k authorized documents. Exist...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes containing non-canonical amino acids using AlphaFold 3 Framework.](https://pubmed.ncbi.nlm.nih.gov/43168463/)
  来源：PubMed | 日期：2026-12-11 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Cyclic peptides are promising candidates as therapeutics. While the design and modeling of peptides in general have seen rapid advances since the advent of modern machine learning methods, existing deep learning models c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [BadRoute: Content-Agnostic Backdoor Attacks on Vision-Language Retrieval-Augmented Generation](http://arxiv.org/abs/2612.16247v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Vision-language retrieval-augmented generation (VL-RAG) pipelines are widely adopted to improve the performance of vision-language models (VLMs) on knowledge-intensive tasks. However, the addition of an external vision-l...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.15364v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments](http://arxiv.org/abs/2612.17109v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：We present our system for the GermEval 2025 Shared Task on Candy Speech Detection, which focuses on identifying and categorizing positive expressions in German YouTube comments. To address the task, we apply a Retrieval-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [OpenMS Skills enables agentic AI for mass spectrometry data analysis](https://www.biorxiv.org/content/10.64898/2026.12.07.772098v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：2.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Mass spectrometry is a foundational technology in biomedical research, enabling large-scale measurements of biomolecules such as peptides, proteins and metabolites. Analyzing these data requires computational methods tai...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Benchmark Shortcuts, Literature Bias, and Clinical Confounding in Virtual-Cell Foundation Models](https://www.biorxiv.org/content/10.64898/2026.12.06.771718v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：1.7 | 新颖度：6.75
  匹配主题：未命中具体主题
  中文摘要：Large-scale "virtual cell" foundation models seek to forecast how human cells alter gene expression in response to drugs, genetic perturbations, and immune signals, offering a potential route to prioritize candidates bef...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LipidBoltz: fine-tuning a co-folding method for structure prediction of non-annular lipid-protein complexes](https://www.biorxiv.org/content/10.64898/2026.12.05.771604v1)
  来源：bioRxiv | 日期：2026-12-09 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Lipids can bind to well-defined protein pockets to form non-annular lipid--protein complexes that regulate immune recognition, lipid transport, cell signaling, metabolism, and other biological processes. However, existin...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [HeteroLLM: Efficient Deployment Framework for Fine-grained Disaggregated LLM Inference](http://arxiv.org/abs/2612.15731v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Long-context techniques in agentic LLM workloads, such as sparse attention, retrieval-augmented generation (RAG), and recurrent models, introduce computational heterogeneity across fine-grained sub-computations, while em...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [A Four-Layer Neurosymbolic Hyperontology Architecture for Local Retrieval-Augmented Generation: Integrating Syntactic n-Grams, Soft Cosine Similarity, Meaning-Text Lexical Functions, and Arithmetic Congruence Indexing](http://arxiv.org/abs/2612.16054v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) with local language models faces a structural trade-off: flat lexical chunking preserves surface wording on single-document lookup but loses n-ary clinical co-occurrence and cross-stu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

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

- [Conclusions from the update in Paediatric Intensive Care series: Doing things differently for patients who are different.](https://pubmed.ncbi.nlm.nih.gov/43173053/)
  来源：PubMed | 日期：2026-12-11 | 相关度：1.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：The Update in Paediatric Intensive Care series, developed by the Spanish Society of Paediatric Intensive Care (SECIP), is founded on and distinguished by a fundamental principle: children are not simply "small adults". I...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Recent advances in the treatment of paediatric acute myeloid leukaemia.](https://pubmed.ncbi.nlm.nih.gov/43170176/)
  来源：PubMed | 日期：2026-12-11 | 相关度：1.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Overall survival of children and adolescents with acute myeloid leukaemia (AML) approximates 70-80% with maximally intensive chemotherapy regimens, frequent utilisation of haematopoietic stem cell transplantation, and su...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
