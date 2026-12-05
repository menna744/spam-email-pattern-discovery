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
