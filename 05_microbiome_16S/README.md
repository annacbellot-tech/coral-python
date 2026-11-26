# 05 · The coral microbiome under bleaching (16S rRNA amplicons)

**Notebook:** [`coral_microbiome_16S.ipynb`](coral_microbiome_16S.ipynb)

A complete amplicon analysis workflow on a synthetic ASV table (72 coral samples from healthy and bleached colonies at 3 sites, plus extraction blanks), implemented from first principles in Python.

**Methods:** chloroplast/mitochondria removal, prevalence-based contaminant detection with blanks (Fisher's exact test, `decontam` logic), depth and prevalence filters, rarefaction curves, observed ASVs/Chao1/Shannon/Simpson, Bray–Curtis and Aitchison (CLR) distances, PCoA by eigendecomposition, PERMANOVA with permutations restricted within sites, PERMDISP, CLR + Mann–Whitney differential abundance with Benjamini–Hochberg FDR, random forest with stratified cross-validation.

**Key results**

* Blanks identified the kit contaminants (*Ralstonia*, *Bradyrhizobium*, *Cutibacterium*), which were removed before analysis.
* Bleached corals lost *Endozoicomonas* and gained *Vibrio*, *Tenacibaculum*, *Arcobacter* and Rhodobacteraceae, with higher evenness.
* Health status shifted community composition (PERMANOVA p = 0.001) **and** dispersion (PERMDISP p = 0.001): bleached microbiomes are more variable (Anna Karenina principle).
* Random forest accuracy **0.97**; misclassified samples are colonies with intermediate microbiomes.
* A built-in compositional artifact shows why small CLR effects should be interpreted cautiously.

![PCoA](fig_pcoa.png)
![Composition and differential abundance](fig_composition_da.png)
