---
tags:
  - TYPE__/Concept/Procedure
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 5
prereqs: 2
density: 3
value: 5
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# AAS prediction methods

The general recipe shared by every tool that predicts whether an [[amino acid substitution]] is **damaging** or **tolerated**. The deck draws it as a flowchart: input → one or more of three strategies → scoring rules → output.

[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=10|Slide 10 — full AAS prediction flowchart]]

## Input
A **protein sequence** + the **AAS(s)** to evaluate (e.g. D130G). That's the minimum; some tools also accept a dbSNP id or protein id.

## The three strategies
A method uses **sequence and/or structure**, optionally aided by **annotation**:

1. **Sequence** — search a protein database for homologues, build a [[multiple sequence alignment]], and **score the substitution** against the amino acids seen at that column, weighting [[evolutionary conservation|conservation]] and physiochemical properties. (Used by [[SIFT]], [[PANTHER PSEC]].)
2. **Structure** — find a structure (real or modelled on the top database hit) and **assess features at the substitution site**: [[solvent accessibility]], B-factor, packing, proximity to functional sites. (Used by [[SNPs3D]], [[TopoSNP]].)
3. **Annotation** — pull annotation from SWISS-PROT or predict it (transmembrane regions, secondary structure) to flag whether the site is special. ([[PolyPhen]] combines all three.)

## Scoring → output
Each tool applies its own scoring rule to turn the features into a verdict — a continuous score (SIFT 0–1, PolyPhen positive numbers) or a class (damaging / tolerated / gain-of-function). Quality is reported with [[prediction performance metrics]].

## Why most methods agree ~25–30% are damaging
All three strategies key on the same underlying truth — that function lives at conserved, buried, annotated-special positions — so they converge on a similar fraction of human nsSNPs being damaging.

# Recitation Anchor
- Input: **sequence + AAS**
- 3 strategies: **Sequence** (MSA + conservation), **Structure** (accessibility, B-factor), **Annotation** (SWISS-PROT, TM/SS)
- → apply scoring rules → **damaging / tolerated** verdict
- Tools: SIFT, PolyPhen, SNPs3D, PANTHER, PMUT, TopoSNP

> [!Cool] Cool fact
> Modern descendants of these methods scaled massively: a single deep-learning predictor, AlphaMissense (2023), classified **all ~71 million** possible human missense variants at once, calling 57% likely benign and 32% likely pathogenic. [source](https://www.science.org/doi/10.1126/science.adg7492)

# Read aloud
Underneath all the different tools for predicting whether an amino acid change is harmful, there's one shared recipe. You start with an input: the protein sequence and the substitution you want to judge — something like D-130-G. From there, a method leans on one or more of three strategies. The first is the sequence strategy: go find that protein in many other species, line them all up in an alignment, and judge your substitution against what evolution has allowed at that exact spot, paying attention to how conserved the position is and whether the swap respects the chemistry. The second is the structure strategy: get a three-dimensional structure, real or modelled, and look at the local situation — is the position buried, is it floppy or rigid, is it near a working part of the protein? The third is annotation: pull in expert notes from databases, or predict features like whether the spot sits in a membrane, to flag whether it's special. Whatever the mix, the tool then applies its own scoring rule and spits out a verdict — sometimes a number on a scale, sometimes a simple label of damaging or tolerated. Because all three strategies are ultimately chasing the same truth — that function lives at the conserved, buried, special positions — they tend to agree that somewhere around a quarter to a third of human variants are damaging. And here's the cool part: a modern descendant of these methods, AlphaMissense, didn't just score a handful of mutations — in twenty twenty-three it scored all seventy-one million possible human missense changes in one sweep. Keywords: sequence structure annotation, flowchart, scoring rules, damaging versus tolerated, three strategies.
