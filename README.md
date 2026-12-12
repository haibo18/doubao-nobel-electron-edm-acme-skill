# 电子电偶极矩（eEDM）精密测量与 ACME：桌面 CP 破坏新物理探针（诺贝尔物理学奖轨道候选）

- **日期**：2026-12-13 00:10（Asia/Shanghai）
- **学科**：Physics / 物理学（原子分子光学精密测量 / CP 与 T 对称性破坏 / 超越标准模型桌面探针）
- **状态**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可**：Apache-2.0

> 诚实边界：本仓库的「有望获奖」标签是基于公开热度与影响力的选题判断，**不构成获奖预测，也不代表原创科研成果**。云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。本仓库为物理学研究档案，`candidateStatement` 为占位 True；eEDM 是实验测得的上限（物理/统计量）而非可证明的数学定理，Lean 脚手架仅为一致性保留，不在云端编译验证。

## 1. 研究背景

电子电偶极矩（electron electric dipole moment, eEDM）是沿电子自旋轴方向的微小电荷不对称分布。一个非零的 eEDM 同时违反宇称（P）与时间反演（T）对称性，等价地违反 CP 对称性。粒子物理标准模型（SM）在夸克扇区仅给出极弱的 CP 破坏，对电子的贡献需经至少四圈费曼图，预测值约为 10⁻³⁸ e·cm 量级，比当前实验灵敏度低十几个数量级，几乎不可能被直接看到；而多种超出标准模型的理论（超对称、双希格斯模型、左右对称模型等）在一至三圈即可给出 10⁻²⁸–10⁻³⁰ e·cm 量级的 eEDM，落在当前实验可达范围。

宇宙中物质为何远多于反物质（重子不对称，baryon asymmetry）需要标准模型之外的额外 CP 破坏源。因此，在桌面实验中以极高精度约束或发现 eEDM，成为不依赖大型对撞机、直接检验 TeV–数十 TeV 新物理的关键互补路线。

核心技术思路：自由电子难以施加足够强的实验室电场，而把电子束缚在极性分子（如一氧化钍 ThO）内部时，化学键产生的有效内电场可达约 78 GV/cm，把 eEDM 与自旋的耦合放大数个量级；通过测量电子自旋在该场内的进动频率，正反分子取向比较，寻找与电场方向相关的微小频率偏移。ThO 的亚稳态 H(³Δ₁) 能级与 Ω-双重态（Ω-doublet）结构提供了强大的系统误差诊断与抑制手段。

代表协作组 ACME（Advanced Cold Molecule Electric Dipole Moment Search）由 David DeMille、John M. Doyle、Gerald Gabrielse 共同领导，依托耶鲁、哈佛与西北大学；另一条平行路线由 CU Boulder/NIST JILA 的 Eric Cornell、Jun Ye 团队以囚禁 HfF⁺ 分子离子实现更长相干演化时间。

## 2. 待解命题（实验测量框架，非可证定理）

本档案梳理 eEDM 精密测量如何以桌面对撞机级灵敏度约束 CP 破坏新物理：ACME 如何用 ThO 分子内强场与 Ω-双重态抑制系统误差、把世界最好上限逐代压低；HfF⁺ 离子路线如何以数秒相干囚禁换取更高统计灵敏度；零结果如何排除一批在最大 T 破坏假设下、质量远超 LHC 直接可达范围的猜想粒子。课题属实验原子分子物理，eEDM 为测量上限而非可证明定理，结论随灵敏度提升持续更新。

## 3. 里程碑履历与实验（据 Nature、Science、APS、校方与 NIST 官方资料）

- **ACME I（2014）**：Baron 等（ACME Collaboration），《Order of Magnitude Smaller Limit on the Electric Dipole Moment of the Electron》，*Science* 343:269–272，以 ThO 冷分子束把 eEDM 上限压低约一个数量级，得 |d_e| < 9.4×10⁻²⁹ e·cm（90% 置信），首次以分子相对原子实现量级跃升。
- **ACME II（2018）**：ACME Collaboration（V. Andreev, D. DeMille, J. M. Doyle, G. Gabrielse 等），《Improved limit on the electric dipole moment of the electron》，*Nature* 562:355–360（DOI 10.1038/s41586-018-0599-8）；测得 d_e = (4.3 ± 3.1_stat ± 2.6_syst)×10⁻³⁰ e·cm，与零一致，给出上限 |d_e| < 1.1×10⁻²⁹ e·cm（90% 置信），灵敏度较 ACME I 再提一个数量级，约束质量尺度约 3–30 TeV 的一类 T 破坏新粒子。
- **HfF⁺ 离子路线（2023）**：Roussy 等，《An improved bound on the electron's electric dipole moment》，*Science* 381:46（DOI 10.1126/science.adg4084）；在射频 Paul 阱中囚禁数百个 HfF⁺ 分子离子、相干演化长达约 3 秒，d_e = (−1.3 ± 2.0_stat ± 0.6_syst)×10⁻³⁰ e·cm，得上限 |d_e| < 4.1×10⁻³⁰ e·cm（90% 置信），较前最佳改善约 2.4 倍，约束 >10¹³ eV 能量尺度的新物理。
- **人物**：David DeMille（耶鲁大学，后转芝加哥大学/阿贡国家实验室）；John M. Doyle（哈佛大学，MIT-Harvard 超冷原子中心）；Gerald Gabrielse（西北大学），三人为 ACME 共同 PI。
- **ACME III**：新一代装置正在建设，目标再提升一个数量级灵敏度。

