---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/PrecisionMedicine
  - MODULE__/EffectAndVariants
foundational: 2
prereqs: 3
density: 3
value: 4
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# BMP6 iron overload

A second **case study**: missense mutations in the **pro-peptide** of **BMP6** cause unexplained **iron overload**, illustrating variant-effect analysis applied to a signalling protein and a [[precision medicine|precision-medicine]] diagnosis. [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=17|Slide 17 — BMP6 monomer with WT/mutant residue panels]]

## The disease & pathway
- **Hereditary hemochromatosis (HH)** — a genetically heterogeneous disorder of **iron overload**, classically caused by mutations in **HFE, HJV, TFR2, SLC40A1, HAMP** that disturb the liver hormone **hepcidin** (the master regulator that limits iron absorption).
- **BMP6** (Bone Morphogenetic Protein 6) is a **major activator** of the **BMP–SMAD signalling pathway**, which drives transcription of the hepcidin gene. Less BMP6 signal → less hepcidin → unchecked iron absorption → overload.

## The finding
Daher et al. identified heterozygous **missense mutations in the BMP6 pro-peptide** (e.g. **p.Leu96Pro, p.Pro95Ser, p.Gln113Glu**; the deck also shows L96P, E112Q, R257H) in patients with otherwise-unexplained iron overload. Unlike the recessive HFE/HJV forms, these act with **dominant inheritance** via a **dominant-negative** mechanism: the mutant pro-peptide impairs secretion of BMP6 (mutant–WT heterodimers and mutant homodimers are poorly secreted), lowering SMAD1/5/8 signalling and hepcidin.

## How variant analysis was used
The mutated residues were mapped onto the BMP6 **structure** and checked for [[evolutionary conservation|conservation]] across orthologues ([[orthologues vs paralogues]]); structural panels compare reference vs mutant local environments (e.g. **L96P** — a proline disrupting a strand; **E112Q / R257H** altering side-chain contacts) to argue the substitutions are damaging — the same conserved-residue + structural-disruption logic as the [[POLR3A spastic ataxia]] case.

## Why it's in the module
A clean demonstration that AAS prediction extends the list of disease genes: BMP6 joins the hemochromatosis panel because predicted-damaging, conserved missense changes were found and structurally rationalised in patients.

# TLDR
Daher et al.: heterozygous missense mutations in the BMP6 pro-peptide (e.g. L96P) cause iron overload by a dominant-negative hit to BMP–SMAD signalling → low hepcidin. Validated by conservation + WT/mutant structural modelling — adding BMP6 to the hemochromatosis gene panel.

> [!Cool] Cool fact
> Hepcidin, the hormone at the end of this pathway, is the body's single master switch for iron — it works by binding and degrading **ferroportin**, the only known protein that exports iron out of cells; when BMP6 signalling drops, hepcidin falls and iron pours in unchecked. [source](https://ashpublications.org/blood/article/128/22/264/98557/)

# Read aloud
The second case study moves from the brain to the liver, and from a polymerase to a signalling hormone. Hereditary hemochromatosis is a disorder of iron overload — the body absorbs and stockpiles too much iron — and it's classically blamed on a handful of genes that all feed into a single hormone called hepcidin. Hepcidin is the master brake on iron: when it's high, iron absorption is shut down. Now enter BMP6, a protein that switches on the BMP–SMAD signalling pathway, which in turn tells the liver to make hepcidin. So the logic chains together: less BMP6 signal means less hepcidin, which means the iron brake comes off and overload follows. Daher and colleagues found patients with unexplained iron overload carrying missense mutations in the pro-peptide region of BMP6 — changes like leucine-96-to-proline. What's interesting is the mechanism: unlike the recessive classic hemochromatosis genes, these act dominantly, in a dominant-negative way. The mutant pro-peptide gums up secretion of BMP6, so even the good copy gets dragged down, signalling drops, and hepcidin falls. To argue these mutations were truly damaging, the researchers did exactly what this module teaches: they mapped the mutated residues onto the structure, checked that they're conserved across species, and compared the normal and mutant local environments — showing, for instance, a proline breaking a strand where it shouldn't. Same playbook as the POLR3A story: conserved residue plus structural disruption equals damaging. The upshot is that BMP6 earned its place on the hemochromatosis gene list. And here's the cool part: the hepcidin hormone at the end of this chain controls iron by destroying ferroportin, the one and only doorway that lets iron out of our cells. Keywords: BMP6 pro-peptide, iron overload, hemochromatosis, hepcidin, BMP-SMAD, dominant-negative, L96P, conservation plus structure.
