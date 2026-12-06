# Low-cost EOG eye-movement classification

MSc thesis project, Biomedical Engineering, Hashemite University (Jordan).

## What this project is
This project validates a low-cost, two-channel electrooculography (EOG) system built on the AD8232 biopotential module. It tests how accurately a threshold-based algorithm classifies five eye movements (left, right, up, down, blink) against cued on-screen targets in 25 healthy adult volunteers.

## Data
- Raw EOG recordings: 2 channels (horizontal and vertical), sampled at 250 Hz, band-pass filtered 0.1–30 Hz.
- Each participant: 100 cued movements (20 per class) in one 20-minute session.
- Participant data are anonymised with codes and are not shared publicly, in line with the ethics approval. Data collection has not started yet.

## How to run the analysis
1. Place the raw recordings in `data/raw/` (one `.csv` file per participant).
2. Open MATLAB and run `analysis/main.m`.
3. Results (confusion matrices, accuracy, per-class sensitivity, Cohen's kappa) are saved to `results/`.

## Software and versions
- MATLAB R2018a (9.4), university licence
  - Signal Processing Toolbox 8.0 (filtering, spectral analysis)
  - Statistics and Machine Learning Toolbox 11.3 (confusion matrix, Cohen's kappa, confidence intervals)
- Arduino IDE 2.x (firmware for data acquisition)
- Zotero 10.0.10 (reference management)

## Contact
Mallak Elmissned, Hashemite University
Email: 2570324@std.hu.edu.jo
ORCID: https://orcid.org/0009-0008-8307-3120
