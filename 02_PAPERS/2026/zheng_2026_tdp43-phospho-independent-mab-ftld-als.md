---
record_type: paper
record_status: verified
canonical_id: "doi:10.1093/jnen/nlag085"
doi: "10.1093/jnen/nlag085"
pmid: "42562773"
title: "A Phosphorylation-Independent Monoclonal Antibody Improves Detection of TDP-43 Pathology Across FTLD, ALS, and LATE-NC"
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
  - ALS
  - AD_ADRD
methods:
  - biomarker
  - external_validation
  - human_cohort
  - imaging
datasets: []
---

# Citation
- Full citation: Zheng et al. (2026). A phosphorylation-independent monoclonal antibody improves detection of TDP-43 pathology across frontotemporal lobar degeneration, amyotrophic lateral sclerosis, and limbic predominant age-related TDP-43 encephalopathy neuropathological change. *J Neuropathol Exp Neurol*, nlag085; pub Dec 1 2026.
- DOI: [10.1093/jnen/nlag085](https://doi.org/10.1093/jnen/nlag085)
- PMID: 42562773; PMC: PMC13589412
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Directly relevant to TDP-43 pathology detection in FTLD, ALS, and LATE-NC — provides a new immunohistochemical reagent (MAb No. 9) that may outperform the standard pSer409/410 antibody, especially for subtypes A, B, and ALS. Affects choice of antibody in neuropathological studies and potentially in fluid biomarker development.
- Why it is more or less useful than neighboring literature: Head-to-head multicenter autopsy comparison; covers FTLD-TDP types A/B/C, ALS-TDP, and LATE-NC in a single study. More informative than single-site or single-subtype antibody validation.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC open access)
- Methods inspected: Yes
- Supplement inspected: No (supplementary data noted, not accessed)
- Figures/tables inspected: Partial (Table 1 demographics; Figure 1 described but not viewed)
- Code repository inspected: No
- Data repository inspected: No
- Missing material: Supplement with extended pathology scores; raw microscopy images

# Study question and hypothesis
- Primary question: Does a phosphorylation-independent monoclonal antibody (MAb No. 9) improve detection of TDP-43 pathology compared to the standard pSer409/410 antibody across FTLD-TDP subtypes, ALS-TDP, and LATE-NC?
- Stated hypothesis: MAb No. 9, targeting a C-terminal epitope independently of phosphorylation, may detect a broader range of TDP-43 pathological inclusions, including those where epitope accessibility is constrained by aggregate architecture in phospho-dependent antibodies.
- Study type: Multicenter autopsy neuropathological comparative study

# Biological or clinical context
- Disease / exposure / process: TDP-43 proteinopathies: FTLD-TDP (types A, B, C; GRN and C9orf72 mutations), ALS-TDP, LATE-NC
- Organism: Human (postmortem brain tissue)
- Tissue / cell type: Paraformaldehyde-fixed paraffin-embedded (PFPE) brain tissue; frontal cortex, temporal cortex, striatum, hippocampus, spinal cord (ALS)
- Model system: Multicenter human autopsy cohort
- Cohort or population: n=68 total PFPE samples; Gift to Life Brain Bank (Univ. Utah), AD Centers at Univ. Pittsburgh and Univ. Kentucky
- Relevant stage, age, sex, genotype, or disease severity: Average postmortem interval 13.5 h; excluded: intervals >24 h, major comorbid neuropathologic lesions

# Study design
- Experimental or observational unit: Individual autopsy case; brain region
- Unit of inference: TDP-43 pathology burden per brain region per case
- Groups and sample size per group: FTLD-TDP type A n=10 (incl. 5 GRN), type B n=10, type C n=10; ALS-TDP n=10; LATE-NC n=28 (inferred from Table 1 — exact LATE-NC n not confirmed without full table)
- Biological replicates: Independent cases per subtype
- Technical replicates: Semiquantitative scoring; two antibodies run on consecutive sections
- Randomization: Not reported
- Blinding: Not reported
- Inclusion / exclusion criteria: Postmortem interval ≤24 h; no major comorbid neuropathologic confounders (brain tumors)
- Batch structure: Three contributing institutions; standardized fixation protocol reported
- Longitudinal, repeated-measures, paired, or donor structure: Paired within-case comparison (MAb No. 9 vs pSer409/410 on same case)
- Controls and comparators: pSer409/410 antibody (gold standard) as within-case comparator; control cases not explicitly described

