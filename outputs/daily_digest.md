# 每日论文监控日报 (2026-12-01)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 57 篇新论文。

## 抓取状态

- arXiv：成功，命中 31 篇
- PubMed：成功，命中 200 篇
- bioRxiv：成功，命中 22 篇
- medRxiv：成功，命中 5 篇

## 最值得看

今天这一档没有命中论文。

## 可追踪

### Foundation Model / Agent

- [LUNA-FM: a subword foundation model for long non-coding RNAs for functional inference.](https://pubmed.ncbi.nlm.nih.gov/43023405/)
  来源：PubMed | 日期：2026-12-01 | 相关度：7.55 | 新颖度：2.62
  匹配主题：foundation_model_agent
  中文摘要：RNA foundation models (FMs) have shown promise for RNA identification and functional annotation. However, many use single-nucleotide tokenization, which produces long input sequences and can increase computational costs ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Automating postmarketing pharmacovigilance with large language model agents](https://www.medrxiv.org/content/10.64898/2026.11.10.26367711v2)
  来源：medRxiv | 日期：2026-11-28 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Postmarketing pharmacovigilance relies on spontaneous adverse event reporting and labor-intensive observational studies, which suffer from underreporting and delayed risk detection. Large language model (LLM) agents coul...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Small but Specialized: A Domain-Adapted Retrieval-Augmented LLM Outperforms Frontier Generalists in Pediatric and Adolescent Gynecology](https://www.medrxiv.org/content/10.64898/2026.07.22.26358688v2)
  来源：medRxiv | 日期：2026-11-30 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：小儿和青少年妇科学（PAG）对临床指导的准确性要求极高，但通用大模型（LLM）往往缺乏可靠的领域知识。本研究开发了领域专用模型 PAG-Health-LLM，旨在评估小型专用模型是否能超越大型通用模型。研究者利用医学教科书语料库，通过 QLoRA 技术对 Mistral 7B Instruct 进行微调，并结合检索增强生成（RAG）层（采用 BGE 嵌入和 FAISS 向量库）。在 182 个留出问题的测试中，PAG-Health-LL...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Multi-Agent System for Orchestrating Retrieval and Multimodal Reasoning in Cloud Environments](http://arxiv.org/abs/2611.39755v1)
  来源：arXiv | 日期：2026-11-29 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Intelligent reasoning services in cloud environments increasingly support knowledge-intensive tasks such as multimodal generation and fact-checking. While large language models have greatly improved individual reasoning ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SieveVL: A Sub-Billion Dual-Granularity Evidence Reranker and Localizer for Multimodal Retrieval-Augmented Generation](http://arxiv.org/abs/2611.40413v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.8 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Multimodal retrieval-augmented generation (MRAG) degrades when coarse retrievers pass visually similar distractors, redundant pages, and unpruned forms to strong readers. Existing 2B-8B rerankers perform coarse ordering ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Understanding chemotaxis through AI-guided equation discovery from quantitative experimental data](https://www.biorxiv.org/content/10.64898/2026.11.27.769733v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：6.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Chemotactic cells can read attractant gradients of varying steepness against background concentrations that vary by several orders of magnitude, but we lack a quantitative model that accurately predicts chemotactic effic...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Enhancing sLLM Translation for the Construction Domain via Fine-tuning and Retrieval-Augmented Generation](http://arxiv.org/abs/2611.40458v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Communication barriers between site managers and a growing foreign workforce are a serious safety risk on construction sites. General-purpose translation applications misread construction-specific terminology, including ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [FACET: Criterion-level face-validity of 32,535 mouse genotypes across five DSM-5-TR psychiatric disorders](https://www.biorxiv.org/content/10.64898/2026.11.21.768352v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：A mouse is typically declared a model of a psychiatric disorder from a few behavioral tests, while a diagnosis requires several criteria together, so a models scope of inference is seldom stated. FACET makes that scope e...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [PRISM: A Personalized Dual-Memory Self-Evolving Framework](http://arxiv.org/abs/2611.41123v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Large language model (LLM)-based agents increasingly rely on external memory to support long-horizon, user-centric interactions. However, most existing memory frameworks treat memory as a static store-and-retrieve compon...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ScenePilot: Grow-and-Repair Policy for Text-Driven 3D Indoor Scene Generation](http://arxiv.org/abs/2608.30307v2)
  来源：arXiv | 日期：2026-08-31 | 相关度：6.1 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Text-driven 3D indoor scene generation has advanced from dataset-bound layout modeling to open-vocabulary synthesis with large language and vision-language models. Yet existing methods remain limited: one-pass generators...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications](http://arxiv.org/abs/2611.41210v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.1 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Evaluation of Large Language Models for Clinical Decision Support in Emergency Medicine: A study of contextual awareness, safety, and accuracy in Tanzania](https://www.medrxiv.org/content/10.64898/2026.11.29.26368995v1)
  来源：medRxiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) could support clinical decision making in emergency care, where decisions are time-critical and errors costly. They may be most valuable in low and middle income countries, where specialist e...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Beyond Static GUI Agent: Evolving LLM-based GUI Testing via Dynamic Memory](http://arxiv.org/abs/2611.41444v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：The development of Large Language Models (LLMs) enables LLM-based GUI testing to interact with graphical user interfaces by understanding GUI screenshots and generating actions, which are widely applied in industry and a...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [DNA augmentations for semi-supervised learning in genomic sequence classification.](https://pubmed.ncbi.nlm.nih.gov/42898793/)
  来源：PubMed | 日期：2026-12-01 | 相关度：6.75 | 新颖度：1.87
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Semi-supervised learning (SSL) is a natural fit for genomics, where unlabeled sequences are abundant but high-quality labels are scarce due to costly curation. However, most SSL pipelines rely on generic perturbations th...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Protein-level representations outperform nucleotide foundation models for virulence-factor classification in an organism-level holdout benchmark.](https://pubmed.ncbi.nlm.nih.gov/42617349/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.9 | 新颖度：7.87
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Biosecurity screening of synthetic DNA relies on sequence-homology tools such as BLAST, motivating interest in learned, reference-database-free classifiers as a complement. We present, to our knowledge, the first benchma...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Certified Adaptive Refresh: Anytime-Valid Monitoring for Federated Conformal RAG](http://arxiv.org/abs/2605.29139v3)
  来源：arXiv | 日期：2026-05-27 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Question-answering services built on retrieval-augmented generation (RAG), in which a language model answers from retrieved documents, are inspected continuously and upgraded repeatedly, so their reliability guarantee mu...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Deep generative models in biological sequence and structure analysis and design.](https://pubmed.ncbi.nlm.nih.gov/42716354/)
  来源：PubMed | 日期：2026-12-01 | 相关度：8.5 | 新颖度：1.87
  匹配主题：foundation_model_agent
  中文摘要：Deep generative models have transformed biological sequence modeling from predictive analysis toward increasingly controllable design. Early biological applications of Variational Autoencoders (VAEs) and Generative Adver...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [FAIRP: Fidelity-Aware Image-Only Retrieval Poisoning in Multimodal RAG](http://arxiv.org/abs/2611.39866v1)
  来源：arXiv | 日期：2026-11-29 | 相关度：7.5 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Existing knowledge base (KB) poisoning attacks on multimodal retrieval-augmented generation (RAG) typically rely on attacker-crafted misleading text or images designed around predefined outputs. We propose FAIRP (Fidelit...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models](http://arxiv.org/abs/2611.40569v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：7.1 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Masked language modeling (MLM) has transformed biological sequence modeling by learning conditional token distributions. However, continuous biological measurements are often modeled through pointwise regression or numer...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [General-purpose LLMs outperform single-cell language models at cell type annotation when expected types are known](https://www.biorxiv.org/content/10.64898/2026.11.27.769702v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Cell type annotation is the first interpretive step in almost every single-cell RNA sequencing study. General-purpose large language models (LLMs) can assign cell type labels to single cells in a zero-shot setting, witho...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [MASLD-Bench evaluating language models on liver omics and fibrosis endpoints](https://www.biorxiv.org/content/10.64898/2026.11.20.768002v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Language models may provide an interface to molecular measurements, but their ability to predict fibrosis remains uncertain. MASLD-Bench retrospectively evaluates archived model outputs from fixed liver-omics datasets. W...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Investigating the Effects of Coding Variants on Protein Subcellular Localization in Autism Spectrum Disorder](https://www.biorxiv.org/content/10.64898/2026.11.26.769325v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Though many genetic variants have been associated with autism spectrum disorder (ASD), the functional effects of many of these variants remain poorly understood. Protein mislocalization, in which proteins fail to reach t...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Mechanistically Understanding How a Biological Language Model Predicts Beneficial Mutations](https://www.biorxiv.org/content/10.64898/2026.11.28.767953v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Language models have shown impressive results when applied to biological tasks. Concurrently, recent advancements in interpretability have produced methods that enable the computation of language models to be understood ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Byzantine-Robust Federated RAG via Aligned Calibration and Fixed-Membership Conformal Prediction](http://arxiv.org/abs/2609.33037v3)
  来源：arXiv | 日期：2026-09-27 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) lets language models consult relevant documents. Many valuable collections, such as medical records, cannot be pooled because of privacy rules or ownership. Federated RAG leaves each ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Multiple instance visual bottlenecking for colonoscopy image-sequence vision-language diagnosis](https://www.medrxiv.org/content/10.64898/2026.11.29.26369229v1)
  来源：medRxiv | 日期：2026-11-30 | 相关度：6.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Background: Colonoscopy examinations produce image sequences with substantial redundant visual information, which can challenge sequence-level diagnosis and structured report generation. A visual selection step before la...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision medicine in pediatric growth disorders: Integrating clinical phenotype, genetics, IGF-1 biology and artificial intelligence: A systematic scoping review of PubMed-indexed literature (2000-2026).](https://pubmed.ncbi.nlm.nih.gov/42628320/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：6.37
  匹配主题：foundation_model_agent
  中文摘要：ecombinant human growth hormone (rhGH) has been used for four decades under a largely population-based dosing paradigm, yet growth response varies substantially among children with apparently similar auxological phenotyp...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics](http://arxiv.org/abs/2611.41288v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Objective: To build a traceable multi-agent platform for breast-cancer liquid-biopsy research that supports biomarker discovery, evidence-grounded interpretation, controlled execution, and measured self-improvement of it...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Language Model Exploration and Survival Behavior Under Offline Replay of Organoid Neural Signals: A Paired Controlled Study Using Matched Seeds](https://www.biorxiv.org/content/10.64898/2026.11.26.769443v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：We tested whether replaying organoid signals recorded with a microelectrode array changes how a language model explores and survives in a game. In two trials on chip 22021, each group used its assigned readout during bot...
  为什么值得看：bioRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Reranker Helps, but Not Enough: Towards Strong Poisoning Attacks Against Retrieval-Augmented Generation](http://arxiv.org/abs/2611.41116v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) augments large language models with external knowledge, which in turn exposes their retrieval corpora to data poisoning risks. However, existing poisoning attacks exhibit limited effe...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

## 低优先级

### Foundation Model / Agent

- [Distill-Mol: Learning unified molecular representations via cross-modal fusion and hierarchical geometric distillation](https://www.biorxiv.org/content/10.64898/2026.11.17.767226v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：6.1 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Molecular representation learning aims to link molecular structures to downstream tasks in drug discovery and materials design. Molecules contain multi-level information, including semantic, topological, and geometric fe...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [OncoVarAgent: An Autonomous Research Agent for Discovering Potential Therapeutic Strategies for Somatic Cancer Variants Lacking Established Guidance](https://www.biorxiv.org/content/10.64898/2026.11.24.769026v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：3.1 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：BackgroundVariant interpretation remains a major challenge in precision oncology, particularly for somatic cancer variants that lack established standard-of-care therapeutic guidance. However, relevant evidence is often ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [PhyloRender: an interactive and agent-ready package for reproducible phylogenetic visualization](https://www.biorxiv.org/content/10.64898/2026.11.25.769218v1)
  来源：bioRxiv | 日期：2026-11-28 | 相关度：2.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Publication-quality phylogenetic figures are central to evolutionary biology and phylogenomics. Scientific workflows are now entering the AI agent era, where AI agents already automate many routine analytical and plottin...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](http://arxiv.org/abs/2611.40962v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：2.1 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Research ideation is a pivotal first step toward autonomous scientific discovery. Human researchers often identify important problems in accumulated literature knowledge and connect insights within or across fields to pr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Auditing Escalation Reliability in Healthcare LLM Agents: A Perturbation-Controlled Benchmark of Workflow-State Failures](http://arxiv.org/abs/2610.21270v3)
  来源：arXiv | 日期：2026-10-15 | 相关度：1.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Trustworthy biomedical AI requires reliable action selection when evidence is missing, stale, conflicting, or late, not only accurate answers on static inputs. We instantiate an episode-level evaluation protocol as 400 s...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search](http://arxiv.org/abs/2611.40712v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：1.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Recent advances in multimodal retrieval-augmented generation (RAG) have increased the demand for efficient out-of-distribution (OOD) vector search, in which query and base vectors follow different distributions. Mainstre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adaptive Temporal Retrieval for Time-Sensitive Question Answering](http://arxiv.org/abs/2611.39979v1)
  来源：arXiv | 日期：2026-11-29 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Answers to many questions change over time, yet standard retrieval-augmented generation (RAG) ranks passages by semantic similarity alone and makes no explicit decision about whether to retrieve or which dates the eviden...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection](http://arxiv.org/abs/2611.41367v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Retrieval-Augmented Generation (RAG) systems retrieve document chunks by semantic similarity alone, with no mechanism to detect when retrieved chunks contradict each other. We extend a conventional PDF-based RAG system w...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [RIBOSPAN: A Long-Context RNA Foundation Model for Versatile RNA Modeling](http://arxiv.org/abs/2608.22849v4)
  来源：arXiv | 日期：2026-08-24 | 相关度：0.7 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Full-length RNAs, particularly messenger RNAs, often exceed the context lengths used to pretrain existing RNA foundation models, limiting complete-transcript modeling at single-nucleotide resolution. We present RIBOSPAN,...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Schemas That Hold: Verified Agentic Ingestion of Heterogeneous Scientific Tables into Relational Databases](http://arxiv.org/abs/2611.11045v2)
  来源：arXiv | 日期：2026-11-08 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Public scientific datasets rarely arrive analysis-ready: they come as folders of matrices, tables, and per-cohort files whose keys and encodings differ. A coding agent can load them, but the database it builds may corrup...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Playing ZendoWorld: Challenging AI Agents on Active Visual Concept Induction](http://arxiv.org/abs/2607.08233v2)
  来源：arXiv | 日期：2026-07-09 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：A central challenge in building intelligent systems is enabling agents to jointly perceive complex inputs, form hypotheses about hidden patterns, and design informative experiments to test them. To study this problem, we...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Agentic Hybrid RAG for Evidence-Grounded Muon Collider Analysis](http://arxiv.org/abs/2606.10381v3)
  来源：arXiv | 日期：2026-06-09 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Muon collider research spans accelerator physics, detector instrumentation, and high-energy phenomenology, with relevant evidence scattered across a rapidly expanding and heterogeneous body of scientific literature. As h...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Educational approaches to enhance genomics competencies among health sciences students: A scoping review with implications for nursing education.](https://pubmed.ncbi.nlm.nih.gov/42520658/)
  来源：PubMed | 日期：2026-12-01 | 相关度：2.4 | 新颖度：6.62
  匹配主题：未命中具体主题
  中文摘要：Genomics is increasingly recognized as essential for precision health, yet its integration into undergraduate nursing and other health sciences curricula remains limited. Persistent gaps in genomics literacy and confiden...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Predicting risk of ischemic stroke: A transformer model using genomic data.](https://pubmed.ncbi.nlm.nih.gov/42753319/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：6.87
  匹配主题：未命中具体主题
  中文摘要：Ischemic stroke is a leading cause of mortality and long-term disability worldwide. Genetic factors contribute to IS susceptibility, yet conventional polygenic risk score approaches are primarily based on additive effect...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [AnnoNet-TCMs: An annotation network-driven discovery of novel active compounds and mechanisms in traditional Chinese medicine.](https://pubmed.ncbi.nlm.nih.gov/41946391/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：6.37
  匹配主题：未命中具体主题
  中文摘要：Understanding the mechanistic basis of Traditional Chinese Medicines (TCMs) remains challenging due to its multi-component, multi-target nature and the lack of systematic interpretability in current analytical frameworks...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Do single-cell foundation models need 512 dimensions for one number?](http://arxiv.org/abs/2611.40040v1)
  来源：arXiv | 日期：2026-11-29 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Single-cell foundation models represent counts through high-dimensional value embeddings or ranked feature tokens. We asked how many dimensions counts need and what the network computes. In a controlled Transformer, a fo...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Brain network-based stratification of mental health disorders: design and cohort description of the STRATIFY and ESTRA studies.](https://pubmed.ncbi.nlm.nih.gov/42486943/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：1.87
  匹配主题：未命中具体主题
  中文摘要：STRATIFY（基于脑网络的强化相关障碍分层）和 ESTRA（进食障碍分层）研究旨在建立一个基于机制的精神疾病分层框架。本研究描述了其设计、方法及队列特征。两项研究共同调查了大脑结构与功能的网络属性，以及源自血液的基因组学、表观基因组学和蛋白质组学生物标志物，如何与跨越重度抑郁症、酒精使用障碍、精神病和进食障碍的强化相关行为产生关联。核心目标是识别能够预测疾病发作、症状演变和功能结果的判别性多模态特征，以支持精准干预。研究共招募了 6...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [PAct: Part-Decomposed Single-View Articulated Object Generation](http://arxiv.org/abs/2602.14965v2)
  来源：arXiv | 日期：2026-02-16 | 相关度：1.4 | 新颖度：5.5
  匹配主题：未命中具体主题
  中文摘要：Articulated objects are central to interactive 3D applications, including embodied AI, robotics, and VR/AR, where functional part decomposition and kinematic motion are essential. Yet producing high-fidelity articulated ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [A Multi-Layer Reference-Free Completeness Framework for Retrieval Tuning in ESG KPI Extraction](http://arxiv.org/abs/2611.41053v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) systems for ESG KPI extraction depend strongly on retrieval settings such as chunk size and retrieval depth, but selecting these settings is difficult when ground-truth answers are un...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Ledger: Learned Budget Allocation For Approximate Nearest Neighbor Search](http://arxiv.org/abs/2611.41192v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Approximate nearest neighbor (ANN) search is increasingly used to power retrieval-augmented generation (a.k.a. RAG) pipelines, which are used to ground LLMs in external data. To keep retrieval accurate, existing methods ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Advances in influenza A and B virus detection: molecular diagnostics, biosensors, and point-of-care applications.](https://pubmed.ncbi.nlm.nih.gov/42892439/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：1.87
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent, application_monitoring
  中文摘要：Influenza A and B viruses remain major causes of seasonal epidemics and continue to pose substantial challenges for rapid clinical diagnosis and public-health surveillance. Conventional methods, including viral culture, ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision Endodontics-Advancing Towards Omics-Guided Personalisation: A Narrative Review.](https://pubmed.ncbi.nlm.nih.gov/42543866/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.45 | 新颖度：1.37
  匹配主题：pathogenomics, application_monitoring
  中文摘要：To critically evaluate the emerging contribution of genomics, transcriptomics, proteomics, metabolomics and microbiomics to the development of precision endodontics, and to examine the opportunities and translational cha...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Machine learning-enabled wastewater-based surveillance for emerging pathogen detection and monitoring: current applications, challenges, and future prospects.](https://pubmed.ncbi.nlm.nih.gov/42704107/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.0 | 新颖度：1.37
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Wastewater-based surveillance (WBS) has become an important public-health tool for tracking community-level circulation of emerging and re-emerging pathogens, but wastewater measurements are not directly interpretable pu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial Intelligence in Prediction and Diagnosis of Fetal Growth Restriction: A Systematic Review.](https://pubmed.ncbi.nlm.nih.gov/42862457/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.75 | 新颖度：1.62
  匹配主题：foundation_model_agent
  中文摘要：This systematic review evaluates evidence on artificial intelligence (AI) and machine learning (ML) models for prediction and diagnosis of fetal growth restriction (FGR). The authors searched PubMed, Scopus, Embase, Web ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Metagenomic-driven predictive biosafety and contamination traceability in stem cell manufacturing: Translating outbreak genomics into regenerative medicine.](https://pubmed.ncbi.nlm.nih.gov/42756829/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.45 | 新颖度：6.37
  匹配主题：pathogenomics, application_monitoring
  中文摘要：Stem cell manufacturing and regenerative medicine laboratories are highly vulnerable to microbial contamination due to complex processing workflows, extensive manipulation, prolonged culture conditions, and continuous en...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [The Next Frontier in Quantitative Co-clinical Imaging to Advance Functional Precision Oncology.](https://pubmed.ncbi.nlm.nih.gov/42776062/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.05 | 新颖度：6.37
  匹配主题：foundation_model_agent
  中文摘要：Precision oncology seeks to transform cancer treatment into one tailored for individual patients. Genomic alterations have been the dominant drivers of patient-specific therapeutic strategies. Although genomic insights c...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Integration of mass spectrometry technology and clinical medical research: exploration and application of microbial volatile organic compounds as diagnostic biomarkers.](https://pubmed.ncbi.nlm.nih.gov/43116682/)
  来源：PubMed | 日期：2026-12-01 | 相关度：2.7 | 新颖度：6.37
  匹配主题：pathogenomics
  中文摘要：Microbial volatile organic compounds (mVOCs) are characteristic small-molecule metabolites released during microbial metabolism, carrying the metabolic fingerprint of microorganisms. They can penetrate biological barrier...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial intelligence in pediatric medical genetics and genomics.](https://pubmed.ncbi.nlm.nih.gov/42516066/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：1.37
  匹配主题：未命中具体主题
  中文摘要：Artificial intelligence (AI) is being rapidly but unevenly integrated into many aspects of medicine as well as society more broadly. This review focuses on recent developments in AI through the lens of how it is affectin...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
