# A critical reanalysis of Foody et al. (2013) and Foody et al. (2015)



## Original article

Foody, M., Barnes-Holmes, Y., Barnes-Holmes, D., & Luciano, C. (2013). An Empirical Investigation of Hierarchical versus Distinction Relations in a Self-based ACT Exercise. *International Journal of Psychology*. https://www.ijpsy.com/volumen13/num3/368/an-empirical-investiga-tion-of-hierarchical-EN.pdf

- note that this journal does not issue DOIs



## Linked OSF project

https://osf.io/ztd8n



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
  - This file runs the analyses on the data extracted from the 2013 article without applying any alpha corrections.
- `code/foody et al 2013 publication/analysis/analysis_bonferroni_corrections.Rmd`
  - This file runs the same analyses on the same data, with the exception of applying bonferroni corrections.
- `code/foody et al 2015 publication/analysis/analysis_no_corrections.Rmd`
  - This file runs the analyses on the data extracted from the 2015 article without applying any alpha corrections.
- `code/foody et al 2015 publication/analysis/analysis_bonferroni_corrections.Rmd`
  - This file runs the same analyses on the same data, with the exception of applying bonferroni corrections.
- `code/multiverse/multiverse.Rmd`
  - This file loads from disk the results of each permutation of the analyses and creates multiverse plots from them.
- `code/comparisons with previous publications/analysis/analysis.Rmd`
  - This file plots data from previously published studies on distress inductions that included a negative control condition (i.e., post-delay measurement without an intervention). It also calculates the effect sizes for those studies that are reported in the manuscript, and saves Figure 1.
