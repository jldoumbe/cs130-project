# Data Source(s)

- The data used in this project is from the CORGIS Music dataset.
- This dataset consists of 10,000 songs and 35 columns of data including artist name, song title, genre and a popularity score.
- The main columns used in this analysis were `artist.terms` and `song.hotttnesss`.

# Data Preparation/Cleaning

- Loaded the CSV file into a pandas DataFrame using `pd.read_csv()`.
- Songs that have a popularity score of -1 (4,351 songs) were removed because the range of values is 0-1.
- Removed 5 rows that were missing an artist term.
- The cleaned dataset contained 5,646 songs.
- Songs were grouped by `artist.terms` and the average of the popularity scores was calculated.
- Comparison of genres was limited to terms with 10 or more songs in the dataset.

# Assumptions

- `artist.terms` was used in the dataset to represent the music genre.
- Popularity scores closer to 1 were treated as higher popularity.
- For this analysis 10 songs was determined as the minimum number of songs in a genre to analyze.
- Average popularity was used to compare the different genre terms.

# Limitations

- With 10,000 songs in the dataset it may be too small of a sample to be representative of the vast world of music and audiences.
- Artist terms do not always represent a song's exact genre.
- The popularity score may not be current.
- Certain genres may have been underrepresented in the dataset.
- This dataset only represents a portion of the vast world of music. Results should not be generalized to compare various genres.