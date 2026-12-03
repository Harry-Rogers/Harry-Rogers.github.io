---
title: "Quality Action Assurance: Multimodal Verification of Examiner Claims in VR OSCEs"
collection: publications
category: manuscripts
permalink: /publication/2026-qaa-vr-osces
excerpt: "Introduces Quality Action Assurance (QAA), a multimodal framework combining constrained temporal action alignment with LLMs to verify examiner claims against recorded clinical events in VR OSCEs."
date: 2026-07-21
venue: "arXiv preprint"
authors: "**Rogers, H.**, Shiels, S., Tomlinson, A., et al., Noble, J. A."
paperurl: "https://arxiv.org/abs/2607.19063"
citations: 0
awards: ""
bibtex: |
  @misc{rogers2026qaa,
    author        = {Rogers, Harry and Shiels, Sally and Tomlinson, Ashley and others and Noble, J. Alison},
    title         = {Quality Action Assurance: Multimodal Verification of Examiner Claims in VR OSCEs},
    year          = {2026},
    eprint        = {2607.19063},
    archivePrefix = {arXiv},
    primaryClass  = {cs.AI},
    doi           = {10.48550/arXiv.2607.19063}
  }
---

## Abstract

Objective Structured Clinical Examinations (OSCEs) are the gold standard for assessing clinical competence, yet scoring remains vulnerable to examiner subjectivity, fatigue, and cognitive bias. We introduce Quality Action Assurance (QAA), a multimodal framework that verifies examiner claims in Virtual Reality (VR) paediatric OSCEs by comparing actions claimed by examiners against the true sequence of events constructed from video, VR logs, and actor data. QAA combines a constrained temporal action alignment model with a large language model that extracts examiner claims and checks them against the record, detecting examiner errors with 69.9% precision and 76.7% recall and raising the share of factually correct transcripts from 39.2% to 79.2%.

{% if page.awards != "" %}<p class="award-badge"><strong>🏆 {{ page.awards }}</strong></p>{% endif %}

{% include bibtex-block.html %}