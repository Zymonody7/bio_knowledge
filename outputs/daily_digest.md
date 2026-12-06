# 每日论文监控日报 (2026-12-06)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 24 篇新论文。

## 抓取状态

- arXiv：成功，命中 11 篇
- PubMed：成功，命中 28 篇
- bioRxiv：成功，命中 19 篇
- medRxiv：成功，命中 9 篇

## 最值得看

### Foundation Model / Agent

- [CassavaLLM 1.0: a large language model for cassava biological research and genomic breeding](https://www.biorxiv.org/content/10.64898/2026.12.02.770671v1)
  来源：bioRxiv | 日期：2026-12-04 | 相关度：7.55 | 新颖度：6.7
  匹配主题：foundation_model_agent
  中文摘要：Cassava (Manihot esculenta Crantz) serves as a critical tropical staple sustaining nearly one billion people, yet advances in cassava functional genomics and breeding are hindered by fragmented literature and heterogeneo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation](http://arxiv.org/abs/2612.05878v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：7.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Automatic radiology report generation has the potential to assist radiologists by providing preliminary clinical descriptions. Despite recent progress in medical vision-language models, generated reports often contain fa...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Single-Call versus Multi-Agent Large Language Models for Differential Diagnosis Across Clinical Input Types: An Offline Diagnostic Evaluation](https://www.medrxiv.org/content/10.64898/2026.09.24.26363897v5)
  来源：medRxiv | 日期：2026-12-04 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Objective. Multi-agent large language model (LLM) systems are increasingly proposed for diagnostic support. We asked whether multi-agent prompting improves differential-diagnosis recall over a single model call, which co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From Source Code to Metadata: LLM-Based and Simulation-Based Machine Learning for Annotating Ion Channel Models in ModelDB](https://www.biorxiv.org/content/10.64898/2026.04.23.720371v2)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：高质量元数据对科学发现至关重要，但生物医学数据库中普遍存在标注稀疏问题。本研究评估了大语言模型（LLMs）从神经科学数据库 ModelDB 的源代码中推断离子通道和受体亚型元数据的能力。研究人员从 ModelDB 提取了 5,133 个模型文件，其中 1,100 个经过人工标注（253 个用于测试）。实验对比了 GPT-5.2 和 GPT-mini 在零样本及启发式增强提示下的表现，并以特征工程驱动的 XGBoost 模型作为基线。结果...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Regenerable scientific software: an AI agent builds and validates a macromolecular crystallography suite](https://www.biorxiv.org/content/10.64898/2026.11.24.768798v1)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Crystallographic software is powerful but largely fixed: adapting it to a new experimental question requires specialist programming and long development cycles. Here we present Sextant, an open-source macromolecular crys...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Augmented Clinical Reasoning with a Graph-Based Systems Model of Health](https://www.medrxiv.org/content/10.64898/2026.12.03.26369578v1)
  来源：medRxiv | 日期：2026-12-05 | 相关度：5.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Background. Large language models (LLMs) struggle with the complexity of real-world end-to-end diagnostic reasoning despite performing well on curated medical licensing examinations. We evaluate a novel graph architectur...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Family-Specific Protein Language Model Fine-Tuning Enables the Generation of Functional PET-Degrading Enzymes](https://www.biorxiv.org/content/10.64898/2026.12.01.769756v1)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：The discovery and engineering of polyethylene terephthalate (PET)-degrading enzymes are constrained by the limited diversity of experimentally characterized PET hydrolases and the vast protein sequence space available fo...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [BayesRAG: Probabilistic Mutual Evidence Corroboration for Multimodal Retrieval-Augmented Generation](http://arxiv.org/abs/2601.07329v2)
  来源：arXiv | 日期：2026-01-12 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has become a pivotal paradigm for Large Language Models (LLMs), yet current approaches struggle with visually rich documents by treating text and images as isolated retrieval targets....
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Digital Dissection: An Interactive Web Tool for Spatial Transcriptomics Analysis](https://www.biorxiv.org/content/10.64898/2026.12.02.770955v1)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Spatial transcriptomics resolves gene expression across tissue sections, but interpreting a section requires several separate analytical tools and knowledge of R or Python. We present Digital Dissection, a browser-based ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium](http://arxiv.org/abs/2612.05509v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) show promise for biomedical discovery but can generate plausible yet factually incorrect outputs, limiting their use in evidence-intensive biomedical research. Here, we develop PharmkGPT, a k...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Role of Biological Technology and Information Technology Integration in Lung Cancer.](https://pubmed.ncbi.nlm.nih.gov/43140810/)
  来源：PubMed | 日期：2026-01-01 | 相关度：4.45 | 新颖度：6.75
  匹配主题：foundation_model_agent
  中文摘要：The integration of biological technology and information technology (BT - IT) is rapidly reshaping the landscape of lung cancer research and clinical practice. This perspective focuses on the BT-IT in lung cancer researc...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Fine-tuned local medical large language models for extracting clinically relevant features in pancreatic cyst management](https://www.medrxiv.org/content/10.64898/2026.12.02.26369540v1)
  来源：medRxiv | 日期：2026-12-03 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Pancreatic cysts carry heterogeneous malignancy risk, and features driving risk and management decisions are often buried in unstructured radiology narratives. Due to the high prevalence of pancreas cysts in the general ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems](http://arxiv.org/abs/2612.05834v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are increasingly used to generate synthetic user profiles that become training edges for recommender systems, yet the preference claims in these profiles are rarely checked against the user's...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](http://arxiv.org/abs/2612.06141v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：3.85 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open W...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Why Gaussian Diffusion Models Fail on Discrete Data and How to Prevent It?](http://arxiv.org/abs/2604.02028v3)
  来源：arXiv | 日期：2026-04-02 | 相关度：2.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Diffusion models have become a standard approach for generative modeling in continuous domains, yet their application to discrete data remains challenging. We investigate why Gaussian diffusion models with the DDPM solve...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](http://arxiv.org/abs/2612.05414v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [Leveraging Spreading Activation for Improved Document Retrieval in Knowledge-Graph-Based RAG Systems](http://arxiv.org/abs/2512.15922v4)
  来源：arXiv | 日期：2025-12-17 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Despite initial successes and a variety of architectures, retrieval-augmented generation (RAG) systems still struggle to reliably retrieve and connect the multi-step evidence required for complicated reasoning tasks. Mos...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [GENECraft: A Function- and Prior-Constrained Discrete Dynamical System for Controllable Regulatory DNA Design](https://www.biorxiv.org/content/10.64898/2026.11.16.767190v3)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Designing regulatory DNA requires reconciling two complementary modeling paradigms: genomic language models (gLMs) capture evolutionary syntax without guaranteeing targeted regulatory activity, whereas sequence-to-functi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generation of Cryptography Algorithms Using AI Agents](http://arxiv.org/abs/2612.05468v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：2.5 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \em...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Predicting T Cell Function Beyond the Transcriptome](https://www.biorxiv.org/content/10.64898/2026.12.02.770971v1)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：2.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Engineering cells for therapeutic applications requires predicting how genetic perturbations alter cellular function, such as cell proliferation, persistence and protein secretion. However, existing predictive cell model...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LAUGH-Claw: An Auditable LLM-Agent Workflow for High-Throughput D-Peptide Candidate Prioritization through a Stereochemistry-Aware Pseudo-Mirror Framework](https://www.biorxiv.org/content/10.64898/2026.12.02.770961v1)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：2.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Automated high-throughput prioritization of D-peptide candidates remains limited not only by sparse D-peptide training data, but also by the difficulty of coordinating incompatible computational representations across ge...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [GeneKnow: An auditable AI framework for source-grounded biological evidence synthesis](https://www.biorxiv.org/content/10.64898/2026.05.28.728511v3)
  来源：bioRxiv | 日期：2026-12-03 | 相关度：2.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Biological function is context dependent, yet synthesizing evidence for a gene's function in a defined cell type, disease, or perturbation remains labor-intensive. Here we present GeneKnow, an auditable artificial intell...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [The 2026 AI drug discovery landscape: three traction archetypes and the evolution of early-stage theses.](https://pubmed.ncbi.nlm.nih.gov/43132269/)
  来源：PubMed | 日期：2026-12-03 | 相关度：2.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：The AI drug discovery (AI-DD) sector has started delivering its first clinical signals. However, progress has been uneven, with companies such as Insilico Medicine advancing into Phase III trials (rentosertib), amid othe...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Fine-tuned encoders, generative large language models and typed decisions for classifying findings in chest CT reports: paired English-Japanese internal testing and external testing on naturally written Japanese reports](https://www.medrxiv.org/content/10.64898/2026.11.18.26368388v3)
  来源：medRxiv | 日期：2026-12-03 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：PurposeTo compare fine-tuned encoders, generative large language models (LLMs) and typed decisions (per-finding yes/no questions answered with a probability) for classifying 18 findings in chest CT reports, and to identi...
  为什么值得看：medRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。
