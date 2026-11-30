---
layout: page
title: ARCHERY
description: Inferring the order of genomic events in tumour evolution and finding trajectories that repeat across patients
importance: 2
category: software
github: https://github.com/evitjohn/ARCHERY
related_publications: false
---

**ARCHERY** (Aggregating Repeated Cancer Heterogeneity via Evolutionary Reconstruction analYsis) is an R package for inferring the order in which genomic events are acquired during tumour evolution, and for finding evolutionary trajectories that repeat across patients in a cohort.

Multi-region sequencing gives a clone tree per patient, which fixes the order of some pairs of events and leaves many others unresolved. ARCHERY pools those partial orders across a cohort in two stages:

1. **Population-level ordering.** A Plackett–Luce model on partial rankings estimates a single backbone ordering over the cohort's events and tests whether more than one ordering population is supported.
2. **Repeated trajectories.** Candidate trees for each patient are scored with REVOLVER-style transfer learning, using the stage 1 ordering to break ties the trees alone cannot, then clustered to find trajectories shared between patients.

Events combine SNVs, indels and copy-number changes, so a trajectory can mix a driver mutation with an arm-level loss.

**Status.** Pre-release and under active development.
