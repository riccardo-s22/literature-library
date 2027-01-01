---
record_type: paper
record_status: partial
canonical_id: "10.1001/jamaneurol.2026.4884"
doi: "10.1001/jamaneurol.2026.4884"
pmid: "43245225"
title: "Clinical Validation of a Novel Blood Test to Detect Brain Amyloid Pathology"
year: 2026
source_type: primary
peer_reviewed: true
full_text_checked: true
supplement_checked: false
code_checked: false
data_checked: false
last_verified: 2027-01-01
priority: 2
projects: []
topics: [neurodegeneration, AD_ADRD, aging]
methods: [biomarker, external_validation, human_cohort, proteomics]
datasets: []
---

# Citation
- Full citation: Schindler SE, Rabinovici GD, Stomrud E, Morris JC, et al. (24 authors total per PubMed) "Clinical Validation of a Novel Blood Test to Detect Brain Amyloid Pathology." JAMA Neurology. Published online 2026-12-28.
- DOI / PMID / stable URL: https://doi.org/10.1001/jamaneurol.2026.4884 / PMID 43245225 / PMCID PMC13918298
- Related preprint or published version: None identified
- Correction, expression of concern, or retraction status: No correction/retraction flag in PubMed metadata as of 2027-01-01.

# Why this source matters
- Decision, hypothesis, protocol, dataset, or interpretation it may affect: Reported: large pooled clinical validation of the C2N PrecivityAD2 LC-MS/MS plasma test (Aβ42/Aβ40 and %p-tau217 → Amyloid Probability Score 2, APS2) against amyloid PET visual read or FDA-cleared CSF tests, using two prespecified cutoffs (66.5 and 27.5) that create a 'likely positive' intermediate band. Informs which plasma amyloid readout/cutoff strategy to trust and how intermediate zones are handled.
- Why it is more or less useful than neighboring literature: Larger (n=2950 primary) and prespecified-cutoff design vs head-to-head assay comparison in warmenhoven_2025; restricted to a single commercial LC-MS/MS test. All plasma assays were run in the test vendor's (C2N Diagnostics) clinical laboratory; COI/funding statement not present in retrieved text — Unknown.

# Source inspection status
- Abstract inspected: Yes
- Full text inspected: Yes (PMC full text; main text only)
- Methods inspected: Yes
- Supplement inspected: No (eAppendix/eTables in Supplement 1 not retrieved)
- Figures/tables inspected: Partial (Tables 1-3 as text; figures via captions)
- Code repository inspected: No code mentioned
- Data repository inspected: No repository identified
- Missing material: Supplement 1 (eMethods, eTables 1-17), COI/funding statement and data-sharing statement not present in retrieved text.

# Study question and hypothesis
- Primary question: How accurately does PrecivityAD2 classify brain amyloid pathology in symptomatic individuals using prespecified cutoffs, and does it improve clinical diagnostic accuracy for symptomatic AD?
- Stated hypothesis: Test performance comparable to the Lumipulse CSF test (sample size chosen for 80% power to show comparability).
- Study type: Diagnostic cross-sectional (STARD) multi-cohort validation

# Biological or clinical context
- Disease / exposure / process: Alzheimer disease amyloid pathology; SCD, MCI, dementia
- Organism: Human
- Tissue / cell type: Plasma (LC-MS/MS after immunoprecipitation)
- Model system: Human cohorts (8 cohorts: BioFINDER-PC, BioFINDER-2, BioFINDER-MC, ADNI, Knight ADRC, PARIS-Validation, Kaohsiung, Yonsei)
- Cohort or population: Primary validation n=2950 (6 cohorts); mean age 73.4 (SD 8.1); 47.4% female; amyloid prevalence 53.1%; SCD 543, MCI 1576, dementia 831; 75.8% specialty care. Independent replication n=395 (Kaohsiung 58, Yonsei 177, recent BioFINDER-PC 160), formed after prespecified analyses.
- Relevant stage, age, sex, genotype, or disease severity: Subgroups by care setting, severity, age, sex, race/ethnicity, comorbidity; race data available for only 790 participants (96.6% White among those).

