# 每日论文监控日报 (2026-12-02)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 74 篇新论文。

## 抓取状态

- arXiv：成功，命中 51 篇
- PubMed：成功，命中 200 篇
- bioRxiv：成功，命中 22 篇
- medRxiv：成功，命中 9 篇

## 最值得看

### Foundation Model / Agent

- [TerminalWorld Multimodal: Agentic Terminal Use Is Visual](http://arxiv.org/abs/2612.00173v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：8.5 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Terminals play a central role in computer use, yet they have been largely overlooked by existing multimodal research. One might assume that terminal interaction is simply a textual sequence-to-sequence problem, naturally...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Disease-Gene Association Prediction via Biologically Informed Multimodal Heterogeneous Graph.](https://pubmed.ncbi.nlm.nih.gov/43117876/)
  来源：PubMed | 日期：2026-12-01 | 相关度：8.5 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Identifying disease-gene associations is significant for understanding disease mechanisms and enabling precision therapeutics. However, most graph-based approaches rely on a single data modality, such as interaction netw...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Artificial intelligence based multi agent multimodal large language model decision support with intra-patient retrieval for patient-level colonoscopy interpretation: a retrospective two-centre evaluation](https://www.medrxiv.org/content/10.64898/2026.11.30.26369325v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：7.9 | 新颖度：6.42
  匹配主题：foundation_model_agent
  中文摘要：Objective: Patient-level colonoscopy interpretation requires integrating many endoscopic images, pathology-oriented evidence, and treatment-support considerations, yet long image sets are heterogeneous and difficult to g...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large Language Models as Preprocessing Optimisers in Clinical Spectroscopy](https://www.biorxiv.org/content/10.64898/2026.11.19.765453v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：7.55 | 新颖度：7.0
  匹配主题：foundation_model_agent
  中文摘要：AO_SCPLOWBSTRACTC_SCPLOWClinical spectroscopy has emerged as a powerful tool across biomedical research, with applications spanning from disease diagnosis and screening, to biomarker detection, therapeutic monitoring and...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [A self-evolving agentic AI system for spatial multi-omics analysis](https://www.biorxiv.org/content/10.64898/2026.11.28.769826v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：7.55 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Agentic AI systems have shown promising capability in bioinformatics and genomics analysis, however, their capacity is limited to automating standard pipelines for well-established assays and tasks. Genomics assay techno...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Large Language Model Agents for Evidence Based Genetic Disease Severity Classification](http://arxiv.org/abs/2609.19569v4)
  来源：arXiv | 日期：2026-09-17 | 相关度：7.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Classifying the severity of genetic conditions is subjective and slow, and screening panels vary widely in gene content. We built an artificial intelligence agent that retrieves PubMed abstracts, applies the severity tie...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### Foundation Model / Agent

- [LUNA-FM: a subword foundation model for long non-coding RNAs for functional inference.](https://pubmed.ncbi.nlm.nih.gov/43023405/)
  来源：PubMed | 日期：2026-12-01 | 相关度：7.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：RNA foundation models (FMs) have shown promise for RNA identification and functional annotation. However, many use single-nucleotide tokenization, which produces long input sequences and can increase computational costs ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Small but Specialized: A Domain-Adapted Retrieval-Augmented LLM Outperforms Frontier Generalists in Pediatric and Adolescent Gynecology](https://www.medrxiv.org/content/10.64898/2026.07.22.26358688v2)
  来源：medRxiv | 日期：2026-11-30 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：小儿和青少年妇科学（PAG）对临床指导的准确性要求极高，但通用大模型（LLM）往往缺乏可靠的领域知识。本研究开发了领域专用模型 PAG-Health-LLM，旨在评估小型专用模型是否能超越大型通用模型。研究者利用医学教科书语料库，通过 QLoRA 技术对 Mistral 7B Instruct 进行微调，并结合检索增强生成（RAG）层（采用 BGE 嵌入和 FAISS 向量库）。在 182 个留出问题的测试中，PAG-Health-LL...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [What and Where: Side-Decoupled Language-Image Pre-Training](http://arxiv.org/abs/2612.02243v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：6.8 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Multimodal large language models (MLLMs) predominantly rely on CLIP-style vision encoders trained with image-text contrastive learning, leading to a limitation when MLLMs are deployed in the physical world. Recent works ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Retrieval-Augmented Large Language Model Decision-Making for Autonomous Driving Guided by Chinese Philosophical Wisdom](http://arxiv.org/abs/2610.03948v4)
  来源：arXiv | 日期：2026-10-02 | 相关度：6.55 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Autonomous driving decision systems must balance safety, efficiency, and social norms in complex traffic interactions. Philosophical and ethical considerations have received limited attention in existing autonomous drivi...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Understanding chemotaxis through AI-guided equation discovery from quantitative experimental data](https://www.biorxiv.org/content/10.64898/2026.11.27.769733v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：6.55 | 新颖度：1.5
  匹配主题：foundation_model_agent
  中文摘要：Chemotactic cells can read attractant gradients of varying steepness against background concentrations that vary by several orders of magnitude, but we lack a quantitative model that accurately predicts chemotactic effic...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [GLIMPSE: Grounding LLM Agents In Live Map Services through Probing, Sampling, and Execution](http://arxiv.org/abs/2612.00323v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.15 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Public map services change over time, and their catalog descriptions often omit the field names and values needed to answer a spatial question. We present GLIMPSE, a system in which large language model agents search a c...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SPAR: Sparse-space Poisoning Attack on Retrieval-Augmented Generation Systems](http://arxiv.org/abs/2612.00859v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) mitigates large language model hallucinations and provides up-to-date and domain-specific knowledge by retrieving facts from external databases, but this architecture introduces a sev...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [MEDSWE-BENCH: A Benchmark for Biomedical Software Engineering Agents](http://arxiv.org/abs/2612.01540v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Subtle bugs in biomedical software can silently invalidate scientific and clinical conclusions without triggering runtime failures. Existing benchmarks miss this failure mode: PR-mined coding benchmarks suffer from pretr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [How to Guide Relation-Free Graphs? Coverage-Aware Graph Retrieval-Augmented Generation via Syntax-Constrained Propagation](http://arxiv.org/abs/2612.01979v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：6.5
  匹配主题：foundation_model_agent
  中文摘要：Relation-free graph-based retrieval-augmented generation avoids complex relationship extraction and is crucial for improving large language model performance. However, while existing methods reduce offline indexing costs...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Mitigating Knowledge Conflicts in Retrieval-Augmented Generation via Inference-Time Representation Editing](http://arxiv.org/abs/2612.01132v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：6.0
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) has been widely adopted to enable Large Language Models (LLMs) to ground their responses in external knowledge sources. Nonetheless, recent studies show that conflicts between the ret...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Fin-RSI: A Unified Library of Financial Skills, Checks, and Self-Improvement for LLM Agents](http://arxiv.org/abs/2611.29716v2)
  来源：arXiv | 日期：2026-11-22 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：As large language models (LLMs) become more capable, financial agents need tools they can readily discover and use. Yet financial software is fragmented across libraries with different interfaces and conventions, making ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Analyzing and Clarifying Software Change Intentions via Project Asset Dependency Mining](http://arxiv.org/abs/2612.02053v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Software changes are often initiated by Software Change Intentions (SCIs), expressed as brief natural-language statements. Developers must clarify these intentions by consulting project documents to recover the implement...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [DNA augmentations for semi-supervised learning in genomic sequence classification.](https://pubmed.ncbi.nlm.nih.gov/42898793/)
  来源：PubMed | 日期：2026-12-01 | 相关度：6.75 | 新颖度：0.75
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Semi-supervised learning (SSL) is a natural fit for genomics, where unlabeled sequences are abundant but high-quality labels are scarce due to costly curation. However, most SSL pipelines rely on generic perturbations th...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [The Curse of Helpfulness: Inverse Scaling Law in Robustness to Distractor Instructions via DistractionIF](http://arxiv.org/abs/2605.29491v2)
  来源：arXiv | 日期：2026-05-28 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Large Language Models (LLMs) are increasingly deployed in agentic and retrieval-augmented generation (RAG) systems, where they must execute user-specified tasks over externally provided reference text. In practice, such ...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Tree-Constrained Adaptive Coverage Search for Knowledge Extraction Attacks against Retrieval-Augmented Generation](http://arxiv.org/abs/2612.00801v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) enhances the reliability of large language models by grounding their outputs in external knowledge bases. However, the same retrieval interface can be exploited by knowledge extractio...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Benchmarking Small Language Models for Legal Retrieval-Augmented Generation: Structural Validity, Citation Compliance, and Inference Efficiency](http://arxiv.org/abs/2612.01130v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-augmented generation (RAG) can condition language-model responses on external evidence, but its usefulness in legal settings depends on more than fluent text generation. This study benchmarks five small languag...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Deep generative models in biological sequence and structure analysis and design.](https://pubmed.ncbi.nlm.nih.gov/42716354/)
  来源：PubMed | 日期：2026-12-01 | 相关度：8.5 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Deep generative models have transformed biological sequence modeling from predictive analysis toward increasingly controllable design. Early biological applications of Variational Autoencoders (VAEs) and Generative Adver...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Probabilistic Output-Space Multimodal Alignment for Biological Foundation Models](http://arxiv.org/abs/2611.40569v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：7.1 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Masked language modeling (MLM) has transformed biological sequence modeling by learning conditional token distributions. However, continuous biological measurements are often modeled through pointwise regression or numer...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [General-purpose LLMs outperform single-cell language models at cell type annotation when expected types are known](https://www.biorxiv.org/content/10.64898/2026.11.27.769702v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Cell type annotation is the first interpretive step in almost every single-cell RNA sequencing study. General-purpose large language models (LLMs) can assign cell type labels to single cells in a zero-shot setting, witho...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [SIMBA: Sequence based prediction of protein binding affinity and mutation effects via interface memory](https://www.biorxiv.org/content/10.64898/2026.11.27.769658v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Predicting protein-protein binding affinity from sequence information alone remains a significant challenge for large-scale affinity screening. While structure-based approaches generally achieve high accuracy, they are o...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Generative AI for Visualizing Highway Construction Hazards Through Synthetic Images and Temporal Sequences](http://arxiv.org/abs/2605.11276v2)
  来源：arXiv | 日期：2026-05-11 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Highway construction workers face a high risk of serious injury or death. Image-based training materials depicting hazardous scenarios are essential for engaging safety instruction but remain scarce due to ethical and lo...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Bayesian Graphical Memory for Active Evidence Retrieval in Large Language Models](http://arxiv.org/abs/2612.01614v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Equipping large language models (LLMs) with external knowledge through retrieval-augmented generation (RAG) has become standard for knowledge-intensive reasoning. Yet prevailing vector- and graph-based retrieval pipeline...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [LLM-driven power system transient stability assessment: From automated simulation to neural architecture design](http://arxiv.org/abs/2511.20276v3)
  来源：arXiv | 日期：2025-11-25 | 相关度：4.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：This paper presents an LLM-driven, end-to-end workflow that addresses the lack of automation and intelligence in power system transient stability assessment (TSA). The proposed agentic framework integrates large language...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Retrieval-Augmented Large Language Models for Automated Classification of Clinical Narratives](https://www.medrxiv.org/content/10.64898/2026.11.30.26369304v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：6.45 | 新颖度：5.72
  匹配主题：foundation_model_agent
  中文摘要：Background: Clinical narratives recorded in the National Electronic Injury Surveillance System (NEISS) are manually coded to assign diagnosis, body part, and product classifications. Although large language models (LLMs)...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [From Structured Records to Patient Narratives: Preserving Clinical Alignment in LLM-Generated Health Summaries](http://arxiv.org/abs/2610.31467v3)
  来源：arXiv | 日期：2026-10-22 | 相关度：6.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：As wearable and digital health systems increasingly generate longitudinal physiological records, communicating these observations in patient-accessible language remains a significant challenge. Large Language Models (LLM...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Multiple instance visual bottlenecking for colonoscopy image-sequence vision-language diagnosis](https://www.medrxiv.org/content/10.64898/2026.11.29.26369229v1)
  来源：medRxiv | 日期：2026-11-30 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Background: Colonoscopy examinations produce image sequences with substantial redundant visual information, which can challenge sequence-level diagnosis and structured report generation. A visual selection step before la...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Medical Fine-tuning of Vision-Language Models Changes What They Expect but Not What They See](https://www.medrxiv.org/content/10.64898/2026.11.30.26369314v1)
  来源：medRxiv | 日期：2026-12-02 | 相关度：4.75 | 新颖度：5.47
  匹配主题：foundation_model_agent
  中文摘要：Purpose: To determine whether medically fine-tuned vision-language models are less influenced by referral text than general-purpose models when differentiating brain abscess from glioma at MRI. Materials and Methods: In ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Hybridizing Large Language Models and Ontologies for the Automated Generation of XR Learning Scenarios](http://arxiv.org/abs/2612.01304v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：The growing adoption of eXtended Reality (XR) in the field of training has sparked interest in automating the creation of pedagogically grounded, semantically structured learning scenarios in order to overcome the techni...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [GovernRAG: Governance of Retrieval and Response Generation](http://arxiv.org/abs/2612.02208v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Industrial maintenance assistants use Retrieval-Augmented Generation (RAG) to answer questions from equipment manuals, standard operating procedures, inspection reports, and troubleshooting records. Access-aware retrieva...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [Evaluating Sparse, Dense, and Hybrid Retrieval-Augmented Generation for Sinhala Question Answering](http://arxiv.org/abs/2612.01982v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Retrieval-Augmented Generation (RAG) can improve question answering by providing language models with relevant external context, but its effectiveness for Sinhala remains underexplored. This study evaluates sparse, dense...
  为什么值得看：arXiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

## 低优先级

### Foundation Model / Agent

- [SciChartAlign: Scientific Chart-Message Aligned Dataset and Applications](http://arxiv.org/abs/2611.41210v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：6.1 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：A scientific chart both represents experimental data and serves as evidence for the message an author draws from it, so a chart, the evidence needed to reconstruct it, and the author-written finding it supports form one ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Evaluation of Large Language Models for Clinical Decision Support in Emergency Medicine: A study of contextual awareness, safety, and accuracy in Tanzania](https://www.medrxiv.org/content/10.64898/2026.11.29.26368995v1)
  来源：medRxiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) could support clinical decision making in emergency care, where decisions are time-critical and errors costly. They may be most valuable in low and middle income countries, where specialist e...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Beyond Static GUI Agent: Evolving LLM-based GUI Testing via Dynamic Memory](http://arxiv.org/abs/2611.41444v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：The development of Large Language Models (LLMs) enables LLM-based GUI testing to interact with graphical user interfaces by understanding GUI screenshots and generating actions, which are widely applied in industry and a...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SEMA-RAG: A Self-Evolving Multi-Agent Retrieval-Augmented Generation Framework for Medical Reasoning](http://arxiv.org/abs/2605.17101v3)
  来源：arXiv | 日期：2026-05-16 | 相关度：3.1 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Retrieval-Augmented Generation (RAG) is widely employed to mitigate risks such as hallucinations and knowledge obsolescence in medical question answering, yet its predominantly single-round, static retrieval paradigm mis...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [SEISMO: LLMs can be sample-efficient molecular optimisers](http://arxiv.org/abs/2602.00663v4)
  来源：arXiv | 日期：2026-01-31 | 相关度：2.75 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Optimising molecules to achieve desired properties is a central bottleneck across the chemical sciences, particularly in the pharmaceutical industry, where it underlies the discovery of new drugs. Since molecular propert...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Collaborative AI agents uncover compact symbolic patterns in human behaviour](http://arxiv.org/abs/2612.01742v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：2.1 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Discovering concise and generalizable mathematical laws governing human behaviour remains a fundamental challenge due to its inherent complexity, stochasticity, and contextual dependence. Although growing observational d...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Silent Blending in Cross-Paradigm Health Agents: Paradigm-Aware Retrieval for Disclosing Disagreement Across Allopathic, Ayurvedic and Fitness Knowledge](http://arxiv.org/abs/2612.01547v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：2.1 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Health questions often span allopathic medicine, Ayurveda and fitness advice. An agent that retrieves from all three can merge their disagreeing positions into one confident answer without saying so; we call this silent ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [InsightPro: Condensed Domain Knowledge as a First Step toward Autonomous Research](http://arxiv.org/abs/2611.40962v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：2.1 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Research ideation is a pivotal first step toward autonomous scientific discovery. Human researchers often identify important problems in accumulated literature knowledge and connect insights within or across fields to pr...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search](http://arxiv.org/abs/2611.40712v2)
  来源：arXiv | 日期：2026-11-30 | 相关度：1.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Recent advances in multimodal retrieval-augmented generation (RAG) have increased the demand for efficient out-of-distribution (OOD) vector search, in which query and base vectors follow different distributions. Mainstre...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CARVE: Efficient Cache-Fused RAG with Task-Aware Recomputation and KV-Scaling](http://arxiv.org/abs/2612.01288v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：1.4 | 新颖度：6.0
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) improves LLM generation quality by incorporating retrieved context into prompts. However, full-prompt prefill, which processes the complete RAG prompt, becomes increasingly expensive ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Conflict-Aware Retrieval-Augmented Generation: Knowledge Conflict Detection, Reranking, and Adaptive Context Selection](http://arxiv.org/abs/2611.41367v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Retrieval-Augmented Generation (RAG) systems retrieve document chunks by semantic similarity alone, with no mechanism to detect when retrieved chunks contradict each other. We extend a conventional PDF-based RAG system w...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Automating the science of mind using agent-driven theory discovery and experimentation](http://arxiv.org/abs/2606.26460v2)
  来源：arXiv | 日期：2026-06-24 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：AI-based scientific automation is increasingly possible using agents to generate hypotheses, design experiments, and analyze data. Collecting new datasets is a major bottleneck in this pipeline, however. Psychology, and ...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [DeltaScience: Benchmarking AI Agents on Real Scientific Problems](http://arxiv.org/abs/2611.35868v2)
  来源：arXiv | 日期：2026-11-26 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：AI agents are moving from static recall toward autonomous scientific workflows, yet most benchmarks test isolated QA or code snippets and cannot verify whether deliverables pass scientific acceptance. We introduce DeltaS...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agentic Group Evolution For Frontier Scientific Discovery](http://arxiv.org/abs/2612.00750v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：We introduce Group Evolution, a multi-agent system for frontier scientific discovery via peer review: every agent proposes results and reviews its peers', and one proposed result must pass a machine check and three blind...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [RIBOSPAN: A Long-Context RNA Foundation Model for Versatile RNA Modeling](http://arxiv.org/abs/2608.22849v4)
  来源：arXiv | 日期：2026-08-24 | 相关度：0.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Full-length RNAs, particularly messenger RNAs, often exceed the context lengths used to pretrain existing RNA foundation models, limiting complete-transcript modeling at single-nucleotide resolution. We present RIBOSPAN,...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Protein-level representations outperform nucleotide foundation models for virulence-factor classification in an organism-level holdout benchmark.](https://pubmed.ncbi.nlm.nih.gov/42617349/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.9 | 新颖度：1.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Biosecurity screening of synthetic DNA relies on sequence-homology tools such as BLAST, motivating interest in learned, reference-database-free classifiers as a complement. We present, to our knowledge, the first benchma...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Retrieval Fairness vs. Generation Fairness: An Analysis with Fair Ranking Data from NTCIR and TREC](http://arxiv.org/abs/2612.01339v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Fairness in Information Retrieval (IR) is typically evaluated over retrieved rankings, but Retrieval-Augmented Generation (RAG) changes how retrieved information is ultimately presented to users. Recent work has shown th...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

- [Agentic Hybrid RAG for Evidence-Grounded Muon Collider Analysis](http://arxiv.org/abs/2606.10381v3)
  来源：arXiv | 日期：2026-06-09 | 相关度：0.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Muon collider research spans accelerator physics, detector instrumentation, and high-energy phenomenology, with relevant evidence scattered across a rapidly expanding and heterogeneous body of scientific literature. As h...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Mechanistically Understanding How a Biological Language Model Predicts Beneficial Mutations](https://www.biorxiv.org/content/10.64898/2026.11.28.767953v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Language models have shown impressive results when applied to biological tasks. Concurrently, recent advancements in interpretability have produced methods that enable the computation of language models to be understood ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Educational approaches to enhance genomics competencies among health sciences students: A scoping review with implications for nursing education.](https://pubmed.ncbi.nlm.nih.gov/42520658/)
  来源：PubMed | 日期：2026-12-01 | 相关度：2.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Genomics is increasingly recognized as essential for precision health, yet its integration into undergraduate nursing and other health sciences curricula remains limited. Persistent gaps in genomics literacy and confiden...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Predicting risk of ischemic stroke: A transformer model using genomic data.](https://pubmed.ncbi.nlm.nih.gov/42753319/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：Ischemic stroke is a leading cause of mortality and long-term disability worldwide. Genetic factors contribute to IS susceptibility, yet conventional polygenic risk score approaches are primarily based on additive effect...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Brain network-based stratification of mental health disorders: design and cohort description of the STRATIFY and ESTRA studies.](https://pubmed.ncbi.nlm.nih.gov/42486943/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.75
  匹配主题：未命中具体主题
  中文摘要：STRATIFY（基于脑网络的强化相关障碍分层）和 ESTRA（进食障碍分层）研究旨在建立一个基于机制的精神疾病分层框架。本研究描述了其设计、方法及队列特征。两项研究共同调查了大脑结构与功能的网络属性，以及源自血液的基因组学、表观基因组学和蛋白质组学生物标志物，如何与跨越重度抑郁症、酒精使用障碍、精神病和进食障碍的强化相关行为产生关联。核心目标是识别能够预测疾病发作、症状演变和功能结果的判别性多模态特征，以支持精准干预。研究共招募了 6...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [PAct: Part-Decomposed Single-View Articulated Object Generation](http://arxiv.org/abs/2602.14965v2)
  来源：arXiv | 日期：2026-02-16 | 相关度：1.4 | 新颖度：0.5
  匹配主题：未命中具体主题
  中文摘要：Articulated objects are central to interactive 3D applications, including embodied AI, robotics, and VR/AR, where functional part decomposition and kinematic motion are essential. Yet producing high-fidelity articulated ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [EGBO: Execution-Grounded Blueprint Optimization via Reinforcement Learning for RAG](http://arxiv.org/abs/2612.01200v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Retrieval-augmented generation (RAG) depends on effective use of retrieved evidence. Once evidence availability is fixed, how that evidence is organized becomes a distinct, reasoner-dependent optimization target. We hold...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Advances in influenza A and B virus detection: molecular diagnostics, biosensors, and point-of-care applications.](https://pubmed.ncbi.nlm.nih.gov/42892439/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.75
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent, application_monitoring
  中文摘要：Influenza A and B viruses remain major causes of seasonal epidemics and continue to pose substantial challenges for rapid clinical diagnosis and public-health surveillance. Conventional methods, including viral culture, ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [BioMed Harness: A Traceable, Self-Improving Agentic Platform for Liquid-Biopsy Biomarker Discovery and Patient Data Analytics](http://arxiv.org/abs/2611.41288v1)
  来源：arXiv | 日期：2026-11-30 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Objective: To build a traceable multi-agent platform for breast-cancer liquid-biopsy research that supports biomarker discovery, evidence-grounded interpretation, controlled execution, and measured self-improvement of it...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision medicine in pediatric growth disorders: Integrating clinical phenotype, genetics, IGF-1 biology and artificial intelligence: A systematic scoping review of PubMed-indexed literature (2000-2026).](https://pubmed.ncbi.nlm.nih.gov/42628320/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：ecombinant human growth hormone (rhGH) has been used for four decades under a largely population-based dosing paradigm, yet growth response varies substantially among children with apparently similar auxological phenotyp...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Precision Endodontics-Advancing Towards Omics-Guided Personalisation: A Narrative Review.](https://pubmed.ncbi.nlm.nih.gov/42543866/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.45 | 新颖度：0.25
  匹配主题：pathogenomics, application_monitoring
  中文摘要：To critically evaluate the emerging contribution of genomics, transcriptomics, proteomics, metabolomics and microbiomics to the development of precision endodontics, and to examine the opportunities and translational cha...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Machine learning-enabled wastewater-based surveillance for emerging pathogen detection and monitoring: current applications, challenges, and future prospects.](https://pubmed.ncbi.nlm.nih.gov/42704107/)
  来源：PubMed | 日期：2026-12-01 | 相关度：5.0 | 新颖度：0.25
  匹配主题：pathogenomics, sequencing_bioinformatics, foundation_model_agent
  中文摘要：Wastewater-based surveillance (WBS) has become an important public-health tool for tracking community-level circulation of emerging and re-emerging pathogens, but wastewater measurements are not directly interpretable pu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial Intelligence in Prediction and Diagnosis of Fetal Growth Restriction: A Systematic Review.](https://pubmed.ncbi.nlm.nih.gov/42862457/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.75 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：This systematic review evaluates evidence on artificial intelligence (AI) and machine learning (ML) models for prediction and diagnosis of fetal growth restriction (FGR). The authors searched PubMed, Scopus, Embase, Web ...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Metagenomic-driven predictive biosafety and contamination traceability in stem cell manufacturing: Translating outbreak genomics into regenerative medicine.](https://pubmed.ncbi.nlm.nih.gov/42756829/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.45 | 新颖度：0.25
  匹配主题：pathogenomics, application_monitoring
  中文摘要：Stem cell manufacturing and regenerative medicine laboratories are highly vulnerable to microbial contamination due to complex processing workflows, extensive manipulation, prolonged culture conditions, and continuous en...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [The Next Frontier in Quantitative Co-clinical Imaging to Advance Functional Precision Oncology.](https://pubmed.ncbi.nlm.nih.gov/42776062/)
  来源：PubMed | 日期：2026-12-01 | 相关度：3.05 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Precision oncology seeks to transform cancer treatment into one tailored for individual patients. Genomic alterations have been the dominant drivers of patient-specific therapeutic strategies. Although genomic insights c...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Integration of mass spectrometry technology and clinical medical research: exploration and application of microbial volatile organic compounds as diagnostic biomarkers.](https://pubmed.ncbi.nlm.nih.gov/43116682/)
  来源：PubMed | 日期：2026-12-01 | 相关度：2.7 | 新颖度：0.25
  匹配主题：pathogenomics
  中文摘要：Microbial volatile organic compounds (mVOCs) are characteristic small-molecule metabolites released during microbial metabolism, carrying the metabolic fingerprint of microorganisms. They can penetrate biological barrier...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Same Patient, Same Disease: One Anatomy-Aware Embedding for 2D-3D Brain MRI Retrieval](http://arxiv.org/abs/2612.01945v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Retrieving relevant prior cases is a long-standing need in neuroimaging and increasingly the step that grounds retrieval-augmented medical AI in real patient data. For brain MRI, it serves two needs: finding earlier scan...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Sage-Med-Harness: Scaling Medical Agents with a Co-Evolving Component Ecosystem](http://arxiv.org/abs/2612.02356v1)
  来源：arXiv | 日期：2026-12-01 | 相关度：1.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Artificial intelligence (AI) co-scientists and co-clinicians are rapidly advancing across biomedical research and clinical care. However, scaling such agents to diverse medical tasks is hindered by manual harness configu...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Artificial intelligence in pediatric medical genetics and genomics.](https://pubmed.ncbi.nlm.nih.gov/42516066/)
  来源：PubMed | 日期：2026-12-01 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：人工智能（AI）正迅速且不均衡地融入医学及社会各领域。本综述重点探讨了 AI 在儿科基因组学领域的最新进展。文章阐述了 AI 及其子类型的通用定义，并介绍了最新的 AI 应用。随后，文章概述了 AI 在儿科基因组学多个环节的应用与测试，包括：识别潜在遗传病患者并辅助诊断过程；在实验室遗传检测流程中的实施；以及 AI 如何支持患者管理、新药发现及遗传病治疗研究。总体而言，AI 正以多种方式应用于儿科基因组学，该领域将因 AI 发生剧变。本...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [Language Model Exploration and Survival Behavior Under Offline Replay of Organoid Neural Signals: A Paired Controlled Study Using Matched Seeds](https://www.biorxiv.org/content/10.64898/2026.11.26.769443v1)
  来源：bioRxiv | 日期：2026-11-30 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：We tested whether replaying organoid signals recorded with a microelectrode array changes how a language model explores and survives in a game. In two trials on chip 22021, each group used its assigned readout during bot...
  为什么值得看：bioRxiv 上的新论文与 foundation_model_agent 相关，可用于补充你当前的病原检测与模型监控视角。

- [ADMIT: Few-Shot Knowledge Poisoning Attacks on RAG-Based Fact-Checking](http://arxiv.org/abs/2510.13842v4)
  来源：arXiv | 日期：2025-10-11 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Knowledge poisoning injects malicious content into the knowledge base of a Retrieval-Augmented Generation (RAG) system to manipulate its outputs. Prior work often assumes that poisoned passages dominate the retrieved con...
  为什么值得看：ADMIT: Few-Shot Knowledge Poisoning Atta 与你的主题有弱匹配，暂时保留作低优先级跟踪。
