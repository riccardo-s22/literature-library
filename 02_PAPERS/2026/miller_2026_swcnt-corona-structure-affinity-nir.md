---
record_type: paper
record_status: verified
canonical_id: "doi:10.1021/acsnano.6c15740"
doi: "10.1021/acsnano.6c15740"
pmid: "43007793"
title: "Structural and Chemical Determinants of Protein Corona Affinity to Functionalized Single-Walled Carbon Nanotubes"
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
  - SWCNT
  - biosensor
  - biomarker
methods:
  - in_vitro
  - proteomics
datasets: []
---

# Citation
- Full citation: Miller et al. (2026). Structural and Chemical Determinants of Protein Corona Affinity to Functionalized Single-Walled Carbon Nanotubes. *ACS Nano*, 20(44), 30295–30306; pub Nov 10 2026.
- DOI: [10.1021/acsnano.6c15740](https://doi.org/10.1021/acsnano.6c15740)
- PMID: 43007793; PMC: PMC13758394
- Related preprint or published version: none noted
- Correction, expression of concern, or retraction status: none

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Provides design principles for SWCNT-based protein corona sensors — directly relevant to building SWCNT corona phase molecular recognition (CoPhMoRe) biosensor arrays for biofluid biomarker discovery. Orthogonal modulation of polymer and quantum-well defect (QWD) chemistry enables rational library design.
- Why it is more or less useful than neighboring literature: Systematic 25-variant library (5 polymers × 5 QWDs) with paired proteomics and NIR fluorescence readout in a single study — more mechanistically informative than single-polymer corona characterizations. Demonstrates that structural protein properties (flexibility, solvent-exposed surface) drive enrichment, not simply abundance.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC open access; PMC13758394)
- Methods inspected: Yes
- Supplement inspected: No
- Figures/tables inspected: Partial (methods and results text extracted; figure images not viewed)
- Code repository inspected: No
- Data repository inspected: No
- Missing material: Supplement with full proteomics tables; raw MS data

# Study question and hypothesis
- Primary question: How do polymer coating chemistry and quantum-well defect (QWD) identity independently and jointly modulate the protein corona composition and NIR fluorescence response of functionalized SWCNTs?
- Stated hypothesis: Polymer chemistry and QWD identity act orthogonally, allowing independent tuning of corona selectivity and optical response; protein structural features (flexibility, solvent exposure) determine enrichment preference over bulk abundance.
- Study type: In vitro comparative materials characterization

# Biological or clinical context
- Disease / exposure / process: Protein corona formation from biological fluids; SWCNT biosensor design for biomarker detection
- Organism: Human serum/plasma (protein corona source)
- Tissue / cell type: Biofluid matrix (serum/plasma proteins); no living cells
- Model system: In vitro SWCNT suspension in protein-rich biofluid
- Cohort or population: N/A (materials study)
- Relevant stage, age, sex, genotype, or disease severity: N/A

# Study design
- Experimental or observational unit: Individual SWCNT variant (polymer × QWD combination)
- Unit of inference: Protein corona composition per SWCNT variant; NIR fluorescence response per variant
- Groups and sample size per group: 25 SWCNT variants (5 polymers × 5 QWDs); replicate counts not specified in extracted text
- Biological replicates: N/A (materials study; protein source not cell-derived)
- Technical replicates: Assumed multiple per variant — exact n not extracted
- Randomization: N/A
- Blinding: Not reported
- Inclusion / exclusion criteria: SG65i chirality-sorted SWCNTs; solid-state diazonium/aniline functionalization; polymers: DSPE-PEG-Amine, DMG-PEG, (AT)₁₅, (GT)₁₅, CT₂C₃T₂C; QWDs: carboxyl, dinitro, trifluoro, amino, pristine
- Batch structure: Single laboratory; tip sonication protocol standardized (70% amplitude 84 W, 4°C, 30 min; centrifugation 21,300g)
- Longitudinal, repeated-measures, paired, or donor structure: Cross-sectional comparison across 25 variants
- Controls and comparators: Pristine QWD as baseline; comparisons across all polymer × QWD combinations

