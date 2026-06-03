---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 4
prereqs: 2
density: 2
value: 5
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# SIFT

**SIFT** — *Sorting Intolerant From Tolerant* — is the classic **sequence-only** AAS predictor (Ng & Henikoff, 2001/2003). It judges a substitution purely from [[evolutionary conservation|conservation]] in a [[multiple sequence alignment]] of homologues: if the position has been intolerant of change across evolution, a new substitution there is predicted **damaging**.

## How it works
1. Search a protein database for homologues of the query.
2. Build an MSA and turn it into a [[position-specific scoring matrix]] with **Dirichlet priors** (smoothing for sparse columns).
3. For the substituted position, read the normalised probability of the new amino acid.

## Reading the score
Output ranges **0 → 1**:
- **0** = damaging (the substituted amino acid is essentially never seen at that conserved position).
- **1** = neutral / tolerated.
- Conventional cutoff: **≤ 0.05 = damaging.**

(Note the inversion vs [[PolyPhen]], where *high* = damaging — a classic exam trap.)

## Strengths & limits
- **+** Fast, needs only sequence, broad applicability.
- **−** Blind to 3-D context ([[solvent accessibility]], packing); depends entirely on alignment quality.
- Performance in the deck: FN ~31%, FP ~20%, coverage ~60% (see [[prediction performance metrics]]). Used in the [[exercise-calmodulin-mutation-assessment|Calmodulin lab]].

# Recitation Anchor
- **S**orting **I**ntolerant **F**rom **T**olerant; sequence-only; conservation.
- MSA → PSSM + Dirichlet priors.
- Score 0–1, **0 = damaging**, cutoff ≤ 0.05.
- Opposite scale to PolyPhen.

> [!Cool] Cool fact
> The "Henikoff" in SIFT is Steven Henikoff, co-creator of the **BLOSUM** substitution matrices that underpin nearly all protein alignment — so the same lab gave the field both the way to align proteins and the way to predict which mutations break them. [source](https://academic.oup.com/nar/article/31/13/3812/2904131)

# Read aloud
SIFT is the granddaddy of sequence-based variant predictors, and its name is an acronym that tells you exactly what it does: Sorting Intolerant From Tolerant. The whole idea rests on conservation. SIFT takes your protein, finds its relatives across many species, lines them all up, and asks a single question about the position you mutated: across all of evolution, has this spot tolerated change, or has it stayed locked on one amino acid? If it's been intolerant — frozen — then your new substitution is flagged as damaging. Mechanically, it builds an alignment, turns it into a scoring profile smoothed with a statistical trick called Dirichlet priors so that rare columns don't give crazy answers, and then looks up how acceptable your new amino acid is at that position. The score runs from zero to one, and here's the part that trips people up on exams: zero means damaging, one means tolerated, with the usual cutoff at zero-point-zero-five. That's the exact opposite of PolyPhen, where a high score means damaging — so always check which tool you're reading. SIFT's strength is speed and simplicity: it needs nothing but sequence. Its weakness is that it's completely blind to the protein's three-dimensional shape, and it's only as good as its alignment. And here's the cool part: the Henikoff in SIFT is Steven Henikoff, the same scientist behind the BLOSUM matrices that nearly every protein alignment relies on — so one lab handed the field both the tool to align proteins and the tool to predict which mutations wreck them. Keywords: Sorting Intolerant From Tolerant, sequence-only, conservation, zero equals damaging, cutoff 0.05, opposite of PolyPhen.
