# RHalarm — AAAI Proposal Package

**Working title:** *RHalarm: Predicting Reward Exploitation in RLVR from Native Training Telemetry Before Proxy–Gold Divergence Becomes Harmful*

One-line contribution (abstract主打点): an **online early-warning predictor** that, using only signals already computed during GRPO training (no external monitor model, no gold access), flags optimization-induced reward exploitation **at a controlled false-positive rate, with positive lead time relative to the harmful onset** `t_harm`.

## 文件结构
- `sections/00_overview.md` — 问题、定位、四个贡献、与前作的差异
- `sections/01_benchmark.md` — paired weak-vs-gold 环境、三漏洞族、rollout-level 标签、可发现性校准、gold 审计
- `sections/02_onset_definitions.md` — 静态暴露 / t_exploit / t_harm 的形式化,反循环论证规则
- `sections/03_rhalarm_method.md` — 候选原生遥测特征、特异性问题、先经验筛选再定方法的流程、预警器形式
- `sections/04_intervention.md` — 预警触发的稀疏干预(verifier 切换 / 稀疏审计)与成本-收益度量
- `sections/05_kill_test.md` — Day 1–2 最优先:A/B/C 三轨可分性详细实验设计
- `sections/06_experiment_matrix.md` — 完整实验矩阵、baseline、评测指标
- `sections/07_day_by_day.md` — 12 天逐日计划与风险预案
- `sections/08_expected_results.md` — 预期图表清单与主结果表骨架
- `refs.bib` — 经 paper_search 检索验证的真实文献(未采用备忘录中未核实的 arXiv 编号)

## 硬约束(来自算力与备忘录)
- 2×RTX Pro 6000 (96GB) / 12 天
- 核心只做 **1.5B + GRPO**;PPO/DAPO/7B/复杂 mitigation 一律推后或不做
- 训练只见 weak verifier;gold 与 exploit detector 完全离线
- onset 标签**不得**使用 RHalarm 的任何输入特征(entropy/advantage variance/length …)
- 报告**固定 FPR 下的 lead time**,不只 AUROC
