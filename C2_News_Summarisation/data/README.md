# C2 — Dataset: XSum (Extreme Summarisation)

**Downloaded automatically by the notebook** from Hugging Face: `datasets.load_dataset("EdinburghNLP/xsum")`
(falls back to the auto-converted Parquet version, `revision="refs/convert/parquet"`, if the loading script is not supported).

- Source: https://huggingface.co/datasets/EdinburghNLP/xsum (226,711 BBC articles with one-sentence summaries)
- Used: 20,000 train / 1,000 validation / 1,000 test articles, sampled with seed 42 from the official splits (empty documents removed first).
- Model checkpoints (GRU model, fine-tuned T5-small, SentencePiece model) are saved to Google Drive (`MyDrive/AI101_C2_checkpoints`) and are **not committed**.

Citation: S. Narayan, S. B. Cohen and M. Lapata, "Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization," EMNLP 2018.
