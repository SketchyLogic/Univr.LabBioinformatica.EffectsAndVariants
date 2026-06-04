---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Source map — Effect_Variants_Lab_BionfoII_2022.pdf

**Summary**: Birdseye crosswalk for Alejandro Giorgetti's 19-slide Bioinformatics II deck, *Predicting the Effects of Amino Acid Substitutions on Protein Function*. The deck motivates variant-effect prediction, surveys six tools and the sequence/structure/annotation strategies, covers homology and functional subfamilies, and ends with two disease case studies (POLR3A, BMP6) and a Calmodulin lab. It seeded the entire `EffectAndVariants` module (first ingest of this vault).

## Coverage table

| Raw span | Topic | Wiki targets | `PATH__` |
|----------|-------|--------------|----------|
| p. 1 | Title (Giorgetti) | [[predicting-effects-of-aas]] | — |
| p. 2 | Aims: nsSNPs, ~25–30% damaging | [[nonsynonymous SNP]], [[amino acid substitution]] | `Bioinformatics/VariantEffects` |
| p. 3 | Intro: missense, OMIM/HGMD, nsSNP counts | [[nonsynonymous SNP]], [[synonymous vs nonsynonymous variant]], [[OMIM and HGMD]] | `Bioinformatics/VariantEffects` |
| p. 4 | Why feasible: conserved (1a) + buried (1b) | [[disease vs benign mutation profiles]], [[evolutionary conservation]], [[solvent accessibility]] | `Bioinformatics/VariantEffects`, `Bioinformatics/SequenceAnalysis`, `Bioinformatics/StructuralBiology` |
| p. 5 | Input flowchart: structure/sequence/annotation | [[AAS prediction methods]] | `Bioinformatics/VariantEffects` |
| p. 6 | Methods table (6 tools) | [[aas-prediction-methods]], [[SIFT]], [[PolyPhen]], [[SNPs3D]], [[PANTHER PSEC]], [[PMUT]], [[TopoSNP]], [[prediction performance metrics]] | `Bioinformatics/VariantEffects`, `Bioinformatics/Validation` |
| p. 7 | Homology: orthologues/paralogues | [[orthologues vs paralogues]] | `Bioinformatics/SequenceAnalysis` |
| pp. 8–9 | Functional subfamilies + entropy | [[functional subfamilies]], [[Shannon entropy (conservation)]] | `Bioinformatics/SequenceAnalysis` |
| p. 10 | Full prediction flowchart | [[AAS prediction methods]], [[predicting-effects-of-aas]] | `Bioinformatics/VariantEffects` |
| p. 11 | Lab: UniProt Calmodulin | [[exercise-calmodulin-uniprot]], [[calmodulin]] | `Bioinformatics/PrecisionMedicine`, `Bioinformatics/StructuralBiology` |
| p. 12 | Lab: structure (ConSurf) + sequence (SIFT/PolyPhen/PANTHER) assessment | [[exercise-calmodulin-pymol-structure]], [[exercise-calmodulin-mutation-assessment]], [[ConSurf]], [[EF-hand motif]] | `Bioinformatics/StructuralBiology`, `Bioinformatics/VariantEffects` |
| pp. 13–16 | Case: POLR3A spastic ataxia (gene, structure, variant table, models) | [[POLR3A spastic ataxia]], [[conservation scores (CADD GERP PhastCons)]] | `Bioinformatics/PrecisionMedicine`, `Bioinformatics/VariantEffects` |
| p. 17 | Case: BMP6 iron overload | [[BMP6 iron overload]] | `Bioinformatics/PrecisionMedicine` |
| pp. 18–19 | Summary points & future directions | [[predicting-effects-of-aas]] | `Bioinformatics/VariantEffects` |

## Figures embedded
- p. 4 — conservation/accessibility plots (Vitkup et al. 2003, Fig. 5) → [[disease vs benign mutation profiles]], [[evolutionary conservation]], [[solvent accessibility]]
- pp. 5,10 — prediction flowchart → [[AAS prediction methods]]
- p. 7 — orthologue/paralogue tree → [[orthologues vs paralogues]]
- pp. 8–9 — entropy + functional-site mapping → [[functional subfamilies]], [[Shannon entropy (conservation)]]
- pp. 14,16 — POLR3A structure + WT/mut models → [[POLR3A spastic ataxia]]
- p. 17 — BMP6 monomer + mutation panels → [[BMP6 iron overload]]

## Gaps / not-yet-ingested
- The deck's **methods table** lists exact FN/FP/coverage numbers per tool; these are summarised on [[aas-prediction-methods]] but not exhaustively transcribed per tool.
- The **full POLR3A variant table** (slide 15, ~30 rows of cDNA/exon/score data) is represented by example rows in [[POLR3A spastic ataxia]], not transcribed in full.
- **Gain-of-function** prediction (mentioned for PANTHER) is noted but not given its own entry — candidate for a future split if it recurs.
- No `raw/graphics/` folder exists for this source; all figures are referenced as PDF-page embeds.
