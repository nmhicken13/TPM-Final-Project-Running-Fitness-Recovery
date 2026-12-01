# How quickly do I regain running fitness?

A Theory of Predictive Modeling final project. Using my own Strava data, I measure how quickly my aerobic fitness came back when I resumed consistent training in summer 2026 after about four and a half years of very little running, and compare it with my fitness in summer 2021, when I was training consistently.

Everything (write-up, code, figures and discussion) is in [`final project.ipynb`](final%20project.ipynb).

## Results

**Fitness metric.** For each easy run, I estimate my heart rate at a fixed reference point, 7:30/mi grade-adjusted pace and 30 minutes into the run. A lower value means fitter. My summer 2021 average was 148.3 bpm.

![Fitness score for each run in summer 2021 and summer 2026](figures/fitness_scores.png)

**Recovery.** Against cumulative miles run since June 1, 2026, a saturating exponential that levels off at my 2021 level gives a recovery constant of **τ ≈ 79 miles** (95% range 39–142 miles).

- Half the gap to my 2021 level was closed after about 55 miles (around June 14).
- I was within 2 bpm of my 2021 level after about 165 miles (around July 22), and within 1 bpm after about 221 miles (around August 1).

![Recovery models and profile of the recovery constant](figures/recovery_models.png)

**Model comparison.** A constant (no-change) model predicts much worse than the trend models, so my fitness clearly changed. The linear model and the two exponential models predict about equally well, so 90 days of data can't single out one shape. With the plateau fitted instead of fixed, the recovery constant can't be pinned down, which is why the main model fixes the plateau at my 2021 level. See the Discussion section of the notebook for details and limitations.

## Method

1. **Data.** Strava bulk export (FIT files from my watch). Two blocks are used: June 4 – August 21, 2021 (baseline) and May 18 – August 31, 2026 (comeback).
2. **Segments.** Each run is split into one-mile segments. Grade-adjusted speed comes from each mile's net grade and the energy cost of running on a slope from Minetti et al. (2002). Stops are left out of each mile's speed and heart rate.
3. **Filters.** Only steady, easy running is kept: no workouts, no first mile, nothing after 60 minutes, 6:30–9:30/mi grade-adjusted pace, grades within ±4%, good heart-rate coverage, and at most 60 s of stopping per mile. 71 runs (307 miles) remain.
4. **Per-run fitness score (Equation 1).** Within each block, segment heart rate is regressed on speed and elapsed time (to account for cardiac drift), with one intercept per run:

   h<sub>ij</sub> = a<sub>i</sub> + b (v<sub>ij</sub> − v<sub>ref</sub>) + c (u<sub>ij</sub> − u<sub>ref</sub>) + ε<sub>ij</sub>

   The intercept a<sub>i</sub> is the run's heart rate at the reference pace and time.
5. **Recovery models (Equation 2).** The 2026 scores are modeled against cumulative miles with a constant, a linear, and two saturating exponential models (plateau fixed at the 2021 level, and plateau fitted), compared by rolling one-step-ahead prediction error.

## Repository contents

| File | Contents |
|---|---|
| `final project.ipynb` | Write-up, code, results and discussion |
| `figures/` | The two main figures, exported from the notebook |
| `requirements.txt` | Python packages needed to run the notebook |

My raw Strava export is not included, since it contains GPS tracks and other personal data.

## Running the notebook

1. Request a bulk export from Strava (Settings → My Account → Download or Delete Your Account → Request your archive), and unzip it to `data/strava_export/` next to the notebook, so that `data/strava_export/activities.csv` exists.
2. Install the requirements:

   ```
   pip install -r requirements.txt
   ```

3. Open `final project.ipynb`, set the block dates in section 1 if you're using your own data, and run all cells.

The first run parses every activity file in the two blocks and takes a few minutes. Parsed runs are cached in `data/cache/`, so later runs take a few seconds. Outputs are written to `data/`.
