# The Faint Signal

**An interactive lesson on EEG and brain-computer interfaces, built on a real recording.**

**Live site: [faintsignal.in](https://faintsignal.in)**

![The Faint Signal home page: a real EEG trace running across a sketched head](screenshots/home.jpg)

> **About this repository.** The source code for The Faint Signal is kept private to protect the live site and its visitors. This repository describes the project, shows what it looks like and publishes its benchmark results. It contains no source code.

---

## What it is

EEG is the faint electrical activity of the brain, picked up by sensors on the scalp. It is easily drowned out by blinks, muscle, mains hum and movement. The Faint Signal teaches how that signal is recorded, cleaned and used, starting from one real recording. No science background is needed.

Everything runs in the visitor's browser and is computed live from real data, not from pre-drawn pictures.

## What's inside

- **Cleaning Lab.** Nineteen artifact-removal methods, from band-pass filtering and regression to ICA, Picard, SOBI, wavelet-enhanced ICA, artifact subspace reconstruction, variational mode decomposition and a deep denoiser. Each method has its own page with sliders, the maths and a before-and-after view on the real recording.
- **Scoreboard.** Every method is scored on the same recording with real blinks added at known moments, so each one can be graded against the right answer (results below).
- **Signal explorer.** Raw EEG, basic filters and brain rhythms (delta, theta, alpha, beta), computed live.
- **3D head.** The recording's 19 electrodes on a head you can turn, coloured by power in each frequency band.
- **Pipeline builder.** Combines cleaning steps and scores the combinations.
- **PPG Lab.** Cleaning wrist pulse signals and tracking heart rate, tested on real recordings from people exercising.
- **Bring your own EEG.** Opens your own EDF, EDF+, BDF or CSV file. It is read in your browser and never uploaded.
- **Daily Quiz.** Five questions a day, the same for everyone, on brain signals, cleaning methods, BCI and PPG.
- **Library and discussion.** Books and papers to read next, and a place to ask questions.

<p>
  <img src="screenshots/method-ica.jpg" alt="The ICA method page: the scores, and the EEG before and after cleaning" width="49%">
  <img src="screenshots/signal-explorer.jpg" alt="The Signal explorer showing a raw EEG trace with two blinks" width="49%">
</p>
<p>
  <img src="screenshots/head-3d.jpg" alt="The 3D head, coloured by alpha power, with one electrode's signal and band powers" width="49%">
  <img src="screenshots/daily-quiz.jpg" alt="The Daily Quiz, asking what is hiding in a three-second brain signal" width="49%">
</p>

## Benchmark: removing blinks

Each method was tuned on 3 separate runs, then scored on 20 test runs of 61 seconds of real eyes-closed EEG (19 channels). Fifteen blinks were added to each run at known moments, each made from the same volunteer's real blinks.

The score is a weighted geometric mean of **blink removed** (40%), **brain signal preserved** (40%) and **data kept** (20%).

| Rank | Method | Score (± SD over runs) | Blink removed | Brain preserved | Data kept | ms per second of EEG |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Picard | 89.8 ± 1.8 | 82% | 93% | 100% | 39 |
| 2 | Independent component analysis | 89.7 ± 2.4 | 82% | 93% | 100% | 17 |
| 3 | Wavelet-enhanced ICA | 89.6 ± 1.3 | 78% | 97% | 100% | 16 |
| 4 | Deep denoiser | 89.5 ± 1.5 | 77% | 98% | 100% | 28 |
| 5 | Multichannel Wiener filter | 89.4 ± 1.3 | 85% | 89% | 100% | 1.0 |
| 6 | SOBI | 89.4 ± 0.7 | 81% | 94% | 100% | 0.6 |
| 7 | Epoch rejection | 88.3 ± 2.5 | 83% | 100% | 79% | <0.1 |
| 8 | Variational mode decomposition | 87.8 ± 1.6 | 75% | 96% | 100% | 7.8 |
| 9 | Singular spectrum analysis | 87.5 ± 1.6 | 75% | 95% | 100% | 7.0 |
| 10 | Ensemble EMD | 86.9 ± 1.7 | 74% | 95% | 100% | 147 |
| 11 | Artifact subspace reconstruction | 85.6 ± 2.6 | 71% | 95% | 100% | 2.4 |
| 12 | Wavelet thresholding | 85.4 ± 1.0 | 77% | 88% | 100% | 0.2 |
| 13 | Band-pass filter | 79.0 ± 1.0 | 72% | 77% | 100% | 0.7 |
| 14 | Adaptive filter | 78.5 ± 1.5 | 64% | 86% | 100% | 0.1 |
| 15 | Regression | 76.7 ± 2.0 | 66% | 78% | 100% | 0.1 |
| 16 | Signal-space projection | 74.9 ± 2.7 | 68% | 72% | 100% | 0.1 |

Doing nothing scores **15.8**. The three other methods in the Lab (ZapLine, BSS-CCA and robust detrending) target mains hum, muscle and slow drift rather than blinks, so they are scored on those artifacts in the site's second benchmark instead.

**Read these numbers with care.** They measure how much of a reinserted blink is removed. They do not show whether a study's result improves: Delorme (2023) found that most cleaning pipelines did no better than a high-pass filter on that measure. The scores come from one volunteer and one kind of artifact. They are for learning how the methods behave, not for choosing a pipeline for a study. The site's Scoreboard and How scoring works pages explain this in full.

The live site also runs a second benchmark, which scores every method on blinks, real muscle bursts, mains hum, slow drift and bad channels. It also tests whether cleaning helps left-versus-right motor-imagery decoding across 20 volunteers.

## How it was built

- Every cleaning method is written from scratch in plain JavaScript and runs in the browser.
- The implementations are checked against reference Python libraries, including python-picard, PyWavelets, vmdpy, PyEMD, pyts and meegkit, and against NumPy and SciPy versions of the published equations.
- The deep denoiser and the ArtifactNet artifact detector were trained in PyTorch on EEGdenoiseNet, then ported to plain JavaScript and checked against PyTorch's outputs.
- The site can export the cleaning steps as runnable Python notebooks (MNE-Python, meegkit and NeuroKit2), so the results can be reproduced outside the browser.

## Data and credits

- EEG: [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/), PhysioNet (Schalk et al., 2004; Goldberger et al., 2000), Open Data Commons Attribution License v1.0
- Wrist PPG: [Wrist PPG During Exercise](https://physionet.org/content/wrist/1.0.0/), PhysioNet (Jarchi & Casson, 2016), ODC-By
- Neural network training data: [EEGdenoiseNet](https://github.com/ncclabsustech/EEGdenoiseNet), MIT licence

## Contact

Built by [Aman Tripathi](https://github.com/Aman-Tripathi27). For questions or corrections, use the discussion on [faintsignal.in](https://faintsignal.in) or open an issue here.

© 2026 Aman Tripathi. All rights reserved. The screenshots and text in this repository may not be reused without permission.
