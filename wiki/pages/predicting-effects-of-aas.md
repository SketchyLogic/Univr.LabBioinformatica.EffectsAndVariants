---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Predicting the Effects of Amino Acid Substitutions on Protein Function

**Summary**: Source summary page for Alejandro Giorgetti's Bioinformatics II lecture deck. It motivates why missense variants matter, why their effects are predictable, surveys the main prediction tools, and ends with two disease case studies and a Calmodulin lab.
**Sources**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf|Giorgetti — Effects of AAS on protein function (2022)]]

---

## The problem

A [[nonsynonymous SNP]] (missense variant) is a single base change in a coding region that swaps one amino acid for another. About **half of all known disease-causing mutations** are [[amino acid substitution|amino acid substitutions]], catalogued in databases like [[OMIM and HGMD]]. Yet each of us carries tens of thousands of nsSNPs, the vast majority harmless. Experimentally testing each one is hopeless, so we need **computational triage** — methods that flag the variants most likely to damage protein function.

## Why prediction is feasible

Damaging mutations are not randomly placed:
- **[[evolutionary conservation|evolutionarily conserved]] positions** — sites unchanged across species are usually doing something important.
- **[[solvent accessibility|buried]] positions** — residues packed inside the protein core, where a substitution destabilises the fold.

[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=4|Slide 4 — conservation (Fig 1a) and solvent-accessibility (Fig 1b) plots]] shows both trends: disease variants rise with conservation and with burial.

## How the tools work

A predictor takes a protein sequence + the substitution and uses one or more of three input strategies — **sequence**, **structure**, **annotation** — then applies scoring rules. See [[AAS prediction methods]] for the strategy, and the [[aas-prediction-methods]] page for a side-by-side of the six tools:

[[SIFT]] · [[PolyPhen]] · [[SNPs3D]] · [[PANTHER PSEC]] · [[PMUT]] · [[TopoSNP]]

The sequence signal comes from a [[multiple sequence alignment]] of homologues, summarized as a [[position-specific scoring matrix]] or a per-column [[Shannon entropy (conservation)|conservation entropy]]. Choosing the *right* homologues — distinguishing [[orthologues vs paralogues]] and isolating [[functional subfamilies]] — sharpens the prediction.

## Real cases

- [[POLR3A spastic ataxia]] — deep-intronic and missense variants in an RNA Pol III subunit; modelling mutations onto the structure.
- [[BMP6 iron overload]] — pro-peptide missense mutations disrupting hepcidin signalling.

## The lab: Calmodulin

The hands-on exercise dissects human [[calmodulin]] (PDB 1CLL, four [[EF-hand motif|EF-hand]] Ca²⁺-binding motifs) and assesses four mutations (D130G, D96V, N54I, N98S) with both structure-based ([[ConSurf]]) and sequence-based ([[SIFT]], [[PolyPhen]], [[PANTHER PSEC]]) methods:
- [[exercise-calmodulin-uniprot]] · [[exercise-calmodulin-pymol-structure]] · [[exercise-calmodulin-mutation-assessment]]

## Take-home points
1. ~Half of known disease mutations are AASs.
2. Predictors distinguish Mendelian-disease AASs from neutral ones; they struggle with [[Mendelian vs complex disease|common/complex-disease]] variants.
3. Damaging nsSNPs have low allele frequency — evidence of [[purifying selection]], and a validation of the methods.
4. No single tool dominates; combining them improves accuracy.

## Related pages
- [[EffectAndVariants]] · [[aas-prediction-methods]] · [[index]]
