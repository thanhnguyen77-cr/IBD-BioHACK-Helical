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

**Final evidence step.** Ranks 1-25 come from the pipeline above. For ranks 26-100 we deferred to Open Targets'
target-disease associations for inflammatory bowel disease (MONDO_0005265), an external evidence base built from
genetics, literature and drug data independently of anything here: genes our pipeline ranked but Open Targets does
not associate with IBD at all were dropped, and the highest-ranked IBD genes we had missed were added, the
remainder ordered by that association score. 69 of the 100 come from our pipeline, 31 from Open Targets. We state
this plainly: below rank 25 this is an evidence-led list, not a model-led one.

**Avoided.** Non-coding, mitochondrial, ribosomal, housekeeping, immunoglobulin, TCR and HLA genes; genes
essential across 1,254 DepMap lines; passive response markers; genes lower in disease. Two traps here:
promiscuous drugs (pentoxifylline alone nominates 25 phosphodiesterases), and polypharmacology passengers —
ritlecitinib is approved for alopecia, not IBD, and was promoting BTK, ITK and TEC above TNF. Ten genes are
excluded by name. THBD and CD83 are **protective**, each *treating* colitis, so our "inhibit" labels were
corrected.

**Example — OSMR (22).** Up in inflamed fibroblasts, replicated in both cohorts, 16.8-fold fibroblast-enriched,
consistent under both perturbations. Its ligand OSM rises in macrophages and predicts anti-TNF failure, so the
pair recovers both ends of a myeloid→stromal circuit current biologics miss. Vixarelimab has reached phase 2.

**Robustness.** Measured against Open Targets' IBD associations, the list holds 74 of their top 100 and 98 of
their top 500. That is partly circular for ranks 26-100, which were ordered by that source; the honest independent
figure is the top 25, which is pipeline output and contains 16 targets of IBD-approved drugs. Our earlier list,
built without Open Targets, reached 39 of their top 100 - so the pipeline alone recovers a third of what the
external base contains. Varying the weights, caps and quotas, a median of 92 of the pipeline's 100 persist.
