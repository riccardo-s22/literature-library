---
record_type: paper
record_status: needs_full_text
canonical_id: "doi:10.1016/j.cell.2026.09.041"
doi: "10.1016/j.cell.2026.09.041"
pmid: "43020029"
title: "Transcriptomic and Epigenomic Specialization of Astrocytes in the Human Basal Ganglia"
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
  - single_cell
  - epigenomics
  - AD_ADRD
methods:
  - single_cell_multiomics
  - epigenomics
  - spatial_transcriptomics
  - human_cohort
datasets: []
---

# Citation
- Full citation: Fu et al. (2026). Transcriptomic and Epigenomic Specialization of Astrocytes in the Human Basal Ganglia. *Cell*, 189(23), 7512–7527.e6; pub Nov 12 2026.
- DOI: [10.1016/j.cell.2026.09.041](https://doi.org/10.1016/j.cell.2026.09.041)
- PMID: 43020029; no PMC accession found
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Defines three molecularly distinct astrocyte subgroups in human basal ganglia (striatal GM, extra-striatal GM, white matter); identifies LHX2 as a transcription factor marking telencephalic astrocyte identity; develops deep learning enhancer-AAV model for subgroup-specific viral targeting. Directly relevant to glial biology in neurodegeneration (ALS, PD, Huntington's), and to designing cell-type-specific viral delivery strategies in basal ganglia.
- Why it is more or less useful than neighboring literature: First systematic multi-modal characterization of human basal ganglia astrocyte heterogeneity; LHX2 as a region-specific astrocyte marker is a novel finding; AAV targeting model is immediately actionable. Companion to Xie 2026 and published in same Cell issue — complementary atlas-scale brain characterization.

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
- Primary question: What are the transcriptomic and epigenomic identities of astrocyte subgroups in the human basal ganglia, and can cell-type-specific regulatory elements be used to target them with viral vectors?
- Stated hypothesis: Unknown — full text not inspected
- Study type: Observational reference atlas with translational AAV targeting component

# Biological or clinical context
- Disease / exposure / process: Reference characterization; directly applicable to PD, Huntington's, ALS, and other basal ganglia-affecting neurodegenerative conditions; viral gene therapy targeting
- Organism: Human (and non-human primate for LHX2 conservation check)
- Tissue / cell type: Human basal ganglia (striatum + associated structures); astrocytes primarily
- Model system: Human postmortem brain tissue; NHP (conserved LHX2)
- Cohort or population: Unknown — full text not inspected; institutional affiliation: Allen Institute (Bakken) / Salk Institute
- Relevant stage, age, sex, genotype, or disease severity: Adult; details unknown

# Study design
- Experimental or observational unit: Individual nucleus (single-nucleus multiomics)
- Unit of inference: Astrocyte subgroup identity and regulatory element activity per basal ganglia region
- Groups and sample size per group: 3 astrocyte subgroups identified; total nucleus n and donor n unknown
- Biological replicates: Unknown
- Technical replicates: Unknown
- Randomization: N/A
- Blinding: Unknown
- Inclusion / exclusion criteria: Unknown
- Batch structure: Unknown
- Longitudinal, repeated-measures, paired, or donor structure: Cross-sectional reference atlas
- Controls and comparators: N/A (reference atlas)

# Experimental methods
- Assay / platform: snRNA-seq + epigenomics (H3K27ac/H3K27me3 or similar) + spatial transcriptomics; deep learning enhancer model for AAV targeting; NHP LHX2 conservation validation
- Sample preparation: Unknown
- Timing and sampling schedule: Postmortem; cross-sectional
- Matrix / medium / substrate / environmental conditions: Human postmortem brain tissue
- Primary endpoint: Three astrocyte subgroups: striatal GM, extra-striatal GM, white matter; LHX2 as telencephalic astrocyte marker; deep learning enhancer-AAV model for subgroup-specific targeting
- Secondary endpoints: Cross-species conservation of LHX2 (NHP)
- QC criteria: Unknown
- Exact reusable parameters and source location: Unknown — full text required

# Computational and statistical methods
- Raw input: snRNA-seq counts; epigenomic signal; spatial transcriptomics
- Preprocessing: Unknown
- Normalization: Unknown
- Feature filtering: Unknown
- Covariates and design formula: Unknown
- Statistical test or model: Deep learning enhancer-to-AAV model for cell-type-specific targeting; full details unknown
- Multiple-testing correction: Unknown
- Effect-size reporting: Unknown
- Batch handling: Unknown
- Validation strategy: LHX2 conservation validated in NHP; AAV model tested against subgroup specificity
- External validation: NHP conservation study
- Software and versions: Unknown
- Code availability: Unknown (Cell typically requires code deposition)

# Data and resource availability
- Repository and accession: Unknown from abstract; likely Allen Brain Cell Atlas portal or GEO/dbGaP
- Raw data available: Unknown
- Processed data available: Unknown
- Metadata completeness: Unknown
- Data-use restrictions: Unknown; likely controlled-access for human postmortem data
- Reusability for the user's work: Moderate — subgroup marker gene lists and enhancer sequences for AAV targeting are directly reusable if deposited; LHX2 as a telencephalic astrocyte marker is transferable to transcriptomic studies

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Three transcriptomically and epigenomically distinct astrocyte subgroups in human basal ganglia: striatal GM, extra-striatal GM, white matter | Reported | Abstract | Qualitative (3 subgroups) | Yes (from abstract) | Exact n and marker lists unknown; full text not inspected |
| LHX2 marks telencephalic astrocyte identity brain-wide; conserved in NHP | Reported | Abstract | Qualitative; NHP conservation | Yes (from abstract) | Mechanism not extracted |
| Deep learning enhancer model enables AAV-based subgroup-specific viral targeting | Reported | Abstract | Qualitative | Yes (from abstract) | In vivo validation extent unknown |

# What is actually new?
- Biological novelty: Three-way astrocyte subgroup taxonomy in human basal ganglia with epigenomic resolution; LHX2 as a novel brain-wide telencephalic astrocyte TF; NHP conservation strengthens translational relevance.
- Methodological novelty: Deep learning enhancer-AAV targeting model trained on cell-type epigenomics — directly actionable for in vivo viral gene delivery.
- Dataset or resource novelty: Human basal ganglia snRNA-seq + epigenomics + spatial atlas; potential Allen Brain Cell Atlas integration.
- What was already known: Astrocytes are heterogeneous across brain regions (prior snRNA-seq work); basal ganglia astrocyte diversity was not well characterized in human tissue.

# Strengths
- Design strength: Multi-modal (transcriptome + epigenome + spatial) with NHP cross-species validation; published in same atlas issue as Xie 2026.
- Validation strength: LHX2 conservation in NHP adds independent biological validation; AAV model tested against subgroup specificity.
- Reproducibility strength: Allen Institute (Bakken) has strong data sharing record.
- Translational or ecological realism: Human postmortem brain directly relevant to PD/ALS/Huntington's; NHP model bridges to in vivo intervention.

# Limitations and bias risks
- Sample-size or power limitation: Donor n unknown; basal ganglia is small — subregion sampling may be incomplete.
- Confounding: Postmortem interval, age, sex, disease status as confounders unknown.
- Batch or site effects: Unknown
- Pseudoreplication risk: Multiple nuclei from same donor not independent — handling unknown.
- Leakage or overfitting risk: Deep learning enhancer model training/validation split unknown.
- Generalizability limitation: Adult human tissue; pediatric or disease-state astrocyte identity may differ.
- Missing controls: Unknown
- Missing validation: In vivo AAV subgroup specificity validation extent unknown.
- Author-stated limitations: Unknown
- Additional limitations identified during review: 3-subgroup taxonomy may underrepresent rarer astrocyte states; LHX2 TF mechanism not characterized.

# Transferability to the user's work
- Directly transferable elements: LHX2 as a telencephalic astrocyte marker for transcriptomic annotation; three-subgroup taxonomy for astrocyte classification in basal ganglia datasets; enhancer sequences for subgroup-specific AAV vectors.
- Elements requiring adaptation: AAV targeting model requires wet-lab validation in model organism before clinical application.
- Model, species, tissue, matrix, platform, or scale mismatch: Human adult basal ganglia; not applicable to motor cortex, cortex, hippocampus, or developmental stages without validation.
- Assumptions required for transfer: Assumes LHX2+ astrocyte identity is maintained in neurodegeneration contexts.
- Confidence: Low for specific claims (full text not inspected); moderate for general biological relevance

# Practical implications
- Experimental implication: Use LHX2 to identify and distinguish telencephalic astrocyte populations in snRNA-seq datasets from ALS/AD/FTD basal ganglia tissue; use subgroup marker genes as cell-type deconvolution signatures.
- Analysis implication: Basal ganglia snRNA-seq datasets should be annotated against this 3-subgroup astrocyte taxonomy.
- Public dataset implication: If Allen Brain Cell Atlas integration is confirmed, this dataset will be accessible for community reanalysis.
- Biomarker or translational implication: LHX2 and subgroup-specific markers may serve as astrocyte state markers in bulk RNA or single-cell datasets from neurodegeneration cohorts.
- Grant or manuscript implication: Cite for astrocyte heterogeneity justification in basal ganglia neurodegeneration projects; cite enhancer-AAV work for therapeutic targeting strategies.

# Contradictions and links
- Supports: ruf_2026_celltype-tdp43-motor-cortex.md (cell-type-specific glial changes in neurodegeneration)
- Contradicts: None identified
- Replicates: Extends prior astrocyte heterogeneity findings to human basal ganglia at multi-modal resolution
- Methodologically comparable papers: xie_2026_human-brain-regulatory-atlas-multimodal.md (companion atlas paper, same Cell issue)
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Obtain full text (Cell; institution access)
- [ ] Extract marker gene lists for three astrocyte subgroups
- [ ] Check data availability — Allen Brain Cell Atlas portal
- [ ] Upgrade to verified once full text inspected
- [ ] Add to synthesis on glial heterogeneity and cell-type vulnerability in neurodegeneration

# Priority decision
- Priority: 2
- Retain for glial biology domain — human basal ganglia astrocyte atlas with AAV targeting tool; important for any project involving basal ganglia, PD, or glial vulnerability in neurodegeneration.
- Rationale: LHX2 TF finding is novel and cross-species validated; multi-modal atlas; directly actionable AAV targeting model; not decision-changing immediately (P1 would require active basal ganglia project), but highly useful supporting resource.
