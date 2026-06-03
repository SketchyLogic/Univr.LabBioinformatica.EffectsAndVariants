---
tags:
  - TYPE__/Executable/Exercise
  - PATH__/Bioinformatics/StructuralBiology
  - MODULE__/EffectAndVariants
foundational: 2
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

# Exercise — Calmodulin structural characterization (PyMOL)

**Tool**: PyMOL + PDBsum server · **Source**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=11|slide 11]] (hint: **1CLL.pdb**)

## Task
Open the calmodulin structure **1CLL** in PyMOL, locate the calcium-binding domains, measure the Ca²⁺–protein interactions, and identify the four EF-hand motifs.

## Walkthrough
1. Fetch the structure: in PyMOL, `fetch 1CLL` (or download the PDB and `load 1CLL.pdb`).
2. **Survey** — `as cartoon`; you should see the dumbbell: two lobes + central helix ([[calmodulin]]).
3. **Find the calcium ions** — `show spheres, resn CA and elem Ca` (the bound Ca²⁺ ions). There should be **four**.
4. **PDBsum** — open the **1CLL** page on the PDBsum server to read off secondary structure, ligands, and the EF-hand/Pfam domain annotations automatically.
5. **Calcium-binding domains** — select residues near each Ca²⁺: `select site1, (byres (resn CA around 3.0))` to grab the coordinating side chains.
6. **Measure interactions** — use the **Measurement / Wizard → Distances** tool (or `distance d1, /1CLL//A/ASP`130`/OD1, Ca-ion`) to measure the **Ca²⁺ ↔ coordinating-oxygen distances** (typically ~2.3–2.5 Å).
7. **Identify the EF-hands** — each Ca²⁺ sits in a **helix–loop–helix**; confirm the four [[EF-hand motif|EF-hand]] loops and the Asp/Glu/Asn residues that point at the ion.

## Expected answer
- **Four** Ca²⁺ ions, one per EF-hand, two per lobe.
- Each ion is coordinated by oxygen atoms from loop side chains (Asp/Glu/Asn) + backbone carbonyls + often a water, at **~2.3–2.5 Å**.
- The four EF-hand loops correspond to the calcium-binding domains; their coordinating residues are exactly the positions the [[exercise-calmodulin-mutation-assessment|mutation exercise]] perturbs (D130, D96, N54, N98).

## Concepts exercised
- [[calmodulin]] · [[EF-hand motif]] · [[solvent accessibility]]

## Read aloud
In this exercise you stop reading about calmodulin and actually open it up in PyMOL, the molecular-graphics program. You fetch the structure with the code 1CLL and draw it as a cartoon, and there it is — the famous dumbbell shape, two lobes joined by a long central helix. Next you hunt for the calcium ions, displaying them as spheres, and you should count four of them, two tucked into each lobe. A quick detour to the PDBsum server gives you an automatic readout of the structure's secondary elements, its ligands, and its EF-hand domain annotations, which is a handy cross-check. Then you get hands-on with the chemistry: you select the residues sitting right next to each calcium and use PyMOL's distance tool to measure how far the coordinating oxygens are from the ion — and you'll find them snug at around two-point-three to two-point-five ångströms. Each calcium turns out to be cradled in a helix-loop-helix, and confirming those four loops means you've found the four EF-hands. The reward is that you can now see, in three dimensions, exactly which residues hold the calcium — the very residues that the next exercise will mutate to ask whether binding survives. Keywords: PyMOL, 1CLL, fetch, four calcium ions, coordination distances, PDBsum, EF-hand loops, dumbbell.
