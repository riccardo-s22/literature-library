# Corpus Expansion Log

Chronological record of each corpus-expansion pass. The most recent run's date sets the `date_from`
window for the next monthly pass. Newest entries at the top. Maintained by the `expand-corpus` skill.

---

## 2026-12-01 — Monthly pass #3 (mode: monthly, window: 2026-11-01 → 2026-12-01)
**Window:** 2026-11-01 to 2026-12-01 (publication date filter). **Added: 8 records.** Library total: 38 → **46**.
Per-domain (before → after): D1 11→15, D2 7→8, D3 10→13, D4 10→10 (no new records; all D4 candidates were reviews).

### Queries per domain
- **D1 Neurodeg/TBI/ALS/AD (PubMed):** "Alzheimer biomarker plasma longitudinal 2026[PDAT]" + "TDP-43 ALS FTLD pathology 2026[PDAT]" + "plasma tau proteomics neurodegeneration 2026[PDAT]". Triage: 8 candidates reviewed. Selected: Watanabe 2026 (Braak-stage plasma proteomics, Brain Comms, PMID 43081202, P2, verified PMC); Esteller-Gauxax 2026 (p-tau217/NfL longitudinal cross-disease, Neurology, PMID 42970748, P1, needs_full_text); Rao 2026 (NT1 ADNI cognitive decline, Neurology, PMID 42906069, P2, needs_full_text — deferred from pass #2); Zheng 2026 (TDP-43 phospho-independent MAb No. 9, JNEN, PMID 42562773, P2, verified PMC).
- **D2 SWCNT/biosensors (PubMed + WebSearch):** "single-walled carbon nanotube SWCNT corona functionalization 2026[PDAT]" (PubMed, 0 on-domain hits) + WebSearch ("SWCNT nanosensor corona protein NIR ACS Nano Small 2026"). WebSearch found 2 candidates. Selected: Miller 2026 (SWCNT corona structural/chemical determinants, ACS Nano, PMID 43007793, P2, verified PMC). Skipped: Lee 2026 (SWCNT Schottky transistor HIV-1, electrical not optical, HIV not neuro, calf serum matrix — outside domain).
- **D3 Transcriptomics/computational (PubMed):** "single cell spatial transcriptomics brain neurodegeneration 2026[PDAT]" + "multi-omics integration brain atlas 2026[PDAT]". Identified 3 Cell papers published Nov 12 2026 as a brain atlas cluster: Xie 2026 (human brain regulatory atlas 7-modality, Cell, PMID 43020026, P1, needs_full_text); Fu 2026 (basal ganglia astrocyte specialization, Cell, PMID 43020029, P2, needs_full_text); Wang 2026 / PIANO (multi-omics integration generative model, Cell Reports Methods, PMID 43020064, P2, needs_full_text). One hit (thyroid cancer spatial) skipped.
- **D4 Mechanobiology (PubMed):** "mechanobiology ECM neural injury blood-brain barrier force signaling 2026[PDAT]" + broader single-topic queries. 5 candidates found; all were reviews (TBI multi-omics review, LCN2-PDK glia review, hippocampal PTE circuit review, others). **0 primary D4 studies worth ingesting in this window.**

### Records ADDED (path + priority + status)
- **D1** `02_PAPERS/2026/watanabe_2026_braak-plasma-proteomics-ad.md` — **P2, verified (PMC open access)**. PMID 43081202, DOI 10.1093/braincomms/fcag421. Brain Comms 2026. n=161 (CN=68, preclinical AD=10, MCI=40, dementia=43); Olink Explore HT ~5000 proteins; Braak-stage VBM atrophy regression; immune proteins at early Braak, synaptic proteins at late Braak; Keio University (Japan); R v4.4.3; FDR (BH); single-site cross-sectional.
- **D1** `02_PAPERS/2026/esteller-gauxax_2026_ptau217-nfl-longitudinal-cross-disease.md` — **P1, needs_full_text (Neurology paywalled)**. PMID 42970748, DOI 10.1212/WNL.0000000000218685. Neurology 2026-11-24. n=223; 36-month longitudinal; p-tau217 and NfL across AD/aSyn+/FTD/DLB/NNCI; AD+aSyn+ shows steepest p-tau217 increase.
- **D1** `02_PAPERS/2026/rao_2026_nt1-tau-cognitive-decline-adni.md` — **P2, needs_full_text (Neurology paywalled)**. PMID 42906069, DOI 10.1212/WNL.0000000000218564. Neurology 2026-11-24. n=755 ADNI; NT1 plasma biomarker predicts cognitive decline; Aβ-moderated; hippocampal atrophy mediation.
- **D1** `02_PAPERS/2026/zheng_2026_tdp43-phospho-independent-mab-ftld-als.md` — **P2, verified (PMC open access)**. PMID 42562773, DOI 10.1093/jnen/nlag085, PMC PMC13589412. JNEN 2026-12-01. n=68 PFPE autopsy (3 brain banks); MAb No. 9 phospho-independent vs pSer409/410; FTLD-TDP A/B/C, ALS-TDP, LATE-NC; paired within-case IHC comparison; Holm–Bonferroni; GraphPad Prism 10.2.2 + Python SciPy/statsmodels.
- **D2** `02_PAPERS/2026/miller_2026_swcnt-corona-structure-affinity-nir.md` — **P2, verified (PMC open access)**. PMID 43007793, DOI 10.1021/acsnano.6c15740, PMC PMC13758394. ACS Nano 2026-11-10. 25-SWCNT library (5 polymers × 5 QWDs); proteomics + NIR fluorescence; polymer/QWD orthogonal modulation; protein flexibility/solvent-exposure = dominant enrichment driver; design principles for CoPhMoRe sensors.
- **D3** `02_PAPERS/2026/xie_2026_human-brain-regulatory-atlas-multimodal.md` — **P1, needs_full_text (Cell paywalled)**. PMID 43020026, DOI 10.1016/j.cell.2026.08.012. Cell 2026-11-12. >750,000 nuclei; 160 cell types; 18 adult brain regions; joint transcriptome + H3K27ac + H3K27me3 + ATAC + methylation + 3D genome + spatial; >500,000 candidate regulatory elements; Polycomb ultra-long-range contacts; sequence-to-function model for disease variants. NYGC/UCSD/Salk.
- **D3** `02_PAPERS/2026/fu_2026_basal-ganglia-astrocyte-specialization.md` — **P2, needs_full_text (Cell paywalled)**. PMID 43020029, DOI 10.1016/j.cell.2026.09.041. Cell 2026-11-12. snRNA-seq + epigenomics + spatial; 3 astrocyte subgroups (striatal GM, extra-striatal GM, WM); LHX2 marks telencephalic astrocyte identity (NHP-conserved); deep learning enhancer-AAV subgroup targeting. Allen Institute/Salk.
- **D3** `02_PAPERS/2026/wang_2026_piano-multiomics-integration-generative.md` — **P2, needs_full_text (Cell Reports Methods paywalled)**. PMID 43020064, DOI 10.1016/j.crmeth.2026.101661. Cell Reports Methods 2026-11-12. PIANO (Probabilistic Inference Autoencoder Networks for multi-Omics); scales to 100M cells; 10× faster training; cross-species and scRNA-seq↔spatial integration; AD spatially resolved gene expression. Princeton/Allen.

### Candidates SKIPPED (one-line reason)
- Kurz 2026 (D1, n=63 exploratory AD plasma, negative/null CSF-plasma correlations, P3 — insufficient for ingest)
- Li 2026 (D1, n=52 DTI-based white matter biomarker, P3 — imaging method only, no molecular biology)
- López-Martos 2026 (D1, anosognosia focus, non-biomarker primary outcome — outside domain scope)
- Wang 2026 TDP-43 review (D1, review article — not primary research)
- Lee 2026 (D2, SWCNT Schottky transistor HIV-1 electrical detection, calf serum matrix — outside NIR/corona domain)
- TBI multi-omics review (D4, review only)
- LCN2-PDK glia review (D4, review only)
- Hippocampal PTE circuit review (D4, review only)
- Thyroid cancer spatial hit (D3, off-domain cancer biology)

### Notes / needs_full_text (revisit when access available)
- needs_full_text: esteller-gauxax_2026 (Neurology; obtain for sample sizes per disease group, assay platform, statistical model, data availability).
- needs_full_text: rao_2026 (Neurology; obtain for exact cognitive endpoints, NT1 assay platform, full mediation model, cohort subset details).
- needs_full_text: xie_2026 (Cell; obtain for data deposition accession, integration method, variant prediction performance metrics).
- needs_full_text: fu_2026 (Cell; obtain for astrocyte subgroup marker gene lists, AAV targeting validation details, donor n).
- needs_full_text: wang_2026 PIANO (Cell Reports Methods; obtain for benchmarking methods, code repository, AD dataset accession).

### Gaps to target next pass (2026-12-01 → 2027-01)
- **D1:** Retrieve full text for Esteller-Gauxax 2026 (p-tau217/NfL cross-disease longitudinal) and Rao 2026 (NT1 ADNI) via institution access. Retrieve full text for Oberstein 2026 (β-synuclein, Brain) and Mu 2026 (lecanemab proteomics, Lancet Neurology) from pass #2. Continue plasma tau368 validation follow-up (Kac 2026 gap).
- **D2:** D2 gap persists (2 consecutive monthly passes without new primary SWCNT biosensor papers in Nov-Dec 2026). Revisit medRxiv ALS SWCNT preprint for peer-reviewed publication. Check PIANO protocol for SWCNT spectral data integration.
- **D3:** Obtain full text for Xie, Fu, and Wang (PIANO) from pass #3. Evaluate PIANO vs Garfield/scVI for pipeline use; fetch full text for Zhou 2026 Garfield (PMC13481149, deferred from pass #2).
- **D4:** No primary D4 papers found in this window; consider expanding search to include cellular mechanobiology and organoid barrier models. Verify Bjørnholm 2026 and Trivedi 2026 data deposition.

---

## 2026-11-01 — Monthly pass #2 (mode: monthly, window: 2026-07-01 → 2026-11-01)
**Window:** 2026-07-01 to 2026-11-01 (publication date filter). **Added: 4 records.** Library total: 34 → **38**.
Per-domain (before → after): D1 9→11, D2 7→7 (no new records), D3 9→10, D4 9→10.

### Queries per domain
- **D1 Neurodeg/TBI/ALS/AD (PubMed):** "Alzheimer's disease biomarker plasma CSF serum longitudinal 2026[PDAT]" (94 hits) + "traumatic brain injury neurodegeneration tau TDP-43 microglia 2026[PDAT]" (62 hits) + "ALS FTD TDP-43 biomarker 2026[PDAT]" (supplementary). Triage: 15 candidates reviewed. Selected: Oberstein 2026 (β-synuclein serum AD, Brain, Oct 2026, PMID 42904923, P1); Mu 2026 (lecanemab plasma proteomics, Lancet Neurology, Sep 2026, PMID 42785333, P2); Bjørnholm 2026 (sc vascular+microglial atlas AD/CADASIL/TBI, Nat Comms, Jul 2026, PMID 42463666, P1 — spans D1+D4).
- **D2 SWCNT/biosensors:** "single-walled carbon nanotube SWCNT NIR fluorescence biosensor biofluid serum plasma 2026[PDAT]" (PubMed, 0 on-domain hits) + WebSearch ("SWCNT nanosensor biofluid biosensor 2026 ACS Nano Small Nanoscale"). No peer-reviewed on-domain SWCNT biosensor papers found in window. One medRxiv preprint for ALS SWCNT (medRxiv inaccessible — domain blocked). **D2 gap persists.**
- **D3 Transcriptomics/computational (PubMed):** "single-cell spatial transcriptomics integration multi-omics 2026[PDAT]" (broad query, 200+ hits) + targeted query for graph contrastive learning sc spatial. Selected: Zhou 2026 / Garfield (graph contrastive learning sc+spatial, Briefings Bioinformatics, Jul 2026, PMID 42608748, P2). Other hits: off-domain cancer/plant/general genomics → skipped.
- **D4 Mechanobiology/BBB/TBI (PubMed):** "traumatic brain injury blood-brain barrier vascular transcriptomics neuroinflammation 2026[PDAT]" + targeted queries. Bjørnholm 2026 identified in D1 triage covers D4 as well. Additional D4 candidates (TBI TMS review, pharmacological TBI papers) were pharmacological/review — skipped. Bjørnholm 2026 assigned to both D1 and D4. Net D4 addition: 1 record (Bjørnholm 2026).

### Records ADDED (path + priority + status)
- **D1+D4** `02_PAPERS/2026/bjornholm_2026_sc-vascular-microglial-atlas-ad-tbi-cadasil.md` — **P1, verified (PMC full text inspected)**. PMID 42463666, DOI 10.1038/s41467-026-75367-0, PMCID PMC13377223. Nat Comms 2026-07-16. sc+snRNA-seq >250,000 vascular+microglial cells across AD, CADASIL, TBI mouse models; brain vasculature transcriptionally stable; microglia disease-specific; late TBI/AD microglial convergence; 2 novel vascular subtypes; Visium HD spatial validation.
- **D1** `02_PAPERS/2026/oberstein_2026_beta-synuclein-serum-ad-biomarker.md` — **P1, needs_full_text (Brain paywalled)**. PMID 42904923, DOI 10.1093/brain/awag361. Brain 2026-10-21. β-synuclein serum biomarker in AT-classified MCI/SCI (n=259); Cohen's d=0.69 in A+T+ AD; HR=1.40/SD for dementia conversion, independent of pTau181/Aβ42/40.
- **D1** `02_PAPERS/2026/mu_2026_lecanemab-plasma-biomarkers-ad-dynamics.md` — **P2, needs_full_text (Lancet Neurology paywalled)**. PMID 42785333, DOI 10.1016/S1474-4422(26)00284-X. Lancet Neurology 2026-09-24. 130 plasma proteins in 197 lecanemab + 1312 untreated + 458 Aβ- controls (Knight ADRC); 34 significant proteins; 4 trajectory types (normalising: pTau217/MAPT/GFAP; overcorrecting: Aβ; opposite: NPTXR/NRGN/TREM2; unchanged: NEFL/APOE).
- **D3** `02_PAPERS/2026/zhou_2026_garfield-sc-spatial-contrastive-learning.md` — **P2, partial (abstract/metadata; PMC13481149 available, not yet fetched)**. PMID 42608748, DOI 10.1093/bib/bbag432. Briefings Bioinformatics 2026-07-03. Garfield graph-contrastive learning framework for unified sc+spatial multi-omics integration and niche transfer; consistently outperforms SOTA on spatial niche identification; applied to mouse brain multimodal spatial data.

### Candidates SKIPPED (one-line reason)
- PMID 42112660 (Kasper 2026, Ann Neurol, ALS-AD co-pathology in autopsy cohort) — published May 11 2026, before search window.
- PMID 42342036 (Rasiah 2026) — published June 24 2026, before search window.
- PMID 41913445 (Barrett 2026, J Neurotrauma, IFN-β TBI chronic) — published March 30 2026, before search window.
- PMID 42731085 (Shen 2026, FASEB J, TBI PTM review) — review only, orient-level.
- PMID 42804839 (Xi 2026, J Psychiatr Res, MgSO4 TBI) — pharmacological TBI intervention, not mechanobiology primary.
- PMID 42804977 (Yang 2026, Neurotherapeutics, CGA TBI cGAS-STING) — pharmacological intervention, not mechanobiology primary.
- PMID 42906069 (Rao 2026, Neurology, NT1 ADNI longitudinal) — viable P2 but 4 records sufficient for this pass; defer to next pass.
- D3 general search hits (PMIDs 42401786, 42911458, others) — off-domain (cancer/dermatology/plant biology).
- González-Gallego 2025 (Nat Neurosci iPSC BBB, PMID 41398476) — published Dec 15 2025, before search window; carry to next pass.
- ALS SWCNT medRxiv preprint — medRxiv domain inaccessible in this session (DNS blocked); unreviewed; cannot verify.

### Notes / needs_full_text (revisit when access available)
- needs_full_text: oberstein_2026 (Brain paywalled; obtain to extract assay platform, exact covariate model, CI for HR, APOE stratification, survival curves).
- needs_full_text: mu_2026 (Lancet Neurology paywalled; obtain to extract full 34-protein list, trajectory model details, proteomics platform, cohort demographics, supplement tables).
- partial: zhou_2026 Garfield (PMC13481149 available; fetch to extract code URL, exact benchmark metrics, dataset accessions, scalability data).
- D2 gap persists: no new peer-reviewed SWCNT biosensor + biofluid papers in this 4-month window. Continue monitoring ACS Nano, Small, Nanoscale, Biosensors and Bioelectronics.

### Gaps to target next pass (2026-11-01 → 2027-01 or next monthly)
- **D1:** Retrieve full text for Oberstein 2026 (β-synuclein) and Mu 2026 (lecanemab proteomics). Evaluate Rao 2026 (NT1 ADNI longitudinal, PMID 42906069) as deferred P2 candidate. Plasma tau368 validation studies (follow-up to Kac 2026 gap noted in Monthly pass #1).
- **D2:** Persistent D2 gap: continue SWCNT biofluid sensor monitoring. Revisit medRxiv ALS SWCNT preprint when published in peer-reviewed venue.
- **D3:** Fetch PMC full text for Garfield (PMC13481149). Evaluate Garfield vs FGOT/SIMO for pipeline use. Cross-cohort harmonization benchmark (PRIME/GAMMI) remains thin.
- **D4:** Verify BBB confinement/migration assay linked to neural injury (gap from deepen pass #3). Check data deposition for Bjørnholm 2026 (no GEO accession identified in full text; pursue from article or authors). Confirm Trivedi 2026 transcriptomic data deposition.

---

## 2026-07-01 — Monthly pass #1 (mode: monthly, window: 2026-06-22 → 2026-07-01)
**Window:** 2026-06-22 to 2026-07-01 (publication date filter). **Added: 4 records.** Library total: 30 → **34**.
Per-domain (before → after): D1 8→9, D2 7→7 (no new records), D3 8→9, D4 7→9.

### Queries per domain
- **D1 Neurodeg/TBI/ALS/AD:** "neurodegeneration ALS TDP-43 tau biomarker single cell 2026" + "tauopathy FTLD biomarker CSF 2026" (PubMed, date-filtered). Top hits triage: TREM2 review (Mol Psychiatry, PMID 41792456) → review, skip; β2M aging brain (PMID 42082100) → review, skip; tauopathy drug status review → review, skip. Selected: Kac 2026 (PMID 42340485, Acta Neuropathol, published 2026-06-24) — p-tau/tau368 ratio for FTLD-tau vs FTLD-TDP discrimination; PMC full text retrieved and inspected.
- **D2 SWCNT/biosensors:** "single-walled carbon nanotube SWCNT NIR fluorescence biosensor biofluid serum plasma 2026" (PubMed, date-filtered) + WebSearch ("SWCNT single-walled carbon nanotube NIR fluorescence biosensor biofluid serum plasma 2026"). PubMed: off-domain CNT drug-delivery and materials-science papers only. WebSearch: SWCNT NIR-II high-throughput screening (bioRxiv) — 403 Forbidden on fetch; abstract suggests in vitro characterization, not biofluid sensing. No on-domain SWCNT biosensor primary papers confirmed in window. WebSearch second pass ("ACS Nano OR Small 2026 single-walled carbon nanotube optical sensor serum biomarker near-infrared June July 2026"): confirmed DNA-SWCNT ML paper (PMID 41498822, Nano Lett) published January 7 2026 — outside window → skip. **No D2 candidates found in window.**
- **D3 Transcriptomics:** "single-cell RNA-seq spatial transcriptomics multi-omics integration 2026" + "scRNA-seq splicing differential expression computational method 2026" (PubMed, date-filtered). Most hits off-domain (glioblastoma modeling, intervertebral disc, lymphoma). Selected: Ren 2026 (PMID 42374103, Sci Data, published 2026-06-27) — Stereo-seq unified multi-organ spatial atlas including brain, as D3 benchmark resource (P3).
- **D4 Mechanobiology:** "mechanobiology OR ECM stiffness OR neural injury OR blood-brain barrier OR force signaling OR confinement migration" (PubMed, date-filtered 2026-06-22 to 2026-07-01). Triage: macrophage ICH white matter repair (PMID 42381008, scRNA-seq, off-domain injury type) → skip; medicinal plants AD review → skip; BBB vascular gate neuroendocrine (PMID 42102817, Cell, May 2026) — outside window → confirm: published 2026-05-07 → skip; fenofibrate brain edema TBI → primarily pharmacological, not mechanobiology primary; astrocyte mechanobiology review (PMID 42206674, Glia, 2026-Jul) → viable D4 review (P3); dried platelet BBB repair TBI (PMID 41843452, Blood, 2026-06-25) → P2 primary study with Ang-1/Tie2 mechanism and cortical transcriptomics.

### Records ADDED (path + priority + status)
- **D1** `02_PAPERS/2026/kac_2026_tau368-ftld-tau-csf-biomarker.md` — **P1, verified (PMC full text inspected)**. PMID 42340485, DOI 10.1007/s00401-026-03042-1, PMCID PMC13294230. Acta Neuropathol 2026-06-24. p-tau181/tau368 and p-tau212/tau368 CSF ratios discriminate autopsy-confirmed FTLD-tau from FTLD-TDP; Penn INDD cohort n=176 + UCSD IHC sub-cohort n=16.
- **D3** `02_PAPERS/2026/ren_2026_stereo-seq-multiorgan-spatial-atlas.md` — P3, verified (abstract/metadata). PMID 42374103, DOI 10.1038/s41597-026-07752-9. Sci Data 2026-06-27. Unified Stereo-seq multi-organ dataset (10 mouse organs including brain, 23 sections, cell-bin + bin-50, cell type annotations + matched histology images).
- **D4** `02_PAPERS/2026/trivedi_2026_dried-platelet-bbb-repair-tbi.md` — P2, verified (abstract/metadata). PMID 41843452, DOI 10.1182/blood.2025031826. Blood 2026-06-25. Freeze-dried platelet biologic reduces ICH, restores BBB integrity, attenuates neuroinflammation in murine TBI via Ang-1/Tie2 pathway; includes cortical/hippocampal transcriptomics.
- **D4** `02_PAPERS/2026/strat_2026_astrocyte-mechanobiology-review.md` — P3, verified (abstract/metadata). PMID 42206674, DOI 10.1002/glia.70167. Glia 2026-07. Review synthesizing astrocyte mechanosensing elements (integrins, focal adhesions, junctional proteins, mechanosensitive channels) across development and disease (TBI, glaucoma, glioma).

### Candidates SKIPPED (one-line reason)
- TREM2 in neurodegeneration (PMID 41792456, Mol Psychiatry) — review, orient-only.
- β2M aging brain knowledge mapping (PMID 42082100) — review, orient-only.
- Tauopathy drug-status reviews and miRNA reviews — reviews, orient-only.
- Medicinal plants / phytochemicals for AD (PMID 42382677) — integrative review, off-domain evidence quality.
- BBB vascular gate neuroendocrine cancers (PMID 42102817, Cell, May 2026) — outside window (published 2026-05-07).
- Macrophage CTSS lipid metabolic reprogramming ICH (PMID 42381008) — scRNA-seq primary study but injury type is intracerebral hemorrhage (off-domain from TBI blast/mechanobiology focus); biological question is macrophage lipid handling, not neural mechanobiology or TBI blast.
- Fenofibrate brain edema TBI (identified in search) — pharmacological intervention, not mechanobiology primary; TBI model details not matching D4 calibration gap.
- Glioblastoma evolution modeling (PMID 42374477) — off-domain (cancer biology, not neurodegeneration/TBI).
- SWCNT-related papers identified: DNA-SWCNT ML (PMID 41498822, Nano Lett) — published January 2026, outside monthly window; no biofluid-compatible SWCNT biosensor papers in window.

### Notes / needs_full_text (revisit when access available)
- needs_full_text: trivedi_2026 (Blood paywalled; full text needed for: TBI model type, exact group sizes, transcriptomic platform, data deposition accession; check COI disclosure for Cellphire Therapeutics author).
- needs_full_text: strat_2026 (Glia paywalled; full text needed to extract mechanosensing pathways, signaling molecules, primary studies cited per mechanism).
- needs_full_text: ren_2026 (Scientific Data; verify data accession/repository, data-use terms, brain annotation quality vs. Allen Brain Atlas/BICCN).
- Kac 2026: supplementary tables not inspected (subgroup AUCs, PSP-inclusive analyses, full cohort demographics). Access via PMC supplementary files when needed.
- D2 gap persists: no new on-domain SWCNT biosensor papers in this window. Continue monitoring ACS Nano, Small, Nanoscale, Biosensors and Bioelectronics in next monthly pass.

### Gaps to target next pass (2026-07-01 → next monthly)
- **D1:** Plasma tau368 / plasma biomarker validation of the p-tau/tau368 ratio (author-stated future work in Kac 2026). FTD plasma biomarker and presymptomatic FTLD-tau cohort studies. Any mammalian calibrated shock-tube or blast TBI primary (still absent; only organoid + C. elegans models in library).
- **D2:** Persistent gap: no new biofluid-compatible SWCNT optical nanosensor papers in June window. Continue monitoring for in-vivo neural SWCNT nanosensor and corona-phase QC in biofluid matrices.
- **D3:** Cross-cohort harmonization benchmark still thin (PRIME/GAMMI deferred from deepen pass #3). Verify Ren 2026 data accessibility and evaluate brain tissue annotation quality for benchmarking use.
- **D4:** Confinement/migration assay linked to neural or glial injury readouts (gap from deepen pass #3 still open). Verify Trivedi 2026 transcriptomic data deposition for cross-comparison with organoid/blast TBI datasets.

---

## 2026-06-22 — Deepen pass #3 (mode: deepen, comprehensive)
**Window:** none (date-agnostic). **Added: 8 records.** Library total: 22 → **30**.
Per-domain (before → after): D1 6→8, D2 5→7, D3 6→8, D4 5→7.

### Queries per domain
- **D1 Neurodeg/TBI/ALS/AD:** "TDP-43 cryptic exon biomarker ALS FTD fluid CSF" / "cryptic exon TDP-43 detection assay" (→ Irwin HDGFL2); "blast traumatic brain injury chronic 2025" / "blast overpressure brain injury tau" (most hits clinical/military epi or reviews; selected the C. elegans calibrated shock-wave model).
- **D2 SWCNT/biosensors (PubMed indexes poorly → WebSearch + DOI/PMCID convert):** "SWCNT NIR sensor in vivo implantable biofluid" (→ Heller/Williams implant, Sci Adv 2018); "SWCNT dispersion surfactant corona reproducibility batch QC" (→ Ben Basat dispersion QC).
- **D3 Transcriptomics:** "spatial transcriptomics integration benchmark method single-cell alignment"; "single-cell data integration batch correction benchmark atlas" (→ SIMO, FGOT). Off-domain/biological-application hits (lung ARDS 41455968, etc.) skipped.
- **D4 Mechanobiology:** "confined migration nucleus mechanics DNA damage deformation" (→ Leclech microtopography nuclear deformation; Lammerding agarose confinement protocol).

### Records ADDED (path + priority + status)
- **D1** `02_PAPERS/2024/irwin_2024_cryptic-hdgfl2-tdp43-fluid-biomarker.md` — **P1, verified (PMC full text inspected)**. PMID 38278991, Nat Med 2024. Cryptic-HDGFL2 fluid biomarker of TDP-43 loss-of-function, presymptomatic ALS-FTD.
- **D1** `02_PAPERS/2025/tittelmeier_2025_celegans-shockwave-blast-mtbi.md` — P2, needs_full_text (bioRxiv preprint). PMID 41509442. Calibrated explosive shock-wave br-mTBI model in C. elegans (Tau/PTL-1).
- **D2** `02_PAPERS/2018/williams_2018_swcnt-optical-nanosensor-implant-ovarian.md` — P2, verified (abstract/metadata). PMID 29675469, Sci Adv 2018. First in vivo implantable SWCNT optical nanosensor (HE4).
- **D2** `02_PAPERS/2021/benbasat_2021_swcnt-dispersion-stability-qc.md` — P3, verified (abstract/metadata). PMID 34685058, Nanomaterials 2021. SWCNT dispersion/stability QC methods (materials scope; indirect biosensor transfer).
- **D3** `02_PAPERS/2025/yang_2025_simo-spatial-multiomics-integration.md` — P2, verified (abstract/metadata; PMC full text not yet inspected). PMID 39893194, Nat Commun 2025. SIMO spatial multi-omics integration.
- **D3** `02_PAPERS/2026/yang_2026_fgot-spatial-interpretable-integration.md` — P2, verified (abstract/metadata). PMID 41643671, Cell Systems 2026. FGOT interpretable sc/spatial integration + regulatory-link inference. (Distinct first-author Yang from SIMO.)
- **D4** `02_PAPERS/2025/leclech_2025_microtopography-nuclear-deformation.md` — P2, verified (abstract/metadata; PMC full text not yet inspected). PMID 39873289, Adv Sci 2025. Topography-driven 3D nuclear deformation + AFM.
- **D4** `02_PAPERS/2023/elpers_2023_agarose-confinement-nuclear-mechanobiology.md` — P2, verified (abstract/metadata). PMID 37459474, Curr Protoc 2023. Lammerding-lab agarose confinement protocol (directly adoptable).

### Candidates SKIPPED (one-line reason)
- PRIME (bioRxiv 42239079, atlas-level sc+ST integration) — strong but preprint; SIMO+FGOT (both published) preferred this pass; hold for next.
- GAMMI (41643?/42108634, Brief Bioinform mosaic integration), SpateCV (41162996 gene imputation) — viable D3 methods but redundant with SIMO/FGOT for this pass; defer.
- Lung ARDS multi-omics (41455968) — biological application, off the methods axis + off-domain tissue.
- Most "blast TBI 2025" hits (LIMBIC-CENC psychological/vestibular/community-reintegration epi: 41263138, 41206627, 41334709; reviews 41379430, 40996480) — clinical/epidemiology or reviews, not mechanistic primaries.
- Ferret UVB+CCI+hypobaria model (40510002, J Neurotrauma) — solid calibrated model but hypobaria/air-travel focus; Tittelmeier chosen as the calibrated-impulse primary. Reconsider next pass if a mammalian shock-tube primary is wanted.
- Kim 2023 (38505424) confined-migration review; "SWCNT for biosensing" Basu 2025 Small review; ACS Nano 4c13076 in-vivo-transducer review — reviews/orient-only.

### Notes / needs_full_text (revisit when access available)
- needs_full_text: tittelmeier_2025 (preprint — extract overpressure/impulse, group sizes).
- Verified-but-abstract-only (promote after full text): williams_2018, benbasat_2021, yang_2025 (SIMO, PMC available), yang_2026 (FGOT), leclech_2025 (PMC available).
- Irwin 2024: extract exact diagnostic-accuracy metrics (AUC/sens/spec) + any data accession from full text/Extended Data.
- **Gaps to target next pass:** D3 cross-cohort harmonization benchmark still thin (PRIME/GAMMI deferred); D2 in-vivo *neuro* nanosensor + corona-phase QC in biofluid (current QC paper is materials-scope); D1 a mammalian calibrated shock-tube primary (have invertebrate + organoid); D4 link confinement protocols to neural/glial injury readouts. The kidney foundation-model slot (li_2025) remains off-domain — consider archiving once a brain/neural foundation-model record is added.

---

## 2026-06-22 — Deepen pass #2 (mode: deepen)
**Window:** none (date-agnostic). **Added: 9 records.** Library total: 13 → **22**.
Per-domain (before → after): D1 4→6, D2 3→5, D3 3→6, D4 3→5.

### Queries per domain
- **D1 Neurodeg/TBI/ALS/AD:** "plasma tau-PET fluid biomarker ptau217 cohort"; "C9orf72 ALS FTD single-nucleus glial states cortex".
- **D2 SWCNT/biosensors:** "SWCNT NIR sensor ML EEM biofluid" (PubMed 0 hits → WebSearch); "carbon nanotube optical nanosensor serum ML corona phase"; WebSearch "SWCNT sensor array ML serum biomarker"; "ovarian cancer quantum-defect CNT serum ML".
- **D3 Transcriptomics:** "aberrant splicing outlier detection RNA-seq rare disease method"; "single-cell foundation model transcriptomics benchmark zero-shot"; "scRNA-seq integration benchmark batch effect".
- **D4 Mechanobiology:** "ECM stiffness remodeling reactive astrocyte hydrogel mechanotransduction" (PubMed over-specified → WebSearch); WebSearch "ECM stiffness neural injury astrocyte hydrogel 3D mechanobiology"; "compression injury astrocyte 3D hydrogel".

### Records ADDED (path + priority + status)
- **D1** `02_PAPERS/2025/warmenhoven_2025_ptau217-head-to-head-biofinder2.md` — P1, verified (abstract/metadata; full text not inspected). PMID 39468767.
- **D1** `02_PAPERS/2023/li_2023_c9orf72-snrna-snatac-als-ftd.md` — P1, verified (PMC full text inspected). PMID 37714849.
- **D2** `02_PAPERS/2022/kim_2022_swcnt-ovarian-cancer-serum-ml.md` — P1, verified (abstract/metadata). PMID 35301449.
- **D2** `02_PAPERS/2025/tian_2025_swcnt-nir-ml-virus-spectral-decoding.md` — P2, verified (abstract/metadata). PMID 40574605.
- **D3** `02_PAPERS/2026/aicher_2026_majiq-clin-splicing-outlier.md` — P2, needs_full_text. PMID 42267532.
- **D3** `02_PAPERS/2026/segers_2026_saser-aberrant-splicing-expression.md` — P2, needs_full_text. Published Genome Biology DOI 10.1186/s13059-026-03973-8 (canonical); preprint PMID 39464066 inspected.
- **D3** `02_PAPERS/2025/li_2025_nephrobase-cell-plus-foundation-model.md` — P3, needs_full_text (preprint). PMID 41256511.
- **D4** `02_PAPERS/2023/saleh_2023_ecm-stiffness-composition-astrocyte.md` — P2, verified (PMC full-text page inspected). PMID 37233366.
- **D4** `02_PAPERS/2025/wip_2025_compression-injury-astrocyte-3d-hydrogel.md` — P2, needs_full_text (bioRxiv 403; author list Unknown). DOI 10.1101/2025.06.20.660800.

### Candidates SKIPPED (one-line reason)
- Fernández Arias 2025 (Brain, p-tau217 memory, PMID 39879633) — strong D1 candidate but redundant with Warmenhoven for this pass; hold for next pass (would push D1 to 7).
- "Spectral Fingerprinting of Engineered Nanomaterials for Precision Biosensing" (ACS Nano 5c18348) — review/perspective, not primary; orient-only.
- Acharya 2024 (Adv Mater Technol) SWCNT optical biosensor review — review, not primary.
- Shtepliuk 2026 (Adv Intell Syst) electronic-nose ovarian cancer — not SWCNT/optical; off the spectral-phenotyping axis.
- General scRNA-seq integration benchmark hits (PMIDs 31948481, 34949812, 39703500, etc.) — zappia_2025 already covers feature-selection-for-integration; defer cross-cohort harmonization to a dedicated next-pass query.

### Notes / needs_full_text (revisit when access available)
- needs_full_text: aicher_2026, segers_2026, li_2025 (preprint), wip_2025 (bioRxiv 403 + author list Unknown).
- Verified-but-abstract-only (promote after full text): warmenhoven_2025, kim_2022, tian_2025.
- Carried over from seed: braun_2021, carvalho_2023, yoon_2025.
- Data accessions unconfirmed for li_2023 and warmenhoven_2025 (verify GEO / BioFINDER terms before reuse).
- **Gaps to target next pass:** D3 cross-cohort harmonization + spatial integration still thin (foundation-model slot is off-domain kidney). D2 dispersion/corona QC + in-vivo nanosensor still unrepresented. D4 blast/impulse calibration (have organoid blast sirtori_2025 + compression wip_2025; want a calibrated shock-tube/impulse primary) and confinement migration unrepresented.

---

## 2026-06-22 — Seed build (mode: deepen)
**Window:** none (initial build). **Added: 12 records** + 1 pre-existing (Ruf 2026) = 13 total.

By domain (3 each):
- **Neurodegeneration/TBI/ALS/AD:** leng_2021 (P1), castanho_2025 (P2), sirtori_2025 (P1).
- **SWCNT/biosensors:** cho_2021 (P1), lee_2025 (P2), yoon_2025 (P2, needs_full_text).
- **Transcriptomics/single-cell/computational:** bendall_2019 (P1), prieto-leon_2025 (P1), zappia_2025 (P2).
- **Mechanobiology/ECM/barriers:** braun_2021 (P2, needs_full_text), chen_2025 (P2), carvalho_2023 (P3, needs_full_text).

**needs_full_text (revisit when access available):** braun_2021, carvalho_2023, yoon_2025.
**Notes:** 6/13 independently re-verified against PubMed — all real. Next pass: deepen to ~6/domain,
then switch to monthly date-filtered runs.
