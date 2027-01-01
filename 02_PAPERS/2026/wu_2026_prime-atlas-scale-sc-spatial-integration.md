---
record_type: paper
record_status: partial
canonical_id: "10.1002/advs.79097"
doi: "10.1002/advs.79097"
pmid: "43218273"
title: "Atlas-Level Single-Cell and Spatial Transcriptomics Data Integration via PRIME"
year: 2026
source_type: method
peer_reviewed: true
full_text_checked: true
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2027-01-01
priority: 2
projects: []
topics: [transcriptomics, single_cell, spatial_omics, multi_omics]
methods: [analysis_method, software, benchmark, scRNAseq, spatial_transcriptomics]
datasets: []
---

# Citation
- Full citation: Wu X, Wang X, Wang J, Wan S. "Atlas-Level Single-Cell and Spatial Transcriptomics Data Integration via PRIME." Advanced Science (Weinheim) 2026. Published 2026-12-20.
- DOI / PMID / stable URL: https://doi.org/10.1002/advs.79097 / PMID 43218273 / PMCID PMC13889693
- Related preprint or published version: 00_AGENT/EXPANSION_LOG.md (deepen pass #3) noted a bioRxiv 'PRIME' atlas-level sc+ST integration preprint and deferred it; whether it is the preprint of this paper was not verified in this pass.
- Correction, expression of concern, or retraction status: No correction/retraction flag in PubMed metadata as of 2027-01-01.

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Reported: ensemble integration method (random-projection consensus anchoring + graph-Laplacian correction; spatial-neighbourhood regularisation for ST) that outperforms compared methods on batch correction and biological conservation in scRNA-seq and ST benchmarks, preserves DLPFC cortical laminar structure across twelve sections, and retains drug-specific signatures in a large perturbation atlas. Relevant to the library's cross-cohort harmonisation gap and to brain spatial integration.
- Why it is more or less useful than neighboring literature: Tests three requirements standard benchmarks do not (trajectory preservation, spatial coherence, perturbation-signal preservation) and reports scale/runtime; peer-reviewed with code. Authors' own benchmark (non-independent comparison — Inference); compare with independent benchmark zappia_2025 and method papers yang_2025 (SIMO), yang_2026 (FGOT), zhou_2026 (Garfield).

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC full text; main text and Methods sections read via keyword-sliced extraction — not every paragraph)
- Methods inspected: Yes (benchmark, runtime, metrics, trajectory sections)
- Supplement inspected: No (supporting PDF referenced; not retrieved)
- Figures/tables inspected: Partial (text/captions only)
- Code repository inspected: No (repository URL read; repository not opened)
- Data repository inspected: No (public datasets cited; not opened)
- Missing material: Supplementary figures S1-S10 (ablations, anchor fractions, runtime), full per-dataset metric tables, exact total-score values, tuning protocol details for spatial comparators.

