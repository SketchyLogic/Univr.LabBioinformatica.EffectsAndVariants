---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/StructuralBiology
  - MODULE__/EffectAndVariants
foundational: 3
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

# EF-hand motif

An **EF-hand** is a small **helix–loop–helix** structural motif that binds a **calcium ion (Ca²⁺)**. The 12-residue loop between the two helices wraps around the ion, coordinating it through oxygen atoms from specific side chains (notably **aspartate** and **glutamate**) and backbone carbonyls. It is the calcium-sensing unit of [[calmodulin]] and many other Ca²⁺-binding proteins.

## Why it matters for the lab
[[calmodulin]] has **four** EF-hands (two per lobe). The loop residues that grip the calcium are exactly the positions the lab's mutations target:
- **D130G, D96V** — replace an **aspartate** that coordinates Ca²⁺ → likely abolish binding in that EF-hand.
- **N54I, N98S** — alter **asparagine** positions in/near the loops.

So assessing these mutations is really asking: *does the EF-hand still bind calcium?* A substitution at a Ca²⁺-coordinating residue is a textbook case of a [[evolutionary conservation|conserved]], functional-site mutation predicted damaging by [[ConSurf]], [[SIFT]], and [[PolyPhen]].

## The name
"EF-hand" comes from the **E and F helices** of parvalbumin, where the motif was first described — the thumb (E) and forefinger (F) of a hand cupping the ion.

# TLDR
A helix–loop–helix motif whose 12-residue loop coordinates a Ca²⁺ ion via Asp/Glu oxygens. Calmodulin has four; the lab's mutations hit the calcium-coordinating residues, so they likely break binding.

> [!Cool] Cool fact
> The EF-hand is one of the most common motifs in biology — encoded by hundreds of human genes — and the hand analogy is literal: the loop wraps the calcium the way a forefinger and thumb cup a ball, which is how it got its name from the E and F helices of the muscle protein parvalbumin. [source](https://en.wikipedia.org/wiki/EF_hand)

# Read aloud
An EF-hand is a tiny but elegant structural gadget: two short helices with a loop between them, and that loop's whole job is to grab hold of a calcium ion. The loop is twelve residues long, and it wraps around the calcium, gripping it with oxygen atoms — many of them donated by aspartate and glutamate side chains, the acidic amino acids. It's the calcium-sensing unit inside calmodulin and a huge number of other calcium-binding proteins. For the lab this is the crux. Calmodulin carries four EF-hands, two in each lobe, and the mutations you'll study aim straight at the loop residues that hold the calcium. Two of them replace an aspartate that directly coordinates the ion — change that, and that EF-hand probably can't grip calcium any more. The others alter asparagines in or near the loops. So assessing these mutations boils down to one question: can the EF-hand still bind calcium? A change to a calcium-coordinating residue is the textbook case of a conserved, functional-site mutation — exactly the kind that ConSurf, SIFT, and PolyPhen should all flag as damaging. And the name? It comes from the E and F helices of a muscle protein called parvalbumin, where the motif was first seen — and the analogy is literal, the loop cupping the calcium like a thumb and forefinger holding a ball. Keywords: helix-loop-helix, calcium coordination, aspartate glutamate oxygens, four EF-hands, parvalbumin, functional-site mutation.
