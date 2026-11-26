# Phishing Detection with Machine Learning

A machine-learning project that classifies websites as phishing or legitimate, and tests how much of the headline accuracy survives when the evaluation is made harder and more realistic.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/blvssng/phishing-detection-machine-learning/blob/main/notebooks/phishing_detection_v2.ipynb)

> **Project status:** Initial model comparison complete. Extended experiments (URL-only features, domain-grouped split) are implemented in `notebooks/phishing_detection_v2.ipynb`; results below marked **TBD** are filled in from `results/metrics.csv` after the notebook is run.

## TL;DR

- On the PhiUSIIL dataset, a plain logistic regression and a random forest both score about 100% on a random held-out split (the random forest made **0 errors in 47,159 URLs**). Even after removing the strongest feature, accuracy stayed at **99.98%**.
- Scores this high say the dataset is easy, not that the models are strong. So this project asks two harder questions: how well do models do using **only features available before visiting a page**, and how well do they do on **domains they have never seen**?
- **Answer: TBD.** *(Fill in from the notebook, for example: "A URL-only random forest catches X% of phishing at a 0.1% false-positive rate on unseen domains, compared with Y% using all features.")*

## Research question

Which signals separate phishing from legitimate websites in this dataset, and how much of that performance remains when the model can only use the URL itself, and is tested on domains it has not seen?

**Supporting questions**
- How do logistic regression, random forest and gradient boosting compare on precision, recall, F1, PR-AUC and recall at a low false-positive rate?
- Does the result depend on the features that need the page to be fetched, or on features that compare a URL against a reference set?
- What is the trade-off between missing a phishing site and wrongly flagging a legitimate one?

## Data

- **Dataset:** [PhiUSIIL Phishing URL Dataset](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset) (Prasad & Chandra, 2024), from the UCI Machine Learning Repository.
- **Size:** 235,795 URLs: 134,850 legitimate (57.2%) and 100,945 phishing (42.8%), before deduplication.
- **Features:** 50 numeric features derived from URL structure and webpage content.
- **Licence:** CC BY 4.0.
- **Citation:** Prasad, A. & Chandra, S. (2024). *PhiUSIIL Phishing URL (Website)* [Dataset]. UCI Machine Learning Repository.

### Data preparation

- **Label handling:** In the source data, `label = 1` means legitimate and `label = 0` means phishing. A new `is_phishing` column is `1` for phishing, so phishing is the positive class for every metric.
- **Duplicates:** The first run checked for fully duplicated rows and found none. Because every row has a unique `FILENAME`, that check could not catch repeated URLs, so v2 checks duplicate **URLs and domains** and conflicting labels. Results: **TBD**.
- **Missing values:** none found.
- **Excluded columns:** raw text fields (`URL`, `Domain`, `Title`, `TLD`), `FILENAME`, and both label columns (to prevent target leakage).

## Approach

### Feature groups

Features are grouped by when they are available and how they are computed. The grouping is based on the feature names and should be checked against the dataset paper's definitions.

| Group | Features | Available before visiting the page? |
|---|---:|---|
| URL-lexical | 19 | Yes |
| Reference-statistic scores (`URLSimilarityIndex`, `TLDLegitimateProb`, `URLCharProb`) | 3 | Yes, but they depend on a reference set and may act as label proxies |
| Page-content | 28 | No, the page must be fetched first |

### Experiments

Every combination of:

- **Split:** random stratified 80/20 (the original setup), and a **domain-grouped** 80/20 split where no domain appears in both train and test.
- **Feature set:** all features; all except the reference-statistic scores; URL-lexical only; page-content only.
- **Model:** logistic regression (scaled), random forest (100 trees), histogram gradient boosting.

Metrics: precision, recall, F1, ROC-AUC, PR-AUC, recall at 0.1% and 1% false-positive rate, and raw error counts. Feature reliance is measured with **permutation importance** on held-out data. Misclassified URLs are inspected by hand.

## Results

### Initial run (random split, all numeric features)

Test set of 47,159 URLs (20,189 phishing, 26,970 legitimate).

| Model | Phishing missed | Legitimate wrongly flagged |
|---|---:|---:|
| Logistic regression | 5 | 0 |
| Random forest | 0 | 0 |
| Random forest without `URLSimilarityIndex` | 6 | 4 |

