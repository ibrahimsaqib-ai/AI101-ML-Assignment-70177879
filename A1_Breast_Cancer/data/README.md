# A1 — Dataset: Breast Cancer Wisconsin (Diagnostic)

**Nothing to download.** The notebook loads the data with:

```python
from sklearn.datasets import load_breast_cancer
raw = load_breast_cancer(as_frame=True)
```

- Source: UCI Machine Learning Repository, dataset id 17 — https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- Licence: CC BY 4.0
- 569 samples × 30 numeric features; 212 malignant, 357 benign
- Note: in scikit-learn `target = 0` is malignant. The notebook flips it so that malignant = 1 (positive class).

Citation: W. Wolberg, O. Mangasarian, N. Street and W. Street, "Breast Cancer Wisconsin (Diagnostic)," UCI Machine Learning Repository, 1993. https://doi.org/10.24432/C5DW2B
