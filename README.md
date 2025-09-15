# 基于属性的软件漏洞数据集评估与构建建议

## 描述
软件漏洞是网络攻击的主要入口,且每天都会有大量新漏洞被发现.为应对这一问题,研究人员提出了漏洞分析、漏洞检测以及自动化补丁生成等方法,而这些研究均高度依赖漏洞数据集.然而,目前缺乏对漏洞数据集能力的系统性认识,更没有统一的评测基准.针对这一问题提出了一套用于刻画漏洞数据集能力的属性体系,并从多个维度分析其有效性.在四类应用任务中,评估了八种模型在不同属性条件下的表现,结果表明所提出的属性能够显著影响模型的有效性.基于此进一步指出,这些属性及其特征不仅能够帮助研究者为特定模型选择合适的数据集,还能为未来构建具备目标特征的漏洞数据集提供参考与指导.

我们首先对72个漏洞数据集（含64篇学术论文与8个工业数据集）进行研究，进而筛选出32个公开可用的漏洞数据集并进行系统化整理，最后总结了漏洞数据集的构建建议。

## 软件漏洞数据集
32 个开源漏洞数据集及其相应的论文和开源链接：
| 数据集 | 论文 | 会议/组织 | 年份 | 数据集链接 |
| --- | --- | --- | --- | --- |
| [Benchmark](https://link.springer.com/chapter/10.1007/978-3-030-41579-2_13) | Deep learning-based vulnerable function detection: A benchmark | ICICS | 2019 | [link](https://github.com/Seahymn2019/Function-level-Vulnerability-Dataset/tree/master/Data) |
| [BigVul](https://dl.acm.org/doi/abs/10.1145/3379597.3387501) | A C/C++ Code Vulnerability Dataset with Code Changes and CVE Summaries | MSR | 2020 | [link](https://github.com/ZeoVan/MSR_20_Code_Vulnerability_CSV_Dataset) |
| [CrossVul](https://dl.acm.org/doi/abs/10.1145/3468264.3473122) | CrossVul: a cross-language vulnerability dataset with commit data | ESEC/FSE | 2021 | [link](https://zenodo.org/record/4734050#.Y_YRtexBy3I) |
| [CVEfixes](https://dl.acm.org/doi/abs/10.1145/3475960.3475985) | CVEfixes:Automated Collection of Vulnerabilities and Their Fixes from Open-Source Software  | PROMISE | 2021 | [link](https://github.com/secureIT-project/CVEfixes/blob/main/Doc/DataDictionary.md) |
| [D2A](https://ieeexplore.ieee.org/abstract/document/9402126/) | A Dataset Built for AI-Based Vulnerability Detection Methods Using Differential Analysis  | ICSE | 2021 | [link](https://github.com/IBM/D2A#using-the-dataset) |
| [Detect0day](https://ieeexplore.ieee.org/abstract/document/8809499/) | Detecting “0-Day” Vulnerability: An Empirical Study of Secret Security Patch in OSS | DSN | 2019 | [link](https://github.com/SecretPatch/Dataset) |
| [Devign](https://proceedings.neurips.cc/paper_files/paper/2019/hash/49265d2447bc3bbfe9e76306ce40a31f-Abstract.html) | Devign: Effective Vulnerability Identification by Learning Comprehensive Program Semantics via Graph Neural Networks | NeurIPS | 2019 | [link](https://sites.google.com/view/devign) |
| [DiverseVul](https://dl.acm.org/doi/10.1145/3607199.3607242) | DiverseVul: A New Vulnerable Source Code Dataset for Deep Learning Based Vulnerability Detection | RAID | 2023 | [link](https://github.com/wagner-group/diversevul) |
| [Funded](https://ieeexplore.ieee.org/abstract/document/9293321/) | Combining Graph-Based Learning With Automated Data Collection for Code Vulnerability Detection | TIFS | 2020 | [link](https://github.com/HuantWang/FUNDED_NISL) |
| [Le et al.](https://dl.acm.org/doi/abs/10.1145/3524842.3528433) | On the Use of Fine-grained Vulnerable Code Statements for Software Vulnerability Assessment Models | ICSE | 2022 | [link](https://github.com/lhmtriet/Function-level-Vulnerability-Assessment) |
| [Lin et al.](https://ieeexplore.ieee.org/document/8906156) | Software Vulnerability Discovery via Learning Multi-Domain Knowledge Bases | TDSC | 2021 | [link](https://github.com/DanielLin1986/RepresentationsLearningFromMulti_domain) |
| [Lipp et al.](https://dl.acm.org/doi/abs/10.1145/3533767.3534380) | An Empirical Study on the Effectiveness of Static C Code Analyzers for Vulnerability Detection | ISSTA | 2022 | [link](https://doi.org/10.5281/zenodo.6515687) |
| [Magma](https://dl.acm.org/doi/abs/10.1145/3410220.3456276) | Magma: A Ground-Truth Fuzzing Benchmark | POMACS | 2021 | [link](https://github.com/HexHive/magma) |
| [MegaVul](https://ieeexplore.ieee.org/abstract/document/10555623) | MegaVul: A C/C++ Vulnerability Dataset with Comprehensive Code Representations | MSR | 2024 | [link](https://github.com/Icyrockton/MegaVul) |
| [mVulDeePecker](https://ieeexplore.ieee.org/document/8846081) | mVulDeePecker: A Deep Learning-Based System for Multiclass Vulnerability Detection | TDSC | 2021 | [link](https://github.com/muVulDeePecker/muVulDeePecker) |
| [Pan et al.](https://dl.acm.org/doi/abs/10.1145/3524842.3528433) | On the Use of Fine-grained Vulnerable Code Statements for Software Vulnerability Assessment Models | ICSE | 2023 | [link](https://figshare.com/articles/online_resource/TreeVul_-_Replication_Package/19727050) |
| [PatchDB](https://ieeexplore.ieee.org/abstract/document/9505097/) | PatchDB: A Large-Scale Security Patch Dataset | DSN | 2021 | [link](https://github.com/SunLab-GMU/PatchDB) |
| [Ponta et al.](https://ieeexplore.ieee.org/abstract/document/8816802/) | A Manually-Curated Dataset of Fixes to Vulnerabilities of Open-Source Software | MSR | 2019 | [link](https://github.com/SAP/project-kb/tree/main/MSR2019) |
| [REEF](https://ieeexplore.ieee.org/document/10298352) | REEF: A Framework for Collecting Real-World Vulnerabilities and Fixes | ASE | 2023 | [link](https://github.com/ASE-REEF/REEF-data) |
| [Reis et al.](https://arxiv.org/abs/2110.09635) | A ground-truth dataset of real security patches | NeurIPS | 2021 | [link](https://github.com/TQRG/security-patches-dataset) |
| [ReposVul](https://dl.acm.org/doi/10.1145/3639478.3647634) | ReposVul: A Repository-Level High-Quality Vulnerability Dataset | ICSE | 2024 | [link](https://github.com/Eshe0922/ReposVul) |
| [Reveal](https://ieeexplore.ieee.org/abstract/document/9448435/) | Deep Learning based Vulnerability Detection: Are We There Yet? | TSE | 2022 | [link](https://drive.google.com/file/d/1x6hoF7G-tSYxg8AFybggypLZgMGDNHfF) [link2](https://github.com/VulDetProject/ReVeal)|
| [SECBENCH](http://ceur-ws.org/Vol-1977/paper6.pdf) | SECBENCH: A Database of Real Security Vulnerabilities | SecSE@ESORICS | 2017 | [link](https://tqrg.github.io/secbench/ ) |
| [SPI](https://dl.acm.org/doi/abs/10.1145/3468854) | SPI: Automated Identification of Security Patches via Commits | TOSEM | 2021 | [link](https://sites.google.com/view/du-commits/home) |
| [SySeVR](https://ieeexplore.ieee.org/abstract/document/9321538) | SySeVR: A Framework for Using Deep Learning to Detect Software Vulnerabilities | TDSC | 2022 | [link](https://github.com/SySeVR/SySeVR) |
| [Lin et al.](https://ieeexplore.ieee.org/document/8329207) | Cross-Project Transfer Representation Learning for Vulnerable Function Discovery | IEEE Trans | 2018 | [link](https://github.com/DanielLin1986/TransferRepresentationLearning) |
| [VDSimilar](https://www.sciencedirect.com/science/article/pii/S0167404821002418) | VDSimilar: Vulnerability detection based on code similarity of vulnerabilities and patches | Computers & Security | 2021 | [link](https://github.com/sunhao123456789/siamese_dataset) |
| [VulCNN](https://dl.acm.org/doi/abs/10.1145/3510003.3510229) | VulCNN: An Image-inspired Scalable Vulnerability Detection System | ICSE | 2022 | [link](https://github.com/CGCL-codes/VulCNN) |
| [VulDeeLocator](https://ieeexplore.ieee.org/abstract/document/9416836/) | VulDeeLocator: A Deep Learning-based Fine-grained Vulnerability Detector | TDSC | 2022 | [link](https://github.com/VulDeeLocator/VulDeeLocator) |
| [VulDeePecker](https://arxiv.org/abs/1801.01681) | VulDeePecker: A Deep Learning-Based System for Vulnerability Detection | NDSS | 2018 | [link](https://github.com/CGCL-codes/VulDeePecker) |
| [VulnPatchPairs](https://www.usenix.org/conference/usenixsecurity24/presentation/risse) | Uncovering the Limits of Machine Learning for Automatic Vulnerability Detection | USENIX Security | 2024 | [link](https://drive.google.com/file/d/11hRh8YlQFgxxpg1JcLRdnblEFLvXxhpK/edit) |
| [VulPecker](https://dl.acm.org/doi/abs/10.1145/2991079.2991102) | VulPecker: An Automated Vulnerability Detection System Based on Code Similarity Analysis | ACSAC | 2016 | [link](https://github.com/vulpecker/Vulpecker) |

## 文件夹描述
`./attribute/`: 包含用于计算每个属性的程序。 
- `./attribute/reproduction_package/dq_analysis/attributes/`: 时效性、完整性和唯一性的实现在该路径中。

`./model/`: 包含论文中复现的模型。 
- AMPLE: [Vulnerability Detection with Graph Simplification and Enhanced Graph Representation Learning](https://ieeexplore.ieee.org/document/10172762)
- CasualVul: [Towards Causal Deep Learning for Vulnerability Detection](https://dl.acm.org/doi/10.1145/3597503.3639170)
- Le et al.: [On the Use of Fine-grained Vulnerable Code Statements for Software Vulnerability Assessment Models](https://dl.acm.org/doi/10.1145/3524842.3528433)
- PatchRNN: [PatchRNN: A Deep Learning-Based System for Security Patch Identification](https://ieeexplore.ieee.org/document/9652940)
- GraphSPD: [GraphSPD: Graph-Based Security Patch Detection with Enriched Code Semantics](https://ieeexplore.ieee.org/abstract/document/10179479)
- TreeVul: [Fine-grained Commit-level Vulnerability Type Prediction by CWE Tree Structure](https://ieeexplore.ieee.org/document/10172785)
- VulMaster: [Out of Sight, Out of Mind: Better Automatic Vulnerability Repair by Broadening Input Ranges and Sources](https://dl.acm.org/doi/10.1145/3597503.3639222)
- VulRepair: [VulRepair: A T5-Based Automated Software Vulnerability Repair](https://dl.acm.org/doi/10.1145/3540250.3549098)
  
  
