# AI-101 Machine Learning Assignment — Three Data Modalities

| | |
|---|---|
| Name | Muhammad Ibrahim Saqib |
| Roll No. | 70177879 |
| Section | BS-RAI-A |
| Course | AI-101 Introduction to Artificial Intelligence, Fall 2026 — Dr. Muhammad Awais |
| Repository | https://github.com/ibrahimsaqib-ai/AI101-ML-Assignment-70177879 |

## Graded tasks (one per pool)
| Pool | Task | Notebook | Report |
|---|---|---|---|
| A — numerical | **A2** Concrete Compressive Strength (regression) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177879_A2_Report.pdf](A2_Concrete_Strength/report/70177879_A2_Report.pdf) |
| B — numbers + text | **B1** Fraudulent Job Posting Detection | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177879_B1_Report.pdf](B1_Fake_Job_Postings/report/70177879_B1_Report.pdf) |
| C — sequence-to-sequence | **C1** English → Urdu Machine Translation | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177879_C1_Report.pdf](C1_English_Urdu_Translation/report/70177879_C1_Report.pdf) |

## Bonus — all nine tasks completed
| Task | Notebook | Report |
|---|---|---|
| A1 Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70177879_A1_Report.pdf](A1_Breast_Cancer/report/70177879_A1_Report.pdf) |
| A3 Dry Bean Varieties | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70177879_A3_Report.pdf](A3_Dry_Bean/report/70177879_A3_Report.pdf) |
| B2 Wine Review Scores | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70177879_B2_Report.pdf](B2_Wine_Reviews/report/70177879_B2_Report.pdf) |
| B3 Clothing Review Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70177879_B3_Report.pdf](B3_Clothing_Reviews/report/70177879_B3_Report.pdf) |
| C2 News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177879_C2_Report.pdf](C2_News_Summarisation/report/70177879_C2_Report.pdf) |
| C3 Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177879_C3_Report.pdf](C3_Image_Captioning/report/70177879_C3_Report.pdf) |

The three graded tasks are listed above; the six tasks in this table are submitted for the bonus.

## Repository layout
Each task folder contains the executed notebook (`<Task>_notebook.ipynb`), `figures/` (all plots), `results/` (all result tables as CSV),
`data/README.md` (how to obtain the dataset — datasets are not committed) and `report/` (the PDF report and its LaTeX source in `report/source/`).

## How to run
1. Open a task notebook in Google Colab (File → Upload notebook), or run locally after `pip install -r requirements.txt` (Python 3.11).
2. Pool A and B tasks run on CPU. **C1, C2 and C3 need a GPU**: Colab → Runtime → Change runtime type → T4 GPU (checkpoints are saved to Google Drive). C3 was run on Kaggle Notebooks (GPU T4, Internet on), where the Drive step is skipped automatically.
3. Runtime → Run all. Datasets are downloaded automatically (UCI via `ucimlrepo`, Kaggle via `kagglehub`, OPUS-100 and XSum via Hugging Face `datasets`).
4. Random seed 42 is fixed in every notebook.

Report sources compile with pdfLaTeX, except `C1_English_Urdu_Translation/report/source/C1_Report.tex`, which needs **XeLaTeX** (Urdu text; the Amiri font is included under the SIL Open Font License).

## AI use
See [AI_DISCLOSURE.md](AI_DISCLOSURE.md). Every report also ends with its own AI Use Disclosure.
