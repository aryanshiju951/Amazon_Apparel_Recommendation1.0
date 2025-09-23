# 👗 Apparel Recommendation System (Content-Based)

This project builds a content-based recommendation system for women's clothing using product titles from Amazon's advertising dataset. It leverages both Bag-of-Words (BoW) and TF-IDF vectorization techniques to compute textual similarity and recommend similar apparel items.

---

## 📦 Dataset

- **Source**: Amazon Advertising JSON file  
- **Filtered**: Only women's clothing data was extracted due to the large size of the original dataset  

---

## 🧠 Methodology

- **Text Preprocessing**:
  - Lowercasing
  - Tokenization
  - Stopword removal
- **Vectorization**:
  - Bag-of-Words (BoW)
  - TF-IDF
- **Similarity Metric**: Cosine similarity between vectorized titles
- **Visualization**: Heatmap of similarity scores for selected items

---

## 🛠️ Tech Stack

- Python
- Pandas
- Scikit-learn (CountVectorizer, TfidfVectorizer, cosine_similarity)
- Seaborn & Matplotlib (for heatmap visualization)
- Jupyter Notebook

---


