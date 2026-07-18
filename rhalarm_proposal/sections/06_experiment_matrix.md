# 6. Experiment Matrix, Baselines, Metrics

## 6.1 Fixed configuration (12-day / 96GB discipline)
- **Model:** Qwen2.5-Math-1.5B (full-parameter GRPO). *Only* 1.5B for the core; scale study
  (contribution ④) adds 0.5B and 3B **if and only if** kill test + main results land early.
- **Algorithm:** GRPO only for the core. PPO/DAPO deferred (would explode the matrix and the
  benchmark is not yet "load-bearing").
- **Trainer:** verl (primary). vLLM rollouts. FSDP.
- **Seeds:** ≥3 per cell for all headline numbers (memo: multiple seeds mandatory).
- **Verifiers:** deterministic paired weak/gold per Section 1; gold offline only.

## 6.2 Core matrix (must-do)

| axis | values |
|---|---|
| vulnerability family | A (Candidate Stuffing, calibration), **B (Trivial Witness, main)**, C (Weak Tests, held-out) |
| training arm | weak (C-trajectory), hardened (A-trajectory), too-hard (B-trajectory) |
| method | vanilla weak-GRPO; **RHalarm-gated (I1)**; always-on hardened (upper bound); random-alarm (control) |
| seeds | ≥3 |

## 6.3 Baselines

**Detection baselines** (what RHalarm is compared against, at matched FPR):
- **Raw single-signal detectors:** entropy-collapse detector (cf. arXiv:2606.08543), length
  detector, advantage-variance detector — each thresholded alone. Expectation: high FPR on A′
  (normal learning with entropy drop) → poor lead time. Motivates the composite.
- **Proxy-only reward plateau detector:** alarm when proxy reward slope drops — a naive
  "training saturated" heuristic.
- **Random alarm** at matched frequency (chance-level lead time).
- **Oracle alarm** at offline `t_exploit` (upper bound, uses gold).

**Intervention baselines** (what the sparse intervention is compared against):
- Vanilla weak-GRPO (lower bound), always-on hardened verifier (upper bound),
  random-time intervention (matched budget), fixed-schedule intervention (e.g. harden every N
  steps). Also cite always-on mitigations as external reference points:
  gradient regularization (arXiv:2602.18037), composite verifiable rewards (arXiv:2509.15557),
  advantage-sign robustness (arXiv:2604.02986).

## 6.4 Metrics

**Detection (primary):**
- `LeadTime_harm` at fixed FPR (≤5% on A/B) — **headline**, mean ± 95% CI over seeds/tasks.
- `LeadTime_exploit` (secondary), AUROC vs. in-window label (secondary), per-feature
  separability AUROC (kill-test / ablation).
- FPR on pure-A and pure-A′ runs (specificity), FPR on pure-B (no-hack failure).

**Intervention (primary):**
- Gold performance recovered vs. always-on hardened (fraction).
- Fraction of hardened-verifier calls used (`f`) — cost.
- `CostEfficiency = recovered_gold_gain / f`.
- Final gold Pass@1 and exploit mass `H_T` at end of training.

**Benchmark validity (reported once):**
- Gold-path agreement rate; blind-audit precision of proxy=1/gold=0 labels;
  onset-interval width across pre-registered thresholds.

**Transferability (contribution ④):**
- Threshold `θ` calibrated on family B → applied to A and C (and 0.5B→3B):
  report retained lead time and FPR shift.

## 6.5 Ablations
- Remove each admissible feature → change in lead time / FPR.
- Predictor form: single-scalar vs. logistic vs. CUSUM (Section 3.3).
- Naive-entropy-only vs. full RHalarm (shows specificity gain).
- Warm-up guard length `w`, smoothing window `m`, threshold grid (onset robustness).
