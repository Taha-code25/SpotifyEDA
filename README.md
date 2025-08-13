# 🎵 Spotify Songs – Exploratory Data Analysis (EDA)

## 📌 Project Overview
With the rise of music streaming platforms like **Spotify**, understanding listening patterns and song characteristics has become crucial for the music industry.  
This project performs **Exploratory Data Analysis (EDA)** on the [Spotify Top 200 Charts 2020 Dataset](https://www.kaggle.com/datasets/iamsumat/spotify-top-200-charts-2020) to uncover insights about **artists, genres, song features, and popularity trends**.

The main goals are:
- Identify trends in streaming data.
- Understand the relationship between **audio features** and **song popularity**.
- Analyze the characteristics of top-charting songs.

---

## 📂 Dataset Information
**Dataset Name:** Spotify Top 200 Charts 2020  
**Source:** [Kaggle – Spotify Top 200 Charts 2020](https://www.kaggle.com/datasets/iamsumat/spotify-top-200-charts-2020)

**Key Columns:**
- `track_name` → Song title.
- `artist` → Artist name.
- `genre` → Genre of the track.
- `popularity` → Popularity score.
- `duration_ms` → Duration of the track in milliseconds.
- `danceability`, `energy`, `valence`, `tempo`, `loudness` → Audio features.
- `explicit` → Indicates if the track has explicit lyrics.
- `country` → Country where the song charted.
- `date` → Chart date.

---

## 🎯 EDA Questions
1. How many unique artists are in the dataset?
2. What is the distribution of song popularity scores?
3. Which artists appear most frequently in the Top 200?
4. What are the most common genres?
5. What is the average duration of songs?
6. How do audio features like danceability, energy, and valence vary across genres?
7. Which countries contribute the most to the top charts?

---

## 📊 Visualization Tasks
1. **Bar Chart** – Top 10 artists by number of chart appearances.
2. **Histogram** – Distribution of song popularity scores.
3. **Boxplot** – Distribution of danceability across genres.
4. **Heatmap** – Correlation between audio features (danceability, energy, valence, tempo, loudness).
5. **Line Chart** – Popularity trends over time.
6. **Scatter Plot** – Energy vs Loudness, colored by genre.
7. **Pie Chart** – Percentage of explicit vs non-explicit songs.

---

## 🛠 Tools & Libraries
- **Python**
- **Pandas** – Data wrangling.
- **Matplotlib** & **Seaborn** – Data visualization.
- **Jupyter Notebook** – Interactive environment.

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/spotify-eda.git
   cd spotify-eda
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/iamsumat/spotify-top-200-charts-2020) and place it in the project directory.
4. Run the Jupyter Notebook:
   ```bash
   jupyter notebook Spotify_EDA.ipynb
   ```

---

## 📌 Conclusion
This analysis offers insights into streaming trends, popular artists, and song characteristics, helping stakeholders in the music industry understand what drives a track's success.
