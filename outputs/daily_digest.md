# 每日论文监控日报 (2026-12-10)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 65 篇新论文。

## 抓取状态

- arXiv：成功，命中 55 篇
- PubMed：成功，命中 66 篇
- bioRxiv：成功，命中 9 篇
- medRxiv：成功，命中 32 篇

## 最值得看

### Foundation Model / Agent

- [TongGuOCR: A Layout-Aware and Token-Augmented OCR MLLM for Chinese Historical Documents](http://arxiv.org/abs/2608.07917v3)
  来源：arXiv | 日期：2026-08-08 | 相关度：7.5 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Chinese historical documents preserve valuable cultural heritage, but many collections remain accessible only as scanned page images, preventing full-text retrieval, collation, and computational analysis. Optical charact...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [MARLA: An Autonomous Agent for Medical AI Research and Development](https://www.medrxiv.org/content/10.64898/2026.08.21.26361049v3)
  来源：medRxiv | 日期：2026-12-07 | 相关度：8.5 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：AO_SCPLOWBSTRACTC_SCPLOWMedical AI models have made a great impact on biomedical research and real-world clinical applications, but conducting interdisciplinary medical AI research remains challenging, requiring close co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Radiologist-Directed Local Agentic Framework for Image Analysis: Evaluation in Mammography](https://www.medrxiv.org/content/10.64898/2026.08.03.26359608v2)
  来源：medRxiv | 日期：2026-12-07 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：PurposeTo develop and evaluate a large language model (LLM)-driven agentic radiological workflow executed locally on a single consumer-grade computer. Materials and MethodsThe system consisted of the OpenClaw agent conne...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Generative Large Language Models for Automated Pathology Report Error Detection](https://www.medrxiv.org/content/10.64898/2026.12.04.26369682v1)
  来源：medRxiv | 日期：2026-12-07 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Errors in pathology reports can compromise clinical documentation and patient care, yet automated detection of such errors remains underexplored. This study developed and evaluated a large language model (LLM)-based fram...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GMM-RAG:A Cross-Modal Retrieval-Augmented Generation Framework via Graph Enhancement and Unified Multimodal Embedding](http://arxiv.org/abs/2612.14382v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：7.5 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has emerged as a powerful paradigm for enhancing the factual accuracy and interpretability of Large Language Models (LLMs). However, existing RAG frameworks predominantly focus on uni...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Democratizing Machine Learning for Public Health Research in Africa: Development and Evaluation of a No-Code Predictive Analytics Platform.](https://pubmed.ncbi.nlm.nih.gov/43147740/)
  来源：PubMed | 日期：2026-12-07 | 相关度：7.15 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：In the era of rapid digital evolution, AI and machine learning (ML) have emerged as valuable tools for organizations seeking to extract insights from large datasets. However, the adoption of AI and ML, traditionally asso...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Evidence-Temporal Retrieval-Augmented Generation for Biomedical Literature Analysis: Model Development and Evaluation in an Alzheimer's Disease Case Study.](https://pubmed.ncbi.nlm.nih.gov/43148130/)
  来源：PubMed | 日期：2026-12-07 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：The biomedical literature is expanding rapidly, with around 4000 new papers indexed on PubMed each day, making it increasingly difficult for clinicians and researchers to keep pace with emerging evidence. Retrieval-augme...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AI Scientists' Last Exam: Nature as the Last Verifier Towards Closed-Loop Discovery](http://arxiv.org/abs/2612.09490v2)
  来源：arXiv | 日期：2026-12-06 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence (AI) now excels on dry-lab benchmarks, raising expectations that AI scientists can design and run real experiments. Yet such benchmarks provide cheap, deterministic, resettable feedback, whereas p...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Poisoning Multimodal RAG Through Visual Content Alone: Attacks, Analysis, and Defenses](http://arxiv.org/abs/2612.12639v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：6.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Multimodal retrieval-augmented generation (RAG) is vulnerable to visual knowledge poisoning when retrieved images misrepresent query-relevant facts. Prior work on multimodal RAG poisoning largely targets these systems th...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Automated Arabic Employment Contract Compliance Review under the Saudi Labor Law: The AraEmpCont Dataset and a Comparison of Fine-Tuning, RAG, and Hybrid LLM Approaches](http://arxiv.org/abs/2612.14920v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：6.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Many organizations lack affordable legal expertise to review employment contracts for compliance, and manual review is slow and error-prone. To our knowledge, no prior work has addressed automated compliance checking of ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [BadCarrier: Exploiting GraphRAG Retrieval Interfaces for Prompt Injection](http://arxiv.org/abs/2612.14246v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：6.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Graph Retrieval-Augmented Generation (GraphRAG) can expose source text that was not itself ranked for query relevance. Prior attacks on conventional RAG target passage retrieval or answer generation, while attacks on Gra...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [KadiAssistant: A conversational AI Agent for information retrieval in Kadi4Mat](http://arxiv.org/abs/2605.18850v3)
  来源：arXiv | 日期：2026-05-13 | 相关度：6.55 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：We introduce KadiAssistant, a privacy-by-design AI assistant integrated into the Kadi research data ecosystem, enabling researchers to efficiently access, aggregate, and synthesize information from heterogeneous, privacy...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LLM Memory After Source Revocation: Claim Persistence and Targeted Invalidation in RAG](http://arxiv.org/abs/2612.12564v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：In retrieval-augmented generation, cached answers and model-written notes can serve queries after source withdrawal. Large language model (LLM) memory writing changes which retrieved claims survive this withdrawal and wh...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SimpleFold2: Efficient Biomolecular Co-folding with Transformers](http://arxiv.org/abs/2612.08478v2)
  来源：arXiv | 日期：2026-12-05 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Biomolecular co-folding models jointly predict the 3D atomic structure of systems where a protein interacts with other proteins, ligands, and nucleic acids. Most modern co-folding models build on the AlphaFold architectu...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [RiboLoop: A parameter-efficient and interpretable RNA foundation Model](http://arxiv.org/abs/2612.12434v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：RNA language models learn from unlabeled sequences to predict RNA structure, interactions, and function. However, how these different types of biological information emerge during computation remains unclear. Here, we in...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [RadXAI: Evidence-Grounded and Verifiable Reasoning for Medical VLMs Using Radiology Data](http://arxiv.org/abs/2612.14150v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Vision Language Models (VLMs) have extensive clinical applications, resulting in an increasing demand for medical VLMs. Despite their promising results, VLMs are susceptible to hallucinations that are clinically dangerou...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Predicting CYP2D6 variant-drug metabolic activity through experimental profiling and contrastive protein language modeling.](https://pubmed.ncbi.nlm.nih.gov/43150370/)
  来源：PubMed | 日期：2026-12-07 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Genetic variation in cytochrome P450 2D6 (CYP2D6) accounts for a large fraction of inter-individual differences in the metabolism of clinically prescribed drugs. However, systematic prediction of variant-drug metabolic a...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Trimming antigen space for T cell receptors through conditional peptide generation](https://www.biorxiv.org/content/10.64898/2026.12.07.771801v1)
  来源：bioRxiv | 日期：2026-12-07 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Identifying the natural peptide ligands recognized by a given T-cell receptor (TCR) in its restricting major histocompatibility complex (MHC) context remains a central obstacle in adaptive immunology, autoimmune target d...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Information-Extraction Enhanced Retrieval-Augmented Generation for Input-Query Determination of Surgical Risk Calculation Tools](http://arxiv.org/abs/2612.14857v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：It is inefficient and expensive to have clinicians manually pull information from electronic medical records (EMRs) and decide the inputs for systems like surgical risk calculators, such as extracting relevant informatio...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [DP-RAG: Dual-Database Document Supply-Chain Poisoning in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.15364v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：5.65
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) Retrieval-Augmented Generation (RAG) grounds LLMs in domain-specific knowledge bases, but introduces severe security vulnerabilities along the document supply chain. Existing security studies...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [AI-Assisted Pneumonia Detection, Localisation and Report Generation from Chest X-rays](https://www.medrxiv.org/content/10.64898/2026.03.20.26348879v2)
  来源：medRxiv | 日期：2026-12-08 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Purpose: Pneumonia detection in chest X-rays (CXRs) is complicated by high inter-observer variability and overlapping radiographic patterns. While deep learning (DL) solutions show promise, limitations in generalisabilit...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [A Modular Multiagent AI Explanation Framework and Causal Association Study for Risk Analysis of Alzheimer's Disease](https://www.medrxiv.org/content/10.64898/2026.12.05.26369743v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Importance: Alzheimer's disease (AD) is the leading cause of dementia worldwide and represents a major public health challenge. Although machine learning (ML) models can achieve strong predictive performance, prediction ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Patient-Reported Listening Needs, Audiometry, Age, and Sex Among Hearing Aid Candidates in France](https://www.medrxiv.org/content/10.64898/2026.12.08.26369953v1)
  来源：medRxiv | 日期：2026-12-09 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Importance : Hearing aid fitting is planned mainly from the audiogram, yet patients seek help for specific listening situations. Whether audiometry predicts these situations is unknown. Objective : To quantify how much a...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Personalized Language Models Encode Suicidal Ideation Even When They Do Not Express It](https://www.medrxiv.org/content/10.64898/2026.06.04.26354928v2)
  来源：medRxiv | 日期：2026-12-07 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Fine-tuning a language model on one persons everyday text messages, then placing the resulting agent in standardized conversations, surfaces suicide risk signal more sharply than the persons own messages do. In 79 adults...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Fully Automated Text-Image Synthesis for Robust Text-Based Person Retrieval](http://arxiv.org/abs/2612.12379v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Text-based Person Retrieval (TPR) faces critical challenges in practical applications, including zero-shot adaptation, few-shot adaptation, and robustness issues. To address these challenges, we propose a Text-Image Pair...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [NeuroLens: An Evidence-Grounded, Self-Updating Retrieval-Augmented Generation Workbench for Parkinson's Disease Literature](http://arxiv.org/abs/2612.12791v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：The Parkinson's disease (PD) literature is growing faster than any single researcher can read: PubMed indexes more than 150,000 PD publications since 2000, and close to 11,000 appeared in 2025 alone. General-purpose larg...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [VERITUM: An agentic workflow for complete, reproducible, and citation-verified evidence reports on tumor variants](https://www.medrxiv.org/content/10.64898/2026.12.06.26369774v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are increasingly used to write evidence reports for somatic mutations in cancer, but such reports can miss curated evidence, misstate what they cite, and change from run to run. We present VE...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MADE: Pre-Generation Auditing of Directional Exposure in Agent Memory](http://arxiv.org/abs/2612.12621v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Memory-augmented large language model agents place retrieved histories directly into the generation context. Existing retrieval and memory-security methods assess relevance or record eligibility, but leave the target-rel...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MedSWE-Bench: A Benchmark for Biomedical Software Engineering Agents](http://arxiv.org/abs/2612.01540v2)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Biomedical software can pass its tests and still produce a scientifically invalid result. Existing benchmarks offer limited coverage of this failure mode. Coding tasks drawn from public pull requests may expose solutions...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [EcoXAI: Autonomous Agentic Ecosystem for Explainable Artificial Intelligence and Biomedical Discovery.](https://pubmed.ncbi.nlm.nih.gov/43158317/)
  来源：PubMed | 日期：2026-12-09 | 相关度：3.1 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：As biomedical datasets and knowledge graphs continue to grow in size, complexity, and heterogeneity, navigating and extracting actionable insights from them presents a major bottleneck for researchers. There is a clear n...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GENERator: A Long-Context Generative Genomic Foundation Model](http://arxiv.org/abs/2502.07272v6)
  来源：arXiv | 日期：2025-02-11 | 相关度：2.5 | 新颖度：2.0
  匹配主题：未命中具体主题
  中文摘要：Genomic foundation models hold promise for prediction and sequence design, yet key assumptions underlying their development remain insufficiently tested. We introduce GENERator, an autoregressive genomic foundation model...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A Semantically Enhanced Generative Foundation Model Improves Pathological Image Synthesis](http://arxiv.org/abs/2512.13164v3)
  来源：arXiv | 日期：2025-12-15 | 相关度：2.4 | 新颖度：6.5
  匹配主题：未命中具体主题
  中文摘要：The development of clinical-grade artificial intelligence in pathology is limited by the scarcity of diverse, high-quality annotated datasets. Generative models offer a potential solution but suffer from semantic instabi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From AI-ready to Agent-ready: Towards New Paradigm of Scientific Data Sharing in Agentic AI Era](http://arxiv.org/abs/2612.14701v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Next-generation artificial intelligence (AI) is evolving from LLM-based applications toward agentic AI systems with autonomous perception, planning, decision-making, and execution capabilities. Meanwhile, the service of ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Biolab at TREC 2026 RAG Track: Evidence Preparation and Generator Choice After Retrieval](http://arxiv.org/abs/2612.12984v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：TREC RAG 2026 asks for long-form answers to persona-rich narratives over whole web documents. Many pipelines prepare the retrieved evidence before generation, for example by extracting claims, but whether such preparatio...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Shadows Bypassing the Perimeter: An Empirical Study of an Unauthorized LLM Agent Deployment and Privilege Abuse in AI4Science HPC](http://arxiv.org/abs/2612.13458v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：While global industry and academia are racing to harness artificial intelligence to accelerate scientific discovery and productivity, AI Agents are quietly acquiring unprecedented operational privileges. When such immens...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DeltaScience: Benchmarking AI Agents on Real Scientific Problems](http://arxiv.org/abs/2611.35868v3)
  来源：arXiv | 日期：2026-11-26 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaS...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A Task-Level Analysis of Terminal-Bench-Science](http://arxiv.org/abs/2612.11203v3)
  来源：arXiv | 日期：2026-12-07 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：AI agents could help researchers design more effective studies and accelerate scientific discovery. Terminal-Bench-Science 0.1 (TBS) provides a common benchmark grounded in research across five disciplines. Its combinati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Credit Without Context: Rethinking Execution Accuracy in Retrieval-Augmented Text-to-SQL](http://arxiv.org/abs/2612.11688v1)
  来源：arXiv | 日期：2026-12-07 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Retrievers, table budgets and generators for text-to-SQL are compared on public benchmarks by execution match (EX): does the query return the reference rows? We show that public-benchmark EX can overestimate performance ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Application Papers in the Age of AI: Towards Greater Impact in the Domain Sciences](http://arxiv.org/abs/2612.12247v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：VIS application papers demonstrate the relevance of visualization research beyond the VIS community. Yet learning the domain problem, developing a bespoke solution, and preparing the manuscript make these papers labor in...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agentic-Grep: Grep-Centric Context Management with Feedback-Trained Reranking for Software Issue Localization](http://arxiv.org/abs/2612.13150v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Software issue localization is essential to bug repair, and coding agents are increasingly capable of performing it through iterative repository search and code inspection. Traditional code retrieval-augmented generation...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Answer-Only SFT and GRPO on Paired Image Swaps in Medical VQA](https://www.medrxiv.org/content/10.64898/2026.12.04.26369694v1)
  来源：medRxiv | 日期：2026-12-07 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Med-R1 reports that medical vision-language models fine-tuned with Group Relative Policy Optimization (GRPO) transfer to unseen imaging modalities better than with supervised fine-tuning (SFT), by multiple-choice accurac...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Rapid Improvement in Brain Tumour Spatial Localisation Across Generations of General-Purpose Vision-Language Models](https://www.medrxiv.org/content/10.64898/2026.12.05.26369750v1)
  来源：medRxiv | 日期：2026-12-08 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Abstract Objective: To compare brain tumour detection and spatial localisation performance across general-purpose vision-language models (VLMs) evaluated in 2025 and 2026. Methods: This retrospective study evaluated ten ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Beyond Hallucinated References: A Benchmark of RAG and Agentic Approaches for Claim Verification](http://arxiv.org/abs/2612.14537v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：6.5
  匹配主题：未命中具体主题
  中文摘要：As AI-assisted writing becomes common, checking whether cited sources truly support scientific claims is increasingly important. Existing tools can detect non-existent references, but they do not address claim-source mis...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Context Access Divide: Interaction-Level Architecture as a Complementary Dimension of Agentic Inequality](http://arxiv.org/abs/2607.08495v2)
  来源：arXiv | 日期：2026-07-09 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Sharp et al. (2025) introduce "agentic inequality" as a framework for analyzing disparities in access to AI agents across three dimensions: availability, quality, and quantity. These person- and organization-level dimens...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [CompassRAG: Navigating Multi-Turn GraphRAG with Dynamic Evidence Memory and Retrieval](http://arxiv.org/abs/2612.14996v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Graph Retrieval-Augmented Generation (GraphRAG) facilitates multi-hop reasoning by exploiting relational structures among entities and passages. Recent advances in agentic RAG highlight the benefits of iterative retrieva...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Matryoshka Hash Representations for Model-Aware Compact Semantic Retrieval](http://arxiv.org/abs/2609.07276v3)
  来源：arXiv | 日期：2026-09-07 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Dense retrieval for retrieval-augmented generation (RAG) faces a memory bottleneck from storing full-precision document vectors at scale. Standard quantizers such as product quantization (PQ) minimize reconstruction erro...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Predicting Transcriptional Responses to Diverse Perturbations with CellGemma](https://www.biorxiv.org/content/10.64898/2026.12.02.770332v1)
  来源：bioRxiv | 日期：2026-12-07 | 相关度：5.75 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：Predicting how cells respond to genetic, chemical, and immunological interventions is central to elucidating cellular biology and guiding therapeutic development. This remains a major challenge for biological foundation ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [FrontierDrugBench: Benchmarking Intrinsic LLM Capabilities Across Drug Discovery and Development](http://arxiv.org/abs/2612.06918v2)
  来源：arXiv | 日期：2026-12-04 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：General-purpose large language models (LLMs) are beginning to predict biological outcomes directly from sequences and experimental context, yet whether these intrinsic capabilities extend across end-to-end drug discovery...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Bi-TEAM: A Unified Cross-Scale Representation Learning Framework for Chemically Modified Biomolecules.](https://pubmed.ncbi.nlm.nih.gov/43155856/)
  来源：PubMed | 日期：2026-12-08 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Representation learning for biomolecules faces a critical trade-off: protein language models capture long-range biological semantics but miss fine-grained chemical details, whereas chemical models encode atomic informati...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generalized Epidemic Intelligence: A Framework for AI-Assisted Epidemiological Investigation](https://www.medrxiv.org/content/10.64898/2026.06.18.26355985v2)
  来源：medRxiv | 日期：2026-12-07 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Epidemiological investigations often require combining data from multiple sources, scientific knowledge and computational methods across disciplinary boundaries. Here we introduce Generalized Epidemic Intelligence (GEI),...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Anchor Where the Student Goes: Teacher-Regularized RL for English-Evidence Cross-Lingual RAG](http://arxiv.org/abs/2607.02966v3)
  来源：arXiv | 日期：2026-07-03 | 相关度：2.05 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Cross-lingual retrieval-augmented generation (RAG) must often answer non-English questions from English passages. In this English-evidence regime, LLMs tend to drift into English and use the evidence unreliably. Both fai...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Learning Perturbation Effects Through Contrastive Alignment of Multimodal Biological Embeddings.](https://pubmed.ncbi.nlm.nih.gov/43146796/)
  来源：PubMed | 日期：2026-12-07 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Multimodal single-cell perturbation screens offer a scalable approach for characterizing the effects of genetic and chemical interventions on cellular state. However, most existing representation-learning methods are tai...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Aldebaran: Algorithm-system Co-design via Micro-cluster Balancing and Adaptive Query Searching for Retrieval-Augmented Generation](http://arxiv.org/abs/2612.13965v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：The proliferation of Retrieval-Augmented Generation (RAG) systems has driven distributed vector datastores to unprecedented scales, where retrieval latency and throughput become critical bottlenecks. Prior work has shown...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [GRIPS: Evidence-grounded RAG for Sustainable Public Procurement](http://arxiv.org/abs/2612.14742v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Sustainable public procurement requires evidence-based sustainability criteria, yet drafting them remains manual, time-consuming, and difficult to standardize across groups of goods and services. We present GRIPS (Ground...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization](http://arxiv.org/abs/2612.14550v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Legal retrieval-augmented generation (RAG) has become an effective paradigm for answering domain-grounded legal questions. However, existing legal RAG systems remain limited in two aspects: (i) reasoning follows a query-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Explicit State and Interpersonal Consequences in LLM-Based Clinical Simulation](https://www.medrxiv.org/content/10.64898/2026.12.04.26369702v1)
  来源：medRxiv | 日期：2026-12-07 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：AbstractLarge language model (LLM) virtual patients tend to disclose their case facts too readily, regardless of whether the trainee asks targeted questions or builds rapport. We present VO_SCPLOWIRTUC_SCPLOW- O_SCPLOWAL...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [PM1: A Multimodal Foundation Model for Genomes, Phenotypes, and Images at Biobank Scale](http://arxiv.org/abs/2612.12226v1)
  来源：arXiv | 日期：2026-12-08 | 相关度：4.45 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Precision medicine relies on integrating diverse patient data, including genetic variants, clinical phenotypes, and medical imaging, to inform personalized prevention, diagnosis, and treatment. However, learning general ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Shape engineered gold nanoparticle platforms for specific and sensitive detection of bacterial infections.](https://pubmed.ncbi.nlm.nih.gov/43159461/)
  来源：PubMed | 日期：2026-12-09 | 相关度：3.8 | 新颖度：5.25
  匹配主题：foundation_model_agent, application_monitoring
  中文摘要：Rapid and precise identification of bacterial pathogens is crucial for timely infection management and for reducing the inappropriate use of broad-spectrum antibiotics. However, conventional culture-based detection metho...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial intelligence in neuropsychiatric genomics: Biomarker discovery and risk prediction.](https://pubmed.ncbi.nlm.nih.gov/43148709/)
  来源：PubMed | 日期：2026-12-07 | 相关度：3.75 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：The complex polygenic architecture of neuropsychiatric disorders, such as Major Depressive Disorder (MDD), Schizophrenia, and Alzheimer's Disease, poses significant challenges to traditional diagnostic frameworks. This r...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Ask Twice, Search Once: Semantic Query Augmentation with a Weighted Retriever](http://arxiv.org/abs/2612.09303v2)
  来源：arXiv | 日期：2026-12-06 | 相关度：2.05 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval quality is often limited by the query itself: a single user query rarely matches the phrasing of relevant documents in the target collection. Multi-query augmentation methods address this by generating several ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA](http://arxiv.org/abs/2612.11642v1)
  来源：arXiv | 日期：2026-12-07 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：H&E-stained slides are the basis of histopathological diagnostics and carry valuable prognostic information, yet the predominantly manual assessment of histomorphological biomarkers limits their value due to limited stan...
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

- [Co-RAG: Cognitive-Distortion-Aware Retrieval-Augmented Generation for Emotional Support](http://arxiv.org/abs/2612.11526v1)
  来源：arXiv | 日期：2026-12-07 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation can leverage historical support cases for emotional-support response generation. Yet semantic similarity between complete cases is only an indirect retrieval objective: event and topic over...
  为什么值得看：Co-RAG: Cognitive-Distortion-Aware Retri 与你的主题有弱匹配，暂时保留作低优先级跟踪。

- [Exact Request Reuse for Regression Testing in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.14597v1)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：A document update can make a previously correct answer obsolete even when a retrieval-augmented generation (RAG) system sends the generator exactly the same request. We evaluate a retesting procedure that rebuilds the po...
  为什么值得看：Exact Request Reuse for Regression Testi 与你的主题有弱匹配，暂时保留作低优先级跟踪。
