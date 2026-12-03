# Predicting Spotify Popularity of English Songs from Audio Features and Lyrics

IS 507 Final Project (Team 13). This project asks which source carries more information about a song's Spotify popularity (0–100): its nine audio features (danceability, energy, loudness, …) or its lyrics (ten handcrafted features plus a 20,000-term TF-IDF representation), how large the difference is, and whether combining the two helps. It also examines which audio features matter within each genre.

## Documents

- [Project Proposal (PDF)](docs/IS507_Team13_Spotify_Popularity_Audio_Lyrics_Proposal.pdf)
- [Midterm Presentation (PDF)](docs/IS507_Team13_Spotify_Midterm_presentation.pdf)
- [Midterm Report (Word)](docs/Spotify_IS507_Midterm_English_v3_corrected.docx)
- [Final Presentation (PDF)](docs/IS507_Team13_Final_Presentation.pdf)
- [Final Report (PDF)](docs/IS507_Team13_Final_Report.pdf)

## Main Results (Test set, 25,665 songs)

All models use the same songs (`has_lyrics == 1`, 171,096 songs) and the same grouped train / validation / test split (119,763 / 25,668 / 25,665). Hyperparameters were chosen on validation; each frozen model was scored once on test. The primary metric is MAE.

| Model | Features | Test MAE |
|---|---|---|
| M0 | Training-set median (24) | 12.875 |
| M2 | Audio only, random forest (9 features) | 12.029 |
| M3d | Lyrics only, Ridge on TF-IDF + handcrafted features | 11.702 |
| M4a | Audio + lyrics, Ridge (20,019 features) | **11.573** |

- Lyrics beat audio by 0.327 MAE; combining both sources beats the best single source by a further 0.129. The same pattern holds under the artist-group split (no artist shared between train and test): 0.323 and 0.128.
- With an equal number of features (lyrics compressed to 9 dimensions with TruncatedSVD), audio is not worse than lyrics. The SVD keeps only 2.7% of the TF-IDF variance, so this check depends on the compression method.
- Genre analysis (audio only): per-genre random forests explain little variance (test R² from 0.006 for Blues to 0.099 for Jazz). In Hip-Hop, songs that are loud, highly danceable and lower in energy reach the top 25% of popularity more often than other Hip-Hop songs (train 68.5% vs 48.6%; test 63.6% vs 48.0%).

## Notebooks

| Notebook | Content |
|---|---|
| [01 · Data Cleaning](notebooks/01_data_cleaning.ipynb) | Year filter (2009–2025), cleaning, English filter, deduplication, grouped train / validation / test splits, median baseline. Exports the cleaned datasets to `data/`. |
| [02 · Lyrics Models](notebooks/02_lyrics_models.ipynb) | Ten handcrafted lyrics features, TF-IDF fit on train, lyrics-only models M3a–M3d tuned on validation, export of the lyrics matrix; SQ2 / SQ5 report figures. |
| [03 · Audio Models](notebooks/03_audio_models.ipynb) | Descriptive analysis of the nine audio features, SQ1 associations, audio-only models M1 (Ridge) and M2 (random forest). |
| [04 · Combined Models](notebooks/04_combined_models.ipynb) | Combined models M4a / M4b, the single test evaluation of all frozen models, bootstrap intervals, and the robustness checks (equal feature count, artist-group split). |
| [05 · Genre Analysis](notebooks/05_genre_analysis.ipynb) | Per-genre correlations, random forests and permutation importance; audio combinations of popular Hip-Hop songs. |

The midterm versions of the lyrics and audio notebooks are superseded by Notebooks 02 and 03 and remain available in the Git history.

## How to Run

The notebooks are committed with the outputs of a full local run, so results and figures can be viewed on GitHub without running them.

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in this order:

1. **01 · Data Cleaning** — downloads the Kaggle data and writes `data/songs_clean.csv` and `data/songs_clean_audio.csv`. Skip the `[COLAB_ONLY]` cells when running locally and make sure the exported files are in `data/`.
2. **02 · Lyrics Models** — Sections 1–11. If `data/lyrics_features.csv` is missing, Section 2.1 recreates it with the midterm feature code.
3. **03 · Audio Models**
4. **04 · Combined Models** — contains the single test evaluation. A guard stops a second test run if a previous one is found in `outputs/`.
5. **05 · Genre Analysis**
6. **02 · Lyrics Models, Section 12** — the SQ2 / SQ5 report figures. This section reads the test predictions written by Notebook 04, so it is skipped with a message until Notebook 04 has run.

Notebooks 02–05 locate the project root automatically (the folder containing `requirements.txt` and `notebooks/`), read inputs from `data/`, and write everything to `outputs/`. Every output folder carries a timestamp and earlier outputs are never overwritten; later notebooks read the most recent folder. `RANDOM_STATE = 42` is used throughout.

## Dataset

[550K Spotify Songs: Audio, Lyrics and Genres](https://www.kaggle.com/datasets/serkantysz/550k-spotify-songs-audio-lyrics-and-genres) on Kaggle. Notebook 01 downloads it automatically with `kagglehub`.

> **Note:** `data/` and `outputs/` are not included in this repository because the files are too large for GitHub. Run Notebook 01 first to create the cleaned datasets.

## Repository Structure

```
spotify-popularity-prediction/
├── data/                         # Created by Notebook 01 (not tracked in Git)
│   ├── songs_clean.csv
│   ├── songs_clean_audio.csv
│   └── lyrics_features.csv       # Created by Notebook 02, Section 2.1, if missing
├── outputs/                      # Created by Notebooks 02–05 (not tracked in Git)
│   ├── handoff/                  # Files passed between notebooks
│   ├── models/                   # Fitted models and manifests
│   └── figures/
├── docs/                         # Proposal, midterm and final presentations and reports
├── images/                       # Midterm figures
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_lyrics_models.ipynb
│   ├── 03_audio_models.ipynb
│   ├── 04_combined_models.ipynb
│   └── 05_genre_analysis.ipynb
├── requirements.txt
└── README.md
```
