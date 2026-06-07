---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Operation log

Append-only record of changes to this wiki.

## 2026-06-06 — New glossary entry: homologue

Added [[homologue]] (TYPE Concept/Definition, PATH SequenceAnalysis, EXAM_PREP) — the parent concept behind [[orthologues vs paralogues]]: sequences sharing a common ancestor, the basis of a meaningful alignment. Slim by design; flags the classic misconception that homology is a *percentage* (it's binary — the number is % identity) and the twilight-zone cool fact. Linked from [[orthologues vs paralogues]] (now a wiki-link) and `index.md` under "Homology".

## 2026-06-04 — New glossary entry: disease vs benign mutation profiles

Added [[disease vs benign mutation profiles]] (TYPE Concept/Argument, PATH VariantEffects, EXAM_PREP) — a dedicated read of the slide-4 graphs (Figure 1a/b). Explains the y-axis (relative mutation probability = enrichment, not counts), the two x-axes (conservation/relative entropy and solvent accessibility), the three curves (disease ↑, non-syn benign ↓ with crossover, synonymous benign flat as the null control), and why the separation proves prediction is feasible. Identified the figure's true origin as **Vitkup, Sander & Church (2003), *Genome Biology*, Fig. 5** (the deck relabels it Figure 1). Cross-linked from [[evolutionary conservation]], [[solvent accessibility]], the source map, and `index.md`.

## 2026-06-04 — New glossary entry: buried-AAS impacts

Added [[Possible impacts of a buried AAS]] (TYPE Concept/Argument, PATH StructuralBiology, EXAM_PREP) spelling out the three destabilising mechanisms of a substitution at a buried residue (size/steric, buried charge, lost hydrophobicity) and the folding-destabilisation → loss-of-function chain. Grew out of a Q&A on why buried positions are intolerant; complements [[solvent accessibility]] (which states *that* burial is dangerous, not *how*). Linked from `index.md` under "Why prediction works".

## 2026-06-03 — Ingest `Effect_Variants_Lab_BionfoII_2022.pdf` (first ingest)

Bootstrapped the wiki and ingested Alejandro Giorgetti's 19-slide deck *Predicting the Effects of Amino Acid Substitutions on Protein Function*. Created the `EffectAndVariants` module.

**Scaffolding**: `wiki/index.md`, `wiki/study_path.md`, `wiki/log.md`.

**Pages (3)**: [[EffectAndVariants]] (module hub), [[predicting-effects-of-aas]] (source summary), [[aas-prediction-methods]] (tool comparison).

**Glossary (27)**:
- Variants/disease: [[nonsynonymous SNP]], [[synonymous vs nonsynonymous variant]], [[amino acid substitution]], [[Mendelian vs complex disease]], [[purifying selection]], [[OMIM and HGMD]].
- Why prediction works: [[evolutionary conservation]], [[solvent accessibility]], [[Shannon entropy (conservation)]] (MATH_UNRAVELING).
- Methods & inputs: [[AAS prediction methods]], [[multiple sequence alignment]], [[position-specific scoring matrix]], [[prediction performance metrics]], [[SIFT]], [[PolyPhen]], [[SNPs3D]], [[PANTHER PSEC]], [[PMUT]], [[TopoSNP]], [[ConSurf]].
- Homology: [[orthologues vs paralogues]], [[functional subfamilies]].
- Structural/lab: [[EF-hand motif]], [[calmodulin]], [[conservation scores (CADD GERP PhastCons)]].
- Case studies: [[POLR3A spastic ataxia]], [[BMP6 iron overload]].

**Exercises (3)**: [[exercise-calmodulin-uniprot]], [[exercise-calmodulin-pymol-structure]], [[exercise-calmodulin-mutation-assessment]].

**Source map**: [[Effect_Variants_Lab_BionfoII_2022]].

**New tags introduced**: MODULE__/EffectAndVariants; PATH__/Bioinformatics/VariantEffects, /PrecisionMedicine, /StructuralBiology.

**Decisions (confirmed with user)**: module tag = `EffectAndVariants`; six tools as separate atomic entries; integrate beyond slides (Shannon entropy math, externally-sourced cool facts); one entry per case study (75-line cap relaxed where needed).
