---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/SequenceAnalysis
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

# evolutionary conservation

**Evolutionary conservation** is the tendency of a sequence position to stay *unchanged* across species over evolutionary time. It is the single most important signal in AAS prediction.

## The core argument
1. Random mutations happen at every position.
2. Mutations at **functionally important** positions are removed by [[purifying selection]]; mutations at unimportant positions drift freely.
3. So, after millions of years, important positions look **conserved** (same residue in many species) and unimportant ones look **variable**.
4. Therefore: *a substitution at a conserved position is likely damaging; the same swap at a variable position is likely tolerated.*

Conservation is read off a [[multiple sequence alignment]] of homologues, column by column — quantified as a [[Shannon entropy (conservation)|per-column entropy]] or relative entropy.

## The evidence in the deck
[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=4|Slide 4, Figure 1a]] plots relative mutation probability against site conservation. As sites get more conserved (right), the **disease** curve rises sharply while the **non-synonymous benign** curve falls — the two cross over. Synonymous-benign stays flat. That separation is exactly the predictive signal: *prediction is feasible because damaging mutations concentrate at conserved sites.* See [[disease vs benign mutation profiles]] for a full read of both panels.

The companion argument is structural: damaging mutations also cluster at [[solvent accessibility|buried]] positions (Figure 1b).

# Argument
Conservation is a *proxy for functional constraint*. It does not measure function directly — it measures the **historical record of selection**. A position can be conserved because it binds a ligand, forms the core, sits at an active site, or maintains a fold. The predictor doesn't need to know which; it only needs to know that nature has refused to change it.

# TLDR
Positions that haven't changed across species are usually functionally important, so mutating them is risky. Conservation, read from an alignment, is the strongest predictor of whether a substitution is damaging.

> [!Cool] Cool fact
> The core histone protein H4 is so conserved that cow and pea — separated by ~1.5 billion years of evolution — differ at only **2 of 102** amino acids; nearly every position is under such tight constraint that almost any substitution is selected against. [source](https://en.wikipedia.org/wiki/Histone_H4)

# Read aloud
Evolutionary conservation is the idea that some positions in a protein simply refuse to change across species, even over hundreds of millions of years — and it's the single most powerful clue we have for predicting whether a mutation is dangerous. 

Here's the reasoning, step by step. Mutations rain down on every position equally. 
But at positions that matter for the protein's job, those mutations get removed by natural selection, because the organisms carrying them don't do as well. At positions that don't matter, mutations are free to accumulate.
Fast-forward a few million years, and the important positions look frozen — the same amino acid in fish, frog, mouse, and human — while the unimportant ones are a patchwork of different residues. 

So the rule almost writes itself: change a frozen position and you're probably breaking something; change a patchwork position and the protein likely shrugs it off. 

We read this conservation straight off an alignment of the protein from many species, one column at a time. The deck shows it beautifully: as positions get more conserved, the disease mutations pile up while the harmless ones drop away — the lines literally cross. 

And here's the cool part: the histone protein H4 is so essential that a cow and a pea plant, separated by one and a half billion years of evolution, differ at just two out of a hundred and two amino acids. 

Keywords: conserved versus variable, purifying selection proxy, alignment columns, Figure 1a crossover, functional constraint.