# Study design
- Experimental or observational unit: Participant plasma sample
- Unit of inference: Participant
- Groups and sample size per group: See cohort row; amyloid-positive 1173 vs amyloid-negative 1231 among determinate results in primary cohort
- Biological replicates: Unknown (not inspected in this pass)
- Technical replicates: Unknown (not inspected in this pass)
- Randomization: Unknown (not inspected in this pass)
- Blinding: C2N personnel blinded to demographic, imaging and CSF data until plasma dataset locked; neurology consensus panel blinded to blood test
- Inclusion / exclusion criteria: Cohort-specific (eAppendix, not retrieved); all samples had APS2 and ≥1 reference standard; no imputation
- Batch structure: Samples collected 2003-2026, analysed 2022-2026 in one clinical lab (C2N)
- Longitudinal, repeated-measures, paired, or donor structure: Unknown (not inspected in this pass)
- Controls and comparators: Reference standards: FDA-approved amyloid PET visual read; Lumipulse CSF Aβ42/Aβ40 (cutoffs 0.058/0.073); Elecsys p-tau181/Aβ42 (>0.023) in ADNI

# Experimental methods
- Assay / platform: C2N immunoprecipitation + LC-MS/MS; Aβ42/Aβ40 and %p-tau217; proprietary APS2 algorithm (only these two ratios; no age/APOE)
- Sample preparation: Unknown (not inspected in this pass)
- Dose, concentration, force, exposure, or perturbation: Unknown (not inspected in this pass)
- Timing and sampling schedule: Unknown (not inspected in this pass)
- Matrix / medium / substrate / environmental conditions: Unknown (not inspected in this pass)
- Primary endpoint: PPV/NPV of positive vs negative result at prespecified APS2 cutoffs 66.5 and 27.5 (cutoffs set on non-overlapping cohorts for PPV 89.0%/NPV 90.4% vs PET visual read)
- Secondary endpoints: Subgroup performance; likely-positive PPV; incremental clinical diagnostic accuracy in BioFINDER subcohort (n=1194)
- QC criteria: Unknown (not inspected in this pass)
- Failure or exclusion criteria: Unknown (not inspected in this pass)
- Exact reusable parameters and source location: Unknown (not inspected in this pass)

# Computational and statistical methods
- Raw input: Unknown (not inspected in this pass)
- Preprocessing: Unknown (not inspected in this pass)
- Normalization: Unknown (not inspected in this pass)
- Feature filtering: Unknown (not inspected in this pass)
- Covariates and design formula: Unknown (not inspected in this pass)
- Statistical test or model: Wilson CIs for predictive values; likelihood ratios via epiR 2.0.93 (Simel CIs); sensitivity/specificity exclude likely-positive band
- Multiple-testing correction: Unknown (not inspected in this pass)
- Effect-size reporting: Unknown (not inspected in this pass)
- Batch handling: Unknown (not inspected in this pass)
- Validation strategy: Prespecified primary cohort + later independent replication cohort
- External validation: Yes (395-person replication cohort; overlaps BioFINDER-PC site/cohort family with primary set, but new participants)
- Software and versions: R 4.6.0; epiR 2.0.93
- Code availability: Algorithm proprietary; no analysis code repository stated

# Data and resource availability
- Repository and accession: Trial registrations mentioned (e.g., NCT06120361, NCT03174938, NCT06122415, NCT02420756); no data accession
- Raw data available: Unknown (data-sharing statement not retrieved)
- Processed data available: Unknown
- Metadata completeness: Unknown (not inspected in this pass)
- Data-use restrictions: Unknown (not inspected in this pass)
- Reusability for the user's work: Reference performance numbers and cutoff design for plasma amyloid classification; not a reusable dataset.

# Main findings
Use one row per consequential claim.

