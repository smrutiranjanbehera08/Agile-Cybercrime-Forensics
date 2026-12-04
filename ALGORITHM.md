# Algorithm and implementation notes

For each CSV row, the demo computes a transparent triage score. It does not use the dataset `label` or `attack_cat` field to calculate the score.

- `rate > 1000`: +30
- `spkts > 100`: +15
- `sbytes > 50000`: +15
- `ct_srv_src` (or supported similar connection-count field) > 20: +20
- `0 < sttl < 20`: +10
- `spkts > 0` and `dpkts == 0`: +10
- Cap at 100.

Priority thresholds: HIGH >= 60; MEDIUM >= 30; LOW < 30.

The application then:
1. Selects records with score >= 30 for review.
2. Displays source row, protocol, service, score, priority and indicators.
3. Creates recommendations based on the observed indicators.
4. Checks that each selected row has at least one explanatory indicator.
5. Produces a downloadable text report.

These are illustrative heuristics. They are not validated detection thresholds and must not be represented as accuracy, precision or recall. A proper evaluation needs labelled data, a fixed train/test protocol, confusion matrix and documented metrics.
