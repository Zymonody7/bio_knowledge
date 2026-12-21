# 每日论文监控日报 (2026-12-21)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 20 篇新论文。

## 抓取状态

- arXiv：成功，命中 18 篇
- PubMed：成功，命中 14 篇
- bioRxiv：成功，命中 12 篇
- medRxiv：失败，命中 0 篇，错误：('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))

注：部分来源抓取失败时，后续整理结果可能包含缓存原始数据，不等同于这些来源当天没有新论文。

## 最值得看

### Foundation Model / Agent

- [MalusSage 1.0: a large language model for apple research](https://www.biorxiv.org/content/10.64898/2026.12.11.772858v1)
  来源：bioRxiv | 日期：2026-12-18 | 相关度：7.55 | 新颖度：6.2
  匹配主题：foundation_model_agent
  中文摘要：Advances in apple (Malus domestica) biology increasingly depend on the integration of scientific literature and heterogeneous multi-omics data, yet the application of large language models (LLMs) in apple research remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](http://arxiv.org/abs/2612.31362v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：7.5 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：The pursuit of spatial intelligence, i.e., enabling agents to perceive, represent, reason about, and act within complex environments, is a foundational pillar on the path toward Artificial General Intelligence (AGI). Fro...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [ROOTS: Reasoning Over Ontological Triples for Summarization of Entity-based Curation Activity for the Comparative Toxicogenomics Database](https://www.biorxiv.org/content/10.64898/2026.12.11.772282v1)
  来源：bioRxiv | 日期：2026-12-18 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Objective: To assist biomedical researchers and practitioners who rely on the Comparative Toxicogenomics Database (CTD) to explore specific chemicals, genes, phenotypes, and diseases for their individual use cases, triag...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Learning the Optimized Transformer Structure from Generalized Residual Constrained Training](http://arxiv.org/abs/2612.30579v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) are conventionally trained with a fixed, dense architecture, forcing the entire model to be optimized throughout training despite substantial structural redundancy. Post-training pruning stre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Flock: A Negative-Enriched Protein-Protein Interaction Dataset](https://www.biorxiv.org/content/10.64898/2026.09.30.755672v2)
  来源：bioRxiv | 日期：2026-12-18 | 相关度：6.45 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Protein-protein interactions (PPIs) govern fundamental biological processes and are central to therapeutic discovery, yet computational prediction methods remain severely limited by a lack of high-quality negative data (...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Retrieval-Augmented Modular Prompt Tuning for Low-Resource Data-to-Text Generation](http://arxiv.org/abs/2612.30538v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Data-to-text (D2T) generation describes the task of verbalizing data, often given as attribute-value pairs. While this task is relevant for many different data domains beyond the traditionally well-explored tasks of weat...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [NPO: Noise-Space Reward Alignment for Few-Step Generative Models](http://arxiv.org/abs/2610.21125v3)
  来源：arXiv | 日期：2026-10-15 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Few-step generative models produce high-quality samples in one or a few evaluations. However, steering them toward desired properties remains difficult, especially when only black-box reward evaluations are available. Wh...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [SynForge: Agentic AI-assisted Secured High-Level Synthesis for Integrated Circuits](http://arxiv.org/abs/2612.30548v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：AI-driven chip design is reshaping electronic design automation (EDA). As Moores Law slows and 3D stacking and chiplet architectures gain traction, AI-enabled toolchains are expected to automate more of the design flow, ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [State-Space, Attention or Hybrid? PRIMA: A Family of Foundation Models for Protein-Protein Interactions](http://arxiv.org/abs/2612.31051v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：5.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Protein-protein interactions (PPIs) govern essential biological processes, yet most protein language models (PLMs) are transformers trained on single sequences. Our goal is to encode the semantics of the interaction: we ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [DeepQuest: From Knowledge Gaps to Scientific Discovery in Alzheimer's Disease](http://arxiv.org/abs/2611.26343v3)
  来源：arXiv | 日期：2026-11-19 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Automating experiments does not necessarily advance scientific understanding. Research agents must identify meaningful knowledge gaps, determine what available data can resolve, and assess whether their findings advance ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Training-Free Speedup for Retrieval-Augmented Generation with Staged Parallel Speculation](http://arxiv.org/abs/2612.30830v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：5.45 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) leverages external knowledge bases to enhance the quality of answers produced by large language models (LLMs). However, retrieving relevant documents from large-scale databases can be...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Agentic Proofreading for Live-Cell Microscopy Tracking](http://arxiv.org/abs/2612.30657v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：4.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Live-cell tracking in time-lapse microscopy is an essential task in modern biomedicine for studying cell migration, proliferation, and lineage dynamics. Yet mainstream analysis software still relies predominantly on a tw...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 其他

- [Retrieval-Augmented Generation in the Agentic Era: Tradition, Present, and Prospect](http://arxiv.org/abs/2611.30181v2)
  来源：arXiv | 日期：2026-11-23 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) couples frozen language models with external, updatable knowledge, so that generation is grounded in retrieved evidence rather than in parametric memory alone. This work maps RAG in t...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

## 低优先级

### Foundation Model / Agent

- [AMORA: a controlled AI agent for traceable multi-omics analysis](https://www.biorxiv.org/content/10.64898/2026.11.29.770075v2)
  来源：bioRxiv | 日期：2026-12-18 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Biomedical applications of natural-language agents require accuracy, reproducibility and traceability. We present the Agent-Mediated Omics Research and Analysis tool (AMORA), a desktop platform integrating controlled age...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MOFAgent: A Knowledge-Enhanced Self-Evolving Agent for Accelerated Discovery of Metal--Organic Frameworks](http://arxiv.org/abs/2612.30384v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Metal--organic frameworks (MOFs) have demonstrated strong performance in gas adsorption, storage, and separation. However, their modular construction from diverse metal nodes, organic linkers, and framework topologies gi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [MVP-DBP: Integrating multi-view protein language models for DNA-binding protein identification.](https://pubmed.ncbi.nlm.nih.gov/43211950/)
  来源：PubMed | 日期：2026-12-18 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：The identification of DNA-binding proteins (DBPs) is essential for elucidating the structure-function relationships of biological macromolecules and understanding gene regulation. Experimental identification approaches a...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Porphyromonas gingivalis GroEL Impairs Salivary Gland Organoid Differentiation and Exacerbates Radiation-Induced Gland Dysfunction in Mice.](https://pubmed.ncbi.nlm.nih.gov/43211109/)
  来源：PubMed | 日期：2026-12-18 | 相关度：5.0 | 新颖度：0.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Head and neck radiotherapy frequently causes irreversible salivary gland hypofunction and xerostomia, leading to rampant caries, periodontal breakdown, and compromised oral health-related quality of life. Periodontitis i...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [CLAREX: Collaborative Legal Agent Retrieval via term Expansion and query reformulation over graph-based eXperiential memory](http://arxiv.org/abs/2612.25402v2)
  来源：arXiv | 日期：2026-12-15 | 相关度：2.05 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Legal article retrieval remains challenging because users often describe legal problems using informal and context-dependent language, whereas legal statutes rely on formal and abstract terminology. Existing retrieval ap...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Scaling agentic discovery reveals anomalous biological phenomena](https://www.biorxiv.org/content/10.64898/2026.12.17.774882v1)
  来源：bioRxiv | 日期：2026-12-18 | 相关度：1.7 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Public biological datasets are a valuable resource for discovery, but their growth has outpaced the expert judgment needed to interpret them. Here, we show that AI agents can exercise this judgment to uncover new biology...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 其他

- [Uninterrupted Retrievals: Depleting Resources in Retrieval-Augmented Generation](http://arxiv.org/abs/2612.30341v1)
  来源：arXiv | 日期：2026-12-18 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Iterative retrieval-augmented generation (RAG) powers modern Web services including search engines and AI-driven platforms that operate over Web-scale corpora, incurring costs for both token generation and retrieval oper...
  为什么值得看：Uninterrupted Retrievals: Depleting Reso 与你的主题有弱匹配，暂时保留作低优先级跟踪。
