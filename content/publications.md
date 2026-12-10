---
title: Publications & Technical Reports
description: Academic publications, technical reports, and preprints.
updated: December 2026
---

### DModel: Scheduling Communication-Computation Overlap for Hybrid-Parallel Foundation Model Training
**[Paper](https://arxiv.org/pdf/2612.15224)**

Zhixin Wang, Junwei Chen, Lantian Zhang, **Hanning Wang**, Zhaocheng Li, Yaling Liang, Shun Ye, Ruihang Zhang, Tianyi Zhou, Kang Yu, Xiaohe Hu, Siyuan Feng.

*arXiv:2612.15224, 2026.*

Presents DModel, a distributed training framework that jointly schedules communication and memory transfers across FSDP2, expert parallelism, and context parallelism, powering Nex N2.6, Nex N3-30B, and Nex N3-266B. Authored [§4](https://arxiv.org/pdf/2612.15224#page=10) (Context Parallelism with Dependency-Aware Communication Overlap) and [§7](https://arxiv.org/pdf/2612.15224#page=18) (Resilient Training and Fast Recovery).

### Nex N3-266B-Base Technical Report: Scaling Human Supervision to the Full Pre-training Corpus
**[Report](https://github.com/sii-nex/Nex-N3-266B-Base/blob/main/report.pdf)** · **[Project](https://github.com/sii-nex/Nex-N3-266B-Base)**

Shanghai Innovation Institute (**Hanning Wang**, contributor).

*Technical report, 2026.*

Introduces Nex N3-266B-Base, a 266B-parameter (13B active) mixture-of-experts base model trained from scratch on 15.8T tokens up to a 1M-token context length through pipeline-level supervision and agentic Meta-Loops.

### No Second Run: Does RSI Stop at Frontier Pre-training?
**[Report](https://github.com/GAIR-NLP/801-30B/blob/main/report.pdf)** · **[Project](https://github.com/GAIR-NLP/801-30B)**

SII & Xinxu AI (**Hanning Wang**, contributor).

*Technical report, 2026.*

Introduces 801-30B-A3B-Base, a 30B-parameter mixture-of-experts model trained from scratch on 11.8T tokens, and examines recursive self-improvement across the pretraining process.

### daVinci-Dev: Agent-native mid-training for software engineering
**[Paper](https://arxiv.org/pdf/2601.18418)** · **[Code](https://github.com/GAIR-NLP/daVinci-Dev)**

Ji Zeng, Dayuan Fu, Tiantian Mi, Yumin Zhuang, Yaxing Huang, Xuefeng Li, Lyumanshan Ye, Muhang Xie, Qishuo Hua, Zhen Huang, Mohan Jiang, **Hanning Wang**, Jifan Lin, Yang Xiao, Jie Sun, Yunze Wu, Pengfei Liu.

*ICML'26 Spotlight.*
