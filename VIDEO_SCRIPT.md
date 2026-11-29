# 3-minute demo video — script

~450 words at a normal speaking pace. Timings are cumulative. Screen cue in *italics*; say the rest.

---

**0:00–0:20 — What we did**

*Open on `SUBMISSION_top100.csv`, top 15 visible.*

"We were asked for the hundred IBD targets pharma would bet on next. Our first submission ranked genes by how
strongly they changed in inflamed tissue — and that's the baseline the brief tells you to beat. So we rebuilt it
around evidence, and used the foundation models for what they're actually good at."

**0:20–1:00 — Data**

*Switch to a terminal or a slide showing: 343 donors → pseudobulk → two-cohort replication.*

"The atlas has three hundred thousand cells, but only three hundred and forty-three donors, and each donor gave
one biopsy. So we tested per donor, not per cell — three hundred thousand cells are not three hundred thousand
independent samples. Every hit then had to replicate across the atlas's two separate donor cohorts, and we scored
how specific each gene is against the other fifty cell types."

**1:00–1:40 — Model**

*Slide: KO in inflamed ↔ OE in healthy, with the control bars.*

"On Helical we ran each gene two ways: knocked out in inflamed cells, and overexpressed in healthy cells. A gene
only gets credit if both opposite perturbations agree. We planted controls to check that — genes that are up in
disease but are known passive markers. On a one-direction readout, those decoys beat our real candidates. That's
why the paired design matters: one direction measures association, not causation."

**1:40–2:20 — Ranking, and the bug that mattered**

*Slide or terminal: tier 0 list, TNF/IL23A/IL12B at the top.*

"Places in the top hundred come from reserved slots for clinical-stage targets plus a blended score. The evidence
tier then sets the order. Defining that top tier is where we found our biggest error. We'd keyed it on whether a
drug was approved — but approved anywhere, for anything. Ritlecitinib is approved for alopecia, and it was
pushing its off-targets above TNF. So we re-derived the tier from FDA and EMA indication text, and required the
drug's mechanism to name the protein, not its family. TNF, IL-23 and IL-12 now sit at one, two and three."

**2:20–2:45 — Example**

*Slide: OSM in macrophages → OSMR on fibroblasts.*

"Our example is OSMR, at twenty-two. Up in inflamed fibroblasts, replicated in both cohorts, seventeen-fold
fibroblast-enriched, and consistent under both perturbations. Its ligand OSM rises in macrophages and predicts
anti-TNF failure — so the pair recovers both ends of a circuit current biologics miss."

**2:45–3:00 — What we'd want you to check**

*Back to the repo README.*

"Two things we'll say plainly. Rebuild the list with every hand-written input switched off and ninety of the
hundred genes don't move. And when we fit the weights on held-out evidence, tractability beat our own single-cell
data — we report that rather than hide it. Everything's in the repo."

---

## Screens worth having open

1. `SUBMISSION_top100.csv` — top 15 rows
2. One slide: 343 donors → pseudobulk → two-cohort replication
3. One slide: paired KO/OE design with the decoy-control result
4. Terminal showing the tier-0 line from `43_rank_v8.py`, listing the 21 approved-IBD targets
5. `README.md` — the ablation section

## If you are short on time

Cut 1:00–1:40 to two sentences ("we ran each gene knocked out and overexpressed, and only counted it when both
agreed — our planted decoy controls proved a one-way score isn't enough") and give the extra twenty seconds to
the tier-0 story at 1:40, which is the strongest thing in the submission.