The random forest without `URLSimilarityIndex` is an ablation rather than a separate model. Impurity-based importance in this run spread across several features (`URLSimilarityIndex`, `NoOfExternalRef`, `LineOfCode`, `NoOfSelfRef`, `NoOfImage`), which is why removing one feature changed so little.

### Extended experiments (v2)

**TBD:** paste the table below from `results/metrics.csv` after running the notebook (random forest, recall at 0.1% false-positive rate shown as an example).

| Feature set | Random split | Domain-grouped split |
|---|---:|---:|
| All features | TBD | TBD |
| No reference-statistic scores | TBD | TBD |
| URL-lexical only | TBD | TBD |
| Page-content only | TBD | TBD |

![Recall by feature set](images/recall_by_feature_set.png)

![Precision-recall curves](images/pr_curves.png)

![Permutation importance](images/permutation_importance.png)

## Key findings

Confirmed by the initial run:

- Every model scored near-perfectly on the random split, and a linear model matched a random forest. That points to a dataset that is close to linearly separable, not to a strong model.
- Removing the single most important feature barely changed the result (10 errors in 47,159), so the signal is spread across many redundant features.

To confirm after running v2 (**TBD**):

- How much performance drops with URL-lexical features only, and whether the drop is larger on the domain-grouped split.
- How much of the original test set shared a domain with the training set (the notebook prints this).
- Which features still matter once importance is measured by permutation, and whether the misclassified URLs show a pattern.

## Limitations

- Scores this high likely overstate real-world performance. The data comes from one public source, and legitimate and phishing pages may have been collected differently.
- Page-content features need the page to be fetched, so they cannot support blocking a link before a user visits it.
- Train and test data come from the same collection, so neither split measures performance on new or AI-assisted phishing techniques.
- The feature grouping is a judgement from feature names, not from the paper's formulas.
- Feature importance shows what a model uses, not what causes a site to be phishing.
- No fresh-feed test has been run yet (see Next steps).

## How to reproduce

```bash
git clone https://github.com/blvssng/phishing-detection-machine-learning.git
cd phishing-detection-machine-learning
pip install -r requirements.txt
```

1. Download `PhiUSIIL_Phishing_URL_Dataset.csv` from the [UCI page](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset) and place it in `data/`.
2. Run `notebooks/phishing_detection_v2.ipynb` top to bottom (or open it in Colab with the badge above and upload the CSV).
3. Outputs are written to `results/metrics.csv`, `images/` and `models/`. The random seed is fixed at `42`.

## Repository structure

```text
phishing-detection-machine-learning/
├── README.md
├── requirements.txt
├── data/          # place the UCI CSV here (not committed)
├── notebooks/     # phishing_detection_v2.ipynb (and the original notebook)
├── results/       # metrics.csv from the experiment grid
├── images/        # figures used in this README
└── models/        # saved URL-lexical random forest + feature list
```

## If this ran in production

Design notes only. None of this is implemented.

- **Feature availability:** a pre-visit link filter can only use URL-lexical features, which is why that is the headline experiment. Page-content features would suit a second-stage check after the page is fetched in a sandbox.
- **Feature extraction:** scoring a raw URL needs a reproducible extractor for the dataset's URL features. The saved model cannot score raw URLs without one.
- **Thresholds:** choose the decision threshold from the false-positive budget (the notebook's threshold table), not the default 0.5.
- **Batch scoring and monitoring:** score new URLs in batches, log feature distributions and prediction rates, and alert on drift, since phishing tactics change quickly.
- **Retraining:** refresh with newly labelled phishing feeds and re-run the domain-grouped evaluation each time.

## Next steps

- Test the saved model on a **fresh feed** of phishing URLs and recent legitimate URLs collected after this dataset was published.
- Build the URL feature extractor so raw links can be scored.
- Add SHAP for per-prediction explanations.

## Responsible use

This is a defensive project focused on analysing and detecting phishing. It does not provide tools or instructions for carrying out attacks.

## AI tools disclosure

AI tools were used to assist with code and documentation. The analysis and outputs are reviewed and validated by the author.

## Author

**Blessing Muchirahondo**, data professional based in Johannesburg, South Africa.
