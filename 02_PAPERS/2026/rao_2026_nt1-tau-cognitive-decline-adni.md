---
record_type: paper
record_status: needs_full_text
canonical_id: "doi:10.1212/WNL.0000000000218564"
doi: "10.1212/WNL.0000000000218564"
pmid: "42906069"
title: "Plasma N-Terminal Tau (NT1) Predicts Cognitive Decline and Hippocampal Atrophy in ADNI"
year: 2026
source_type: primary
peer_reviewed: true
full_text_checked: false
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2026-12-01
priority: 2
projects: []
topics:
  - neurodegeneration
  - AD_ADRD
  - aging
methods:
  - biomarker
  - human_cohort
datasets:
  - ADNI
---

# Citation
- Full citation: Rao et al. (2026). Plasma N-Terminal Tau (NT1) and Cognitive Decline in ADNI. *Neurology*, elec pub Oct 21 2026; print Nov 24 2026.
- DOI: [10.1212/WNL.0000000000218564](https://doi.org/10.1212/WNL.0000000000218564)
- PMID: 42906069; no PMC accession found
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: NT1 plasma tau (N-terminal fragment) as a biomarker of cognitive decline; Aβ-moderated associations and hippocampal mediation analysis — relevant to multi-biomarker panel design for AD.
- Why it is more or less useful than neighboring literature: Uses ADNI (n=755) which is the largest widely reused AD longitudinal cohort; NT1 is a less-studied tau fragment compared to p-tau217/p-tau181 — provides complementary biomarker coverage. Deferred from pass #2 (last run); now adding.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: No (not available via PMC)
- Methods inspected: No
- Supplement inspected: No
- Figures/tables inspected: No
- Code repository inspected: No
- Data repository inspected: No (ADNI data publicly available via adni.loni.usc.edu under application)
- Missing material: Full text, methods, figures, supplement

# Study question and hypothesis
- Primary question: Does plasma NT1 predict cognitive decline, and is this relationship moderated by Aβ status or mediated by hippocampal atrophy?
- Stated hypothesis: Unknown — full text not inspected
- Study type: Longitudinal observational; mediation and moderation analysis

# Biological or clinical context
- Disease / exposure / process: Alzheimer's disease; tau biology; amyloid-tau interaction
- Organism: Human
- Tissue / cell type: Plasma
- Model system: ADNI (Alzheimer's Disease Neuroimaging Initiative) cohort
- Cohort or population: n=755 ADNI participants
- Relevant stage, age, sex, genotype, or disease severity: Unknown — full text not inspected; ADNI spans CN, MCI, AD dementia

# Study design
- Experimental or observational unit: Individual participant
- Unit of inference: Longitudinal cognitive trajectory per participant
- Groups and sample size per group: n=755 total; stage breakdown unknown
- Biological replicates: N/A (observational)
- Technical replicates: Unknown
- Randomization: N/A
- Blinding: Unknown
- Inclusion / exclusion criteria: ADNI enrollment criteria (open access via ADNI); specific subset selection unknown
- Batch structure: ADNI multi-site — batch effects likely; handling unknown
- Longitudinal, repeated-measures, paired, or donor structure: Longitudinal, repeated-measures (ADNI design)
- Controls and comparators: CN participants as reference; Aβ-positive vs Aβ-negative as moderator group

# Experimental methods
- Assay / platform: Plasma NT1 (N-terminal tau fragment; assay platform not specified — unknown from abstract)
- Sample preparation: Unknown
- Timing and sampling schedule: ADNI longitudinal schedule; exact follow-up duration unknown
- Matrix: Blood plasma
- Primary endpoint: Cognitive decline (measure not specified — ADNI uses ADAS-Cog, MMSE, RAVLT among others)
- Secondary endpoints: Hippocampal atrophy (MRI mediation)
- QC criteria: Unknown
- Exact reusable parameters and source location: Unknown — full text required

# Computational and statistical methods
- Raw input: Plasma NT1, cognitive test scores, hippocampal volume (MRI)
- Preprocessing: Unknown
- Normalization: Unknown
- Covariates and design formula: Unknown; likely age, sex, APOE, site
- Statistical test or model: Unknown; mediation analysis (NT1 → hippocampal atrophy → cognition); moderation by Aβ status
- Multiple-testing correction: Unknown
- Effect-size reporting: Unknown
- Batch handling: ADNI is multi-site — unknown handling
- Validation strategy: Within ADNI
- External validation: None reported in abstract
- Software and versions: Unknown
- Code availability: Unknown

# Data and resource availability
- Repository and accession: ADNI — adni.loni.usc.edu (application required; NT1 data availability in ADNI not confirmed)
- Raw data available: ADNI data available under application
- Processed data available: Unknown for this study specifically
- Metadata completeness: ADNI metadata is well-characterized for the base platform
- Data-use restrictions: ADNI data-use agreement required
- Reusability for the user's work: High if NT1 is available in ADNI — ADNI is a widely reused platform

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Plasma NT1 predicts cognitive decline | Reported | Abstract | Qualitative; magnitude unknown | Yes (from abstract) | Full text not inspected |
| Aβ status moderates NT1 association with cognitive decline | Reported | Abstract | Unknown | Yes (from abstract) | Mechanism not confirmed |
| Hippocampal atrophy mediates NT1-cognition association | Reported | Abstract | Unknown | Yes (from abstract) | Mediation analysis details unknown |

# What is actually new?
- Biological novelty: NT1 (N-terminal tau fragment) as a plasma biomarker predictor in ADNI; Aβ-moderation and hippocampal mediation path.
- Methodological novelty: Mediation + moderation framework for NT1 in a large, well-characterized longitudinal cohort.
- Dataset or resource novelty: ADNI is widely reused; this study adds NT1 as a characterized marker within it.
- What was already known: p-tau217, p-tau181, NfL, GFAP predict decline in ADNI; hippocampal atrophy mediates tau effects on cognition.

# Strengths
- Design strength: n=755 is relatively large for plasma biomarker studies; ADNI longitudinal design with established cognitive and imaging endpoints.
- Validation strength: ADNI is a multi-site, standardized study; site effects are documented.
- Reproducibility strength: ADNI data are publicly reusable under application.
- Translational or ecological realism: Clinical plasma samples; representative AD cohort spectrum.

# Limitations and bias risks
- Sample-size or power limitation: Subgroup power for Aβ moderation analysis unknown.
- Confounding: ADNI selection bias (educated, motivated volunteers; majority White).
- Batch or site effects: ADNI is multi-site; NT1 assay site harmonization unclear.
- Pseudoreplication risk: Low for primary analyses; potential for ADNI over-reporting effects.
- Generalizability limitation: ADNI demographic homogeneity.
- Missing controls: Unknown
- Missing validation: External cohort validation not reported in abstract.
- Author-stated limitations: Unknown
- Additional limitations identified during review: NT1 assay not widely commercially available — transferability constrained.

# Transferability to the user's work
- Directly transferable elements: ADNI mediation analysis framework; NT1 as a complementary tau biomarker.
- Elements requiring adaptation: NT1 assay availability; ADNI demographic constraints.
- Model, species, tissue, matrix, platform, or scale mismatch: Human plasma; ADNI cohort.
- Assumptions required for transfer: NT1 and p-tau measures are complementary, not redundant.
- Confidence: Low (from abstract only; full text needed)

# Practical implications
- Experimental implication: NT1 should be evaluated alongside p-tau217/181 in multi-biomarker plasma panels.
- Analysis implication: Aβ-moderation and hippocampal mediation framework applicable to other tau fragment biomarkers.
- Public dataset implication: If NT1 available in ADNI, enables reanalysis by community.
- Biomarker or translational implication: NT1 may add predictive value beyond existing markers; clinical utility unknown.
- Grant or manuscript implication: Supports multi-marker plasma tau panel design.

# Contradictions and links
- Supports: warmenhoven_2025_ptau217-head-to-head-biofinder2.md; esteller-gauxax_2026_ptau217-nfl-longitudinal-cross-disease.md
- Contradicts: None identified
- Replicates: Extends NT1 work (from CSF domain) to plasma
- Methodologically comparable papers: warmenhoven_2025_ptau217-head-to-head-biofinder2.md
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Obtain full text (Neurology, institution access)
- [ ] Confirm NT1 assay platform; determine if available in ADNI data portal
- [ ] Upgrade to verified once full text inspected
- [ ] Add to synthesis on plasma tau biomarker comparisons

# Priority decision
- Priority: 2
- Retain for biomarker methods — ADNI-based NT1 study with mediation analysis; not yet decision-changing pending full text.
- Rationale: Large ADNI cohort, novel NT1 fragment, mediation framework; deferred from last pass; now added for completeness.
