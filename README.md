
# 🎬 Movie Recommendation System

A content-based movie recommendation system that suggests movies based on their similarity to a selected movie. The project uses Natural Language Processing (NLP) techniques, TF-IDF vectorization, and cosine similarity to identify movies with similar content.

## 🚀 Project Overview

The system analyzes movie-related information and converts textual features into numerical vectors. It then calculates similarity scores to recommend movies that are closely related to the selected title.

## ✨ Features

- Content-based movie recommendations.
- Text preprocessing and feature extraction.
- TF-IDF vectorization.
- Cosine similarity for measuring movie similarity.
- Interactive movie recommendation interface.
- API-based application support.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- NLP
- TF-IDF Vectorizer
- Cosine Similarity
- FastAPI
- Streamlit

## ⚙️ How It Works

1. Load and explore the movie dataset.
2. Clean and preprocess movie-related text features.
3. Combine relevant textual features.
4. Convert text into numerical vectors using TF-IDF.
5. Calculate similarity using cosine similarity.
6. Recommend movies based on the highest similarity scores.

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py
├── main.py
├── dataset/
├── models/
├── notebooks/
├── requirements.txt
└── README.md
```

*Adjust the structure according to your actual repository.*

## ⚙️ Installation

```bash
git clone https://github.com/sarthakmeher/Movie-Recommendation-System.git
cd Movie-Recommendation-System

python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the application using the appropriate entry point:

```bash
streamlit run app.py
```

## 🎯 Learning Outcomes

- Understanding content-based recommendation systems.
- Applying NLP techniques to real-world datasets.
- Implementing TF-IDF and cosine similarity.
- Building an interactive machine learning application.

## 👨‍💻 Author

**Sarthak Meher**

GitHub: [@sarthakmeher](https://github.com/sarthakmeher)

---

⭐ If you find this project useful, consider giving it a star!
