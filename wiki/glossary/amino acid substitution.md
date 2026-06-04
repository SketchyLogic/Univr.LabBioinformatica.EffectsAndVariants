---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 4
prereqs: 1
density: 1
value: 5
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# amino acid substitution

An **amino acid substitution (AAS)** is the replacement of one amino acid by another at a specific position in a protein, caused by a [[nonsynonymous SNP]]. It is the **atomic input** to every method in this module: a predictor is handed a protein sequence plus an AAS (e.g. *D130G*) and asked whether it is tolerated or damaging.

## Reading the notation
**D130G** means: wild-type **D** (aspartate) at position **130** is replaced by **G** (glycine). Equivalent longhand: p.Asp130Gly. The first letter is the *reference/wild-type* residue, the number is the position, the last letter is the *variant* residue.

## What makes a substitution damaging?
Two residues can differ a little or a lot. Severity depends on:
- **Where** it sits — [[evolutionary conservation|conserved]] and [[solvent accessibility|buried]] positions are intolerant.
- **What** the swap is — changing size, charge, or hydrophobicity (e.g. burying a charge, or a proline breaking a helix) is more disruptive than a conservative swap. This is the physiochemical signal scored from a [[multiple sequence alignment]].

## Why "AAS" and not "mutation"?
The deck deliberately uses *substitution*: the methods score the **change at the protein level**, regardless of which underlying DNA mutation produced it.

# TLDR
One amino acid replacing another at a given position (e.g. D130G). It is the unit of input that all AAS prediction tools score for damage.

> [!Cool] Cool fact
> Not all swaps are equal: the BLOSUM62 substitution matrix — built from millions of aligned residues — scores a Trp→Trp match at +11 but a Trp→Pro swap at −4, quantifying that some substitutions are tens of times rarer in real proteins than others. [source](https://en.wikipedia.org/wiki/BLOSUM)

# Read aloud
An amino acid substitution is simply one amino acid being swapped for another at a particular spot in a protein. 

It's the basic thing every tool in this module takes as input: you hand the method a protein and a substitution — written in shorthand like D-130-G — and ask, is this change harmless, or does it break the protein? 

Let's decode that shorthand. The first letter is the original amino acid, here D for aspartate. The number, 130, is the position along the chain.
The last letter, G for glycine, is what it's been changed to.

Now, what makes one swap dangerous and another harmless? Two things. First, where it happens — positions that have stayed the same across millions of years of evolution, or that are buried deep in the protein's core, don't tolerate change well. Second, what the swap actually is — turning a small amino acid into a bulky one, or burying an electric charge where there shouldn't be one, or dropping a rigid proline into the middle of a helix, all cause more trouble than a gentle swap between two similar amino acids. 

And here's the cool part: we can actually measure how unusual each swap is. The BLOSUM matrix, built from millions of real aligned proteins, gives a tryptophan staying a tryptophan a big positive score, but a tryptophan turning into a proline a negative one — because nature almost never lets that happen. 

Keywords: substitution, D130G notation, conservative versus radical change, physiochemical, BLOSUM.
