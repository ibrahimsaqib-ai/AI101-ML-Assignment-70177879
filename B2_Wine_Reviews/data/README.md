# B2 — Dataset: Wine Reviews (WineEnthusiast)

**Downloaded automatically by the notebook** with `kagglehub` (public dataset, no login needed):
`kagglehub.dataset_download("zynicide/wine-reviews")`, file `winemag-data-130k-v2.csv`.
If that fails, the notebook asks you to upload your `kaggle.json` (Kaggle → Settings → API → Create New Token).
You can also put `winemag-data-130k-v2.csv` in this folder; the notebook uses a local copy first. **Do not commit the CSV** (it is about 50 MB).

- Source: https://www.kaggle.com/datasets/zynicide/wine-reviews
- About 130,000 reviews × 13 columns (+ an unnamed index column, read with `index_col=0`); target `points` (80–100)
- The raw file contains thousands of exact duplicate reviews; the notebook removes them before splitting and prints how many.

Citation: Z. Thoutt, "Wine Reviews," Kaggle, 2017.
