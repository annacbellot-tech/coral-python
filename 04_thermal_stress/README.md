# 04 · Marine heatwaves and coral calcification

**Notebook:** [`coral_thermal_stress_calcification.ipynb`](coral_thermal_stress_calcification.ipynb)

Links heat stress to skeletal growth records from 15 colonies at 3 sites over 25 years, with statistics that respect the fact that colony-years are not independent.

**Methods:** Degree Heating Weeks following NOAA Coral Reef Watch (MMM climatology, HotSpots ≥ 1 °C, 12-week accumulation), colony fixed-effects panel regression, cluster bootstrap (resampling colonies), logistic regression with scikit-learn, superposed epoch analysis with a Monte Carlo test.

**Key results**

* Calcification declines **2.8% per °C-week** in the event year (built-in 3.0%) and **1.4%** the following year (built-in 1.5%).
* Naive confidence intervals are **2.6× too narrow** compared with the cluster bootstrap.
* Stress bands become more likely than not at **DHW₅₀ = 4.5 °C-weeks** (95% CI 3.5–5.7; built-in 4.4), close to NOAA's DHW 4 bleaching alert level.
* Severe heatwaves reduce calcification by ~33% in the event year and ~16% the year after.

![Degree Heating Weeks](fig_dhw.png)
![Calcification vs DHW](fig_calcification_dhw.png)
