# 🎬 MovieVerse

### Explore Movies. Discover Stories. Find Your Next Favourite.

MovieVerse is a movie discovery and recommendation platform built with Python and Streamlit. It allows users to explore movies, discover popular titles, view detailed movie information, and find movies based on their interests.

🔗 **Live Demo:** (https://movieverseapp.streamlit.app/)

---

## ✨ Features

- 🎥 **Movie Discovery** – Explore and discover movies.
- 🔍 **Movie Search** – Find movies easily.
- ⭐ **Movie Details** – View ratings, release dates, cast, crew, and other information.
- 🤖 **Movie Recommendations** – Discover movies based on similarity.
- 📊 **Data Visualization** – Explore movie-related insights through visualizations.
- ❤️ **Watchlist & Favorites** – Keep track of movies you like.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application framework |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Scikit-learn | Recommendation system |
| SQLite | Database management |
| TMDB API | Movie information |

## 📂 Project Structure

```text
MovieVerse/
│
├── app.py
├── movies.csv
├── cleaned_movies.csv
├── movieverse.db
├── requirements.txt
├── .env.example
│
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd MovieVerse
```

**3. Create a virtual environment**

```bash
py -m venv .venv
```

**4. Activate the environment**

Windows:

```bash
.venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Configure environment variables**

Create a `.env` file and add your TMDB API key:

```env
TMDB_API_KEY=your_api_key
```

**7. Run the application**

```bash
streamlit run app.py
```

## 🔑 API

MovieVerse uses the [TMDB API](https://developer.themoviedb.org/) to retrieve movie-related information.

You need your own API key to run the application locally.

## 🎯 Project Objective

The main objective of MovieVerse is to combine Python programming, data analysis, machine learning, and web development to create an interactive movie discovery experience.

## 👨‍💻 Developer

Developed as a Python-based academic and personal learning project.

---

⭐ If you like this project, consider giving it a star!

**MovieVerse – Where Every Movie Has a Story.**