# Experimental methods
- Assay / platform: (1) NIR fluorescence spectroscopy for optical response; (2) LC-MS/MS proteomics for corona protein identification and quantification; SG65i-sorted SWCNTs; solid-state diazonium/aniline functionalization
- Sample preparation: Tip sonication 70% amplitude 84W 4°C 30 min; centrifugation 21,300g to remove aggregates; corona formed by incubation with serum/plasma proteins
- Dose, concentration, force, exposure, or perturbation: N/A (protein corona formation assay)
- Timing and sampling schedule: N/A (endpoint assay)
- Matrix / medium / substrate / environmental conditions: Human serum/plasma; aqueous suspension
- Primary endpoint: Protein corona composition per SWCNT variant (proteomics); NIR fluorescence shift/intensity
- Secondary endpoints: Structure–activity relationships between protein properties and corona enrichment
- QC criteria: Chirality sorting (SG65i); standardized sonication protocol
- Failure or exclusion criteria: Aggregated samples removed by centrifugation
- Exact reusable parameters and source location: Tip sonication 70% amplitude 84W 4°C 30 min; centrifugation 21,300g; 5 polymers and 5 QWD chemistries specified in Methods

# Computational and statistical methods
- Raw input: LC-MS/MS protein intensities; NIR fluorescence spectra
- Preprocessing: Protein abundance normalization (method not specified in extracted text)
- Normalization: Unknown (not extracted)
- Feature filtering: Unknown
- Covariates and design formula: Polymer identity, QWD identity; protein structural features (flexibility, solvent-exposed surface area)
- Statistical test or model: Correlation / regression of protein enrichment vs. structural features; full statistical details not extracted
- Multiple-testing correction: Unknown
- Effect-size reporting: Qualitative enrichment factor descriptions; quantitative dispersity scores partially inferred
- Batch handling: Single laboratory; standardized protocol
- Validation strategy: Orthogonality claim validated by showing polymer and QWD effects independently modulate different corona properties
- External validation: None
- Software and versions: Unknown
- Code availability: Not reported

# Data and resource availability
- Repository and accession: No data repository mentioned in extracted text; MS data not confirmed public
- Raw data available: Not confirmed
- Processed data available: Not confirmed
- Metadata completeness: 25-variant library fully specified in paper
- Data-use restrictions: Unknown
- Reusability for the user's work: High — the 25-SWCNT library design and QWD synthesis protocol are directly transferable to in-house SWCNT biosensor arrays; proteomics + fluorescence co-readout approach is reusable

# Main findings

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Polymer chemistry and QWD identity independently (orthogonally) modulate SWCNT protein corona composition | Reported | Results | Qualitative (orthogonal modulation shown across 5×5 library) | Yes | Full statistical details not extracted from supplement |
| Protein structural flexibility and solvent-exposed surface area are the most significant predictors of corona enrichment | Reported | Results / Discussion | Qualitative; correlation with structural indices | Yes | Exact R² or effect sizes not extracted |
| Enriched proteins respond at physiologically relevant (lower) concentration ranges vs non-enriched proteins | Reported | Results | Qualitative | Yes | Concentration range boundaries not extracted |
| NIR fluorescence response and proteomics-based corona composition are partially decoupled | Reported | Discussion | Qualitative | Yes | Full decoupling analysis in supplement not inspected |
| Design principles for orthogonal SWCNT sensor arrays can be derived from polymer/QWD combinatorial library | Inference | Discussion | Qualitative design rule | Yes (from discussion) | Prospective validation of sensor arrays not demonstrated here |

# What is actually new?
- Biological novelty: Protein structural properties (flexibility, solvent exposure) — not bulk abundance — are the primary drivers of SWCNT corona selectivity; enables mechanistic design of selective sensors.
- Methodological novelty: 25-variant combinatorial library (5 polymers × 5 QWDs) with paired proteomics and NIR fluorescence; solid-state QWD functionalization protocol.
- Dataset or resource novelty: Largest systematic QWD × polymer matrix for SWCNT corona characterization in a single study.
- What was already known: CoPhMoRe concept (Strano group); corona phase determines molecular recognition; polymer chemistry affects corona composition broadly.

