# song-recommendation-model

A content-based song recommendation system that uses genre, release era, and language to recommend similar songs to students based on their existing music preferences. The data is a class survey of 266 submissions from 192 students (257 unique songs). The full analysis is in `FinalProject.ipynb`.

## Methods

We use k-nearest neighbors (kNN) with k = 10. For each student, we average the feature vectors of the songs they submitted into one taste profile, then recommend the 10 songs closest to that profile, excluding the songs the student already submitted. All setups use this procedure, but differ in features and similarity measure.

| Setup | Features | Similarity measure | What it tests |
|---|---|---|---|
| Cosine | Genre, era, language one-hot, equal weights | Cosine | Reference setup |
| Euclidean | Same as Cosine | Euclidean | If Euclidean distance produces better results |
| Genre doubled | Genre columns multiplied by 2 | Cosine | Emphasis on genre |
| Era doubled | Era columns multiplied by 2 | Cosine | Emphasis on era |
| Language doubled | Language columns multiplied by 2 | Cosine | Emphasis on language |
| Ordered era | Genre and language one-hot encoded, era as one number from 0 (Pre-1960) to 1 (2020+) | Euclidean | Treating neighboring eras as close |

The Ordered era setup ranks eras based off their closeness, i.e. a student who likes songs from 2020+ era might like a song from 2010s more than pre-1960 one. It uses Euclidean distance because era is now a number on a scale, and with cosine similarity, a value of 0 would carry no information at all.

The 257 songs have only 60 distinct combinations of genre, era and language, so ties are broken first by popularity and then randomly. The baselines are 10 random songs and the 10 most popular songs.

## Evaluation

We use the hide-one-song test. For each student who submitted at least 2 songs, we hide one, recommend 10 songs based on the rest, and measure the share of the 10 with the hidden song's genre (precision at 10), averaged over 10 seeds.

| Recommender | Precision at 10 |
|---|---|
| Similarity setups | 0.39–0.41 |
| Random (baseline) | 0.18 |
| Most popular (baseline) | 0.17 |

All six setups are more than twice as good as the baselines, but the differences between them (at most 0.03) are smaller than the standard error (~0.04), so we can't say which setup is the best. Genre is by far the most important feature: without it, precision drops to 0.22. Language barely changes precision, since about 90% of the songs are in English, but it matters a lot for students who listen to non-English music.

## Limitations

- **Spelling mistakes and conflicting labels:** labels are self-reported, so some songs appear twice (e.g., Golden by Kpop demon hunters and by HUNTR/X) and some are labeled wrong.
- **Mixed taste:** averaging a student's songs into one profile loses which genre went with which era, so students with mixed taste get recommendations that are not targeted.
- **Too many similar songs:** within a group like Pop, 2020+, English (40 songs), the choice comes down to popularity and chance.
- **Small evaluation:** 158 of the 192 students submitted a single song, so only 34 students (107 tests) are evaluated, and the test only checks genre.

## Running it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook FinalProject.ipynb
```
