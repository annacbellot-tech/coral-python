# 06 · Can coral probiotics (BMC) buffer heat stress?

**Notebook:** [`coral_bmc_probiotics_experiment.ipynb`](coral_bmc_probiotics_experiment.ipynb)

Analysis of a synthetic 60-day aquarium experiment testing Beneficial Microorganisms for Corals under heat stress: a 2 × 2 factorial design (temperature × BMC), 3 tanks per treatment, 6 fragments per tank.

**Methods:** two-way ANOVA with interaction at the tank level (the experimental unit) vs. pseudoreplicated fragment-level analysis, hierarchical bootstrap (tanks, then fragments), Kaplan–Meier estimator and log-rank test (implemented from scratch), colonization dynamics from 16S relative abundance, simulation-based power analysis.

**Key results**

* BMC avoided about **one third of the heat-induced Fv/Fm loss** (built-in 40%), seen as a significant Heat × BMC interaction at the tank level.
* **Pseudoreplication changes conclusions**: for symbiont density, the fragment-level analysis reports a "significant" interaction (p = 0.011) that the correct tank-level analysis does not support (p = 0.12).
* Survival under heat: 83% with BMC vs. 67% with placebo (hazard ratio ≈ 0.45; not significant with 18 fragments).
* Power analysis: 3 tanks suffice for Fv/Fm, but symbiont density needs **~8 tanks per treatment** for 80% power.

![Design and Fv/Fm](fig_design_fvfm.png)
![Power analysis](fig_power.png)