# Study question and hypothesis
- Primary question: Can one framework integrate scRNA-seq and spatial transcriptomics at atlas scale while correcting nested batch effects, preserving subtle biology and perturbation signals, and using spatial coordinates?
- Stated hypothesis: Consensus voting over multiple random projections reduces false anchors and improves integration (Reported).
- Study type: Method / benchmark (authors' own)

# Biological or clinical context
- Disease / exposure / process: Batch integration; applications to hematopoiesis, anemias, DLPFC ST, mouse brain ST, drug perturbation atlas
- Organism: Human and mouse (datasets from prior public studies)
- Tissue / cell type: Multiple (lung, bone marrow/hematopoiesis, DLPFC, mouse brain, cancer cell lines)
- Model system: Public benchmark datasets (computational)
- Cohort or population: Eight-donor human hematopoiesis atlas per abstract; the Results text describes a hematopoiesis benchmark of 33,506 cells from 10 batches — the relationship between these two descriptions was not resolved.
- Relevant stage, age, sex, genotype, or disease severity: Unknown (not inspected in this pass)

# Study design
- Experimental or observational unit: Cells / spots
- Unit of inference: Cell/spot-level metrics; donor-level inference not assessed
- Groups and sample size per group: Unknown (not inspected in this pass)
- Biological replicates: Unknown (not inspected in this pass)
- Technical replicates: Unknown (not inspected in this pass)
- Randomization: Unknown (not inspected in this pass)
- Blinding: Unknown (not inspected in this pass)
- Inclusion / exclusion criteria: Unknown (not inspected in this pass)
- Batch structure: Nested/heterogeneous batches across benchmarks; cell-type overlap and population-balance perturbation experiments
- Longitudinal, repeated-measures, paired, or donor structure: Unknown (not inspected in this pass)
- Controls and comparators: Harmony, Scanorama, scVI, FastMNN, Seurat RPCA (scaling tests); recent spatial integration methods under a common tuning protocol (named methods not fully extracted)

# Experimental methods
- Assay / platform: Unknown (not inspected in this pass)
- Sample preparation: Unknown (not inspected in this pass)
- Dose, concentration, force, exposure, or perturbation: Unknown (not inspected in this pass)
- Timing and sampling schedule: Unknown (not inspected in this pass)
- Matrix / medium / substrate / environmental conditions: Unknown (not inspected in this pass)
- Primary endpoint: Unknown (not inspected in this pass)
- Secondary endpoints: Unknown (not inspected in this pass)
- QC criteria: Unknown (not inspected in this pass)
- Failure or exclusion criteria: Unknown (not inspected in this pass)
- Exact reusable parameters and source location: Unknown (not inspected in this pass)

# Computational and statistical methods
- Raw input: scRNA-seq counts; ST counts + coordinates
- Preprocessing: 2,000 batch-aware highly variable genes and 30 PCs for scaling comparison (common preprocessing)
- Normalization: Unknown (not inspected in this pass)
- Feature filtering: 2,000 HVGs (runtime benchmark)
- Covariates and design formula: Unknown (not inspected in this pass)
- Statistical test or model: Random-projection consensus anchoring, graph-Laplacian objective with closed-form solution; spatial neighbourhood graph from coordinates
- Multiple-testing correction: Unknown (not inspected in this pass)
- Effect-size reporting: scIB-family metrics in [0,1]: NMI, ARI, cLISI, isolated-label score, BRAS, iLISI, kBET, PCR
- Batch handling: Integration is the method; limitation: cells without anchors uncorrected
- Validation strategy: Multiple public benchmarks; trajectory inference with Monocle 3 for every method; controlled overlap/balance tests; perturbation-atlas effect size via E-distance
- External validation: Applied to multiple public datasets; independent third-party benchmarking not performed
- Software and versions: scib-metrics 0.5.9; Monocle 3; Python (PRIME, Harmony, Scanorama, scVI on GPU) and R (FastMNN, Seurat RPCA) comparators; other versions Unknown
- Code availability: Yes — https://github.com/wan-mlab/PRIME (implementation, user guide, evaluation protocol, scripts, config and environment files; per Code Availability statement)

# Data and resource availability
- Repository and accession: Public datasets cited (e.g., GEO GSE181989 for aplastic anemia data; Tahoe-100M perturbation screen); no new data deposited
- Raw data available: Public source datasets (varies)
- Processed data available: Unknown
- Metadata completeness: Unknown
- Data-use restrictions: Unknown
- Reusability for the user's work: Code released with environment files; candidate for benchmarking on brain/ALS sc+ST data. Reuse feasibility not tested.

# Main findings
Use one row per consequential claim.

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| PRIME achieves higher batch-correction and biological-conservation scores than compared methods on scRNA-seq and ST benchmarks | Reported | Results, Figures 2-3 | Lung benchmark: highest total integration score (exact values not transcribed) | Partial | Authors' own benchmark and tuning |
| Preserves cortical laminar architecture across twelve DLPFC sections | Reported | Results (ST), DLPFC | Qualitative/metric values not transcribed | Partial | Only one cortical dataset type |
| Integrates 892,296 cells in 3.4 h (1.2×10^4 s) with 77 GB peak memory; faster/less memory than Seurat RPCA (2×10^4 s, 130 GB); FastMNN out of memory >160 GB | Reported | Results, Figure S10 | 3.4 h; 77 GB | Yes | Hardware-specific (187 GB node); not the fastest method |
| Retains drug-specific signatures in a 424,498-cell lung-cancer perturbation atlas (Tahoe-100M subset) while suppressing batch confounders | Reported | Results 2.6, Figure 6 | E-distance based; values not transcribed | Partial | Cancer cell lines; transfer to neural perturbations Unknown |
| Fraction of cells with same-type anchor fell from 0.48 (4 projections) to 0.16 (20) on hematopoiesis benchmark; assumes partial overlap of cell states | Reported (author limitation) | Discussion, Figure S4A | 0.48 → 0.16 | Yes | Anchors sparse when datasets share few populations |

# What is actually new?
- Biological novelty: Not applicable
- Methodological novelty: Consensus-anchoring ensemble with unified closed-form spatial graph-Laplacian correction
- Dataset or resource novelty: No new dataset; scripts reproduce analyses
- What was already known: MNN/Harmony/scVI families trade batch mixing against structure preservation

# Strengths
- Design strength: Tests trajectory, spatial and perturbation preservation beyond standard scIB
- Validation strength: Many datasets; controlled overlap/balance stress tests
- Reproducibility strength: Public code, environments, evaluation protocol
- Translational or ecological realism: Includes brain ST (DLPFC, mouse brain)

# Limitations and bias risks
- Sample-size or power limitation: Unknown; single runs above 250,000 cells (three runs below, per Methods)
- Confounding: Unknown
- Batch or site effects: Method addresses; residual batch/donor structure not assessed at donor level
- Pseudoreplication risk: Cell-level metrics without donor-aware inference (Inference)
- Leakage or overfitting risk: Comparator tuning fairness depends on authors' common tuning protocol
- Generalizability limitation: Requires overlapping cell states between batches
- Missing controls: Independent third-party benchmark absent
- Missing validation: Not tested on disease-vs-control neural cohorts per text read
- Author-stated limitations: Overlap assumption; sparse anchors when few shared populations (and others in SI)
- Additional limitations identified during review: Abstract ('eight-donor') and text ('10 batches') descriptions of the hematopoiesis data differ; unresolved

# Transferability to the user's work
- Directly transferable elements: Open-source integration pipeline; evaluation protocol with scib-metrics
- Elements requiring adaptation: Hyperparameters for brain/ALS datasets; anchor density for disease-vs-control data
- Model, species, tissue, matrix, platform, or scale mismatch: Benchmarks dominated by non-neural tissues except DLPFC/mouse brain ST
- Assumptions required for transfer: Shared cell states across cohorts; donor effects handled separately
- Confidence: moderate

# Practical implications
- Experimental implication: None
- Analysis implication: Candidate for cross-cohort harmonisation of public snRNA-seq and ST brain data; benchmark against Harmony/scVI with donor-aware metrics
- Public dataset implication: Uses DLPFC ST sections and Tahoe-100M; check for reuse as validation sets
- Biomarker or translational implication: None
- Grant or manuscript implication: Cite as a scalable integration option; note authors' own benchmark

# Contradictions and links
- Supports: zappia_2025 (integration choices matter); yang_2025/yang_2026/zhou_2026 (sc+ST integration)
- Contradicts: None identified
- Replicates: Unknown
- Methodologically comparable papers: yang_2025, yang_2026, zhou_2026
- Relevant synthesis notes: None yet
- Relevant project decisions: None (projects: [])

# Follow-up actions
- [ ] Inspect missing supplement, code, or dataset
- [ ] Add to a synthesis
- [ ] Monitor for peer-reviewed publication or correction

# Priority decision
- Priority: 2
- Retain for methods
- Rationale: Reusable, code-available atlas-scale sc/ST integration method addressing the cross-cohort harmonisation gap; performance claims are from the authors' own benchmarks.
