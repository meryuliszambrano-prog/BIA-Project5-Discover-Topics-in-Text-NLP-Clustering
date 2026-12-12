# Project 5: Discover Topics in Text — Basic NLP with Unsupervised Learning

**BIA – Data Analytics and Artificial Intelligence Project** | Willis College
**Author:** Meryulis Zambrano | December 2026

*Versión en español: [README_ES.md](README_ES.md)*

## Question

Can **K-Means clustering** discover groups of documents about similar topics, **without being told the topic of any document**?

## Dataset

**20 Newsgroups** (loaded with Scikit-learn's `fetch_20newsgroups()`): 18,846 discussion posts from 20 online newsgroups about computers, sports, science, religion, politics and more. E-mail headers, signatures and quoted replies were removed. After cleaning, **16,633 documents** were used.

## Methods

| Step | What was done |
|---|---|
| 1. Explore | Number of documents and categories, example posts, document length |
| 2. Preprocess | Lowercase, remove punctuation and numbers, tokenization, remove stopwords and short words |
| 3. Represent | Bag of Words vs. TF-IDF example; `TfidfVectorizer` → 16,633 × 5,000 matrix |
| 4. Cluster | K-Means with K = 5 (labels never given to the model) |
| 5. Interpret | Top 10 words per cluster, example documents, comparison with real newsgroups |
| 6. Visualize | PCA scatter plot + one-cluster-at-a-time view |
| 7. Extension | Silhouette score and inertia for K = 2–10; assigning 5 new documents with `predict()` |

## Key Results

| Cluster | Documents | Common words | Topic |
|---|---|---|---|
| 0 | 10,208 (61%) | just, don, people, like, think | General discussion (mixed) |
| 1 | 1,834 | windows, file, program, dos | Computer software / Windows |
| 2 | 861 | god, jesus, bible, christ | Religion / Christianity |
| 3 | 1,212 | game, team, hockey, players | Sports (hockey and baseball) |
| 4 | 2,518 | drive, card, scsi, monitor, sale | Computer hardware and items for sale |

- **Religion** and **sports** were the purest clusters (96% of their documents from related newsgroups) and the most separated in the PCA chart.
- **61%** of the documents fell into one general cluster with everyday vocabulary.
- Silhouette score ≈ **0.006** (near 0 for every K from 2 to 10), and PCA kept only **1.0%** of the variance: text documents overlap a lot.
- **3 of 5** new documents were assigned to the expected cluster; texts about space and gun laws went to the general cluster, because K = 5 has no space or politics cluster.

## Main Lesson

TF-IDF and K-Means can find real topics in text without labels, but the groups follow **shared words, not meaning** (a car post with rear *windows* ended up in the software cluster), so a person is still needed to interpret them.

## Files

| File | Description |
|---|---|
| `Project5_MeryulisZambrano.ipynb` | Notebook in English (code, charts and answers) |
| `Proyecto5_MeryulisZambrano_ES.ipynb` | Notebook in Spanish |
| `Project5_Report_MeryulisZambrano.pdf` | Report in English |
| `Proyecto5_Informe_MeryulisZambrano_ES.pdf` | Report in Spanish |

## How to Run

Open the notebook in Google Colab or Jupyter and select **Run all**. The dataset is downloaded automatically by Scikit-learn (no files needed).
Libraries: `numpy`, `pandas`, `matplotlib`, `scikit-learn` (1.4 or later, for PCA on sparse data).

---
*AI tools (Claude) were used to support code development, code review, visualizations and report writing.*
