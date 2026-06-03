---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/EffectAndVariants
foundational: 3
prereqs: 3
density: 3
value: 3
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# position-specific scoring matrix

A **position-specific scoring matrix (PSSM)**, also called a **profile**, summarises a [[multiple sequence alignment]] as a table: one **row per alignment column** (position) and one **column per amino acid type** (20). Each cell holds a score for "how acceptable is amino acid $X$ at position $i$," learned from how often $X$ appears in that alignment column.

## How it captures conservation
- A **conserved** column (one residue dominates) gives a PSSM row that is high for that residue and strongly negative for everything else — substitutions are penalised.
- A **variable** column gives a flatter row — many residues are acceptable, so substitutions are barely penalised.

So a PSSM is just [[evolutionary conservation|conservation]] turned into a lookup table you can score any substitution against in one step.

## Where it appears in the deck
[[SIFT]] is described as scoring substitutions with **"position-specific scoring matrices with Dirichlet priors."** The Dirichlet prior is a smoothing trick: with few sequences, raw column counts are unreliable, so a prior nudges the probabilities toward sensible values (pseudo-counts) — preventing a residue that *could* be tolerated from getting a score of "impossible" just because it wasn't sampled.

# TLDR
A table of per-position amino-acid scores built from an alignment. Conserved columns penalise change heavily; variable columns don't. SIFT scores substitutions against such a matrix (smoothed with Dirichlet priors).

> [!Cool] Cool fact
> The same profile idea powers PSI-BLAST, whose iterative PSSM search can detect homologues at twilight-zone identity (below ~25%) that a plain BLAST search misses entirely — finding distant cousins by their conserved positions alone. [source](https://en.wikipedia.org/wiki/Position_weight_matrix)

# Read aloud
A position-specific scoring matrix — or profile — is a compact way to freeze an alignment into a scoring table. Imagine a grid: one row for every position in your protein, and twenty columns, one for each amino acid. Each cell answers a simple question — how acceptable is this particular amino acid at this particular position? — and the answer is learned from how often that amino acid actually showed up in that column of the alignment. The magic is how it captures conservation. At a frozen position where evolution only ever allows, say, aspartate, the matrix gives aspartate a high score and slams everything else with big negative numbers — so any substitution there gets flagged. At a sloppy, variable position, the row is flat: lots of amino acids are fine, so a substitution barely registers. In other words, the matrix is conservation rewritten as a lookup table you can check any mutation against in a single step. This is exactly what SIFT does, scoring changes against such a matrix, with one extra refinement: Dirichlet priors. That's a smoothing trick for when you only have a handful of sequences — instead of declaring an amino acid impossible just because you happened not to see it, the prior gently nudges the counts toward reasonable values. And here's the cool part: this same profile idea is the engine behind PSI-BLAST, which can sniff out distant relatives sharing less than a quarter of their sequence — cousins a plain search would never find — purely by recognising their conserved positions. Keywords: profile, per-position scores, conserved row, Dirichlet smoothing, pseudo-counts, SIFT.
