# B1 — Dataset: Real or Fake Job Posting Prediction (EMSCAD)

**Downloaded automatically by the notebook** with `kagglehub` (public dataset, no login needed):
`kagglehub.dataset_download("shivamb/real-or-fake-fake-jobposting-prediction")`.
If that fails, the notebook asks you to upload your `kaggle.json` (Kaggle → Settings → API → Create New Token) and uses the Kaggle CLI.
You can also put `fake_job_postings.csv` in this folder; the notebook uses a local copy first. **Do not commit the CSV.**

- Source: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction
- Original: Employment Scam Aegean Dataset (EMSCAD), University of the Aegean
- 17,880 job postings × 18 columns; target `fraudulent` (866 fraudulent, about 4.8%)
- `job_id` is dropped; exact duplicate postings are removed before splitting.

Citation: S. Vidros, C. Kolias, G. Kambourakis and L. Akoglu, "Automatic detection of online recruitment frauds: Characteristics, methods, and a public dataset," Future Internet, 9(1):6, 2017.
