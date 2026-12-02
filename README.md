# EEG Sleep-Stage Classification (Baseline)

A learning project that classifies sleep stages (Wake, N1, N2, N3, REM) from EEG recordings using band-power features and a Random Forest classifier.

Built as a baseline pipeline for learning EEG signal processing. It is not a clinical tool.

## Dataset
Sleep-EDF Expanded (PhysioNet), Sleep Cassette study: one night each from the first 6 subjects. Each night was labelled in 30-second slices by human experts. EEG channels used: Fpz-Cz and Pz-Oz.

## Method
1. Loaded recordings and expert labels with MNE-Python.
2. Cut each night into 30-second slices (epochs), 5,828 in total.
3. Kept only about 30 minutes of Wake before and after sleep, so Wake does not dominate the data.
4. Merged sleep stages 3 and 4 into one class (N3, deep sleep).
5. Measured band power (delta, theta, alpha, beta) on both channels, giving 8 features per slice.
6. Trained a Random Forest (200 trees, balanced class weights).
7. Evaluated with leave-one-subject-out testing: train on 5 people, test on the 6th, repeated for all 6.

## Results
Overall accuracy on unseen subjects: 72.3%

| Stage | F1-score |
|-------|----------|
| Wake  | 0.72 |
| N1    | 0.38 |
| N2    | 0.80 |
| N3    | 0.83 |
| REM   | 0.60 |

Accuracy per held-out subject ranged from 41.5% to 84%.

ROC curves per sleep stage (AUC: N3 0.98, Wake 0.95, REM 0.91, N2 0.89, N1 0.82):
<img width="459" height="411" alt="Screenshot 2026-12-02 142418" src="https://github.com/user-attachments/assets/2151d26a-03a7-46c3-ae56-e4eb44d2d2dc" />


## Limitations
- Only 6 subjects and one dataset; results may not carry over to other recordings or devices.
- N1 is the hardest stage (few examples, looks like Wake and N2).
- Subject 3 scored much lower (41.5%); I have not yet investigated why.
- Simple hand-made features; no deep learning.

## Next steps
- Investigate why subject 3 performed poorly.
- Add more subjects.
- Try other features and models, and a clustering (unsupervised) comparison.

## Tools
Python, MNE-Python, NumPy, scikit-learn, Matplotlib, Google Colab.

## Note
Built as a learning project with AI assistance. I ran every step and can explain the pipeline.