| Claim | Evidence type | Figure/table/section | Effect size or quantitative result | Directly supported? | Caveat |
|---|---|---|---|---|---|
| Positive result PPV 94.3% in primary cohort | Reported | Results, Table 2 | PPV 94.3% (95% CI 92.8-95.5); 1071/1136 | Yes | Vendor-locked proprietary algorithm |
| Negative result NPV 92.0% | Reported | Results, Table 2 | NPV 92.0% (90.3-93.3); 1166/1268 | Yes | Prevalence-dependent |
| Likely-positive band (18.5% of results) has PPV 72.2% | Reported | Results, Table 2 | PPV 72.2% (68.3-75.8) vs prevalence 53.1% | Yes | Intermediate zone remains clinically ambiguous (Inference) |
| Sensitivity 91.3% / specificity 94.7% excluding likely-positive results | Reported | Results | 1071/1173; 1166/1231 | Yes | Excluding 18.5% inflates apparent accuracy relative to all-comers (Derived note) |
| Independent replication cohort: PPV 98.9%, NPV 84.5%; prevalence-adjusted PPV 98.0%, NPV 90.6% | Reported | Results, eTable 5 | n=395 | Yes | Higher prevalence (66.3%); NPV lower unadjusted |
| Adding test to clinician assessment raised PPV 65.0%→92.8% (AD-probable + positive) and NPV 84.3%→99.8% (non-AD + negative) | Reported | Results, Table 3 | BioFINDER subcohort n=1194 | Yes | BioFINDER only; expert panel saw PET/CSF |

# What is actually new?
- Biological novelty: None (diagnostic validation)
- Methodological novelty: Prespecified two-cutoff classification with 'likely positive' band validated in a large pooled set
- Dataset or resource novelty: No dataset released
- What was already known: Plasma p-tau217 and Aβ42/40 classify amyloid status well (see warmenhoven_2025)

# Strengths
- Design strength: Prespecified cutoffs, blinded analysis, FDA-cleared references, STARD
- Validation strength: Independent replication cohort; subgroup analyses
- Reproducibility strength: Single-lab assay; proprietary algorithm limits reproducibility
- Translational or ecological realism: Primary + specialty care, three continents

# Limitations and bias risks
- Sample-size or power limitation: Powered for comparability to CSF test; some subgroups small (e.g., race data n=790)
- Confounding: Comorbidities clinician-reported, not objective (authors)
- Batch or site effects: Reference standard differs by cohort (PET vs CSF vs Elecsys); harmonised to dichotomous outcome
- Pseudoreplication risk: Unknown whether any participants appear in multiple cohorts
- Leakage or overfitting risk: Cutoffs set on non-overlapping cohorts (Reported); independence between cutoff-setting and validation sets not verifiable from main text
- Generalizability limitation: Predominantly White, middle/high-income
- Missing controls: Cognitively unimpaired not studied
- Missing validation: Neuropathology reference not used directly
- Author-stated limitations: Limited diversity, missing race/ethnicity data, comorbidities clinician-reported
- Additional limitations identified during review: All assays run by the test vendor and algorithm is proprietary (COI statement not retrieved); likely-positive exclusion in sens/spec

# Transferability to the user's work
- Directly transferable elements: Cutoff-band strategy and reporting of PPV/NPV by prevalence for plasma AD assays
- Elements requiring adaptation: Assay is proprietary LC-MS/MS; not transferable to immunoassay platforms
- Model, species, tissue, matrix, platform, or scale mismatch: Symptomatic memory-clinic populations vs preclinical/TBI/ALS cohorts
- Assumptions required for transfer: Comparable prevalence and comorbidity profile
- Confidence: moderate

# Practical implications
- Experimental implication: Use PPV/NPV at stated prevalence when benchmarking new plasma biomarkers
- Analysis implication: Report intermediate-zone fraction separately
- Public dataset implication: BioFINDER/ADNI/Knight ADRC are relevant controlled-access resources
- Biomarker or translational implication: Supports plasma amyloid classification in symptomatic patients
- Grant or manuscript implication: Citable benchmark for LC-MS/MS plasma AD testing

# Contradictions and links
- Supports: warmenhoven_2025 (plasma p-tau217 performance)
- Contradicts: None identified
- Replicates: Unknown
- Methodologically comparable papers: warmenhoven_2025, mu_2026
- Relevant synthesis notes: None yet
- Relevant project decisions: None (projects: [])

# Follow-up actions
- [ ] Inspect missing supplement, code, or dataset
- [ ] Add to a synthesis
- [ ] Monitor for peer-reviewed publication or correction

# Priority decision
- Priority: 2
- Retain for methods
- Rationale: Strong clinical-validation benchmark for plasma AD biomarkers; supporting evidence rather than decision-changing for current library domains. Supplement not inspected.
