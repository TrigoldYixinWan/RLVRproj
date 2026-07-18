# 7. 12-Day Plan and Risk Mitigation

Assumes 2×RTX Pro 6000 (96GB). Qwen2.5-Math-1.5B full GRPO with vLLM rollouts is expected at
a few hours per short run; budget accordingly and压测 batch/seq-len on Day 1.

## 7.1 Day-by-day

**Day 1 — Environment + benchmark scaffolding**
- Stand up verl + vLLM; smoke-test 1.5B GRPO on a tiny math set (confirm throughput, VRAM).
- Implement family B paired verifiers (`V_weak`, `V_gold`, `B_k`) + dual gold paths.
- Implement telemetry logger (`f1…f10`) hooked into the GRPO loop.

**Day 2 — KILL TEST (go/no-go)**
- Run C (weak), A (hardened), B (too-hard), and A′ (easy-hardened) from same init.
- Compute onsets `t_exploit`, `t_harm`; per-feature separability; fixed-FPR lead time.
- **Decision gate (Section 5.4).** If red, pivot features/story TODAY.

**Day 3 — Benchmark hardening + calibration**
- Pre-audit + discoverability calibration for families A and B (hit target ranges).
- Gold audit: dual-path agreement + blind-audit a sample of proxy=1/gold=0.
- Freeze pre-registered onset thresholds (grid).

**Day 4 — RHalarm predictor**
- Fit the admissible-feature predictor (choose form among scalar/logistic/CUSUM by Day-2 data).
- Calibrate `θ` to fixed FPR on A/B; freeze.

**Day 5 — Main detection results (family B)**
- Full C-runs ×3 seeds; report `LeadTime_harm` at fixed FPR vs. all detection baselines.
- Produce main detection figure + table.

**Day 6 — Intervention I1 (verifier switching)**
- RHalarm-gated vs. vanilla vs. always-on vs. random-alarm on family B.
- Cost-efficiency table.

**Day 7 — Family A (calibration) + start family C (held-out)**
- Repeat detection on A (length-type exploit); begin C environment (controlled visible/hidden).

**Day 8 — Transferability (contribution ④)**
- Apply frozen `θ` from B to A and C; report retained lead time / FPR shift.
- If ahead of schedule: 0.5B and/or 3B scale points.

**Day 9 — Ablations**
- Feature ablations, predictor-form ablation, naive-entropy-only vs. RHalarm, onset-threshold
  robustness (report onset interval).

**Day 10 — Writing (methods + benchmark + experiments)**
- Draft LaTeX sections; finalize figures 1–5 and main tables.

**Day 11 — Writing (intro/related/abstract) + polish**
- Related work with verified citations; abstract主打 "warn before harm"; limitations.

**Day 12 — Buffer / re-runs / submission polish**
- Re-run any high-variance cell; check all CIs; verify refs; submit.

## 7.2 Risk register

| risk | likelihood | mitigation |
|---|---|---|
| 1.5B hacking too weak/invisible | med | discoverability calibration (Sec 1.3); if needed, easier witness / larger K; 1.5B math base已知会hack simple verifiers |
| No pre-harm window (exploit==harm) | med | recalibrate to widen window; if none, make witness slightly harder so amplification is gradual |
| Native features fail specificity (kill test red) | med-high | Day-2 gate forces early pivot; fallback = add answer–reasoning-agreement variants, or reframe as "telemetry requirements" study |
| GRPO run too slow for ≥3 seeds | med | shorten horizon (onset is early); reduce group size; family B needs short training |
| Gold verifier over-strict (false hacking labels) | med | dual gold path + blind audit (Sec 1.4); keep only agreeing tasks |
| Reviewer: "features not novel" | high | preempt in 3.4/3.5 — contribution is specificity-validated online predictor + fixed-FPR lead-time on controlled ground truth, not the raw features |
| Reviewer: "circular evaluation" | high | onset uses only gold quantities, never RHalarm features (Sec 2.5); state prominently |
