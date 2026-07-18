# RLVRproj — RHalarm: Predicting Reward Exploitation in RLVR Before It Becomes Harmful

This repository hosts the design proposal for **RHalarm**, an online early-warning
predictor that flags optimization-induced reward exploitation in RLVR training
**at a controlled false-positive rate, with positive lead time relative to the
harmful onset** — using only native GRPO telemetry, no external monitor LLM, no
gold verifier at train time.

Target venue: **AAAI**. Compute budget: 2×RTX Pro 6000 (96GB) or a single RTX 5090
(for the kill test only). Timeline: 12 days.

## One-line contribution
An online early-warning predictor built from native training telemetry that fires
**before proxy–gold divergence becomes harmful**, validated on a controlled
paired weak-vs-gold benchmark with rollout-level exploit ground truth.

## Repository layout
- `rhalarm_proposal/` — full proposal package
  - `README.md` — orientation + hard constraints
  - `sections/00_overview.md` … `08_expected_results.md` — the proposal
  - `refs.bib` — verified references (20 entries, 0 unverified via CrossRef+OpenAlex)
- `design_memo.pdf` — the design memo that fixed the benchmark/onset definitions

## Main line of the paper
> **Controlled hacking benchmark → native-telemetry online predictor (RHalarm) →
> alarm-triggered sparse intervention (verifier switching / sparse audit).**

Four contributions:
1. Paired weak-vs-gold RLVR environments (3 vulnerability families) with exact
   rollout-level exploit labels, controllable discoverability, matched hardened
   controls, and audited gold verifiers.
2. RHalarm: a model-free online risk indicator that fires **before `t_harm`** at a
   fixed FPR, explicitly engineered for **specificity** (separates normal learning
   / degenerate-too-hard / true proxy–gold divergence).
3. Alarm-triggered sparse intervention approaching always-on hardened-verifier
   performance at a fraction of the cost.
4. Threshold transferability across vulnerability families and model scales.

## Hard constraints (from compute budget + design memo)
- Core experiments: **1.5B + GRPO only** (PPO/DAPO/7B deferred).
- Training sees only the weak verifier; gold + exploit detector are **offline only**.
- Reference onsets use **only gold-derived quantities** — never RHalarm input
  features (anti-circularity).
- Headline metric: **lead time at fixed FPR**, not AUROC.

## Status
Proposal complete. Next step: the **kill test** (Day 1–2) — confirm native
telemetry separates A (normal learning) / B (degenerate) / C (true hacking)
trajectories before investing in the full method.

## Note on the working tree
This repo intentionally contains **only** the RHalarm project artifacts. Unrelated
projects that shared the original workspace (an Uncertainty-DPO plan, a separate
PCCD project, and a self-extracting `PCCD_bootstrap.sh` with an opaque base64
payload) were deliberately **excluded** — the opaque payload was not inspected or
pushed.
