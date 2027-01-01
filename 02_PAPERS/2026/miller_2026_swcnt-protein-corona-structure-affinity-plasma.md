---
record_type: paper
record_status: partial
canonical_id: "10.1021/acsnano.6c15740"
doi: "10.1021/acsnano.6c15740"
pmid: "43007793"
title: "Structure-Affinity Correlations and Separable Optical Activity in Carbon Nanotube Protein Coronas"
year: 2026
source_type: primary
peer_reviewed: true
full_text_checked: true
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2027-01-01
priority: 1
projects: []
topics: [biosensors, nanomaterials]
methods: [spectroscopy, proteomics, analysis_method, biomarker]
datasets: []
---

# Citation
- Full citation: Miller J, Coscia A, Nadeem A, Kim M. "Structure-Affinity Correlations and Separable Optical Activity in Carbon Nanotube Protein Coronas." ACS Nano 2026;20(44):30295-30306. Published 2026-11-10.
- DOI / PMID / stable URL: https://doi.org/10.1021/acsnano.6c15740 / PMID 43007793 / PMCID PMC13758394
- Related preprint or published version: None identified
- Correction, expression of concern, or retraction status: No correction/retraction flag in PubMed metadata as of 2027-01-01.

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Reported: across a library of 25 polymer × quantum-defect (QWD) SWCNT constructs, plasma-corona composition (quantitative proteomics) and NIR fluorescence response are only partly coupled; polymer wrapping and covalent defect chemistry independently shape the corona; some corona proteins are 'optically silent'. Directly informs corona-phase library design, and the expectation that spectra report only a subset of corona proteins.
- Why it is more or less useful than neighboring literature: Pairs proteomics with fluorescence on the same constructs in plasma and provides quantitative protein-property rules; complements cho_2021/kim_2022 (ML on spectra) by explaining what spectral features can and cannot report. Uses pooled commercial plasma (no donor structure).

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC full text, main text + Methods)
- Methods inspected: Yes
- Supplement inspected: No (Supporting Information figures/tables/notes referenced but not retrieved)
- Figures/tables inspected: Partial (captions/text)
- Code repository inspected: No (custom MATLAB spectral processing mentioned; no repository located)
- Data repository inspected: No (no proteomics deposition located in retrieved text — Unknown)
- Missing material: Supporting Information; proteomics data deposition statement; per-construct enrichment tables; numeric effect sizes for correlation analyses.

# Study question and hypothesis
- Primary question: How does SWCNT surface chemistry (polymer wrapping and quantum defect) shape plasma protein corona composition, and how does corona composition relate to NIR fluorescence response?
- Stated hypothesis: Corona composition and fluorescence response are governed by distinct (partly decoupled) variance drivers (Reported).
- Study type: Primary experimental study (nanomaterial–proteome characterization)

# Biological or clinical context
- Disease / exposure / process: Protein corona formation in plasma; sensor design for biomarker discovery
- Organism: Human plasma (pooled, commercial)
- Tissue / cell type: Plasma (20% in PBS for fluorescence titrations)
- Model system: In vitro SWCNT constructs: (6,5)-enriched (up to 85% by aqueous two-phase extraction), 25-member polymer × QWD library (DNA, PEG-lipid polymers; aryl defects)
- Cohort or population: Not applicable; single pooled plasma lot (K2-EDTA, Innovative Research)
- Relevant stage, age, sex, genotype, or disease severity: Unknown (not inspected in this pass)

# Study design
- Experimental or observational unit: Nanotube construct preparation
- Unit of inference: Construct-level; donor-level inference not possible (pooled plasma)
- Groups and sample size per group: 25 constructs; triplicate fluorescence samples; proteomics replicate structure not fully extracted (Unknown)
- Biological replicates: None in the donor sense (pooled plasma)
- Technical replicates: Triplicate fluorescence measurements (reported); proteomics replicates Unknown
- Randomization: Unknown (not inspected in this pass)
- Blinding: Unknown (not inspected in this pass)
- Inclusion / exclusion criteria: Unknown (not inspected in this pass)
- Batch structure: Unknown (not inspected in this pass)
- Longitudinal, repeated-measures, paired, or donor structure: Unknown (not inspected in this pass)
- Controls and comparators: Nanotube-free control through extraction procedure yielded no detectable protein; pristine (undefected) SWCNT controls; Bradford check of wash removal

# Experimental methods
- Assay / platform: TMT 18plex LC-MS/MS on Thermo Exploris 480 + Vanquish Neo nano-LC (90 min gradient), S-Trap digestion; NIR fluorescence (excitation 575 nm) with Lorentzian peak fitting in custom MATLAB
- Sample preparation: Plasma centrifuged 13,000 g, 4 °C, 10 min, fatty layer removed; 2 h incubation; pellets washed 4× by centrifugation (21,300 g) and PBS resuspension; corona proteins ~1 µg per prep
- Dose, concentration, force, exposure, or perturbation: 2 h plasma incubation; protein titrations 1 pM–1 µM in 20% plasma for ten selected proteins
- Timing and sampling schedule: Unknown (not inspected in this pass)
- Matrix / medium / substrate / environmental conditions: Pooled human plasma / 20% plasma in PBS
- Primary endpoint: Corona protein enrichment (log2 fold change) and fluorescence spectral changes (E11, E11⁻ intensity/wavelength)
- Secondary endpoints: Unknown (not inspected in this pass)
- QC criteria: Bradford-confirmed removal of unbound protein; no-nanotube control
- Failure or exclusion criteria: Unknown (not inspected in this pass)
- Exact reusable parameters and source location: Methods: plasma prep, wash cycles, TMT18plex/Exploris 480 acquisition, 575 nm excitation (exact values in Methods; read in full text)

