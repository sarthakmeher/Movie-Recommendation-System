
# 🎬 Movie Recommendation System

A full-stack movie recommendation application that combines **Content-Based Filtering, TF-IDF Vectorization, Cosine Similarity, and Genre-Based Recommendations** to help users discover movies based on their interests.

Built using **Python, FastAPI, Streamlit, Scikit-learn, and The Movie Database (TMDB) API**, the application provides an interactive movie discovery experience with movie posters, details, and personalized recommendations.

## 🚀 Project Overview

The Movie Recommendation System uses a hybrid recommendation approach combining locally processed movie data with live movie information from TMDB.

The recommendation engine uses TF-IDF vectorization and cosine similarity to identify movies with similar content. It also provides genre-based recommendations using TMDB data.

The application follows a frontend-backend architecture:

- **Frontend:** Streamlit for the interactive user interface.
- **Backend:** FastAPI for movie search, details, and recommendation endpoints.
- **Recommendation Engine:** TF-IDF and cosine similarity.
- **External Data Source:** TMDB API for movie information, posters, and genres.

## ✨ Key Features

- 🎥 **Movie Discovery:** Explore trending, popular, top-rated, upcoming, and currently playing movies.
- 🔍 **Movie Search:** Search for movies and retrieve relevant movie information.
- 🤖 **TF-IDF Recommendations:** Recommend similar movies using content-based filtering.
- 📊 **Cosine Similarity:** Calculate similarity between movie representations.
- 🎭 **Genre-Based Recommendations:** Discover movies belonging to similar genres.
- 🖼️ **Movie Details:** View movie posters, release dates, ratings, genres, overviews, and backdrops.
- ⚡ **FastAPI Backend:** Provides API endpoints for frontend communication.
- 🌐 **TMDB Integration:** Retrieve movie metadata and images from TMDB.
- 💻 **Interactive UI:** Explore recommendations through a Streamlit interface.

## 🧠 Recommendation Approach

### 1. Content-Based Filtering

The system analyzes movie-related textual information to identify similarities between movies.

### 2. TF-IDF Vectorization

TF-IDF (Term Frequency-Inverse Document Frequency) converts textual movie features into numerical representations.

### 3. Cosine Similarity

Cosine similarity measures the similarity between movie vectors and helps identify movies with related content.

### 4. Genre-Based Recommendations

The system also retrieves movies from similar genres using TMDB's movie discovery functionality.

### Recommendation Workflow

```text
             User Selects Movie
                     |
                     v
              Movie Search
                     |
                     v
              FastAPI Backend
                     |
           +---------+---------+
           |                   |
           v                   v
      TF-IDF Engine       TMDB API
           |                   |
           v                   v
    Cosine Similarity    Movie Details
           |             and Genres
           v                   |
    Similar Movies              v
           |             Genre-Based
           |             Recommendations
           +---------+---------+
                     |
                     v
            Recommendation Results
                     |
                     v
               Streamlit UI
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | Streamlit |
| Backend | FastAPI |
| Machine Learning | Scikit-learn |
| Recommendation Technique | TF-IDF |
| Similarity Measure | Cosine Similarity |
| Data Processing | Pandas, NumPy |
| NLP Support | NLTK |
| HTTP Requests | Requests, HTTPX |
| API Integration | TMDB API |
| Data Storage | Pickle Files |

## 📂 Project Structure

```text
Movie-Recommendation-System/
│
├── app.py                 # Streamlit frontend
├── main.py                # FastAPI backend
│
├── df.pkl                 # Processed movie dataset
├── indices.pkl            # Movie index mappings
├── tfidf.pkl              # TF-IDF vectorizer
├── tfidf_matrix.pkl       # TF-IDF feature matrix
│
├── requirements.txt       # Project dependencies
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/sarthakmeher/Movie-Recommendation-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Movie-Recommendation-System
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

For the complete local frontend and backend setup, ensure the following additional packages are installed if they are not already included in `requirements.txt`:

```bash
pip install fastapi uvicorn httpx python-dotenv requests pydantic
```

### 5. Configure TMDB API

The backend requires a TMDB API key to retrieve movie information.

Create a `.env` file in the project root:

```env
TMDB_API_KEY=your_tmdb_api_key
```

Replace the placeholder with your actual TMDB API key.

**Important:** Never upload your `.env` file or expose API credentials on GitHub.

### 6. Start the FastAPI Backend

Run the backend using:

```bash
uvicorn main:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### 7. Start the Streamlit Frontend

Open another terminal, activate the virtual environment, and run:

```bash
streamlit run app.py
```

**Note:** The current `app.py` uses a configured Render API URL. For local development, update its `API_BASE` setting to:

```python
API_BASE = "http://127.0.0.1:8000"
```

## 🔗 API Endpoints

The FastAPI backend provides endpoints for movie discovery and recommendations.

| Endpoint | Purpose |
|---|---|
| `/health` | Check backend health |
| `/home` | Retrieve movie categories |
| `/tmdb/search` | Search movies using TMDB |
| `/movie/id/{tmdb_id}` | Retrieve movie details |
| `/recommend/genre` | Generate genre-based recommendations |
| `/recommend/tfidf` | Generate TF-IDF recommendations |
| `/movie/search` | Retrieve movie details and combined recommendations |

## 🎯 Project Objectives

- Develop a content-based movie recommendation system.
- Apply NLP techniques for textual feature extraction.
- Implement TF-IDF and cosine similarity.
- Integrate external APIs into a machine learning application.
- Develop a REST API using FastAPI.
- Build an interactive frontend using Streamlit.
- Understand frontend-backend integration in Python applications.

## 🔮 Future Enhancements

- User authentication and personalized watchlists.
- Collaborative filtering recommendations.
- Hybrid recommendation models.
- User ratings and feedback integration.
- Recommendation explanations.
- Improved recommendation evaluation.
- Enhanced caching and API performance.

## 👨‍💻 Author

**Sarthak Meher**

- GitHub: [@sarthakmeher](https://github.com/sarthakmeher)

## 🙌 Acknowledgements

- [TMDB](https://www.themoviedb.org/) for movie metadata and poster information.
- [Scikit-learn](https://scikit-learn.org/) for machine learning utilities.
- [Streamlit](https://streamlit.io/) for the interactive application interface.
- [FastAPI](https://fastapi.tiangolo.com/) for backend API development.

---

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Python, Machine Learning, and API Integration.**
