---
tags:
  - TYPE__/Executable/Exercise
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 2
prereqs: 3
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

# Exercise — Calmodulin mutation effect assessment

**Tool**: ConSurf (structure) + SIFT / PolyPhen / PANTHER PSEC (sequence) · **Source**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=12|slide 12]]

## Task
Assess the effect of four [[calmodulin]] mutations — **D130G, D96V, N54I, N98S** — using **both** a structure-based and a sequence-based approach, then compare verdicts.

## Walkthrough

### Structure-based
1. Submit calmodulin (PDB **1CLL**) to the **[[ConSurf]]** server → get per-residue conservation coloured onto the structure.
2. **Introduce each mutant** into the structure (in PyMOL: Mutagenesis wizard) and inspect the local effect:
   - **H-bonds / coordination** — does the mutation remove a side chain that donates an oxygen to the Ca²⁺ ([[EF-hand motif]] loop)?
   - **Binding region** — is the residue in a Ca²⁺ loop or a target-binding surface?
   - **Distances** — re-measure Ca²⁺ ↔ residue distances WT vs mutant.
3. **EF-hand check** — for each mutated EF-hand, ask: *is it still functional* (can it still coordinate calcium)?

### Sequence-based
4. Run **[[SIFT]]**, **[[PolyPhen]]**, and **[[PANTHER PSEC]]** on the same four substitutions (paste sequence + AAS).
5. Record each score, remembering the **opposite scales**: SIFT **0 = damaging**; PolyPhen **high = damaging**; PANTHER **negative = damaging**.

## Expected answer
- **D130G** (EF-hand 4) and **D96V** (EF-hand 3): replace a Ca²⁺-**coordinating aspartate** → predicted **damaging** by both routes; ConSurf shows a conserved (maroon) loop residue, distance measurement shows the lost coordinating oxygen, and SIFT/PolyPhen/PANTHER agree damaging. The EF-hand likely **loses calcium binding**.
- **N54I, N98S**: asparagines in/near loops; also conserved and likely damaging, though the structural rationale is subtler (N often a backbone-bridging/coordinating residue).
- **Comparison**: structure and sequence methods should largely **agree** here because these are conserved, functional-site residues — a clean case. Note where/why a tool dissents (coverage, alignment depth, [[prediction performance metrics]]).

## Concepts exercised
- [[ConSurf]] · [[SIFT]] · [[PolyPhen]] · [[PANTHER PSEC]] · [[EF-hand motif]] · [[evolutionary conservation]] · [[AAS prediction methods]]

## Read aloud
This is the capstone exercise, where everything in the module comes together on four real mutations of calmodulin: D-130-G, D-96-V, N-54-I, and N-98-S. The whole point is to assess each one two completely different ways and then see whether the verdicts agree. First, the structure route. You send calmodulin to the ConSurf server, which colours every residue by conservation, and you check where your mutations land — are they in the deep-maroon, highly conserved patches? Then you actually build each mutant into the structure and look closely: does the change remove a side chain that was donating an oxygen to hold the calcium? Is it sitting right in a calcium-binding loop? You re-measure the distances and ask the key question for each EF-hand — can it still grip its calcium, or is it broken? Second, the sequence route. You run the same four changes through SIFT, PolyPhen, and PANTHER, and write down the scores — being careful, because the three tools use opposite scales, so a damaging call looks like a low number in one and a high number in another. The expected outcome is satisfying: the two aspartate mutations strip out calcium-coordinating residues and come back damaging on every method, with the EF-hand likely losing its calcium. The asparagine mutations are also conserved and likely damaging, if a little subtler structurally. And because these are all conserved, functional-site residues, structure and sequence methods should mostly agree — exactly the clean case the module has been building toward. Keywords: D130G D96V N54I N98S, ConSurf, SIFT PolyPhen PANTHER, opposite scales, EF-hand still functional, structure versus sequence agreement.
