# B3 — Dataset: Women's E-Commerce Clothing Reviews

**Downloaded automatically by the notebook** with `kagglehub` (public dataset, no login needed):
`kagglehub.dataset_download("nicapotato/womens-ecommerce-clothing-reviews")`.
If that fails, the notebook asks you to upload your `kaggle.json` (Kaggle → Settings → API → Create New Token).
You can also put `Womens Clothing E-Commerce Reviews.csv` in this folder; the notebook uses a local copy first. **Do not commit the CSV.**

- Source: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
- 23,486 reviews × 10 columns; target `Rating` (1–5 stars, heavily skewed towards 5)
- Rows with empty review text are dropped; title and text are merged.
- **Not used as inputs:** `Recommended IND` (filled in at the same time as the rating → leakage) and `Clothing ID` (identifier).

Citation: N. Brooks (nicapotato), "Women's E-Commerce Clothing Reviews," Kaggle, 2018.
