<h1 align="center">A Comprehensive Survey of Multimodal LLMs for Scientific Discovery</h1>

<p align="center">
  <a href="https://github.com/yanliang3612/Awesome-MLLMs-for-Science/issues/new"><img src="https://img.shields.io/badge/Add_a_recent_scientific_MLLM-Submit-6f42c1" alt="Submit a recent scientific MLLM"></a>
  <a href="https://join.slack.com/t/matdiscoverai/shared_invite/zt-32kktcuk0-XaaJT2P9qZTfNdaCzJUGAg"><img src="src/slack-join-badge.svg" alt="Join SciGenAI on Slack"></a>
  <a href="https://bagayalus.github.io/S3-Bench/"><img src="https://img.shields.io/badge/Project-Page-1677ff" alt="Project Page"></a>
  <a href="https://www.preprints.org/manuscript/202602.1847"><img src="https://img.shields.io/badge/Paper-Preprint-f59e0b" alt="Preprint"></a>
  <a href="https://openreview.net/forum?id=HSz1Kr5BeC"><img src="https://img.shields.io/badge/OpenReview-Discuss-8b5cf6" alt="OpenReview Discussion"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/Citation-BibTeX-ec4899" alt="BibTeX Citation"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22c55e" alt="MIT License"></a>
</p>

<p align="center">
  <img src="src/mllms-for-science-logo.gif" alt="Molecule, protein, genomics, and materials modalities for Multimodal LLMs for Scientific Discovery" width="180">
</p>

<p align="center">
  Liang Yan<sup>1,2</sup>, Xu Jiang<sup>2</sup>, Jian Ma<sup>2</sup>, Yuhang Liu, Tian Bian, Qichao Wang,<br>
  Abhishek Basu, Yu Rong, Tingyang Xu, Pengcheng Wu, Le Song, Imran Razzak,<br>
  Junchi Yan<sup>3</sup>, Zengfeng Huang<sup>3</sup>, Yutong Xie<sup>3</sup>
  <br>
  <sub>1 Project Lead &nbsp;&nbsp; 2 Equal Contribution &nbsp;&nbsp; 3 Corresponding Author</sub>
</p>

<p align="center">
  A curated collection of multimodal large language models for<br>
  <b>drug discovery</b>, <b>molecular & protein design</b>, <b>materials science</b>, and <b>genomics</b>.
</p>

<p align="center"><i>🔬 Found a spark for your next discovery? Give this repo a ⭐ and help science travel further!</i></p>

<p align="center">
  <a href="#community">
    <img src="https://readme-typing-svg.demolab.com?font=Inter&amp;weight=700&amp;size=18&amp;pause=1200&amp;color=C56A4A&amp;center=true&amp;vCenter=true&amp;width=860&amp;lines=Join+the+SciGenAI+Community+for+MLLM4Sci;Real-time+Q%26A+%E2%80%A2+code+commits+%E2%80%A2+pull+requests;Discuss+%26+collaborate+across+generative+AI+for+science" alt="Join the SciGenAI Community for MLLM4Sci">
  </a>
</p>

<table align="center">
  <tr>
    <td align="center">
      <a href="https://join.slack.com/t/matdiscoverai/shared_invite/zt-32kktcuk0-XaaJT2P9qZTfNdaCzJUGAg">
        <img src="src/scigenai-slack-qr.png" alt="QR code to join the SciGenAI Slack community" width="220">
      </a>
      <br>
      <strong>SciGenAI Slack</strong>
    </td>
  </tr>
</table>

Last updated: 2026-12-24

<br>

---

## News & Updates

