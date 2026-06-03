---
tags:
  - TYPE__/Concept/Model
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

# ConSurf

**ConSurf** is a server that estimates the [[evolutionary conservation|evolutionary conservation]] of each residue in a protein and **paints it onto the 3-D structure** as a colour gradient — from turquoise (variable) to maroon (conserved). It is the structure-based assessment tool the deck flags for the [[exercise-calmodulin-mutation-assessment|Calmodulin lab]].

## How it works
1. Collect homologues and build a [[multiple sequence alignment]].
2. Compute a per-position conservation score using an **empirical Bayesian** method on a phylogenetic tree (more rigorous than raw [[Shannon entropy (conservation)|entropy]] because it accounts for the evolutionary distances between sequences).
3. Map the scores onto the structure (e.g. PDB **1CLL** for [[calmodulin]]).

## Why it's useful for mutation assessment
A mutation landing on a **maroon (highly conserved)** residue — especially one that is also [[solvent accessibility|buried]] or in a functional site — is a strong candidate for being damaging. ConSurf makes that judgement **visual**: you literally see whether your D130G / N54I etc. sits in a conserved patch or a variable one, and whether it touches an [[EF-hand motif]] Ca²⁺-binding loop.

# TLDR
Maps per-residue conservation onto the protein structure as a colour gradient (variable→conserved). A mutation on a conserved, buried residue is likely damaging. Used to assess the Calmodulin mutations.

> [!Cool] Cool fact
> ConSurf's colour scheme has become so standard that "ConSurf maroon" is shorthand among structural biologists for the most-conserved, functionally critical residues — and the conserved patches it reveals frequently coincide with experimentally mapped active and binding sites. [source](https://consurf.tau.ac.il/)

# Read aloud
ConSurf is a tool that answers a simple visual question: if I colour every residue of a protein by how conserved it is through evolution, where are the important bits? It collects relatives of your protein, aligns them, and then — using a careful statistical method that respects the evolutionary tree rather than just counting amino acids — scores how conserved each position is. Then comes the satisfying part: it paints those scores straight onto the three-dimensional structure, running from turquoise for the freely-varying positions to deep maroon for the frozen, conserved ones. For mutation assessment this is gold. You take your mutation — say D-130-G in calmodulin — and you simply look at where it lands. If it's sitting in a maroon patch, deep in conservation, and especially if it's also buried or part of a working site like a calcium-binding loop, that's a strong sign it's damaging. ConSurf turns an abstract conservation number into something you can see at a glance, which is exactly why the lab uses it on the calmodulin structure. And here's the cool part: its colour scheme is so widely adopted that structural biologists just say "ConSurf maroon" to mean the most critical residues, and those maroon patches reliably line up with the active and binding sites that experiments later confirm. Keywords: conservation onto structure, turquoise to maroon, empirical Bayesian, 1CLL, visual mutation assessment, functional patch.
