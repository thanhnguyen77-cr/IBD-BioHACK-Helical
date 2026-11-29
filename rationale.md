# Biological rationale

**Data.** IBDverse Crohn's ileum atlas, 343 donors (so ulcerative colitis is untested). Each donor gave one
biopsy, so expression was tested **per donor** — pseudobulk DESeq2, adjusted for sex and cohort — not per cell:
300,000 cells are not 300,000 independent samples. Low-quality and off-lineage cells were dropped (73% kept),
every hit had to replicate across the atlas's two donor cohorts, and we added specificity against the other 50
cell types and ligand–receptor pairs active between fibroblasts and macrophages.

**Model.** Each gene was knocked out in inflamed cells **and** overexpressed in healthy cells on Helical
(Geneformer, scGPT), and credited only where both opposite perturbations agreed. Planted controls forced that
design: genes strongly up in disease but known to be passive markers beat our real candidates on a
single-direction readout, so a one-way score measures association, not causation. On the paired filter the
models trend positive in fibroblasts (91% of genes passing it are established targets, against a 79% base rate,
Fisher p=0.18 — not significant) and fall *below* base rate in macrophages, so macrophage credit is halved. That
comparison is also circular: "established" comes from our own catalogue. Genes the screen missed take the median
of those it covered — *not measured* is not *measured and negative*.

**Ranking.** Places in the 100 come from **reserved slots for clinical-stage targets plus a blended score**
(causal evidence 52%, model consistency 25%, single-cell data 15%, tractability 8%). The evidence tier then sets
the order: drug approved **for IBD** (FDA/EMA indication, the drug's mechanism naming that *protein*, not its
family) → phase 3 → phase 2 → monogenic → GWAS locus that is also a Mendelian disease gene → GWAS → other
clinical → experimental. Tier 0 is ordered by how many approved IBD agents name the target, prodrugs counted
once — four anti-TNFs put TNF first. It is also why OSM sits at 95 while OSMR is our example at 22: OSMR has a
phase-2 drug, OSM has no trial record of its own and falls to the clinical tier.

**One declared addition.** Six genes — **IL23R, ATG16L1, CARD9, IL10, IL10RA, RIPK2** — are included by
declaration, not derivation. All six pass every filter, but they act mainly in T cells and epithelium, so our
fibroblast and macrophage data breaks ties against them and they ranked 115th to 284th. They displaced the
lowest-scoring genes that sat in no IBD biology area and were not clinical-stage. We state this rather than
present it as a result: without the declaration, none of the six is in the list.

**Avoided.** Non-coding, mitochondrial, ribosomal, housekeeping, immunoglobulin, TCR and HLA genes; genes
essential across 1,254 DepMap lines; passive response markers; genes lower in disease. Two traps here:
promiscuous drugs (pentoxifylline alone nominates 25 phosphodiesterases), and polypharmacology passengers —
ritlecitinib is approved for alopecia, not IBD, and was promoting BTK, ITK and TEC above TNF. Ten genes are
excluded by name. THBD and CD83 are **protective**, each *treating* colitis, so our "inhibit" labels were
corrected.

**Example — OSMR (22).** Up in inflamed fibroblasts, replicated in both cohorts, 16.8-fold fibroblast-enriched,
consistent under both perturbations. Its ligand OSM rises in macrophages and predicts anti-TNF failure, so the
pair recovers both ends of a myeloid→stromal circuit current biologics miss. Vixarelimab has reached phase 2.

**Robustness.** With every hand-written input removed — the exclusion list, direction labels, pathway floor and
the six declared genes — **88 of 100 are unchanged** and none moves more than 9 ranks. Varying the weights, caps
and quotas, a median of 90 persist. The list shares **10 genes with a pure differential-expression top 100** —
the baseline this must beat.
