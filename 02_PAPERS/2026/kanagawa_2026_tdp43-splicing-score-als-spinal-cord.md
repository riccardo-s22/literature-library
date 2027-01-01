---
record_type: paper
record_status: needs_full_text
canonical_id: "10.1016/j.nbd.2026.107703"
doi: "10.1016/j.nbd.2026.107703"
pmid: "43166555"
title: "A TDP-43 perturbation-derived splicing score discriminates ALS from controls and correlates with survival and TDP-43 pathology in postmortem spinal cord"
year: 2026
source_type: method
peer_reviewed: true
full_text_checked: false
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2027-01-01
priority: 2
projects: []
topics: [neurodegeneration, ALS, transcriptomics]
methods: [analysis_method, biomarker, iPSC]
datasets: []
---

# Citation
- Full citation: Kanagawa T, Takegawa-Araki T, Tamura M. "A TDP-43 perturbation-derived splicing score discriminates ALS from controls and correlates with survival and TDP-43 pathology in postmortem spinal cord." Neurobiology of Disease 2026;232:107703. Published 2026-12-10.
- DOI / PMID / stable URL: https://doi.org/10.1016/j.nbd.2026.107703 / PMID 43166555 (no PMCID at verification)
- Related preprint or published version: Unknown (not searched)
- Correction, expression of concern, or retraction status: No correction/retraction flag in PubMed metadata as of 2027-01-01; publisher page not checked.

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Reported (abstract): TDP-43-dependent splicing alterations from iPSC-derived neurons combined with nonlinear machine learning yield a composite score that separates sporadic ALS from controls across independent cohorts and spinal-cord regions, tracks disease duration and TDP-43 pathology burden, and outperforms single-event metrics; exploratory subgroups are driven by STMN2-, RBM26- or NCKAP1-associated splicing.
- Why it is more or less useful than neighboring literature: Tissue-level, aggregate LOF-splicing readout that is directly reusable as an analysis method on bulk spinal-cord transcriptomes; complements single-event cryptic-exon markers (irwin_2024) but is a postmortem tissue score, not a biofluid biomarker.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: No
- Methods inspected: No
- Supplement inspected: No
- Figures/tables inspected: No
- Code repository inspected: No
- Data repository inspected: No
- Missing material: Full text: cohort identities/accessions and sizes, ML algorithm and hyperparameters, train/test partitioning (leakage risk), performance metrics (AUC etc.), survival model details, code availability.

# Study question and hypothesis
- Primary question: Can TDP-43 perturbation-derived splicing events be aggregated into a tissue-level score of TDP-43 loss of function in ALS spinal cord?
- Stated hypothesis: Unknown beyond the abstract (a composite splicing score outperforms single-event metrics).
- Study type: Method / primary computational study on public-style postmortem transcriptomes (source cohorts Unknown)

# Biological or clinical context
- Disease / exposure / process: ALS (sporadic and genetic subtypes); TDP-43 loss-of-function splicing
- Organism: Human (iPSC-derived neurons for feature derivation; postmortem spinal cord for scoring)
- Tissue / cell type: Postmortem spinal cord (regions Unknown); iPSC-derived neurons
- Model system: Unknown (not inspected in this pass)
- Cohort or population: Unknown (abstract says 'independent cohorts')
- Relevant stage, age, sex, genotype, or disease severity: Unknown (not inspected in this pass)

# Study design
- Experimental or observational unit: Unknown (not inspected in this pass)
- Unit of inference: Unknown (not inspected in this pass)
- Groups and sample size per group: Unknown (not inspected in this pass)
- Biological replicates: Unknown (not inspected in this pass)
- Technical replicates: Unknown (not inspected in this pass)
- Randomization: Unknown (not inspected in this pass)
- Blinding: Unknown (not inspected in this pass)
- Inclusion / exclusion criteria: Unknown (not inspected in this pass)
- Batch structure: Unknown (not inspected in this pass)
- Longitudinal, repeated-measures, paired, or donor structure: Unknown (not inspected in this pass)
- Controls and comparators: Unknown (not inspected in this pass)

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
- Raw input: Unknown (not inspected in this pass)
- Preprocessing: Unknown (not inspected in this pass)
- Normalization: Unknown (not inspected in this pass)
- Feature filtering: Unknown (not inspected in this pass)
- Covariates and design formula: Unknown (not inspected in this pass)
- Statistical test or model: Nonlinear machine learning (model family Unknown); interpretability analyses
- Multiple-testing correction: Unknown (not inspected in this pass)
- Effect-size reporting: Unknown (not inspected in this pass)
- Batch handling: Unknown (not inspected in this pass)
- Validation strategy: Abstract: separation shown across independent cohorts and spinal-cord regions; details Unknown
- External validation: Partially reported in abstract ('independent cohorts'); whether truly held out Unknown
- Software and versions: Unknown (not inspected in this pass)
- Code availability: Unknown

