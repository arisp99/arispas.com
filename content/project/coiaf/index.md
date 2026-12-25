---
title: coiaf
author: the Bailey Lab
date: "2021-11-19"
show_date: false
external_link: ""
summary: Complexity of infection estimation with allele frequencies.
tags:
- Malaria
- Genomics
- R Package
image:
  alt_text: "Illustration of a mosquito on skin with green parasite-like spheres floating above it."
links:
  - icon: book-open
    icon_pack: fas
    name: Website
    url: https://bailey-lab.github.io/coiaf/
  - icon: github
    icon_pack: fab
    name: Code
    url: https://github.com/bailey-lab/coiaf
url_code: ""
url_pdf: ""
url_slides: ""
url_video: ""
---

## Introduction

In malaria, individuals are often infected with different parasite
strains, with the complexity of infection (COI) giving the number of
genetically different parasite strains in an individual. Changes in the
mean COI in a population have been shown to be informative of changes in
transmission intensity with a number of probabilistic likelihood and
Bayesian models now developed to estimate COI. However, rapid, direct
measures based on heterozygosity or _FwS_ have not been directly related
to the COI. In this package we present two new methods that use easily
calculated measures to directly estimate the COI from sequence read
depth data.

## Installation

You may install the package from
[Github](https://github.com/bailey-lab/coiaf) using `devtools`. You may
either install the most recent release or the development version of the
software.

```r
# install.packages("devtools")

# Most recent release
devtools::install_github("bailey-lab/coiaf@v0.1.0")

# Development version
devtools::install_github("bailey-lab/coiaf")
```

## Usage

`coiaf` estimates the COI one sample at a time. For each sample, it needs a data
frame with one row per locus and two columns:

- `wsmaf`: the within-sample minor allele frequency
- `plmaf`: the population-level minor allele frequency

The package includes `example_real_data`, a matrix of within-sample allele
frequencies with samples as rows and loci as columns. Averaging each locus
across samples gives the population-level frequencies:

```r
library(coiaf)

plmaf <- colMeans(example_real_data, na.rm = TRUE)

# Prepare the first sample, dropping loci with missing data
sample_1 <- data.frame(wsmaf = example_real_data[1, ], plmaf = plmaf)
sample_1 <- tidyr::drop_na(sample_1)
```

You can then estimate the COI as either a whole number or a continuous value:

```r
# Discrete estimate
compute_coi(sample_1, data_type = "real")

# Continuous estimate
optimize_coi(sample_1, data_type = "real")
```

For a full walkthrough, including how to process many samples at once, see the
[real data example](https://bailey-lab.github.io/coiaf/articles/example_real_data.html).
All functions are documented in the [package
reference](https://bailey-lab.github.io/coiaf/reference/index.html).

### Development

Please note that this package is still under development and may be
missing features.
