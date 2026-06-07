---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 4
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
# orthologues vs paralogues

Two kinds of [[homologue]] (sequences sharing common ancestry), distinguished by *how* they diverged. The difference governs whether you can transfer functional knowledge — and which sequences belong in the [[multiple sequence alignment|alignment]] used for prediction.

- **Orthologues** — homologues in *different species* that diverged by **speciation**. They usually keep the **same function** (e.g. human and mouse calmodulin both buffer calcium). Best for inferring function across species.
- **Paralogues** — homologues *within or across* species that arose by **gene duplication**. After duplication, one copy is free to drift and may evolve a **related but different** function (neofunctionalisation).

[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=7|Slide 7 — duplication makes paralogues (a, b); speciation makes orthologues (a in species 1 & 2)]]

## Why it matters for AAS prediction
Conservation only means "functionally important" if the aligned sequences **share the function** you care about. Mixing paralogues with *divergent* functions into an alignment **dilutes the signal**: a position critical to your protein may look "variable" because the paralogues do something else there. This is the motivation for isolating [[functional subfamilies]] before scoring a substitution.

# Recitation Anchor
- **Ortho**logues = **speciation**, different species, **same** function.
- **Para**logues = duplication, **same genome** (or across), **related/different** function.
- Both are homologues. Orthologues best for function transfer.

> [!Cool] Cool fact
> The classic textbook example: the human and chicken α-haemoglobin genes are orthologues, while the α- and β-haemoglobin genes — both in *your* genome from an ancient duplication — are paralogues that now do subtly different jobs in the same oxygen-carrying molecule. [source](https://en.wikipedia.org/wiki/Sequence_homology)

# Read aloud
Whenever two genes share a common ancestor, we call them homologues — but there are two flavours, and telling them apart is essential. Orthologues are the same gene found in different species, split apart when those species split — by speciation. Because they're really the same gene living in different animals, they usually do the same job: human calmodulin and mouse calmodulin both buffer calcium. That makes orthologues the gold standard for carrying functional knowledge from one species to another. Paralogues are different. They arise when a gene gets duplicated within a genome, leaving two copies side by side. With a spare copy in hand, evolution is free to let one drift off and pick up a new, related job — a process called neofunctionalisation. 

The deck draws this neatly: duplication branches a gene into paralogues a and b, while speciation sends gene a down into two separate species as orthologues. Why does this matter for predicting mutations? Because conservation only tells you a position is important if all the sequences you've aligned actually share the function you care about. Throw in paralogues that have wandered off to do something else, and a position that's truly critical in your protein can falsely look variable — its signal diluted. That's exactly why, before scoring a mutation, you try to isolate the right functional subfamily. 

And here's the cool part: in your own genome, the alpha and beta chains of haemoglobin are paralogues from an ancient duplication, quietly doing slightly different jobs inside the very same oxygen-carrying molecule. 

Keywords: speciation versus duplication, same versus related function, homologue, signal dilution, neofunctionalisation.
