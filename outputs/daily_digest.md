# 每日论文监控日报 (2026-12-31)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 65 篇新论文。

## 抓取状态

- arXiv：成功，命中 63 篇
- PubMed：成功，命中 29 篇
- bioRxiv：成功，命中 16 篇
- medRxiv：成功，命中 3 篇

## 最值得看

### Foundation Model / Agent

- [Tokenizing loops of antibodies.](https://pubmed.ncbi.nlm.nih.gov/41936024/)
  来源：PubMed | 日期：2026-12-31 | 相关度：9.15 | 新颖度：8.68
  匹配主题：foundation_model_agent
  中文摘要：抗体的互补决定区（CDR）是与抗原相互作用的关键环状结构，对新型生物药物设计至关重要。现有表征方法覆盖范围有限，且难以整合进蛋白质基础模型。本研究提出 Igloo（免疫球蛋白环标记器），这是一种编码主链二面角和序列的多模态抗体环标记器。Igloo 采用对比学习目标训练，将具有相似主链二面角的环在潜在空间中映射得更近。相比现有蛋白质编码方法，Igloo 能更高效地从结构数据库中检索匹配的环结构，在识别相似 H3 环方面优于现有方法 6.1...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [xSleep-RAG: Retrieval-Augmented Generation for Explainable Sleep Foundation Models](http://arxiv.org/abs/2612.47513v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：7.15 | 新颖度：6.75
  匹配主题：foundation_model_agent
  中文摘要：Sleep is essential to human health. Recent sleep foundation models use overnight polysomnography (PSG) to predict a range of diseases and have shown strong predictive performance. Even with strong performance across a co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [General-purpose LLMs outperform protein foundation models in designing protein circular permutation](http://arxiv.org/abs/2612.48402v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：7.1 | 新颖度：7.12
  匹配主题：foundation_model_agent
  中文摘要：General-purpose large language models (LLMs) have shown emerging capabilities in protein design, yet their utility remains unclear for tasks where specialized protein models already excel. Here, we ask whether general-pu...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [TRIAGE: Trustworthy Retrieval-based Interpretability with Abstention for Grounded Explanations in Clinical Decision Support System](http://arxiv.org/abs/2612.48712v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：7.15 | 新颖度：7.59
  匹配主题：foundation_model_agent
  中文摘要：The ability to explain Artificial Intelligence systems is increasingly important in healthcare, where predictive models support high-stakes decisions but can remain difficult for clinicians to interpret. Traditional expl...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 可追踪

### Foundation Model / Agent

- [MalusSage 1.0: a large language model for evidence-grounded apple research](https://www.biorxiv.org/content/10.64898/2026.12.11.772858v2)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：7.55 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：Advances in apple (Malus domestica) biology increasingly depend on the integration of scientific literature and heterogeneous multi-omics data, yet the application of large language models (LLMs) in apple research remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From Standalone LLMs to Integrated Intelligence: A Survey of Compound Al Systems](http://arxiv.org/abs/2506.04565v3)
  来源：arXiv | 日期：2025-06-05 | 相关度：7.5 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：A growing share of state-of-the-art AI results comes not from a single model but from compound AI systems (CAIS): large language models working with retrievers, tools, perception modules, and control logic. The research ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ShiftMind: Dual-System Reinforcement Learning for NMR Structure Elucidation](http://arxiv.org/abs/2612.44685v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：A decade of research on molecular, protein and crystal structure prediction has yielded specialist models and, more recently, LLM agents, but how best to combine them in a unified training framework remains open. We intr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Small Average Error, Wide Individual Error: General-Purpose LLMs Estimating Energy Intake from Meal Photos in a Feeding Trial](http://arxiv.org/abs/2610.26538v3)
  来源：arXiv | 日期：2026-10-19 | 相关度：7.1 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Photo-based estimation of food energy could ease dietary assessment, and general-purpose multimodal large language models (LLMs) make such estimates easy to obtain. Most evaluations use one photo taken before eating and ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Improve Large Language Model Systems with User Logs](http://arxiv.org/abs/2602.06470v5)
  来源：arXiv | 日期：2026-02-06 | 相关度：6.55 | 新颖度：6.2
  匹配主题：foundation_model_agent
  中文摘要：Scaling training data and model parameters has long driven progress in large language models (LLMs), but this paradigm is increasingly constrained by the scarcity of high-quality data and diminishing returns from rising ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SkillFM: Generating Skills for LLM Agents via Latent Flow Matching](http://arxiv.org/abs/2609.39382v3)
  来源：arXiv | 日期：2026-09-30 | 相关度：6.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Textual skills provide reusable guidance for large language model agents, but existing approaches often rely on manually curated skill banks or reinforcement learning with indirect and delayed feedback. We introduce Skil...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From Static Knowledge to Adaptive Decisions: Knowledge-Augmented LLM Decision-Making in StarCraft II](http://arxiv.org/abs/2612.47877v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：6.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Static domain knowledge provides large language model (LLM) agents with relatively stable facts about domain properties, relations, rules, and conditions for action. Existing knowledge augmentation approaches retrieve re...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ATOM: A Shared Interface for 3D Atomic Geometry in Large Language Models](http://arxiv.org/abs/2612.45595v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：We introduce ATOM (Atomic Tokenization of Matter), a simple and versatile extension that enables a pretrained large language model to process three-dimensional atomic coordinates directly alongside text. ATOM represents ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Wireless AI for Science: Toward a New Paradigm for Wireless Research](http://arxiv.org/abs/2612.46209v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：6.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence (AI) for science (AI4Science) has recently achieved great success in mathematics, physics, chemistry, biology, and materials science, in which large language model (LLM) agents have been progressi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large language model generated meal plans for hypertension nutrition therapy: A feasibility study](https://www.medrxiv.org/content/10.64898/2026.12.30.26371726v1)
  来源：medRxiv | 日期：2026-12-30 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Background: The Dietary Approaches to Stop Hypertension (DASH) eating pattern lowers blood pressure. It is uncertain whether DASH meal plans can be translated and scaled using artificial intelligence. Objective: To condu...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CellCodex: An LLM-Based Virtual Cell for Genetic and Pharmacological Perturbations](http://arxiv.org/abs/2612.48313v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：5.94
  匹配主题：foundation_model_agent
  中文摘要：Predicting how genetic knockdowns and small-molecule drugs remodel cellular transcription is a central challenge for virtual cell modeling. Existing expression-space models rely on measured baseline profiles ($μ_0$) for ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Think-on-Graph 3.0: Efficient and Adaptive LLM Reasoning on Heterogeneous Graphs via Multi-Agent Dual-Evolving Context Retrieval](http://arxiv.org/abs/2509.21710v3)
  来源：arXiv | 日期：2025-09-26 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Graph-based Retrieval-Augmented Generation (GraphRAG) has become an important paradigm for enhancing Large Language Models (LLMs) with external knowledge. However, existing approaches are constrained by their reliance on...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Learning to Resolve Knowledge Conflicts: Inductive Rule Learning with Multi-Agent Reasoning](http://arxiv.org/abs/2606.20245v2)
  来源：arXiv | 日期：2026-06-18 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) leverage parametric knowledge and external information to answer knowledge-intensive questions, but conflicts within and across these knowledge sources can lead to unreliable responses. Exist...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [FlashRT: Towards Computationally and Memory-Efficient Red-Teaming for Prompt Injection and Knowledge Corruption](http://arxiv.org/abs/2604.28157v2)
  来源：arXiv | 日期：2026-04-30 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Long-context large language models (LLMs)--for example, Gemini-3.1-Pro and Qwen-3.5--are widely used to empower many real-world applications, such as retrieval-augmented generation, autonomous agents, and AI assistants. ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agent-Based Test Assertion Generation via Diverse Perspective Aggregation](http://arxiv.org/abs/2608.05822v2)
  来源：arXiv | 日期：2026-08-06 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Test assertions are critical elements of unit tests, serving as checkpoints to validate expected behavior and ensure software correctness. Numerous techniques have been proposed to automate assertion generation, with rec...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Harnessing mmWave Language Models to Reason over Long-Horizon Human Behavior](http://arxiv.org/abs/2612.48125v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：6.08
  匹配主题：foundation_model_agent
  中文摘要：Long-term human behavior understanding is essential for healthcare and smart homes. Millimeter-wave (mmWave) language models (mmWave LMs) enable privacy-preserving human understanding, but only over a few seconds. We pre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LLM-I2I: Offline Data Augmentation with Large Language Models for Item-to-Item Retrieval](http://arxiv.org/abs/2512.21595v2)
  来源：arXiv | 日期：2025-12-25 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Item-to-item (I2I) retrieval methods are widely used in industrial recommender systems because of their efficiency and low serving latency, yet sparse observed interactions often limit their ability to retrieve underrepr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CARROT: A Learned Cost-Constrained Retrieval Optimization System for RAG](http://arxiv.org/abs/2411.00744v4)
  来源：arXiv | 日期：2024-11-01 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) have demonstrated impressive ability in generation and reasoning tasks but struggle with handling up-to-date knowledge, leading to inaccuracies or hallucinations. Retrieval-Augmented Generati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Parallel Training in Spiking Neural Networks](http://arxiv.org/abs/2602.01133v2)
  来源：arXiv | 日期：2026-02-01 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：The bio-inspired integrate-fire-reset mechanism of spiking neurons constitutes the foundation for efficient processing in Spiking Neural Networks (SNNs). Recent progress in large models demands that spiking neurons suppo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Toxic Relationships: Probing Toxicity-Associated Representations in Protein Language Models](http://arxiv.org/abs/2612.48044v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.75 | 新颖度：5.95
  匹配主题：foundation_model_agent
  中文摘要：Representation-level probes are a candidate complement to similarity-based biosecurity screening of protein sequences, for example as monitors in agentic protein-design workflows, and deploying such a monitor requires ev...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Stronger Baselines for Text-Guided Protein Design](http://arxiv.org/abs/2612.46659v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：6.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Conditional protein design aims to generate protein sequences that satisfy functional requirements. Text-guided protein design specifies those functional constraints using natural language. Recent approaches usually trai...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Improving Reliability and Explainability of Medical Question Answering through Atomic Fact Checking in Retrieval-Augmented LLMs](http://arxiv.org/abs/2505.24830v4)
  来源：arXiv | 日期：2025-05-30 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Background: Large language models (LLMs) exhibit extensive medical knowledge but are prone to hallucinations and show low fact-level explainability, limiting clinical adoption and regulatory compliance. Existing approach...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [HyLnc: a hybrid deep learning and feature-based approach for long non-coding RNA prediction.](https://pubmed.ncbi.nlm.nih.gov/42716909/)
  来源：PubMed | 日期：2026-12-31 | 相关度：5.75 | 新颖度：3.43
  匹配主题：foundation_model_agent
  中文摘要：Long non-coding RNAs (lncRNAs) play important roles in gene regulation, development and disease, yet accurate identification of lncRNAs from transcriptomic data remains a major computational challenge. Existing methods o...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Agentic exploration of topological quantum matter](http://arxiv.org/abs/2612.49146v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：5.45 | 新颖度：7.34
  匹配主题：foundation_model_agent
  中文摘要：Topological quantum matter exhibits anyons with fractional statistics, which has potential applications in topological quantum computation. The fusion and braiding of these anyons are mathematically described by tensor c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [OPERA: A Reinforcement Learning--Enhanced Orchestrated Planner-Executor Architecture for Reasoning-Oriented Multi-Hop Retrieval](http://arxiv.org/abs/2508.16438v5)
  来源：arXiv | 日期：2025-08-22 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Recent advances in large language models (LLMs) and dense retrievers have driven significant progress in retrieval-augmented generation (RAG). However, existing approaches face significant challenges in complex reasoning...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Executable guideline graphs improve large language model decision making in acute myeloid leukaemia](http://arxiv.org/abs/2612.47207v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：7.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Objective: To evaluate how large language models translate clinical knowledge into case-specific assessments and management recommendations, and whether executable guideline support improves this knowledge-to-action fide...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Two Failure Modes, Two Judges: Breaking the Plausibility Catch-22 in Context-Aware Decoding](http://arxiv.org/abs/2612.48742v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：6.63
  匹配主题：foundation_model_agent
  中文摘要：Context-aware decoding (CAD) steers language models toward contradicting passages by subtracting context-free logits, yet breaks down under strong parametric priors. When a large model is prior-locked onto memorized know...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [ReTempo: Deadline-Aware RAG Serving with Shared Retrieval over Evolving Knowledge Bases](http://arxiv.org/abs/2612.47942v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) lets large language models answer questions using a continuously updated knowledge base. Frequent updates and concurrent retrieval strain the system. Requests can share the work of up...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

## 低优先级

### Foundation Model / Agent

- [From Segmentation to Downstream Tasks: Agentic 3D Segmentation, Refinement, and Application in 3D Slicer](http://arxiv.org/abs/2612.45585v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Biomedical imaging tasks, ranging from anatomical modeling to surgical planning, often require accurate 3D segmentations tailored to their specific objectives. Existing segmentation agents primarily focus on mask generat...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agentic control of cryo-FIB-SEM for autonomous lamella preparation](https://www.biorxiv.org/content/10.64898/2026.12.22.776183v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：6.15 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Dual-Source Latent Memory Weaving for Vision-Language-Action Models](http://arxiv.org/abs/2607.07608v3)
  来源：arXiv | 日期：2026-07-08 | 相关度：6.1 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Mainstream Vision-Language-Action (VLA) models predict actions primarily from the current observation under a Markovian assumption, thus struggling with long-horizon, temporally dependent tasks. Existing memory-augmented...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Extending the Receptive Field of Genomic Foundation Models through Positional Adaptation and Sparse Pretraining](https://www.biorxiv.org/content/10.64898/2026.12.17.774749v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：To capture long-range regulatory dependencies, genomic foundation models (GFMs) have scaled context length mainly through subquadratic or state-space architectural redesigns. However, such architectural modifications req...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Reasoning Quality Matters: Combating Reasoning Collapse in LLM-based Embedding Learning](http://arxiv.org/abs/2609.20563v2)
  来源：arXiv | 日期：2026-09-17 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) have recently shown strong potential for producing context-rich text embeddings for retrieval. Most existing methods either treat embedding learning as passive feature extraction or exploit L...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [OnKoLoop: A Multi-Agent Framework for Evidence-Grounded Hypothesis Generation in Oncology](https://www.biorxiv.org/content/10.64898/2026.12.27.777024v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) can generate biomedical hypotheses, but the evidence supporting these hypotheses is often limited. Identifying where this limitation arises remains challenging because most systems evaluate o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [QSAR-Evo: A human-in-the-loop multi-agent framework for QSAR model evolution](https://www.biorxiv.org/content/10.64898/2026.12.21.775664v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Predicting biological activity from molecular structure is a central task in computational drug discovery. However, developing high-performing quantitative structure-activity relationship (QSAR) models remains challengin...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Prior-informed molecular representation learning (PRIMOL) for generalizable drug discovery](https://www.biorxiv.org/content/10.64898/2026.12.23.776306v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Molecular property predictors routinely fail to generalize in drug discovery because experimental training sets are sparse, confounded by assay artifacts, or collected in surrogate screens with low biological fidelity. T...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Zeta: One Log, Many Consumers -- A Database Family Built for AI Agents](http://arxiv.org/abs/2612.45476v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：AI agents are becoming a new kind of database user. They build and operate enterprise applications whose business data is as large as any, and they keep state of their own: they explore and back out, keep append-only rec...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LLMs Propose, Data Decide: Separating Language-Guided Proposal from Data-Grounded Verification in Equation Discovery](http://arxiv.org/abs/2612.46862v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are increasingly used in symbolic regression to propose equations from scientific text and observations. Nevertheless, proposing and fitting candidates is only half the task: a system must al...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SEVerA: Verified Synthesis of Self-Evolving Agents](http://arxiv.org/abs/2603.25111v4)
  来源：arXiv | 日期：2026-03-26 | 相关度：2.1 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Self-improving LLM agents, in which a planner LLM continuously synthesizes and fine-tunes agent programs that combine tool calls with parametric components such as LLMs, have proven effective on tasks like program repair...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adapting Molecular Foundation Models for Macrocyclic Peptide Affinity Prediction via Robust Proxy Rehearsal](http://arxiv.org/abs/2612.44769v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：1.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Adapting a molecular foundation model to macrocyclic peptides should improve peptide affinity prediction without losing the small-molecule accuracy the model already has. We call keeping that accuracy retention. Retentio...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](http://arxiv.org/abs/2612.05414v4)
  来源：arXiv | 日期：2026-12-03 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation (RAG) must bridge evidence across documents without prohibitive offline LLM indexing costs. Flat chunk retrieval misses unstated intermediate entities, OpenIE Graph-RAG requires t...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical Retrieval in Criminal Intelligence Reports](http://arxiv.org/abs/2612.46721v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Vast intelligence archives make analogical recall a hard problem for both humans and machines. Humans tend to retrieve cases by superficial features instead of relational structures like modus operandi (MO). This paper p...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [LithographyAgent: Diversity-Aware Neuro-Symbolic Search Agent for Lithography Discovery with Wet-lab Validation](http://arxiv.org/abs/2603.03686v4)
  来源：arXiv | 日期：2026-03-04 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Designing lithography developer formulations is a costly scientific search problem involving discrete solvent identities, continuous mixture ratios, and incomplete physicochemical evaluators. We present LithographyAgent,...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Looped Transformers Share One Feature Space and Repair Removed Features](http://arxiv.org/abs/2612.21288v2)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：If we remove a feature from a looped transformer, does the next pass put it back? We train sparse autoencoders (SAEs) on what each pass adds to the hidden state of two pretrained models, Ouro-1.4B for text and recAMPLIFY...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Sparse variable selection unlocks machine learning for high-dimensional genomic data](https://www.biorxiv.org/content/10.64898/2026.12.23.776461v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Despite success elsewhere in biology, it remains challenging to demonstrate the predictive advantage of deep learning over linear models on high-dimensional genomic data. Here, we show that the limiting factor is the sel...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Offline, explainable chest radiograph decision support for resource-limited clinics: development and benchmark evaluation of SYPA](https://www.medrxiv.org/content/10.64898/2026.12.14.26370489v3)
  来源：medRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Chest radiography is widely available, yet many resource-limited clinics lack on-site radiologists, reliable internet connectivity, and specialized computing infrastructure. We developed SYPA, an offline, explainable art...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [ZYMA: falsification-driven self-evolving modeling across multi-scale biocatalysis](http://arxiv.org/abs/2612.44748v1)
  来源：arXiv | 日期：2026-12-28 | 相关度：1.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Self-evolving AI agents are reshaping scientific discovery by automating hypothesis generation, code synthesis and experimentation, yet remain largely confined to domains with deterministic verifiers or static tool orche...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [FidOpt: A frictionless research exchange for biomedical imaging](http://arxiv.org/abs/2612.48856v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：1.4 | 新颖度：8.01
  匹配主题：未命中具体主题
  中文摘要：To compare a new method with the state of the art in biomedical image analysis, researchers gather datasets, write a unique preprocessing pipeline, pick splits, reimplement metrics and generate baselines. Every paper doe...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [EpiFlow: Preference-Aligned Discrete Flow Matching for Target-Conditioned Epitope Design](http://arxiv.org/abs/2612.46350v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：AI-driven peptide design has emerged as a prominent frontier for immunotherapy, especially cancer vaccines and T-cell therapies. However, given the intricate binding specificity of the major histocompatibility complex (M...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generation of RuBisCO enzymes with nature-level activity using fine-tuned ProtGPT2](https://www.biorxiv.org/content/10.64898/2026.12.22.776181v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Protein language models can generate active enzymes for small, single-domain folds. Whether they can produce large, oligomeric enzymes with complex catalytic cycles is unclear. We addressed this by targeting RuBisCO, a c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [SALF: A Similarity-Aware Association Learning Framework for Cold-Start Protein--Protein Interaction Prediction](http://arxiv.org/abs/2612.45780v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：4.05 | 新颖度：0.75
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Cold-start protein--protein interaction (PPI) prediction supports functional characterization of newly discovered proteins and the investigation of host--pathogen mechanisms. The central difficulty is to model similariti...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Self-evolving AI agents acquire and transfer experimental know-how](http://arxiv.org/abs/2612.48797v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：6.69
  匹配主题：未命中具体主题
  中文摘要：Scientific discovery hinges on scientific knowledge and on experimental know-how, the practical judgment that makes apparatus deliver a result. Know-how is largely tacit and travels with people, so it accumulates slowly ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [SCAR-Net: Style-agnostic Cinematic Action Recognition and Shot Retrieval via Augmented Stylization](http://arxiv.org/abs/2612.48049v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：5.96
  匹配主题：未命中具体主题
  中文摘要：Understanding full-length movies and retrieving highlighted action shots, requires video recognition models that remain invariant across extreme visual aesthetics ranging from live-action cinematography to various stylis...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [MH-RAG-DIVE: Dynamic and Cost-Efficient Multi-Hop RAG Evaluation via Tree-Cached Dialogue Simulation](http://arxiv.org/abs/2611.30335v2)
  来源：arXiv | 日期：2026-11-23 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Quality assessment is essential for determining whether changes to a Retrieval-Augmented Generation system improve or maintain its performance. However, existing evaluation approaches often rely on single-turn or single-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Discovering explicit mechanics formulations with agentic AI](http://arxiv.org/abs/2612.46805v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Discovering explicit formulations in mechanics requires determining which physical mechanisms govern a response and how to represent their interactions mathematically. This work investigates whether artificial intelligen...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [DrugArc: Evaluating AI Agents from Scientific Investigation to Drug Development Decisions](http://arxiv.org/abs/2612.46573v1)
  来源：arXiv | 日期：2026-12-29 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Drug development objectives define which scientific questions must be answered and what evidence can support the next research action. We introduce DrugArc, an oncology-led benchmark of 191 research tasks spanning seven ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Fishing for Medicine: Report from the 6th Zebrafish for Personalized & Precision Medicine Conference.](https://pubmed.ncbi.nlm.nih.gov/43251478/)
  来源：PubMed | 日期：2026-12-28 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：The 6th Zebrafish for Personalized & Precision Medicine Conference convened in Zhongshan, China, from November 13 to 15, 2026, uniting nearly 150 international researchers, clinicians, and industry leaders. Organized by ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [A probabilistic language model for phylogenetic timetrees](https://www.biorxiv.org/content/10.64898/2026.12.22.775426v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Phylogenetic trees record population and evolutionary dynamics across scales, from B-cell affinity maturation to viral transmission and macroevolutionary diversification. Traditional likelihood-based models face a tradeo...
  为什么值得看：bioRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Towards Comprehensive Vietnamese Retrieval-Augmented Generation and Large Language Models](http://arxiv.org/abs/2403.01616v3)
  来源：arXiv | 日期：2024-03-03 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：This paper presents our contributions towards advancing the state of Vietnamese language understanding and generation through the development and dissemination of open datasets and pre-trained models for Vietnamese Retri...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers](http://arxiv.org/abs/2612.48820v1)
  来源：arXiv | 日期：2026-12-30 | 相关度：0.7 | 新颖度：7.21
  匹配主题：未命中具体主题
  中文摘要：Scientific discovery depends on high-quality ideation targeting open knowledge gaps. Yet as literature expands, conventional search over unstructured collections narrows exploration, especially for AI research agents tha...
  为什么值得看：FrontierScholar: Mapping Scientific Prog 与你的主题有弱匹配，暂时保留作低优先级跟踪。

- [TinkerBee: an agentic metabolic model builder as a foundation for autonomous scientific reasoning](https://www.biorxiv.org/content/10.64898/2026.12.22.776212v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Understanding biological systems requires explaining how individual molecular mechanisms collectively elicit observed phenotypes. Unlike mathematics, where formal verification enables artificial intelligence (AI) reasoni...
  为什么值得看：TinkerBee: an agentic metabolic model bu 与你的主题有弱匹配，暂时保留作低优先级跟踪。