# Computational and statistical methods
- Raw input: LC-MS/MS TMT proteomics (1556 proteins identified; 289 common to all sensor coronas)
- Preprocessing: Unknown (search engine/FDR settings not extracted)
- Normalization: Unknown (not inspected in this pass)
- Feature filtering: Unknown (not inspected in this pass)
- Covariates and design formula: Unknown (not inspected in this pass)
- Statistical test or model: PCA on 289-protein fold-change matrix; Spearman correlations of log2FC-weighted protein features with QWD descriptors; permutation-based variance partitioning of spectral features; Welch's t-test and Spearman for titration responses
- Multiple-testing correction: Unknown (not inspected in this pass)
- Effect-size reporting: Unknown (not inspected in this pass)
- Batch handling: Unknown (not inspected in this pass)
- Validation strategy: Ten-protein in-plasma titration validation on two maximally orthogonal sensors; comparison with an external published fluorescence dataset (Goerzen et al., per text)
- External validation: Partial (reanalysis against an external published dataset; details in SI)
- Software and versions: Unknown (not inspected in this pass)
- Code availability: Unknown

# Data and resource availability
- Repository and accession: Unknown
- Raw data available: Unknown
- Processed data available: Unknown (SI referenced)
- Metadata completeness: Unknown (not inspected in this pass)
- Data-use restrictions: Unknown (not inspected in this pass)
- Reusability for the user's work: Design rules and sensor-pair logic reusable; raw proteomics availability not verified.

# Main findings
Use one row per consequential claim.

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Polymer wrapping and quantum-defect chemistry orthogonally modulate corona composition | Reported | Results, PCA of 289-protein FC matrix | 1556 proteins identified, 289 common | Yes | Pooled plasma, single matrix lot |
| Protein flexibility and solvent exposure are the most significant enrichment factors; DNA coronas favour rigid, strand-rich proteins, PEG coronas favour helical/flexible | Reported | Results, Figure 3 | Correlation-based; numeric values not extracted | Yes | Correlative; SI not inspected |
| Variance in fluorescence response is dominated by polymer term; QWD additive effect not significant | Reported | Results, Figure 4d | Permutation variance partitioning; values not extracted | Yes | Fluorescence measured for 20% plasma only |
| Enrichment and fluorescence response are partly decoupled: some strongly enriched proteins (IGF-II, MGAT3) give no response, some depleted proteins do | Reported | Results, Figure 4i | Enriched pairs active 7/10 vs non-enriched 4/10 (20 protein-sensor pairs) | Yes | Only 10 proteins; small n |
| Responses at physiologic (pM–nM) concentrations generally involved enriched proteins | Reported | Results, Figure 4 | Qualitative | Partial | Statistical support not extracted |

# What is actually new?
- Biological novelty: Not applicable
- Methodological novelty: Joint proteomics–fluorescence structure-affinity-activity framework across a 25-construct library
- Dataset or resource novelty: Proteomic corona profiles for 25 constructs (availability Unknown)
- What was already known: Corona compresses plasma dynamic range; SWCNT fluorescence reports corona modulation

# Strengths
- Design strength: Combinatorial library with orthogonal-pair validation
- Validation strength: Spike-in titrations in 20% plasma
- Reproducibility strength: Detailed Methods; triplicates
- Translational or ecological realism: Human plasma matrix, but pooled

# Limitations and bias risks
- Sample-size or power limitation: Proteomics replicate number Unknown; only ten proteins validated
- Confounding: Unknown
- Batch or site effects: Unknown
- Pseudoreplication risk: Unknown
- Leakage or overfitting risk: Unknown
- Generalizability limitation: Unknown
- Missing controls: Unknown
- Missing validation: Unknown
- Author-stated limitations: Not available (abstract only)
- Additional limitations identified during review: Pooled plasma prevents donor-aware assessment; fluorescence responses not tested against disease cohorts; corona time (2 h) and 20% plasma only

# Transferability to the user's work
- Directly transferable elements: Corona-selection rules for polymer/defect choice; silent-protein concept for interpreting spectral ML
- Elements requiring adaptation: (6,5) QWD constructs vs the user's sensor chemistries
- Model, species, tissue, matrix, platform, or scale mismatch: Plasma only; CSF/serum/other biofluids untested
- Assumptions required for transfer: Corona rules hold across donors and biofluids
- Confidence: moderate

# Practical implications
- Experimental implication: Include proteomic corona characterization alongside spectra when validating a sensor panel
- Analysis implication: Expect only a subset of corona proteins to be spectrally visible; avoid inferring protein identity from spectra alone
- Public dataset implication: Check for deposited proteomics
- Biomarker or translational implication: Guides selection of orthogonal sensor pairs
- Grant or manuscript implication: Supports rationale for corona-phase QC

# Contradictions and links
- Supports: benbasat_2021 (dispersion QC is a prerequisite), cho_2021, kim_2022
- Contradicts: None identified
- Replicates: Unknown
- Methodologically comparable papers: pinals_2026
- Relevant synthesis notes: None yet
- Relevant project decisions: None (projects: [])

# Follow-up actions
- [ ] Inspect missing supplement, code, or dataset
- [ ] Add to a synthesis
- [ ] Monitor for peer-reviewed publication or correction

# Priority decision
- Priority: 1
- Read now
- Rationale: First on-domain peer-reviewed SWCNT corona/biofluid paper after a multi-month gap; explains spectral-vs-proteomic coupling relevant to spectral phenotyping design. Supplement not inspected.
