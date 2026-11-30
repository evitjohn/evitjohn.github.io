---
layout: page
title: ASCAT Shiny App
description: Refit tumour purity and ploidy and see copy-number profiles instantly, without rerunning the pipeline
importance: 3
category: software
github: https://github.com/evitjohn/ASCATShinyApp
related_publications: false
---

An interactive R Shiny app for [ASCAT](https://github.com/VanLoo-lab/ascat) results. After the first ASCAT run, a user uploads the `.Rdata` output and can manually change tumour purity and ploidy to see the resulting copy-number profile straight away, instead of running the whole pipeline again. It was built to be easy for clinicians and collaborators to use.

**Features**

- Manual override of purity (1–100%) and ploidy (1.0–10.0), plus the segmentation penalty
- Four linked plots: segmented data, raw (non-rounded) profile, ASCAT copy-number profile, and the goodness-of-fit ("sunrise") plot
- Purity, ploidy and goodness of fit shown together in a status panel

**Built with** R, shiny, bslib, ggplot2, ASCAT, GenomicRanges.
