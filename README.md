# 🎬 Movieverse AI

**Discover Movies. Explore Stories. Find Your Next Favourite.**

Movieverse AI is an interactive movie recommendation web application developed using Python and Streamlit. It helps users explore movies, discover recommendations, and access movie information through an easy-to-use interface.

## ✨ Features

- 🎥 Explore a collection of movies.
- 🤖 Discover personalized movie recommendations.
- 🔍 Search and explore movies.
- 📊 View movie-related information.
- 🌐 TMDB API integration for movie data.
- ⚡ Interactive and user-friendly interface.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Frontend:** Streamlit
- **Data Processing:** Pandas
- **API Integration:** TMDB API
- **Database:** SQLite

## 📁 Project Structure

```text
Movieverse-AI/
│
├── app.py
├── tmdb_service.py
├── movies.csv
├── cleaned_movies.csv
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project folder

```bash
cd Movieverse-AI
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 🔑 API Configuration

If your application requires a TMDB API key, configure it securely using Streamlit secrets or environment variables. Do not upload API keys to GitHub.

## 🚀 Deployment

The application can be deployed using **Streamlit Community Cloud** by connecting the GitHub repository.

## 👩‍💻 Developer

Developed as a Python-based AI movie recommendation project.

## 📄 License

This project is intended for educational and learning purposes.