# Strengths
- Design strength: Full 5×5 factorial library enables orthogonality claim; paired proteomics + fluorescence strengthens mechanistic interpretation.
- Validation strength: Orthogonal modulation demonstrated across both readouts.
- Reproducibility strength: Standardized sonication and centrifugation protocol reported; SG65i chirality-sorted SWCNTs reduce batch variation.
- Translational or ecological realism: Serum/plasma matrix directly relevant to in vivo biomarker sensing applications.

# Limitations and bias risks
- Sample-size or power limitation: Technical replicate numbers not extracted; statistical power for structure–activity correlations unknown.
- Confounding: Protein abundance and structural properties may be correlated — deconfounding analysis not fully described in extracted text.
- Batch or site effects: Single laboratory; no inter-lab reproducibility data.
- Pseudoreplication risk: Unknown without full Methods inspection.
- Generalizability limitation: SG65i chirality only; different chiralities may show different responses.
- Missing controls: Unfunctionalized SWCNT baseline not described in extracted text.
- Missing validation: Prospective use of design principles to predict novel corona compositions not demonstrated.
- Author-stated limitations: Unknown (conclusion/limitation section partially extracted)
- Additional limitations identified during review: Supplement with full protein lists not inspected; dispersion-driven interaction mechanism is a generalization that may not hold for all protein classes.

# Transferability to the user's work
- Directly transferable elements: QWD × polymer combinatorial library design; tip sonication and centrifugation protocol; paired proteomics + NIR fluorescence readout framework.
- Elements requiring adaptation: Protocol tuned to SG65i SWCNTs; different chiralities require re-characterization. Protein matrix is serum; CSF/plasma matrix adaptations may change corona composition.
- Model, species, tissue, matrix, platform, or scale mismatch: Human serum; in vitro only. No in vivo or in cellulo validation.
- Assumptions required for transfer: Protein structural properties (flexibility, solvent exposure) remain dominant enrichment drivers across different biofluid matrices.
- Confidence: Moderate (full text read but supplement and raw data not inspected; solid-state QWD synthesis protocol fully described)

# Practical implications
- Experimental implication: Use orthogonal polymer/QWD combinatorial approach to design SWCNT corona arrays targeting specific biomarker protein classes; prioritize proteins with high structural flexibility/solvent exposure for initial enrichment validation.
- Analysis implication: Pair LC-MS/MS proteomics with NIR fluorescence to separate corona selectivity from optical response — do not assume they are equivalent.
- Public dataset implication: Raw proteomics data not confirmed public — contact corresponding author.
- Biomarker or translational implication: Corona enrichment at physiologically relevant concentrations supports SWCNT-based detection of low-abundance disease biomarkers in biofluid without pre-concentration.
- Grant or manuscript implication: Provides design rationale for SWCNT biosensor arrays in multi-biomarker discovery platform grants; cite for QWD chemistry choice justification.

# Contradictions and links
- Supports: irwin_2024_cryptic-hdgfl2-tdp43-fluid-biomarker.md (TDP-43 fragments as SWCNT-detectable targets); xu_2023_swcnt-corona-nir-sensor.md (if present — CoPhMoRe precedent)
- Contradicts: None identified
- Replicates: Extends CoPhMoRe framework with systematic QWD × polymer matrix
- Methodologically comparable papers: Related to any prior SWCNT corona proteomics study in the library
- Relevant synthesis notes: None yet
- Relevant project decisions: None yet

# Follow-up actions
- [ ] Inspect supplement for full protein enrichment tables per SWCNT variant
- [ ] Check raw MS data availability (MassIVE or ProteomeXchange)
- [ ] Identify which SWCNT variants show best enrichment for TDP-43 C-terminal fragments or tau fragments
- [ ] Add to SWCNT biosensor synthesis note once more D2 papers are available
