# Full-pipeline simulation benchmark — December 26, 2026

Custom anatomical neural tree and virtual nervous system, all sensor inputs included. Both models use matched synthetic datasets and horse-level splits; calibration uses two disjoint validation subsets (600 visits each). No test cases were used to fit calibration.

| Evaluation cohort | Metric | Classical | Hybrid quantum simulator |
|---|---|---:|---:|
| Original held-out: 1,200 cases | Correct region or normal state | 91.00% | 91.08% |
| Original held-out | Correct recognition of normal state | 94.41% | 95.10% |
| Original held-out | Correct anomaly localization | 89.11% | 88.85% |
| Independent: 1,200 cases | Correct region or normal state | 90.92% | 91.58% |
| Independent | Correct recognition of normal state | 92.48% | 94.47% |
| Independent | Correct anomaly localization | 89.97% | 89.84% |

Original cohort: 771 abnormal, 429 normal synthetic cases. Independent cohort: 748 abnormal, 452 normal synthetic cases. Localization is the proportion of all anomalous cases assigned the exact reference region. Overall accuracy is correct region or correct normal state. Percentages are rounded.

The independent set showed an improvement in overall and normal-state recognition for the hybrid, but not in localization. The original held-out overall accuracy was lower after calibration than before for the hybrid (91.08% vs 91.50%). These exploratory comparisons do not establish a statistically demonstrated quantum advantage. No physical quantum processor was used. No physiological data were collected from sensor hardware for this benchmark. 

The [project research page](https://www.goldendragonai.com/solutions/animal-health#equine-sensor-results) contains the preceding full sensor readings and loss-of-signal benchmark, clearly separate from this calibrated evaluation.

Copyright © 2026 Svetlana Rumyantseva / Golden Dragon AI Studio. All rights reserved.
