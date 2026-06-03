---
tags:
  - TYPE__/Executable/Exercise
  - PATH__/Bioinformatics/PrecisionMedicine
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

# Exercise — Calmodulin UniProt analysis

**Tool**: UniProt (+ GO, KEGG, OMIM, IntAct, Pfam, Prosite) · **Source**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=11|slide 11]]

## Task
Characterise human [[calmodulin]] from its UniProt entry: its function, the residues involved in calcium binding, its structure, known SNPs, and its domains.

## Walkthrough
1. Go to **uniprot.org**, search *Calmodulin human* → open the canonical human entry (CALM1, **P0DP23**; CALM1/2/3 share the identical protein sequence).
2. **Function** — read the *Function* section; follow the cross-references:
   - **GO** (Gene Ontology) — molecular function (calcium ion binding), biological process, cellular component.
   - **KEGG** — pathways calmodulin participates in (calcium signalling).
   - **OMIM** ([[OMIM and HGMD]]) — associated disease entries (e.g. calmodulinopathies / CPVT, LQT).
   - **IntAct** — protein–protein interactions (its many target enzymes).
3. **Calcium-binding residues** — in *Family & Domains* / *Features*, find the four **EF-hand** Ca²⁺-binding sites and note the **coordinating residues** (the loop Asp/Glu/Asn positions).
4. **Domains** — **Pfam** (EF-hand domains) and **Prosite** (EF-hand signature pattern) entries.
5. **SNPs / variants** — the *Disease & Variants* / Variant viewer section; note missense variants and any disease links.

## Expected answer
- Function: a Ca²⁺ sensor/transducer that, on binding calcium via **four EF-hands**, activates many target proteins (kinases, phosphatases, channels). GO molecular function = *calcium ion binding*.
- Ca²⁺-binding residues: the 12-residue **EF-hand loops** (sites ~20–31, 56–67, 93–104, 129–140); aspartate/glutamate/asparagine side chains coordinate the ion. Note that the lab mutations **D96V, N98S** (EF-hand 3) and **D130G, N54I** (EF-hands 4 / 2) hit exactly these loops.
- Structure: dumbbell, two lobes, four Ca²⁺ sites (links to PDB incl. **1CLL**).
- Domains: Pfam **EF-hand** family; Prosite EF-hand pattern.
- SNPs: missense variants, several linked to inherited arrhythmia (calmodulinopathy).

## Concepts exercised
- [[calmodulin]] · [[EF-hand motif]] · [[OMIM and HGMD]] · [[nonsynonymous SNP]]

## Read aloud
This first exercise is a guided tour of a single protein through the lens of UniProt, the central protein knowledge base. You search for human calmodulin and open its entry. From there you branch out through its cross-references to build a full picture. Gene Ontology tells you its molecular function — calcium ion binding — and where in the cell it acts. KEGG shows the pathways it sits in. OMIM links it to disease, and for calmodulin those links are dramatic: single mutations causing dangerous heart-rhythm disorders. IntAct reveals its huge web of interaction partners, because calmodulin is a hub that switches on dozens of enzymes. Then you zoom into the calcium machinery: find the four EF-hand binding sites and note the exact loop residues — the aspartates, glutamates, and asparagines — that grip each calcium ion. This is the punchline that sets up the rest of the lab, because the four mutations you'll later assess land squarely in these loops. Finally you check the Pfam and Prosite domain entries and browse the known variants. By the end you can say what calmodulin does, which residues hold its calcium, what it looks like, and which of its mutations cause disease. Keywords: UniProt, GO KEGG OMIM IntAct Pfam Prosite, EF-hand loops, calcium-binding residues, calmodulinopathy.
