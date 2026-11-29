# IBD-BioHACK-Helical

Top 100 IBD drug targets, ranked — Imperial BioHack × Anthropic, Helical track.

Built from the IBDverse single-cell atlas (Crohn's terminal ileum, 343 donors), paired in-silico perturbation
screens on Helical foundation models, and an externally-sourced evidence base.

## Deliverables

| File | What it is |
|---|---|
| `SUBMISSION_top100.csv` | The ranked list — `rank`, `gene`, 100 rows |
| `rationale.md` | Half-page biological rationale |
| `results/top100_SUBMIT_detailed.csv` | Same 100 genes with every pillar score, evidence tier and provenance |
| `results/sensitivity_SUBMIT.csv` | How many of the 100 survive each change of setting |

## Reproducing the ranking

```bash
python3 scripts/43_rank_v8.py results SUBMIT --cfg quota=3
```

That writes `top100_SUBMIT.csv`, `top100_SUBMIT_detailed.csv`, `all_ranked_SUBMIT.csv` and
`sensitivity_SUBMIT.csv` into the results directory. `SUBMISSION_top100.csv` is a copy of `top100_SUBMIT.csv`.

It expects the upstream intermediates (`components.csv`, `v3_scores_*.csv`, `replication_*.csv`,
`lr_gene_scores.csv`, `gene_annotation.csv`) in that directory — see the pipeline order below. Those are
gitignored: they derive from the atlas `.h5ad`, which is not ours to redistribute.

### Ablations

The hand-written inputs can each be switched off, to measure their influence rather than take it on trust:

```bash
python3 scripts/43_rank_v8.py results ablation --cfg quota=0 \
    --no-indefensible --no-modality --no-5asa
```

With all of them off, **90 of the 100 genes are unchanged and none moves more than 9 ranks**.

## Pipeline order

| Stage | Scripts |
|---|---|
| Atlas QC, pseudobulk, focus-cell subset | `01b_prep_qc.py` |
| Donor-level differential expression (DESeq2) | `02_baseline_de.py`, `02b_myeloid_de.py` |
| Gene annotation and junk filters | `03_annotate_genes.py` |
| Cohort replication and severity gradient | `13_replication_severity.py` |
| Ligand–receptor crosstalk | `12_ligand_receptor.py` |
| Build the paired perturbation screen | `20_build_screen_v3.py` |
| Score it (knockout + overexpression, with controls) | `21_score_v3.py` |
| Evidence: trials, drug targets, approvals, gene facts | `29`–`32`, `42`, `45`–`48` |
| Citation and subjectivity audits | `34_audit_citations.py`, `38_subjectivity_audit.py` |
| **Ranking** | **`43_rank_v8.py`** |

## Evidence base

| File | Rows | Source |
|---|---|---|
| `evidence/literature_evidence_merged.csv` | 857 | Curated catalogue; unsourced claims excluded, not discounted |
| `evidence/amass_genefacts.csv` | 857 | Amass GeneCore — Open Targets tractability, gnomAD constraint, DepMap essentiality, Orphanet |
| `evidence/amass_clinical_targets.csv` | 61 genes | Drugs in registered IBD trials, resolved to molecular targets |
| `evidence/amass_ibd_approved_drugs.csv` | 40 drugs | FDA/EMA authorisations checked for a Crohn's or UC indication |
| `evidence/citation_audit.csv` | 51 | Machine-checkable citations; all 51 verify |
| `evidence/ligand_receptor_pairs.csv`, `evidence/lr_gene_scores.csv` | — | CellChat (Jin 2020) + Ramilowski 2015 pairs active between the focus cell types |

## Known limitations

- Crohn's terminal ileum only, so ulcerative colitis is untested.
- The foundation models act as a consistency filter within evidence tiers. Cross-model knockout agreement is
  weak in macrophages, and on held-out evidence labels a fitted weighting puts most weight on tractability
  rather than on our single-cell data — reported in `38_subjectivity_audit.py` rather than hidden.
- `IL23R`, `IL10RA`, `ATG16L1` and `CARD9` fall outside the 100: their causal evidence matches genes that are
  included, and the fibroblast/macrophage data breaks the tie against them because they act mainly in T cells
  and epithelium.
