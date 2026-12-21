# SI-HCPN — Random Forest qualification evidence

**Status:** Documentation published; trained model, dataset, test predictions and plots **await binary upload**. This README is not a link to an already deposited dataset.

## Curated archive inventory

- `random_forest_peak_bundle.joblib` — trained RF bundle (approximately **339 MB** uncompressed); should be hosted as a release asset or through Git LFS, not ordinary Git.
- `smart_grid_dataset_12min.csv` — frozen 12-minute synthetic corpus, **172,800 rows** (12 zones, 120 days).
- `test_predictions.csv` — **25,920** chronological holdout predictions (days 103–120).
- `metrics.csv`, `metrics_public.json` — reported metrics and threshold; the public JSON removes local-machine paths.
- `energy_preservation_audit.csv`, `feature_importances.csv` — diagnostic and feature evidence.
- Six PNG evaluation figures, `SHA256SUMS.txt` — charts and integrity hashes.

## Match to the manuscript

The archived reported holdout measures match the manuscript numerically: **F1=0.923998**, **ROC–AUC=0.985162**, **PR–AUC=0.983693**, threshold **0.425**, and confusion matrix **TN=13,341; FP=971; FN=806; TP=10,802**. Training/validation/test day ranges are 1–84 / 85–102 / 103–120.

These are *offline qualification results* on synthetic data. They do not establish physical energy savings, comparative controller superiority, full SI-HCPN runtime reproducibility, or physical feasibility. The serialized model has not been independently executed during archive curation. Joblib/pickle artifacts must only be loaded from trusted sources.

**Upload procedure:** Upload the files from the curated Random Forest ZIP; place the oversized `.joblib` in a GitHub Release and add the exact release link here. Check all SHA-256 digests after upload.
