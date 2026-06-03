---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 4
prereqs: 1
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

# synonymous vs nonsynonymous variant

A coding single-base change is classified by what it does to the protein:

- **Synonymous (silent)** — the new codon still specifies the *same* amino acid (the genetic code is redundant). The protein sequence is unchanged. Usually treated as neutral, though it can occasionally affect splicing or translation speed.
- **Nonsynonymous** — the new codon specifies a *different* amino acid (**missense**) or a stop codon (**nonsense**). Missense changes give an [[amino acid substitution]]; see [[nonsynonymous SNP]].

The genetic code's redundancy is why the *same* nucleotide mutation can be silent at one position and damaging at another: the third codon position is often synonymous, the first two rarely are.

## Why the distinction drives prediction
Variant-effect tools are built around nonsynonymous (missense) changes — those are the ones that alter the protein and can break it. In the deck's [[evolutionary conservation|conservation plots]], synonymous-benign variants sit flat across conservation, while disease (nonsynonymous) variants climb steeply at conserved sites — the gap between those two lines *is* the predictive signal.

# TLDR
Synonymous = same amino acid (silent); nonsynonymous = different amino acid (missense) or stop (nonsense). Prediction focuses on missense, because only those change the protein.

> [!Cool] Cool fact
> Synonymous mutations are not always silent: a famous "silent" change in the *MDR1* drug-pump gene leaves the amino acid sequence identical but slows the ribosome at a rare codon, changing how the protein folds and altering its drug-binding behaviour. [source](https://www.science.org/doi/10.1126/science.1135308)

# Read aloud
Every single-letter change inside a gene's coding region falls into one of two camps. If the change lands on a codon but the genetic code still reads out the very same amino acid, we call it synonymous, or silent — the protein comes out identical. If instead the change makes the codon spell a different amino acid, or a stop signal, we call it nonsynonymous. The missense kind, where one amino acid replaces another, is what all our prediction tools focus on, because that's the change that can actually break the protein. There's a neat reason the same mutation can be harmless in one spot and dangerous in another: the genetic code is redundant mostly at the third letter of a codon, so changes there are often silent, while changes to the first two letters almost always rewrite the amino acid. And here's the surprising twist — silent doesn't always mean harmless. In the MDR1 drug-pump gene, a so-called silent change keeps the protein sequence exactly the same but slows the ribosome down just enough to change how the protein folds, altering how it handles drugs. Keywords: silent, missense, nonsense, codon redundancy, third codon position.
