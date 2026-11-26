# 03 · 150 years of coral Sr/Ca: trends, ENSO-band variability and decadal cycles

**Notebook:** [`coral_spectral_analysis.ipynb`](coral_spectral_analysis.ipynb)

Long coral records are autocorrelated ("red"), so naive statistics overstate significance. This notebook analyses a synthetic 1870–2019 monthly record with standard paleoclimate time-series methods, judging every signal against red noise.

**Methods:** seasonal-cycle removal, Mann–Kendall test and Sen's slope with autocorrelation correction, multitaper spectrum (Slepian tapers) vs. 2,000 AR(1) surrogates, continuous Morlet wavelet transform (Torrence & Compo, implemented with FFT), zero-phase Butterworth band-pass filter, block bootstrap.

**Key results**

* Post-1950 warming: **1.08 °C/century** (built-in 1.2). The small pre-1950 trend loses significance once autocorrelation is accounted for (p = 0.05 → 0.10).
* Significant spectral bands in the **ENSO range (3–6 yr)** and at **~22 years** (both > 99% red-noise level).
* ENSO-band variance increased **2.0×** after 1970 (95% block-bootstrap CI 1.1–3.9; built-in 2.6×).

![Multitaper spectrum](fig_mtm_spectrum.png)
![Wavelet](fig_wavelet.png)
