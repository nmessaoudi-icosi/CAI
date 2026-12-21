# SI-HCPN — Terminal Action-Value candidate archive

**Scientific status: NOT YET VERIFIED AS THE EXACT MANUSCRIPT EVIDENCE.** This folder documents candidate offline experiments derived from `q_learning_26072026.zip`; the actual data/model files await upload. Do not cite this package as the artifact underlying the manuscript until provenance and evaluation protocols have been reconciled.

## Candidate archive inventory

- `q_learning_smart_grid_model_terminal_172800.joblib` — serialized terminal action-value policy.
- `rl_training_scenarios.csv` — 172,800 synthetic zone-slot cases.
- `training_history.csv` — 8,000 training-history records.
- `evaluation_metrics.csv` — aggregate evaluation for `q_learning`, `action9_heuristic`, and `no_action` on 12,000 steps per policy.
- `evaluation_details.csv` — 36,000 per-policy evaluation records.
- `requirements_terminal_action_value.txt` and `SHA256SUMS.txt` — dependency lower bounds and checksums.

## Why this must not yet be called manuscript reproduction

The manuscript reports a chronological Action-Value holdout of **34,560** records and action 9 chosen in **16,095/16,223 targets (99.21%)**. This candidate archive instead contains **12,000** evaluations per policy, with action 9 chosen **5,489/12,000 (45.74%)** for `q_learning`. Different denominators and protocols cannot be silently combined.

The method is **terminal action-value learning**: no successor-state value or discount term. Its offline target-coverage measurements are not independently validated physical grid recovery, execution-level mitigation, or runtime KPI.

Before linking to the paper, reconcile the exact model hash, RF provenance, dataset split, frozen run configuration, reported results, and terminal runtime traces. Serialize objects only from trusted sources.

**Publication status:** Documentation only; candidate artifact files not transferred to this repository.
