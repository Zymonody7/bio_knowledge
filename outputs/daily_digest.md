# 每日论文监控日报 (2026-12-29)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 14 篇新论文。

## 抓取状态

- arXiv：失败，命中 0 篇，错误：429 Client Error: Unknown Error
- PubMed：成功，命中 12 篇
- bioRxiv：成功，命中 19 篇
- medRxiv：成功，命中 4 篇

注：部分来源抓取失败时，后续整理结果可能包含缓存原始数据，不等同于这些来源当天没有新论文。

## 最值得看

今天这一档没有命中论文。

## 可追踪

### Foundation Model / Agent

- [MalusSage 1.0: a large language model for evidence-grounded apple research](https://www.biorxiv.org/content/10.64898/2026.12.11.772858v2)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：7.55 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：Advances in apple (Malus domestica) biology increasingly depend on the integration of scientific literature and heterogeneous multi-omics data, yet the application of large language models (LLMs) in apple research remain...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Variantscape: retrospective study of large language model-based extraction of variant-treatment-cancer associations from published oncology abstracts.](https://pubmed.ncbi.nlm.nih.gov/43243292/)
  来源：PubMed | 日期：2026-12-26 | 相关度：7.15 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Precision oncology relies on accurate interpretation of tumour-detected gene variants to guide personalised treatment decisions. However, interpretation of variants in context requires extensive information that is often...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Agentic control of cryo-FIB-SEM for autonomous lamella preparation](https://www.biorxiv.org/content/10.64898/2026.12.22.776183v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：6.15 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Cryo-electron tomography resolves molecular structure and organization in situ, but preparing lamellae by cryogenic focused ion beam milling remains a bottleneck: assessing grids, choosing sites, placing milling patterns...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Extending the Receptive Field of Genomic Foundation Models through Positional Adaptation and Sparse Pretraining](https://www.biorxiv.org/content/10.64898/2026.12.17.774749v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：6.25
  匹配主题：foundation_model_agent
  中文摘要：To capture long-range regulatory dependencies, genomic foundation models (GFMs) have scaled context length mainly through subquadratic or state-space architectural redesigns. However, such architectural modifications req...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [OnKoLoop: A Multi-Agent Framework for Evidence-Grounded Hypothesis Generation in Oncology](https://www.biorxiv.org/content/10.64898/2026.12.27.777024v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Large language models (LLMs) can generate biomedical hypotheses, but the evidence supporting these hypotheses is often limited. Identifying where this limitation arises remains challenging because most systems evaluate o...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [QSAR-Evo: A human-in-the-loop multi-agent framework for QSAR model evolution](https://www.biorxiv.org/content/10.64898/2026.12.21.775664v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.45 | 新颖度：5.5
  匹配主题：foundation_model_agent
  中文摘要：Predicting biological activity from molecular structure is a central task in computational drug discovery. However, developing high-performing quantitative structure-activity relationship (QSAR) models remains challengin...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Prior-informed molecular representation learning (PRIMOL) for generalizable drug discovery](https://www.biorxiv.org/content/10.64898/2026.12.23.776306v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：4.75 | 新颖度：5.75
  匹配主题：foundation_model_agent
  中文摘要：Molecular property predictors routinely fail to generalize in drug discovery because experimental training sets are sparse, confounded by assay artifacts, or collected in surrogate screens with low biological fidelity. T...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [Generation of RuBisCO enzymes with nature-level activity using fine-tuned ProtGPT2](https://www.biorxiv.org/content/10.64898/2026.12.22.776181v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：5.25
  匹配主题：foundation_model_agent
  中文摘要：Protein language models can generate active enzymes for small, single-domain folds. Whether they can produce large, oligomeric enzymes with complex catalytic cycles is unclear. We addressed this by targeting RuBisCO, a c...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 低优先级

### Foundation Model / Agent

- [Assessing the reliability of LLM-generated phenotype-genotype associations through external validation.](https://pubmed.ncbi.nlm.nih.gov/43243076/)
  来源：PubMed | 日期：2026-12-26 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Phenotype-genotype associations underpin precision medicine. However, the rapid growth of scientific evidence has made manual curation of these associations increasingly labor-intensive and incomplete. Large language mod...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Sparse variable selection unlocks machine learning for high-dimensional genomic data](https://www.biorxiv.org/content/10.64898/2026.12.23.776461v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：0.7 | 新颖度：5.75
  匹配主题：未命中具体主题
  中文摘要：Despite success elsewhere in biology, it remains challenging to demonstrate the predictive advantage of deep learning over linear models on high-dimensional genomic data. Here, we show that the limiting factor is the sel...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Offline, explainable chest radiograph decision support for resource-limited clinics: development and benchmark evaluation of SYPA](https://www.medrxiv.org/content/10.64898/2026.12.14.26370489v3)
  来源：medRxiv | 日期：2026-12-28 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Chest radiography is widely available, yet many resource-limited clinics lack on-site radiologists, reliable internet connectivity, and specialized computing infrastructure. We developed SYPA, an offline, explainable art...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Integrative prediction of ALS survival through tabular foundation model adaptation](https://www.medrxiv.org/content/10.64898/2026.12.25.26371459v1)
  来源：medRxiv | 日期：2026-12-27 | 相关度：1.7 | 新颖度：1.25
  匹配主题：未命中具体主题
  中文摘要：Accurate survival prediction in amyotrophic lateral sclerosis (ALS) remains challenging owing to substantial heterogeneity in disease progression and limited generalizability of existing prognostic models. Here we presen...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Interpret the multimodal architecture of leukemia development: From genetic driving factors to clinical precision.](https://pubmed.ncbi.nlm.nih.gov/43242860/)
  来源：PubMed | 日期：2026-12-26 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Advances in genomics have transformed understanding of haematological malignancies from morphologically defined disorders into evolving molecular ecosystems. However, integrating genetic alterations, epigenetic reprogram...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。

### 其他

- [TinkerBee: an agentic metabolic model builder as a foundation for autonomous scientific reasoning](https://www.biorxiv.org/content/10.64898/2026.12.22.776212v1)
  来源：bioRxiv | 日期：2026-12-28 | 相关度：0.7 | 新颖度：5.25
  匹配主题：未命中具体主题
  中文摘要：Understanding biological systems requires explaining how individual molecular mechanisms collectively elicit observed phenotypes. Unlike mathematics, where formal verification enables artificial intelligence (AI) reasoni...
  为什么值得看：TinkerBee: an agentic metabolic model bu 与你的主题有弱匹配，暂时保留作低优先级跟踪。
