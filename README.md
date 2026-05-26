# Natural Language Processing Course Package

This repository contains a formal, classroom-ready package for teaching and practicing introductory Natural Language Processing concepts. The material is organized around tokenization, text preprocessing, text representation, language modeling intuition, sentiment analysis, evaluation, and aspect-level sentiment analysis.

All notebooks are designed to run directly in Google Colab. The examples use small built-in datasets so that students can execute the material without downloading external corpora.

## Learning Outcomes

After completing this package, students should be able to:

1. Explain the role of NLP in Artificial Intelligence.
2. Describe a practical NLP pipeline from raw text to prediction.
3. Apply basic text preprocessing techniques.
4. Perform character-level, word-level, punctuation-aware, and subword-style tokenization.
5. Build vocabularies and convert tokens into token IDs.
6. Represent text using Bag-of-Words and TF-IDF.
7. Understand the intuition behind embeddings and contextual meaning.
8. Build a small n-gram language model.
9. Implement a rule-based sentiment analyzer.
10. Train and evaluate a classical machine-learning sentiment classifier.
11. Interpret confusion matrices and classification metrics.
12. Perform a simple aspect-based sentiment analysis.
13. Analyze common sentiment-analysis errors such as negation, sarcasm, domain shift, and mixed sentiment.

## Repository Structure

```text
nlp_course_github_package/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── sample_reviews.csv
│   └── nlp_sentences.csv
├── notebooks/
│   ├── 00_index.ipynb
│   ├── examples/
│   │   ├── 01_nlp_pipeline_basics.ipynb
│   │   ├── 02_text_preprocessing.ipynb
│   │   ├── 03_regex_tokenization.ipynb
│   │   ├── 04_character_word_subword_tokenization.ipynb
│   │   ├── 05_vocabulary_and_token_ids.ipynb
│   │   ├── 06_bag_of_words.ipynb
│   │   ├── 07_tfidf_representation.ipynb
│   │   ├── 08_simple_embeddings_similarity.ipynb
│   │   ├── 09_contextual_meaning_demo.ipynb
│   │   ├── 10_ngram_language_model.ipynb
│   │   ├── 11_rule_based_sentiment.ipynb
│   │   ├── 12_ngrams_for_sentiment.ipynb
│   │   ├── 13_logistic_regression_sentiment.ipynb
│   │   ├── 14_evaluation_metrics.ipynb
│   │   └── 15_aspect_based_sentiment.ipynb
│   └── practice/
│       ├── 01_practice_preprocessing_tokenization.ipynb
│       ├── 02_practice_vocabulary_bow_tfidf.ipynb
│       ├── 03_practice_rule_based_sentiment.ipynb
│       ├── 04_practice_train_evaluate_classifier.ipynb
│       └── 05_practice_aspect_sentiment_error_analysis.ipynb
├── scripts/
│   └── examples/
│       ├── 01_nlp_pipeline_basics.py
│       ├── ...
│       └── 15_aspect_based_sentiment.py
└── src/
    └── nlp_course/
        ├── __init__.py
        └── utils.py
```

## Running in Google Colab

### Option 1: Upload the Notebook

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload any notebook from `notebooks/examples/` or `notebooks/practice/`.
4. Run the cells from top to bottom.

### Option 2: Use the Repository After Uploading to GitHub

After this package is uploaded to GitHub, open any notebook in GitHub and choose **Open in Colab**, or manually open the notebook through Colab using the GitHub URL.

### Option 3: Run Locally

```bash
pip install -r requirements.txt
jupyter notebook
```

The code examples use standard libraries commonly available in Colab:

- NumPy
- Pandas
- scikit-learn
- Matplotlib
- Python standard library modules such as `re` and `collections`

## Code Examples

The package includes 15 individual examples. Each example focuses on one concept.

| No. | Notebook | Concept |
|---:|---|---|
| 01 | `01_nlp_pipeline_basics.ipynb` | End-to-end NLP pipeline |
| 02 | `02_text_preprocessing.ipynb` | Lowercasing, normalization, punctuation decisions |
| 03 | `03_regex_tokenization.ipynb` | Whitespace vs. punctuation-aware tokenization |
| 04 | `04_character_word_subword_tokenization.ipynb` | Character, word, and subword tokenization |
| 05 | `05_vocabulary_and_token_ids.ipynb` | Vocabulary construction and token IDs |
| 06 | `06_bag_of_words.ipynb` | Bag-of-Words representation |
| 07 | `07_tfidf_representation.ipynb` | TF-IDF representation |
| 08 | `08_simple_embeddings_similarity.ipynb` | Dense vector intuition and similarity |
| 09 | `09_contextual_meaning_demo.ipynb` | Contextual meaning using local context |
| 10 | `10_ngram_language_model.ipynb` | Bigram language model |
| 11 | `11_rule_based_sentiment.ipynb` | Lexicon-based sentiment scoring |
| 12 | `12_ngrams_for_sentiment.ipynb` | N-grams for sentiment phrases |
| 13 | `13_logistic_regression_sentiment.ipynb` | TF-IDF + Logistic Regression sentiment classifier |
| 14 | `14_evaluation_metrics.ipynb` | Accuracy, precision, recall, F1-score, confusion matrix |
| 15 | `15_aspect_based_sentiment.ipynb` | Simple aspect-based sentiment analysis |

## Practice Sessions

The package includes five practice notebooks for student work.

| No. | Notebook | Student Task |
|---:|---|---|
| 01 | `01_practice_preprocessing_tokenization.ipynb` | Build a sentiment-aware tokenizer |
| 02 | `02_practice_vocabulary_bow_tfidf.ipynb` | Construct vocabulary, BoW, and TF-IDF representations |
| 03 | `03_practice_rule_based_sentiment.ipynb` | Improve a rule-based sentiment analyzer |
| 04 | `04_practice_train_evaluate_classifier.ipynb` | Train and evaluate a sentiment classifier |
| 05 | `05_practice_aspect_sentiment_error_analysis.ipynb` | Perform aspect sentiment and error analysis |

## Suggested Teaching Sequence

1. Begin with `00_index.ipynb`.
2. Run Examples 01–05 to establish the preprocessing and tokenization foundation.
3. Run Examples 06–10 to explain numerical text representation and language modeling.
4. Run Examples 11–15 to move from sentiment rules to machine-learning and aspect-level sentiment.
5. Assign Practice Sessions 01–05 as classroom exercises, homework, or lab activities.

## Notes for Instructors

- The examples intentionally use small datasets to make every step transparent.
- Students should be encouraged to modify the input sentences and observe changes in model behavior.
- The practice notebooks are executable as provided, but they contain clear TODO sections for students to improve.
- The package avoids reliance on external APIs or large downloads, making it suitable for classroom environments and quick Colab execution.

## License

This package is provided for educational use.
