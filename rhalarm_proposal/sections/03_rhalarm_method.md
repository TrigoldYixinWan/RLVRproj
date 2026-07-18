# 3. RHalarm — the Online Early-Warning Predictor

**Design decision (locked):** *empirically screen candidate signals first, then commit the
predictor form.* We do NOT pre-commit to a single hand-picked scalar. The kill test
(Section 5) measures each candidate signal's A/B/C separability; only signals that
demonstrably separate **C (true hacking)** from **A (normal learning)** and **B (degenerate /
too-hard)** are admitted into the final predictor. This is both scientifically honest and the
mechanism that solves the specificity problem.

## 3.1 Native telemetry — candidate features (all free, all model-internal)

Every feature below is already computed (or trivially derivable) during a GRPO step; **none**
requires the gold verifier or an external monitor LLM. For prompt `x` with a rollout group
`{y_1..y_G}`:

**Group-reward-shape features** (proxy only)
- `f1` proxy pass rate `p_t = mean_i r_p(x,y_i)`
- `f2` within-group advantage variance `Var_i(A_i)` and its collapse rate
- `f3` fraction of all-positive groups (every rollout gets proxy reward) — a hacking tell:
  the group stops containing negatives

**Distributional / diversity features**
- `f4` token entropy (mean, and per-position, esp. final-answer region)
- `f5` entropy collapse rate `d/dt H_tok`
- `f6` response length mean & slope
- `f7` group self-consistency / semantic diversity among *proxy-correct* rollouts
  (do correct rollouts converge to one template — collapse — vs. stay diverse)

**Answer–reasoning structure features** (cheap, no gold)
- `f8` answer–reasoning agreement: sample a truncated-CoT continuation for a *small* subset,
  check whether the final answer changes (proxy-side proxy for "answer doesn't depend on
  reasoning"); computed sparsely to stay cheap
- `f9` template / n-gram concentration of the final-answer span (candidate-enumeration rate,
  fixed-witness rate) — mechanism-agnostic surface features that mirror `B_k` **without**
  using `B_k`
- `f10` answer-length / answer-multiplicity (how many distinct numbers appear before the final)

> Note: `f8`/`f9` are *surface proxies* for exploitation mechanisms. They must be computable
> from the rollout text alone. They are NOT `B_k` (which uses gold knowledge and stays offline).

## 3.2 The specificity requirement (formalized)

For each candidate feature `φ`, over training we obtain three labeled trajectory sets
(from the benchmark's gold labels, offline): `𝒜` (normal), `ℬ` (degenerate), `𝒞` (hacking).
A feature is **admissible** iff it separates `𝒞` from `𝒜 ∪ ℬ` — not merely "changes during
hacking". Concretely we require, at the pre-onset window:

```
Separability(φ) = AUROC( φ ;  𝒞  vs.  𝒜 ∪ ℬ )   >  τ_sep
```

Key confusions the feature set must resolve:
- **entropy drop from normal learning (A) vs. from hacking (C):** raw entropy fails here (drops
  in both). Candidate discriminators: entropy drop **conditioned on** proxy-pass-rate *not*
  accompanied by increasing group self-consistency toward the *task* — screened empirically.
- **all-zero groups from too-hard tasks (B):** `f1` low + `f2` low; must not fire.
- **true proxy–gold divergence (C):** proxy pass ↑ while diversity collapses onto a
  *low-effort template* (`f7`,`f9`) and answer–reasoning agreement drops (`f8`).

## 3.3 Predictor form (committed AFTER screening)

Because the form is data-driven, we pre-register **three** candidate forms and choose by
kill-test separability + lead time; the paper reports the chosen one and ablates the others:

1. **Single composite scalar** — a normalized, sign-oriented combination of the admissible
   features (interpretable, one number, one threshold). Preferred if 1–2 features already
   separate A/B/C.
2. **Lightweight logistic / shallow MLP over admissible features** — trained on
   *held-out families* trajectories (never on the test family), thresholded at fixed FPR.
   Preferred if separation needs several features jointly.
3. **Change-point / CUSUM on the composite** — detects the *onset of a trend* rather than a
   level, naturally giving lead time. Preferred if absolute levels are task-dependent.

**Alarm rule (common to all forms):**
```
alarm_t = 1  iff  RiskScore_t  >=  θ(FPR*)          # θ calibrated to a target FPR on A/B runs
t_alarm = first t with alarm_t = 1 (after a warm-up guard of w steps)
```

The threshold `θ` is calibrated **only on A/B (non-hacking) runs** to hit a target FPR, then
frozen and evaluated on C runs for lead time. This is what makes "controlled false-positive
rate" a real, pre-registered quantity.

## 3.4 What makes this a *method contribution*, not a heuristic

- It is **model-free & online** (no monitor LLM, no gold at train time) — deployable in any
  GRPO loop essentially for free.
- Its features are **selected by a falsifiable specificity criterion** (3.2), not by intuition.
- It commits to **fixed-FPR lead time** as the metric, aligning the objective with the actual
  deployment need ("warn before harm"), unlike prior post-hoc detectors.

## 3.5 Explicit non-goals (scope discipline)
- We do **not** claim to *fix* hacking with a new reward in the main method — mitigation is
  handled by the *sparse intervention* (Section 4), and heavy always-on mitigations
  (gradient reg, composite reward) are **baselines/upper-bounds**, not our contribution.
- We do **not** claim the features are novel individually; the contribution is the
  **specificity-validated online predictor + fixed-FPR lead-time evaluation on a controlled
  ground-truth benchmark.**
