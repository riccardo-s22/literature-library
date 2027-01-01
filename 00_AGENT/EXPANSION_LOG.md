# Corpus Expansion Log

Chronological record of each corpus-expansion pass. The most recent run's date sets the `date_from`
window for the next monthly pass. Newest entries at the top. Maintained by the `expand-corpus` skill.

---

## 2027-01-01 — Monthly pass #3 (mode: monthly, window: 2026-11-01 → 2027-01-01)
**Window:** 2026-11-01 to 2027-01-01 (PubMed publication-date filter). **Added: 8 records.** Library total: 38 → **46**.
Per-domain (before → after): D1 11→14, D2 7→10, D3 10→11, D4 10→11.

### Queries per domain (PubMed, pdat 2026/11/01–2027/01/01, sorted by pub_date)
- **D1:** "Alzheimer's disease plasma biomarker cohort" (108 hits); "TDP-43 ALS FTD biomarker OR pathology" (broad, off-target translation); "TDP-43[Title] AND (ALS OR FTD OR cryptic OR biomarker)" (26 hits); "traumatic brain injury blast tau neurodegeneration" (0 hits); "traumatic brain injury[Title] AND (tau OR microglia OR transcriptom* OR blast)" (68 hits).
- **D2:** "single-walled carbon nanotube fluorescence sensor" (7 hits; first on-domain peer-reviewed yield since Jan 2026). WebSearch not used (PubMed yield sufficient; bioRxiv/medRxiv hosts blocked in this environment).
- **D3:** "spatial transcriptomics single-cell integration method benchmark" (9 hits; most off-domain).
- **D4:** "mechanobiology extracellular matrix stiffness astrocyte OR microglia OR neuron" (8129, too broad); "blood-brain barrier mechanical injury force" (1); "blood-brain barrier[Title] AND (shear OR stiffness OR mechanical OR injury OR organoid)" (69); "(mechanotransduction OR Piezo1 OR confinement OR stiffness) AND (brain OR neural OR glia OR astrocyte)" (395). Titles of ~75 hits screened; most pharmacological/off-domain.
- Environment notes: NCBI eutils blocked by proxy; only PubMed MCP tools used. PubMed pub_date for some records is a future issue date (2027); e-pub dates were not retrievable.

### Records ADDED (path + priority + status)
- **D1** `02_PAPERS/2026/vanzuiden_2026_tdp43-gof-missplicing-app-ad-als-ftd.md` — **P1, needs_full_text (Nature; abstract only)**. PMID 43199574, DOI 10.1038/s41586-026-11394-7. 2026-12-16. TDP-43 gain-of-function/splicing-factor sequestration; APP isoforms; challenges LOF-only framing (tension with irwin_2024 preserved).
- **D1** `02_PAPERS/2026/kanagawa_2026_tdp43-splicing-score-als-spinal-cord.md` — P2, needs_full_text (abstract only). PMID 43166555, DOI 10.1016/j.nbd.2026.107703. 2026-12-10. Composite TDP-43 LOF splicing score in ALS spinal cord.
- **D1** `02_PAPERS/2026/schindler_2026_precivityad2-blood-test-amyloid-validation.md` — P2, partial (PMC main text inspected; supplement not). PMID 43245225, DOI 10.1001/jamaneurol.2026.4884, PMC13918298. 2026-12-28. n=2950 primary + n=395 replication; PPV 94.3% / NPV 92.0%.
- **D2** `02_PAPERS/2026/miller_2026_swcnt-protein-corona-structure-affinity-plasma.md` — **P1, partial (PMC full text inspected; SI not)**. PMID 43007793, DOI 10.1021/acsnano.6c15740, PMC13758394. 2026-11-10. 25-construct SWCNT library; corona proteomics vs fluorescence partly decoupled.
- **D2** `02_PAPERS/2026/pinals_2026_swcnt-corona-selectivity-coating-chirality.md` — P2, needs_full_text (abstract only). PMID 43124282, DOI 10.1021/acsnano.6c13049. 2026-12-08.
- **D2** `02_PAPERS/2026/porter_2026_swcnt-protein-complex-h2o2-response-modulation.md` — P2, needs_full_text (abstract only). PMID 43046660, DOI 10.1021/acssensors.6c02824. 2026-12-25. Protein adsorption inverts/attenuates sensor response (interference/negative evidence).
- **D3** `02_PAPERS/2026/wu_2026_prime-atlas-scale-sc-spatial-integration.md` — P2, partial (PMC full text keyword-sliced; SI not). PMID 43218273, DOI 10.1002/advs.79097, PMC13889693. 2026-12-20. Code: github.com/wan-mlab/PRIME. Resolves the PRIME item deferred in deepen pass #3 (preprint-to-paper identity not verified).
- **D4** `02_PAPERS/2027/tang_2027_micropatterned-hydrogel-brain-organoid-yap1.md` — P3, needs_full_text (abstract only). PMID 43025250, DOI 10.1016/j.biomaterials.2026.124758. Filed under 2027 per PubMed issue year (online date unknown).

