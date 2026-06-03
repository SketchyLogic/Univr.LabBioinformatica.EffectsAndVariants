---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Effect and Variants — module hub

**Summary**: Navigation hub for the *Effect and Variants* module — how a single DNA base change becomes an amino acid change, why some of those changes break proteins and cause disease, and how computational tools predict which ones are damaging.
**Sources**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf|Giorgetti, Effects of AAS on protein function]]

---

This module is about **variant effect prediction**: given a missense change in a protein, decide whether it is harmless or disease-causing. It sits at the heart of [[precision medicine|precision/personalized medicine]] — the everyday job of clinical bioinformaticians is to triage the tens of thousands of variants in a patient's genome down to the few worth a second look.

## Start here
- [[predicting-effects-of-aas]] — the source summary page; read this first.

## The arc of the module

**1. What is a variant, and why care?**
- [[nonsynonymous SNP]] · [[synonymous vs nonsynonymous variant]] · [[amino acid substitution]]
- [[Mendelian vs complex disease]] · [[purifying selection]] · [[OMIM and HGMD]]

**2. Why is prediction even possible?**
- [[evolutionary conservation]] · [[solvent accessibility]] · [[Shannon entropy (conservation)]]

**3. How do the tools work?**
- [[AAS prediction methods]] (overview) → [[aas-prediction-methods]] (tool comparison page)
- Sequence signal: [[multiple sequence alignment]] · [[position-specific scoring matrix]]
- The tools: [[SIFT]] · [[PolyPhen]] · [[SNPs3D]] · [[PANTHER PSEC]] · [[PMUT]] · [[TopoSNP]] · [[ConSurf]]
- Judging them: [[prediction performance metrics]]

**4. Where does the signal come from? (evolution)**
- [[orthologues vs paralogues]] · [[functional subfamilies]]

**5. Real cases & the lab**
- [[POLR3A spastic ataxia]] · [[BMP6 iron overload]]
- [[EF-hand motif]] · [[calmodulin]] · [[conservation scores (CADD GERP PhastCons)]]
- Exercises: [[exercise-calmodulin-uniprot]] · [[exercise-calmodulin-pymol-structure]] · [[exercise-calmodulin-mutation-assessment]]

## Connections
- **Precision medicine**: every entry here feeds variant interpretation for individual patients.
- **Role of the bioinformatician**: prioritising candidate mutations is a core daily task.
- **Data mining**: scoring 24,000–40,000 nsSNPs per genome is pattern-extraction at scale.

## Related pages
- [[index]]
