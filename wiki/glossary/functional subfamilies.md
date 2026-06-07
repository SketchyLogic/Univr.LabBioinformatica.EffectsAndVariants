---
tags:
  - TYPE__/Concept/Procedure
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

# functional subfamilies

A large protein family often splits into **functional subfamilies** — clusters of members that share a *specialised* function (e.g. different odorant receptors binding different odours). Identifying them sharpens AAS prediction by separating positions that are conserved *family-wide* from positions that distinguish *one subfamily from another* (**specificity-determining positions**).

## The procedure (deck slides 8–9)
1. Build a [[multiple sequence alignment]] of the whole family.
2. **Cluster** the members / build a phylogenetic tree → reveals subfamilies.
3. Compute a per-column [[Shannon entropy (conservation)|entropy]] score, but *within and between* subfamilies. A position can be:
   - **globally conserved** → core/catalytic, damaging if changed in anyone;
   - **subfamily-specific** → conserved *inside* a subfamily but *different* between subfamilies → likely a **functional/specificity** residue;
   - **globally variable** → tolerant.
4. **Map** the scores onto the structure to reveal the **putative functional site** (slide 9: the conservation gradient painted on the protein surface).

[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=8|Slide 8 — MSA + tree + per-level entropy]] · [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=9|Slide 9 — clustering, entropy formula, structure mapping]]

## Why it improves prediction
It fixes the dilution problem from [[orthologues vs paralogues]]: by scoring *within* the right subfamily, a position critical to your protein's specific function is correctly seen as conserved, even if the broader family varies there.

# TLDR
Cluster a protein family into subfamilies, then score conservation within/between them. Globally-conserved = core; subfamily-specific = functional specificity residues. Mapping these onto structure reveals the functional site.

> [!Cool] Cool fact
> The deck's example family — olfactory receptors — is the **largest gene family in the human genome** (~400 functional genes, ~800 with pseudogenes); telling its functional subfamilies apart is how researchers guess which receptor smells what. [source](https://www.nature.com/articles/nrg2480)

# Read aloud
Big protein families rarely do just one thing. They tend to split into functional subfamilies — clusters of members that have specialised for slightly different jobs, like the many odorant receptors each tuned to a different smell. Spotting these subfamilies makes mutation prediction much sharper, because it lets you separate two very different kinds of important position. 

The procedure, sketched across two slides, goes like this. 
Start by aligning the whole family. Then cluster the members, or build a family tree, which makes the subfamilies pop out. 
Now score the conservation of each column — but cleverly, looking both within each subfamily and between them. A position might be conserved across the entire family, which usually means it's core machinery, dangerous to touch in anyone. Or it might be conserved inside each subfamily but different between them — and that's the tell-tale sign of a specificity residue, the very position that decides what this particular subfamily does.

Finally, you paint these scores back onto the structure, and the protein's functional site lights up. The payoff is that this fixes the signal-dilution trap: by scoring within the right subfamily, a position that matters to your protein's specific job is correctly recognised as conserved, even when the wider family is all over the place there. 

And here's the cool part: the deck's example, the olfactory receptors, is the single largest gene family in our genome — around four hundred working genes — and sorting its subfamilies is how scientists guess which receptor detects which scent. 

Keywords: subfamilies, specificity-determining positions, cluster and tree, within versus between entropy, functional site mapping, olfactory receptors.