- **2026-12-24:** Added 100 papers from the July 24–December 24 preprint search, covering scientific multimodal models, benchmarks, and research workflows.
- **2026-12-24:** Added five more preprints on multimodal scientific reasoning, laboratory agents, and scientific figures.
- **2026-12-24:** Added nine papers on scientific MLLMs, applications, and benchmarks from the July 24–December 24 preprint scan.
- **2026-08-24:** Added five recent MLLM/VLM and scientific-agent papers from the August 18–24 weekly scan.
- **2026-08-03:** Added four recent MLLM-for-science papers from the July 28–August 3 weekly scan.
- **2026-07-24:** Cleaned up the README layout and navigation.
- **2026-07-15:** Launched the [SciGenAI Slack community](#community), including a dedicated `mllm4sci` channel for project support and collaboration.
- **2026-07-15:** Added recent scientific MLLMs and benchmarks from arXiv, bioRxiv, OpenReview, ACL, NeurIPS, and Nature-family journals; publication records were preferred over earlier preprints.
- **2026-02-27:**  Our preprint is available online at [Preprints.org](https://preprints.org/) ! Check [here](https://www.preprints.org/manuscript/202602.1847).
- **2025-11-13:** The first version of S3Bench is accepted by [NeurIPS 2025 VLM4RWD Workshop](https://mozhgan91.github.io/vlm4rwd-neurips25-ws/) ! Check our [project page](https://bagayalus.github.io/S3-Bench/).

---

## Table of Contents

- [News & Updates](#news--updates)
- [Overview](#overview)
- [Related Survey Work](#1-related-survey-work)
  - [1.1 Survey for General LLMs](#11-survey-for-general-llms)
  - [1.2 Survey for General MLLMs](#12-survey-for-general-mllms)
  - [1.3 Surveys of LLMs & MLLMs for Medicine](#13-surveys-of-llms--mllms-for-medicine)
  - [1.4 Surveys of LLMs & MLLMs for Science](#14-surveys-of-llms--mllms-for-science)
- [MLLMs for Drug & Molecule](#2-mllms-for-drug--molecule)
  - [2.1 Molecular Representation Learning, Property and Interaction Prediction](#21-molecular-representation-learning-property-and-interaction-prediction)
  - [2.2 De Novo Molecular Generation with LLMs](#22-de-novo-molecular-generation-with-llms)
  - [2.3 Controlled Molecule Optimization and Editing](#23-controlled-molecule-optimization-and-editing)
  - [2.4 Chemical Reaction Prediction and Synthesis Planning](#24-chemical-reaction-prediction-and-synthesis-planning)
  - [2.5 Multi-Modal LLMs and Chemistry-Focused Agents](#25-multi-modal-llms-and-chemistry-focused-agents)
- [MLLMs for Protein](#3-mllms-for-protein)
  - [3.1 LLMs-Related Work](#31-llms-related-work)
  - [3.2 MLLMs-Related Work](#32-mllms-related-work)
    - [3.2.1 Protein Sequence-Language Integration](#321-protein-sequence-language-integration)
    - [3.2.2 Protein Structure-Sequence-Language Integration](#322-protein-structure-sequence-language-integration)
    - [3.2.3 Protein Interactions and Specialized Applications](#323-protein-interactions-and-specialized-applications)
- [MLLMs for Materials](#4-mllms-for-materials)
  - [4.1 LLMs-Related Work](#41-llms-related-work)
  - [4.2 MLLMs-Related Work](#42-mllms-related-work)
- [MLLMs for Genomics](#5-mllms-for-genomics)
  - [5.1 LLMs-Related Work](#51-llms-related-work)
  - [5.2 MLLMs-Related Work](#52-mllms-related-work)
- [General Scientific MLLMs & Benchmarks](#6-general-scientific-mllms--benchmarks)
- [SciGenAI Community](#community)
  - [Join the SciGenAI Slack](#join-the-scigenai-slack)
- [Contributing](#contributing)
- [Citation](#citation)

---

## Overview

<p align="center">
  <img src="src/demo-fixed.gif" alt="S3-Bench overview" width="100%">
</p>

Recent advances in artificial intelligence—especially large language models—have accelerated the integration of multimodal data in scientific research. Scientific domains span text and images as well as biological sequences, graphs, and structures. Multimodal large language models (MLLMs) bridge these modalities to enable richer analysis and more capable scientific decision-making.

This repository accompanies our survey and provides a structured overview of MLLMs across four key areas. We cover model architectures, domain-specific adaptations, benchmark datasets, representative applications, and promising future directions.

| 🧪 Drug & Molecule | 🧬 Protein | ⚛️ Materials | 🧬 Genomics |
|:---:|:---:|:---:|:---:|
| Representation, generation, optimization, reactions, and agents | Sequence, structure, language integration, and interactions | Generation, property prediction, discovery, and multimodal agents | Gene analysis, regulation, expression, and reasoning |

---

## 1. Related Survey Work


### 1.1 Survey for General LLMs
|  Title  |   Venue  |   Date   |   Project Page   |
|:--------|:--------:|:--------:|:----------------:|
| [A Survey of Large Language Models](https://arxiv.org/abs/2303.18223) | arXiv | Mar 31, 2023 | [project page](https://github.com/RUCAIBox/LLMSurvey) |
| [A survey on evaluation of large language models](https://arxiv.org/abs/2307.03109) | ACM Transactions on Intelligent Systems and Technology | Jul 6, 2023 | [project page](https://github.com/MLGroupJLU/LLM-eval-survey) |
| [A comprehensive overview of large language models](https://arxiv.org/abs/2307.06435) | arXiv | Jul 12, 2023 | [project page](https://github.com/humza909/LLM_Survey) |
| [Efficient large language models: A survey](https://arxiv.org/abs/2312.03863) | TMLR | Dec 6, 2023 | [project page](https://github.com/AIoT-MLSys-Lab/Efficient-LLMs-Survey) |
| [Large Language Models: A Survey](https://arxiv.org/abs/2402.06196) | arXiv | Feb 9, 2024 | - |
| [A survey on large language models: Applications, challenges, limitations, and practical usage](https://doi.org/10.36227/techrxiv.23589741.v8) | TechRxiv | Jan 14, 2025 | [project page](https://github.com/anas-zafar/LLM-Survey) |


### 1.2 Survey for General MLLMs
|  Title  |   Venue  |   Date   |   Project Page   |
|:--------|:--------:|:--------:|:----------------:|
| [A Survey on Multimodal Large Language Models](https://arxiv.org/abs/2306.13549) | National Science Review | Jun 23, 2023 | [project page](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models) |
| [Multimodal large language models: A survey](https://arxiv.org/abs/2311.13165) | IEEE BigData 2023 | Nov 22, 2023 | - |
| [The revolution of multimodal large language models: a survey](https://arxiv.org/abs/2402.12451) | ACL 2024 (Findings) | Feb 19, 2024 | - |
| [Efficient Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2405.10739) | arXiv | May 17, 2024 | [project page](https://github.com/swordlidev/Efficient-Multimodal-LLMs-Survey) |
| [A Survey of Multimodal Large Language Model from A Data-centric Perspective](https://arxiv.org/abs/2405.16640) | arXiv | May 26, 2024 | [project page](https://github.com/beccabai/Data-centric_multimodal_LLM?tab=readme-ov-file) |
| [A Survey of Multimodel Large Language Models](https://dl.acm.org/doi/10.1145/3672758.3672824) | CAICE 2024 | Aug 06, 2024 | - |
| [A Comprehensive Survey of Multimodal Large Language Models: Concept, Application and Safety](https://www.researchgate.net/publication/385012837_A_Comprehensive_Survey_of_Multimodal_Large_Language_Models_Concept_Application_and_Safety) | arXiv | Oct 18, 2024 | - |


### 1.3 Surveys of LLMs & MLLMs for Medicine
|  Title  |   Venue  |   Date   |   Project Page   |
|:--------|:--------:|:--------:|:----------------:|
| [Large language models in medicine](https://www.nature.com/articles/s41591-023-02448-8) | Nature Medicine | Jul 17, 2023 | - |
| [A Survey of Large Language Models in Medicine: Progress, Application, and Challenge](https://arxiv.org/abs/2311.05112) | arXiv | Nov 9, 2023 | [project page](https://github.com/AI-in-Health/MedLLMsPracticalGuide) |
| [A survey of large language models for healthcare: from data, technology, and applications to accountability and ethics](https://arxiv.org/abs/2310.05694) | arXiv | Oct 9, 2023 | [project page](https://github.com/KaiHe-better/LLM-for-Healthcare) |
| [A comprehensive survey of large language models and multimodal large language models in medicine](https://arxiv.org/abs/2405.08603) | arXiv | May 14, 2024 | - |
| [Large language models for medicine: a survey](https://arxiv.org/abs/2405.13055) | arXiv | May 20, 2024 | - |
| [A Survey on Medical Large Language Models: Technology, Application, Trustworthiness, and Future Directions](https://arxiv.org/abs/2406.03712) | arXiv | Jun 6, 2024 | - |
| [Large language models in medical and healthcare fields: applications, advances, and challenges](https://link.springer.com/article/10.1007/s10462-024-10921-0) | Artificial Intelligence Review | Sep 20, 2024 | - |
| [Large Language Model for Medical Images: A Survey of Taxonomy, Systematic Review, and Future Trends](https://ieeexplore.ieee.org/document/10856853) | Big Data Mining and Analytics | Jan 28, 2025 | - |



### 1.4 Surveys of LLMs & MLLMs for Science
|  Title  |   Venue  |   Date   |   Project Page   |
|:--------|:--------:|:--------:|:----------------:|
| [Scientific Large Language Models: A Survey on Biological & Chemical Domains](https://arxiv.org/abs/2401.14656) | arXiv | Jan 26, 2024 | [project page](https://github.com/HICAI-ZJU/Scientific-LLM-Survey) |
| [A Comprehensive Survey of Scientific Large Language Models and Their Applications in Scientific Discovery](https://arxiv.org/abs/2406.10833) | EMNLP 2024 | Jul 16, 2024 | [project page](https://github.com/yuzhimanhua/Awesome-Scientific-Language-Models) |
| [Transforming Science with Large Language Models: A Survey on AI-assisted Scientific Discovery, Experimentation, Content Generation, and Evaluation](https://arxiv.org/abs/2502.05151) | arXiv | Feb 7, 2025 | - |
| [Foundation Models for Materials Discovery: Current State and Future Directions](https://www.nature.com/articles/s41524-025-01538-0) | npj Computational Materials | Mar 6, 2025 | - |
| [Towards Multimodal Foundation Models in Molecular Cell Biology](https://www.nature.com/articles/s41586-025-08710-y) | Nature | Apr 16, 2025 | - |

---

## 2. MLLMs for Drug & Molecule


### 2.1 Molecular Representation Learning, Property and Interaction Prediction
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [Exploring bitter and sweet: the application of large language models in molecular taste prediction](https://pubs.acs.org/doi/10.1021/acs.jcim.4c00681) | Journal of Chemical Information and Modeling | May 7, 2024 | - |
| [ChemBERTa: Large-scale self-supervised learning for molecular property prediction](https://arxiv.org/abs/2010.09885) | arXiv | Oct 19, 2020 | - |
| [Molecular representation learning with language models and domain-relevant auxiliary tasks](https://arxiv.org/abs/2011.13230) | arXiv | Nov 26, 2020 | - |
| [SMILES Transformer: Pre-trained Molecular Fingerprint for Low Data Drug Discovery](https://arxiv.org/abs/1911.04738) | arXiv | Nov 12, 2019 | - |
| [Effective and explainable molecular property prediction by chain-of-thought enabled large language models and multi-modal molecular information fusion](https://pubs.acs.org/doi/10.1021/acs.jcim.5c00577) | Journal of Chemical Information and Modeling | May 20, 2025 | [code](https://github.com/jinchang1223/LLM-MPP) |
| [Pharmabench: Enhancing admet benchmarks with large language models](https://www.nature.com/articles/s41597-024-03793-0) | Nature Scientific Data | Sep 10, 2024 | [code](https://github.com/mindrank-ai/PharmaBench) |
| [Drugrealign: a multisource prompt framework for drug repurposing based on large language models](https://bmcbiol.biomedcentral.com/articles/10.1186/s12915-024-02028-3) | BMC Biology | Oct 8, 2024 | [code](https://github.com/kkkayle/DrugReAlign) |
| [Dti-lm: language model powered drug–target interaction prediction](https://academic.oup.com/bioinformatics/article/40/9/btae533/7747660) | Bioinformatics | Sep 2, 2024 | [code](https://github.com/compbiolabucf/DTI-LM/) |
| [Drugagent: Multi-agent large language model-based reasoning for drug-target interaction prediction](https://arxiv.org/abs/2408.13378) | arXiv | Aug 23, 2024 | - |
| [Ddi-gpt: Explainable prediction of drug-drug interactions using large language models enhanced with knowledge graphs](https://www.biorxiv.org/content/10.1101/2024.12.06.627266v1) | bioRxiv | Dec 09, 2024 | [code](https://github.com/Mew233/ddigpt) |
| [Cotel-d3x: A chain-of-thought enhanced large language model for drug–drug interaction triplet extraction](https://www.sciencedirect.com/science/article/pii/S0957417425005755) | Expert Systems with Applications | May 10, 2025 | - |


### 2.2 De Novo Molecular Generation with LLMs
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [MolGPT: Molecular generation using a transformer-decoder model](https://pubs.acs.org/doi/10.1021/acs.jcim.1c00600) | Journal of Chemical Information and Modeling | Oct 25, 2021 | [code](https://github.com/devalab/molgpt) |
| [Chatmol: interactive molecular discovery with natural language](https://pubs.acs.org/doi/10.1021/acs.jcim.1c00600) | Bioinformatics | Sep 02, 2024 | [code](https://github.com/Ellenzzn/ChatMol) |
| [Drugllm: Open large language model for few-shot molecule generation](https://arxiv.org/abs/2405.06690) | arXiv | May 07, 2024 | - |
| [CogMol: Target-specific and selective drug design for covid-19 using deep generative models](https://arxiv.org/abs/2004.01215) | NeurIPS 2020 | Jun 24, 2020 | - |
| [X-MOL: large-scale pre-training for molecular understanding and diverse molecular analysis](https://www.biorxiv.org/content/10.1101/2020.12.23.424259v2.full) | bioRxiv | Jan 1, 2021 | - |
| [Generation of 3D Molecules in Pockets via a Language Model](https://www.nature.com/articles/s42256-023-00775-6) | Nature Machine Intelligence | Jan 15, 2024 | - |


### 2.3 Controlled Molecule Optimization and Editing
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [Leveraging language model for advanced multiproperty molecular optimization via prompt engineering](https://www.nature.com/articles/s42256-024-00916-5) | Nature Machine Intelligence | Oct 21, 2024 | [code](https://github.com/wzxxxx/Prompt-MolOpt) |
| [Small molecule optimization with large language models](https://arxiv.org/abs/2407.18897) | arXiv | Jul 26, 2024 | [code](https://github.com/yerevann/chemlactica) |
| [Lico: Large language models for in-context molecular optimization](https://openreview.net/forum?id=yu1vqQqKkx) | ICLR 2025 | Jun 27, 2024 | [code](https://github.com/tung-nd/LICO) |
| Not just another molecule generator: Artificial intelligence in drug discovery | TBA | TBA | - |
| [MolT5: Translation between Molecules and Natural Language](https://arxiv.org/abs/2204.11817) | EMNLP 2022 | Apr 25, 2022 | [code](https://github.com/blender-nlp/MolT5) |
| [Mollm: Multi-objective large language model for molecular design–optimizing with experts](https://arxiv.org/html/2502.12845v1) | arXiv | Feb 18, 2025 | - |
| [Drugassist: A large language model for molecule optimization](https://academic.oup.com/bib/article/26/1/bbae693/7942355) | Briefings in Bioinformatics | Dec 28, 2023 | [code](https://github.com/blazerye/DrugAssist) |
| [Multi-modal Molecule Structure–Text Model for Text-based Retrieval and Editing](https://www.nature.com/articles/s42256-023-00759-6) | Nature Machine Intelligence | Dec 18, 2023 | [code](https://github.com/chao1224/MoleculeSTM) |
| [Bidirectional Generation of Structure and Properties through a Single Molecular Foundation Model](https://www.nature.com/articles/s41467-024-46440-3) | Nature Communications | Mar 14, 2024 | - |


### 2.4 Chemical Reaction Prediction and Synthesis Planning
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [Retrosynthetic Reaction Prediction Using Neural Sequence-to-Sequence Models](https://pubs.acs.org/doi/10.1021/acscentsci.7b00303) | ACS Central Science | Sep 5, 2017 | [code](https://github.com/pandegroup/reaction_prediction_seq2seq) |
| [Mapping the space of chemical reactions using attention-based neural networks](https://www.nature.com/articles/s42256-020-00284-w) | Nature Machine Intelligence | Jan 28, 2021 | [code](https://rxn4chemistry.github.io/rxnfp/) |
| [State-of-the-art augmented NLP transformer models for direct and single-step retrosynthesis](https://www.nature.com/articles/s41467-020-19266-y) | Nature Communications | Nov 04, 2020 | [code](https://github.com/bigchem/synthesis) |
| [Bridging chemistry and artificial intelligence by a reaction description language](https://www.nature.com/articles/s42256-025-01032-8) | Nature Machine Intelligence | May 13, 2025 | [code](https://github.com/jiachengxiong/ReactSeq) |
| [Reactgpt: Understanding of chemical reactions via in-context tuning](https://ojs.aaai.org/index.php/AAAI/article/view/31983) | AAAI 2025 | Apr 11, 2025 | - |



### 2.5 Multi-Modal LLMs and Chemistry-Focused Agents
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [ChemCrow: Augmenting large-language models with chemistry tools](https://www.nature.com/articles/s42256-024-00832-8) | Nature Machine Intelligence | May 08, 2024 | [code](https://github.com/ur-whitelab/chemcrow-runs) |
| [Molx: Enhancing large language models for molecular learning with a multi-modal extension](https://arxiv.org/abs/2406.06777) | arXiv | Jun 10, 2024 | [code](https://github.com/ur-whitelab/chemcrow-runs) |
| [Git-mol: A multi-modal large language model for molecular science with graph, image, and text](https://www.sciencedirect.com/science/article/pii/S0010482524001574) | Computers in Biology and Medicine | Feb 6, 2024 | [code](https://github.com/AI-HPC-Research-Team/GIT-Mol) |
| [Token-mol 1.0: tokenized drug design with large language models](https://www.nature.com/articles/s41467-025-59628-y) | Nature Communications | May 13, 2024 | [code](https://github.com/jkwang93/Token-Mol) |
| [Uni-mol: A universal 3d molecular representation learning framework](https://openreview.net/forum?id=6K2RM6wVqKu) | ICLR 2023 | Feb 27, 2023 | [code](https://github.com/deepmodeling/Uni-Mol) |
| [BioGPT: Generative pre-trained transformer for biomedical text generation and mining](https://academic.oup.com/bib/article/23/6/bbac409/6713511) | Briefings in Bioinformatics | Feb 27, 2023 | [code](https://github.com/microsoft/BioGPT) |
| [Multi-modal representation learning for molecular property prediction: sequence, graph, geometry](https://arxiv.org/abs/2401.03369) | arXiv | Jan 9, 2024 | [code](https://github.com/Vencent-Won/SGGRL) |
| [Instructmol: Multi-modal integration for building a versatile and reliable molecular assistant in drug discovery](https://aclanthology.org/2025.coling-main.25/) | COLING 2025 | Dec 19, 2024 | [code](https://github.com/IDEA-XL/InstructMol) |
| [Incorporating molecular knowledge in large language models via multimodal modeling](https://aclanthology.org/2025.coling-main.25/) | IEEE Transactions on Computational Social Systems | Jan 13, 2025 | [code](https://github.com/IDEA-XL/InstructMol) |
| MoleculeScribe: describing and designing molecules with multi-modal large language models | TBA | TBA | - |
| [Text-augmented multimodal llms for chemical reaction condition recommendation](https://arxiv.org/abs/2407.15141) | arXiv | Jul 21, 2024 | [code](https://github.com/IDEA-XL/InstructMol) |
| [ChemToolAgent: The impact of tools on language agents for chemistry problem solving](https://arxiv.org/abs/2411.07228) | arXiv | Nov 11, 2024 | [code](https://github.com/OSU-NLP-Group/ChemToolAgent) |
| [Chemagent: Self-updating memories in large language models improves chemical reasoning](https://openreview.net/forum?id=kuhIqeVg0e) | ICLR 2025 | Mar 12, 2025 | [code](https://github.com/gersteinlab/ChemAgent) |
| [Chemthinker: Thinking like a chemist with multi-agent llms for deep molecular insights](https://openreview.net/forum?id=zlAUnwhE2v) | arXiv | Sep 28, 2024 | - |
| [Towards 3D Molecule-Text Interpretation in Language Models (3D-MoLM)](https://openreview.net/forum?id=xI4yNlkaqh) | ICLR 2024 | Jan 16, 2024 | [code](https://github.com/lsh0520/3D-MoLM) |
| [ChemVLM: Exploring the Power of Multimodal Large Language Models in Chemistry](https://arxiv.org/abs/2408.07246) | arXiv | Aug 16, 2024 | [model](https://huggingface.co/AI4Chem/ChemVLM-26B) |
| [Can LLMs Solve Molecule Puzzles? A Multimodal Benchmark for Molecular Structure Elucidation](https://openreview.net/forum?id=t1mAXb4Cop) | NeurIPS 2024 Datasets & Benchmarks | Sep 26, 2024 | [code](https://github.com/KehanGuo2/MolPuzzle) |
| [ChemMLLM: Chemical Multimodal Large Language Model](https://arxiv.org/abs/2505.16326) | arXiv | May 22, 2025 | [code](https://github.com/bbsbz/ChemMLLM) |
| [Chem3DLLM: 3D Multimodal Large Language Models for Chemistry](https://arxiv.org/abs/2508.10696) | arXiv | Aug 14, 2025 | - |
| [MV-CLAM: Multi-View Molecular Interpretation with Cross-Modal Projection via Language Model](https://aclanthology.org/2025.findings-emnlp.1174/) | Findings of EMNLP 2025 | Nov 2025 | - |
| [MarkushGlyph and OCSRGlyph: Improved Chemical Structure Recognition](https://arxiv.org/abs/2607.28532) | arXiv | Jul 30, 2026 | [code](https://github.com/EdisonScientific/glyph) |
| [MolEmb: Multimodal Large Language Models Can Be Strong Molecular Embedding Models](https://arxiv.org/abs/2608.23646) | arXiv | Aug 24, 2026 | - |
| [ChemExplain: A Multimodal Benchmark for Explanatory Chemical Reasoning](https://arxiv.org/abs/2610.17183) | arXiv | Oct 12, 2026 | - |
| [RxnExBench: Benchmarking Vision-Language Models for Structured Chemical Reaction Extraction from Scientific Literature](https://arxiv.org/abs/2610.32221) | arXiv | Oct 23, 2026 | - |
| [SeeChem: A Diagnostic Benchmark for 3D Chemical Reasoning in Vision-Language Models](https://arxiv.org/abs/2612.14655) | arXiv | Dec 9, 2026 | - |
| [Can Language Models Build Molecules in Three Dimensions? (MolDraft)](https://arxiv.org/abs/2611.25041) | arXiv | Nov 18, 2026 | - |
| [Real Data Closes Synthetic-to-Real Gap in Optical Chemical Structure Recognition](https://arxiv.org/abs/2608.09100) | arXiv | Aug 10, 2026 | - |
| [LVRE: A Local Visual Reasoning and Editing Agent for Optical Chemical Structure Recognition](https://arxiv.org/abs/2611.18717) | arXiv | Nov 8, 2026 | - |
| [TSBench: A Physics-Grounded Benchmark for Evaluating LLM Understanding of Chemical Reaction Mechanisms](https://arxiv.org/abs/2609.08503) | arXiv | Sep 8, 2026 | - |
| [Stress-testing Large Language Model Agents in a Robotic Chemistry Laboratory](https://arxiv.org/abs/2607.23045) | arXiv | Jul 25, 2026 | - |
| [RxnMiner: A Multimodal Agent for Structured Reaction Data Extraction from Chemistry Figures](https://arxiv.org/abs/2611.02826) | arXiv | Nov 2, 2026 | - |
| [ChemRad-OCSR: A Vision-Language Foundation Model Approach for Radiochemical Structure Recognition](https://arxiv.org/abs/2612.36798) | arXiv | Dec 22, 2026 | - |





---

## 3. MLLMs for Protein

### 3.1 LLMs-Related Work
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [UniRep: Unified Rational Protein Engineering with Sequence-based Deep Representation Learning](https://www.nature.com/articles/s41592-019-0598-1) | Nature Methods | Oct 21, 2019 | [code](https://github.com/churchlab/UniRep) |
| [ProtTrans: Towards Cracking the Language of Life’s Code Through Self-Supervised Deep Learning and High Performance Computing](https://arxiv.org/abs/2007.06225) | IEEE TPAMI | Jul 13, 2021 | [code](https://github.com/agemagician/ProtTrans) |
| [ESM: Biological Structure and Function Emerge from Scaling Unsupervised Learning to 250 Million Protein Sequences](https://www.science.org/doi/10.1126/science.ade2574) | Science | Jan, 2023 | [code](https://github.com/facebookresearch/esm) |
| [MSA Transformer: Transformer Protein Language Models Are Unsupervised Structure Learners](https://www.biorxiv.org/content/10.1101/2021.02.12.430858v1) | bioRxiv | Feb 14, 2021 | [code](https://github.com/facebookresearch/esm/blob/main/esm/model/msa_transformer.py) |
| [TCR-BERT: Learning the Grammar of T-Cell Receptor Sequences with Self-Supervised Learning](https://www.biorxiv.org/content/10.1101/2021.11.18.469186v1) | bioRxiv | Nov 18, 2021 | [code](https://github.com/wukevin/tcr-bert) |
| [ProteinBERT: A Universal Deep-Learning Model of Protein Sequence and Function](https://pubmed.ncbi.nlm.nih.gov/35020807/) | Bioinformatics | Apr 12, 2022 | [code](https://github.com/nadavbra/protein_bert) |
| [AlphaFold2: Highly Accurate Protein Structure Prediction with Deep Learning](https://www.nature.com/articles/s41586-021-03819-2) | Nature | Jul 15, 2021 | [code](https://github.com/deepmind/alphafold) |
| [ESMFold: End-to-End Single-Sequence Protein Structure Prediction Using a Language Model](https://www.science.org/doi/10.1126/science.ade2574) | Science | Mar, 2023 | [code](https://github.com/facebookresearch/esm) |
| [ESM-IF1: Protein Sequence Design from Structure Using Inverse Folding Language Models](https://www.biorxiv.org/content/10.1101/2022.04.10.487779v1) | bioRxiv | Apr 10, 2022 | [code](https://github.com/facebookresearch/esm) |
| [GearNet: Geometric Graph Neural Network for Protein Representation Learning](https://arxiv.org/abs/2203.06125) | ICLR | Mar 11, 2022 | [code](https://github.com/DeepGraphLearning/GearNet) |
| [ProGen: Language Models of Protein Sequences at the Scale of Evolution Enable Accurate Structure and Function Prediction](https://www.nature.com/articles/s41587-022-01618-2) |  Nature Biotechnology | Jan 26, 2023 | [code](https://github.com/salesforce/progen) |
| [ProtGPT2: Deep Unsupervised Language Modeling for Protein Design](https://doi.org/10.1038/s41467-022-32007-7) | Nature Communications | Jul 27, 2022 | [code](https://github.com/nferruz/ProtGPT2) |
| [ProGen2: Exploring the Boundaries of Protein Language Models](https://arxiv.org/abs/2206.13517) | arXiv | Jun 27, 2022 | [code](https://github.com/salesforce/progen) |
| [IgLM: Infilling Language Models Enable Scalable Design of Antibodies](https://pubmed.ncbi.nlm.nih.gov/37909045/) | Cell | Nov 15, 2023 | [code](https://github.com/Graylab/IgLM) |
| [PALM-H3: Protein Language Model for Antibody Design and Optimization](https://www.nature.com/articles/s41467-024-50903-y) | Nature Communications | Aug 10, 2024 | [code](https://github.com/nyuolab/PALM-H3) |
### 3.2 MLLMs-Related Work
#### 3.2.1 Protein Sequence-Language Integration
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [ProteinDT: A Text-guided Protein Design Framework](https://www.nature.com/articles/s42256-025-01011-z) | Nature Machine Intelligence | Mar 27, 2025 | [code](https://github.com/chao1224/ProteinDT) |
| [ProtT3: Protein-to-Text and Text-to-Protein Generation with Language Models](https://aclanthology.org/2024.acl-long.324/) | ACL | May 21, 2024 | [code](https://github.com/acharkq/ProtT3) |
| [ProtCLIP: Contrastive Language–Protein Pre-training for Protein Representation Learning](https://ojs.aaai.org/index.php/AAAI/article/view/34456/36611) | AAAI | Dec 28, 2024 | [code](https://github.com/diaoshaoyou/ProtCLIP) |
| [OntoProtein: Protein Pretraining with Ontology-based Knowledge](https://arxiv.org/abs/2201.11147) | ICLR 2022 | Jan 23, 2022 | [code](https://github.com/zjunlp/OntoProtein) |
| [BioMedGPT: A Generalist Vision–Language Foundation Model for Biomedical Tasks](https://arxiv.org/abs/2308.09442) | arXiv | Aug 18, 2023 | - |
| [ProtLLM: Large Language Models for Protein Representation and Reasoning](https://arxiv.org/abs/2403.07920) | arXiv | Feb 28, 2024 | [code](https://github.com/ProtLLM/ProtLLM) |
| [ProLLaMA: Protein Large Language Model for Sequence Understanding and Generation](https://arxiv.org/abs/2402.16445) | arXiv | Feb 26, 2024 | [code](https://github.com/PKU-YuanGroup/ProLLaMA) |
| [InstructProtein: Aligning Protein Language Models with Natural Language Instructions](https://aclanthology.org/2024.acl-long.62/) | ACL | Aug, 2024 | [code](https://github.com/HICAI-ZJU/InstructProtein) |
| [ESM-AA: Large Language Models for Amino Acid Sequence Modeling and Generation](https://arxiv.org/abs/2403.12995) | ICML | Mar 20, 2024 | [code](https://github.com/zhengkangjie/ESM-AA) |
| [BioT5: Pretrained Text-to-Text Transformer for Biomedical Natural Language Processing](https://aclanthology.org/2023.emnlp-main.70.pdf) | EMNLP | Dec, 2023 | [code](https://github.com/QizhiPei/BioT5) |
| [BioT5+: A Unified Text-to-Text Framework for Biomedical Natural Language Processing](https://aclanthology.org/2024.findings-acl.71/) | Findings of ACL | Aug, 2024 | [code](https://github.com/QizhiPei/BioT5) |
| [Galactica: A Large Language Model for Science](https://arxiv.org/abs/2211.09085) | arXiv | Nov 16, 2022 | [code](https://github.com/paperswithcode/galai) |



#### 3.2.2 Protein Structure-Sequence-Language Integration
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [ESM3: Simulating 500 Million Years of Protein Evolution with a Language Model](https://www.science.org/doi/10.1126/science.ads0018) | Science | Jan 16, 2025 | - |
| [ProseLM: Protein Structure and Sequence Language Model for Unified Protein Representation Learning](https://www.biorxiv.org/content/10.1101/2024.08.03.606485v1) | bioRXiv | Aug 3, 2024 | [code](https://github.com/Profluent-AI/proseLM-public) |
| [SaProt: Protein Language Modeling with Structure-aware Tokens](https://www.biorxiv.org/content/10.1101/2023.10.01.560349v3) | bioRXiv | Oct 1, 2023 | [code](https://github.com/westlake-repl/SaProt) |
| [FoldToken: Learning Protein Fold Representations via Discrete Tokenization](https://arxiv.org/abs/2403.09673) | arXiv | Feb 4, 2024 | [code](https://github.com/A4Bio/FoldToken_open) |
| [EvoLa: Evolutionary Language Models for Protein Representation and Generation](https://www.biorxiv.org/content/10.1101/2025.01.05.630192v1) | biRXiv | Jan 5, 2025 | - |
| [DPLM-2: A Multimodal Diffusion Protein Language Model](https://openreview.net/forum?id=5z9GjHgerY) | ICLR 2025 | Oct 17, 2024 | [code](https://github.com/bytedance/dplm) |
| [ProTokens: Structure-aware Tokenization for Protein Language Modeling](https://www.biorxiv.org/content/10.1101/2023.11.27.568722v2) | bioRXiv | Nov 27, 2023 | - |
| [ProSST: Protein Sequence-Structure Transformer for Unified Protein Modeling](https://www.biorxiv.org/content/10.1101/2024.04.15.589672v2) | bioRXiv | Apr 15, 2024 | [code](https://github.com/openmedlab/ProSST) |
| [ProteinGPT: Large Language Models for Protein Structure and Function Generation](https://arxiv.org/abs/2408.11363) | arXiv | Aug 21, 2024 | [code](https://github.com/OviaLabs/ProteinGPT) |
| [ProtChatGPT: A Large Language Model Framework for Protein Knowledge Understanding and Generation](https://arxiv.org/abs/2402.09649) | arXiv | Feb 15, 2024 | - |
| [STELLA: Structure-Enhanced Large Language Model for Protein Modeling](https://arxiv.org/abs/2506.03800) | arXiv | Jun 4, 2025 | - |
| [InstructBioMol: Instruction-Tuned Multimodal Language Models for Biomolecular Understanding](https://arxiv.org/abs/2410.07919) | arXiv | Oct 10, 2024 | [code](https://github.com/HICAI-ZJU/InstructBioMol) |
| [MULAN: Multimodal Protein Language Model for Sequence and Structure Encoding](https://openreview.net/forum?id=uXLXq4ugAy) | OpenReview (ICLR 2025 submission) | Sep 26, 2024 | - |
| [Prot2Chat: Protein Large Language Model with Early Fusion of Text, Sequence, and Structure](https://academic.oup.com/bioinformatics/article/41/8/btaf396/8215464) | Bioinformatics | 2025 | [code](https://github.com/wangzc1233/Prot2Chat) |
| [ProTeX: Structure-In-Context Reasoning and Editing of Proteins with Large Language Models](https://arxiv.org/abs/2503.08179) | arXiv | Mar 11, 2025 | - |
| [Understanding Protein Function with a Multimodal Retrieval-Augmented Foundation Model (PoET-2)](https://openreview.net/forum?id=fKerD2AQai) | NeurIPS 2025 | Sep 18, 2025 | [code](https://github.com/OpenProteinAI/PoET-2) |
| [A Trimodal Protein Language Model Enables Advanced Protein Searches (ProTrek)](https://www.nature.com/articles/s41587-025-02836-0) | Nature Biotechnology | Oct 2, 2025 | [code](https://github.com/westlake-repl/ProTrek) |
| [Unlocking Multimodal Protein Language Models at Inference Time](https://arxiv.org/abs/2608.25855) | EMNLP 2026 | Aug 26, 2026 | - |
| [Trion-1: Unifying Language, Protein Sequence, and Structure with Diffusion Language Models](https://arxiv.org/abs/2610.31215) | arXiv | Oct 22, 2026 | - |

#### 3.2.3 Protein Interactions and Specialized Applications
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [BioBridge: Bridging Biomedical Foundation Models via Knowledge Graphs for Multimodal Biological Understanding](https://arxiv.org/abs/2310.03320) | arXiv | Oct 5, 2023 | [code](https://github.com/RyanWangZf/BioBridge) |
| [MolBind: Multimodal Learning for Molecular Binding Prediction](https://arxiv.org/abs/2403.08167) | ariXiv | Mar 13, 2024 | [code](https://github.com/amelie-iska/MolBind) |
| [LLAPA: Large Language Models Meet Protein–Protein Interaction Prediction](https://aclanthology.org/2025.acl-long.554.pdf) | ACL | 2025 | [code](https://github.com/HHW-zhou/LLAPA) |
| [BioTranslator: Cross-modal Translation for Integrative Biomedical Representation Learning](https://www.nature.com/articles/s41467-023-36476-2) | Nature Communications | Feb 10, 2023 | [code](https://github.com/HanwenXuTHU/BioTranslatorProject) |
---

## 4. MLLMs for Materials


### 4.1 LLMs-Related Work
|  Title  |   Venue  |   Date   |   Code   |
|:--------|:--------:|:--------:|:--------:|
| [Crystal Structure Generation with Autoregressive Large Language Modeling](https://arxiv.org/abs/2307.04340) | arXiv | Jul 10, 2023 | [code](https://github.com/lantunes/CrystaLLM) |
| [Fine-Tuned Language Models Generate Stable Inorganic Materials as Text](https://arxiv.org/abs/2402.04379) | arXiv | Feb 6, 2024 | [code](https://github.com/facebookresearch/crystal-text-llm) |
| [FlowLLM: Flow Matching for Material Generation with Large Language Models as Base Distributions](https://arxiv.org/abs/2410.23405) | arXiv | Oct 30, 2024 | [code](https://github.com/facebookresearch/flowmm) |
| [Invariant Tokenization of Crystalline Materials for Language Model Enabled Generation](https://openreview.net/forum?id=18FGRNd0wZ) | NeurIPS 2024 | Sep 25, 2024 | [code](https://github.com/divelab/AIRS/tree/main/OpenMat/Mat2Seq) |
| [LLMatDesign: Autonomous Materials Discovery with Large Language Models](https://arxiv.org/abs/2406.13163) | arXiv | Jun 19, 2024 | [code](https://github.com/Fung-Lab/LLMatDesign) |
| [MechGPT, a Language-Based Strategy for Mechanics and Materials Modeling That Connects Knowledge Across Scales, Disciplines, and Modalities](https://arxiv.org/abs/2310.10445) | arXiv | Oct 16, 2023 | - |
| [Leveraging Large Language Models for Explaining Material Synthesis Mechanisms: The Foundation of Materials Discovery](https://arxiv.org/html/2407.08922v1) | NeurIPS 2024 AI4Mat Workshop | Jul 12, 2024 | [code](https://github.com/Dandelionym/llm_for_mechanisms) |
| [Large language models for material property predictions: elastic constant tensor prediction and materials design](https://arxiv.org/abs/2411.12280) | arXiv | Nov 19, 2024 | [code](https://github.com/Grenzlinie/ElaTBot) |
| [MaScQA: investigating materials science knowledge of large language models](https://pubs.rsc.org/en/content/articlelanding/2024/dd/d3dd00188a) | Digital Discovery | Dec 20, 2023 | [code](https://github.com/M3RG-IITD/MaScQA) |
| [Large-language models: The game-changers for materials science research](https://www.sciencedirect.com/science/article/pii/S2949747724000344) | Artificial Intelligence Chemistry | Aug 2024 | - |
| [Material transformers: deep learning language models for generative materials design](https://ui.adsabs.harvard.edu/abs/2023MLS%26T...4a5001F/abstract) | Machine Learning: Science and Technology | Jan 5, 2023 | [code](https://github.com/usccolumbia/mtransformer) |
| [LLaMP: Large Language Model Made Powerful for High-fidelity Materials Knowledge Retrieval and Distillation](https://arxiv.org/abs/2401.17244) | arXiv | Jan 30, 2024 | [code](https://github.com/chiang-yuan/llamp) |
| [34 Examples of LLM Applications in Materials Science and Chemistry: Towards Automation, Assistants, Agents, and Accelerated Scientific Discovery](https://arxiv.org/abs/2505.03049) | arXiv | May 5, 2025 | [code](https://llmhackathon.github.io/projects/) |
| [Reflections from the 2024 Large Language Model (LLM) Hackathon for Applications in Materials Science and Chemistry](https://arxiv.org/abs/2411.15221) | arXiv | Nov 20, 2024 | [code](https://llmhackathon.github.io/projects/) |
| [AtomAgents: Alloy design and discovery through physics-aware multi-modal multi-agent artificial intelligence](https://arxiv.org/abs/2407.10022) | arXiv | Jul 13, 2024 | [code](https://github.com/lamm-mit/AtomAgents) |
| [From Tokens to Materials: Leveraging Language Models for Scientific Discovery](https://arxiv.org/abs/2410.16165) | arXiv | Oct 21, 2024 | [code](https://github.com/MasterAI-EAM/MatEmbedding) |
| [Accelerating scientific discovery with generative knowledge extraction, graph-based representation, and multimodal intelligent graph reasoning](https://arxiv.org/abs/2403.11996) | arXiv | Mar 18, 2024 | [code](https://github.com/lamm-mit/GraphReasoning) |
| [MatExpert: Decomposing Materials Discovery by Mimicking Human Experts](https://arxiv.org/abs/2410.21317) | arXiv | Oct 26, 2024 | [code](https://github.com/BangLab-UdeM-Mila/MatExpert) |
| [Evaluating the performance and robustness of LLMs in materials science Q&A and property predictions](https://arxiv.org/abs/2409.14572) | arXiv | Sep 22, 2024 | - |
| [An LLM Agent for End-to-End Computational Materials Discovery](https://arxiv.org/abs/2608.20434) | arXiv | Aug 20, 2026 | - |
| [VortexChat: An Agentic Framework for Autonomous Multi-objective Integrated Photonic Design](https://arxiv.org/abs/2608.20688) | arXiv | Aug 21, 2026 | - |





### 4.2 MLLMs-Related Work
| Title | Venue | Date | Code |
|:--------|:--------:|:--------:|:--------:|
| [Physics as the Label for Measuring and Correcting Materials Reasoning in Multimodal Models](https://arxiv.org/abs/2609.12181) | arXiv | Sep 10, 2026 | - |
| [MatVerse: A Foundation Model for Materials Science](https://arxiv.org/abs/2611.25651) | arXiv | Nov 19, 2026 | - |
| [A Site-Resolved Representation for Language-Model Reasoning on Large Crystals](https://arxiv.org/abs/2612.30272) | arXiv | Dec 18, 2026 | - |
| [Hypothesis-Driven Autonomous Materials Synthesis with Multimodal LLM Agents](https://arxiv.org/abs/2609.18598) | arXiv | Sep 16, 2026 | - |
| [Multi-modal conditional diffusion model using signed distance functions for metal-organic frameworks generation](https://www.nature.com/articles/s41467-024-55390-9) | Nature Communications | Jul 5, 2024 | [code](https://github.com/parkjunkil/MOFFUSION) |
| [GenMS: Generative Hierarchical Materials Search](https://arxiv.org/abs/2409.06762) | NeurIPS 2024 | Sep 10, 2024 | - |
| [Probing the Limitations of Multimodal Language Models for Chemistry and Materials Research (MaCBench)](https://www.nature.com/articles/s43588-025-00836-3) | Nature Computational Science | Aug 11, 2025 | [code](https://github.com/lamalab-org/mac-bench) |
| [A Multimodal Large Language Model for Materials Science (MatterChat)](https://www.nature.com/articles/s42256-026-01214-y) | Nature Machine Intelligence | Apr 24, 2026 | [code](https://zenodo.org/records/18735881) |
| [LLM-Fusion: A Novel Multimodal Fusion Model for Accelerated Material Discovery](https://arxiv.org/abs/2503.01022) | AAAI 2025 Workshop (AI2ASE) | Mar 2, 2025 | - |
| [Multimodal Foundation Models for Material Property Prediction and Discovery](https://arxiv.org/abs/2312.00111) | Newton | Nov 30, 2023 | [code](https://github.com/vmoro1/multimat) |
| [Automating alloy design and discovery with physics-aware multimodal multiagent AI](https://www.pnas.org/doi/10.1073/pnas.2414074122) | PNAS | Jan 24, 2025 | [code](https://github.com/lamm-mit/AtomAgents) |
| [Multimodal Machine Learning for Materials Science: Discovery of Novel Li-Ion Solid Electrolytes](https://pubs.acs.org/doi/10.1021/acs.chemmater.4c02257) | Chemistry of Materials | Nov 29, 2024 | [code](https://github.com/shenggong1996/COSNet) |
| [TDCM25: A Multi-Modal Multi-Task Benchmark for Temperature-Dependent Crystalline Materials](https://openreview.net/forum?id=bNB5SQTqKL) | AI4Mat-ICLR 2025 | Mar 3, 2025 | [code](https://github.com/KurbanIntelligenceLab/TDCM25) |
| [Beyond Atomic Geometry Representations in Materials Science: A Human-in-the-Loop Multimodal Framework](https://arxiv.org/abs/2506.00302) | arXiv | May 30, 2025 | [code](https://github.com/KurbanIntelligenceLab/MultiCrystalSpectrumSet) |
| [Can Multimodal LLMs See Materials Clearly? A Multimodal Benchmark on Materials Characterization](https://arxiv.org/abs/2509.09307) | arXiv | Sep 11, 2025 | [code](https://github.com/FreedomIntelligence/MatCha) |
| [L²M³OF: A Large Language Multimodal Model for Metal-Organic Frameworks](https://arxiv.org/abs/2510.20976) | arXiv | Oct 23, 2025 | - |
| [ICDAR 2026 Competition on Information Extraction from Atomic Layer Deposition/Etching (ALD/E) Scientific Figures](https://arxiv.org/abs/2607.26848) | ICDAR 2026 | Jul 29, 2026 | [code](https://github.com/sciknoworg/sci-imageminer) |






---

## 5. MLLMs for Genomics

### 5.1 LLMs-Related Work
|  Title  |   Category  |   Venue  |   Date   |   Code   |
|:--------|:----------:|:--------:|:--------:|:--------:|
| [GexMolGen: Cross-modal Generation of Hit-like Molecules via Large Language Model Encoding of Gene Expression Signatures](https://www.biorxiv.org/content/10.1101/2023.11.11.566725v4) | Gene Expression Analysis | Briefings in Bioinformatics | Nov 11, 2023 | [code](https://github.com/Bunnybeibei/GexMolGen) |
| [GeneGPT: Augmenting Large Language Models with Domain Tools for Improved Access to Biomedical Information](https://pubmed.ncbi.nlm.nih.gov/38341654/) | Gene QA | Bioinformatics | Feb 1, 2024 | [code](https://github.com/ncbi/GeneGPT) |
| [GeneT: Genetic Transformer for Rapid and Accurate Identification of Causative Variants in Rare Genetic Diseases](https://www.medrxiv.org/content/10.1101/2024.07.18.24310666v1) | Variant Discovery | medRxiv | Jul 18, 2024 | - |
| [A Large Language Model Framework for Literature-based Disease–Gene Association Prediction](https://pubmed.ncbi.nlm.nih.gov/39998433/) | Gene Prediction | Briefings in Bioinformatics | Nov 22, 2024 | – |
| [Cancer Gene Identification through Integrating Causal Prompting Large Language Model with Omics Data-Driven Causal Inference](https://academic.oup.com/bib/article/26/2/bbaf113/8071687) | Cancer Gene Discovery | Briefings in Bioinformatics | Mar 12, 2025 | – |
| [Qwendy: Gene Regulatory Network Inference Enhanced by Large Language Model and Transformer](https://www.biorxiv.org/content/10.1101/2025.02.22.639640v1) | Regulatory Inference | bioRxiv | Feb 22, 2025 | – |
| [FGeneBERT: Function-Driven Pre-trained Gene Language Model for Metagenomics](https://arxiv.org/abs/2402.16901) | Gene Function Prediction | arXiv | Feb 24, 2024 | – |
| [Integrating Unsupervised Language Model with Triplet Neural Networks for Protein Gene Ontology Prediction](https://pubmed.ncbi.nlm.nih.gov/36548439/) | Protein Function Prediction | Bioinformatics | Dec 22, 2022 | – |
| [GenoLLM: A Large Language Model Framework for Genomic Analysis and Reasoning](https://www.biorxiv.org/content/10.1101/2024.02.26.581496v1) | Multi-task | bioRxiv | Feb 26, 2024 | [code](https://github.com/Huatsing-Lau/GenoLLM) |
| [GenATator: De Novo Gene Annotation with DNA Language Models](https://openreview.net/forum?id=sla2edDxc3) | Gene Annotation | ICLR 2025 Workshop | Mar 5, 2025 | – |

### 5.2 MLLMs-Related Work
|  Title  |   Category  |   Venue  |   Date   |   Code   |
|:--------|:----------:|:--------:|:--------:|:--------:|
| [GeneChat: A Multimodal Large Language Model for Gene Function Prediction and Biological Knowledge Discovery](https://www.biorxiv.org/content/10.1101/2025.06.05.658031v1) | Function Prediction | bioRxiv | Jun 5, 2025 | [code](https://github.com/Shashi-Sekar/GeneChat) |
| [ChatNT: A Multimodal Foundation Model for Nucleotide Sequence Understanding and Reasoning](https://www.nature.com/articles/s42256-025-01047-1) | Multi-task | Nature Machine Intelligence | Jun 6, 2025 | [code](https://huggingface.co/InstaDeepAI/ChatNT) |
| [LLaMA-Gene: Large Language Models for Interpretable Genomic Analysis](https://arxiv.org/abs/2412.00471) | Multi-task | arXiv | Nov 30, 2024 | [code](https://github.com/maris205/llama-gene) |
| [OmniCellTOSG: A Multimodal Large Language Model for Single-Cell Omics Reasoning and Generation](https://arxiv.org/abs/2504.02148) | Multi-task | arXiv | Apr 2, 2025 | [code](https://github.com/FuhaiLiAiLab/OmniCellTOSG) |
| [Geneverse: A Large Language Model Framework for Multimodal Genomics Reasoning](https://arxiv.org/abs/2406.15534) | Multi-task | arXiv | Jul 21, 2024 | [code](https://github.com/HelloWorldLTY/Geneverse) |
| [GenoMAS: A Multimodal Artificial Intelligence System for Gene Expression Analysis](https://arxiv.org/abs/2507.21035) | Gene Expression Analysis | arXiv | Jul 8, 2025 | [code](https://github.com/GenomicsAI/GenoMAS) |
| [cGSA: Context-aware Gene Set Analysis with Large Language Models](https://arxiv.org/abs/2506.04303) | Gene Expression Analysis | arXiv | Jun 4, 2025 | - |
| [GTA: Gene Transformer Architecture for Integrative Transcriptomic Analysis](https://arxiv.org/abs/2410.01858) | Gene Expression Analysis | arXiv | Oct 2, 2024 | - |
| [LLM4GRN: Large Language Models for Gene Regulatory Network Inference](https://arxiv.org/abs/2410.15828) | Regulatory | arXiv | Oct 21, 2024 | - |
| [GeneBERT: A Pretrained Model for Gene Regulatory Sequence Analysis](https://arxiv.org/abs/2110.05231) | Regulatory | arXiv | Oct 11, 2021 | - |
| [GeneCompass: Deciphering Gene Regulatory Networks with Foundation Models](https://www.biorxiv.org/content/10.1101/2023.09.26.559542v1) | Regulatory | bioRxiv | Sep 28, 2023 | [code](https://github.com/xCompass-AI/GeneCompass) |
| [Multimodal Language Modeling for High-Accuracy Single Cell Transcriptomics Analysis and Generation (scMMGPT)](https://arxiv.org/abs/2503.09427) | Single-cell / Cell–Text | arXiv | Mar 12, 2025 | - |
| [Scaling Large Language Models for Next-Generation Single-Cell Analysis (C2S-Scale)](https://www.biorxiv.org/content/10.1101/2025.04.14.648850v4) | Single-cell / Cell–Text | bioRxiv | Apr 14, 2025 | [code](https://github.com/vandijklab/cell2sentence) |
| [Multi-modal Single-Cell Foundation Models via Dynamic Token Adaptation](https://arxiv.org/abs/2504.13049) | Single-cell / DNA–RNA | arXiv | Apr 17, 2025 | - |
| [BioReason: Incentivizing Multimodal Biological Reasoning within a DNA-LLM Model](https://arxiv.org/abs/2505.23579) | Genomic Reasoning | NeurIPS 2025 | May 29, 2025 | [code](https://github.com/bowang-lab/BioReason) |
| [Multimodal Learning Enables Chat-based Exploration of Single-cell Data (CellWhisperer)](https://www.nature.com/articles/s41587-025-02857-9) | Single-cell / Cell–Text | Nature Biotechnology | Nov 11, 2025 | [code](https://github.com/epigen/CellWhisperer) |
| [VINTER: A Generative Vision–Language Model for Annotating and Interrogating Spatial Tissues](https://doi.org/10.64898/2026.10.01.752251) | Spatial transcriptomics / Histology–Gene Expression | bioRxiv | Oct 2026 | - |
| [VGL-stGen: Learning a Shared Multimodal Model for Lung Histology and Spatial Transcriptomics](https://arxiv.org/abs/2610.28266) | Spatial transcriptomics / Histology–Gene Expression | arXiv | Oct 20, 2026 | - |
| [Language as the Interface: Foundation-Model Contrastive Learning Links Transcriptomes and Electrophysiology](https://arxiv.org/abs/2609.37024) | Transcriptomics / Electrophysiology | arXiv | Sep 29, 2026 | - |

---

## 6. General Scientific MLLMs & Benchmarks

This section collects domain-general scientific multimodal models, datasets, and evaluation environments that span multiple scientific disciplines.

| Title | Venue | Date | Code / Project |
|:--------|:--------:|:--------:|:--------:|
| [Multimodal ArXiv: A Dataset for Improving Scientific Comprehension of Large Vision-Language Models](https://aclanthology.org/2024.acl-long.775/) | ACL 2024 | Mar 1, 2024 | [project](https://mm-arxiv.github.io/) |
| [Scientists' First Exam: Probing Cognitive Abilities of MLLM via Perception, Understanding, and Reasoning](https://arxiv.org/abs/2506.10521) | NeurIPS 2025 Datasets & Benchmarks | Jun 12, 2025 | - |
| [ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows](https://openreview.net/forum?id=CTtuhMeU5e) | WCUA 2025 Oral | Jun 8, 2025 | - |
| [Intern-S1: A Scientific Multimodal Foundation Model](https://arxiv.org/abs/2508.15763) | arXiv | Aug 21, 2025 | [code](https://github.com/InternLM/Intern-S1) |
| [Innovator-VL: A Multimodal Large Language Model for Scientific Discovery](https://arxiv.org/abs/2601.19325) | arXiv | Jan 27, 2026 | [code](https://github.com/InnovatorLM/Innovator-VL) |
| [Towards Multimodal Data-Driven Scientific Discovery Powered by LLM Agents](https://openreview.net/forum?id=kZHSvETWdi) | ICLR 2026 | 2026 | - |
| [S1-VL: Scientific Multimodal Reasoning Model with Thinking-with-Images](https://arxiv.org/abs/2604.21409) | arXiv | Apr 23, 2026 | - |
| [SciFigPlag-Bench: A Benchmark for Provenance-Aware Scientific Figure Plagiarism Detection](https://arxiv.org/abs/2607.29124) | arXiv | Jul 31, 2026 | [dataset](https://huggingface.co/datasets/FreeLand123/SciFigPlag-Bench) |
| [SeekBrain: An Autonomous Multi-Agent System for Accelerating Neuroscience Discovery](https://arxiv.org/abs/2607.29347) | arXiv | Jul 31, 2026 | [code](https://github.com/AI4NeuroLab/SeekBrain) |
| [XRF-to-Optical Field-of-View Localization with Vision Language Models](https://arxiv.org/abs/2608.18309) | arXiv | Aug 18, 2026 | - |
| [Teach a Molmo2Fish: Towards Interactive Fish Tracking with Natural Language Guidance](https://arxiv.org/abs/2608.18602) | ECCV 2026 CV4Ecology Workshop | Aug 19, 2026 | [code](https://github.com/tidalove/molmo2fish) |
| [VIALS: A Benchmark for Visual Interpretation of Artifacts in the Life Sciences](https://arxiv.org/abs/2608.21357) | arXiv | Aug 21, 2026 | [dataset](https://huggingface.co/datasets/elainelau-hs/VIALS) |
| [SciFigQual-Bench: Scientific Figure Quality Assessment with Manuscript-Linked Context](https://arxiv.org/abs/2607.27084) | arXiv | Jul 29, 2026 | - |
| [How Do VLMs Behave When Blind or Misled? Behavioral Evaluation of VLMs on Scientific Figures](https://arxiv.org/abs/2608.13267) | arXiv | Aug 13, 2026 | - |
| [Code as Representation: A Compilable Parsing Paradigm for Academic Documents](https://arxiv.org/abs/2608.17550) | arXiv | Aug 18, 2026 | [code](https://github.com/AriKing11/CADP-Bench) |
| [Sci-MMR: Benchmarking Multi-Step Evidence-Grounded Scientific Reasoning in Multimodal Agents](https://arxiv.org/abs/2609.11243) | arXiv | Sep 10, 2026 | - |
| [SciFigBench: A Benchmark for Scientific Method Figure Understanding](https://arxiv.org/abs/2610.27087) | arXiv | Oct 19, 2026 | - |
| [RoSci: Exploring Robustness in Science VLMs](https://arxiv.org/abs/2611.27750) | arXiv | Nov 20, 2026 | - |
| [Diagram-MMU: A Multi-Modal Benchmark for Scientific Diagrams](https://arxiv.org/abs/2608.12262) | arXiv | Aug 12, 2026 | - |
| [LifeSciBench: Evaluating Language Models on Realistic, Expert-Level Tasks in the Life Sciences](https://doi.org/10.64898/2026.08.13.744657) | bioRxiv | Aug 2026 | - |
| [EdiTikZ: Scientific Figure Editing from Revision Trajectories](https://arxiv.org/abs/2609.01409) | arXiv | Sep 1, 2026 | - |
| [Vision-Language Agents for Active Perception in Optics Laboratories](https://arxiv.org/abs/2609.32918) | arXiv | Sep 26, 2026 | - |
| [Can AI Do Visually Grounded Scientific Reasoning in Counterfactual Worlds?](https://arxiv.org/abs/2612.11521) | arXiv | Dec 7, 2026 | [project](https://cosmos-sci.github.io/) |
| [Benchmarking Vision-Language Models on Synapse and Neuron Proofreading in Connectomics](https://arxiv.org/abs/2609.36492) | arXiv | Sep 29, 2026 | - |
| [FigArchitect: Multimodal Agent Policies for Native Editable Scientific Figure Generation](https://arxiv.org/abs/2612.16979) | arXiv | Dec 10, 2026 | - |
| [SciFigAlign: Scoring Scientific Figures by Fine-tuned Alignment of Visuals with Manuscript Evidence](https://arxiv.org/abs/2607.27066) | arXiv | Jul 29, 2026 | - |
| [LongEarth-R1: Benchmarking and Aligning Vision-Language Models for Long-Horizon Earth Observation Reasoning](https://arxiv.org/abs/2608.13344) | arXiv | Aug 13, 2026 | - |
| [From Terminology to Diagrams: Visual-Instruction Generation for Scientific Diagram Understanding](https://arxiv.org/abs/2609.00948) | arXiv | Sep 1, 2026 | - |
| [HelioBench: A Multispectral Remote Sensing Vision-Language Benchmark for Photovoltaic Assessment and Energy Reasoning](https://arxiv.org/abs/2612.24001) | arXiv | Dec 15, 2026 | - |
| [RSVideo: Are Your Vision-Language Models Ready for Remote Sensing Videos?](https://arxiv.org/abs/2608.02039) | arXiv | Aug 3, 2026 | - |
| [Selective Tool Use for Agentic Change Visual Question Answering in Remote Sensing](https://arxiv.org/abs/2609.14523) | arXiv | Sep 13, 2026 | - |
| [SciGenesis: Building Executable Scientific Worlds for Embodied Intelligence](https://arxiv.org/abs/2611.36784) | arXiv | Nov 27, 2026 | - |
| [Evaluating and Improving Concept Prediction Models for Histopathological Discovery](https://arxiv.org/abs/2612.02224) | arXiv | Dec 1, 2026 | - |
| [Rethinking Domain Specialization for Open-Ended Scientific Reasoning in Astronomy Language Models](https://arxiv.org/abs/2609.17644) | arXiv | Sep 15, 2026 | - |
| [WILSON: A Pathology Foundation Model Framework for Patient-Level Analysis and Diagnostic Text Generation](https://arxiv.org/abs/2609.25123) | arXiv | Sep 20, 2026 | - |
| [How Finely Can Vision-Language Models See Biology? Bio-VQA: A Benchmark for Taxonomic, Morphological, Spatial and Individual Reasoning](https://arxiv.org/abs/2611.05559) | arXiv | Nov 3, 2026 | - |
| [RICapBench: A Fine-Grained Visual Understanding Benchmark Dataset for Vision-Language Models in Remote Sensing](https://arxiv.org/abs/2611.16413) | arXiv | Nov 12, 2026 | - |
| [Towards True Multispectral Vision-Language Models for Earth Observation](https://arxiv.org/abs/2611.40970) | arXiv | Nov 30, 2026 | - |
| [BIABench: Evaluating AI Agents on Real-World Bioimage Analysis Tasks](https://arxiv.org/abs/2609.34274) | arXiv | Sep 28, 2026 | - |
| [CellTrack-Bench: Microscopic Cell Tracking Benchmark for Vision-Language Models](https://arxiv.org/abs/2610.31566) | arXiv | Oct 22, 2026 | - |
| [PathJev: Decision-Native Vision-Language Modelling for Histopathology](https://arxiv.org/abs/2610.32478) | arXiv | Oct 23, 2026 | - |
| [BEAKER: An Expert-Curated Benchmark for Embodied Brains in Self-Driving Chemical Laboratories](https://arxiv.org/abs/2611.06911) | arXiv | Nov 4, 2026 | - |
| [Leveraging Ecological Context in Biological Foundation Models at Scale](https://arxiv.org/abs/2612.03568) | arXiv | Dec 2, 2026 | - |
| [New Evidence, Same Choice: Testing Physical Experiment Selection in Vision Language Models](https://arxiv.org/abs/2609.11022) | arXiv | Sep 10, 2026 | - |
| [ReFigBench: Benchmarking Scientific Figure Reconstruction as Editable PowerPoint Artifacts](https://arxiv.org/abs/2609.18844) | arXiv | Sep 16, 2026 | - |
| [A Vision-Language Model as a Teacher for Bird Vocalization Detection](https://doi.org/10.64898/2026.09.23.753955) | bioRxiv | Sep 25, 2026 | - |
| [EarthAlign: Learning Language-Aligned Representations of Earth System Data](https://arxiv.org/abs/2610.14624) | arXiv | Oct 10, 2026 | - |
| [MeasureTwin: Diagnosing the Knowing-Doing Gap of Multimodal LLMs in Scientific Figure Measurement](https://arxiv.org/abs/2612.32751) | arXiv | Dec 20, 2026 | - |
| [PathView-Bench: Can Multimodal Large Language Models Achieve Fine-grained Multiscale Understanding of Pathology Images?](https://arxiv.org/abs/2607.28318) | arXiv | Jul 30, 2026 | - |
| [Can Edge-Deployable Vision-Language Models Identify Species?](https://arxiv.org/abs/2609.11916) | arXiv | Sep 10, 2026 | - |
| [Decoding the Disaster: Multi-Task Geospatial Reasoning with Vision-Language Models and Crowdsourced Imagery for Disaster Mapping](https://arxiv.org/abs/2610.00302) | arXiv | Sep 28, 2026 | - |
| [PathLang: A Language-Centered Benchmark for Vision-Language Models in Computational Pathology](https://arxiv.org/abs/2610.11329) | arXiv | Oct 8, 2026 | - |
| [Benchmark Accuracy Conceals Visual and Textual Vulnerabilities in Vision-Language Models for Pathology](https://arxiv.org/abs/2612.36374) | arXiv | Dec 22, 2026 | - |
| [LabOPBench: A Multimodal Benchmark for Evidence-Grounded Laboratory Decision Making](https://arxiv.org/abs/2610.19780) | arXiv | Oct 14, 2026 | - |
| [MarineEVT: Advancing Event-Centric Marine Video Understanding via Visual Tool Reasoning](https://arxiv.org/abs/2607.24064) | arXiv | Jul 27, 2026 | - |
| [Generalist VLMs Are (Almost) Natural Earth Observers](https://arxiv.org/abs/2612.06651) | arXiv | Dec 4, 2026 | - |
| [OmniPathBench: A Comprehensive Benchmark for Pathology MLLMs Across Visual Modalities and Clinical Tasks](https://arxiv.org/abs/2612.16976) | arXiv | Dec 10, 2026 | - |
| [Agentic Visual Retrieval-Augmented Generation for Evidence-Grounded Land-Use Characterization](https://arxiv.org/abs/2612.24630) | arXiv | Dec 15, 2026 | - |
| [A Pathway to General-Purpose Scientific AI: Multimodal Comprehension of Scientific Images](https://arxiv.org/abs/2608.14075) | arXiv | Aug 14, 2026 | - |
| [DamageScope: Vision-Language Retrieval at Scale for Disaster Damage Assessment from Satellite Imagery](https://arxiv.org/abs/2608.21529) | arXiv | Aug 21, 2026 | - |
| [From Pixels to Hierarchical Sequences: Quadtree Mask Encoding for Vision-Language Binary Change Detection](https://arxiv.org/abs/2609.09876) | arXiv | Sep 9, 2026 | - |
| [CaseScope: A Multi-Field Benchmark for Case-Level Pathology Diagnosis with Multimodal LLMs](https://arxiv.org/abs/2611.15325) | arXiv | Nov 11, 2026 | - |
| [SciFig2Data: A Workflow for Recovering Structured Data from Scientific Figures](https://arxiv.org/abs/2611.31787) | arXiv | Nov 24, 2026 | - |
| [OmniPhys: A Unified Multimodal Benchmark for Physics Understanding and Generation from Chinese Educational Corpora](https://arxiv.org/abs/2608.25398) | arXiv | Aug 26, 2026 | - |
| [PhysFieldBench: Can Multimodal Models Understand Physical Fields?](https://arxiv.org/abs/2609.34072) | arXiv | Sep 28, 2026 | - |
| [InSitu-Bench: Benchmarking MLLMs for In-Situ Scientific Process Understanding](https://arxiv.org/abs/2612.08676) | arXiv | Dec 5, 2026 | - |
| [SciQNet: Two-Stage Multimodal Adaptation for Scientific Image Quality Assessment](https://arxiv.org/abs/2608.05691) | arXiv | Aug 6, 2026 | - |
| [OmniClimate-TC: Physics-Aware Visual Abstractions for Multimedia Reasoning over Tropical Cyclones](https://arxiv.org/abs/2608.29661) | arXiv | Aug 30, 2026 | - |
| [CamAgent: An LLM-Agent Framework for Multi-Species Camera-Trap Workflows](https://arxiv.org/abs/2609.39112) | arXiv | Sep 30, 2026 | - |
| [Integrating Simulation and Chain-of-Thought Reasoning in Multimodal-Language Models for Physical Reasoning](https://arxiv.org/abs/2610.19441) | arXiv | Oct 14, 2026 | - |
| [Agentic Proofreading for Live-Cell Microscopy Tracking](https://arxiv.org/abs/2612.30657) | arXiv | Dec 18, 2026 | - |
| [Science Edge Evaluation: SEE the Missing Step Toward Real Scientific Discovery](https://arxiv.org/abs/2608.06931) | arXiv | Aug 7, 2026 | - |
| [ChartRevive: Reconstructing Data Visualizations from Chart Images Using MLLM](https://arxiv.org/abs/2609.27146) | arXiv | Sep 22, 2026 | - |
| [Advancing Wildlife Conservation through Multimodal Animal Re-Identification with Environmental Metadata](https://arxiv.org/abs/2609.34094) | arXiv | Sep 28, 2026 | - |
| [OSWorld-Science: A Benchmark of Computer Use Agents for Learning and Using Scientific Software](https://arxiv.org/abs/2609.39903) | arXiv | Sep 30, 2026 | - |
| [matplotgym: A Benchmark for Reproducing Published Scientific Figures from Their Underlying Data](https://arxiv.org/abs/2612.08586) | arXiv | Dec 5, 2026 | - |
| [SciMIF: Understanding Multimodal Instruction Following in Scientific Domains](https://arxiv.org/abs/2608.25973) | arXiv | Aug 26, 2026 | - |
| [Teaching Vision-Language Models to Use the Scale They Are Given: Label-Free Equivariance Training for Metric Physical Reasoning](https://arxiv.org/abs/2609.00658) | arXiv | Sep 1, 2026 | - |
| [BioEVAL: A Global, Multi-Institutional Benchmark of Large Language and Multimodal Models for Bioengineering](https://arxiv.org/abs/2609.30489) | arXiv | Sep 24, 2026 | - |
| [Improving VLMs on Scientific Chart Analysis via Autonomous Evolution](https://arxiv.org/abs/2610.35077) | arXiv | Oct 26, 2026 | - |
| [PhysElite: How Far Are LLMs from Solving Olympiad-Level Physics Problems?](https://arxiv.org/abs/2608.25097) | arXiv | Aug 25, 2026 | - |
| [PhysAlign: A Benchmark for Evidence-Grounded Role Alignment in Multimodal Physics Reasoning](https://arxiv.org/abs/2609.33319) | arXiv | Sep 27, 2026 | - |
| [ChartDensity-Bench: Benchmarking MLLMs for Numerical Data Reconstruction under Visual Density](https://arxiv.org/abs/2609.38781) | arXiv | Sep 30, 2026 | - |
| [NereidVLA: Learning to Understand and Navigate the Underwater World](https://arxiv.org/abs/2611.24864) | arXiv | Nov 18, 2026 | - |
| [Edit2TikZ: A Comprehensive and Challenging Benchmark for Scientific Figure Editing with TikZ](https://arxiv.org/abs/2608.13441) | arXiv | Aug 13, 2026 | - |
| [SciDocBench: A Workflow-Centered Benchmark and Data Pipeline for Scientific Document Understanding](https://arxiv.org/abs/2609.05141) | arXiv | Sep 4, 2026 | - |
| [DR Pixel: Page-Native Deep Research with Vision-Language Models](https://arxiv.org/abs/2611.03097) | arXiv | Nov 2, 2026 | - |
| [Small First, Large on Demand: Real-Time Formula Recognition with a Multimodal LLM Cascade](https://arxiv.org/abs/2612.32425) | arXiv | Dec 14, 2026 | - |
| [Geo-Embed: Towards Unified Multimodal Embeddings for Urban Understanding](https://arxiv.org/abs/2608.03826) | arXiv | Aug 4, 2026 | - |
| [Multimodal LLMs Outperform Pathology Foundation Models in Cross-Domain Histological Similarity](https://arxiv.org/abs/2609.32876) | arXiv | Sep 26, 2026 | - |
| [SCI-AGENT-EXAM: Benchmarking Agents on Scientific Research Tasks](https://arxiv.org/abs/2610.32441) | arXiv | Oct 23, 2026 | - |
| [ScienceVision: Can AI Observe and Reason Like a Scientist?](https://arxiv.org/abs/2611.04087) | arXiv | Nov 2, 2026 | - |
| [EarthArena: Benchmarking Agents on Real-world, Long-Horizon Scientific Tasks in Earth Observation](https://arxiv.org/abs/2612.22462) | arXiv | Dec 14, 2026 | - |
| [LongChart VQA: A Comprehensive Benchmark for MLLMs with Complex Multi-Chart Reasoning](https://arxiv.org/abs/2608.01328) | arXiv | Aug 2, 2026 | - |
| [Accuracy Overstates Evidence Grounding and Abstention Reliability in Mammography Vision-Language Models](https://doi.org/10.64898/2026.09.10.26361944) | medRxiv | Sep 11, 2026 | - |
| [Seeing Is Not Measuring: Tool-Augmented Metric Spatial Reasoning for Vision-Language Models](https://arxiv.org/abs/2609.29073) | arXiv | Sep 24, 2026 | - |
| [RadMultiBench: A Reproducible Dual-Task Benchmark Exposing the Limits of Pre-Trained Vision-Language Models Across Thoracic and Breast Imaging](https://doi.org/10.64898/2026.11.04.764428) | bioRxiv | Nov 6, 2026 | - |
| [ETV-bench: A Controlled Benchmark for Visual-Encoding Verification in Charts](https://arxiv.org/abs/2612.08144) | arXiv | Dec 1, 2026 | - |
| [FFM-CP: Cross-Backbone Fusion of Vision-Language Foundation Models for Few-Shot Computational Pathology](https://arxiv.org/abs/2609.27710) | arXiv | Sep 23, 2026 | - |
| [Beyond Sparse Captions: Aligning Slide-Level Text and Patch-Level Vision in Pathology](https://arxiv.org/abs/2610.17233) | arXiv | Oct 12, 2026 | - |
| [Remote Sensing Vision-Language Models for Zero-Shot Multi-Retrieval](https://arxiv.org/abs/2611.41201) | arXiv | Nov 30, 2026 | - |
| [LACONIC: Scaling Up Pathology Visual-Language Pretraining Data with Numerous Images and Limited Captions](https://arxiv.org/abs/2612.31818) | arXiv | Dec 19, 2026 | - |
| [Can We Merge Multiple MLLMs for Comprehensive Earth Observation? A Benchmark of Model Merging in Remote Sensing](https://arxiv.org/abs/2612.36568) | arXiv | Dec 22, 2026 | - |
| [CARE-MVLM: Counterfactual Abstention and Region-Grounded Evidence in Mammography Vision-Language Models](https://doi.org/10.64898/2026.09.23.26363835) | medRxiv | Sep 26, 2026 | - |
| [RoboMetriX: Benchmarking Metric-Constrained Manipulation for Vision-Language Models](https://arxiv.org/abs/2612.08560) | arXiv | Dec 5, 2026 | - |
| [DeepVisualMath: Comprehensive Evaluation of Visual Mathematical Reasoning in Large Multimodal Models](https://arxiv.org/abs/2612.33417) | arXiv | Dec 20, 2026 | - |

---

## Community

### Join the SciGenAI Slack

SciGenAI is a community platform for discussion and collaboration around **generative AI for science**. The workspace brings together researchers, students, engineers, and open-source contributors working across MLLMs and other AI4Science projects.

The workspace includes a dedicated **`mllm4sci` channel** for this repository. You can use it to:

- Ask project questions and get real-time community support.
- Discuss papers, benchmarks, implementation details, and reproducibility.
- Coordinate code contributions, commits, issues, and pull requests.
- Share new MLLM-for-science resources and find research collaborators.
- Connect with other generative-AI-for-science projects in their dedicated channels.

**Option 1 — Invitation link:** [Join the SciGenAI Slack community](https://join.slack.com/t/matdiscoverai/shared_invite/zt-32kktcuk0-XaaJT2P9qZTfNdaCzJUGAg)

**Option 2 — SciGenAI Slack QR code:** Scan the card below with your phone. The QR image is also clickable.

<table align="center">
  <tr>
    <td align="center">
      <a href="https://join.slack.com/t/matdiscoverai/shared_invite/zt-32kktcuk0-XaaJT2P9qZTfNdaCzJUGAg">
        <img src="src/scigenai-slack-qr.png" alt="QR code to join the SciGenAI Slack community" width="220">
      </a>
      <br>
      <strong>SciGenAI Slack</strong>
    </td>
  </tr>
</table>

---

## Contributing

Contributions are welcome! If you would like to add a paper, dataset, benchmark, or other resource, please open an issue or submit a pull request. To keep the collection consistent, include the title, venue, publication date, and an official project or code link whenever available.

---

## Citation

If you find this repository or our survey useful, please cite our paper.

```bibtex
@article{202602.1847,
	doi = {10.20944/preprints202602.1847.v1},
	url = {https://doi.org/10.20944/preprints202602.1847.v1},
	year = 2026,
	month = {February},
	publisher = {Preprints},
	author = {Liang Yan and Xu Jiang and Jian Ma and Yuhang Liu and Tian Bian and Qichao Wang and Abhishek Basu and Yu Rong and Tingyang Xu and Pengcheng Wu and Le Song and Imran Razzak and Junchi Yan and Zengfeng Huang and Yutong Xie},
	title = {A Comprehensive Survey of Multimodal LLMs for Scientific Discovery},
	journal = {Preprints}
}
```
