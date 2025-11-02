# Collaborative Movie Recommendation System

This project implements a **Collaborative Filtering Movie Recommender** using the **K-Nearest Neighbors (KNN)** algorithm.  
It recommends movies similar to a given title based on **user rating patterns**, following an **unsupervised learning** approach.

---

## Dataset
The project is built using the **MovieLens dataset**, which includes:
- **'movies.csv'** - movie titles, IDs, and genres
- **'ratings.csv'** - user IDs, movie IDs, and ratings

These files are merged and preprocessed to create a **user–movie rating matrix**.

---

## Approach
1. **Data Preparation:** Load, clean, and merge the datasets.  
2. **Matrix Construction:** Create a sparse user–movie matrix.  
3. **Modeling:** Apply **KNN with cosine similarity** to identify similar movies.  
4. **Recommendation Function:** Return the top 10 most similar movies to any given title.  

---

## How to Run
```bash
# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate  # (Windows)
source venv/bin/activate  # (macOS/Linux)

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook movie_recommendation_system.ipynb
```


## Example Output

| Rank | Recommended Movie     | Similarity Score |
| ---- | --------------------- | ---------------- |
| 1    | A Bug’s Life (1998)   | 0.75             |
| 2    | Monsters, Inc. (2001) | 0.73             |


## Future Improvements
- Add user-based collaborative filtering.
- Combine with content-based filtering for hybrid results.
- Implement a web app interface for interactive recommendations.