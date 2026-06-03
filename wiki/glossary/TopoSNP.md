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

# TopoSNP

**TopoSNP** is a **structure/topology-based** tool that classifies where a substitution sits in the protein's 3-D shape: **buried (interior)**, **on the surface**, or **in a pocket** (a concave cleft, often a functional/binding site). It reports this location together with a conservation score derived from **Pfam** alignments.

## The idea
Location is a strong proxy for impact (see [[solvent accessibility]]): a mutation **buried** in the core or **in a pocket** (where ligands bind) is far more likely to be damaging than one on the open surface. TopoSNP makes that topological classification its primary output rather than a single damaging/neutral number.

## Practical note
The deck reports a low **false-negative error (~12%)**. Results are stored, so a query protein must be in the database to be processed. A structure-branch member of [[AAS prediction methods]]; conceptually close to the [[ConSurf]] mapping used in the lab.

# TLDR
Classifies the mutated residue as buried / surface / pocket and adds Pfam-based conservation. Pocket and buried positions flag likely-damaging mutations.

> [!Cool] Cool fact
> The "pocket" TopoSNP detects is computed with **alpha-shape** geometry from computational topology — the same mathematics used to formally define and measure the cavities where drugs dock into proteins. [source](https://academic.oup.com/nar/article/32/suppl_2/W520/1040354)

# Read aloud
TopoSNP takes a refreshingly geometric view of the problem. Instead of giving you a single damaging-or-not number, it tells you where in the protein's three-dimensional shape your mutation lands: is it buried deep in the interior, sitting out on the open surface, or tucked inside a pocket — one of those concave clefts where proteins usually bind their partners or substrates? Alongside that location it provides a conservation score drawn from Pfam alignments. The reasoning is that location is itself a powerful clue to impact. A mutation buried in the core can wreck the fold, and a mutation in a pocket can ruin a binding site, whereas a mutation on the exposed surface often does little. So TopoSNP makes that buried-surface-pocket classification its headline result. A couple of practical notes: it has a low miss rate, around one in eight, and because it stores its results, your protein needs to be in its database to be analysed. Conceptually it's a close relative of the ConSurf mapping you'll use in the lab, where conservation gets painted onto the structure. And here's the cool part: the pockets it finds are computed using alpha-shapes, a tool from computational topology — the very same mathematics used to formally measure the cavities where drug molecules dock into proteins. Keywords: buried surface pocket, topology, Pfam conservation, location as impact, alpha-shapes.