# Data and resource availability
- Repository and accession: Unknown
- Raw data available: Unknown
- Processed data available: Unknown
- Metadata completeness: Unknown (not inspected in this pass)
- Data-use restrictions: Unknown (not inspected in this pass)
- Reusability for the user's work: Potentially high as a reusable splicing-score approach; depends on code and event lists, Unknown.

# Main findings
Use one row per consequential claim.

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| A composite TDP-43 perturbation-derived splicing score separates sporadic ALS from controls across independent cohorts and spinal-cord regions | Reported | Abstract | AUC/effect size not in abstract | Partial | Leakage/cohort overlap cannot be assessed |
| Score correlates with disease duration and TDP-43 pathology burden and outperforms single-event metrics | Reported | Abstract | Not in abstract | Partial | Direction/strength Unknown |
| Exploratory subgroups driven by STMN2-, RBM26- or NCKAP1-associated splicing | Reported (labelled exploratory by authors) | Abstract | Not in abstract | Partial | Exploratory; subgroup stability Unknown |

# What is actually new?
- Biological novelty: Unified tissue-level LOF splicing readout for ALS spinal cord
- Methodological novelty: iPSC-neuron-derived TDP-43 perturbation features + nonlinear ML aggregate score
- Dataset or resource novelty: Unknown
- What was already known: Individual TDP-43-regulated events (e.g., STMN2) are altered in ALS

# Strengths
- Design strength: Features derived from a perturbation model independent of the patient tissue (per abstract)
- Validation strength: Multiple cohorts/regions (abstract)
- Reproducibility strength: Unknown
- Translational or ecological realism: Human postmortem spinal cord

# Limitations and bias risks
- Sample-size or power limitation: Unknown
- Confounding: Unknown (RIN, region, cohort batch)
- Batch or site effects: Cross-cohort batch handling Unknown
- Pseudoreplication risk: Unknown (multiple regions per donor?)
- Leakage or overfitting risk: Unknown; nonlinear ML on limited postmortem cohorts warrants scrutiny
- Generalizability limitation: Spinal cord only; sporadic ALS emphasis
- Missing controls: Unknown
- Missing validation: Biofluid or in-vivo validation not claimed
- Author-stated limitations: Not available (abstract only)
- Additional limitations identified during review: Subgroup analysis labelled exploratory

# Transferability to the user's work
- Directly transferable elements: Concept of aggregate LOF-splicing score for bulk RNA-seq (Recommendation, pending full text)
- Elements requiring adaptation: Event list from iPSC neurons may not transfer to organoids or other tissues
- Model, species, tissue, matrix, platform, or scale mismatch: Spinal cord postmortem vs brain/organoid/biofluid
- Assumptions required for transfer: Same TDP-43 targets are informative in the target tissue
- Confidence: low (abstract only)

# Practical implications
- Experimental implication: Could serve as a quantitative TDP-43 LOF endpoint in ALS organoid/iPSC models (Inference)
- Analysis implication: Compare with single-event and cryptic-exon readouts; check donor-aware validation
- Public dataset implication: Identify which public spinal-cord cohorts were used once full text is read
- Biomarker or translational implication: Tissue-level only
- Grant or manuscript implication: Cite as emerging splicing-score method; flag abstract-level

# Contradictions and links
- Supports: irwin_2024 (TDP-43 LOF splicing as readout)
- Contradicts: Tension with vanzuiden_2026 if GOF mechanisms dominate mis-splicing
- Replicates: Unknown
- Methodologically comparable papers: aicher_2026, segers_2026 (splicing outlier tools)
- Relevant synthesis notes: None yet
- Relevant project decisions: None (projects: [])

# Follow-up actions
- [ ] Inspect missing supplement, code, or dataset
- [ ] Add to a synthesis
- [ ] Monitor for peer-reviewed publication or correction

# Priority decision
- Priority: 2
- Retain for methods
- Rationale: Reusable splicing-score approach relevant to ALS transcriptomic analysis; abstract-level only, validation details needed.
