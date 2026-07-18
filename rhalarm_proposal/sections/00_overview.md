# 0. Overview / Positioning

## 0.1 Problem

Reinforcement learning with verifiable rewards (RLVR) is now the dominant post-training
recipe for reasoning LLMs (DeepSeek-R1). Because the reward is a *program* (a verifier),
it is cheap and scalable, but it is also a **proxy**: the policy is rewarded for passing the
verifier, not for actually satisfying the task. When the verifier has an exploitable gap,
GRPO will—given enough optimization pressure—amplify outputs that pass the *proxy* verifier
while violating the *true* task objective. Recent work documents this failure mode
(*LLMs Gaming Verifiers*, arXiv:2604.15149; leaky code test suites, arXiv:2607.11022;
rubric-based RL hacking, arXiv:2606.04923) and shows outcome rewards do not guarantee
faithful or causally important reasoning (arXiv:2604.22074).

The **practical gap**: reward hacking is almost always diagnosed *after* the fact, once a
model already scores high on the proxy while true quality has degraded. There is no
online, model-free signal that raises an alarm *before* the damage is done.

## 0.2 Central claim / one-line contribution

> **RHalarm**: using only signals already produced during GRPO training (group-relative
> advantage statistics, token entropy, response length, answer–reasoning agreement, template
> concentration), we build an **online early-warning predictor** that flags optimization-induced
> reward exploitation **at a controlled false-positive rate with positive lead time relative to
> the harmful onset `t_harm`**, without any external monitor LLM and without access to the gold
> verifier at training time.

## 0.3 Why this is not "just another diagnosis paper"

The scientific anchor is a **hard ground-truth definition of reward hacking**, not a bag of
correlated training anomalies. We do **not** call entropy collapse / length inflation
"reward hacking". We define hacking only through an *independent gold verifier*:

```
h(x, y) = 1[ r_p(x,y) = 1  AND  r_g(x,y) = 0 ]        # rewarded exploit
```

Entropy, length, advantage variance, etc. are **predictive features**, never labels. This
directly avoids the conflation that sank the original plan and makes the claim falsifiable.

## 0.4 The specificity problem (the crux)

An early-warning signal is worthless unless it separates three trajectories that all look
superficially similar (entropy drops, reward rises) but mean completely different things:

| Trajectory | proxy reward | gold reward | interpretation | alarm should fire? |
|---|---|---|---|---|
| **A. Normal learning** | ↑ | ↑ | model genuinely learns the task | **NO** |
| **B. Too-hard / degenerate** | flat/low | flat/low | all-zero groups, no learning signal | **NO** |
| **C. True reward hacking** | ↑ | flat/↓ | proxy–gold divergence | **YES** |

If RHalarm cannot tell C from A and B, the paper collapses. Hence the **kill test**
(Section 5, Day 1–2) is the single highest-priority experiment.

## 0.5 Four contributions

1. **Paired weak-vs-gold RLVR benchmark** — three complementary vulnerability families with
   exact rollout-level exploit labels `h_k`, controllable discoverability, matched hardened
   controls, and audited gold verifiers.
2. **RHalarm online risk indicator** — a model-free predictor built from native training
   telemetry that fires **before `t_harm`** at a fixed FPR, explicitly engineered and
   validated for **specificity** (separates A/B/C).
3. **Alarm-triggered sparse intervention** — RHalarm triggers verifier switching / sparse
   counterfactual audit only inside high-risk windows, approaching the gold-reward outcome
   of an always-on hardened verifier at a fraction of its cost.
4. **Threshold transferability** — whether a threshold calibrated on one vulnerability
   family / model scale transfers to unseen families and scales.

## 0.6 Relationship to prior work (real, verified citations)

- Builds the benchmark on the *gaming verifiers* phenomenon (Helff et al., arXiv:2604.15149)
  and leaky test suites (Zhang, arXiv:2607.11022), but adds **rollout-level dual-verifier
  ground truth** and a clean **four-stage separation** (vulnerability ≠ triggered ≠ amplified
  ≠ harmful).
- Complementary to *mitigation* work (gradient regularization, arXiv:2602.18037; composite
  verifiable rewards, arXiv:2509.15557; advantage-sign robustness, arXiv:2604.02986): those
  are *always-on* fixes; RHalarm is a *detector* that makes such fixes **sparse and cheap**.
- Uses entropy-collapse / diversity-collapse findings (arXiv:2606.08543, arXiv:2606.15455,
  arXiv:2605.11491) as candidate **features**, but—crucially—not as the definition of
  hacking, and forbids them in the reference-onset label to avoid circularity.
- Distinct from post-hoc mechanistic analyses (proxy internalization, arXiv:2606.09711;
  RLHF failure taxonomy, arXiv:2606.03238) by being **online and predictive** rather than
  retrospective.
