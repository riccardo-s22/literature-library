---
record_type: paper
record_status: verified
canonical_id: "doi:10.1093/braincomms/fcag421"
doi: "10.1093/braincomms/fcag421"
pmid: "43081202"
title: "Braak stage-specific plasma proteomic signatures in Alzheimer's disease"
year: 2026
source_type: primary
peer_reviewed: true
full_text_checked: true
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
datasets: []
---

# Citation
- Full citation: Watanabe et al. (2026). Braak stage-specific plasma proteomic signatures in Alzheimer's disease. *Brain Communications*, fcag421.
- DOI: [10.1093/braincomms/fcag421](https://doi.org/10.1093/braincomms/fcag421)
- PMID: 43081202; PMC: PMC13795872
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Provides plasma proteomics signatures resolved by Braak stage rather than binary AD diagnosis — directly relevant to staging biomarker discovery and to validating stage-specific molecular targets.
- Why it is more or less useful than neighboring literature: More granular than typical AD-vs-control plasma proteomics; uses Olink Explore HT (~5000 proteins) across a clinically staged cohort. Limitation: cross-sectional, single-centre, modest n=161. Requires replication in longitudinal multi-site cohorts.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC open access)
- Methods inspected: Yes
- Supplement inspected: No (supplementary data noted but not accessed)
- Figures/tables inspected: Partial (Table 1 demographics inspected via full text)
- Code repository inspected: No (R v4.4.3 noted; no repository link found)
- Data repository inspected: No (no data availability statement found in full text)
- Missing material: Supplement with full protein lists; raw proteomic data not confirmed public

# Study question and hypothesis
- Primary question: Do plasma proteomic profiles differ in a Braak stage-dependent manner in AD?
- Stated hypothesis: Plasma proteins associated with regional brain atrophy follow Braak-stage topography and can distinguish early, intermediate, and late phases of tau-driven neurodegeneration.
- Study type: Cross-sectional observational

# Biological or clinical context
- Disease / exposure / process: Alzheimer's disease; tau pathology spreading via Braak staging
- Organism: Human
- Tissue / cell type: Plasma
- Model system: Clinical cohort
- Cohort or population: Memory clinic patients + cognitively normal volunteers, Keio University Hospital (Japan)
- Relevant stage, age, sex, genotype, or disease severity: Age 40–85 years; cognitively normal (CN, n=68), preclinical AD (n=10), AD-MCI (n=40), AD dementia (n=43); APOE status assessed; non-AD dementias excluded

# Study design
- Experimental or observational unit: Individual participant
- Unit of inference: Plasma protein level associated with regional brain atrophy volume
- Groups and sample size per group: CN n=68; preclinical AD n=10; AD-MCI n=40; AD dementia n=43 (total n=161)
- Biological replicates: N/A (observational)
- Technical replicates: Olink internal and external QC controls per plate
- Randomization: N/A
- Blinding: Not reported
- Inclusion / exclusion criteria: Age 40–85, ≥12 years education; excluded: non-AD dementia, TBI, GDS >6; amyloid PET positivity required for AD continuum classification
- Batch structure: Plasma collected July 2018–May 2024; batch handling not explicitly described
- Longitudinal, repeated-measures, paired, or donor structure: Cross-sectional
- Controls and comparators: CN group (amyloid PET negative)

# Experimental methods
- Assay / platform: Olink Explore HT® (~5000 proteins, Proximity Extension Assay + NGS readout); brain MRI with voxel-based morphometry for Braak-stage-specific atrophy volumes
- Sample preparation: Plasma; Olink standard protocols
- Dose, concentration, force, exposure, or perturbation: N/A
- Timing and sampling schedule: Cross-sectional
- Matrix / medium / substrate / environmental conditions: Blood plasma
- Primary endpoint: Association between plasma protein (NPX values) and regional brain atrophy volume in Braak-stage-specific areas
- Secondary endpoints: Association with cognitive measures (CDR-SB, MMSE, ADAS-Cog)
- QC criteria: Olink internal/external controls; Shapiro–Wilk normality testing
- Failure or exclusion criteria: GDS >6, TBI history, non-AD dementia
- Exact reusable parameters and source location: NPX (log2 normalized relative abundance); linear regression with age and sex as covariates; FDR correction; R v4.4.3

# Computational and statistical methods
- Raw input: Olink NPX values; regional brain atrophy volumes from VBM
- Preprocessing: NPX z-scored across participants for regional volume associations
- Normalization: NPX normalization across samples and plates per Olink standard
- Feature filtering: Unknown — full protein list in supplement not inspected
- Covariates and design formula: Age, sex; group comparisons by ANOVA + FDR-corrected pairwise t-tests
- Statistical test or model: Linear regression (protein ↔ atrophy volume); one-way ANOVA + FDR (demographics)
- Multiple-testing correction: FDR (Benjamin-Hochberg)
- Effect-size reporting: Not explicitly reported in extracted text
- Batch handling: Not reported
- Validation strategy: Cross-sectional only; no independent validation cohort
- External validation: None in this study
- Software and versions: R v4.4.3
- Code availability: Not reported

