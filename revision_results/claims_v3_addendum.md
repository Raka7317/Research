# Revision-3 addendum (auto-generated from this run)


## Attack families / adaptive / gradual drift (post-drift F1 without AL -> with AL)
- attack: path: pre 0.983; no-AL 0.778; AL 0.923; detection delay 246
- attack: subdomain: pre 0.983; no-AL 0.972; AL 0.983; detection delay 26752
- attack: query: pre 0.983; no-AL 0.723; AL 0.956; detection delay 202
- attack: homoglyph: pre 0.983; no-AL nan; AL nan; detection delay nan
- attack: hyphen: pre 0.983; no-AL nan; AL nan; detection delay nan
- attack: combined: pre 0.983; no-AL 0.513; AL 0.930; detection delay 98
- attack: gradual path (ramp 5000): pre 0.983; no-AL 0.778; AL 0.933; detection delay 4041
- attack: adaptive best-of-6: pre 0.983; no-AL 0.466; AL 0.895; detection delay 64
- Families that barely reduce the no-AL F1 are NOT effective evasions against this model; say so instead of presenting them as drift.

## Natural dataset shift (in-distribution -> External-2)
- natural shift: MAIN (500): AUC 0.885 -> 0.954; F1 0.936 -> 0.964; detection delay 561
- natural shift: budget 100: AUC 0.885 -> 0.922; F1 0.934 -> 0.947; detection delay 545
- natural shift: budget 250: AUC 0.885 -> 0.923; F1 0.934 -> 0.946; detection delay 545
- natural shift: budget 1000: AUC 0.885 -> 0.973; F1 0.934 -> 0.968; detection delay 545
- natural shift: label-free PH trigger: AUC 0.885 -> 0.952; F1 0.934 -> 0.960; detection delay 155
- External-2 is 89% phishing: prefer AUC. This is a naturally shifted stream but still not a timestamped, evolving campaign.

## Stacking / value of components (paired bootstrap)
- GramBeddings hybrid (ML+DL+IF) vs Baseline: pretrained distilbert-base-uncased (fine-tuned, 575k URLs): dF1 -0.00452 [-0.00519, -0.00379], dAUC -0.00127 [-0.00143, -0.00111]
- stack: all models + IF vs Baseline: pretrained distilbert-base-uncased (fine-tuned, 575k URLs): dF1 +0.00119 [+0.00075, +0.00162], dAUC +0.00014 [+0.00010, +0.00018]
- stack: all models (no IF) vs Baseline: pretrained distilbert-base-uncased (fine-tuned, 575k URLs): dF1 +0.00160 [+0.00118, +0.00201], dAUC +0.00017 [+0.00012, +0.00021]
- Isolation-Forest value: (all + IF) minus (all, no IF) vs paired: dF1 -0.00041 [-0.00064, -0.00019], dAUC -0.00003 [-0.00004, -0.00002]
- Claim an Isolation-Forest or stacking benefit ONLY if the CI excludes 0 and the effect is practically relevant; otherwise describe the IF as a low-cost auxiliary signal.

## Still-open limitations
- No timestamped data -> no true temporal validation.
- All drifts are simulated or dataset shifts, not an observed phishing campaign; the oracle is simulated.
- DeepTCN width/depth/dropout still not swept.
- OOD-robustness retraining uses REPEAT_TRAIN_FRAC of the training data and few seeds.