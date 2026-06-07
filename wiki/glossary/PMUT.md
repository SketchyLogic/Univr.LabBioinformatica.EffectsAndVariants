---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 2
prereqs: 2
density: 2
value: 3
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---
# PMUT

*PMUT* is a *neural-network* AAS predictor. Its network combines several feature types: [[evolutionary conservation|sequence conservation]], internal databases, and *predicted secondary structure* — so it sits between the sequence and structure branches of [[AAS prediction methods]].

## Reading the score
Output ranges *0 → 1*: 
	*0 = neutral*, high = damaging. 
	It can display the mutation on the protein structure.

## Performance
FN ~21% / FP ~17%; when an actual *structure is included*, accuracy improves (FN ~12% / FP ~10%) — a concrete demonstration that structural context sharpens prediction (see [[prediction performance metrics]] and [[solvent accessibility]]).

# TLDR
Neural network over conservation + databases + predicted secondary structure; score 0–1, high = damaging. Adding real structure improves accuracy markedly.

> [!Cool] Cool fact
> PMUT shows the value of structure concretely: feeding it a real 3-D structure instead of a predicted one cut its error rates by roughly a third — direct evidence that where a residue sits matters as much as what it is. [source](https://academic.oup.com/nar/article/45/W1/W222/3791296)
> Questo dato è vero anche per AF3?

# Read aloud
PMUT is a predictor built around a neural network, the same broad family of methods behind a lot of modern machine learning. Its network is fed a mix of ingredients: how conserved the position is, information from internal databases, and a prediction of the local secondary structure — whether the spot sits in a helix, a sheet, or a loop. That mix puts it somewhere between the pure-sequence and pure-structure camps. Its score runs from zero to one, with zero meaning neutral and higher meaning damaging, and it can show you the mutation on the structure. The most instructive thing about PMUT is what happens when you give it a real three-dimensional structure rather than a predicted one: its error rates drop noticeably, from around a fifth down to about a tenth. That's a clean, concrete demonstration of a theme running through the whole module — knowing where a residue actually sits in the folded protein makes prediction sharper. And that's the cool part: simply swapping a guessed structure for a real one cut PMUT's mistakes by roughly a third, proving that the position of a residue matters just as much as its identity. Keywords: neural network, predicted secondary structure, zero to one, structure improves accuracy, conservation plus databases.