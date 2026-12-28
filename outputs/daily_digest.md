# 每日论文监控日报 (2026-12-28)

本日报聚焦 pathogenomics、clinical metagenomics、unknown pathogen discovery、pathogen foundation model、FAIR biomedical datasets、long-read pathogen identification 等方向。

今日共整理 12 篇新论文。

## 抓取状态

- arXiv：成功，命中 0 篇
- PubMed：成功，命中 16 篇
- bioRxiv：成功，命中 9 篇
- medRxiv：成功，命中 6 篇

## 最值得看

今天这一档没有命中论文。

## 可追踪

### Foundation Model / Agent

- [PLM-EditBench: Disentangling Where to Edit and How to Updatein LLM-Guided Parameter Modification of Protein Language Models](https://www.biorxiv.org/content/10.64898/2026.12.18.775061v1)
  来源：bioRxiv | 日期：2026-12-25 | 相关度：7.55 | 新颖度：1.2
  匹配主题：foundation_model_agent
  中文摘要：A large language model (LLM) can choose which parameters of a protein language model to edit and how to update them. We introduce PLM-EditBench to measure the contribution of each decision across four protein language mo...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CoVEvoAgent: linking a quantitative protein language model to traceable LLM reporting for SARS-CoV-2 genomic surveillance](https://www.biorxiv.org/content/10.64898/2026.12.17.774799v1)
  来源：bioRxiv | 日期：2026-12-25 | 相关度：7.55 | 新颖度：1.0
  匹配主题：foundation_model_agent
  中文摘要：Genomic surveillance of fast-evolving viruses generates sequences far faster than their functional consequences can be interpreted. Surveillance claims often lack traceable numerical support: protein language models (PLM...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [CryoForge: a high-fidelity cryo-EM modeling agent that knows when to act and stop](https://www.biorxiv.org/content/10.64898/2026.08.15.745007v2)
  来源：bioRxiv | 日期：2026-12-25 | 相关度：7.5 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Determining high-fidelity atomic structures from cryo-EM maps remains challenging. Deep-learning builders accelerate initial modeling, but their one-shot outputs often contain steric clashes, chain breaks, distorted back...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Variantscape: retrospective study of large language model-based extraction of variant-treatment-cancer associations from published oncology abstracts.](https://pubmed.ncbi.nlm.nih.gov/43243292/)
  来源：PubMed | 日期：2026-12-26 | 相关度：7.15 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Precision oncology relies on accurate interpretation of tumour-detected gene variants to guide personalised treatment decisions. However, interpretation of variants in context requires extensive information that is often...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 方法创新

- [MIT MAESTRO Study Protocol and Biobank Development: A High-Dimensional, Multimodal Observational Study of Long COVID and Lyme Disease with Cross-Sectional and Longitudinal Assessments](https://www.medrxiv.org/content/10.64898/2026.12.24.26371191v1)
  来源：medRxiv | 日期：2026-12-25 | 相关度：7.05 | 新颖度：0.75
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Introduction: Infection-associated chronic illnesses (IACI), including Long COVID and Long Lyme disease, cause overlapping, debilitating multisystem symptoms yet lack validated diagnostic tests, objective biomarkers, or ...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Application of modern shallow-learning and tabular foundation models for the prediction of bacterial phenotypes](https://www.biorxiv.org/content/10.64898/2026.12.23.776492v1)
  来源：bioRxiv | 日期：2026-12-25 | 相关度：6.75 | 新颖度：1.25
  匹配主题：pathogenomics, foundation_model_agent
  中文摘要：Machine learning (ML) is applied to bacterial genomes for two purposes: predicting the phenotypes of unseen isolates and identifying the genetic variants that may cause them. Bacterial datasets violate standard ML assump...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

## 低优先级

### Foundation Model / Agent

- [[Gene editing element mining methods and their application in editing performance enhancement].](https://pubmed.ncbi.nlm.nih.gov/43241304/)
  来源：PubMed | 日期：2026-12-25 | 相关度：6.45 | 新颖度：0.5
  匹配主题：foundation_model_agent
  中文摘要：Gene editing technologies enable targeted genome manipulation, and have been widely applied in molecular breeding of animals and plants, genetic disease treatment, and life science research. Among gene editing systems, c...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

- [Assessing the reliability of LLM-generated phenotype-genotype associations through external validation.](https://pubmed.ncbi.nlm.nih.gov/43243076/)
  来源：PubMed | 日期：2026-12-26 | 相关度：5.75 | 新颖度：0.75
  匹配主题：foundation_model_agent
  中文摘要：Phenotype-genotype associations underpin precision medicine. However, the rapid growth of scientific evidence has made manual curation of these associations increasingly labor-intensive and incomplete. Large language mod...
  为什么值得看：这篇工作偏基础模型/Agent方向，可能影响病原检测任务的建模上限，值得关注其任务定义与评测设计。

### 数据集 / Benchmark

- [Offline, explainable chest radiograph decision support for resource-limited clinics: development and benchmark evaluation of SYPA](https://www.medrxiv.org/content/10.64898/2026.12.14.26370489v2)
  来源：medRxiv | 日期：2026-12-25 | 相关度：5.75 | 新颖度：1.25
  匹配主题：foundation_model_agent
  中文摘要：Chest radiography is widely available, yet many resource-limited clinics lack on-site radiologists, reliable internet connectivity, and specialized computing infrastructure. We developed SYPA, an offline, explainable art...
  为什么值得看：这篇工作偏数据集或基准构建，适合判断是否能作为病原组学训练或评测资源。

### 方法创新

- [Integrative prediction of ALS survival through tabular foundation model adaptation](https://www.medrxiv.org/content/10.64898/2026.12.25.26371459v1)
  来源：medRxiv | 日期：2026-12-27 | 相关度：1.7 | 新颖度：6.25
  匹配主题：未命中具体主题
  中文摘要：Accurate survival prediction in amyotrophic lateral sclerosis (ALS) remains challenging owing to substantial heterogeneity in disease progression and limited generalizability of existing prognostic models. Here we presen...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

- [Volumetric Digital Microsphere Assay Coupling CbAgo-CRISPR/Cas12a and Lens-Free Holography for Salmonella typhimurium Detection.](https://pubmed.ncbi.nlm.nih.gov/43081974/)
  来源：PubMed | 日期：2026-12-25 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Sensitive and precise quantification of foodborne pathogens in complex matrices remains challenging due to inefficient signal conversion, limited volumetric information, and inaccurate counting under dense signal conditi...
  为什么值得看：这篇工作更像方法创新，可能直接关联 metagenomics、long-read 或 pathogen identification 流程优化。

### 产品应用 / 监测落地

- [Interpret the multimodal architecture of leukemia development: From genetic driving factors to clinical precision.](https://pubmed.ncbi.nlm.nih.gov/43242860/)
  来源：PubMed | 日期：2026-12-26 | 相关度：1.7 | 新颖度：0.25
  匹配主题：未命中具体主题
  中文摘要：Advances in genomics have transformed understanding of haematological malignancies from morphologically defined disorders into evolving molecular ecosystems. However, integrating genetic alterations, epigenetic reprogram...
  为什么值得看：这篇工作更接近临床/监测落地，适合评估其对快速识别、预警或治疗辅助的实际价值。
