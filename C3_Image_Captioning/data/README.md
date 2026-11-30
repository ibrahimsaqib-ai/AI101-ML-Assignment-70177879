# C3 — Dataset: Flickr8k

**Downloaded automatically by the notebook** with `kagglehub` (public dataset, no login needed):
`kagglehub.dataset_download("adityajn105/flickr8k")` → `Images/` (8,091 JPEG photos) and `captions.txt` (columns `image,caption`; 5 captions per image).
If that fails, the notebook asks you to upload your `kaggle.json`. **Do not commit the images** (about 1 GB).

- Source: https://www.kaggle.com/datasets/adityajn105/flickr8k
- Split **by image** (seed 42): 6,000 train / 1,000 validation / 1,091 test images.
- ResNet-50 features are cached locally in Colab (`c3_features.pt`, about 1.6 GB, not committed); model checkpoints are saved to Google Drive (`MyDrive/AI101_C3_checkpoints`).

Citation: M. Hodosh, P. Young and J. Hockenmaier, "Framing image description as a ranking task: Data, models and evaluation metrics," JAIR 47, 2013.
