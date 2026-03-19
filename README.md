# 🎬 Movie Recommendation System

A content-based and popularity-based movie recommendation system built using Python, TF-IDF, and Cosine Similarity on Netflix titles dataset.

---

## 📁 Project Structure

```
├── final_cleaned_merged_data.csv # Cleaned & merged dataset (generated)
├── recommendation_output.csv     # Final recommendations output (generated)
├── Movie_Recommendation.ipynb    # Main notebook
├── distribution_charts.png       # IMDb, Year, Runtime charts
├── genre_analysis.png            # Genre analysis charts
├── correlation_heatmap.png       # Correlation heatmap
├── scatter_plots.png             # Scatter plot charts
```

---

## 📊 Dataset

| File | Rows | Description |
|------|------|-------------|
| `titles.csv` | 9,871 | Movie/Show info — title, genre, IMDb score, year |
| `credits.csv` | 1,24,235 | Cast info — actor names, roles per movie |

---

## ⚙️ Installation

```bash
pip install pandas scikit-learn matplotlib seaborn
```

---

## 🚀 How to Run

1. Clone the repo
```bash
git clone https://github.com/yourusername/movie-recommendation-system.git
cd movie-recommendation-system
```

2. Add `credits.csv` and `titles.csv` in the same folder

3. Open `Movie_Recommendation.ipynb` in Jupyter or Google Colab

4. Run all cells from top to bottom

---

## 🤖 Models

### Model 1 — Popularity Based
- IMDb score aur TMDB popularity ko normalize karke weighted score banaya
- Formula: `score = (imdb_norm × 0.7) + (pop_norm × 0.3)`

### Model 2 — Content Based
- TF-IDF + Cosine Similarity use kiya
- Genre, Description, Country, Release Year se similarity check ki
- Min IMDb score filter: 6.0
- Year range filter: ±20 years

### Model 3 — Advanced (Cast + Content)
- Model 2 ke saath Cast Names bhi add kiye
- Same actor wali movies bhi match hoti hain
- Min IMDb score filter: 6.0
- Year range filter: ±20 years

---

## 📈 Visualizations

| Chart | Description |
|-------|-------------|
| Distribution Charts | IMDb Score, Release Year, Runtime distribution |
| Genre Analysis | Top 10 genres aur genre wise avg IMDb score |
| Correlation Heatmap | IMDb, Popularity, Runtime, Year ke beech relation |
| Scatter Plots | IMDb vs Popularity, IMDb vs Runtime |


## 🛠️ Tech Stack

- Python 3
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
---

## 👤 Author

**Your Name**
- GitHub: [@Aryan001521](https://github.com/Aryan001521))
---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
