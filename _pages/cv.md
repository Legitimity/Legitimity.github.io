---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
cv_pdf: /assets/rendercv/rendercv_output/Ruize_Chen_CV.pdf
description: A detailed overview of my academic background, research projects, and programming achievements.
toc:
  sidebar: left
---

[下载 PDF 版 CV](/assets/rendercv/rendercv_output/Ruize_Chen_CV.pdf){: .btn .btn-sm .btn-outline-primary }

## Contact

**Ruize Chen**  
Undergraduate Student, School of EECS, Peking University  
Email: [legitimity233@gmail.com](mailto:legitimity233@gmail.com)  
Website: [legitimity.github.io](https://legitimity.github.io)  
GitHub: [github.com/Legitimity](https://github.com/Legitimity)

## Research Interests

- Efficient AI Systems: Training acceleration and architecture optimization.
- Machine Learning & LLMs: Pre-training methodologies and post-training optimization.
- Algorithms: Approximate algorithms and advanced data structures.

## Programming Profiles

- Codeforces: [Legitimity](https://codeforces.com/profile/Legitimity), [Nakuru](https://codeforces.com/profile/Nakuru)
- AtCoder: [Legitimity](https://atcoder.jp/users/Legitimity)

## Education

**Peking University**
*B.S. in Information and Computing Science, School of EECS*
- **Expected:** Jun 2029
- **Academic Performance (through Spring 2026):** weighted average **91.38/100** across **51** graded credits; overall GPA **3.84/4.00** (P/NP excluded, credit-weighted).
- **Selected Coursework:**
  - *AI & Algorithms:* Fundamentals of Artificial Intelligence, Intermediate Algorithms and Applications
  - *Mathematical Analysis:* I, II
  - *Advanced Algebra:* I, II
  - *Honor Tracks (with grades):* Practice of Programming in C&C++ (Honor Track, 98), Introduction to Computing A (Honor Track, 91)

---

## Research & Project Experience

**Humanoid Badminton Robot - Reinforcement Learning Course Project**
*Project Lead* | Nov 2026 - Present
- Trained a 23-DoF Booster T1 humanoid to play one-on-one badminton in Isaac Lab with PPO, building a serve expert from scratch and evolving a receive expert through six generations of curriculum.
- Diagnosed a win-rate regression with evaluation probes, tracing 51 of 67 lost points to the policy's own returns flying out of bounds, and fixed it with a strict in-bounds reward plus out-of-bounds let-go training (93.1% to 98.5% against the course baseline).
- Designed an offline closed-loop self-play adaptation that raised the win rate against the previous best model to 65.8% over 4,098 rallies, and identified an inverted-U training curve in which over-training causes forehand forgetting.
- Packaged the final policy as a single deterministic TorchScript model with a side-agnostic player config, reaching a 97.7% win rate against the course baseline.

**Tencent Spark Challenge - nanoGPT Speedrun**
*Project Lead / Core Developer* | Aug 2026
- Conducted structural iterations on the GPT-2 architecture, successfully evolving a baseline model into a ~170M-parameter Dense Speedrun model.
- Engineered a fused QKVG GEMM and integrated a 1-bank Value Embedding and ReLU² FFN, significantly optimizing A100 GPU throughput without inflating computational overhead.
- Implemented WSD (Warmup-Stable-Decay) scheduling and tailored optimization strategies under a strict 4-hour wall-clock limit, achieving a highly competitive final validation loss of 3.005883.

**Guobiao Mahjong AI - Fundamentals of AI Course Project**
*Core Developer* | Spring 2026
- Developed a ResNet-based supervised learning model trained on over 98,000 expert self-play matches for Guobiao Mahjong.
- Resolved severe memory leaks and CPU/IO bottlenecks by implementing an in-worker LRU Cache with lazy-loading and a Locality-aware MatchBlockSampler.
- Engineered an online 12x symmetry data augmentation pipeline to maximize NPU utilization, achieving 88.18% masked accuracy and consistently ranking Top 5 on the Botzone competition platform.

---

## Honors & Awards

**University Level**
- **Team Representative**, ICPC Asia Nanjing Regional Contest (2025)

**Pre-University Level**
- **Gold Medal**, National Olympiad in Informatics Winter Camp (NOI WC)
- **Gold Medal**, National Olympiad in Informatics Summer Camp (NOI D)
- **Silver Medal**, National Olympiad in Informatics (NOI)
- **Silver Medal**, Asia-Pacific Informatics Olympiad (APIO, 2023)

---

## Technical Skills

- **Programming Languages:** C/C++, Python.
- **Deep Learning Frameworks:** PyTorch.
- **Tools & Environments:** Linux/Ubuntu, Git, GitHub Actions, Isaac Lab (Isaac Sim).
- **Languages:** Mandarin (Native), English (Proficient).
