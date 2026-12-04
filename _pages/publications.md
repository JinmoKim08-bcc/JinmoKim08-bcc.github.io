---
layout: page
permalink: /publications/
title: Publications
description: Publications by category in reverse chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<!-- Entries come from _bibliography/papers.bib. Within each category they are listed in the order they appear in that file. -->

<!-- Venue badges (the abbr field in papers.bib): small gray outlined labels instead of the theme's full-width colored bars. -->
<style>
  .publications ol.bibliography li .abbr abbr {
    max-width: max-content;
    background-color: transparent;
    color: var(--global-text-color-light) !important;
    border: 1px solid var(--global-text-color-light);
    font-weight: 500;
    padding: 0.2rem 0.6rem;
    letter-spacing: 0.02em;
  }
  /* Center the badge in the left column. Only on wider screens: on phones the column sits above the title, where left-aligned reads better. */
  @media (min-width: 576px) {
    .publications ol.bibliography li .abbr {
      text-align: center;
    }
  }
</style>

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

## International Journals

<div class="publications">

{% bibliography --group_by none --query @article %}

</div>

## International Conferences

<div class="publications">

{% bibliography --group_by none --query @inproceedings[category=international] %}

</div>

## Domestic Conferences

<div class="publications">

{% bibliography --group_by none --query @inproceedings[category=domestic] %}

</div>

## Filed Patents

- J.-W. Choi, J.-C. Rah, J. Kim, "Apparatus and Method for Removing Stimulation Artifacts Based on Harmonic Component Fitting of A Stimulation Frequency"
- J.-W. Choi, J. Kim, C.-Y. Moon, "Learning Method, Apparatus, and Computer Program for Artificial Neural Network Estimating Motor Intention from Spinal Cord Neural Signals"
- J.-W. Choi, J.-C. Rah, J. Kim, J.-W. Yu, E. Kim, H. Jang, "Method and Apparatus for Learning an Artificial Neural Network to Extract Specific Components from Time-series Brain Signals"

## In Preparation

1. PriFact: Factorized Representation Learning with Privileged EMG Guidance for Motor Intention Decoding from Electrospinograms (under review)
2. Muscarinic signaling sustains delay-period selectivity in prefrontal cortex by preserving thalamic drive (preprint)
3. The cortical mechanism of cooperative behavior in social decision-making
4. Sliding window harmonic regression model (SHARM) for stimulation artifact removal
