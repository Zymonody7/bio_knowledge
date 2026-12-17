# 每日论文监控日报 (2026-12-17)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 54 篇新论文。

## 抓取状态

- arXiv：成功，命中 59 篇
- PubMed：成功，命中 55 篇
- bioRxiv：失败，命中 0 篇，错误：('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))
- medRxiv：失败，命中 0 篇，错误：('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))

注：部分来源抓取失败时，后续整理结果可能包含缓存原始数据，不等同于这些来源当天没有新论文。

## 最值得看

### Foundation Model / Agent

- [Integrating Large Language Models with Decentralized Robotic Control for Complex Manipulation in Healthcare Environments](http://arxiv.org/abs/2612.26796v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：7.9 | 新颖度：7.39
  匹配主题：foundation_model_agent
  中文摘要：Assistive robots capable of understanding natural language instructions and performing complex manipulation tasks have the potential to enhance human--robot interaction in healthcare and rehabilitation environments. This...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [Boltzmann Is All You Need](http://arxiv.org/abs/2612.22072v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：7.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Boltzmann defined entropy as the logarithm of physical microstates (1877), Shannon derived the same form for message uncertainty (1948), and Jaynes proved that maximizing Shannon entropy at fixed mean energy yields the B...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Calibrating Answer Preferences with Evidence-Aware Rewardsin Video Retrieval-Augmented Generation](http://arxiv.org/abs/2612.03246v2)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Video retrieval-augmented generation (Video-RAG) enables multimodal large language models to answer questions about long videos using retrieved segments. Existing studies largely focus on retrieval. Yet generation remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Memory Enables Continual Improvement of Biomedical AI Agents](http://arxiv.org/abs/2612.24873v2)
  来源：arXiv | 日期：2026-12-15 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Scientific research is a cumulative endeavour, each investigation generating methodological knowledge that should inform the next. However, current AI scientific agents largely start each investigation from scratch and h...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ARAG: Agentic Retrieval Augmented Generation for Personalized Recommendation](http://arxiv.org/abs/2506.21931v3)
  来源：arXiv | 日期：2025-06-27 | 相关度：6.55 | 新颖度：6.7
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) can improve recommendation by adding external context to large language model (LLM) prompts, but existing approaches rely on static retrieval heuristics that miss nuanced, evolving us...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Sentence Filtering for Adaptive Retrieval-Augmented Generation in Multi-Hop Question Answering](http://arxiv.org/abs/2612.25581v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：6.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Adaptive Retrieval-Augmented Generation (RAG) systems such as Self-aware Knowledge Retrieval (SeaKR) typically retrieve passages iteratively based on the Large Language Model (LLM)'s internal uncertainty, but use the ful...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Benchmarking and Advancing Physical Reasoning in Large Language Models Through Agents](http://arxiv.org/abs/2612.25837v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：6.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：A robot that handles objects needs some working knowledge of how they behave, and most language systems were not built for that. We ask whether an off-the-shelf large language model (LLM), given the right scaffolding, ca...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Hierarchical Cross-Modal Distillation for Cancer Survival Prediction from Whole Slide Images](http://arxiv.org/abs/2612.26724v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：3.75 | 新颖度：7.3
  匹配主题：foundation_model_agent
  中文摘要：Integrating whole slide images (WSIs) with genomic profiles improves cancer survival prediction, yet the high cost and limited availability of genomic sequencing hinder multimodal clinical deployment. Existing approaches...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Private-RAG: Answering Multiple Queries with LLMs while Keeping Your Data Differentially Private](http://arxiv.org/abs/2511.07637v2)
  来源：arXiv | 日期：2025-11-10 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) enhances large language models (LLMs) by retrieving documents from an external corpus at inference time. When this corpus contains sensitive information, however, unprotected RAG syst...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Free-Energy-Inspired Tokenization of Antibody-Antigen Complexes](http://arxiv.org/abs/2612.23719v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：7.1 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Discrete structural representations provide a crucial foundation for applying modern machine learning frameworks, including language modeling and large multimodal models to protein structures and their integration with s...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [RAG-Stack: Co-Optimizing RAG Serving Performance and Quality](http://arxiv.org/abs/2608.03487v2)
  来源：arXiv | 日期：2026-08-04 | 相关度：6.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG), which augments large language model (LLM) generation with information retrieved from databases, has become a widely used approach for knowledge-intensive applications. Modern RAG sys...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Skuld: a prokaryotic gene caller that weighs evidence from the genome, protein profiles and a protein language model](http://arxiv.org/abs/2612.25540v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：We present Skuld, an open-source prokaryotic gene caller and extensible framework that combines evidence about genes in one probabilistic model. Skuld weighs the genome's coding and start statistics, with evidence from k...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Optimizing RAG Performance through Regime-Dependent Causal Modeling](http://arxiv.org/abs/2612.26285v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：5.45 | 新颖度：6.51
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) systems combine information retrieval with large language models to improve grounding, factual consistency, and domain adaptation. In practice, RAG performance depends on a heterogene...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Beyond Relevance: Utility-Centric Retrieval in the LLM Era](http://arxiv.org/abs/2604.08920v2)
  来源：arXiv | 日期：2026-04-10 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Information retrieval systems have traditionally optimized for topical relevance, the degree to which retrieved documents match a query. However, relevance only approximates a deeper goal: utility, namely, whether retrie...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [MLS-Bench: A Holistic and Rigorous Assessment of AI Systems on Building Better AI](http://arxiv.org/abs/2605.08678v4)
  来源：arXiv | 日期：2026-05-09 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Modern AI progress has been driven by ML methods that are generalizable across settings and scalable to larger regimes. As large language models demonstrate advanced capabilities in reasoning, coding, and engineering tas...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 低优先级

### Foundation Model / Agent

- [Hierarchical Sim-GraphRAG for LLM-Assisted Conceptual Design of a Dual-Arm Space Robot Capturing Tumbling Targets](http://arxiv.org/abs/2612.22023v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Conceptual design of a free-flying dual-arm space robot for tumbling-target capture requires multibody dynamics (MBD) simulations across diverse mission conditions. High solver cost restricts the number of design of expe...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DraftBridge: Bridging Neural Drafts and Context Reuse for Speculative Decoding](http://arxiv.org/abs/2612.23924v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Speculative decoding reduces large language model (LLM) inference latency by drafting tokens that a target model verifies in parallel. In code editing, program repair, and multi-turn dialogue, outputs often copy long pas...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [When Code Crosses Borders: A Security-Centric Study of LLM-based Code Translation](http://arxiv.org/abs/2509.06504v4)
  来源：arXiv | 日期：2025-09-08 | 相关度：5.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Code translation is crucial for cross-language code-base migration, and large language models (LLMs) have emerged as a promising technique to automate this process. However, the security implications of using LLMs for co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Controlled Knowledge Engineering for Taxonomy Induction with Tool-Grounded LLM Agents and Runtime-Adaptive Policies](http://arxiv.org/abs/2611.13966v2)
  来源：arXiv | 日期：2026-11-10 | 相关度：4.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Taxonomies are structured knowledge representations that support semantic search, recommendation, product catalog organization, and retrieval-augmented generation. Their automated construction from a fixed set of candida...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [QuERA: LLM-Augmented Selective Noise Detection for Cost-Aware Knowledge Graph Quality Assurance](http://arxiv.org/abs/2612.22469v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Knowledge graphs (KGs) support many applications, such as question answering, recommendation systems, and retrieval-augmented generation. However, they often contain semantic noise, which refers to incorrect but seemingl...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Faithful but Wrong: Romanized Code-Mixed Queries Break Retrieval While Faithfulness Metrics Barely Move](http://arxiv.org/abs/2612.23682v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Hundreds of millions of people type their own languages in Latin script, mixing in English as they go. We ask what this does to retrieval-augmented generation, and find a failure that the faithfulness half of the standar...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Multimodal Oncology Agent for IDH1 Mutation Prediction in Diffuse Glioma.](https://pubmed.ncbi.nlm.nih.gov/43192024/)
  来源：PubMed | 日期：2026-12-15 | 相关度：4.45 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：IDH1 mutation status is a defining molecular marker in adult-type diffuse glioma, associated with distinct prognosis and therapeutic profiles. This work proposes a Multimodal Oncology Agent (MOA) that autonomously reason...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Chlorpromazine Restores Colistin Susceptibility in Colistin-Resistant Acinetobacter baumannii via Multimodal Mechanisms.](https://pubmed.ncbi.nlm.nih.gov/43192799/)
  来源：PubMed | 日期：2026-12-15 | 相关度：4.05 | 新颖度：0.25
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：The emergence of multidrug-resistant (MDR) Acinetobacter baumannii (A. baumannii) has created an urgent need for new therapeutic strategies. Drug repurposing has therefore gained momentum. Chlorpromazine hydrochloride (C...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SieveVL: Dual-Granularity Evidence Selection with Calibrated Abstention for Multimodal RAG](http://arxiv.org/abs/2611.40413v2)
  来源：arXiv | 日期：2026-11-30 | 相关度：3.85 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Multimodal retrieval-augmented generation (MRAG) faces a dual-granularity fusion bottleneck: coarse retrievers admit irrelevant distractors on empty pools, while unpruned multi-page documents and dense forms overwhelm do...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Guidelines as Control Logic for Multimodal Sequential Clinical Decision-Making](http://arxiv.org/abs/2612.23986v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：3.75 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Real-world clinical decision-making is dynamic, requiring clinicians to continuously acquire patient information and make sequential decisions according to Clinical Practice Guidelines (CPGs). Existing approaches typical...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Biomedical AI Agent Efficiency: Benchmarking and Improvement with TraceCoach](http://arxiv.org/abs/2612.23640v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：3.65 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Biomedical AI agents solve research tasks through iterative reasoning, retrieval, tool use, and code execution, yet evaluation typically emphasizes final-answer accuracy rather than end-to-end resource use. We instrument...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Multi-Agent Zero Trust Framework for Cyber Attacks Detection and Mitigation](http://arxiv.org/abs/2612.25038v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：2.1 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Zero Trust Architecture (ZTA) requires continuous verification of users, devices, and active sessions to enforce least-privilege access. However, most existing access control approaches evaluate trust only at initial aut...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Studying and Benchmarking Automated Test Generation for SQL](http://arxiv.org/abs/2612.23632v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：SQL routines implement data retrieval, business logic, and persistent state changes, but unit testing them is labor-intensive because tests must recreate schema context, database state, dependencies, side effects, and ex...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [TabOmics: A Small, Open Tabular Foundation Model for Wide Omics Data](http://arxiv.org/abs/2611.15329v2)
  来源：arXiv | 日期：2026-11-11 | 相关度：1.7 | 新颖度：1.75
  匹配主题：未命中具体主题
  中文摘要：Omics studies often produce tables with thousands to tens of thousands of molecular features and few samples. Tabular foundation models use diverse strategies to predict labels for such tables, with some relying on in-co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Glyph: A Multi-Strategy Agentic System for Column Description and Sensitivity-Ontology Tagging of Enterprise Data Catalogs](http://arxiv.org/abs/2609.10430v2)
  来源：arXiv | 日期：2026-09-09 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Enterprise data lakes accumulate tables faster than human stewards can document or classify them, leaving columns with missing descriptions and unassigned governance labels. This documentation debt undermines data discov...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](http://arxiv.org/abs/2612.05414v2)
  来源：arXiv | 日期：2026-12-03 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Developing AI Research Systems Through Scientific Discovery: The Cosmological Wavefunction as a Laboratory](http://arxiv.org/abs/2612.27063v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：7.03
  匹配主题：未命中具体主题
  中文摘要：In open-ended scientific research, the problem may be well defined, while the mathematical structures worth discovering and the criteria for meaningful progress are not known in advance. We explore how AI research system...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [FEAL: The First Exam for Agentic Laboratories](http://arxiv.org/abs/2612.25628v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：AI agents are reshaping scientific discovery by helping scientists generate hypotheses, design experiments, and interpret data. In some laboratories, agents now operate equipment and decide what to measure next. That aut...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Bayesian Agentic Equation Discovery for Marginalizing over Uncertain Subgrid Physics](http://arxiv.org/abs/2612.25370v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Scientific inference often relies on simulators that make different assumptions about uncertain small-scale (subgrid) physics, so none can be treated as ground truth. A model of their outputs must capture their shared be...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Scaling Commonsense Test Oracles: Automatically Mining Testing Commonsense from Mobile App Bug Reports](http://arxiv.org/abs/2612.25981v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Detecting functional bugs in mobile applications remains challenging because reliable test oracles are often unavailable. Prior studies have shown that testing commonsense, i.e., behavioral expectations that users natura...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [OpenCosmo: Community Portal and Analysis Framework for Flagship Cosmological Simulations](http://arxiv.org/abs/2607.16059v7)
  来源：arXiv | 日期：2026-07-17 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Cosmology is a precision observational science, and large simulations are necessary components of many analyses. These simulations are computationally expensive and produce massive, complex datasets; sharing them widely ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [VitaKernels: Unlocking Hidden Speedups in Scientific AI via Agentic GPU Kernel Optimization](http://arxiv.org/abs/2612.22237v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Artificial intelligence (AI) has enabled major scientific discoveries across disciplines, driven by billion-parameter domain models and high-throughput inference pipelines. However, existing acceleration efforts focus ma...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [BCG-FM 2: Poly-Window Contrastive Learning for Estimating Biological Age from Ambient Cardiac Health Sensing](http://arxiv.org/abs/2612.23270v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Ambient bed ballistocardiography (BCG) captures mechanical signals from heartbeats, breathing, and body movements during sleep. A foundation model for bed BCG (BCG-FM) showed that frozen features learned from pairs of wi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Agentic visual retrieval-augmented generation for evidence-grounded land-use characterization](http://arxiv.org/abs/2612.24630v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：6.15 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Vision language models (VLMs) perform well at interpreting satellite and remote sensing imagery for tasks such as land use classification, infrastructure identification, and environmental monitoring. However, they remain...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Select-And-Extract: A Lightweight Plugin for Retrieval-Augmented Generation](http://arxiv.org/abs/2608.00658v2)
  来源：arXiv | 日期：2026-08-01 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) for language model (LM) systems fundamentally has two failure modes: retrieval failure and reading failure. The former fails to recall the right pieces of information from the externa...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Form Bias in Information Retrieval and RAG: Preferences, Mechanisms, Mitigations, and Challenges](http://arxiv.org/abs/2612.24877v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Retrievers decide which documents reach a user or a language model in search and retrieval-augmented generation (RAG). A growing body of work shows that retrievers also score documents by how they are written or presente...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [DynaKRAG: A Unified Framework for Learnable Evidence Control in Multi-Hop Retrieval-Augmented Generation](http://arxiv.org/abs/2607.06507v4)
  来源：arXiv | 日期：2026-07-07 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation (RAG) acquires evidence sequentially, with each document contributing supporting facts, bridge entities, query refinements, or sufficient evidence for answering. We introduce Dyna...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Future directions and challenges of drug development and non-human primate models.](https://pubmed.ncbi.nlm.nih.gov/42988150/)
  来源：PubMed | 日期：2026-12-15 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Gene and cell therapy are transforming therapeutic approaches for genetic diseases and malignancies. This review examines the current role and future directions of non-human primate (NHP) models in preclinical safety eva...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [EPIC: Epitope-Paratope Interleaved Contact Learning for Antibody-Antigen Interface Prediction](http://arxiv.org/abs/2612.23929v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Predicting antibody-antigen interfaces directly from sequence is challenging because residue-residue contacts are sparse, the interface depends on the specific antibody-antigen pair, and predictions must remain consisten...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory](http://arxiv.org/abs/2612.25402v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：2.05 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval ap...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [TabPFN-Based Cross-Platform Transcriptomic Classification and Candidate Biomarker Prioritization in Lung Adenocarcinoma.](https://pubmed.ncbi.nlm.nih.gov/43197155/)
  来源：PubMed | 日期：2026-12-16 | 相关度：1.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Lung adenocarcinoma (LUAD) is a leading cause of cancer death, and its molecular heterogeneity creates a need for reliable diagnostic biomarkers. We evaluated TabPFN, a pretrained transformer for tabular data, for LUAD t...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [The impact of structural genomics on chemical probes.](https://pubmed.ncbi.nlm.nih.gov/43194713/)
  来源：PubMed | 日期：2026-12-16 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：The structural genomics movement of the past two decades has produced more than 19,000 protein structures across over 30 named initiatives, generated the open expression, purification, and crystallisation pipelines on wh...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [FormalTraffic: Formalizing the Fundamentals of Traffic Flow Theory](http://arxiv.org/abs/2612.25641v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Traffic flow theory is a cumulative effort of scientific discovery, in which past theory is the fundamental building block of what follows it. Scientific discovery as a whole is moving from open-ended reasoning to formal...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Evidence-Driven Discovery Loops for AI-Train-AI: From Trials to Better Decisions](http://arxiv.org/abs/2612.26017v1)
  来源：arXiv | 日期：2026-12-16 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：In AI-train-AI, agents autonomously propose, implement, and evaluate machine learning solutions in a closed discovery loop. These experiments consume substantial resources and often fail or yield marginal gains. Under a ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [ALEX: Adaptive Legal RAG via Complexity-Aware Routing and Coherence-Driven Evidence Optimization](http://arxiv.org/abs/2612.14550v2)
  来源：arXiv | 日期：2026-12-09 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Legal retrieval-augmented generation (RAG) has become an effective paradigm for answering domain-grounded legal questions. However, existing legal RAG systems remain limited in two aspects: (i) reasoning follows a query-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [An Interpretable and Invertible Structure-Chemistry Distance for Crystals](http://arxiv.org/abs/2612.22052v1)
  来源：arXiv | 日期：2026-12-14 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Evaluating generative models of crystals relies on a distance between structures, but the learned featurisers give distances that cannot be decomposed and representations that cannot be inverted. The augmented average mi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [IHCBench: A Benchmark of Immunohistochemistry Reading, Scoring and Panel Reasoning for Generative Vision-Language Models](http://arxiv.org/abs/2612.23946v1)
  来源：arXiv | 日期：2026-12-15 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Clinical immunohistochemistry (IHC) reading spans low-level chromogen sensing, mid-level cell and compartment attribution, and high-level rule-based scoring and panel reasoning. Whole-image evaluations of generative visi...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Advances in biomarkers for idiopathic pulmonary fibrosis: Clinical evidence and emerging omics approaches.](https://pubmed.ncbi.nlm.nih.gov/43191248/)
  来源：PubMed | 日期：2026-12-15 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Idiopathic pulmonary fibrosis (IPF) is a progressive interstitial lung disease in which molecular heterogeneity complicates diagnosis, risk assessment, prognostic prediction, and treatment monitoring. This structured nar...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [VetoRAG: Claim-Graph Defense against Misinformation in Long-Form RAG](http://arxiv.org/abs/2607.05069v2)
  来源：arXiv | 日期：2026-07-06 | 相关度：0.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-Augmented Generation (RAG) improves factuality by grounding LLMs in external evidence, but topically relevant passages may contain plausible misinformation that undermines long-form answers. We introduce VetoRA...
  为什么值得看：VetoRAG: Claim-Graph Defense against Mis 与你的主题有弱匹配，暂时保留作低优先级跟踪。
