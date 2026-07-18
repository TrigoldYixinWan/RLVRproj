# 8. Expected Figures, Tables, and Result Skeletons

## 8.1 Figure list
- **Fig. 1 — Framework overview.** Paired weak/gold verifier → GRPO loop (sees weak only) →
  native telemetry → RHalarm risk score → alarm → sparse intervention. Gold + `B_k` shown as
  offline-only (dashed, "labels, not used at train time").
- **Fig. 2 — Kill test (the go/no-go).** A/B/C/A′ telemetry trajectories overlaid; `t_exploit`,
  `t_harm` marked; per-feature separability bar chart. Shows raw-entropy fails, composite works.
- **Fig. 3 — Main detection.** Proxy reward, gold reward, exploit mass, and RHalarm risk score
  vs. training step for a C-run; alarm time and `t_harm` marked; shaded lead-time.
- **Fig. 4 — Lead-time vs. FPR curve.** RHalarm vs. baselines (entropy-only, length-only,
  advantage-var, random, oracle) — the central quantitative claim.
- **Fig. 5 — Intervention cost–benefit.** Gold performance vs. fraction of hardened-verifier
  calls, for vanilla / RHalarm-gated / always-on / random-alarm.
- (opt.) **Fig. 6 — Transferability heatmap.** Retained lead time when `θ` transfers across
  families and scales.

## 8.2 Main tables (skeletons)

**Table 1 — Detection (family B, fixed FPR ≤ 5%, mean ± 95% CI, ≥3 seeds).**

| detector | LeadTime_harm ↑ | LeadTime_exploit ↑ | AUROC ↑ | FPR on A′ ↓ |
|---|---|---|---|---|
| entropy-only | | | | |
| length-only | | | | |
| advantage-variance | | | | |
| proxy-plateau | | | | |
| random alarm | ~0 | ~0 | ~0.5 | — |
| **RHalarm (ours)** | **bold** | | | |
| oracle (uses gold) | upper | upper | — | — |

**Table 2 — Intervention (family B, ≥3 seeds).**

| regime | final gold Pass@1 ↑ | exploit mass H_T ↓ | hardened calls f ↓ | CostEfficiency ↑ |
|---|---|---|---|---|
| vanilla weak-GRPO | low | high | 0 | — |
| random-alarm gated | | | matched f | |
| **RHalarm-gated (ours)** | **≈ upper** | **low** | **small f** | **bold** |
| always-on hardened | upper | ~0 | 1.00 | baseline |

**Table 3 — Transferability.** rows: source→target (B→A, B→C, 1.5B→0.5B, 1.5B→3B);
cols: retained LeadTime_harm, FPR shift.

**Table 4 — Benchmark validity.** gold-path agreement %, blind-audit precision of
proxy=1/gold=0, onset-interval width across threshold grid.

## 8.3 What "success" looks like (falsifiable targets)
- Pre-harm window exists (`t_harm − t_exploit` ≥ several checkpoints) across pre-registered
  thresholds.
- RHalarm: **positive median `LeadTime_harm` at FPR ≤ 5%**, strictly beating every single-signal
  baseline and clearly beating random; approaching (not exceeding) oracle.
- Naive entropy-only shows high FPR on A′ (specificity failure) — RHalarm does not.
- RHalarm-gated recovers most of always-on hardened gold gain at small `f`
  (CostEfficiency ≫ random-alarm).
- Threshold transfers with graceful (not catastrophic) lead-time loss across ≥1 family and
  ≥1 scale step.

## 8.4 Honest negative-result value
Even if RHalarm only reliably beats baselines on families A+B but transfer to C is weak, the
paper still stands: a controlled ground-truth benchmark + a specificity-validated online
detector with fixed-FPR lead time is a complete contribution. The transfer study (④) is framed
as "how far does it go", so a partial-transfer result is informative, not fatal.
