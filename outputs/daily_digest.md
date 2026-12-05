# 每日论文监控日报 (2026-12-05)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 48 篇新论文。

## 抓取状态

- arXiv：成功，命中 43 篇
- PubMed：成功，命中 37 篇
- bioRxiv：成功，命中 17 篇
- medRxiv：成功，命中 11 篇

## 最值得看

### Foundation Model / Agent

- [MIMIC: A Generative Multimodal Foundation Model for Biomolecules](http://arxiv.org/abs/2604.24506v2)
  来源：arXiv | 日期：2026-04-27 | 相关度：8.35 | 新颖度：6.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Biological function emerges from coupled constraints across sequence, structure, regulation, evolution, and cellular context, yet most biological foundation models are trained on one modality or for a fixed forward task....
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Cross-modal RAG: Sub-dimensional Text-to-Image Retrieval-Augmented Generation](http://arxiv.org/abs/2505.21956v5)
  来源：arXiv | 日期：2025-05-28 | 相关度：7.9 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Text-to-image generation increasingly demands access to domain-specific, fine-grained, and rapidly evolving knowledge that pretrained models cannot fully capture, necessitating the integration of retrieval methods. Exist...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CARE: Clinically Aligned Retrieval Evidence for Consistent Radiology Report Generation](http://arxiv.org/abs/2612.05878v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：7.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Automatic radiology report generation has the potential to assist radiologists by providing preliminary clinical descriptions. Despite recent progress in medical vision-language models, generated reports often contain fa...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Language Model Enhanced Adaptive Designs for Power and Participant Welfare](http://arxiv.org/abs/2612.04836v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：7.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Rich baseline information offers opportunities to improve statistical power and participant welfare in adaptive clinical trials, but realizing these gains with limited trial data while preserving valid inference remains ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [Towards automated development of computational biology methods](https://www.biorxiv.org/content/10.64898/2026.12.01.770660v1)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：10.0 | 新颖度：1.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Computational method development is central to biological discovery, but struggles to keep pace with rapidly evolving and increasingly complex data types, as developing each new method requires extensive literature revie...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 可追踪

### Foundation Model / Agent

- [Artificial intelligence based multi agent multimodal large language model decision support with intra-patient retrieval for patient-level colonoscopy interpretation: a retrospective two-centre evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369325v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：7.9 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：ObjectivePatient-level colonoscopy interpretation requires integrating many endoscopic images, pathology-oriented evidence, and treatment-support considerations, yet long image sets are heterogeneous and difficult to gro...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Single-Call versus Multi-Agent Large Language Models for Differential Diagnosis Across Clinical Input Types: An Offline Diagnostic Evaluation](https://www.medrxiv.org/content/10.64898/2026.09.24.26363897v5)
  来源：medRxiv | 日期：2026-12-04 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Objective. Multi-agent large language model (LLM) systems are increasingly proposed for diagnostic support. We asked whether multi-agent prompting improves differential-diagnosis recall over a single model call, which co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ReGenSQL: A Hybrid Query Rewrite Framework with Genetic Improvement and Large Language Models](http://arxiv.org/abs/2612.04539v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Optimising SQL query execution remains a core challenge in relational database systems, as semantically equivalent queries can differ in runtime by several orders of magnitude. Traditional optimisers often misestimate co...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [OmniK: Prediction of Lysine Post-Translational Modification States and Analysis of Cross-Talk Candidates Based on Multimodal Deep Learning](https://www.biorxiv.org/content/10.64898/2026.12.02.770747v1)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：5.95 | 新颖度：5.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Lysine post-translational modifications (PTMs) are critical regulators of protein function and metabolic homeostasis, dysregulation associates with cancer and neurodegeneration. While eight major lysine PTMs exist, curre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Fine-tuned local medical large language models for extracting clinically relevant features in pancreatic cyst management](https://www.medrxiv.org/content/10.64898/2026.12.02.26369540v1)
  来源：medRxiv | 日期：2026-12-03 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Pancreatic cysts carry heterogeneous malignancy risk, and features driving risk and management decisions are often buried in unstructured radiology narratives. Due to the high prevalence of pancreas cysts in the general ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [HAFAR: Hallucination-Aware Filtering and Augmentation Refinement for LLM-Augmented Recommender Systems](http://arxiv.org/abs/2612.05834v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are increasingly used to generate synthetic user profiles that become training edges for recommender systems, yet the preference claims in these profiles are rarely checked against the user's...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [USC AIHub: Design and Empirical Characterization of Shared Generative AI Infrastructure for Higher Education](http://arxiv.org/abs/2612.06141v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：3.85 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Universities face growing demand for generative AI while managing constraints in GPU capacity, service governance, and model integration. We present USC AIHub, a university-hosted generative AI service integrating Open W...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Training-Free Improvement with Translation-Instruction Soft-Token Injection for Indonesian Retrieval Augmented Generation](http://arxiv.org/abs/2612.05132v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Off-the-shelf multilingual text-embedding models often underperform on Indonesian relative to high-resource languages such as English, and the usual remedy, fine-tuning, is costly and must be repeated whenever the base m...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [LCC-LLM: Leveraging Code-Centric Large Language Models for Malware Attribution](http://arxiv.org/abs/2605.05807v2)
  来源：arXiv | 日期：2026-05-07 | 相关度：4.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：LLMs are increasingly explored for malware analysis; however, current LLM-based malware attribution remains limited by unsupported indicators and insufficient code-level grounding for identifying malicious and vulnerable...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [BayesRAG: Probabilistic Mutual Evidence Corroboration for Multimodal Retrieval-Augmented Generation](http://arxiv.org/abs/2601.07329v2)
  来源：arXiv | 日期：2026-01-12 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has become a pivotal paradigm for Large Language Models (LLMs), yet current approaches struggle with visually rich documents by treating text and images as isolated retrieval targets....
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [PharmkGPT A KG Enhanced RAG Framework for Reliable Biomedical Question Answering in Alzheimer's and Delirium](http://arxiv.org/abs/2612.05509v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) show promise for biomedical discovery but can generate plausible yet factually incorrect outputs, limiting their use in evidence-intensive biomedical research. Here, we develop PharmkGPT, a k...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Leveraging Ecological Context in Biological Foundation Models at Scale](http://arxiv.org/abs/2612.03568v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：6.1 | 新颖度：1.75
  匹配主题：foundation_model_agent
  中文摘要：Expert species identification is informed not only by an organism's appearance but also by its geographical location and the time at which it is observed. Yet biological foundation models are trained predominantly from i...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Leveraging Spreading Activation for Improved Document Retrieval in Knowledge-Graph-Based RAG Systems](http://arxiv.org/abs/2512.15922v4)
  来源：arXiv | 日期：2025-12-17 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Despite initial successes and a variety of architectures, retrieval-augmented generation (RAG) systems still struggle to reliably retrieve and connect the multi-step evidence required for complicated reasoning tasks. Mos...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [A Neuro-Symbolic Framework for Knowledge Graph Construction from Text](http://arxiv.org/abs/2612.04731v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models have recently shown to be able to generate fluent and consistent triples from text. However, the Knowledge Graph Construction task remains challenging with an underlying ontology and knowledge graph...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Precious3GPT: multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery.](https://pubmed.ncbi.nlm.nih.gov/43131103/)
  来源：PubMed | 日期：2026-12-02 | 相关度：7.8 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：We present Precious3GPT (P3GPT), a multimodal multi-species multi-omics multi-tissue transformer for aging research and drug discovery that serves as a multi-task resource for hypothesis generation. It supports multiple ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Rethinking Retrieval-Augmented Generation for Medicine: A Large-Scale, Systematic Expert Evaluation and Practical Insights](http://arxiv.org/abs/2511.06738v2)
  来源：arXiv | 日期：2025-11-10 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) is increasingly used to provide medical large language models (LLMs) with external evidence, yet whether it reliably improves response quality and where failures arise remains unclear...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [CreatiPhage-1.6: Scaling an autoregressive DNA language model for bacteriophages](https://www.biorxiv.org/content/10.64898/2026.11.30.769980v1)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：We present CreatiPhage 1.6, a 299.06M parameter autoregressive DNA language model for bacteriophages pretrained exclusively on 918,726 viral records spanning 39.90 billion bases. Built on the stabilized training recipe o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [An expert-referenced synthetic benchmark of depression-related response scoring across 20 large language models (LLMs) using Reflect-10](https://www.medrxiv.org/content/10.64898/2026.12.01.26369359v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Open-ended questionnaires allow people to describe depression-related experiences in their own words, but the ability of large language models (LLMs) to reproduce expert judgements of these responses requires evaluation....
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Why Gaussian Diffusion Models Fail on Discrete Data and How to Prevent It?](http://arxiv.org/abs/2604.02028v3)
  来源：arXiv | 日期：2026-04-02 | 相关度：2.75 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Diffusion models have become a standard approach for generative modeling in continuous domains, yet their application to discrete data remains challenging. We investigate why Gaussian diffusion models with the DDPM solve...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Copanion: Towards a Trustworthy Autonomous Research Agent](http://arxiv.org/abs/2612.04936v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：2.1 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Autonomous research is attracting growing interest, with promising progress toward accelerating scientific discovery and AI research and development. However, current systems can stagnate in local exploration and produce...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [From capability to context: representational debt in autonomous biomedical AI agents.](https://pubmed.ncbi.nlm.nih.gov/43123917/)
  来源：PubMed | 日期：2026-12-02 | 相关度：2.05 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Autonomous biomedical artificial intelligence (AI) agents are increasingly capable of performing complex research tasks, yet conventional capability benchmarks do not establish whether their outputs remain valid across p...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Personal Visual Memory from Explicit and Implicit Evidence](http://arxiv.org/abs/2605.28806v2)
  来源：arXiv | 日期：2026-05-27 | 相关度：1.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Long-term memory is increasingly important for personalized AI agents, yet existing benchmarks and methods remain largely text-centric. Even when images are included, the user-specific information needed for later questi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Where Should the Vectors Live? Locality-Aware Retrieval for RAG on Geo-Distributed SQL](http://arxiv.org/abs/2611.38297v2)
  来源：arXiv | 日期：2026-11-27 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Enterprise retrieval-augmented generation (RAG) increasingly runs vector search inside geo-distributed SQL databases, where the corpus is fresh, transactional, and subject to data-residency rules. Where the vectors live ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Ontology-RAG: Zero-LLM-Index Subject-Document Ontologies and Receiver-Typed VirtualSet Traversal for Multi-Hop Reasoning](http://arxiv.org/abs/2612.05414v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Multi-hop retrieval-augmented generation confronts a sharp cost-accuracy dilemma: flat retrieval misses cross-document bridges, OpenIE Graph-RAG invokes tens of thousands of indexing LLM calls, parent-boosted containment...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- ["Alongside us and not against us": Scientists on How Scientific AI Agents Can be Developed Responsibly](http://arxiv.org/abs/2612.04648v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Scientists across disciplines are increasingly interested in leveraging scientific AI agents for accelerating discovery and automating research. However, approaches to AI agents' responsible (i.e., safe and ethical) deve...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Explainable Innovation Engine: Dual-Tree Agent-RAG with Methods-as-Nodes and Verifiable Write-Back](http://arxiv.org/abs/2603.09192v2)
  来源：arXiv | 日期：2026-03-10 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) improves factual grounding, yet most systems rely on flat chunk retrieval and provide limited control over multi-step synthesis. We propose an Explainable Innovation Engine that upgra...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Web-to-Table: A Comparison of RAG Pipelines for Web-based Table Completion](http://arxiv.org/abs/2612.03623v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：5.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Tables that describe entities by their attributes are a common way to collect and compare information, but the values needed to fill such tables are often spread over web pages that differ in format, recency and reliabil...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF](http://arxiv.org/abs/2605.29491v3)
  来源：arXiv | 日期：2026-05-28 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) are increasingly deployed in agentic and retrieval-augmented generation (RAG) systems, where they must execute user-specified tasks over externally provided reference text. In practice, such ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency](http://arxiv.org/abs/2612.01130v2)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) can condition language-model responses on external evidence, but its usefulness in legal settings depends on more than fluent text generation. This study benchmarks five small languag...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Can RAG-Based QA Stay Neutral? Selective Amplification of Informational Bias over Politically Framed Sources](http://arxiv.org/abs/2611.38590v2)
  来源：arXiv | 日期：2026-11-28 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Informational bias arises when media articles selectively include or emphasize facts to shape readers' interpretations. This poses risks for retrieval-augmented generation (RAG) systems: when retrieved articles present d...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction](http://arxiv.org/abs/2612.04304v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Understanding and predicting protein fitness is central to basic biology and protein design. In nature, protein fitness landscapes are probed by random mutations, genetic drift, and selection. Experimentally, deep mutati...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Exploring semantic alignment and faithfulness of small language models in retrieval-augmented generation for patient-informed hearing health questions in Brazilian Portuguese](https://www.medrxiv.org/content/10.64898/2026.12.02.26369313v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Small language models (SLMs) may offer a computationally accessible approach to providing hearing-health information, but the contribution of retrieval-augmented generation (RAG) to response quality remains unclear. This...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training](http://arxiv.org/abs/2612.03679v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduct...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Standing on the Shoulders of Giants: Bug-Aware Automated GUI Testing via Retrieval Augmentation](http://arxiv.org/abs/2612.04126v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：In software development, similar apps often encounter similar bugs due to shared functionalities and implementation methods. However, current automated GUI testing methods mainly focus on generating test scripts to cover...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generation of Cryptography Algorithms Using AI Agents](http://arxiv.org/abs/2612.05468v1)
  来源：arXiv | 日期：2026-12-03 | 相关度：2.5 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Designing a new cryptographic algorithm for a stated security requirement, such as resistance to a cryptanalytically relevant quantum computer (CRQC), is today an expert-driven and slow process. This paper introduces \em...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Bioactivity foundation model for hit identification and hit-to-lead optimization from sequence data](https://www.biorxiv.org/content/10.64898/2026.10.26.762100v2)
  来源：bioRxiv | 日期：2026-12-02 | 相关度：1.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Learning from large-scale bioactivity archives is complicated by heterogeneous assay readouts and differences in data reliability. Here we show that a model that predicts probability distributions over binding affinities...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Retrieval-Augmented Large Language Models for Automated Classification of Clinical Narratives](https://www.medrxiv.org/content/10.64898/2026.11.30.26369304v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Background: Clinical narratives recorded in the National Electronic Injury Surveillance System (NEISS) are manually coded to assign diagnosis, body part, and product classifications. Although large language models (LLMs)...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Medical Fine-tuning of Vision-Language Models Changes What They Expect but Not What They See](https://www.medrxiv.org/content/10.64898/2026.11.30.26369314v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Purpose: To determine whether medically fine-tuned vision-language models are less influenced by referral text than general-purpose models when differentiating brain abscess from glioma at MRI. Materials and Methods: In ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [AMSAgent: An End-to-End Framework for Blood-Culture Review and Antimicrobial Stewardship](http://arxiv.org/abs/2612.03028v2)
  来源：arXiv | 日期：2026-12-02 | 相关度：2.45 | 新颖度：5.25
  匹配主题：application_monitoring
  中文摘要：Review of positive blood cultures for treatment advice and antimicrobial stewardship (AMS) requires clinicians to combine microbiology findings with longitudinal patient records and clinical guidance. Existing clinical L...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [The 2026 AI drug discovery landscape: three traction archetypes and the evolution of early-stage theses.](https://pubmed.ncbi.nlm.nih.gov/43132269/)
  来源：PubMed | 日期：2026-12-03 | 相关度：2.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：The AI drug discovery (AI-DD) sector has started delivering its first clinical signals. However, progress has been uneven, with companies such as Insilico Medicine advancing into Phase III trials (rentosertib), amid othe...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Fine-tuned encoders, generative large language models and typed decisions for classifying findings in chest CT reports: paired English-Japanese internal testing and external testing on naturally written Japanese reports](https://www.medrxiv.org/content/10.64898/2026.11.18.26368388v3)
  来源：medRxiv | 日期：2026-12-03 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：PurposeTo compare fine-tuned encoders, generative large language models (LLMs) and typed decisions (per-finding yes/no questions answered with a probability) for classifying 18 findings in chest CT reports, and to identi...
  为什么值得看：medRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Scholarly Communication Should Employ World Models to Make Implicit Knowledge Explicit](http://arxiv.org/abs/2612.04593v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：This position paper argues that: "scholarly communication should transition from static PDFs to Scientific World Models (SWMs)." Recent advances in foundation models have significantly improved the ability of machine lea...
  为什么值得看：Scholarly Communication Should Employ Wo 与你的主题有弱匹配，暂时保留作低优先级跟踪。

- [ENCORE: Private Retrieval Beyond Vector Similarity](http://arxiv.org/abs/2612.03596v1)
  来源：arXiv | 日期：2026-12-02 | 相关度：0.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Information retrieval (IR) is widely used to obtain information relevant to a query, and a query reveals what its user intends to do; in retrieval-augmented generation (RAG), every user prompt becomes such a query. Priva...
  为什么值得看：ENCORE: Private Retrieval Beyond Vector  与你的主题有弱匹配，暂时保留作低优先级跟踪。
