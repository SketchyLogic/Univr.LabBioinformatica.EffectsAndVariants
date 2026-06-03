---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Study path

A suggested order for working through the *Effects and Variants* module. Each step builds on the last. Start with the overview, then the "why," then the "how," then apply it.

## 0. Orientation
1. [[predicting-effects-of-aas]] — read the source summary first for the whole picture.
2. [[EffectAndVariants]] — the module hub, to see how the pieces connect.

## 1. What is a variant, and why care?
3. [[nonsynonymous SNP]] → [[synonymous vs nonsynonymous variant]] → [[amino acid substitution]]
4. [[OMIM and HGMD]] · [[Mendelian vs complex disease]] · [[purifying selection]]

## 2. Why is prediction possible?
5. [[evolutionary conservation]] (the key idea) · [[solvent accessibility]]
6. [[Shannon entropy (conservation)]] — work through the math slowly.

## 3. How do the tools work?
7. [[AAS prediction methods]] (the recipe) → [[multiple sequence alignment]] → [[position-specific scoring matrix]]
8. [[aas-prediction-methods]] (comparison page), then the tools: [[SIFT]] · [[PolyPhen]] · [[SNPs3D]] · [[PANTHER PSEC]] · [[PMUT]] · [[TopoSNP]]
9. [[prediction performance metrics]] — how to judge them.

## 4. Where the signal comes from
10. [[orthologues vs paralogues]] → [[functional subfamilies]]

## 5. Apply it — the lab
11. [[calmodulin]] · [[EF-hand motif]] · [[ConSurf]]
12. Exercises in order: [[exercise-calmodulin-uniprot]] → [[exercise-calmodulin-pymol-structure]] → [[exercise-calmodulin-mutation-assessment]]

## 6. Real cases & the frontier
13. [[POLR3A spastic ataxia]] · [[conservation scores (CADD GERP PhastCons)]] · [[BMP6 iron overload]]

> [!Hint] Exam focus
> The `EXAM_PREP`-tagged entries — [[nonsynonymous SNP]], [[evolutionary conservation]], [[AAS prediction methods]], [[SIFT]], [[PolyPhen]], [[orthologues vs paralogues]], and [[exercise-calmodulin-mutation-assessment]] — are the highest-yield. Memorise the **opposite score scales** (SIFT 0 = damaging, PolyPhen high = damaging, PANTHER negative = damaging).
