---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/StructuralBiology
  - MODULE__/EffectAndVariants
foundational: 2
prereqs: 2
density: 2
value: 4
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# calmodulin

**Calmodulin (CaM)** is the small (149-residue) calcium-sensing protein used as the **model protein for the module's lab**. When intracellular Ca²⁺ rises, calmodulin binds up to **four** calcium ions via its four [[EF-hand motif|EF-hands]], changes shape, and then activates dozens of downstream targets (kinases, phosphatases, ion channels) — making it a master relay of calcium signalling.

## Structure (PDB 1CLL)
- A **dumbbell**: two globular lobes (N- and C-terminal) joined by a flexible central helix.
- Each lobe holds **two EF-hands** → four Ca²⁺ sites total.
- **1CLL** is the crystal structure the lab uses in [[exercise-calmodulin-pymol-structure|PyMOL]].

## The lab mutations
The exercise assesses **D130G, D96V, N54I, N98S** — all in or near EF-hand calcium-binding loops, so the central question is whether each still binds Ca²⁺. Analysed via [[exercise-calmodulin-uniprot|UniProt]] (GO/KEGG/OMIM/IntAct/Pfam/Prosite), [[exercise-calmodulin-pymol-structure|PyMOL/PDBsum]], and [[exercise-calmodulin-mutation-assessment|ConSurf + SIFT/PolyPhen/PANTHER]].

## Why it's a perfect teaching example
Calmodulin is **extraordinarily conserved** (see cool fact) — so its EF-hand residues sit at the deep end of [[evolutionary conservation|conservation]], making it a clean case where conserved + functional-site + buried all point the same way.

# TLDR
A 149-residue, four-EF-hand calcium sensor (PDB 1CLL); a dumbbell of two lobes. The lab dissects it and four EF-hand mutations (D130G, D96V, N54I, N98S) to test whether calcium binding survives.

> [!Cool] Cool fact
> Calmodulin is so essential that **all vertebrates encode an identical 149-amino-acid protein** — humans carry three separate genes (CALM1/2/3) on different chromosomes that all produce exactly the same sequence; even a single missense change can cause lethal cardiac arrhythmia ("calmodulinopathy"). [source](https://pmc.ncbi.nlm.nih.gov/articles/PMC8532581/)

# Read aloud
Calmodulin is the little protein at the centre of the module's lab, and it's a beautiful choice. It's small — just a hundred and forty-nine amino acids — and its job is to sense calcium.

When calcium levels inside a cell rise, calmodulin grabs up to four calcium ions using its four EF-hand motifs, changes shape in response, and then springs into action, switching on dozens of downstream targets like kinases, phosphatases, and ion channels. It's a master relay for calcium signals. Its structure, captured in the crystal structure called 1CLL, looks like a dumbbell: two rounded lobes connected by a flexible central helix, with two EF-hands in each lobe for four calcium sites in all. That's the structure you'll open in PyMOL. The lab then throws four mutations at it — D130G, D96V, N54I, and N98S — all sitting in or beside the calcium-binding loops, so the real question for each is simple: can it still hold its calcium? You'll investigate using UniProt for the annotations, PyMOL and PDBsum for the structure, and ConSurf plus SIFT and PolyPhen for the predictions. 

And here's the genuinely astonishing cool fact: calmodulin is so vital that every vertebrate on Earth makes the exact same one-hundred-and-forty-nine-amino-acid protein. Humans even carry three separate copies of the gene on different chromosomes, all spelling out the identical sequence — and a single wrong amino acid can trigger a lethal heart-rhythm disorder. 

Keywords: calcium sensor, 149 residues, four EF-hands, 1CLL dumbbell, identical across vertebrates, calmodulinopathy.
