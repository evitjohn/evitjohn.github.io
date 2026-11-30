---
layout: page
title: SPLAT
description: Absolute copy number and DNA content of single cells from tagmentation-based scDNA-seq (dissertation)
importance: 1
category: software
github: https://github.com/evitjohn/splat
related_publications: false
---

**SPLAT** is the R package at the center of my dissertation. It calls integer copy number and total DNA content for every cell in an amplification-free, tagmentation-based single-cell whole-genome sequencing experiment (for example ACT, DLP+ and DNTR-seq).

**The problem.** Read depth alone gives a cell's _relative_ copy number: a diploid genome and the same genome doubled produce the same read-depth profile. Existing callers resolve this with a ploidy prior or a preference for the lowest ploidy that fits. SPLAT makes that choice from each cell's own data, so cells before and after whole-genome doubling, and cells in different phases of the cell cycle, can be told apart.

**What it does**

- Counts fragments per genomic bin for each cell, directly from BAM files
- Corrects for GC content and mappability and masks unreliable regions
- Segments each cell's genome and calls integer copy number per segment and DNA content per cell
- Groups cells into subclones, plots copy-number heatmaps and single-cell profiles, and reports per-cell quality measures

**Status.** Under active development; code, documentation and benchmarks will be released with the accompanying publication.

**Authors.** Evit John, Leah L. Weber, Maxime Tarabichi, Peter Van Loo
