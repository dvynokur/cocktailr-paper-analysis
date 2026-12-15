# Analyses for the cocktailr paper

This repository contains analysis code and supplementary-material generation scripts associated with:

**Vynokurov, D. & Bruelheide, H. (2026).** Vegetation classification based on diagnostic species groups: an end-to-end Cocktail workflow for large databases. *Journal of Vegetation Science*, **37**, e70208. [https://doi.org/10.1111/jvs.70208](https://doi.org/10.1111/jvs.70208)

The workflow here is implemented in `cocktailr` R package repository:  
[github.com/dvynokur/cocktailr](https://github.com/dvynokur/cocktailr). The analyses for the paper used `cocktailr` **v0.1.1**.

## Contents

```text
appendix/   Supporting Information S1 source file
scripts/    R scripts used for setup, data loading, benchmarking and appendix rendering
outputs/    Generated figures, tables and supplementary files
```

## Data availability

The small illustrative example uses the `vegan::dune` dataset, available in the `vegan` R package.

The Southern European vegetation dataset used for the large-scale example was derived from the European Vegetation Archive (EVA) and is subject to EVA data-use restrictions. Therefore, plot-level data are not redistributed in this repository. Access to EVA data can be requested through EVA according to its data-access policy.

## Supporting Information S1

Supporting Information S1 can be rendered with:

```r
source("scripts/generate_appendix.R")
```

The rendered PDF is written to:

```text
outputs/appendix/
```

## Software

The analyses were run using `cocktailr` version 0.1.1, corresponding to GitHub release `v0.1.1`:

```r
remotes::install_github("dvynokur/cocktailr@v0.1.1")
```
