---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/StructuralBiology
  - MODULE__/EffectAndVariants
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

# solvent accessibility

**Solvent accessibility** (or solvent-accessible surface area, SASA) is how exposed a residue is to the surrounding water versus how buried it is in the protein's interior. It is the main **structural** signal in AAS prediction — the structure-side counterpart to [[evolutionary conservation]].

- **Buried residues** (low accessibility) form the tightly packed hydrophobic core. They have little room to spare, so a substitution — especially one that changes size or introduces a charge — destabilizes the fold.
- **Surface residues** (high accessibility) face the solvent and tolerate change more easily, unless they happen to sit at a functional site.

## The evidence in the deck
[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=4|Slide 4, Figure 1b]] plots mutation probability against solvent accessibility (0–10% buried → 60–100% surface). The **disease** curve is highest for buried sites and falls toward the surface; the **non-synonymous benign** curve does the opposite, rising toward the surface. So *damaging mutations concentrate where residues are buried* — a second reason prediction is feasible. See [[disease vs benign mutation profiles]] for a full read of both panels.

## How tools use it
Structure-aware predictors ([[PolyPhen]], [[SNPs3D]], [[TopoSNP]]) compute accessibility from a 3-D structure (real PDB or a model) and feed it in alongside features like B-factor and proximity to functional sites. [[TopoSNP]] explicitly classifies each position as buried, surface, or in a pocket.

# TLDR
How exposed a residue is to water. Buried (core) residues tolerate substitutions poorly, so mutations there are more often damaging — the key structural complement to conservation.

> [!Cool] Cool fact
> The protein interior is packed about as tightly as a crystalline solid — packing density near **0.74**, the theoretical maximum for spheres — which is why even a single buried atom out of place can destabilise the whole fold. [source](https://www.pnas.org/doi/10.1073/pnas.0807576105)

# Read aloud
Solvent accessibility is just a measure of how exposed a given amino acid is to the watery world outside the protein, versus how buried it is deep inside. 

It's the structural cousin of conservation — another independent clue to whether a mutation will hurt. Think of a protein as having an inside and an outside. The buried residues form the core, packed together like a three-dimensional jigsaw with almost no spare room. Change one of them — make it bigger, or sneak an electric charge in where everything is greasy and water-hating — and you risk collapsing the whole structure. The surface residues, by contrast, face the water and have room to breathe, so they usually tolerate change, unless they happen to be doing a specific job like binding a partner.

The deck shows this with a second plot: disease mutations are most common at the buried positions and taper off toward the surface, while harmless mutations do the reverse. So burial, like conservation, points to danger. 

Tools that know the 3-D structure measure this accessibility and feed it in; one of them, TopoSNP, simply labels each position as buried, on the surface, or sitting in a pocket. 

And here's the cool part: the inside of a protein is packed about as densely as a solid crystal — right up near the mathematical limit for packing spheres — which is exactly why a single misfit atom in the core can bring the whole thing down. 

Keywords: buried versus surface, hydrophobic core, SASA, Figure 1b, packing density.
