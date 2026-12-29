# A critical reanalysis of Foody et al. (2013) and Foody et al. (2015)



## Original article

Foody, M., Barnes-Holmes, Y., Barnes-Holmes, D., & Luciano, C. (2013). An Empirical Investigation of Hierarchical versus Distinction Relations in a Self-based ACT Exercise. *International Journal of Psychology*. https://www.ijpsy.com/volumen13/num3/368/an-empirical-investiga-tion-of-hierarchical-EN.pdf

- note that this journal does not issue DOIs
- the article PDF is not included in this repository, but is available from the link above. It is not needed to run the analyses.



## Linked Zenodo project

https://doi.org/10.5281/zenodo.25765549



## Dependencies

The analyses are written in R. All packages must be installed before knitting:

```r
install.packages(c("tidyverse", "cowplot", "ggtext", "janitor", "kableExtra", "knitr", "patchwork", 
                   "psych", "pwr", "readxl", "rmarkdown", "scrutiny", "statcheck"))
```

The versions used are printed by `sessionInfo()` at the end of each .html report.



## Instructions to reproduce analyses

Knit the following .Rmd files in RStudio in the following order. Kniting the files will produce .html reports of the results as well as saving .pdf figures and .csv tables to disk.

- `code/foody et al 2013 publication/processing/processing.Rmd`
  - This file combines the summary statistics extracted from the text and plots of the 2013 article.
- `code/foody et al 2015 publication/processing/processing.Rmd`
  - This file processes the summary statistics extracted from the 2015 article.
- `code/foody et al 2013 publication/analysis/analysis_no_corrections.Rmd`
  - This file runs the analyses on the data extracted from the 2013 article using uncorrected 95% confidence intervals (alpha = .05). It includes the pooled distress score. It also shows Holm-corrected *p* values, which do not affect the intervals.
- `code/foody et al 2013 publication/analysis/analysis_bonferroni_corrections.Rmd`
  - This file runs the same analyses of the three outcome measures using Bonferroni-corrected 98.33% confidence intervals (alpha = .05/3). The pooled distress score is a single test, so it is not included.
- `code/foody et al 2015 publication/analysis/analysis_no_corrections.Rmd`
  - This file runs the analyses on the data extracted from the 2015 article using uncorrected 95% confidence intervals (alpha = .05). It includes the pooled distress score. It also shows Bonferroni-corrected *p* values, which do not affect the intervals.
- `code/foody et al 2015 publication/analysis/analysis_bonferroni_corrections.Rmd`
  - This file runs the same analyses of the three outcome measures using Bonferroni-corrected 98.33% confidence intervals (alpha = .05/3). The pooled distress score is a single test, so it is not included.
- `code/multiverse/multiverse.Rmd`
  - This file loads from disk the results of each permutation of the analyses and creates multiverse plots from them. It uses the results of both the uncorrected and the Bonferroni-corrected files for each study, because whether to correct for multiple testing is one of the analytic choices in the multiverse. Neither set of files replaces the other.
- `code/comparisons with previous publications/analysis/analysis.Rmd`
  - This file plots data from previously published studies on distress inductions that included a negative control condition (i.e., post-delay measurement without an intervention). It also calculates the effect sizes for those studies that are reported in the manuscript, and saves Figure 1.



## Licence

The code, data and written materials in this repository are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see `LICENSE`. This does not cover third-party material, such as the images of the figures from Foody et al. (2013) in `data/raw` and `data/extracted`.
