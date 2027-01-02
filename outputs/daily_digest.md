# 每日论文监控日报 (2027-01-02)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 73 篇新论文。

## 抓取状态

- arXiv：成功，命中 52 篇
- PubMed：成功，命中 145 篇
- bioRxiv：成功，命中 15 篇
- medRxiv：成功，命中 3 篇

## 最值得看

### Foundation Model / Agent

- [LLM-mined gut microbiome signatures reveal opposing species-level associations within genera in independent cohorts](https://www.biorxiv.org/content/10.64898/2026.12.28.777105v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：7.15 | 新颖度：6.75
  匹配主题：foundation_model_agent
  中文摘要：Gut microbiome studies often report taxa at the genus level or higher, as short-read 16S rRNA amplicons, which cover only one or two hypervariable regions, do not accurately resolve at the species level. We used a large ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [Smartphone-based Artificial Intelligence Tools for Identification of Medically Important Calyptrate Flies in Awka, Nigeria](https://www.biorxiv.org/content/10.64898/2026.12.08.772305v2)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：9.9 | 新颖度：1.5
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Calyptrate flies carry enteric pathogens and cause myiasis, but identifying them to species requires taxonomic expertise that is scarce in many African settings. Artificial intelligence tools that identify insects from s...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Tokenizing loops of antibodies.](https://pubmed.ncbi.nlm.nih.gov/41936024/)
  来源：PubMed | 日期：2026-12-31 | 相关度：9.15 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：抗体的互补决定区（CDR）是与抗原相互作用的关键环状结构，对新型生物药物设计至关重要。现有表征方法覆盖范围有限，且难以整合进蛋白质基础模型。本研究提出 Igloo（免疫球蛋白环标记器），这是一种编码主链二面角和序列的多模态抗体环标记器。Igloo 采用对比学习目标训练，将具有相似主链二面角的环在潜在空间中映射得更近。相比现有蛋白质编码方法，Igloo 能更高效地从结构数据库中检索匹配的环结构，在识别相似 H3 环方面优于现有方法 6.1...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [General-purpose multimodal LLMs directly tackle diverse spatiotemporal transcriptomics tasks](http://arxiv.org/abs/2612.50643v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：8.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：A thin band of cells can tell us where a tissue section belongs within a stack. Can a general-purpose multimodal language model read clues like this as readily as it reads text? Here, we posed this question to the model ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large Language Models in Precision Medicine: From Multimodal Integration to Autonomous Medical Agents.](https://pubmed.ncbi.nlm.nih.gov/43052675/)
  来源：PubMed | 日期：2027-01-01 | 相关度：8.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) such as GPT, PaLM, and LLAMA are advancing precision medicine by processing multimodal data (e.g., clinical texts, images, genomics) to enable individualized, data-driven care. This chapter r...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Artificial intelligence-enhanced machine learning model improves microbial community analysis of anaerobic digestion systems.](https://pubmed.ncbi.nlm.nih.gov/42771999/)
  来源：PubMed | 日期：2027-01-01 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：An integrative framework combining a large language model (LLM) with sequence-based machine learning was developed and applied to 16S rRNA gene-based microbial analyses in anaerobic digestion (AD) systems that constantly...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SkillFM: Generating Skills for LLM Agents via Latent Flow Matching](http://arxiv.org/abs/2609.39382v3)
  来源：arXiv | 日期：2026-09-30 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Textual skills provide reusable guidance for large language model agents, but existing approaches often rely on manually curated skill banks or reinforcement learning with indirect and delayed feedback. We introduce Skil...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [AnnoTuneAgent: reliable local-first cell-type annotation with selective cloud escalation](https://www.biorxiv.org/content/10.64898/2026.12.29.777346v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Motivation: Large language model (LLM) tools such as GPTCelltype annotate single-cell clusters accurately from marker genes, but return natural-language labels requiring post hoc Cell Ontology (CL) mapping. Moving from r...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GPT-6 as a Universal Foundation Model for Protein Biology: Beyond Specialized Models](https://www.biorxiv.org/content/10.64898/2026.12.20.775594v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Specialized models have transformed protein structure prediction and design, yet incorporating new molecular constraints often requires modifying the software or retraining the model. Here we show that general-purpose la...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [BioTerm-Bench: A Harbor-Compatible Benchmark for Tracking Open-Model Progress on Terminal Bioinformatics Tasks](https://www.biorxiv.org/content/10.64898/2026.12.20.775510v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Can a language model help with your everyday bioinformatics and statistical genetics analyses? For a surprising range of routine tasks, the answer is already yes. And increasingly, a small, open-weight model running on o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CycloLM: A Cyclic Peptide Language Model for Sequence Generation and Optimization](https://www.biorxiv.org/content/10.64898/2026.12.20.775403v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Cyclic peptides are an increasingly important class of therapeutics, but computational design tools have relied mainly on structural inputs, limiting the sequence-based generation and optimization. Here, we introduced Cy...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Advancing drug target evaluation with multi-agent artificial intelligence and human genetics](https://www.medrxiv.org/content/10.64898/2026.12.30.26371800v1)
  来源：medRxiv | 日期：2026-12-31 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Choosing molecular traits that reflect drug action is central to drug-target Mendelian randomization. We developed DTMR-Agent, a multi-agent system that translates drug mechanisms into testable hypotheses and refines the...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Reading the signs: Encoding models generalize from English to ASL in novice signers](https://www.biorxiv.org/content/10.64898/2026.12.18.773087v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Learning a new language requires the brain to create new mappings between sensory features and semantic meaning. Evidence suggests that early-stage learners rely heavily on their established language to scaffold new lear...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [General-purpose LLMs outperform protein foundation models in designing protein circular permutation](http://arxiv.org/abs/2612.48402v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：7.1 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：General-purpose large language models (LLMs) have shown emerging capabilities in protein design, yet their utility remains unclear for tasks where specialized protein models already excel. Here, we ask whether general-pu...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [A Comprehensive Review: YOLO-Based Object Detection for Parasite Identification in Medical Image Analysis.](https://pubmed.ncbi.nlm.nih.gov/43261354/)
  来源：PubMed | 日期：2026-01-01 | 相关度：6.0 | 新颖度：2.25
  匹配主题：pathogenomics, sequencing_bioinformatics
  中文摘要：Automated microscopic diagnosis of parasitic diseases has historically been constrained by a shortage of trained microscopists and the interreader variability inherent in manual slide evaluation. The YOLO (You Only Look ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [TRIAGE: Trustworthy Retrieval-based Interpretability with Abstention for Grounded Explanations in Clinical Decision Support System](http://arxiv.org/abs/2612.48712v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：The ability to explain Artificial Intelligence systems is increasingly important in healthcare, where predictive models support high-stakes decisions but can remain difficult for clinicians to interpret. Traditional expl...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Efficient Dynamic Clustering-Based Document Compression for Retrieval-Augmented-Generation](http://arxiv.org/abs/2504.03165v4)
  来源：arXiv | 日期：2025-04-04 | 相关度：6.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has emerged as a widely adopted approach for knowledge injection during large language model (LLM) inference in recent years. However, due to their limited ability to exploit fine-gra...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Artificial Intelligence-Driven Natural Product Drug Discovery: From Computational Genome Mining to Clinical Translation.](https://pubmed.ncbi.nlm.nih.gov/42565648/)
  来源：PubMed | 日期：2027-01-01 | 相关度：6.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Natural products (NPs) have historically yielded numerous therapeutic agents, yet their integration into modern drug discovery has been constrained by chemical complexity, low abundance, laborious dereplication, and limi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CoreEnrich: A Local LLM-Assisted Tool for Interpreting GSEA Results](https://www.biorxiv.org/content/10.64898/2026.12.28.774338v1)
  来源：bioRxiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Gene Set Enrichment Analysis (GSEA) is a popular method for gaining insight into the underlying biological mechanisms in gene expression data through the identification of significantly activated or dysregulated biologic...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Interpretable AI-driven hyperspectral imaging for rapid assessment of foodborne pathogen safety risks in fresh mutton.](https://pubmed.ncbi.nlm.nih.gov/42691701/)
  来源：PubMed | 日期：2027-01-02 | 相关度：3.4 | 新颖度：7.97
  匹配主题：sequencing_bioinformatics, application_monitoring
  中文摘要：Foodborne pathogens in fresh mutton pose serious threats to human health, underscoring the need for rapid and accurate detection to ensure food safety. This study used short-wave near-infrared hyperspectral imaging (SWIR...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Artificial Intelligence in Cancer and Infectious Diseases Therapeutics: Current State-of-the-Art, Challenges, and Perspectives.](https://pubmed.ncbi.nlm.nih.gov/43208129/)
  来源：PubMed | 日期：2027-01-01 | 相关度：9.55 | 新颖度：1.0
  匹配主题：pathogenomics, foundation_model_agent, application_monitoring
  中文摘要：Cancer and infectious diseases continue to be major global health challenges, causing significant morbidity and mortality across diverse populations. Recent breakthroughs in artificial intelligence (AI) are transforming ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision medicine in Alzheimer's Disease: Current challenges, emerging biomarkers, and strategies for personalized diagnosis and prevention-A systematic review.](https://pubmed.ncbi.nlm.nih.gov/43204946/)
  来源：PubMed | 日期：2027-01-01 | 相关度：7.8 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Alzheimer's disease (AD) is the most common cause of dementia worldwide and remains a significant public health concern. Advances in biomarkers and diagnostics have shifted AD assessment from symptom-based classification...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial intelligence in the diagnosis and identification of bacterial pathogens: Current advances and future perspectives.](https://pubmed.ncbi.nlm.nih.gov/42933051/)
  来源：PubMed | 日期：2027-01-01 | 相关度：7.15 | 新颖度：0.75
  匹配主题：pathogenomics, sequencing_bioinformatics, application_monitoring
  中文摘要：Bacterial infections remain a major global health challenge, which are responsible for significant morbidity, mortality, and increasing antimicrobial resistance worldwide. Rapid and accurate identification of bacterial p...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Online Engagement With a Provincial CDC WeChat Official Account During and After the COVID-19 Pandemic (2017-2025): Interrupted Time-Series Analysis.](https://pubmed.ncbi.nlm.nih.gov/43262238/)
  来源：PubMed | 日期：2026-12-31 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：WeChat official accounts are an important channel through which Chinese provincial Centers for Disease Control and Prevention (CDC) communicate directly with the public. Whether pandemic-associated increases in online en...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large language model generated meal plans for hypertension nutrition therapy: A feasibility study](https://www.medrxiv.org/content/10.64898/2026.12.30.26371726v1)
  来源：medRxiv | 日期：2026-12-30 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Background: The Dietary Approaches to Stop Hypertension (DASH) eating pattern lowers blood pressure. It is uncertain whether DASH meal plans can be translated and scaled using artificial intelligence. Objective: To condu...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Pareto Optimization with Agents: A Comparison of Reward Representations in Two Materials Design Tasks](http://arxiv.org/abs/2612.50677v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Large language model (LLM)-based agentic workflows for autonomous scientific discovery hold enormous potential for accelerating science, but produce solutions that are difficult for scientists to verify or reason over. M...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CellCodex: An LLM-Based Virtual Cell for Genetic and Pharmacological Perturbations](http://arxiv.org/abs/2612.48313v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Predicting how genetic knockdowns and small-molecule drugs remodel cellular transcription is a central challenge for virtual cell modeling. Existing expression-space models rely on measured baseline profiles ($μ_0$) for ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [UR$^2$: Unify RAG and Reasoning through Reinforcement Learning](http://arxiv.org/abs/2508.06165v7)
  来源：arXiv | 日期：2025-08-08 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) have shown strong capabilities through two complementary paradigms: Retrieval-Augmented Generation (RAG) for knowledge grounding and Reinforcement Learning from Verifiable Rewards (RLVR) for ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Think-on-Graph 3.0: Efficient and Adaptive LLM Reasoning on Heterogeneous Graphs via Multi-Agent Dual-Evolving Context Retrieval](http://arxiv.org/abs/2509.21710v3)
  来源：arXiv | 日期：2025-09-26 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Graph-based Retrieval-Augmented Generation (GraphRAG) has become an important paradigm for enhancing Large Language Models (LLMs) with external knowledge. However, existing approaches are constrained by their reliance on...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [KVFocus: A Perturbation-Theoretic Token-Risk Score for Selective KV Cache Reuse in RAG](http://arxiv.org/abs/2611.36349v2)
  来源：arXiv | 日期：2026-11-26 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：In retrieval-augmented generation (RAG) scenarios, the prefill delay of long inputs to large language models (LLMs) is the dominant component of the time-to-first-token (TTFT). Reusing KV caches across different LLM inpu...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [FlashRT: Towards Computationally and Memory-Efficient Red-Teaming for Prompt Injection and Knowledge Corruption](http://arxiv.org/abs/2604.28157v2)
  来源：arXiv | 日期：2026-04-30 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Long-context large language models (LLMs)--for example, Gemini-3.1-Pro and Qwen-3.5--are widely used to empower many real-world applications, such as retrieval-augmented generation, autonomous agents, and AI assistants. ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agent-Based Test Assertion Generation via Diverse Perspective Aggregation](http://arxiv.org/abs/2608.05822v2)
  来源：arXiv | 日期：2026-08-06 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Test assertions are critical elements of unit tests, serving as checkpoints to validate expected behavior and ensure software correctness. Numerous techniques have been proposed to automate assertion generation, with rec...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](http://arxiv.org/abs/2612.48125v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We pre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CARROT: A Learned Cost-Constrained Retrieval Optimization System for RAG](http://arxiv.org/abs/2411.00744v4)
  来源：arXiv | 日期：2024-11-01 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) have demonstrated impressive ability in generation and reasoning tasks but struggle with handling up-to-date knowledge, leading to inaccuracies or hallucinations. Retrieval-Augmented Generati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Parallel Training in Spiking Neural Networks](http://arxiv.org/abs/2602.01133v2)
  来源：arXiv | 日期：2026-02-01 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：The bio-inspired integrate-fire-reset mechanism of spiking neurons constitutes the foundation for efficient processing in Spiking Neural Networks (SNNs). Recent progress in large models demands that spiking neurons suppo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Artificial Intelligence in Aortic Disease: From Imaging to Personalized Medicine.](https://pubmed.ncbi.nlm.nih.gov/43039579/)
  来源：PubMed | 日期：2027-01-01 | 相关度：3.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence (AI) is revolutionizing the management of aortic diseases by shifting clinical practice from reactive, diameter-based assessments to proactive, personalized medicine. By leveraging machine learnin...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [KnowledgeClaw: Towards Agentic Knowledge Engineering via Omnimodal Hypergraphs](http://arxiv.org/abs/2611.24294v2)
  来源：arXiv | 日期：2026-11-18 | 相关度：3.45 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Knowledge engineering (KE) turns raw files into a reasoning-ready knowledge base, a task now within reach of LLM agents. KE has progressed from chunk and graph retrieval-augmented generation (RAG) to memory agents, agent...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Overcoming medical obsolescence: Development, architecture, and proof of concept of the Generative Living Textbook for the autonomous generation of scientific treatises.](https://pubmed.ncbi.nlm.nih.gov/43263441/)
  来源：PubMed | 日期：2026-12-31 | 相关度：2.5 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：The exponential growth of biomedical literature and the rapid evolution of Nuclear Medicine-especially in areas such as theranostics and PET/CT evaluation of advanced cellular therapies-have accentuated the obsolescence ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Cryomni: Cryo-EM Foundation Model Using Self-Supervised Learning](http://arxiv.org/abs/2612.49778v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：2.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Cryo-electron microscopy (cryo-EM) density maps provide a common source of three-dimensional structural information for structure detection and automated model building, but most deep learning methods are developed for a...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SEVerA: Verified Synthesis of Self-Evolving Agents](http://arxiv.org/abs/2603.25111v4)
  来源：arXiv | 日期：2026-03-26 | 相关度：2.1 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Self-improving LLM agents, in which a planner LLM continuously synthesizes and fine-tunes agent programs that combine tool calls with parametric components such as LLMs, have proven effective on tasks like program repair...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Auditing Escalation Reliability in Healthcare LLM Agents: A Perturbation-Controlled Benchmark of Workflow-State Failures](http://arxiv.org/abs/2610.21270v4)
  来源：arXiv | 日期：2026-10-15 | 相关度：1.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Trustworthy biomedical AI requires reliable action selection when evidence is missing, stale, conflicting, or late, not only accurate answers on static inputs. We instantiate an episode-level evaluation protocol as 400 s...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Retrieval Is Not Enough: Rethinking Retrieval-Augmented Generation for Agentic High-Level Synthesis Optimization](http://arxiv.org/abs/2612.49805v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：1.4 | 新颖度：1.0
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) is increasingly explored for high-level synthesis (HLS) optimization, but existing approaches typically rely on fixed RAG pipelines without systematically examining how retrieval, gen...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Peacodec: Automatic Compressor Discovery with AI](http://arxiv.org/abs/2612.51042v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：0.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Scalable learning for AI and sensing poses new challenges for efficient storage and transfer that existing approaches fail to fully address. We present Peacodec, an open-source tool with which AI agents automatically dis...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Digital Tycho: Benchmarking scientific discovery by AI through active telescope observations](http://arxiv.org/abs/2612.40894v2)
  来源：arXiv | 日期：2026-12-22 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Many AI approaches to force-law discovery begin with prepared trajectory data, leaving the preceding observations outside the task. Digital Tycho tests whether AI can gather evidence for force-law inference through activ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LithographyAgent: Diversity-Aware Neuro-Symbolic Search Agent for Lithography Discovery with Wet-lab Validation](http://arxiv.org/abs/2603.03686v4)
  来源：arXiv | 日期：2026-03-04 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Designing lithography developer formulations is a costly scientific search problem involving discrete solvent identities, continuous mixture ratios, and incomplete physicochemical evaluators. We present LithographyAgent,...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Synthesis of Gold-Coated Carbon-Layered Ferrite Nanomaterials Stabilized by Alginate Derivative.](https://pubmed.ncbi.nlm.nih.gov/43170875/)
  来源：PubMed | 日期：2027-01-01 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：The study describes the development of gold-coated carbon-layered manganese ferrite nanodots encapsulated within oxidized alginate-based polymeric hydrogels (MNF@C-Au@OSA), which enhances encapsulation efficiency, biocom...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [CellExam: Evaluating Large Language Models Across Five Single-Cell Tasks](http://arxiv.org/abs/2612.49864v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：5.75 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：Single-cell studies rest on five common analyses, namely cell annotation, cell-cell interaction, perturbation, microenvironment, and lineage. Large language models (LLMs) offer a new route to these analyses, because they...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Toxic Relationships: Probing Toxicity-Associated Representations in Protein Language Models](http://arxiv.org/abs/2612.48044v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Representation-level probes are a candidate complement to similarity-based biosecurity screening of protein sequences, for example as monitors in agentic protein-design workflows, and deploying such a monitor requires ev...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Exploring Distributed Vector Databases Performance on HPC Platforms: A Study with Qdrant](http://arxiv.org/abs/2509.12384v3)
  来源：arXiv | 日期：2025-09-15 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Vector databases have rapidly grown in popularity, enabling efficient similarity search over data such as text, images, and video. They now play a central role in modern AI workflows, aiding large language models by grou...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [RAGossip: Inferring Document Membership in RAG through Target Fact Recovery](http://arxiv.org/abs/2612.50902v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：A retrieval-augmented generation (RAG) service can reveal which documents an organization has indexed. Even when these documents are publicly available, their inclusion may expose undisclosed research interests or busine...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [FidOpt: A frictionless research exchange for biomedical imaging](http://arxiv.org/abs/2612.48856v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：1.4 | 新颖度：1.5
  匹配主题：未命中具体主题
  中文摘要：To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper doe...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [FlemingBench: How Many Scientific Discoveries Are Our AI Agents Missing?](http://arxiv.org/abs/2612.50532v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Alexander Fleming won a Nobel Prize for discovering penicillin after shifting his focus from bacteria to the mold that killed them. We call discovery beyond the original task ExDiscovery. How many such discoveries are AI...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Improving Reliability and Explainability of Medical Question Answering through Atomic Fact Checking in Retrieval-Augmented LLMs](http://arxiv.org/abs/2505.24830v4)
  来源：arXiv | 日期：2025-05-30 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Background: Large language models (LLMs) exhibit extensive medical knowledge but are prone to hallucinations and show low fact-level explainability, limiting clinical adoption and regulatory compliance. Existing approach...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [HyLnc: a hybrid deep learning and feature-based approach for long non-coding RNA prediction.](https://pubmed.ncbi.nlm.nih.gov/42716909/)
  来源：PubMed | 日期：2026-12-31 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Long non-coding RNAs (lncRNAs) play important roles in gene regulation, development and disease, yet accurate identification of lncRNAs from transcriptomic data remains a major computational challenge. Existing methods o...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Agentic exploration of topological quantum matter](http://arxiv.org/abs/2612.49146v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Topological quantum matter exhibits anyons with fractional statistics, which has potential applications in topological quantum computation. The fusion and braiding of these anyons are mathematically described by tensor c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [AgenticRag-R1: Agentic Reinforcement Learning with Stack Memory for Multi-Step Reasoning, Retrieval and Memorizing](http://arxiv.org/abs/2608.29622v2)
  来源：arXiv | 日期：2026-08-30 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) improves the factuality of large language models (LLMs), yet existing RAG systems often struggle with complex, multi-step reasoning that requires adaptive retrieval and continuous rev...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Prefill-Only Inference-Cost Attacks and Defenses in Reasoning RAG via Conflict-Induced Hesitation](http://arxiv.org/abs/2612.50090v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) enables reasoning language models to answer knowledge-intensive queries, but it also introduces an inference-cost attack surface in which a single injected passage induces excessively...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Toward precision nanomedicine via artificial intelligence guided design and prediction.](https://pubmed.ncbi.nlm.nih.gov/43025814/)
  来源：PubMed | 日期：2027-01-01 | 相关度：3.75 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence (AI) is advancing nanomedicine development by linking formulation variables and biological context with delivery, therapeutic efficacy, and safety. This review examines AI assisted formulation des...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [GeneScholar: an LLM-driven gene summarization tool for biomedical research](http://arxiv.org/abs/2612.49539v1)
  来源：arXiv | 日期：2026-12-31 | 相关度：3.1 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Biomedical research increasingly depends on synthesizing gene knowledge scattered across rapidly expanding biomedical literature. Expert-curated resources provide valuable gene summaries, but manual curation struggles to...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Single-Cell Raman Spectroscopy Combined With a WGAN-GP-SVM Framework for Discriminating Yeast Fermentation Stages Based on Biochemical Profiles.](https://pubmed.ncbi.nlm.nih.gov/43258573/)
  来源：PubMed | 日期：2027-01-01 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Yeast cells undergo dynamic biochemical remodeling during bioethanol fermentation; however, conventional bulk measurements lack the resolution required to discern cell-to-cell heterogeneity or stage-specific compositiona...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [SCAR-Net: Style-agnostic Cinematic Action Recognition and Shot Retrieval via Augmented Stylization](http://arxiv.org/abs/2612.48049v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Understanding full-length movies and retrieving highlighted action shots, requires video recognition models that remain invariant across extreme visual aesthetics ranging from live-action cinematography to various stylis...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Communicating scientific uncertainty to a diverse public: An adaptive multi-channel framework for unprecedented discovery scenarios](http://arxiv.org/abs/2508.18287v2)
  来源：arXiv | 日期：2025-08-20 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Some scientific discoveries unfold gradually over weeks or months rather than arriving as single announcements, creating prolonged uncertainty for audiences with diverse information preferences. Existing crisis communica...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Self-evolving AI agents acquire and transfer experimental know-how](http://arxiv.org/abs/2612.48797v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Scientific discovery hinges on scientific knowledge and on experimental know-how, the practical judgment that makes apparatus deliver a result. Know-how is largely tacit and travels with people, so it accumulates slowly ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Genome Sequencing and Analysis for Assessing Genetic Disease Risk: AI-Driven Frontiers and Breakthrough Directions.](https://pubmed.ncbi.nlm.nih.gov/43052651/)
  来源：PubMed | 日期：2027-01-01 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Recent advances at the intersection of artificial intelligence (AI) and genomics are transforming approaches to assessing genetic disease risk. The scale and complexity of genomic, transcriptomic, and related datasets de...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [AI-Driven Multi-Omics Integrated Applications Using Diverse Neural Networks for Breast Cancer Diagnostic Screening and Biomarker Discovery.](https://pubmed.ncbi.nlm.nih.gov/42489168/)
  来源：PubMed | 日期：2027-01-01 | 相关度：3.75 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：乳腺癌（BC）是全球女性中最普遍且具有高度复杂性和异质性的恶性肿瘤，其诊断、预后和治疗的挑战限制了临床疗效。基于组学的技术通过分子谱分析和临床分析在乳腺癌诊断中受到广泛关注。整合代谢组学、蛋白质组学、转录组学和基因组学，通过高通量分子分型为个性化诊疗提供了多维方法。人工智能（AI）的兴起通过多模态数据整合支持了更准确的早期诊断。深度学习（DL）和机器学习（ML）已广泛用于肿瘤分级、组织病理学分类、分子分型、影像诊断和预后预测。本综述总结...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [AI-Assisted Diagnosis: Big Data Analytics in Clinical Decision Support.](https://pubmed.ncbi.nlm.nih.gov/43052647/)
  来源：PubMed | 日期：2027-01-01 | 相关度：3.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：With the development of artificial intelligence (AI), AI-assisted clinical diagnosis, driven by big data analytics and machine/deep learning (ML/DL), has brought great changes in clinical decision. AI enhances disease de...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Analyzing Electronic Health Records for Precision Medicine.](https://pubmed.ncbi.nlm.nih.gov/43052646/)
  来源：PubMed | 日期：2027-01-01 | 相关度：3.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Precision medicine relies heavily on electronic health records (EHRs) to systematically capture longitudinal clinical data across populations. Integrating omics data, such as genomics, proteomics, and metabolomics, with ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Age-related enteropathogen detection and coinfection patterns in cats with acute diarrhea: A retrospective diagnostic study.](https://pubmed.ncbi.nlm.nih.gov/42994229/)
  来源：PubMed | 日期：2027-01-01 | 相关度：2.65 | 新颖度：0.25
  匹配主题：sequencing_bioinformatics
  中文摘要：Interpreting feline fecal pathogen panels is challenging because detected organisms may be shed without causing clinical disease, and multiple targets can be present in the same sample. This retrospective cross-sectional...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Future Directions for Precision Medicine in the Age of AI.](https://pubmed.ncbi.nlm.nih.gov/43052676/)
  来源：PubMed | 日期：2027-01-01 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Precision medicine, which involves tailoring medical treatment to the individual characteristics of each patient, is poised for a new era of advancement through artificial intelligence (AI). This chapter explores the fut...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [An Empirical Study of Hybrid Retrieval Gains under Conformal Filtering](http://arxiv.org/abs/2612.49484v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Hybrid retrieval can elicit more answers from a language model than dense retrieval alone. How many of those gains reach users when a conformal filter can withhold an answer? We study this question in retrieval-augmented...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases](http://arxiv.org/abs/2612.47942v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base. Frequent updates and concurrent retrieval strain the system. Requests can share the work of up...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Two Failure Modes, Two Judges: Breaking the Plausibility Catch-22 in Context-Aware Decoding](http://arxiv.org/abs/2612.48742v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Context-aware decoding (CAD) steers language models toward contradicting passages by subtracting context-free logits, yet breaks down under strong parametric priors. When a large model is prior-locked onto memorized know...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers](http://arxiv.org/abs/2612.48820v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents tha...
  为什么值得看：FrontierScholar: Mapping Scientific Prog 与你的主题有弱匹配，暂时保留作低优先级跟踪。
