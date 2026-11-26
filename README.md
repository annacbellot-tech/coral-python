# Coral science portfolio: geochemistry, climate and microbiome analyses in Python

Anna Clara Bellot · Biologist (UFF) · MSc in Geochemistry (Universidade Federal Fluminense, 2024) · Specialization in Molecular Clinical Analysis (IDOR, NGS)

My MSc research reconstructed past climate from coral skeletons (Sr/Ca paleothermometry and X-ray densitometry). This portfolio turns that experience into **six reproducible Python notebooks**, from proxy calibration to time-series statistics, multi-colony ecology, 16S microbiome analysis and experimental design. Each notebook validates its own results: the data are synthetic, with built-in "true" values that every method must recover.

| # | Project | Methods |
|---|---|---|
| 01 | [**Sr/Ca paleothermometry and X-ray densitometry**](01_srca_densitometry) | age model from seasonal tie points, calibration and validation (OLS vs. RMA), gray value → density calibration, annual band detection, calcification |
| 02 | [**Separating temperature and salinity (Sr/Ca + δ¹⁸O)**](02_multiproxy_salinity) | anomaly (Δ) method, **Monte Carlo error propagation**, error budget, analytical propagation with **SymPy**, event detection |
| 03 | [**150 years of coral Sr/Ca: spectral analysis**](03_spectral_analysis) | Mann–Kendall and Sen's slope with autocorrelation correction, **multitaper spectrum vs. AR(1) red noise**, **Morlet wavelet**, Butterworth band-pass filter, block bootstrap |
| 04 | [**Marine heatwaves and calcification**](04_thermal_stress) | **Degree Heating Weeks** (NOAA CRW), colony fixed-effects panel regression, **cluster bootstrap**, logistic regression (DHW₅₀), superposed epoch analysis |
| 05 | [**Coral microbiome under bleaching (16S rRNA)**](05_microbiome_16S) | contaminant detection with blanks, rarefaction, alpha/beta diversity, **PCoA, PERMANOVA, PERMDISP**, CLR differential abundance with FDR, random forest |
| 06 | [**Coral probiotics (BMC) heat-stress experiment**](06_bmc_probiotics) | 2 × 2 factorial design, **tank-level two-way ANOVA vs. pseudoreplication**, hierarchical bootstrap, **Kaplan–Meier and log-rank**, simulation-based **power analysis** |

## Highlights

* **Validation by design**: every method is checked against known built-in values (e.g. calcification −2.8% vs. −3.0% per °C-week true; DHW₅₀ of 4.5 vs. 4.4 °C-weeks true).
* **Honest uncertainty**: Monte Carlo and bootstrap intervals that respect the data structure (colonies, tanks, autocorrelation), and explicit demonstrations of how naive statistics mislead (pseudoreplication, red-noise trends, compositional artifacts).
* **Domain reasoning**: each notebook ends with the limitations a reviewer would raise with real cores, reefs or sequencing data.

![Salinity reconstruction with Monte Carlo uncertainty](02_multiproxy_salinity/fig_salinity_reconstruction.png)

![Wavelet power of a 150-year coral record](03_spectral_analysis/fig_wavelet.png)

## Tools

Python · NumPy · pandas · SciPy · scikit-learn · SymPy · Matplotlib · Jupyter

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Or open any notebook in [Google Colab](https://colab.research.google.com/) (File → Open notebook → GitHub tab → paste this repository's URL). All results are reproducible (`numpy` random seed = 42).

## About the data and how this was produced

My MSc data are not yet published, so all notebooks use **synthetic data** generated with documented, literature-informed parameters. I designed the scientific workflows, parameters and validation checks based on my research experience; the Python code was developed with the help of an AI coding assistant, and every result was checked against the known values built into the data.

## Publications

Co-author of two peer-reviewed papers on coral reefs:

* *Frontiers in Marine Science* (2023)
* *Journal of Foraminiferal Research* (2025)

## Contact

[LinkedIn](https://www.linkedin.com/in/annaclarabellot) · annacbellot@gmail.com
