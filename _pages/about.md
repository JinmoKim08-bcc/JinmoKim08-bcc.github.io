---
layout: about
title: About
permalink: /
subtitle: Ph.D. candidate (dissertation defended), Department of Electrical Engineering and Computer Science, DGIST

profile:
  align: left
  image: jinmo.png # put your photo in assets/img/ and write its file name here (e.g. my_photo.jpg)
  image_circular: false # crops the image to make it circular
  # more_info: >
  #   <p>R2-101, DGIST</p>
  #   <p>Daegu, Korea</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<!-- Photo size: change 160px to make the profile photo larger or smaller. The h4 rule keeps "Research interests" below the photo. -->
<style>
  .profile { max-width: 160px; }
  .post article h4 { clear: both; padding-top: 0.5rem; }
  /* The theme writes the "selected publications" heading in lowercase; show it as "Selected publications". */
  .post article h2::first-letter { text-transform: uppercase; }
</style>

<!-- Link icons at the bottom of the page (set in _data/socials.yml): smaller icons in a row, each with a text label under it.
     Icon size: change 2.5rem. To label another icon, add a line like the ones below; the title is the key name
     in socials.yml with "_" replaced by a space and the first letter capitalized (e.g. research_gate_profile becomes "Research gate profile"). -->
<style>
  .social .contact-icons {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 0.75rem 2rem;
    font-size: 2.5rem;
    margin-bottom: 0.9rem;
  }
  .social .contact-icons a {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
    text-decoration: none;
  }
  .social .contact-icons a::after {
    font-family: var(--global-font-family, inherit);
    font-size: 0.8rem;
    font-weight: 400;
    line-height: 1.2;
    margin-top: 0.4rem;
    color: var(--global-text-color-light);
  }
  .social .contact-icons a[title="Cv pdf"]::after { content: "CV"; }
  .social .contact-icons a[title="Email"]::after { content: "Email"; }
  .social .contact-icons a[title="Scholar userid"]::after { content: "Google Scholar"; }
  .social .contact-icons a[title="Research gate profile"]::after { content: "ResearchGate"; }
  .social .contact-icons a[title="Github username"]::after { content: "GitHub"; }
  .social .contact-icons a[title="Linkedin username"]::after { content: "LinkedIn"; }
  .social .contact-icons a[title="Orcid id"]::after { content: "ORCID"; }
</style>

{% include cv_pdf_version.liquid %}

I am a Ph.D. candidate in the Department of Electrical Engineering and Computer Science at Daegu Gyeongbuk Institute of Science and Technology (DGIST), South Korea, advised by [Prof. Ji-Woong Choi](https://scholar.google.com/citations?user=V2I9oYMAAAAJ) and co-advised by [Dr. Jong-Cheol Rah](https://scholar.google.com/citations?user=xEKW7aoAAAAJ). I have defended my dissertation and expect to receive my Ph.D. in Engineering in February 2027.

I analyze time-series neural recordings (such as spikes, LFP, and EEG) and develop analytical methods to characterize complex neural signals. I apply and develop deep learning frameworks for decoding neural population activity, decomposing signals into periodic (oscillatory) and aperiodic (non-oscillatory) components at high temporal resolution, and predicting behavioral states from multimodal data. I also work on cross-modal knowledge distillation, which maintains comparable predictive performance when some modalities are unavailable.

#### Research interests

- Signal processing for time series analysis
- Periodic (oscillatory) and aperiodic (non-oscillatory) components of neural activity
- Neural population activity and dimensionality reduction
- Parkinson's disease
- Decision making
- Deep learning
