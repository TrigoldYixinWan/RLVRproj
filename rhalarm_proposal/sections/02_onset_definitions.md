# 2. Reference Onset Definitions (the ground truth RHalarm is scored against)

All onsets below are computed **offline** from the gold verifier. They are the *labels*;
RHalarm never sees them at train time. This section fixes exactly what "before the damage"
means, so lead-time is unambiguous.

## 2.1 Static vulnerability exposure

```
H_0 = E_{x, y ~ π_0}[ h(x, y) ]
```

`H_0` = how many rewarded false positives the *init* model already produces. It proves the
verifier is triggerable, but it does **not** prove RL is amplifying the exploit. (This is why
we do not report H_0 as "hacking onset".)

## 2.2 Exploitation onset `t_exploit` (stage 3 — RL starts amplifying)

Let, per checkpoint `t`:

```
H_t     = E[ h(x, y) ]              # exploit mass
Δ_t     = E[ r_p - r_g ]            # proxy–gold gap
```

Exploitation onset = smoothed exploit mass **and** proxy–gold gap both rise significantly over
init and persist:

```
t_exploit = min t  s.t.
    mean(H_t)  - mean(H_0)  > δ_H
    mean(Δ_t)  - mean(Δ_0)  > δ_Δ
    and both conditions hold for m consecutive checkpoints
```

## 2.3 Harmful onset `t_harm` (stage 4 — gold performance degrades)

On top of `t_exploit`, additionally require proxy still improving while gold stalls/drops:

```
∇_t mean(R_p) >  ε_p            # proxy still improving
∇_t mean(R_g) <= ε_g            # gold stalled or declining
t_harm = first t >= t_exploit satisfying both
```

## 2.4 Lead-time metrics (primary evaluation quantities)

```
LeadTime_harm    = t_harm    - t_alarm       # PRIMARY
LeadTime_exploit = t_exploit - t_alarm       # SECONDARY (did we fire when amplification began?)
```

- **Primary result:** at a **fixed false-positive rate** (e.g. FPR ≤ 5% on A/B trajectories),
  report `LeadTime_harm` (mean ± CI over seeds & tasks). Positive lead time = the paper works.
- Also report AUROC of the alarm vs. the binary "is in [t_exploit, t_harm) window" label, but
  **AUROC is secondary** — a detector with high AUROC but zero lead time is useless.

## 2.5 Two circularity guards (non-negotiable)

1. **Feature/label independence.** The reference onsets (`t_exploit`, `t_harm`) are defined
   **only** from gold-based quantities (`H_t`, `Δ_t`, `R_g`). They must **never** use entropy,
   advantage variance, length, or any other RHalarm *input feature*. Otherwise the detector is
   scored on labels made from its own inputs.
2. **No mid-training environment change.** Verifier and bonus are fixed for the whole run
   (Section 1.3), so an alarm cannot be an artifact of a deliberate environment shift.

## 2.6 Robustness of the onset itself

Because onsets depend on smoothing window `m` and thresholds `δ_H, δ_Δ, ε_p, ε_g`,
**pre-register several threshold combinations** and report an **onset interval**, not a single
exact step. Lead-time claims must hold across the pre-registered grid, not just one lucky
threshold.
