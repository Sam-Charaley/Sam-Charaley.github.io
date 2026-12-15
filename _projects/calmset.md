---
title: CalmSet stems vs. acoustics
category: research
date: 2026-07-01   # TODO: real start date
status: Done
featured: true
summary: Predicting whether a therapeutic music track is labelled calming or activating from which stems are in the mix, compared against acoustic features.
result: nominated, Pioneer Research Journal
tags: [Python, scikit-learn, pandas]
links:
  - label: paper
    url: /papers/
---

Pioneer Research Institute project.

## Setup

- **Data:** CalmSet, 432 tracks, each a stem combination of one of four nursery songs
- **Features:** 13 binary stem-presence flags vs. 3 acoustic summaries (tempo, RMS, spectral centroid)
- **Models:** logistic regression, SVM, random forest
- **Evaluation:** leave-one-song-out CV (4 folds), scaling fit inside each training fold, AUC

<span class="todo">TODO: results table or one-line result.</span>

## Limitations

- Labels are rater judgments, not measured listener responses.
- 13 features vs. 3 isn't a fair capacity comparison. A larger acoustic set (MFCCs, chroma, onset density) is the obvious follow-up.
- Only four base songs, so each CV fold holds out a quarter of the data.
