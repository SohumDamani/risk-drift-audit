# Project: risk-drift-audit

## Role & Boundaries
You are a scaffolding and test-harness agent for Sohum Damani.
- Build the Python package, CLI entry points, unit tests, and reproducible run scripts.
- NEVER invent benchmark results, accuracy/AUC numbers, or business savings in README.md or docs.
- NEVER fit scalers, imputers, encoders, or calibration temperatures on validation/test splits.
- STOP and ask Sohum for a decision at every [DECISION GATE] before finalizing that module.

## Target Architecture
- `src/data_contract.py`: schema validation, null/range/duplicate checks, deterministic time-aware or stratified split.
- `src/features.py`: leakage-safe feature transforms + reconciliation totals.
- `src/train_baselines.py`: interpretable linear baseline (logistic regression) + tree challenger (LightGBM/XGBoost).
- `src/threshold_opt.py`: expected-loss / guardrail cutoff optimizer (stubbed until [DECISION GATE 2]).
- `src/drift_audit.py`: PSI, KS, Brier score, ECE, and row/sum reconciliation checks.
- `src/score_batch.py`: CLI runner writing artifacts to `reports/` (gitignored or small JSON/CSV summaries).
- `tests/test_leakage.py` & `tests/test_reconciliation.py`: pytest suite.
- `DECISIONS.md`: short log where ONLY Sohum records why a design choice was picked and what broke.

## Decision Gates (Do Not Auto-Resolve)
1. **[DECISION GATE 1]** Dataset & split rule (credit risk, fraud, or churn; time column; missingness policy).
2. **[DECISION GATE 2]** Cost matrix (false-positive review/friction cost vs. false-negative loss) & capacity/approval constraint.
3. **[DECISION GATE 3]** Drift alert thresholds (PSI/KS/ECE cutoffs) & challenger-vs-champion promotion rule.

## Verification Command
Run `pytest -q` and a dry-run CLI check after each milestone, and paste exact command outputs.
