---
record_type: paper
record_status: needs_full_text
canonical_id: "doi:10.1016/j.cell.2026.08.012"
doi: "10.1016/j.cell.2026.08.012"
pmid: "43020026"
title: "A Multimodal Regulatory Atlas of the Adult Human Brain"
year: 2026
source_type: primary
peer_reviewed: true
full_text_checked: false
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2026-12-01
priority: 1
projects: []
topics:
  - neurodegeneration
  - AD_ADRD
  - single_cell
  - epigenomics
methods:
  - single_cell_multiomics
  - epigenomics
  - spatial_transcriptomics
  - human_cohort
datasets: []
---

# Citation
- Full citation: Xie et al. (2026). A Multimodal Regulatory Atlas of the Adult Human Brain. *Cell*, 189(23), 7447–7470.e18; pub Nov 12 2026.
- DOI: [10.1016/j.cell.2026.08.012](https://doi.org/10.1016/j.cell.2026.08.012)
- PMID: 43020026; no PMC accession found
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Provides the most comprehensive human brain regulatory element atlas to date — >500,000 candidate regulatory elements across 160 cell types in 18 adult brain regions, resolved by joint transcriptome + H3K27ac + H3K27me3 + ATAC-seq + DNA methylation + 3D genome + spatial transcriptomes. Enables cell-type-specific mapping of neurological disease variants (AD, ALS, FTLD risk loci) to regulatory elements. Directly relevant to interpreting non-coding GWAS variants and cell-type vulnerability in neurodegeneration.
- Why it is more or less useful than neighboring literature: Deeper, broader, and more integrated than any prior human brain regulatory atlas (e.g., single-modality ATAC or H3K27ac maps); >750,000 nuclei and 18 regions. Includes a sequence-to-function model for disease variant effect prediction. More informative than single-region or single-modality reference maps.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: No (Cell; not available via PMC)
- Methods inspected: No
- Supplement inspected: No
- Figures/tables inspected: No
- Code repository inspected: No
- Data repository inspected: No
- Missing material: Full text, methods, figures, supplement, data availability statement

# Study question and hypothesis
- Primary question: What is the cell-type-specific regulatory landscape of the adult human brain, and how do neurological disease variants map onto cis-regulatory elements across the 160 cell types and 18 regions?
- Stated hypothesis: Unknown — full text not inspected
- Study type: Observational reference atlas; multi-modal epigenomics + transcriptomics

# Biological or clinical context
- Disease / exposure / process: Reference atlas; neurological disease variant interpretation (AD, ALS, FTLD, and others)
- Organism: Human
- Tissue / cell type: Adult human brain; 18 regions; 160 cell types
- Model system: Human postmortem brain tissue (donors not specified from abstract)
- Cohort or population: >750,000 nuclei; institutional affiliation: New York Genome Center / UCSD / Salk Institute (Behrens, Ren)
- Relevant stage, age, sex, genotype, or disease severity: Adult; details unknown — full text not inspected

# Study design
- Experimental or observational unit: Individual nucleus (single-nucleus multiomics)
- Unit of inference: Cell-type-specific regulatory element accessibility and activity per brain region
- Groups and sample size per group: 160 cell types across 18 brain regions; exact donor n unknown
- Biological replicates: Unknown
- Technical replicates: Unknown
- Randomization: N/A (reference atlas)
- Blinding: Unknown
- Inclusion / exclusion criteria: Adult human postmortem brain; details unknown
- Batch structure: Unknown; multiple brain regions/donors
- Longitudinal, repeated-measures, paired, or donor structure: Cross-sectional reference atlas
- Controls and comparators: N/A (reference atlas)

# Experimental methods
- Assay / platform: Joint: (1) single-nucleus RNA-seq (transcriptome); (2) H3K27ac CUT&Tag or ChIP (active enhancers/promoters); (3) H3K27me3 (Polycomb-repressed); (4) ATAC-seq (chromatin accessibility); (5) DNA methylation; (6) 3D genome (Hi-C or related); (7) spatial transcriptomics
- Sample preparation: Unknown — full text not inspected
- Timing and sampling schedule: Postmortem; cross-sectional
- Matrix / medium / substrate / environmental conditions: Human postmortem brain tissue
- Primary endpoint: >500,000 candidate regulatory elements across 160 cell types; Polycomb ultra-long-range contacts; sequence-to-function model for disease variant effects
- Secondary endpoints: Cell-type-specific effects of neurological disease GWAS variants
- QC criteria: Unknown
- Exact reusable parameters and source location: Unknown — full text required

# Computational and statistical methods
- Raw input: Multi-modal single-nucleus sequencing data; spatial transcriptomics
- Preprocessing: Unknown
- Normalization: Unknown
- Feature filtering: Unknown
- Covariates and design formula: Unknown
- Statistical test or model: Sequence-to-function model predicting cell-type-specific effects of disease variants; full statistical details unknown
- Multiple-testing correction: Unknown
- Effect-size reporting: Unknown
- Batch handling: Unknown (multi-region, multi-donor)
- Validation strategy: Unknown
- External validation: Unknown
- Software and versions: Unknown
- Code availability: Unknown (Cell typically requires code availability; likely on GitHub)

# Data and resource availability
- Repository and accession: Unknown from abstract; likely NCBI GEO, dbGaP, or NEMO Archive
- Raw data available: Unknown
- Processed data available: Unknown
- Metadata completeness: Unknown
- Data-use restrictions: Unknown; likely controlled-access for human postmortem data
- Reusability for the user's work: High if data are shared — a human brain regulatory atlas at this scale would be invaluable for neurodegeneration GWAS variant interpretation and cell-type-specific hypothesis generation

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| >750,000 nuclei profiled across 160 cell types in 18 adult human brain regions | Reported | Abstract | n>750,000; 160 types; 18 regions | Yes (from abstract) | Donor n and QC thresholds unknown |
| >500,000 candidate regulatory elements identified across all cell types | Reported | Abstract | n>500,000 elements | Yes (from abstract) | Full text not inspected |
| Polycomb ultra-long-range contacts are detected | Reported | Abstract | Qualitative | Yes (from abstract) | Mechanism and prevalence unknown |
| Sequence-to-function model predicts cell-type-specific effects of neurological disease variants | Reported | Abstract | Qualitative | Yes (from abstract) | Performance metrics unknown |
| Joint integration of transcriptome + H3K27ac/me3 + ATAC + methylation + 3D genome + spatial | Reported | Abstract | Qualitative (7-modality) | Yes (from abstract) | Integration method not extracted |

# What is actually new?
- Biological novelty: Most comprehensive human brain regulatory atlas; Polycomb ultra-long-range contacts in human brain; cell-type resolution of >500,000 regulatory elements. Sequence-to-function model applicable to any neurological disease GWAS.
- Methodological novelty: Seven-modality single-nucleus integration across 18 regions at atlas scale (>750k nuclei); spatial integration.
- Dataset or resource novelty: Largest human brain multi-omics atlas to date; GWAS variant mapping resource.
- What was already known: Prior ENCODE and single-modality snATAC or H3K27ac maps of human brain; Allen Brain Cell Atlas (transcriptomics); BICCN (mouse); single-region maps.

# Strengths
- Design strength: Seven modalities, 18 brain regions, 160 cell types, >750,000 nuclei — unprecedented scale.
- Validation strength: Unknown until full text inspected; sequence-to-function model presumably validated against held-out variants.
- Reproducibility strength: Cell typically requires data and code deposition; likely accessible.
- Translational or ecological realism: Human postmortem brain directly relevant to neurodegeneration; avoids species-translation concerns.

# Limitations and bias risks
- Sample-size or power limitation: Donor n unknown; rare cell types may be underpowered at single-donor scale.
- Confounding: Postmortem interval, age, sex, and comorbidities as confounders unknown.
- Batch or site effects: Multi-region, multi-donor; handling unknown.
- Pseudoreplication risk: Unknown without full Methods; multiple nuclei from same donor are not independent.
- Leakage or overfitting risk: Sequence-to-function model training/test split unknown.
- Generalizability limitation: Adult brain only; developmental trajectories not captured.
- Missing controls: Normal adult only or includes disease donors — unknown.
- Missing validation: Independent cohort validation of disease variant predictions unknown.
- Author-stated limitations: Unknown
- Additional limitations identified during review: 7-modality integration method complexity — integration artifacts possible; full text required to assess.

# Transferability to the user's work
- Directly transferable elements: Candidate regulatory element lists per cell type; disease variant mapping framework; spatial transcriptomics integration approach.
- Elements requiring adaptation: Sequence-to-function model requires variant of interest and cell type specification.
- Model, species, tissue, matrix, platform, or scale mismatch: Human postmortem adult brain; not applicable to developmental contexts or iPSC models without adaptation.
- Assumptions required for transfer: Assumes adult regulatory landscape is representative of disease-state regulation; postmortem interval does not severely distort epigenomic profiles.
- Confidence: Low for specific claims (full text not inspected); high for general importance given scope

# Practical implications
- Experimental implication: Use regulatory atlas to identify candidate enhancers controlling cell-type-specific expression of ALS/AD/FTLD risk genes for functional validation.
- Analysis implication: Map GWAS variants to regulatory elements per cell type to prioritize fine-mapping hypotheses.
- Public dataset implication: If data are deposited (expected), this atlas becomes a primary resource for in silico hypotheses in neurodegeneration single-cell studies.
- Biomarker or translational implication: Cell-type-specific regulatory elements may harbor variants explaining differential vulnerability; potential therapeutic targets.
- Grant or manuscript implication: Citing this atlas strengthens regulatory genomics rationale in AD/ALS/FTLD grant applications.

# Contradictions and links
- Supports: li_2023_c9orf72-snrna-snatac-als-ftd.md (cell-type ALS/FTLD regulatory context); leng_2021_rorb-vulnerable-neurons-ad.md (neuronal vulnerability in AD)
- Contradicts: None identified
- Replicates: Extends prior single-modality or single-region human brain regulatory maps
- Methodologically comparable papers: li_2023_c9orf72-snrna-snatac-als-ftd.md; fu_2026_basal-ganglia-astrocyte-specialization.md
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Obtain full text (Cell; institution access)
- [ ] Identify data repository and accession; check controlled-access status
- [ ] Extract regulatory elements overlapping AD/ALS/FTLD GWAS loci
- [ ] Upgrade to verified once full text inspected
- [ ] Add to synthesis on human brain cell-type regulatory genomics

# Priority decision
- Priority: 1
- Read now — this is a landmark reference atlas directly relevant to neurodegeneration regulatory genomics; decision-changing for any project interpreting GWAS variants or designing cell-type-specific functional experiments.
- Rationale: Seven-modality integration, >750k nuclei, 18 regions, 160 cell types, sequence-to-function disease variant model; fills a critical gap in the library (no prior human brain regulatory atlas at this scale).
