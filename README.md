# Predicting Spotify Popularity of English Songs from Audio Features and Lyrics

IS 507 Final Project (Team 13). This project asks which source carries more information about a song's Spotify popularity (0–100): its nine audio features (danceability, energy, loudness, …) or its lyrics (ten handcrafted features plus a 20,000-term TF-IDF representation), how large the difference is, and whether combining the two helps. It also examines which audio features matter within each genre.

## Documents

- [Project Proposal (PDF)](docs/IS507_Team13_Spotify_Popularity_Audio_Lyrics_Proposal.pdf)
- [Midterm Presentation (PDF)](docs/IS507_Team13_Spotify_Midterm_presentation.pdf)
- [Midterm Report (Word)](docs/Spotify_IS507_Midterm_English_v3_corrected.docx)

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

| Notebook | Stage | Content |
|---|---|---|
| [01 · Data Cleaning and Splitting](notebooks/01_data_cleaning_midterm.ipynb) | Midterm | Year filter (2009–2025), cleaning, English filter, deduplication, grouped train / validation / test splits, median baseline. Exports the cleaned datasets to `data/`. [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1DECrQtyLA0P8cdfwz72MwgdELeaYDI4l) |
| [02 · Lyrics Features](notebooks/02_lyrics_features_midterm.ipynb) | Midterm | Ten handcrafted lyrics features, TF-IDF, association with popularity (SQ2). [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/14BkdEDxflcl3RfzPhHp3FKznhIwhb5HI) |
| [03 · Audio Features](notebooks/03_audio_features_midterm.ipynb) | Midterm | Descriptive statistics of the nine audio features and their correlation with popularity (SQ1). [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NCNRAbbAJn4792broO-3RIpCL_1obCxy) |
| [02 · Lyrics Models (final)](notebooks/02_lyrics_models_final.ipynb) | Final | Feature validation, TF-IDF fit on train, lyrics-only models M3a–M3d tuned on validation, export of the lyrics matrix; SQ2 / SQ5 report figures. |
| [03 · Audio Models (final)](notebooks/03_audio_models_final.ipynb) | Final | Audio-only models M1 (Ridge) and M2 (random forest) tuned on validation; SQ1 associations. |
| [04 · Combined Models (final)](notebooks/04_combined_models_final.ipynb) | Final | Combined models M4a / M4b, the single test evaluation of all frozen models, bootstrap intervals, and the robustness checks (equal feature count, artist-group split). |
| [05 · Genre and Audio Features](notebooks/05_genre_and_audio_features.ipynb) | Final | Per-genre correlations, random forests and permutation importance; audio combinations of popular Hip-Hop songs. |

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in this order:

1. **01 · Data Cleaning** (midterm) — downloads the Kaggle data and writes `data/songs_clean.csv` and `data/songs_clean_audio.csv`. On Colab it saves to Google Drive; when running locally, skip the `[COLAB_ONLY]` cells and copy the exported files into `data/`.
2. **02 · Lyrics Models (final)** — Sections 1–11. If `data/lyrics_features.csv` is missing, Section 2.1 recreates it with the midterm feature code.
3. **03 · Audio Models (final)**
4. **04 · Combined Models (final)** — contains the single test evaluation. A guard stops a second test run if a previous one is found in `outputs/`.
5. **05 · Genre and Audio Features**
6. **02 · Lyrics Models (final), Section 12** — the SQ2 / SQ5 report figures. This section reads the test predictions written by Notebook 04, so it is skipped with a message until Notebook 04 has run.

The final notebooks locate the project root automatically (the folder containing `requirements.txt` and `notebooks/`), read inputs from `data/`, and write everything to `outputs/`. Every output folder carries a timestamp and earlier outputs are never overwritten; later notebooks read the most recent folder. `RANDOM_STATE = 42` is used throughout.

## Dataset

[550K Spotify Songs: Audio, Lyrics and Genres](https://www.kaggle.com/datasets/serkantysz/550k-spotify-songs-audio-lyrics-and-genres) on Kaggle. Notebook 01 downloads it automatically with `kagglehub`.

> **Note:** `data/` and `outputs/` are not included in this repository because the files are too large for GitHub. Run Notebook 01 first to create the cleaned datasets.

## Repository Structure

```
spotify-popularity-prediction/
├── data/                         # Created by Notebook 01 (not tracked in Git)
│   ├── songs_clean.csv
│   ├── songs_clean_audio.csv
│   └── lyrics_features.csv       # Created by Notebook 02 (final), Section 2.1, if missing
├── outputs/                      # Created by the final notebooks (not tracked in Git)
│   ├── handoff/                  # Files passed between notebooks
│   ├── models/                   # Fitted models and manifests
│   └── figures/
├── docs/                         # Proposal, midterm presentation and report
├── images/                       # Midterm figures
├── notebooks/
│   ├── 01_data_cleaning_midterm.ipynb
│   ├── 02_lyrics_features_midterm.ipynb
│   ├── 03_audio_features_midterm.ipynb
│   ├── 02_lyrics_models_final.ipynb
│   ├── 03_audio_models_final.ipynb
│   ├── 04_combined_models_final.ipynb
│   └── 05_genre_and_audio_features.ipynb
├── requirements.txt
└── README.md
```

## Team

Ya-Ciao Liang (lyrics) and Tsai-pei Yu (audio and genre analysis).
