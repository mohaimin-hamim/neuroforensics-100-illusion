# The 100% Illusion: Environment Bias and Leakage-Free Evaluation of Machine Learning and Deep Learning Models for Memory-Based Malware Detection

Memory-based malware detectors routinely report 99–100% accuracy on public
volatile-memory benchmarks. This project audits that claim. Under a
leakage-free protocol — deduplication, split-first preprocessing fitted on
training data only, a separate validation set, sample-group-aware splitting,
unseen-family and temporal stress tests, and feature/plugin-group ablations —
near-perfect scores survive every remedy. The signal is redundantly spread
across the feature space, consistent with a collection-environment difference
between benign and malware snapshots rather than learned malice.

## Key findings

- MemMal-D2024 is entirely contained within CIC-MalMem-2022 on the shared
  52-feature space, so cross-dataset validation between them is meaningless.
- Nine models, from logistic regression to a CNN–BiLSTM–attention network,
  saturate the deduplicated benchmark (99.8–100%).
- Tree ensembles make zero test errors; the deep model is significantly
  worse (exact McNemar p = 0.002) and slower.
- Removing the 20 most predictive features, or any entire Volatility plugin
  group, costs at most 0.07 percentage points.
- Leave-one-family-out mean recall is about 99.8%; the temporal
  (train ≤2020, test 2021) result remains above 99.95%.

## Repository contents

- `NeuroForensics-Paper.pdf` — the 24-page manuscript, including a
  related-work comparison table contrasting prior memory-based malware
  detection studies with this leakage-free audit.
- `figures/` — the 12 figures used in the manuscript.
- `notebooks/` — experiment notebook (to be added from the working Colab
  notebook before public release).
- `DATA.md` — dataset sources and why the datasets themselves are not
  redistributed here.

## Data

Experiments use CIC-MalMem-2022 and MemMal-D2024. See `DATA.md` for sources
and access notes. No dataset files are included in this repository.

## Authors

- Md. Abdul Mohaimin Ha Mim — Southeast University, Dhaka, Bangladesh.
  ORCID: 0009-0002-6154-4004. Contact: contact.mohaimin@gmail.com
- Makhluk Hasan
- Supervisor: Abid Ahmad, Lecturer, Southeast University, Bangladesh

## Status

Manuscript in preparation for journal submission. Please contact the
corresponding author before citing results.