# Data and resource availability
- Repository and accession: None found in full text
- Raw data available: Unknown
- Processed data available: Unknown
- Metadata completeness: Demographic table available (Table 1)
- Data-use restrictions: Unknown; Keio University ethics approval N20170237
- Reusability for the user's work: Moderate — the Olink Explore HT platform and NPX-to-atrophy regression approach is transferable; cohort demographics table is available

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Plasma proteins show Braak-stage-specific associations with regional brain atrophy | Reported | Results | Statistical, effect sizes not extracted | Yes | Cross-sectional, n=161, single centre |
| Early neurodegeneration (early Braak) is linked to alterations in immune and inflammatory pathways | Reported | Conclusion | Qualitative; protein identity in supplement | Partial (identity from supplement not inspected) | Protein list not independently verified |
| Intermediate and late Braak stages show decline in synaptic and neuronal maintenance proteins | Reported | Conclusion | Qualitative | Partial | Same caveat |
| Cognitive measures (MMSE, ADAS-Cog, CDR-SB) differ significantly across AD stages | Reported | Table 1 / Results | ANOVA p<0.0001 for MMSE; stepwise increase in ADAS-Cog | Yes | Expected finding |
| p-tau217, p-tau181, NfL, GFAP all increase stepwise across CN→preclinical→MCI→dementia | Reported | Table 1 / Results | ANOVA p<0.0001 (all except NfL p=0.0011) | Yes | Confirmatory of known biomarker patterns |

# What is actually new?
- Biological novelty: Stratification of plasma proteome by Braak stage rather than clinical severity alone; immune proteins prominent at early Braak, synaptic proteins at late Braak.
- Methodological novelty: Application of Olink Explore HT (~5000 proteins) to Braak-stage-resolved atrophy volumes via VBM.
- Dataset or resource novelty: Japanese memory clinic + CN volunteer cohort (Keio University) — adds non-European population data.
- What was already known: p-tau217, NfL, GFAP change across AD severity; earlier studies used APOE/amyloid/tau classification rather than Braak-stage VBM mapping.

# Strengths
- Design strength: Clear staging by amyloid PET positivity and Braak-topography atrophy; broad proteomic coverage (~5000 proteins).
- Validation strength: Olink QC controls; standard statistical approach.
- Reproducibility strength: R code mentioned; Olink NPX values are standardized.
- Translational or ecological realism: Clinical plasma samples; memory clinic context.

# Limitations and bias risks
- Sample-size or power limitation: n=161 overall; preclinical AD subgroup n=10 — severely underpowered for discovery.
- Confounding: Age differs across groups (ANOVA p=0.025); co-medication, comorbidities not reported.
- Batch or site effects: Single centre; plasma collected over 6 years — batch effects possible.
- Pseudoreplication risk: Low (observational; each participant measured once).
- Leakage or overfitting risk: Not applicable (descriptive study, not prediction model).
- Generalizability limitation: Japanese cohort; memory clinic ascertainment bias; education ≥12 years.
- Missing controls: No longitudinal validation; no external replication cohort.
- Missing validation: Protein identity from supplement not inspected; no tau PET confirmation of Braak stage.
- Author-stated limitations: Larger longitudinal cohorts with tau PET needed; validation in diverse populations required.
- Additional limitations identified during review: Preclinical n=10 makes stage-specific findings at earliest Braak unreliable.

# Transferability to the user's work
- Directly transferable elements: Olink Explore HT platform protocol; NPX-to-regional-atrophy regression design; immune vs synaptic protein framing for Braak staging.
- Elements requiring adaptation: Cohort is Japanese, single-site — population-level generalization requires caution.
- Model, species, tissue, matrix, platform, or scale mismatch: Human plasma; no animal model validation.
- Assumptions required for transfer: Assumes VBM atrophy reliably indexes Braak stage; Olink NPX is cross-cohort comparable.
- Confidence: Moderate (plausible findings; underpowered subgroups; no external validation)

# Practical implications
- Experimental implication: Olink Explore HT is a viable platform for staging biomarker discovery in plasma — relevant for designing multi-stage biomarker studies.
- Analysis implication: VBM-to-proteomics regression with FDR correction is a tractable pipeline; consider for staged biomarker analysis design.
- Public dataset implication: Data not confirmed public — contact authors if replication is needed.
- Biomarker or translational implication: Immune proteins at early stages, synaptic proteins at late stages — could inform therapeutic window targeting.
- Grant or manuscript implication: Supports rationale for Braak-stage-stratified plasma proteomics in multi-site validation studies.

# Contradictions and links
- Supports: warmenhoven_2025_ptau217-head-to-head-biofinder2.md (complementary plasma biomarker findings); leng_2021_rorb-vulnerable-neurons-ad.md (neuronal vulnerability in AD)
- Contradicts: None identified
- Replicates: Extends earlier Olink-based AD studies to Braak-stage stratification
- Methodologically comparable papers: warmenhoven_2025_ptau217-head-to-head-biofinder2.md
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Inspect supplement for full protein lists per Braak stage
- [ ] Check data availability — contact authors if public release possible
- [ ] Add to synthesis on plasma biomarker staging in AD once more Braak-stage studies available
- [ ] Monitor for replication in external cohort (European or US)

# Priority decision
- Priority: 2
- Retain for methods and biomarker domain — stage-specific proteomic signatures are a useful framing; validate in larger cohort before changing protocol decisions.
- Rationale: Novel Braak-stage framing with broad proteomics platform, but cross-sectional, single-site, and underpowered preclinical subgroup limits immediate decision impact.
