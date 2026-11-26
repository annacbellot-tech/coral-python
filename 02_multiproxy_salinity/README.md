# 02 · Separating temperature and salinity: paired Sr/Ca–δ¹⁸O

**Notebook:** [`coral_multiproxy_salinity.ipynb`](coral_multiproxy_salinity.ipynb)

Coral δ¹⁸O mixes a temperature signal with the δ¹⁸O of seawater (salinity). Using Sr/Ca to remove the temperature component isolates the hydrological signal. This notebook reconstructs 35 years of salinity anomalies, including a freshwater event, and quantifies every source of uncertainty.

**Methods:** Δ (anomaly) method, regression calibration, Monte Carlo error propagation (2,000 realizations), one-source-at-a-time error budget, first-order analytical propagation with symbolic derivatives (**SymPy**), annual vs. monthly event detection.

**Key results**

* The 95% interval of ΔSSS narrows from **±0.69 psu (monthly) to ±0.20 psu (annual)**.
* The 2009–2010 freshwater event is detected in the right years at annual resolution, with no false alarms. Monthly tests produce many.
* **Analytical precision of both proxies explains ~95% of the error variance**; calibration slopes matter little. Analytical and Monte Carlo propagation agree (0.344 vs. 0.352 psu).
* Errors are coupled: each 1 °C error in Sr/Ca-SST becomes ~0.8 psu in salinity.

> The SymPy cell runs in Google Colab (SymPy is pre-installed there); all other cells are already executed.

![Salinity reconstruction](fig_salinity_reconstruction.png)
![Error budget](fig_error_budget.png)
