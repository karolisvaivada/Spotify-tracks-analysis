# 🎵 Spotify Top 50 Tracks – Data Analysis Project

This project analyzes Spotify's Top 50 tracks to uncover insights about genres, artists, and audio features using Python and data visualization.

## 📌 Objectives

- Clean and prepare the dataset
- Explore trends in loudness, danceability, acousticness, and more
- Detect outliers and correlations between features
- Visualize differences between genres using plots

## 📊 Key Insights

- **Pop** and **Dance/Electronic** tracks have consistently high loudness.
- **Hip-Hop/Rap** shows the widest range in loudness and speechiness.
- **Alternative/Indie** tracks are more acoustic and quieter.
- Strong positive correlation found between **energy** and **loudness**.
- Most other features are weakly or not correlated.

## 📁 Dataset

- Name: `spotifytoptracks.csv`
- 50 rows × ~17 columns
- Features include `artist`, `track_name`, `genre`, `loudness`, `danceability`, `acousticness`, etc.

## 🛠️ Tools Used

- **Python** (Pandas, NumPy)
- **Matplotlib & Seaborn** for visualizations
- **Jupyter Notebook**

## 📈 Visualizations

- Distribution plots of all numerical features
- Correlation heatmap
- Boxplots and scatter plots comparing genres by features
- Outlier treatment using IQR method

## ✅ Conclusion

This analysis reveals how genres differ in production styles and how key audio features behave across popular tracks. It offers a solid foundation for recommendation engines or genre classification.

## 🔧 Future Improvements

- Include streaming numbers or release dates for trend analysis
- Apply clustering or machine learning for deeper insights
- Use a larger and more diverse dataset

## 🚀 Run It Yourself

```bash
git clone <your-repo-url>
cd spotify-top50-analysis
jupyter notebook spotify.ipynb
