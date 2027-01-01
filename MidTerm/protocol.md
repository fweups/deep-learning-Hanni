# Midterm Protocol

## Research question
After removing duplicates and identifier-like features, how well do classical and neural baselines generalize to future CIC-IDS2017 traffic under a chronological train/validation/test split?

## Hypothesis
A chronological split with duplicate and identifier leakage checks will produce lower test PR-AUC/F1 than published random-split results on CIC-IDS2017.

## Main metric
PR-AUC.

## Secondary metrics
F1, precision, recall, FPR, training time, inference time per 1,000 samples.

## Leakage sources to check
1. Exact duplicate rows between train and test.
2. Identifier-like features: Flow ID, Source IP, Destination IP, Timestamp.

## Split method
Chronological by day: train = Monday–Wednesday, validation = Thursday, test = Friday.
Reason: it simulates future traffic and reduces session-level leakage.

## Baselines
1. Classical: logistic regression.
2. Neural: MLP.

## Threshold selection
Choose the decision threshold on the validation set for each model.

## Team size
Solo. Steps 1–4 only. No Extension M1 or M2.