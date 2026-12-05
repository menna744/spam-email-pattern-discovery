# Spam Email Filtering Using TF-IDF and Cosine Similarity

A Data Mining course project focused on measuring textual similarity between emails and discovering recurring spam patterns using classical text mining techniques.

## Project Objective

The objective is to preprocess email text, represent emails as numerical vectors using TF-IDF, calculate cosine similarity, and group similar spam emails. The project also compares the effects of Porter Stemming and WordNet Lemmatization on text representation and similarity analysis.

## Dataset

The project uses the **Enron-Spam Dataset**, a collection of emails labeled as Spam or Ham (legitimate email).

- [Dataset source](https://github.com/MWiechmann/enron_spam_data)
- [Download dataset (ZIP)](https://github.com/MWiechmann/enron_spam_data/raw/master/enron_spam_data.zip)

The dataset contains email subjects, messages, labels, and dates. The subject and message are combined to form the email text used for analysis.

After data preparation, the dataset used in the current implementation contains **33,665 emails**.

> **Note:** The dataset is not included in this repository. Download and extract the ZIP file, then place the CSV file inside `data/raw/`.

## Project Pipeline

| Phase | Description | Status |
| :--- | :--- | :--- |
| **1. Data Preparation & EDA** | Handle missing values and duplicates, combine subject and message, and explore class distribution and email lengths. | Completed |
| **2. Text Preprocessing** | Text cleaning, tokenization, stopword removal, Porter Stemming, POS tagging, and WordNet Lemmatization. | Completed |
| **3. Feature Extraction** | Generate TF-IDF vectors and apply vocabulary filtering. | Completed |
| **4. Similarity Analysis** | Compute cosine similarity and analyze similarity distributions. | Completed |
| **5. Spam Pattern Discovery** | Group similar emails and identify recurring spam patterns. | Completed |
| **6. Evaluation** | Evaluate spam grouping precision and compare the preprocessing representations. | Completed |

## Text Preprocessing

Three separate text representations are generated for comparison:

1. **Clean Text:** Text cleaning, tokenization, and stopword removal.
2. **Stemming:** Clean text processed using the Porter Stemmer.
3. **Lemmatization:** Clean text processed using the WordNet Lemmatizer with POS tags.

Stemming and lemmatization are applied independently to compare their effects on the text representation.

### Vocabulary Size After Preprocessing

| Representation | Unique Words |
| :--- | ---: |
| Clean Text | 157,162 |
| Stemming | 132,242 |
| Lemmatization | 148,364 |

## TF-IDF Feature Extraction

Each text representation is converted into a sparse TF-IDF matrix using the same configuration:

| Parameter | Value |
| :--- | :--- |
| `max_features` | `10000` |
| `min_df` | `2` |
| `max_df` | `0.95` |
| `ngram_range` | `(1, 2)` |
| `sublinear_tf` | `True` |

The feature limit reduces dimensionality and computational cost. It does not make the three vocabularies or their TF-IDF weights identical.

### Current Feature Extraction Results

| Representation | Matrix Shape | Non-zero Values | Sparsity |
| :--- | :--- | ---: | ---: |
| Clean Text | 33,665 × 10,000 | 3,066,012 | 99.09% |
| Stemming | 33,665 × 10,000 | 3,151,686 | 99.06% |
| Lemmatization | 33,665 × 10,000 | 3,088,240 | 99.08% |

The matrices are stored in CSR sparse format for efficient storage and computation.

## Repository Structure

```text
spam-email-pattern-discovery/
├── data/
│   ├── raw/                  # Downloaded dataset (not included)
│   ├── processed/            # Generated CSV files
│   └── features/             # Generated TF-IDF matrices and vectorizers
├── notebooks/
│   ├── 1_data_eda.ipynb
│   ├── 2_text_preprocessing.ipynb
│   ├── 3_feature_extraction.ipynb
│   ├── similarity_analysis.ipynb
│   ├── clustering.ipynb
│   └── evaluation.ipynb
├── results/
│   ├── figures/              # Generated visualizations
│   └── *.csv                 # Clustering, similarity and evaluation tables
├── src/                      # Source code modules
├── .gitignore
├── README.md
└── requirements.txt

## Results

All three text representations (clean, Porter stemming, WordNet lemmatization) were evaluated with the same settings: 33,665 emails, 17,120 of them spam, and TF-IDF with 10,000 features.

### Spam pattern discovery (KMeans, k = 20, spam emails only)

| Representation | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ | Cohesion / Separation ↑ |
| :--- | ---: | ---: | ---: | ---: |
| Clean Text | **0.0526** | **2.066** | **468.0** | **2.72** |
| Stemming | 0.0485 | 2.141 | 449.0 | 2.42 |
| Lemmatization | 0.0490 | 2.103 | 457.7 | 2.54 |

Silhouette scores are low, which is normal for high-dimensional sparse TF-IDF text, so the relative comparison and the cluster contents matter more than the absolute value.

**Patterns found.** The top words of the clusters show clear recurring spam types:

| Spam pattern | Example top terms |
| :--- | :--- |
| Online pharmacy | prescription, viagra, cialis, soft tab, medication |
| Pirated software | adobe, software, xp, window, localize |
| Lottery / prize scams | lottery, claim, prize, winner |
| Loans and mortgages | rate, loan, mortgage, low rate |
| Bank / money transfer | fund, account, bank, money |
| Stock and investment tips | stock, investment advice, company, report |
| Logo and stationery design | logo, stationery, business, identity |
| Non-English spam | de, para, que |
| Unsubscribe / click-link spam | click, remove, email, mail, please |

One large generic cluster (about 36% of the spam) mixes many general advertising emails, so the grouping is not perfectly clean.

**Grouping precision.** On average, 96% of the emails in a cluster contain at least one of that cluster's top-5 words, against about 16–18% for emails in other clusters. The size-weighted precision is 83.1% (clean), 83.2% (stemming) and 83.7% (lemmatization).

**Agreement between representations.** The clusterings are fairly similar to each other (ARI 0.72–0.79, NMI 0.77–0.83), so stemming and lemmatization do not change the discovered patterns much.

### Spam detection with cosine similarity (kNN, k = 5, 80/20 split)

| Representation | Accuracy | Precision | Recall | F1 |
| :--- | ---: | ---: | ---: | ---: |
| Clean Text | 0.9865 | 0.9854 | 0.9880 | 0.9867 |
| Stemming | 0.9868 | 0.9854 | 0.9886 | **0.9870** |
| Lemmatization | 0.9860 | 0.9846 | 0.9880 | 0.9863 |

### Similarity analysis

The average cosine similarity gap between spam-spam and spam-ham pairs is about 0.010 for all three representations (0.0095 for clean text and stemming, 0.0099 for lemmatization). Representations barely differ here either.

### Conclusion

- Spam emails form recognizable recurring patterns (pharmacy, software, lottery, loans, stock tips and others).
- Clean text gives the best clustering quality (highest silhouette and lowest Davies-Bouldin), but the differences are small.
- All three representations detect spam with about 98.6–98.7% accuracy, so Porter stemming and WordNet lemmatization do not give a meaningful improvement over simple clean text.
- Most kNN mistakes are very short emails, obfuscated spam made of broken text, and ham emails that use sales-like language.

### Limitations

- TF-IDF ignores word meaning and word order.
- KMeans needs k in advance and produced one very large generic cluster.
- The TF-IDF weights were computed on all emails before the train/test split, the same for every representation.
- Cluster precision is estimated from top-word coverage, not from official spam-type labels.

### Figures

![Confusion matrices](results/figures/eval_confusion_matrices.png)
![Representation comparison](results/figures/eval_representation_comparison.png)
![Spam clusters in 2D](results/figures/spam_clusters_2d.png)