### Candidates SKIPPED (one-line reason)
- PMID 43139831 (Gao 2026, Nat Neurosci, TDP-43–translation interaction mouse model) — viable P2 D1 mechanism paper; deferred, 3 D1 records sufficient this pass.
- PMID 43235016 (Nature News & Views on TDP-43) — commentary; PMIDs 43132196, 42892517, 43199302 (TDP-43 reviews) — reviews, orient-only.
- PMID 43219154 (TDP-43 yeast STI1) and 43257381 (JoVE TDP-43 NMJ organoid protocol) — yeast model / video protocol, lower decision relevance; JoVE protocol may merit a later look.
- PMID 43161255 (ARPP21 ALS variant, 2 patients) — case-level, low priority.
- PMIDs 43145980 (Yoon 2026, SWCNT photonic nose, Adv Mater) — gas/odor sensing, not biofluid; 43068896 (single-cell aging nanosensor index, Adv Sci) — cell-therapy context, off biofluid axis, reconsider; 43062353 (SWCNT corona intracellular fate) — cell-uptake focus; 43029859 (CNT biosensor review, Sensors) — review, orient-only.
- PMIDs 43245859, 43197978, 43110821, 43260951, 43255791, 43258331 (AD plasma biomarker studies) — lower marginal value vs Schindler; 43197978 (Neurology, MS plasma biomarkers vs neuropathology) is a strong deferred candidate (issue date Feb 2027).
- PMID 42849771 (hippocampal microglia scRNA atlas in TBI, Brain Res) — re-analysis of public scRNA-seq; P2/P3 candidate deferred; PMIDs 43078335, 43067480 (TBI tau/STAU1, multimodal imaging) — not evaluated in depth.
- TBI pharmacology/therapeutic papers (43263371, 43250352, 43063935, 43062000, 42982400, 43057416) and reviews (43115063, 43255809, 42849602) — pharmacological/review.
- PMID 43257819 (SPIC, PLoS Comput Biol) — scRNA→spatial reconstruction, no neural focus; PMID 42995872 (BiNVaST) — bioRxiv preprint; remaining D3 hits cancer/plant/cardiovascular review — off-domain.
- PMID 42679748 (Piezo1/2 in neurological disorders, Curr Opin Pharmacol) — review, orient-only.
- D4 BBB hits (43104993, 43181129, 42977242, 43262589, others) — ICH/burn/arsenic/radiation/pharmacology, off mechanobiology axis; 42741836 (noninvasive BBB imaging in aging cohorts) — imaging, not force/injury; 42972467 (MR elastography) — imaging method, off-domain.

### Notes / needs_full_text (revisit when access available)
- needs_full_text: vanzuiden_2026 (Nature; P1 — obtain cohorts, splicing pipeline, data accessions), kanagawa_2026, pinals_2026, porter_2026, tang_2027.
- partial: schindler_2026 (supplement/COI/data-sharing not retrieved), miller_2026 (SI and proteomics deposition not retrieved), wu_2026 (SI; abstract vs text hematopoiesis dataset descriptions differ — unresolved).
- Carry-over from pass #2 still open: oberstein_2026, mu_2026, zhou_2026 full text.

### Gaps to target next pass (2027-01-01 → next monthly)
- **D1:** Full text for vanzuiden_2026; Gao 2026 (Nat Neurosci TDP-43 translation); Neurology MS plasma biomarkers vs neuropathology (PMID 43197978) once in window; a mammalian calibrated blast/shock-tube primary remains absent (PubMed blast query returned 0).
- **D2:** Follow the new corona-proteomics thread (donor-level or disease-cohort plasma/CSF SWCNT studies; drift/batch robustness); check ACS Nano/ACS Sensors/Adv Mater for biofluid-ML SWCNT studies.
- **D3:** Cross-cohort harmonization benchmark that is independent of the method authors; brain-specific sc+ST integration validation.
- **D4:** Still thin — target confinement/migration linked to neural/glial injury, barrier (BBB/blood-nerve) models under mechanical load, and ECM-stiffness-dependent glial state with quantitative calibration.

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
