# C1 — Dataset: OPUS-100 (English–Urdu)

**Downloaded automatically by the notebook** from Hugging Face:
`datasets.load_dataset("Helsinki-NLP/opus-100", "en-ur")` (about 750k train, 2,000 validation and 2,000 test pairs).

- Source: https://huggingface.co/datasets/Helsinki-NLP/opus-100
- The training data is cleaned (empty, duplicate, length ratio > 3, > 30 words, no Urdu script) and an 80,000-pair random subset (seed 42) is used.
- SentencePiece models and model checkpoints are saved to Google Drive (`MyDrive/AI101_C1_checkpoints`) and are **not committed** (too large).
- Pretrained comparison model: `Helsinki-NLP/opus-mt-en-ur` (MarianMT), downloaded automatically.

Citation: B. Zhang, P. Williams, I. Titov and R. Sennrich, "Improving massively multilingual neural machine translation and zero-shot translation," ACL 2020.
