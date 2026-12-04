# Sound, Genre, and Popularity Across Spotify Tracks

**Author:** Allen Condes  
**Project Website:** [https://allencondes.github.io/Spotify-genre-popularity/](https://allencondes.github.io/Spotify-genre-popularity/)

---

## Introduction

### Research Question
Across five musically distinct Spotify genres (**hip-hop**, **classical**, **house**, **acoustic**, and **metal**), how does track **popularity** relate to **danceability**, **energy**, and **explicit** content—and does a positive association between **danceability** and **popularity** hold within individual genres or reflect confounding by genre?

### Why This Matters
On streaming platforms, audio features such as **danceability** and **energy** carry different meanings depending on genre context (for example, high-energy **metal** versus high-energy **house**, or rhythmic **hip-hop** versus **classical**). Examining whether **popularity** tracks with features like **danceability** overall or within individual genres helps avoid misinterpreting cross-genre differences as universal drivers of mainstream reach.

---

## Dataset Overview & Relevant Columns

The project uses `Data/music_tracks.csv` (**114,000** rows and **22** columns across **114** genres), paired with `Data/artists.csv` (**1,162,095** rows and **5** columns). Filtering `music_tracks.csv` to the **5** selected genres produces a working subset of **5,000** rows (**1,000** tracks per genre).

Key columns used in the analysis include:
- **`track_genre`** (nominal categorical): Spotify genre label for the track entry (`hip-hop`, `classical`, `house`, `acoustic`, `metal`).
- **`popularity`** (quantitative, 0–100): Spotify track popularity score reflecting play volume and recency.
- **`danceability`** (quantitative, 0.0–1.0): Suitability for dancing based on tempo, rhythm stability, and beat strength.
- **`energy`** (quantitative, 0.0–1.0): Perceptual intensity and activity level of the track.
- **`explicit`** (boolean): Indicator of whether the track contains explicit content (`True`/`False`).
- **`tempo`** (quantitative, BPM): Estimated tempo of the track.
- **`track_id`** (identifier): Unique Spotify track identifier (4,911 unique `track_id` values appear across the 5,000 rows in the 5-genre subset because tracks can appear under multiple genre tags).

---

## Data Cleaning & Exploratory Data Analysis

- **Genre Filtering:** Filtered `music_tracks.csv` from **114,000** rows to **5,000** rows across `hip-hop`, `classical`, `house`, `acoustic`, and `metal` (1,000 rows each), while retaining genre-tagged entries to preserve each genre's catalog context.
- **Schema & Feature Cleanup:** Dropped the redundant `Unnamed: 0` export index column, parsed a numeric `release_year` from mixed `release_date` strings (`YYYY`, `YYYY-MM`, `YYYY-MM-DD`), added `duration_min` (`duration_ms / 60000.0`), and cast `explicit` to `bool`, resulting in a cleaned subset of shape **(5000, 23)**.
- **Exploratory Visualizations:** Generated Plotly visualizations comparing track popularity distributions across the five genres, overall danceability across the 5-genre subset, and bivariate relationships between audio features and popularity.

---

## Visualizations

### 1. Univariate Distribution of Popularity
Distribution of track `popularity` scores across the 5-genre subset.

<iframe
  src="assets/univariate-popularity.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 2. Univariate Distribution of Danceability
Distribution of `danceability` values across the 5-genre subset.

<iframe
  src="assets/univariate-danceability.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 3. Popularity by Genre
Comparison of track popularity across `hip-hop`, `classical`, `house`, `acoustic`, and `metal`.

<iframe
  src="assets/popularity_by_genre.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 4. Bivariate Popularity by Genre
Detailed genre-level breakdown of popularity distributions and differences.

<iframe
  src="assets/bivariate-popularity-by-genre.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 5. Danceability vs. Popularity
Bivariate relationship between `danceability` and `popularity`, helping distinguish within-genre patterns from genre confounding.

<iframe
  src="assets/bivariate-danceability-popularity.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 6. Permutation Test — Danceability
Null distribution and observed test statistic for the danceability permutation test.

<iframe
  src="assets/perm_danceability.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

### 7. Tempo Missingness TVD
Total Variation Distance (TVD) analysis evaluating missingness in `tempo`.

<iframe
  src="assets/step3_tempo_missingness_tvd.html"
  width="800"
  height="600"
  frameborder="0"></iframe>

---

## Missingness Analysis

Across the full `music_tracks.csv` dataset (**114,000** rows), `tempo` has **22,114** missing values. Within the **5,000-row** five-genre subset, all core analytical and identifier columns are complete except `tempo`, which has **1,067** missing (`NaN`) values (**21.34%** of the subset) and is left un-imputed during initial cleaning so its missingness mechanism can be accounted for in downstream analysis.

| Column | Non-Missing Count | Missing Count (`NaN`) | Missing % (5-Genre Subset) | Notes |
| :--- | :---: | :---: | :---: | :--- |
| `track_id` | 5,000 | 0 | 0.00% | Identifier (4,911 unique IDs in subset) |
| `track_name` | 5,000 | 0 | 0.00% | Complete in subset |
| `artists` | 5,000 | 0 | 0.00% | Complete in subset |
| `track_genre` | 5,000 | 0 | 0.00% | 1,000 rows per selected genre |
| `popularity` | 5,000 | 0 | 0.00% | Target / outcome score (0–100) |
| `danceability` | 5,000 | 0 | 0.00% | Audio feature (0.0–1.0) |
| `energy` | 5,000 | 0 | 0.00% | Audio feature (0.0–1.0) |
| `explicit` | 5,000 | 0 | 0.00% | Cast to boolean (`True`/`False`) |
| `tempo` | 3,933 | 1,067 | 21.34% | 22,114 missing across full 114,000-row dataset |

---

## Repository & Links

- **Live Report / Website:** [https://allencondes.github.io/Spotify-genre-popularity/](https://allencondes.github.io/Spotify-genre-popularity/)
- **Data Files:** `Data/music_tracks.csv`, `Data/artists.csv`
