# 🛍️ E-commerce Text Classification

A multi-class text classification project that categorizes e-commerce product descriptions into **Household, Electronics, Clothing & Accessories, and Books** categories using Random Forest with TF-IDF vectorization and text preprocessing.

## 📊 Results at a Glance

| Metric             | Value           |
| ------------------ | --------------- |
| **Accuracy**       | 98%             |
| **Macro F1-Score** | 0.98            |
| **Dataset Size**   | 24,000 products |

### Per-Class Performance

| Category               | Precision | Recall | F1-Score |
| ---------------------- | --------- | ------ | -------- |
| Household              | 0.96      | 0.97   | 0.97     |
| Electronics            | 0.98      | 0.97   | 0.97     |
| Clothing & Accessories | 0.98      | 0.99   | 0.99     |
| Books                  | 0.99      | 0.97   | 0.98     |

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

_Confusion matrix showing model predictions vs actual labels_

## 🧠 Approach

This project explores multiple techniques for e-commerce classification:

1. **KNN with TF-IDF** → 97% accuracy
2. **Multinomial Naive Bayes with TF-IDF** → 96% accuracy
3. **Random Forest with TF-IDF** → 97% accuracy
4. **Random Forest with TF-IDF + Preprocessing** (stopwords removal, lemmatization) → **98% accuracy** ✅

### Key Techniques Used

- **TF-IDF Vectorization** - Converts text to numerical features
- **Random Forest Classifier** - Ensemble learning for better accuracy
- **SpaCy** - Lemmatization and stopword removal
- **Text Preprocessing** - Cleaning, punctuation removal

## 📈 Dataset Distribution (Perfectly Balanced)

| Category               | Count |
| ---------------------- | ----- |
| Household              | 6,000 |
| Electronics            | 6,000 |
| Clothing & Accessories | 6,000 |
| Books                  | 6,000 |

## 🛠️ Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/ecommerce-text-classification_TF-IDF.git
cd ecommerce-text-classification

# Install dependencies
pip install -r requirements.txt

# Download spaCy model
python -m spacy download en_core_web_sm
```

## 🙏 Acknowledgements

[![Kaggle](https://img.shields.io/badge/Kaggle-Ecommerce%20Dataset-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/saurabhshahane/ecommerce-text-classification)

Dataset by Saurabh Shahane. This implementation achieves 98% accuracy using TF-IDF vectorization, Random Forest, and text preprocessing techniques.

