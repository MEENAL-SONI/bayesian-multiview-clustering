# Bayesian Multiview Clustering on Palmer Penguins

Comparison of MV-FCM, MV-Bayesian GMM and MV-Bayesian FCM on the Palmer Penguins
dataset (342 complete observations, two feature views).

| Method | ACC | ARI |
|---|---|---|
| MV-FCM | 0.9152 | 0.7928 |
| MV-Bayesian GMM | 0.9795 | 0.9450 |
| MV-Bayesian FCM | 0.8977 | 0.7575 |

Single run. ACC and ARI use the same observations used for fitting,
so they are not test accuracy.

## How to run
1. `pip install -r requirements.txt`
2. Open `Bayesian_Multiview_Clustering.ipynb` and run all cells.

Report: `research paper .pdf`
## Note on extra figures

`graphA_bayes_vs_fcm.png`, `graphB_multiview.png` and `graphC_everything.png`
come from an earlier study with a different setup (four joined features, and
additional methods). They are not part of the three-method comparison above.
