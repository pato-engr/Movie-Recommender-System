Movie Recommender System

A simple content-based movie recommendation web app built with Python and Streamlit.
This project suggests similar movies to a title entered by the user using text analysis and cosine similarity.

💡 Project Overview

Many people struggle to decide what movie to watch next.
This app analyzes movie information (genres, keywords, cast, crew, and story overview) and recommends five movies that are most similar to the one you choose.

The app is powered by:

Python (pandas, scikit-learn) for data cleaning, feature extraction, and similarity calculation.

Streamlit for creating an interactive web interface.

Pickle to save the preprocessed dataset and similarity matrix for fast loading.

⚙️ How It Works

Data Preparation

Dataset: TMDB 5000 Movies & Credits
.

Cleaned JSON columns (genres, cast, crew, keywords) and merged them with movie overviews.

Combined key text features into a single tags column.

Feature Engineering

Converted text into numerical vectors using CountVectorizer (Bag-of-Words).

Measured movie similarity with cosine similarity.

Recommendation Logic

When a user types a movie title, the app finds the top 5 movies with the highest similarity scores.