# Experimental methods
- Assay / platform: Immunohistochemistry (IHC) on PFPE brain sections; two antibodies: MAb No. 9 (phospho-independent, C-terminal epitope) vs pSer409/410 (gold standard phospho-dependent)
- Sample preparation: Paraformaldehyde fixation 2 weeks; standard embedding; brain banks at University of Utah, Pittsburgh, Kentucky
- Dose, concentration, force, exposure, or perturbation: N/A
- Timing and sampling schedule: Postmortem; cross-sectional autopsy
- Matrix / medium / substrate / environmental conditions: PFPE brain tissue
- Primary endpoint: Semiquantitative TDP-43 pathology burden per region per antibody (paired comparison)
- Secondary endpoints: Fluorescence colocalization; correlation with neurodegeneration severity
- QC criteria: Postmortem interval ≤24 h; exclusion of major confounders
- Failure or exclusion criteria: PMI >24 h; brain tumors and other major confounders
- Exact reusable parameters and source location: Semiquantitative scoring; paired t-test/Wilcoxon; Spearman/Pearson correlation; GraphPad Prism 10.2.2 + Python SciPy/statsmodels

# Computational and statistical methods
- Raw input: Semiquantitative pathology scores (paired, within-case)
- Preprocessing: Normality by Shapiro–Wilk; nonparametric where non-normal
- Normalization: N/A
- Feature filtering: N/A
- Covariates and design formula: Paired within-case design; no additional covariates reported
- Statistical test or model: Paired t-test or Wilcoxon signed-rank; Holm–Bonferroni correction; Spearman ρ / Pearson r for correlations
- Multiple-testing correction: Holm–Bonferroni within diagnostic groups
- Effect-size reporting: Spearman ρ / Pearson r reported; p-values for all correlations
- Batch handling: Standardized fixation across sites; no explicit batch correction
- Validation strategy: Multicenter autopsy cohort; three independent brain banks
- External validation: Three contributing institutions function as partial external validation
- Software and versions: GraphPad Prism 10.2.2; Python SciPy/statsmodels
- Code availability: Not reported

# Data and resource availability
- Repository and accession: No data repository mentioned; tissue from Gift to Life Brain Bank and AD Centers at Pittsburgh and Kentucky
- Raw data available: Semiquantitative scores not confirmed as public
- Processed data available: Unknown
- Metadata completeness: Table 1 provides detailed case demographics (diagnosis, sex, age, disease duration, mutation, CDR, LATE-NC stage)
- Data-use restrictions: Brain bank material — not publicly reusable without bank agreement
- Reusability for the user's work: MAb No. 9 reagent protocol and scoring approach are transferable; antibody may be obtainable from authors

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| MAb No. 9 detects greater abundance of fine neuritic/thread-like TDP-43 processes in FTLD-TDP type A vs pSer409/410 | Reported | Results (FTLD-TDP A) / Figure 1 | Qualitative (consistently greater neuritic detection) | Yes | Semiquantitative; no blinding reported |
| In FTLD-TDP type A, MAb No. 9 preserves normal nuclear TDP-43 reactivity in unaffected neurons | Reported | Results (FTLD-TDP A) | Qualitative | Yes | Full figure set not inspected |
| MAb No. 9 shows phosphorylation-independent, conformation-sensitive detection of pathological TDP-43 | Reported | Conclusion | Qualitative; driven by C-terminal epitope accessibility shaped by filament architecture | Yes | Mechanism inferred from epitope biology, not directly tested mechanistically |
| MAb No. 9 performs similarly to pSer409/410 in FTLD-TDP type C | Reported | Conclusion | Qualitative (similar performance) | Yes | Type C aggregate architecture may expose pSer epitope comparably |
| MAb No. 9 is robust in regions of advanced neurodegeneration | Reported | Conclusion | Qualitative | Yes | Regions not all specified in extracted text |
| MAb No. 9 is valuable for LATE-NC detection | Reported | Abstract | Qualitative | Yes (abstract) | LATE-NC-specific results section not extracted |

