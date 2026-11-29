# Movie Recommender System

A Streamlit web app that recommends similar movies based on the movie you select.

## Live Demo
[Click here to open the app](https://movie-recommender-system-nfmlhsdg97tajkzbzodqug.streamlit.app/)

## Features
- Select a movie from the dropdown
- Get top 5 similar movie recommendations
- Simple and fast interface built with Streamlit

## How It Works
The app uses content-based filtering. Movie details (genres, keywords, cast, overview) are converted into vectors, and cosine similarity is used to find the movies closest to the one you pick.

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Streamlit

## Run Locally
pip install -r requirements.txt
streamlit run app.py

## Author
Bhabya Jha
