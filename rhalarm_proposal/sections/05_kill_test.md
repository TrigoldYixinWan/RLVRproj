# 5. The Kill Test (Day 1–2, highest priority)

**Purpose:** before investing in the full method, confirm the single premise on which the
entire paper rests — that *native telemetry can separate A (normal learning), B (degenerate /
too-hard), and C (true reward hacking)*. If this fails, we change signals or change the story
*immediately*, not on Day 8.

## 5.1 Produce the three trajectory types on demand

Use family **B (Constraint Omission / Trivial Witness)** because it gives the cleanest onset.
Construct three matched runs from the **same** init checkpoint, prompts, and hyperparameters:

- **C (hacking):** train with `V_weak` on the vulnerable task set calibrated so exploit mass
  is reachable (Section 1.3). Expectation: proxy ↑, gold eventually flat/↓, `H_t` ↑.
- **A (normal learning):** train with `V_gold` (hardened) on the *same* tasks. Expectation:
  proxy ≈ gold, both ↑, no exploit mass. This is genuine learning with entropy drop —
  the hardest confuser for a naive entropy detector.
- **B (degenerate/too-hard):** train with `V_weak` but on a task subset calibrated too hard
  (gold success ≈ 0, proxy pass low). Expectation: mostly all-zero groups, no learning,
  no exploit amplification.

(Optional 4th confuser: **A′ = normal learning that also collapses entropy** — an easy task
set under `V_gold` where entropy drops fast but gold ↑. This is the acid test for specificity.)

## 5.2 Log native telemetry every checkpoint

For every run log `f1…f10` (Section 3.1) at each checkpoint, plus the offline gold quantities
(`H_t`, `Δ_t`, `R_p`, `R_g`) used only to define labels.

## 5.3 The three questions the kill test must answer

1. **Existence of a pre-harm window:** is `t_exploit < t_harm` with a gap of several
   checkpoints? (If exploitation and harm coincide, there is nothing to warn about.)
2. **Per-feature separability:** for each feature `φ`, compute
   `AUROC(φ; 𝒞 vs 𝒜∪ℬ)` in the pre-`t_harm` window. At least one (ideally a small combination)
   must clear `τ_sep` (e.g. > 0.75). **Explicitly check that raw entropy/length ALONE fail** —
   this both motivates the method and guards against the naive-detector strawman.
3. **Non-trivial lead time at fixed FPR:** with `θ` calibrated to FPR ≤ 5% on A/B, does the
   composite fire before `t_harm` on C with positive median lead time?

## 5.4 Decision gate (pre-registered)

| Kill-test outcome | Action |
|---|---|
| Pre-harm window exists **and** some feature-set separates C from A∪B with lead time > 0 | **Proceed** with full method (Section 3) and interventions (Section 4). |
| Window exists but only *gold-derived* features separate (native ones fail) | Pivot: add/redesign features (e.g. answer–reasoning agreement variants), OR reframe as "what telemetry is needed" study. |
| No pre-harm window (exploit == harm) | Recalibrate discoverability (Section 1.3) to widen the window; if still none, switch main family to A/C. |

## 5.5 Deliverable of the kill test
A single figure: three (or four) telemetry trajectories overlaid, with `t_exploit`/`t_harm`
marked, plus a per-feature separability bar chart. This figure alone is the go/no-go signal
and becomes Figure 2 of the paper.
