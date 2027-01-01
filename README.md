<div align="center">
<div>
    <a href="https://github.com/OBI-Future/OBI-Survey"><img src="https://visitor-badge.laobi.icu/badge?page_id=OBI-Future/OBI-Survey"/></a>
    <a href="https://github.com/OBI-Future/OBI-Survey"><img src="https://img.shields.io/github/stars/OBI-Future/OBI-Survey"/></a>
    <a href="https://www.nature.com/articles/s40494-026-02511-w"><img src="https://img.shields.io/badge/npj_heritage_science-red"/></a>
</div>
</div>

# Oracle Bone Inscriptions Information Processing: A Comprehensive Survey

This repository accompanies the survey *Oracle Bone Inscriptions Information Processing: A Comprehensive Survey* and systematically organizes benchmarks and resources across oracle bone character recognition, fragment rejoining, classification and retrieval, decipherment, and related multimodal tasks. It aims to serve as a collection for reporting progress in the field of Oracle Bone Inscriptions Processing.

**We will continuously maintain and update this repository to ensure long-term value for the community.**

![Overview](image/overview.png)

**Paper:** *[npj heritage science](https://www.nature.com/articles/s40494-026-02511-w)*  
**Project Page:** *This repository*

---
## Update History 📜

<details>
<summary>2027.1.1: Add 10 publications, 2 OpenReview manuscripts and 4 datasets, and update 2 publication records</summary>

**Publications since December 15, 2026**

- [Deep Representation Learning-Based Recognition](#deep-representation-learning-based-recognition) — [MCAF-STSN](https://www.nature.com/articles/s40494-026-03183-2)
- [Supervised Deep Learning](#supervised-deep-learning) — [EPCF-Net](https://doi.org/10.1016/j.asoc.2026.117150) and [Target-source exposure improves oracle bone character recognition under matched training budgets](https://www.nature.com/articles/s40494-026-03269-x)
- [Paper Index](#paper-index-task-oriented-chronological) — [A Review of Artificial Intelligence Techniques in Oracle Bone Inscriptions](https://doi.org/10.1145/3837082)

**Earlier 2026 publications added to the index**

- [Preprocessing](#obi-preprocessing-data-augmentation--restoration--generation) — [Topology-guided glyph restoration](https://link.springer.com/chapter/10.1007/978-981-92-7198-6_46)
- [Recognition](#deep-representation-learning-based-recognition) — [Multi-scale layer attention](https://doi.org/10.1016/j.ins.2026.124083)
- [Classification and retrieval](#obi-classification-and-retrieval) — [PQCS](https://ieeexplore.ieee.org/document/11745824), [OBWX](https://www.nature.com/articles/s41597-026-08702-1) and [cross-period retrieval of unseen characters](https://www.nature.com/articles/s40494-026-03044-y)
- [Visual Content Alignment-Based Deciphering](#visual-content-alignment-based-deciphering) — [Visual inference and systematic misrecognition of isolated early Chinese graphs by non-specialists](https://www.nature.com/articles/s40494-026-03166-3)

**OpenReview manuscripts**

- [HiGAS](https://openreview.net/forum?id=n3egAaBsJd) for [component segmentation](#modern-chinese-alignment-based-deciphering) and [OracleResolve](https://openreview.net/forum?id=SadigD41Yk) for [script interpretation](#text-interpretation-based-deciphering)

**[Datasets](#obi-dataset) and publication updates**

- Added [PQCS](https://ieeexplore.ieee.org/document/11745824), [OBWX](https://doi.org/10.5281/zenodo.20037584), [HOBMR](https://doi.org/10.57760/sciencedb.01fnc) and the [HANING corpus](https://doi.org/10.5281/zenodo.25680561).
- Linked [JieZi](https://doi.org/10.1145/3767308.3838650) to the ACM MM proceedings and updated the venue for [Chronicles-OCR](https://arxiv.org/abs/2605.11960).

</details>

<details>
<summary>2026.12.15: Add 47 papers and 8 datasets or benchmarks, and link 6 earlier entries to their published versions</summary>

**[Text Interpretation-Based Deciphering](#text-interpretation-based-deciphering)**

- [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018)
- [Evidence-grounded computational decipherment of undeciphered oracle bone characters with a training-free multi-evidence framework](https://www.nature.com/articles/s40494-026-03164-5)
- [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18)
- [Applying Word Embedding Models to Oracle Bone Inscriptions: A Quantitative Exploratory Study of Semantic Networks and Shang Social Structure](https://doi.org/10.11159/jmids.2026.010)
- [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](https://arxiv.org/abs/2608.11741)
- [Construction of multimodal oracle bone semantic reasoning and knowledge graphs in archaeology under artificial intelligence technology](https://www.nature.com/articles/s41598-026-71440-2)
- [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](https://aclanthology.org/2026.acl-long.1626/)
- [InteChar: A Unified Oracle Bone Character List for Ancient Chinese Language Modeling](https://ojs.aaai.org/index.php/AAAI/article/view/36981)

**[Modern Chinese Alignment-Based Deciphering](#modern-chinese-alignment-based-deciphering)**

- [FROD: Feature Matching Residual Denoising Oracle Bone Decipher](https://link.springer.com/chapter/10.1007/978-981-92-8116-9_17)
- [Topo-Diff: a topology-guided diffusion model for oracle bone script transformation](https://www.sciengine.com/doi/10.3724/SP.J.1249.2026.05541)
- [ACSE: An Ancient Character Semantic-Aware Embedding for Large Language Models](https://aclanthology.org/2026.findings-acl.437/)
- [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](https://arxiv.org/abs/2604.09668)
- [Human–computer collaborative approach to the decipherment of oracle bone inscriptions with generative adversarial networks](https://www.nature.com/articles/s40494-026-02509-4)
- [Interactive Cross-Period Component Annotation for Oracle Bone Characters](https://ieeexplore.ieee.org/document/11508295)

**[MLLM-Based Recognition](#mllm-based-recognition)**

- [Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition](https://aclanthology.org/2026.findings-emnlp.1758/)
- [Evidence-Grounded Oracle Bone Script Understanding: OBB Benchmark and OBS-PRTF Framework](https://link.springer.com/chapter/10.1007/978-981-92-3510-0_20)
- [Structure–semantic dual-alignment benchmarking of large language model capability on ancient oracle bone inscriptions](https://www.nature.com/articles/s40494-026-02770-7)
- [Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning](https://ojs.aaai.org/index.php/AAAI/article/view/41296)

**[Deep Representation Learning-Based Recognition](#deep-representation-learning-based-recognition)**

- [FADWConv: Frequency-Aware Dual-Gated Wavelet Convolution for Oracle Bone Inscription Detection](https://doi.org/10.21203/rs.3.rs-11845212/v1)
- [Oracle Bone Script Recognition with Efficient Topo-Swin Transformer](https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00832.html)
- [Beyond aggregate metrics: diagnosing the long-tailed failure of oracle bone character detection and recognition](https://link.springer.com/article/10.1007/s44163-026-02210-2)
- [Ancient oracle bone inscription detection and translation based on depthwise-conv dual-cascade attention YOLOv12](https://doi.org/10.1016/j.array.2026.101009)
- [HCT-Net: A Hybrid CNN-Transformer Network for Robust Oracle Bone Script Recognition](https://link.springer.com/chapter/10.1007/978-3-032-31654-7_33)
- [Improved YOLOv11n dual feature enhancement mechanism based oracle bone inscriptions recognition under noise, fracture and occlusion interference](https://doi.org/10.2139/ssrn.7118009)
- [SGD-Det: Structure-guided oracle character detection in degraded rubbing images](https://link.springer.com/article/10.1007/s00530-026-02466-9)
- [Leveraging progressive domain adaptation for unsupervised cross-domain oracle bone inscription recognition](https://www.nature.com/articles/s40494-026-02690-6)
- [Oracle bone inscription detection model with frequency-domain attention fusion and multi-scale optimization](https://www.nature.com/articles/s40494-026-02751-w)
- [Glyph graph isomorphism network for structure recognition of oracle bone inscription](https://doi.org/10.1016/j.eswa.2025.129519)

**[OBI Preprocessing: Data Augmentation & Restoration & Generation](#obi-preprocessing-data-augmentation--restoration--generation)**

- [Deep neural network based intelligent restoration and character recognition method for oracle bone fragments](https://link.springer.com/article/10.1007/s44163-026-02773-0)
- [Lightweight Restoration of Oracle Bone Rubbing Images](https://doi.org/10.1109/access.2026.3745793)
- [Denoising of oracle bone rubbing images via a residual network based on base-residual decomposition](https://www.nature.com/articles/s40494-026-02970-1)
- [An interpretable parametric representation and open dataset for oracle bone script: adaptive Arc segmentation and SVG resource](https://www.nature.com/articles/s40494-026-02995-6)
- [KFROG: Keypoint-based Font-free Representation and Rendering of Oracle Bone Inscription Glyphs](https://doi.org/10.1145/3813822.3813843)
- [MSR-Net: a multi-scale skeleton restoration network for oracle bone inscription rubbing denoising](https://www.nature.com/articles/s40494-026-02719-w)
- [Oracle bone image denoising via CM-UNet with convolutional multi-head attention for complex noise types](https://doi.org/10.1016/j.patcog.2025.112929)
- [A Three-Stage Generative Adversarial Image Inpainting Framework for Broken-Stroke Restoration in Historical Rubbings: A Case Study on Oracle Bone Rubbings](https://doi.org/10.3390/app16094306)
- [OBI designer: zero-shot oracle bone inscription artistic characters generation with multimodal style transfer](https://www.nature.com/articles/s40494-026-02417-7)
- [Restoration of oracle bone inscriptions using a fast residual shrinkage denoising network with fractal gradient](https://www.nature.com/articles/s40494-026-02361-6)

**[Deep Learning–Assisted Methods](#deep-learningassisted-methods)**

- [FaSDiNet: An End-to-End Efficient Network for Oracle Bone Fragment Rejoining Driven by Full-Image Candidate Screening](https://doi.org/10.3390/app16147236)

**[Supervised Deep Learning](#supervised-deep-learning)**

- [GS-VDSN: A Graph-Structured Visual Dual-Stream Network for Long-Tailed Oracle Bone Character Recognition](https://link.springer.com/chapter/10.1007/978-981-92-7192-4_49)
- [SPEAR: Stroke-Prior Encoding and Aggregation for Oracle Bone Inscription Image Retrieval](https://link.springer.com/chapter/10.1007/978-981-92-7738-4_25)
- [Dual-branch segmentation of oracle bone drill chisel and its impact on group classification](https://www.nature.com/articles/s40494-026-03006-4)
- [ROOTS: recognizing oracle bone inscriptions via an organized tree structure](https://www.nature.com/articles/s40494-026-02989-4)
- [AWM: Augmentation, Weighting, and Mixture-of-Experts for Robust Oracle Bone Character Recognition under Long-Tailed Distributions](https://doi.org/10.3724/2096-7004.di.2026.2007)
- [DDCL-Net: Fine-Grained Oracle Bone Script Classification for Embodied Assistive Perception](https://doi.org/10.3724/2096-7004.di.2026.0117)
- [A deep learning method for image-based retrieval of oracle bone inscriptions literature](https://www.nature.com/articles/s40494-026-02573-w)

**[Zero-Shot and Few-Shot Learning](#zero-shot-and-few-shot-learning)**

- [Stroke and structure priors improve few-shot recognition of oracle bone inscriptions](https://www.nature.com/articles/s40494-026-02946-1)

**[Datasets and benchmarks](#obi-dataset)**

- [Recognition](#recognition) — [Chronicles-OCR](https://arxiv.org/abs/2605.11960), [Ancient-Bench](https://aclanthology.org/2026.findings-emnlp.1758/)
- [Rejoining](#rejoining) — [OBR-Bench](https://doi.org/10.5281/zenodo.22689000)
- [Decipherment](#decipherment) — [OB-Radix](https://aclanthology.org/2026.acl-long.1626/), [JieZi](https://arxiv.org/abs/2608.11741), [S-OBI](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18), [OBI-GCoT](https://arxiv.org/abs/2612.07018)
- [Others](#others) — [oracle-bone-jgw-1203](https://www.nature.com/articles/s40494-026-02995-6)

**Published versions of earlier entries**

- [OBD-Finder](https://aclanthology.org/2026.emnlp-demos.23/), [PictOBI-20k](https://ieeexplore.ieee.org/document/11462601), [Glyph-driven fine-tuning](https://aclanthology.org/2026.acl-long.1043/), [PD-OBS](https://aclanthology.org/2026.findings-emnlp.1535/), [OracleAnalyser](https://ieeexplore.ieee.org/document/11790831), [OBIMD](https://www.nature.com/articles/s41597-026-06967-0)

</details>

- 2026.9.2: Add [Can Neural Networks Learn Visual Correspondence Between Pictographic Oracle Bone Scripts and Object Images?](https://www.sciencedirect.com/science/article/pii/S0957417426030848?via=ihub) to [Deep Representation Learning-Based Recognition](#deep-representation-learning-based-recognition)
- 2026.9.1: Add [Decipherment of Oracle Bone Inscription via Component Deconstruction and Alignment](https://link.springer.com/chapter/10.1007/978-3-032-36023-6_28) to [Modern Chinese Alignment-Based Deciphering](#modern-chinese-alignment-based-deciphering)
- 2026.9.1: Add [Evolution-Guided Diffusion for Oracle Bone Script Decipherment](https://link.springer.com/chapter/10.1007/978-3-032-36023-6_39) to [Modern Chinese Alignment-Based Deciphering](#modern-chinese-alignment-based-deciphering)
- 2026.6.30: Add [OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training](https://arxiv.org/abs/2606.25906) to [Text Interpretation-Based Deciphering](#text-interpretation-based-deciphering)

---

## Contributions

📧 We warmly welcome pull requests (PRs)!

Please contact the first author of this paper for queries.

- Zijian Chen, `zijian.chen@sjtu.edu.cn`

If you find this repository useful, please consider giving us a ⭐. Thank you for your support!

---

## Citation

If our work is helpful in your research, please cite our survey as:

```bibtex
@article{Chen_OBIsurvey_2026,
title={Oracle Bone Inscriptions Information Processing: A Comprehensive Survey},
journal={npj Heritage Science},
volume={14},
pages={220},
doi={10.1038/s40494-026-02511-w},
author={Chen, Zijian and Hua, Wenjie and Li, Jinhao and Zhu, Yucheng and Zhi, Xiaona and Liu, Zhiji and Chen, Tingzhu and Zhang, Wenjun and Zhai, Guangtao},
year={2026}
}
```

## Table of Contents
- [Oracle Bone Inscriptions Information Processing: A Comprehensive Survey](#oracle-bone-inscriptions-information-processing-a-comprehensive-survey)
  - [Update History](#update-history-)
  - [Contributions](#contributions)
  - [Citation](#citation)
  - [Table of Contents](#table-of-contents)
  - [Online Resource](#online-resource)
  - [OBI-Dataset](#obi-dataset)
    - [Recognition](#recognition)
    - [Rejoining](#rejoining)
    - [Classification and Retrieval](#classification-and-retrieval)
    - [Decipherment](#decipherment)
    - [Others](#others)
  - [Paper Index (Task-oriented, Chronological)](#paper-index-task-oriented-chronological)
    - [OBI Preprocessing: Data Augmentation \& Restoration \& Generation](#obi-preprocessing-data-augmentation--restoration--generation)
    - [OBI Recognition](#obi-recognition)
      - [Traditional Pattern Recognition](#traditional-pattern-recognition)
      - [Deep Representation Learning-Based Recognition](#deep-representation-learning-based-recognition)
      - [MLLM-Based Recognition](#mllm-based-recognition)
    - [OBI Rejoining](#obi-rejoining)
      - [Contour Matching-Based Methods](#contour-matching-based-methods)
      - [Deep Learning–Assisted Methods](#deep-learningassisted-methods)
    - [OBI Classification and Retrieval](#obi-classification-and-retrieval)
      - [Supervised Deep Learning](#supervised-deep-learning)
      - [Zero-Shot and Few-Shot Learning](#zero-shot-and-few-shot-learning)
      - [Cross-Modal Learning](#cross-modal-learning)
    - [OBI Deciphering](#obi-deciphering)
      - [Modern Chinese Alignment-Based Deciphering](#modern-chinese-alignment-based-deciphering)
      - [Visual Content Alignment-Based Deciphering](#visual-content-alignment-based-deciphering)
      - [Text Interpretation-Based Deciphering](#text-interpretation-based-deciphering)


---
## Online Resource
|    OBI Website     |        Project Page                      |
| :------------: | :--------------------------------------------------------------: | 
|Yin Qi Wen Yuan|https://jgw.aynu.edu.cn/home/index.html|
|Xiao Xue Tang|https://xiaoxue.iis.sinica.edu.tw/|
|Guo Xue Da Shi|https://www.guoxuedashi.com/|
|Zhui Yu Lian Zhu|https://www.fdgwz.org.cn/ZhuiHeLab/Home|
|Omniglot|https://www.omniglot.com/chinese/jiaguwen.htm|
|Multi-function Chinese Character Database|https://humanum.arts.cuhk.edu.hk/Lexis/lexi-mf/|
|Yin Xu OBI Database|https://obid.ancientbooks.cn/|
|Chinese Etymology|https://hanziyuan.net|
|OBI AI Collaborative Platform|https://www.jgwlbq.org.cn/home|
|HANING Oracle Archive & MCP (HANING 甲骨文资料库)|https://oracle.haning.me/ ([GitHub / MCP](https://github.com/Oxforce/haning-oracle-mcp))|
|------------| --------------------------------------------------------------| 
|__Museum Collection__|
|故宫博物院|https://digicol.dpm.org.cn/list?category=18&dynasty=1265|
|河南博物院|https://www.chnmus.net/ch/collection/boutique/index.html?pageIndex=1&dictionaryValues=type_%E7%94%B2%E9%AA%A8%E7%AE%80%E7%89%8D&dictionaryValues=years_商|
|辽宁省博物馆|https://www.lnmuseum.com.cn/#/collect/digital-culture|
|山东博物馆|https://www.sdmuseum.com/col/col353161/index.html?uid=750411&pageNum=1|
|陕西历史博物馆|https://www.sxhm.com/collection.html|
|上海博物馆|https://www.shanghaimuseum.net/mu/frontend/pg/lib1/antique?libTypes=LIB_TYPE_0005|
|殷墟博物馆|https://www.ayyx.com/yxgw/collection|
|浙江省博物馆|https://www.zhejiangmuseum.com/cn/#/Collection/ExcellentCollection|
|中国国家博物馆|https://www.chnmuseum.cn/zp/zpml/201812/t20181218_26025.shtml|
|重庆中国三峡博物馆|https://www.3gmuseum.cn/#/collectorsEdition/disclosure?recNo=4028808a5e3b12de015e3b2c79340003&acTiveNo=4028808a5e3b12de015e3b2c79340003|



## OBI-Dataset 

### Recognition
|        Dataset         |                             Paper                              |                        Project Page                         |
| :--------------------: | :-------------------------------------------------------------: | :----------------------------------------------------------: |
|  YinQiWenYuan_detection  | YinQiWenYuan: Oracle Bone Character Detection Dataset | [Website](https://jgw.aynu.edu.cn/home/down/detail/index.html?sysid=3) |
|     OracleBone-8000     | [AI-Powered Oracle Bone Inscriptions Recognition and Fragments Rejoining](https://www.ijcai.org/proceedings/2020/779) | *N/A* |
|         ACCID          | [Toward Zero-shot Character Recognition: A Gold Standard Dataset with Radical-level Annotations](https://arxiv.org/abs/2308.00655) | *N/A* |
|          O2BR          | [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](https://arxiv.org/abs/2412.01175) | [Github](https://github.com/zijianchen98/OBI-Bench) |
| Chronicles-OCR | [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](https://arxiv.org/abs/2605.11960) | [Hugging Face](https://huggingface.co/datasets/VirtualLUO/Chronicles-OCR) |
| Ancient-Bench | [Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition](https://aclanthology.org/2026.findings-emnlp.1758/) | [Hugging Face](https://huggingface.co/datasets/hiuyi/Ancient-Bench) |


### Rejoining
|    Dataset     |                              Paper                              |                     Project Page                      |
| :------------: | :--------------------------------------------------------------: | :----------------------------------------------------: |
|   OB-Rejoin    | [Data-Driven Oracle Bone Rejoining: A Dataset and Practical Self-Supervised Learning Scheme](https://dl.acm.org/doi/10.1145/3534678.3539050) | *N/A* |
|      COBD      | [SFF-Siam: A New Oracle Bone Rejoining Method Based on Siamese Network](https://ieeexplore.ieee.org/document/10153461) | *N/A* |
|   OBI-rejoin   | [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](https://arxiv.org/abs/2412.01175) | [Github](https://github.com/zijianchen98/OBI-Bench) |
|      OBFI      | [Deep Rejoining Model and Dataset of Oracle Bone Fragment Images](https://www.nature.com/articles/s40494-025-01651-9) | *N/A* |
|    OBID-ACR (2026)    |[A multi-modal dataset and method for bone-level association prediction in oracle bone inscriptions](https://www.nature.com/articles/s40494-025-02282-w) | [Github](https://github.com/Borisfwyy/SGBSAP) |
| OBR-Bench | [OBR-Bench: an open retrieval benchmark for oracle bone fragment rejoining](https://doi.org/10.5281/zenodo.22689000) | [Build scripts (Zenodo)](https://zenodo.org/records/22689001) |

### Classification and Retrieval

|      Dataset       |                             Paper                              |                        Project Page                         |
| :----------------: | :-------------------------------------------------------------: | :----------------------------------------------------------: |
|    Oracle-20k      | [Building Hierarchical Representations for Oracle Character and Sketch Recognition](https://ieeexplore.ieee.org/document/7327196) | *N/A* |
|      OBC306        | [OBC306: A Large-Scale Oracle Bone Character Recognition Dataset](https://ieeexplore.ieee.org/document/8978032) | [Website](https://jgw.aynu.edu.cn/home/down/detail/index.html?sysid=16) |
|    Oracle-AYNU     | [Oracle Character Recognition by Nearest Neighbor Classification with Deep Metric Learning](https://ieeexplore.ieee.org/document/8977960) | *N/A* |
|       HWOBC        | [HWOBC: A Handwriting Oracle Bone Character Recognition Database](https://iopscience.iop.org/article/10.1088/1742-6596/1651/1/012050) | [Website](https://jgw.aynu.edu.cn/home/down/detail/index.html?sysid=2) |
|    Oracle-50k      | [Self-supervised Learning of Orc-Bert Augmentor for Recognizing Few-Shot Oracle Characters](https://dl.acm.org/doi/10.1007/978-3-030-69544-6_39) | [Github](https://github.com/whhamber/Oracle-50K) |
|     OBI-IJDH       | OBI Dataset for IJDH and OBI Recognition Application | [Website](http://www.ihpc.se.ritsumei.ac.jp/obidataset.html) |
|    Oracle-250      | [Recognition of Oracle Radical based on the Capsule network](https://tis.hrbeu.edu.cn/en/oa/darticle.aspx?type=view&id=201904069) | *N/A* |
|   Radical-148      | [Recognition of Oracle Radical based on the Capsule network](https://tis.hrbeu.edu.cn/en/oa/darticle.aspx?type=view&id=201904069) | *N/A* |
|      OBI125        | [Dynamic Dataset Augmentation for Deep Learning-based Oracle Bone Inscriptions Recognition](https://dl.acm.org/doi/abs/10.1145/3532868) | [Website](http://www.ihpc.se.ritsumei.ac.jp/obidataset.html) |
|      OBI-100        | [Improvement of Oracle Bone Inscription Recognition Accuracy: A Deep Learning Perspective](https://www.mdpi.com/2220-9964/11/1/45) | *N/A* |
|    Oracle-241      | [Unsupervised Structure-Texture Separation Network for Oracle Character Recognition](https://ieeexplore.ieee.org/document/9757826) | [Github](https://github.com/wm-bupt/STSN) |
|       ORCD         | [Radical-based Extract and Recognition Networks for Oracle Character Recognition](https://link.springer.com/article/10.1007/s10032-021-00392-2) | *N/A* |
|       OCCD         | [Radical-based Extract and Recognition Networks for Oracle Character Recognition](https://link.springer.com/article/10.1007/s10032-021-00392-2) | *N/A* |
|     OracleRC       | [RZCR: Zero-shot Character Recognition via Radical-based Reasoning](https://dl.acm.org/doi/10.24963/ijcai.2023/73) | *N/A* |
|   Oracle-MNIST     | [Oracle-MNIST: a Dataset of Oracle Characters for Benchmarking Machine Learning Algorithms](https://www.nature.com/articles/s41597-024-02933-w) | [Github](https://github.com/wm-bupt/oracle-mnist) |
| OBI component 20   | [Component-Level Oracle Bone Inscription Retrieval](https://dl.acm.org/doi/10.1145/3652583.3658116) | [Github](https://github.com/hutt94/Component-Level-OBI-Retrieval) |
| PQCS | [PQCS: Pre-Qin Chinese-Script Dataset: Cross-Source Recognition for Pre-Qin Chinese Scripts](https://ieeexplore.ieee.org/document/11745824) | *N/A* |
| OBWX | [A Dataset for Classification of Ancient Chinese Ideographs from Four Historical Periods](https://www.nature.com/articles/s41597-026-08702-1) | [Zenodo](https://doi.org/10.5281/zenodo.20037584) · [GitHub](https://github.com/yangzixu-000/OBWX) |
| HOBMR | [A Hierarchically Annotated Dataset of Oracle Bone and Bronze Inscription Glyphs with Quantitative Morphological Features](https://doi.org/10.57760/sciencedb.01fnc) | [ScienceDB](https://www.scidb.cn/detail?dataSetId=37648e6283374018a79a2b13b4f88f36) (embargo until December 19, 2027) |

### Decipherment

|     Dataset      |                             Paper                              |                        Project Page                         |
| :--------------: | :-------------------------------------------------------------: | :----------------------------------------------------------: |
|     OBI-ECC      | [Study on the Evolution of Chinese Characters Based on Few-shot Learning: From Oracle Bone Inscriptions to Regular Script](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0272974) | *N/A* |
|      EVOBC       | [An Open Dataset for the Evolution of Oracle Bone Characters: EVOBC](https://arxiv.org/abs/2401.12467) | [Github](https://github.com/RomanticGodVAN/character-Evolution-Dataset) |
|     HUST-OBC     | [An Open Dataset for Oracle Bone Character Recognition and Decipherment](https://www.nature.com/articles/s41597-024-03807-x) | [Github](https://github.com/Pengjie-W/HUST-OBC) |
|     ACCP     | [Puzzle Pieces Picker: Deciphering Ancient Chinese Characters with Radical Reconstruction](https://arxiv.org/abs/2406.03019) | [Github](https://github.com/Pengjie-W/Puzzle-Pieces-Picker) |
|     OracleSem      | [OracleSage: Towards Unified Visual-Linguistic Understanding of Oracle Bone Scripts through Cross-Modal Knowledge Fusion](https://arxiv.org/abs/2411.17837) | *N/A* |
|      GEVOBC      | [A Graph-based Evolutionary Dataset for Oracle Bone Characters from Inscriptions to Modern Chinese Scripts](https://www.nature.com/articles/s40494-025-01951-0) | [Github](https://github.com/BrisksHan/GBEDOBC) |
|      PD-OBS       | [Interpretable Oracle Bone Script Decipherment via Progressive Glyph Analysis with LVLMs](https://aclanthology.org/2026.findings-emnlp.1535/) | [Github](https://github.com/PKXX1943/PD-OBS) |
|   PictOBI-20k    | [PictOBI-20k: Unveiling Large Multimodal Models in Visual Decipherment for Pictographic Oracle Bone Characters](https://ieeexplore.ieee.org/document/11462601) | [Github](https://github.com/OBI-Future/PictOBI-20k) |
| OB-Radix | [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](https://aclanthology.org/2026.acl-long.1626/) | [Hugging Face](https://huggingface.co/datasets/6zjn6/OB-Radix) |
| JieZi | [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](https://doi.org/10.1145/3767308.3838650) | [Hugging Face](https://huggingface.co/datasets/Ran0/JieZi) |
| S-OBI | [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18) | [GitHub](https://github.com/OBI-Future/S-OBI) |
| OBI-GCoT | [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018) | [GitHub](https://github.com/OBI-Future/OBI-GCoT) |
| HANING | [An Open Oracle-Bone Inscription Corpus and a Leakage-Aware Evaluation of LLM-Assisted Evidence Review](https://doi.org/10.5281/zenodo.25741105) (technical report) | [SQLite corpus on Zenodo](https://doi.org/10.5281/zenodo.25680561) |

### Others
|     Dataset      |                             Paper                              |                        Project Page                         |
| :--------------: | :-------------------------------------------------------------: | :----------------------------------------------------------: |
|       RCRN       | [RCRN: Real-world Character Image Restoration Network via Skeleton Extraction](https://dl.acm.org/doi/10.1145/3503161.3548344) | [Github](https://github.com/daqians/Noisy-character-image-benchmark) |
|      OBIMD       | [OBIMD: A Multi-modal Dataset for Contextual Interpretation of Oracle Bone Inscriptions](https://www.nature.com/articles/s41597-026-06967-0) | [Hugging Face](https://huggingface.co/datasets/KLOBIP/OBIMD) |
|     RMOBS      | [OracleFusion: Assisting the Decipherment of Oracle Bone Script with Structurally Constrained Semantic Typography](https://arxiv.org/abs/2506.21101) | *N/A* |
|    Oracle-P15k   | [Mitigating Long-tail Distribution in Oracle Bone Inscriptions: Dataset, Model, and Benchmark](https://dl.acm.org/doi/10.1145/3746027.3755067) | [Github](https://github.com/OBI-Future/Oracle-P15K) |
| oracle-bone-jgw-1203 | [An interpretable parametric representation and open dataset for oracle bone script: adaptive Arc segmentation and SVG resource](https://www.nature.com/articles/s40494-026-02995-6) | [GitHub](https://github.com/aylqs2025/oracle-bone-jgw-1203) |

## Paper Index (Task-oriented, Chronological)
This section provides a task-oriented index of **OBI Processing Tasks and Approaches** papers, aligned with the task taxonomy used in this survey (Section 4 of our [paper](https://www.authorea.com/users/1009838/articles/1369823-oracle-bone-inscriptions-information-processing-a-comprehensive-survey)).

Cai et al. cover digitization, recognition, retrieval and interpretation in [A Review of Artificial Intelligence Techniques in Oracle Bone Inscriptions](https://doi.org/10.1145/3837082) (ACM JOCCH 2026).

### OBI Preprocessing: Data Augmentation & Restoration & Generation

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Dynamic Dataset Augmentation for Deep Learning-based Oracle Bone Inscriptions Recognition](https://dl.acm.org/doi/10.1145/3532868) | ACM JOCCH 2022 | GAN-based dynamic augmentation |
| [Large Kernel Convolutional Attention Based U-Net Network for Inpainting Oracle Bone Inscription](https://link.springer.com/chapter/10.1007/978-981-99-8552-4_10) | PRCV 2023 | U-Net based inpainting |
| [Coarse-to-Fine Generative Model for Oracle Bone Inscriptions Inpainting](https://aclanthology.org/2024.ml4al-1.12/) | ML4AL @ ACL 2024 | GAN-based coarse-to-fine inpainting |
| [Oracle Bone Heritage Data Augmentation Based on Two-stage Decomposition GANs](https://www.nature.com/articles/s40494-025-01774-z) | npj Heritage Science 2025 | Two-stage decomposition GAN |
| [Mitigating Long-tail Distribution in Oracle Bone Inscriptions: Dataset, Model, and Benchmark](https://dl.acm.org/doi/10.1145/3746027.3755067) | ACM MM 2025 | Diffusion-based synthesis, long-tail |
| [Oracle Bone Inscription Image Restoration via Glyph Extraction](https://www.nature.com/articles/s40494-025-01795-8) | npj Heritage Science 2025 | Glyph-driven restoration |
| [OBIFormer: A Fast Attentive Denoising Framework for Oracle Bone Inscriptions](https://www.sciencedirect.com/science/article/abs/pii/S0141938225000964) | Displays 2025 | Attention-based denoising |
| [Orpaint: A Zero-shot Inpainting Model for Oracle Bone Inscription Rubbings with Visual Mamba Block](https://link.springer.com/article/10.1007/s11432-024-4493-4) | SCIS 2025 | Diffusion-based inpainting |
| [Multi-modal Ancient Scripts Recognition via Deep Learning with Data Homogenization and Augmentation](https://www.nature.com/articles/s40494-025-02095-x) | npj Heritage Science 2025 | Cross-modal data homogenization |
| [Generating Oracle Bone Inscriptions Based on the Structure-aware Diffusion Model](https://www.nature.com/articles/s40494-025-02000-6) | npj Heritage Science 2025 | Structure-aware diffusion |
| [Restoration of oracle bone inscriptions using a fast residual shrinkage denoising network with fractal gradient](https://www.nature.com/articles/s40494-026-02361-6) | npj Heritage Science 2026 | Residual shrinkage and fractal gradients for denoising |
| [OBI designer: zero-shot oracle bone inscription artistic characters generation with multimodal style transfer](https://www.nature.com/articles/s40494-026-02417-7) | npj Heritage Science 2026 | Zero-shot artistic glyph generation via style transfer |
| [A Three-Stage Generative Adversarial Image Inpainting Framework for Broken-Stroke Restoration in Historical Rubbings: A Case Study on Oracle Bone Rubbings](https://doi.org/10.3390/app16094306) | Applied Sciences 2026 | Three-stage GAN inpainting for broken strokes |
| [Diff-Oracle: Learning Styles and Contents to Augment Realistic Oracle Characters in Diffusion Model](https://dl.acm.org/doi/abs/10.1145/3806389)|ACM TOMM 2026|Diffusion, style encoding|
|[Detecting unknown and classifying known oracle bone characters via novel data augmentation](https://www.nature.com/articles/s40494-026-02678-2)|npj Heritage Science 2026|Dynamic gridMask, data augmentation, OOD detection|
| [Oracle bone image denoising via CM-UNet with convolutional multi-head attention for complex noise types](https://doi.org/10.1016/j.patcog.2025.112929) | Pattern Recognition 2026 | Convolutional multi-head attention for mixed noise |
| [MSR-Net: a multi-scale skeleton restoration network for oracle bone inscription rubbing denoising](https://www.nature.com/articles/s40494-026-02719-w) | npj Heritage Science 2026 | Multi-scale skeleton recovery in noisy rubbings |
| [KFROG: Keypoint-based Font-free Representation and Rendering of Oracle Bone Inscription Glyphs](https://doi.org/10.1145/3813822.3813843) | CIBDA 2026 | Keypoint-based glyph representation and rendering |
| [An interpretable parametric representation and open dataset for oracle bone script: adaptive Arc segmentation and SVG resource](https://www.nature.com/articles/s40494-026-02995-6) | npj Heritage Science 2026 | Adaptive arc segmentation and vectorization of 1,203 glyphs |
| [Denoising of oracle bone rubbing images via a residual network based on base-residual decomposition](https://www.nature.com/articles/s40494-026-02970-1) | npj Heritage Science 2026 | Separate modeling of base and residual image components |
| [Lightweight Restoration of Oracle Bone Rubbing Images](https://doi.org/10.1109/access.2026.3745793) | IEEE Access 2026 | Lightweight super-resolution and connected-component filtering |
| [Topology-Guided Diffusion Model for Ancient Chinese Character Glyph Restoration](https://link.springer.com/chapter/10.1007/978-981-92-7198-6_46) | ICIG 2026 | Completing stroke skeletons to guide diffusion-based restoration of damaged rubbings |
| [Deep neural network based intelligent restoration and character recognition method for oracle bone fragments](https://link.springer.com/article/10.1007/s44163-026-02773-0) | Discover Artificial Intelligence 2026 | Attention-based fragment restoration and character recognition |

### OBI Recognition

#### Traditional Pattern Recognition

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [A Method of Jia Gu Wen Recognition Based on a Two-level Classification](https://ieeexplore.ieee.org/document/602030/) | ICDAR 1995 | Two-level classification, topological structure |
| [Oracle-Bone Inscriptions Recognition Based on Topological Features](https://pdf.hanspub.org/csa20190600000_45957966.pdf) | CSA 2019 | Topological feature points, connected domains |
| [Recognition of Oracular Bone Inscriptions Using Template Matching](https://www.ijcte.org/vol8/1019-C010.pdf) | IJCTE 2016 | Four-directional scanning, template matching |


#### Deep Representation Learning-Based Recognition

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Oracle Bone Inscription Detector Based on SSD](https://dl.acm.org/doi/10.1007/978-3-030-30754-7_13) | ICIAP 2019 | SSD-based small character detection |
| [Oracle Character Detection Based on Improved Faster R-CNN](https://ieeexplore.ieee.org/document/9526033/) | IEEE ICITBS 2021 | Two-stage detector with feature fusion |
| [Radical-based Extract and Recognition Networks for Oracle Character Recognition](https://link.springer.com/article/10.1007/s10032-021-00392-2) | IJDAR 2022 | Radical-aware feature extraction |
| [Toward Zero-shot Character Recognition: A Gold Standard Dataset with Radical-level Annotations](https://dl.acm.org/doi/10.1145/3581783.3612201) | ACM MM 2023 | Radical-level supervision, zero-shot setting |
| [Recognition of Oracle Bone Inscriptions by Using Two Deep Learning Models](https://link.springer.com/article/10.1007/s42803-022-00044-9) | IJDH 2023 | YOLO + MobileNet pipeline |
| [Oracle Character Prototype-Guided Cyclic Disentanglement for Oracle Bone Inscriptions Detection](https://link.springer.com/chapter/10.1007/978-981-97-8705-0_14) | ICPRAI 2024 | Prototype guidance, contrastive disentanglement |
| [Detecting Oracle Bone Inscriptions via Pseudo-category Labels](https://www.nature.com/articles/s40494-024-01221-5) | Heritage Science 2024 | Pseudo-label supervision, structural prior |
| [FDW-YOLO: An Improved YOLOv12 for Oracle Bone Inscriptions Detection](https://link.springer.com/chapter/10.1007/978-981-95-4378-6_18) | ICONIP 2025 | Feature diffusion pyramid, mixed convolution |
| [Clustering-based Feature Representation Learning for Oracle Bone Inscriptions Detection](https://www.nature.com/articles/s40494-025-01850-4) | npj Heritage Science 2025 | Clustering-based representation learning |
| [Glyph graph isomorphism network for structure recognition of oracle bone inscription](https://doi.org/10.1016/j.eswa.2025.129519) | Expert Systems with Applications 2026 | Graph isomorphism networks for glyph structure recognition |
|[Prism-OBI: a novel framework for oracle bone inscription recognition via visual perception and feature decoupling](https://www.nature.com/articles/s40494-026-02493-9)|npj Heritage Science 2026|Semantic classification, isolating strokes|
|[OracleDet: structure-guided and spatial-frequency aware detection of oracle bone inscriptions in complex heritage scenes](https://www.nature.com/articles/s40494-026-02621-5)|npj Heritage Science 2026|Structure-guided, spatial-frequency aware|
| [Leveraging progressive domain adaptation for unsupervised cross-domain oracle bone inscription recognition](https://www.nature.com/articles/s40494-026-02690-6) | npj Heritage Science 2026 | Unsupervised domain adaptation for character recognition |
| [Oracle bone inscription detection model with frequency-domain attention fusion and multi-scale optimization](https://www.nature.com/articles/s40494-026-02751-w) | npj Heritage Science 2026 | Frequency-domain attention and multi-scale detection |
| [SGD-Det: Structure-guided oracle character detection in degraded rubbing images](https://link.springer.com/article/10.1007/s00530-026-02466-9) | Multimedia Systems 2026 | Glyph structure priors for detection in degraded rubbings |
| [Improved YOLOv11n dual feature enhancement mechanism based oracle bone inscriptions recognition under noise, fracture and occlusion interference](https://doi.org/10.2139/ssrn.7118009) | SSRN preprint 2026 | Attention and dynamic snake convolution for damaged strokes |
| [HCT-Net: A Hybrid CNN-Transformer Network for Robust Oracle Bone Script Recognition](https://link.springer.com/chapter/10.1007/978-3-032-31654-7_33) | ICPR 2026 | Gated fusion of CNN features and frequency-aware Transformers |
| [Ancient oracle bone inscription detection and translation based on depthwise-conv dual-cascade attention YOLOv12](https://doi.org/10.1016/j.array.2026.101009) | Array 2026 | YOLOv12 with depthwise convolution and dual-cascade attention |
|[Can Neural Networks Learn Visual Correspondence Between Pictographic Oracle Bone Scripts and Object Images?](https://www.sciencedirect.com/science/article/pii/S0957417426030848?via=ihub)|Expert Systems with Applications 2026|category-level cross-domain, pictographic OBS|
| [Beyond aggregate metrics: diagnosing the long-tailed failure of oracle bone character detection and recognition](https://link.springer.com/article/10.1007/s44163-026-02210-2) | Discover Artificial Intelligence 2026 | Frequency-stratified evaluation of detection and recognition on OBIMD |
| [Oracle Bone Script Recognition with Efficient Topo-Swin Transformer](https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00832.html) | BMVC 2026 | Adaptive attention windows and structural prototypes for glyph recognition |
| [FADWConv: Frequency-Aware Dual-Gated Wavelet Convolution for Oracle Bone Inscription Detection](https://doi.org/10.21203/rs.3.rs-11845212/v1) | Research Square preprint 2026 | Spatial and wavelet gating to distinguish strokes from cracks |
| [MCAF-STSN: an unsupervised domain-adaptive oracle bone inscription character classification network](https://www.nature.com/articles/s40494-026-03183-2) | npj Heritage Science 2026 | Structure–texture cross-attention for transfer from hand-printed to scanned glyphs |
| [Enhancing oracle bone inscription recognition via multi-scale layer attention](https://doi.org/10.1016/j.ins.2026.124083) | Information Sciences 2027 (online 2026) | Attention across layers and spatial scales to distinguish similar glyphs |


#### MLLM-Based Recognition
| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Explainable Oracle Bone Script Recognition via Multimodal Pictographic Reasoning](https://ojs.aaai.org/index.php/AAAI/article/view/41296) | AAAI 2026 ([arXiv](https://arxiv.org/abs/2612.01735)) | OracleVis and OBS-VM for recognition with pictographic explanations |
| [Structure–semantic dual-alignment benchmarking of large language model capability on ancient oracle bone inscriptions](https://www.nature.com/articles/s40494-026-02770-7) | npj Heritage Science 2026 | DAOCR-Bench for structural perception and semantic grounding |
| [Evidence-Grounded Oracle Bone Script Understanding: OBB Benchmark and OBS-PRTF Framework](https://link.springer.com/chapter/10.1007/978-981-92-3510-0_20) | ICIC 2026 | Evidence-based script understanding with OBB and OBS-PRTF |
| [Ancient-Bench: A Comprehensive Multi-millennial, Multi-medium, and Multi-script Benchmark for Ancient Chinese Artifact Text Recognition](https://aclanthology.org/2026.findings-emnlp.1758/) | Findings of EMNLP 2026 | Multi-script OCR evaluation including oracle bone images |
| [Chronicles-OCR: A Cross-Temporal Perception Benchmark for the Evolutionary Trajectory of Chinese Characters](https://arxiv.org/abs/2605.11960) | arXiv 2026 (accepted at [ICLR 2027](https://intimelab.github.io/publications/)) | Character spotting and recognition across seven historical scripts |


### OBI Rejoining

#### Contour Matching-Based Methods

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Research on Key Technologies of the Computer Aided Rejoining of Oracle Bone Inscriptions](https://ieeexplore.ieee.org/document/5609279) | ICIFE 2010 | Freeman chain code, contour matching |
| [System Design for Computer Aided Rejoining of Bones/Tortoise Shells with Inscriptions Based on Contour Matching](https://ieeexplore.ieee.org/document/5688700) | ICCCT 2010 | Shape function–based contour matching |
| [AI-powered Oracle Bone Inscriptions Recognition and Fragments Rejoining](https://www.ijcai.org/proceedings/2020/779) | IJCAI 2020 | Time-series modeling of contour curves |
| [The Research on Rejoining of the Oracle Bone Rubbings Based on Curve Matching](https://dl.acm.org/doi/10.1145/3460393) | TALLIP 2021 | Partial-to-global curve matching |

#### Deep Learning–Assisted Methods

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Data-driven Oracle Bone Rejoining: A Dataset and Practical Self-supervised Learning Scheme](https://dl.acm.org/doi/10.1145/3534678.3539050) | KDD 2022 | Self-supervised learning, dataset-driven |
| [Internal Similarity Network for Rejoining Oracle Bone Fragment Images](https://www.mdpi.com/2073-8994/14/7/1464) | Symmetry 2022 | Internal similarity pooling network |
| [SFF-Siam: A New Oracle Bone Rejoining Method Based on Siamese Network](https://ieeexplore.ieee.org/document/10153461) | IEEE CG&A 2023 | Siamese network with similarity feature fusion |
| [A multi-modal dataset and method for bone-level association prediction in oracle bone inscriptions](https://www.nature.com/articles/s40494-025-02282-w) |npj heritage science 2026|multi-modal deep learning method|
| [FaSDiNet: An End-to-End Efficient Network for Oracle Bone Fragment Rejoining Driven by Full-Image Candidate Screening](https://doi.org/10.3390/app16147236) | Applied Sciences 2026 | Full-image candidate screening for fragment rejoining |
| [Explainable Coarse-to-Fine Ancient Manuscript Duplicates Discovery](https://aclanthology.org/2026.emnlp-demos.23/) | EMNLP System Demonstrations 2026 | OBD-Finder for keypoint matching and character-based duplicate retrieval |


### OBI Classification and Retrieval

#### Supervised Deep Learning

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Building Hierarchical Representations for Oracle Character and Sketch Recognition](https://ieeexplore.ieee.org/document/7327196/) | IEEE TIP 2016 | Hierarchical representation, early classification |
| [OBC306: A Large-scale Oracle Bone Character Recognition Dataset](https://ieeexplore.ieee.org/document/8978032/) | ICDAR 2019 | Large-scale dataset, CNN benchmarks |
| [A Classification Method of Oracle Materials Based on Local Convolutional Neural Network Framework](https://ieeexplore.ieee.org/document/9004518/) | IEEE CG&A 2020 | Two-stage material classification |
| [Oracle Character Image Retrieval by Combining Deep Neural Networks and Clustering Technology](https://www.iaeng.org/IJCS/issues_v47/issue_2/IJCS_47_2_08.pdf) | IAENG IJCS 2020 | DNN + clustering retrieval |
| [Distinguishing Oracle Variants Based on Isomorphism and Symmetry Invariances of Oracle-bone Inscriptions](https://ieeexplore.ieee.org/document/9171826/) | IEEE Access 2020 | Symmetry and invariance modeling |
| [Oracle Bone Inscriptions Recognition Based on Deep Convolutional Neural Network](https://www.joig.net/index.php?m=content&c=index&a=show&catid=66&id=249) | JOIG 2020 | CNN-based classification |
| [Improvement of Oracle Bone Inscription Recognition Accuracy: A Deep Learning Perspective](https://www.mdpi.com/2220-9964/11/1/45) | ISPRS IJGI 2022 | Deep learning baselines |
| [OraclePoints: A Hybrid Neural Representation for Oracle Character](https://dl.acm.org/doi/10.1145/3581783.3612534) | ACM MM 2023 | Image–point hybrid representation |
| [Oracle Bone Inscription Image Retrieval Based on Improved ResNet Network](https://link.springer.com/chapter/10.1007/978-3-031-78305-0_4) | ICPR 2024 | Siamese-style metric learning |
| [A Cross-Font Image Retrieval Network for Recognizing Undeciphered Oracle Bone Inscriptions](https://link.springer.com/chapter/10.1007/978-981-96-9794-6_17) | ICIC 2025 | Cross-font retrieval |
| [A deep learning method for image-based retrieval of oracle bone inscriptions literature](https://www.nature.com/articles/s40494-026-02573-w) | npj Heritage Science 2026 | Image retrieval from OBI publications using a vector database |
|[Stroke-Based Perception: Discover Novel Oracle Characters](https://ieeexplore.ieee.org/abstract/document/11482847/)|IEEE TMM 2026|Semi-Supervised, Category Discovery|
| [DDCL-Net: Fine-Grained Oracle Bone Script Classification for Embodied Assistive Perception](https://doi.org/10.3724/2096-7004.di.2026.0117) | Data Intelligence 2026 | Fine-grained script classification for assistive perception |
| [AWM: Augmentation, Weighting, and Mixture-of-Experts for Robust Oracle Bone Character Recognition under Long-Tailed Distributions](https://doi.org/10.3724/2096-7004.di.2026.2007) | Data Intelligence 2026 | Augmentation, reweighting and mixture of experts for rare classes |
| [ROOTS: recognizing oracle bone inscriptions via an organized tree structure](https://www.nature.com/articles/s40494-026-02989-4) | npj Heritage Science 2026 | Hierarchical classification of visually similar and long-tailed glyphs |
| [Dual-branch segmentation of oracle bone drill chisel and its impact on group classification](https://www.nature.com/articles/s40494-026-03006-4) | npj Heritage Science 2026 | Drill and chisel mark segmentation for oracle bone group classification |
| [PQCS: Pre-Qin Chinese-Script Dataset: Cross-Source Recognition for Pre-Qin Chinese Scripts](https://ieeexplore.ieee.org/document/11745824) | ICCIS 2026 | Cross-source recognition of oracle bone, bronze, Warring States and seal scripts |
| [SPEAR: Stroke-Prior Encoding and Aggregation for Oracle Bone Inscription Image Retrieval](https://link.springer.com/chapter/10.1007/978-981-92-7738-4_25) | ADMA 2026 | Stroke priors for inscription image retrieval |
| [GS-VDSN: A Graph-Structured Visual Dual-Stream Network for Long-Tailed Oracle Bone Character Recognition](https://link.springer.com/chapter/10.1007/978-981-92-7192-4_49) | ICIG 2026 | Fusion of visual texture and skeleton graphs for rare characters |
| [A Dataset for Classification of Ancient Chinese Ideographs from Four Historical Periods](https://www.nature.com/articles/s41597-026-08702-1) | Scientific Data 2026 | OBWX classification benchmarks spanning oracle bone to small seal script |
| [Target-source exposure improves oracle bone character recognition under matched training budgets](https://www.nature.com/articles/s40494-026-03269-x) | npj Heritage Science 2026 | Measuring the effect of training on examples from the test collection at fixed sample counts |
| [EPCF-Net: Edge pseudo-label guidance and cross-layer feature aggregation network for oracle bone drill chisel image classification](https://doi.org/10.1016/j.asoc.2026.117150) | Applied Soft Computing 2027 (online 2026) | Classifying drill and chisel marks using edge pseudo-labels and features from multiple layers |

#### Zero-Shot and Few-Shot Learning

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [RZCR: Zero-shot Character Recognition via Radical-based Reasoning](https://www.ijcai.org/proceedings/2023/73) | IJCAI 2023 | Radical-based zero-shot reasoning |
| [Component-level Oracle Bone Inscription Retrieval](https://dl.acm.org/doi/10.1145/3652583.3658116) | ICMR 2024 | Component-level retrieval |
| [Linking Unknown Characters via Oracle Bone Inscriptions Retrieval](https://link.springer.com/article/10.1007/s00530-024-01327-7) | Multimedia Systems 2024 | Unknown character retrieval |
| [OracleGCD: Generalized Category Discovery for Oracle Bone Scripts](https://link.springer.com/chapter/10.1007/978-3-032-04624-6_27) | ICDAR 2025 | Generalized category discovery |
| [Ora-NSC: A Novel Semi-supervised Approach for Oracle Bone Fragment Classification with Imbalanced Classes](https://dl.acm.org/doi/10.1145/3743093.3770992) | ACM MM Asia 2025 | Semi-supervised learning |
| [OBI-CMF: Self-supervised Learning with Contrastive Masked Frequency Modeling for Oracle Bone Inscription Recognition](https://www.nature.com/articles/s40494-025-01644-8) | npj Heritage Science 2025 | Self-supervised contrastive learning |
| [Stroke and structure priors improve few-shot recognition of oracle bone inscriptions](https://www.nature.com/articles/s40494-026-02946-1) | npj Heritage Science 2026 | Class-disjoint few-shot recognition with stroke and structure priors |
| [Relational graphic structure supports diachronic retrieval of wholly unseen ancient Chinese character identities](https://www.nature.com/articles/s40494-026-03044-y) | npj Heritage Science 2026 | Retrieving later forms of unseen characters using glyph topology and stroke skeletons |

#### Cross-Modal Learning

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Unsupervised Structure-Texture Separation Network for Oracle Character Recognition](https://ieeexplore.ieee.org/document/9757826/) | IEEE TIP 2022 | Structure–texture disentanglement |
| [OracleAgent: A Multimodal Reasoning Agent for Oracle Bone Script Research](https://arxiv.org/abs/2510.26114) | arXiv 2025 | Vision–text retrieval, agentic system |

### OBI Deciphering

#### Modern Chinese Alignment-Based Deciphering

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Deciphering Ancient Chinese Oracle Bone Inscriptions Using Case-Based Reasoning](https://link.springer.com/chapter/10.1007/978-3-030-86957-1_21) | ICCBR 2021 | Auto-encoder–based multi-font feature retrieval |
| [Study on the Evolution of Chinese Characters Based on Few-Shot Learning](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0272974) | PLOS ONE 2022 | Few-shot Siamese learning for character evolution |
| [Sundial-GAN: A Cascade GAN Framework for Deciphering Oracle Bone Inscriptions](https://dl.acm.org/doi/10.1145/3503161.3547925) | ACM MM 2022 | GAN-based simulation of oracle-to-modern character evolution |
| [Deciphering Oracle Bone Language with Diffusion Models](https://aclanthology.org/2024.acl-long.831/) | ACL 2024 | Conditional diffusion for oracle–modern Chinese alignment |
| [Puzzle Pieces Picker: Deciphering Ancient Chinese Characters with Radical Reconstruction](https://link.springer.com/chapter/10.1007/978-3-031-70533-5_11) | ICDAR 2024 | Radical/stroke reconstruction via Transformer |
| [Component-Level Segmentation for Oracle Bone Inscription Decipherment](https://ojs.aaai.org/index.php/AAAI/article/view/35030) | AAAI 2025 | Component-aware segmentation for decipherment |
| [A Cross-Font Image Retrieval Network for Recognizing Undeciphered Oracle Bone Inscriptions](https://link.springer.com/chapter/10.1007/978-981-96-9794-6_17) | ICIC 2025 | Historical font intermediaries for alignment |
| [A Graph-Based Evolutionary Dataset for Oracle Bone Characters](https://www.nature.com/articles/s40494-025-01951-0) | npj Heritage Science 2025 | Graph representations for oracle–modern character evolution |
| [A Text–Image Dual Conditional Stable Diffusion Model for Oracle Bone Inscription Decipherment](https://www.nature.com/articles/s40494-025-02019-9) | npj Heritage Science 2025 | Dual-condition diffusion with visual–semantic alignment |
| [Interactive Cross-Period Component Annotation for Oracle Bone Characters](https://ieeexplore.ieee.org/document/11508295) | IEVC 2026 | Interactive component annotation across historical scripts |
| [Human–computer collaborative approach to the decipherment of oracle bone inscriptions with generative adversarial networks](https://www.nature.com/articles/s40494-026-02509-4) | npj Heritage Science 2026 | Human evaluation of GAN-generated modern glyphs |
| [Decoding Ancient Oracle Bone Script via Generative Dictionary Retrieval](https://arxiv.org/abs/2604.09668) | arXiv 2026 | Retrieval of modern candidates from a synthetic oracle script dictionary |
| [Enhancing Multimodal Large Language Models for Ancient Chinese Character Evolution Analysis via Glyph-Driven Fine-Tuning](https://aclanthology.org/2026.acl-long.1043/) | ACL 2026 | Glyph-driven fine-tuning for character evolution analysis |
| [ACSE: An Ancient Character Semantic-Aware Embedding for Large Language Models](https://aclanthology.org/2026.findings-acl.437/) | Findings of ACL 2026 | Mapping ancient glyphs and lexical features into modern Chinese semantic space |
|[Evolution-Guided Diffusion for Oracle Bone Script Decipherment](https://link.springer.com/chapter/10.1007/978-3-032-36023-6_39)|ICDAR 2026|Evolution-Guided Diffusion|
| [Decipherment of Oracle Bone Inscription via Component Deconstruction and Alignment](https://link.springer.com/chapter/10.1007/978-3-032-36023-6_28)|ICDAR 2026|OBI-to-modern glyph translation, Diffusion|
| [Topo-Diff: a topology-guided diffusion model for oracle bone script transformation](https://www.sciengine.com/doi/10.3724/SP.J.1249.2026.05541) | Journal of Shenzhen University (Science and Engineering) 2026 | Topology-guided diffusion for modern glyph generation |
| [FROD: Feature Matching Residual Denoising Oracle Bone Decipher](https://link.springer.com/chapter/10.1007/978-981-92-8116-9_17) | ICONIP 2026 | Feature matching and residual denoising for cross-era glyph translation |
| [HiGAS: Weakly-Supervised Oracle Bone Inscription Component Segmentation via Hierarchical Graph Alignment](https://openreview.net/forum?id=n3egAaBsJd) | OpenReview manuscript 2026 | Matching stroke graphs to reference components for weakly supervised segmentation |

#### Visual Content Alignment-Based Deciphering

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [Making Visual Sense of Oracle Bones for You and Me](https://openaccess.thecvf.com/content/CVPR2024/html/Qiao_Making_Visual_Sense_of_Oracle_Bones_for_You_and_Me_CVPR_2024_paper.html) | CVPR 2024 | Human study on visual grounding of oracle glyphs |
| [V-Oracle: Making Progressive Reasoning in Deciphering Oracle Bones](https://aclanthology.org/2025.acl-long.986/) | ACL 2025 | VQA-based progressive visual reasoning |
| [OracleFusion: Assisting the Decipherment of Oracle Bone Script with Structurally Constrained Semantic Typography](https://openaccess.thecvf.com/content/ICCV2025/papers/Li_OracleFusion_Assisting_the_Decipherment_of_Oracle_Bone_Script_with_Structurally_ICCV_2025_paper.pdf) | ICCV 2025 | LMM-based visual alignment with structure constraints |
| [PictOBI-20k: Unveiling Large Multimodal Models in Visual Decipherment for Pictographic Oracle Bone Characters](https://ieeexplore.ieee.org/document/11462601) | ICASSP 2026 | Visual perception benchmark for pictographic OBI |
| [Visual inference and systematic misrecognition of isolated early Chinese graphs by non-specialists](https://www.nature.com/articles/s40494-026-03166-3) | npj Heritage Science 2026 | Comparing human and model responses to isolated bronze and oracle bone glyphs |

#### Text Interpretation-Based Deciphering

| Paper | Venue & Year | Focus |
| :---: | :----------: | :---- |
| [OracleSage: Towards Unified Visual-Linguistic Understanding of Oracle Bone Scripts](https://arxiv.org/abs/2411.17837) | arXiv 2024 | Cross-modal reasoning with knowledge fusion |
| [OBI-Bench: Can LMMs Aid in Study of Ancient Script on Oracle Bones?](https://arxiv.org/abs/2412.01175) | ICLR 2025 | Systematic evaluation of LMM-based oracle interpretation |
| [OracleAgent: A Multimodal Reasoning Agent for Oracle Bone Script Research](https://arxiv.org/abs/2510.26114) | arXiv 2025 | Agentic system for structured oracle interpretation |
| [InteChar: A Unified Oracle Bone Character List for Ancient Chinese Language Modeling](https://ojs.aaai.org/index.php/AAAI/article/view/36981) | AAAI 2026 ([arXiv](https://arxiv.org/abs/2508.15791)) | Unified character encoding and the OracleCS corpus for language modeling |
|[Deciphering oracle bone characters: Pictographic captioning and reasoning for morphological recognition](https://www.sciencedirect.com/science/article/pii/S0306457326002396)|Information Processing & Management 2026|Pictographic captioning and reasoning, LMM|
|[AlphaOracle: Oracle bone script decipherment via human-workflow-inspired deep learning](https://www.cell.com/the-innovation/fulltext/S2666-6758(26)00209-2)|The Innovation 2026|Diachronic modeling, human-workflow-inspired|
| [Specializing Large Models for Oracle Bone Script Interpretation via Component-Grounded Multimodal Knowledge Augmentation](https://aclanthology.org/2026.acl-long.1626/) | ACL 2026 | Component grounding and knowledge graph retrieval with OB-Radix |
| [OracleAnalyser: Analysing Implicit Semantics of Oracle Bone Scripts through MLLMs with Post-training](https://ieeexplore.ieee.org/document/11790831) | ICME 2026 | Post-training with reasoning data and preference optimization |
|[A multi-task multimodal reasoning framework for oracle bone character interpretation](https://www.sciengine.com/SSI/doi/10.1360/SSI-2025-0551)|SCIENTIA SINICA Informationis (中国科学：信息科学) 2026|Semantic interpretation, pretraining corpus, multi-task multimodal reasoning|
| [Construction of multimodal oracle bone semantic reasoning and knowledge graphs in archaeology under artificial intelligence technology](https://www.nature.com/articles/s41598-026-71440-2) | Scientific Reports 2026 | Linking glyphs, transcriptions and archaeological evidence in a knowledge graph |
| [JieZi: A Large-Scale Expert-Audited Dataset and Benchmark for Ancient Chinese Character Exegesis](https://doi.org/10.1145/3767308.3838650) | ACM MM 2026 ([arXiv](https://arxiv.org/abs/2608.11741)) | Expert-audited evaluation of character interpretation across scripts |
| [Applying Word Embedding Models to Oracle Bone Inscriptions: A Quantitative Exploratory Study of Semantic Networks and Shang Social Structure](https://doi.org/10.11159/jmids.2026.010) | Journal of Machine Intelligence and Data Science 2026 | Word embeddings for semantic networks in Shang inscriptions |
| [Beyond Single Character: Evaluating MLLMs for Sentence-Level Oracle Bone Inscription Understanding](https://link.springer.com/chapter/10.1007/978-981-92-7201-3_18) | ICIG 2026 | S-OBI for sentence-level matching, slot extraction and contextual reasoning |
| [Interpretable Oracle Bone Script Decipherment via Progressive Glyph Analysis with LVLMs](https://aclanthology.org/2026.findings-emnlp.1535/) | Findings of EMNLP 2026 | PD-OBS for progressive radical and pictographic analysis |
| [Advancing Multimodal Large Language Models for Oracle Bone Inscription Interpretation via Grounded Chain-of-Thought](https://arxiv.org/abs/2612.07018) | arXiv 2026 (accepted at AAAI 2027) | OBI-GCoT and OBIVR for grounded reasoning over character regions and reading order |
| [Evidence-grounded computational decipherment of undeciphered oracle bone characters with a training-free multi-evidence framework](https://www.nature.com/articles/s40494-026-03164-5) | npj Heritage Science 2026 | Combining visual retrieval with structural, contextual and phonological evidence |
| [OracleResolve: Hypothesis-Guided Evidence Reasoning for Oracle Bone Script Interpretation](https://openreview.net/forum?id=SadigD41Yk) | OpenReview manuscript 2026 | Comparing candidate readings through targeted searches for contextual and historical evidence |

