---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 4
prereqs: 1
density: 1
value: 4
CreatedAt: 2026-06-06
LastUpdateAt: 2026-06-06
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---
# homologue

Two sequences (or genes, or proteins) are **homologues** when they descend from a **common ancestor**. Homology is the shared-ancestry relationship between sequences — the reason aligned sequences resemble each other.

It splits into two kinds by *how* they diverged (see [[orthologues vs paralogues]]):
- **Orthologues** — diverged by **speciation** (same gene, different species).
- **Paralogues** — diverged by **gene duplication** (two copies in one lineage).

Homology is what makes a [[multiple sequence alignment]] meaningful: you align homologues so that each column represents *the same ancestral position*, which is what lets [[evolutionary conservation|conservation]] signal whether a substitution is damaging.

> [!Caution] Homology is yes/no, not a percentage
> "30% homologous" is wrong. Two sequences either **share ancestry (homologous)** or they don't — it's binary. The *number* you measure is **% identity / similarity**. High similarity is *evidence for* homology, not the same thing.

> [!Cool] Cool fact
> Similarity and homology can come apart both ways: distantly related homologues can drop below **~20–25% identity** (the "twilight zone") yet keep the same fold, while unrelated proteins can share short similar stretches by pure chance. Sequence identity is a *clue* to homology, never a proof. [source](https://en.wikipedia.org/wiki/Sequence_homology)

# Read aloud
Two sequences are homologues when they come from a common ancestor — that shared ancestry is exactly what homology means, and it's the reason related sequences look alike. 

Homologues come in two flavours, depending on how they split apart: orthologues diverged when species diverged, so they're the same gene in different organisms, while paralogues arose when a gene was duplicated inside one lineage, leaving two copies. 

Homology is what makes an alignment worth anything — you line up homologues so that each column traces back to the same ancestral position, and that's what lets conservation tell you whether changing a residue is dangerous. 

One warning that trips people up: homology is a yes-or-no relationship, not a percentage. Saying two proteins are thirty percent homologous is wrong — they either share an ancestor or they don't. The number you actually measure is percent identity, and high identity is evidence for homology, not the same thing. 

And here's the cool part: very distant relatives can fall below about twenty to twenty-five percent identity — the so-called twilight zone — while still folding into the very same shape, whereas totally unrelated proteins can share a short similar patch purely by chance. Identity is a clue to homology, never a proof. 

Keywords: common ancestor, orthologue versus paralogue, homology is binary not percent, identity versus homology, twilight zone.
