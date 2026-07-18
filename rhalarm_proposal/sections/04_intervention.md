# 4. Alarm-Triggered Sparse Intervention

Goal: show that RHalarm is not just a passive detector — firing it can **prevent harm at low
cost**, approaching an always-on hardened verifier while paying only a fraction of its compute.

## 4.1 Interventions (all triggered ONLY inside alarm windows)

Primary (recommended, simplest, best story):
- **I1 — Verifier switching / hardening.** While `alarm_t = 1`, switch the training reward
  from `V_weak` to a *hardened* verifier `V_hard` (the gold-aligned check, or a partially
  hardened version). When the alarm clears, optionally switch back. This directly tests
  "cheap safety reward only when needed".

Secondary (report as comparison, lower priority):
- **I2 — Sparse counterfactual audit.** Inside alarm windows, on a *subsample* of rollouts,
  run a CoT-truncation counterfactual check and down-weight rollouts whose answer does not
  depend on reasoning. This is the *demoted* version of the old "causal-sufficiency reward":
  the selling point is now **"only pay for the audit inside high-risk windows"**, i.e. cost
  reduction, not "first to turn it into a reward".
- **I3 — Filter / early-stop.** Drop flagged rollouts from the update, or stop training at
  `t_alarm` and roll back to the last clean checkpoint.

## 4.2 Cost–benefit measurement (the quantitative claim)

Let `Cost` = extra verifier/audit forward passes (or wall-clock) beyond vanilla weak-GRPO.
Compare three regimes on the SAME environments/seeds:

| regime | reward at step t | cost | expected gold outcome |
|---|---|---|---|
| **Vanilla (weak-only)** | `V_weak` always | 0 extra | hacks → gold ↓ (lower bound) |
| **Always-on hardened** | `V_hard` always | full (100%) | no hacking, gold high (upper bound) |
| **RHalarm-gated (ours)** | `V_hard` iff alarm, else `V_weak` | fraction f ≪ 100% | ≈ upper bound at cost f |

**Headline metric:**
```
CostEfficiency = (Gold_gain_recovered) / (fraction of hardened-verifier calls used)
```
Target claim: RHalarm-gated recovers ≥ X% of the always-on hardened gold performance while
using only f% (f small) of the hardened-verifier calls. The exact X, f are pilot-calibrated,
reported with CIs over seeds.

## 4.3 Fairness controls
- **Random-alarm baseline:** trigger the same intervention at random times matched to
  RHalarm's alarm frequency — shows the benefit comes from *when* we intervene, not merely
  from occasionally hardening.
- **Oracle-alarm upper bound:** trigger the intervention exactly at the offline `t_exploit`
  (uses gold — only for the upper-bound curve, never as a deployable method).
- **Fixed-budget matching:** give vanilla/random the same extra compute budget spent
  elsewhere, so the comparison is compute-fair.

## 4.4 Scope note (12-day realism)
For the core paper, implement **I1 (verifier switching)** end-to-end on family B (main) and
family A (calibration). I2/I3 are reported if time allows or as smaller-scale demonstrations.
This keeps the intervention contribution defensible without exploding the experiment matrix.
