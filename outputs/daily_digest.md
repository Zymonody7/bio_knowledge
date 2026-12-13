# 每日论文监控日报 (2026-12-13)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 17 篇新论文。

## 抓取状态

- arXiv：成功，命中 7 篇
- PubMed：成功，命中 43 篇
- bioRxiv：成功，命中 13 篇
- medRxiv：成功，命中 10 篇

## 最值得看

### Foundation Model / Agent

- [Knowledge-Data-Driven Multimodal Fusion Framework for Pathogen-Category Classification in Pediatric Community-Acquired Pneumonia: Development and Validation Study.](https://pubmed.ncbi.nlm.nih.gov/43170401/)
  来源：PubMed | 日期：2026-12-10 | 相关度：10.0 | 新颖度：1.7
  匹配主题：sequencing_bioinformatics, foundation_model_agent
  中文摘要：The treatment of pediatric community-acquired pneumonia (CAP) is challenged by difficulties in accurately identifying causative pathogens. Existing clinical prediction approaches, many of which rely on conventional stati...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Smartphone-based Artificial Intelligence Tools for Rapid Identification of Medically Important Calyptrate Flies in Awka, Nigeria](https://www.biorxiv.org/content/10.64898/2026.12.08.772305v1)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：9.25 | 新颖度：6.25
  匹配主题：pathogenomics, foundation_model_agent, application_monitoring
  中文摘要：Calyptrate flies carry enteric pathogens and cause myiasis, but identifying them to species requires taxonomic expertise that is scarce in many African settings. Artificial intelligence tools that identify insects from s...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

## 可追踪

### 方法创新

- [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](http://arxiv.org/abs/2612.17203v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Discrete diffusion models have demonstrated considerable success across generative tasks ranging from natural language to biological sequences. However, fine-tuning these models on fine-grained black-box rewards, such as...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Composition Without Grammar: Next-Token Models Miss Regulatory Structure in Bacterial DNA](https://www.biorxiv.org/content/10.64898/2026.12.07.771825v1)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Natural selection jointly shapes bacterial genes and their cis-regulatory contexts. Context-aware regulatory-sequence design therefore requires more than generating species-typical DNA: upstream regions must encode valid...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Agentic AI for Historical Data Extraction: A Paradigm Shift in Herbarium Specimen Digitization](https://www.biorxiv.org/content/10.64898/2026.12.08.772182v1)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：Artificial intelligence is transforming the extraction of structured information from unstructured documents at unprecedented scale. Herbarium labels, diverse in format, language and handwriting, exemplify the challenge ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Learnings from Knowledge-Driven Gene Selection with Large Language Models for Cancer Research](https://www.biorxiv.org/content/10.64898/2026.12.08.772165v1)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：5.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：In precision oncology, data-driven feature selection (FS) on high-dimensional gene expression data tends to overfit and rarely yields generalizable biomarkers. Large language models (LLMs), trained on much of the biomedi...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

## 低优先级

### Foundation Model / Agent

- [Personalized Language Models Encode Suicidal Ideation Even When They Do Not Express It](https://www.medrxiv.org/content/10.64898/2026.06.04.26354928v3)
  来源：medRxiv | 日期：2026-12-10 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Fine-tuning a language model on one persons everyday text messages, then placing the resulting agent in standardized conversations, surfaces suicide risk signal more sharply than the persons own messages do. In 79 adults...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [ARIPA: Agentic Reasoning for Image-based Pathology Analysis](https://www.biorxiv.org/content/10.64898/2026.11.16.767159v2)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：5.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Nuclear segmentation across patient-derived organoids (PDOs) is complicated by differences in morphology, staining, image scale, and acquisition format. We present ARIPA, an automated human-in-the-loop (HITL) system that...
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

### 方法创新

- [CyclicBoltz1, structural prediction and design model of cyclic peptides and complexes containing non-canonical amino acids using AlphaFold 3 Framework.](https://pubmed.ncbi.nlm.nih.gov/43168463/)
  来源：PubMed | 日期：2026-12-11 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Cyclic peptides are promising candidates as therapeutics. While the design and modeling of peptides in general have seen rapid advances since the advent of modern machine learning methods, existing deep learning models c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [UniMedSeg: Unified Multi-Modal Medical Image Segmentation via Uncertainty Guided Encoding and Frequency-Spatial Dual-Prompt Decoding](https://www.biorxiv.org/content/10.64898/2026.10.03.755900v2)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：5.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：Text-driven medical image segmentation demands unified models based on multi-modal learning, capable of processing diverse imaging modalities while providing spatially reliable prediction estimates for clinical practice....
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Coling-UniA at GermEval 2025 Shared Task on Candy Speech Detection: Retrieval Augmented Generation for Identifying Expressions of Positive Attitudes in German YouTube Comments](http://arxiv.org/abs/2612.17109v1)
  来源：arXiv | 日期：2026-12-10 | 相关度：4.75 | 新颖度：0.25
  匹配主题：foundation_model_agent
  中文摘要：We present our system for the GermEval 2025 Shared Task on Candy Speech Detection, which focuses on identifying and categorizing positive expressions in German YouTube comments. To address the task, we apply a Retrieval-...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Benchmark Shortcuts, Literature Bias, and Clinical Confounding in Virtual-Cell Foundation Models](https://www.biorxiv.org/content/10.64898/2026.12.06.771718v2)
  来源：bioRxiv | 日期：2026-12-10 | 相关度：1.7 | 新颖度：1.75
  匹配主题：未命中具体主题
  中文摘要：Large-scale "virtual cell" foundation models seek to forecast how human cells alter gene expression in response to drugs, genetic perturbations, and immune signals, offering a potential route to prioritize candidates bef...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Conclusions from the update in Paediatric Intensive Care series: Doing things differently for patients who are different.](https://pubmed.ncbi.nlm.nih.gov/43173053/)
  来源：PubMed | 日期：2026-12-11 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：The Update in Paediatric Intensive Care series, developed by the Spanish Society of Paediatric Intensive Care (SECIP), is founded on and distinguished by a fundamental principle: children are not simply "small adults". I...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

- [Recent advances in the treatment of paediatric acute myeloid leukaemia.](https://pubmed.ncbi.nlm.nih.gov/43170176/)
  来源：PubMed | 日期：2026-12-11 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Overall survival of children and adolescents with acute myeloid leukaemia (AML) approximates 70-80% with maximally intensive chemotherapy regimens, frequent utilisation of haematopoietic stem cell transplantation, and su...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
