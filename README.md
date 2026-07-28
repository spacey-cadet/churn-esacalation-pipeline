# Frustrated Customer / Churn Escalation Detector

An end-to-end (scrappy, not production-polished) ML systems project built to rehearse
a specific interview roadmap: modeling rigor, pipeline data-quality gates, MLOps
rollout/feature-store mechanics, and system-design + behavioral storytelling.

The point of this repo is **not** to ship a polished product. It's to make sure every
mechanism in the roadmap has been touched with real code at least once, so you can
describe it from operating experience instead of vocabulary.

## Why this problem

We're predicting whether a customer support interaction will escalate into a serious
retention risk (a stand-in for churn / fraud / any rare, costly, imbalanced event).
This problem shape gives us, for free:

- **Class imbalance** (~4-5% positive rate) -> forces PR-AUC / cost-matrix thinking, not accuracy.
- **A real cost-asymmetry story** -> annoying a normal user (false positive) vs. losing a high-LTV customer (false negative).
- **A natural 3-tier routing decision** -> auto-resolve / review queue / escalate, needing two independently-tuned thresholds.
- **Label delay** -> you don't know if someone actually churned until weeks later.

## Repo layout -> roadmap track mapping

```
data/               Track 1 setup   - synthetic imbalanced dataset generator
modeling/           Track 1         - baseline hierarchy, calibration, thresholding, cascade
pipeline/           Track 2         - Great Expectations ingestion gate, dbt-style transform
                                      gate, KS drift test, label-delay backfill job
mlops/              Track 3         - point-in-time join vs. leakage demo, canary rollout
                                      simulation, minimal FastAPI serving container
system_design/      Track 4         - system design answer template + STAR story scaffolds
```

## Setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

`great_expectations` and `dbt-core` are listed as optional in requirements - the
pipeline scripts work standalone (they implement the same checks manually with
comments showing the real GE/dbt syntax) so you're not blocked if those installs
are slow/heavy in your environment. Install them for real if you want to practice
the actual CLI/YAML workflow too.

## Suggested order

1. `data/generate_data.py` - build the dataset once.
2. `modeling/baseline_hierarchy.py` - all four baseline levels, real deltas.
3. `modeling/calibration_thresholding.py` - calibration, ROC/PR, Youden's J, two-threshold cascade.
4. `pipeline/great_expectations/ingestion_gate.py` - ingestion gate + DLQ routing.
5. `pipeline/dbt_project/standalone_transformation_gate.py` - transformation gate + Airflow block simulation.
   (see `pipeline/dbt_project/models/` for the real dbt SQL/YAML equivalent)
6. `pipeline/drift/ks_drift_test.py` - simulate drift, watch p-value cross 0.05.
7. `pipeline/drift/label_delay_backfill.py` - PSI proxy + human-in-the-loop + backfill.
8. `mlops/feature_store/point_in_time_join.py` - **deliberately introduce a leakage bug,
   see the inflated offline metric, then fix it.** Highest-leverage exercise in the repo.
9. `mlops/canary/canary_simulation.py` - traffic-shift state machine + rollback trigger.
10. `mlops/serving/` - containerize the model behind a tiny FastAPI endpoint.
11. `system_design/` - fill in templates using this project as your worked example,
    then mine it for STAR stories with real numbers.

## What "done" looks like

You should be able to run every script, look at real numbers it prints, and narrate
what happened out loud in under 90 seconds each - that's the actual bar the roadmap
describes.