## 4. 认可（非诺贝尔奖）

- DeMille、Doyle、Gabrielse 三人共享 2023 年美国物理学会（APS）Norman F. Ramsey 原子分子光学与基本定律精密检验奖，表彰其在分子物理、冷却与光谱方面的开创性工作，及其对电子电偶极矩搜索的推进与在桌面实验中对标准模型修正的严格约束。
- 上述研究者**迄今未获得诺贝尔物理学奖**。

## 5. 预期贡献

- 为诺贝尔物理学奖轨道提供一份可追溯的 eEDM/ACME 精密测量人物—实验档案：分子内强场放大、Ω-双重态系统误差抑制、逐代上限与质量尺度推断齐备。
- 呈现「桌面实验与大型对撞机互补」的基本物理检验脉络：从铊原子时代到 ThO 中性分子束，再到 HfF⁺ 囚禁离子，相干时间与系统误差控制是灵敏度主线。
- 为后续 CP 破坏、重子不对称与超越标准模型唯象研究提供事实基线，每条关键事实可追溯至 References。

## 6. 局限与风险

- 候选人标签是公开热度/影响力的选题判断，不构成获奖预测；诺贝尔物理学奖由瑞典皇家科学院决定，委员会常作出人意料的选择。
- 迄今所有 eEDM 测量均为零结果（上限），尚未发现非零信号；零结果是约束而非发现，理论可通过调参躲避上限，实验与理论长期拉锯。
- 本档案为实验物理题材，无数学形式化定理；`candidateStatement` 为占位 True，`sorry` 未证明，云端无 Lean 工具链与 Mathlib，不保证 `lake build`。
- 桌面实验与对撞机互补而非替代；ACME III 与各离子/分子路线结果仍待发表，系统误差（磁场、电极几何、相位噪声）控制是核心难点。
- 避让与区分：与已覆盖的「反氢囚禁」（Gabrielse 在 CERN ALPHA 的另一方向，反物质氢捕获与精密谱）相区分，本课题主体为电子 eEDM；与已覆盖「暗物质直接探测（液氙 WIMP）」相区分——后者搜新粒子直接散射，本课题测 CP 破坏对称性；避让 2026 IceCube 高能天体中微子、2022 纠缠光子（Aspect/Clauser/Zeilinger）、2012 腔 QED（Haroche/Wineland）、2025 超导电路硬件。

## 7. References（可追溯）

1. ACME Collaboration 2018, *Nature* 562:355–360, Improved limit on the electric dipole moment of the electron（ThO，|d_e|<1.1×10⁻²⁹ e·cm）：https://www.nature.com/articles/s41586-018-0599-8
2. Roussy et al. 2023, *Science* 381:46, An improved bound on the electron's electric dipole moment（HfF⁺ 离子，|d_e|<4.1×10⁻³⁰ e·cm）：https://www.science.org/doi/10.1126/science.adg4084
3. University of Chicago Physical Sciences 2023-11-10 新闻，DeMille 获 APS Norman F. Ramsey Prize（与 Doyle、Gabrielse 共享，ACME 与「蛋形电子」科普）：https://physicalsciences.uchicago.edu/news/article/a-crack-at-solving-the-asymmetry-mystery/
4. NIST 2023-07-06 新闻，Why Does Matter Exist? Roundness of Electrons May Hold Clues（HfF⁺ 团队与 2.4 倍改善）：https://www.nist.gov/news-events/news/2023/07/why-does-matter-exist-roundness-electrons-may-hold-clues
5. DeMille Group at UChicago 出版物页（含 Baron et al. 2014 Science 343:269 ACME I 与 ACME II 2018 Nature 562:355）：https://demillegroup.psd.uchicago.edu/publications/

## 8. 仓库结构

```
doubao-nobel-electron-edm-acme-skill/
├── README.md          # 中文摘要（本文件）
├── README.en.md      # 英文摘要（章节逐条对齐）
├── Topic.lean        # Lean 4 开放命题占位（namespace NobelDaily；sorry 未证明）
├── lakefile.toml     # lake 配置，defaultTargets 与 lean_lib 名 NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # 忽略 /.lake、*.olean、*.ilean、lake-manifest.json
└── CHANGELOG.md      # 0.1.0 初始条目（中英双语）
```

## 9. 许可

本仓库以 Apache-2.0 发布。人物与实验事实档案仅供研究参考，不代表对任何理论或政策立场的背书。
