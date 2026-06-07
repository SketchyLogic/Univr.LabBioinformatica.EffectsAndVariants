---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-04
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Index — Effects and Variants Wiki

Table of contents for this knowledge base. See [[study_path]] for a suggested reading order and [[log]] for the change history.

## Pages
- [[EffectAndVariants]] — module hub: variant-effect prediction, from base change to disease.
- [[predicting-effects-of-aas]] — summary of the Giorgetti deck (the source).
- [[aas-prediction-methods]] — side-by-side comparison of the six prediction tools.

## Glossary

### Variants & disease foundations
- [[nonsynonymous SNP]] — missense variant: a base change that swaps an amino acid.
- [[synonymous vs nonsynonymous variant]] — silent vs amino-acid-changing coding variants.
- [[amino acid substitution]] — the unit scored by every tool (e.g. D130G).
- [[Mendelian vs complex disease]] — single-gene vs multifactorial; where prediction works.
- [[purifying selection]] — damaging variants stay rare; validates prediction.
- [[OMIM and HGMD]] — the disease-variant databases.

### Why prediction works
- [[disease vs benign mutation profiles]] — how to read the slide-4 graphs (the proof prediction works).
- [[evolutionary conservation]] — the strongest predictive signal.
- [[solvent accessibility]] — buried residues tolerate change poorly.
- [[Possible impacts of a buried AAS]] — the three ways a buried substitution destabilises the fold.
- [[Shannon entropy (conservation)]] — per-column conservation as a number (math unravelled).

### Methods & inputs
- [[AAS prediction methods]] — the sequence/structure/annotation recipe.
- [[multiple sequence alignment]] — source of the conservation signal.
- [[position-specific scoring matrix]] — conservation as a lookup table (used by SIFT).
- [[prediction performance metrics]] — false negatives, false positives, coverage.
- [[SIFT]] — sequence-only conservation predictor (0 = damaging).
- [[PolyPhen]] — sequence + structure + annotation (high = damaging).
- [[SNPs3D]] — structure & sequence SVMs.
- [[PANTHER PSEC]] — HMM-family conservation; gain-of-function aware.
- [[PMUT]] — neural-network predictor.
- [[TopoSNP]] — buried / surface / pocket classifier.
- [[aas-tools-comparison]]
- [[ConSurf]] — maps conservation onto the structure.

### Homology
- [[homologue]] — sequences sharing a common ancestor; homology is yes/no, not a percentage.
- [[orthologues vs paralogues]] — speciation vs duplication; which sequences to align.
- [[functional subfamilies]] — specificity-determining positions within a family.

### Structural / lab concepts
- [[EF-hand motif]] — helix-loop-helix calcium-binding motif.
- [[calmodulin]] — the lab's model protein (PDB 1CLL, four EF-hands).
- [[conservation scores (CADD GERP PhastCons)]] — nucleotide-level scores for non-coding variants.

### Case studies
- [[POLR3A spastic ataxia]] — deep-intronic + missense variants in an RNA Pol III subunit.
- [[BMP6 iron overload]] — pro-peptide mutations disrupting hepcidin signalling.
 
## Exercises
- [[exercise-calmodulin-uniprot]] — UniProt analysis (GO/KEGG/OMIM/IntAct/Pfam/Prosite).
- [[exercise-calmodulin-pymol-structure]] — PyMOL + PDBsum on 1CLL.
- [[exercise-calmodulin-mutation-assessment]] — ConSurf + SIFT/PolyPhen/PANTHER on D130G/D96V/N54I/N98S.

## Source maps
- [[Effect_Variants_Lab_BionfoII_2022]] — raw→wiki crosswalk for the Giorgetti deck.
