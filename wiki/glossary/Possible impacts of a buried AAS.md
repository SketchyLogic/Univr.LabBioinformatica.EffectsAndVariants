---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/StructuralBiology
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 3
prereqs: 2
density: 2
value: 4
CreatedAt: 2026-06-04
LastUpdateAt: 2026-06-04
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Possible impacts of a buried AAS

A **buried** residue sits in the tightly packed hydrophobic core of a folded protein, surrounded by other residues rather than by water (low [[solvent accessibility]]). There is **no spare room**: every atom is wedged in place, and the packing is what holds the fold together. So an [[amino acid substitution]] at a buried position rarely passes unnoticed — it perturbs the very thing keeping the protein stable.

## The three ways a buried AAS breaks the core

1. **Change of size (steric strain).** Swap in a *larger* residue where there is no space → **steric clash**: the structure must deform to accommodate it, or it cannot close at all. Swap in a *smaller* one → you leave a **cavity**, a hole in the core that destabilises the fold.
2. **Introducing charge or polarity.** Push a **charged or polar** residue into the greasy, water-hating interior → energetically very unfavourable; the core is destabilised.
3. **Loss of hydrophobicity.** Replace a hydrophobic residue with a less hydrophobic one → you weaken the **hydrophobic effect itself**, the main force compacting the core.

## The consequence: folding destabilisation

All three converge on the same outcome — the protein **folds less stably** or **mis-folds**. A destabilised protein can **denature**, fail to reach its working shape, or be flagged and **degraded** by the cell's quality control. The end of the chain is **loss of function → potential disease**.

> [!Caution] Burial is danger, but it is *predictable* danger
> Because buried AAS destabilise so systematically, disease mutations cluster at buried sites while benign ones cluster at the surface ([[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=4|Slide 4, Fig. 1b]]). That regularity is exactly what makes [[AAS prediction methods|prediction]] feasible.

## Why the surface is different

A **surface** residue faces water and has room to spare, so most substitutions there are **tolerated** — *unless* that exposed residue is doing a specific job (e.g. a binding or catalytic site), in which case it matters despite being accessible.

# TLDR
In the packed core there is no slack: a buried substitution clashes (too big), leaves a cavity (too small), buries a charge, or weakens hydrophobicity — all destabilizing the fold, risking mis-folding, degradation, and loss of function. Surface residues mostly tolerate change.

# Recitation Anchor
- No spare room in the core → 3 hits: **size** (clash / cavity) · **charge buried** · **hydrophobicity lost**.
- Outcome chain: destabilise fold → mis-fold / denature / degrade → loss of function → disease.
- Surface = tolerated, *except* functional sites.

> [!Cool] Cool fact
> Analysing monogenic disease mutations, Yue, Li & Moult found that **about 80%** act by destabilising the protein's *structure* rather than by directly disrupting a functional site — making loss of stability the single biggest mechanism of inherited disease mutations. [source](https://doi.org/10.1016/j.jmb.2005.08.020)

# Read aloud
A buried amino acid is one tucked deep inside a folded protein, packed against its neighbours instead of facing the surrounding water. The key fact about the core is that there is no spare room — every atom is wedged in, and that tight packing is a big part of what holds the whole protein together. So when a mutation swaps one buried amino acid for another, it tends to disturb the very thing keeping the protein stable. There are three classic ways this goes wrong. First, size: put in a bigger amino acid where there's no space and you get a collision, forcing the structure to deform or fail to close; put in a smaller one and you leave a hole, a cavity that weakens the core. Second, charge: sneak a charged or water-loving residue into the greasy, water-hating interior, and it's energetically miserable — the core destabilizes. Third, you can simply lose hydrophobicity, weakening the very force that compacts the core in the first place. All three lead to the same place: the protein folds less stably, or mis-folds. It may denature, never reach its working shape, or get marked for destruction by the cell — and that means loss of function, and possibly disease. 

On the surface it's a different story: there's water and elbow room, so most changes out there are tolerated, unless that residue happens to be doing a specific job like binding a partner. 

And here's the cool part: when researchers looked at the mutations behind single-gene diseases, they found roughly eighty percent work not by breaking a functional site directly, but simply by making the protein structurally unstable — so plain loss of stability is the single biggest way inherited mutations cause disease. 

Keywords: buried core, steric clash, cavity, buried charge, hydrophobic effect, folding destabilization, mis-folding, loss of function.
