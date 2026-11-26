# 01 · Sr/Ca paleothermometry and X-ray densitometry

**Notebook:** [`coral_geochemistry_toolkit.ipynb`](coral_geochemistry_toolkit.ipynb)

Rebuilds the core workflow of my MSc: a coral skeleton is "drilled" every 1 mm, an age model converts distance to time, Sr/Ca is calibrated against SST, and X-ray gray values are converted to density to measure annual growth.

**Methods:** seasonal tie points (`scipy.signal.find_peaks`), linear interpolation age model, OLS vs. reduced major axis regression, calibration/validation split, gray-value calibration standard, running-mean smoothing, annual band detection.

**Key results**

* The age model recovered mean annual growth: **12.4 ± 1.7 mm/yr** measured vs. 12.5 ± 1.6 mm/yr true.
* SST reconstruction: **validation RMSE 0.63 °C**. The OLS slope was attenuated (−0.053 vs. −0.060 mmol/mol per °C) by age-model smoothing and regression dilution.
* Densitometry: 12.6 mm/yr extension, 1.30 g/cm³ density, **1.63 g/cm²/yr** calcification, typical of massive *Porites*.

![Calibration](fig_srca_calibration.png)
![Densitometry](fig_xray_densitometry.png)
