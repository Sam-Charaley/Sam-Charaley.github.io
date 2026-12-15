---
title: lesionfair
category: research
date: 2026-09-25
status: In progress
featured: true
summary: Do skin lesion classifiers perform equally across Fitzpatrick skin types, and does that hold on data from a source they weren't trained on?
result: "Part 1 (segmentation): honourable mention, GVRSF 2026"
tags: [Python, PyTorch, MPS]
links:
  - label: code
    url: https://github.com/Sam-Charaley/lesionfair
---

<span class="todo">TODO: check the code link points to a real public repo, or remove it.</span>

## Part 1: segmentation

Lesion segmentation on ISIC 2018, with Dice/IoU reported separately per Fitzpatrick group. Done through the Lumiere Research Scholar Program with a PhD mentor.

<span class="todo">TODO: architecture, the per-group numbers, and the main limitation (e.g. n of the darkest group in the test split).</span>

## Part 2: triage with external validation

Benign vs. malignant classification. Data splits:

| role | datasets |
|---|---|
| train / dev | Fitzpatrick17k, PAD-UFES-20, MRA-MIDAS |
| design decisions | DDI-2 |
| final test | DDI (held out, evaluated once after design freeze) |

DDI stays untouched until the design is frozen so nothing gets tuned to it. Training runs locally on an M5 Pro (24 GB) through PyTorch's MPS backend.

Timeline: design freeze Dec 2026, experiments Jan to Mar 2027, GVRSF Apr 2027.
