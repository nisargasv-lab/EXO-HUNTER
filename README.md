# EXO-HUNTER | Ranking Kepler exoplanet candidates

Which unconfirmed Kepler signals should an astronomer inspect first? I used a Random Forest to distinguish confirmed planets from false positives, then ranked the remaining candidates by their score for the confirmed class.

**The model classified 1,367 of 1,546 labelled test cases correctly (88.4%).** It ranked 1,977 unconfirmed candidates separately. Those candidates have no known answers in this snapshot, so the test accuracy is not a discovery rate.

![EXO-HUNTER overview with illustrative artwork and demonstration candidate rows](preview.png)

*Preview only: the candidate IDs, scores and score distribution above are synthetic. The app uses your ranked CSV, not demo data. The planets are illustrations, not observations of the named candidates.*

## What the dashboard does

- **Overview** shows the test result, highest scores and selected candidate. Each ring represents a score interval, from low in the centre to high at the edge. Dot size increases with the number of candidates in that interval. These are not physical orbits.
- **Project** explains the archive, missing data, features and training process.
- **Results** shows the test confusion matrix, explains false alarms and missed planets, and distinguishes a ranking from a scientific confirmation.
- **Candidates** lets you search an ID, select a score interval, sort by score and inspect a row. Select **Show on overview** to bring that candidate back to the home screen.

## Run locally

Use Python 3.11 or 3.12 and run the following from the project root. If Streamlit and pandas are already installed, use the second command only.

```bash
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

On Windows with Anaconda, you can use Anaconda Prompt or substitute the full quoted path to your Anaconda python.exe for python. Stop the app with Ctrl+C. The artwork is embedded in app.py; no external image service or API key is required.

### Expected files

```text
EXO-HUNTER/
├── app.py
├── Data/
│   └── ranked_candidates.csv
├── requirements.txt
├── preview.png
└── README.md
```

The ranked CSV is produced by the analysis notebook and must be supplied separately. It needs a candidate identifier (preferably `kepoi_name`) and `planet_score` between 0 and 1. Optional measurement columns are shown when present. The app sorts the scores without editing the file. Exact ties share a rank, so two first-place scores are followed by third place. Missing or invalid scores remain searchable but unranked. Score bands use unrounded values; displayed scores are rounded.

The app reads precomputed predictions. It does not fit the model. The training notebook, original archive export and ranked CSV are not included in this dashboard package.

## How the analysis worked

**Source:** [NASA Exoplanet Archive — cumulative Kepler Objects of Interest table](https://exoplanetarchive.ipac.caltech.edu/cgi-bin/TblView/nph-tblView?app=ExoTbls&config=cumulative) · [Column definitions](https://exoplanetarchive.ipac.caltech.edu/docs/API_kepcandidate_columns.html). Numbers below describe the project snapshot, not a live archive query.

| Archive disposition | Original rows | Missing at least one of 17 selected fields |
|---|---:|---:|
| Confirmed | 2,748 | 2 (0.07%) |
| False positive | 4,839 | 258 (5.33%) |
| Candidate | 1,977 | 104 (5.26%) |
| Total | 9,564 | 364 (3.81%) |

1. **Define the task.** Use `koi_disposition` to label known examples. Reserve candidates for scoring rather than calling them false positives.
2. **Examine data quality.** Review 17 of 49 columns, check duplicates and compare missingness by group. The 9,200 complete rows were used for exploration, not as the final training pool. Removing incomplete rows would have affected the two known classes unequally.
3. **Choose features.** Inspect extreme radius estimates and transit measurements. Keep identifiers and disposition flags out of the inputs. Use the following four measurements:

| Input | Meaning | Unit |
|---|---|---|
| `koi_prad` | Estimated planet radius | Earth radii |
| `koi_period` | Time between successive transits | Days |
| `koi_depth` | Drop in stellar brightness during transit | Parts per million |
| `koi_duration` | Length of a transit | Hours |

4. **Train and test.** Of 7,587 labelled examples, use 6,041 for training and 1,546 for testing. Fit missing-value handling on training data. Use a Random Forest for binary classification.
5. **Rank candidates.** Extract the CONFIRMED class score from `predict_proba` using the fitted model's class order. Sort in descending order and save the candidate results. The model score is a ranking signal, not a verified probability of discovery.

## Test results

Rows are archive labels; columns are predictions. The positive class is CONFIRMED.

| Actual label | Predicted confirmed | Predicted false positive |
|---|---:|---:|
| Confirmed | 510 | 77 |
| False positive | 102 | 857 |

| Metric | Calculation | Result |
|---|---|---:|
| Accuracy | (510 + 857) / 1,546 | 88.4% |
| Precision | 510 / (510 + 102) | 83.3% |
| Recall | 510 / (510 + 77) | 86.9% |

Of 612 predicted planets in the test set, 102 were false alarms. The model missed 77 of 587 confirmed planets. For a follow-up team with limited observing time, precision matters because false alarms consume time. Recall matters because a stricter cutoff can hide real planets.

## Limits and next checks

The app displays the recorded experiment's metrics; it does not recompute them from the candidate CSV. Changing that file changes the rankings, not the test report. A score of 1.00 is not proof of a planet, habitability or life. Future work: evaluate on a split grouped by host star, compare against a simple baseline and check score calibration.

## Reproducing the experiment

To reproduce the training run, the notebook must accompany this dashboard with its exact archive snapshot, split settings, preprocessing, model parameters and evaluation outputs. This release documents the recorded run; it does not independently retrain or validate that run.

**Tools:** Python, pandas, scikit-learn (notebook), Streamlit, HTML, CSS and JavaScript (dashboard).

**Acknowledgement:** This project uses data from the NASA Exoplanet Archive, operated by Caltech under contract with NASA. EXO-HUNTER is an independent learning project, not an official NASA application.