# What is actually new?
- Biological novelty: Phosphorylation-independent C-terminal epitope accessibility varies by TDP-43 aggregate architecture (filament type A/B vs C), explaining differential antibody performance.
- Methodological novelty: Multicenter head-to-head IHC comparison of MAb No. 9 vs pSer409/410 across FTLD-TDP subtypes, ALS, and LATE-NC in a single study.
- Dataset or resource novelty: 68-case multicenter autopsy cohort with detailed subtype characterization.
- What was already known: pSer409/410 is the gold standard; some detection gaps in advanced neurodegeneration regions. TDP-43 aggregate architecture varies by FTLD subtype.

# Strengths
- Design strength: Multicenter (3 sites), 68 cases, paired within-case comparison; covers all major TDP-43 proteinopathy subtypes.
- Validation strength: Spearman/Pearson correlation with neurodegeneration severity; Holm–Bonferroni correction.
- Reproducibility strength: Standardized fixation protocol across sites; well-characterized cohort (Table 1).
- Translational or ecological realism: Human postmortem brain tissue; directly applicable to neuropathological practice.

# Limitations and bias risks
- Sample-size or power limitation: n=10 per FTLD subtype; underpowered for subgroup moderation (e.g., GRN vs C9orf72 within type A).
- Confounding: No blinding reported; semiquantitative scoring is subjective.
- Batch or site effects: Three brain banks; fixation standardized but processing variation possible.
- Pseudoreplication risk: Brain regions from same case are not independent — handled by within-case paired design.
- Leakage or overfitting risk: N/A (not a prediction task).
- Generalizability limitation: Brain bank cohort; selection toward well-characterized cases.
- Missing controls: No normal control tissue sections; no antibody titration series reported.
- Missing validation: Independent external cohort (fourth brain bank) not included.
- Author-stated limitations: Unknown (conclusion section only partially extracted).
- Additional limitations identified during review: Semiquantitative scoring without blinding introduces observer bias.

# Transferability to the user's work
- Directly transferable elements: MAb No. 9 as an IHC reagent for TDP-43 detection; multicenter autopsy design; paired comparison framework.
- Elements requiring adaptation: Reagent availability — MAb No. 9 sourcing not specified in extracted text.
- Model, species, tissue, matrix, platform, or scale mismatch: Human postmortem PFPE; not applicable to live-cell or iPSC assays without adaptation.
- Assumptions required for transfer: PFPE fixation and standard processing required; fresh-frozen tissue compatibility unknown.
- Confidence: Moderate (full text inspected, semiquantitative scoring limitations noted)

# Practical implications
- Experimental implication: Consider MAb No. 9 alongside pSer409/410 for TDP-43 neuropathological studies, especially for FTLD-TDP type A/B and ALS — increased neuritic detection may reveal pathology missed by phospho-antibodies.
- Analysis implication: Paired within-case IHC comparison is an efficient design for antibody validation.
- Public dataset implication: Brain bank tissue not publicly available; contact corresponding author for reagent/protocol.
- Biomarker or translational implication: Phosphorylation-independent antibody approach may inform fluid biomarker development (C-terminal TDP-43 fragments in CSF/plasma).
- Grant or manuscript implication: MAb No. 9 could strengthen TDP-43 pathology characterization sections in manuscripts and grant applications.

# Contradictions and links
- Supports: ruf_2026_celltype-tdp43-motor-cortex.md (TDP-43 pathology in motor cortex); irwin_2024_cryptic-hdgfl2-tdp43-fluid-biomarker.md (TDP-43 as biomarker target); li_2023_c9orf72-snrna-snatac-als-ftd.md
- Contradicts: None — complements rather than contradicts phospho-antibody approach
- Replicates: None directly
- Methodologically comparable papers: kac_2026_tau368-ftld-tau-csf-biomarker.md (orthogonal TDP-43 vs tau pathology distinction)
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Inspect supplement for full pathology scores table and additional regions
- [ ] Obtain MAb No. 9 sourcing/ordering information from authors
- [ ] Consider adding to synthesis on TDP-43 detection methods
- [ ] Assess whether phospho-independent detection improves correlation with clinical severity (requires full data)

# Priority decision
- Priority: 2
- Read now — provides new IHC tool for TDP-43 neuropathology with direct applicability to neurodegeneration work.
- Rationale: Multicenter validation, full-spectrum TDP-43 coverage, identifies improved detection of neuritic pathology; important for anyone doing TDP-43 neuropathology.
