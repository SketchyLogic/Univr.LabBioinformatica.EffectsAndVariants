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

# POLR3A spastic ataxia

A real **case study** (Minnerop et al., *Brain* 2017) showing how variant-effect analysis — including **non-coding** variants — cracks a [[Mendelian vs complex disease|Mendelian]] disease. It is the deck's worked example of the whole pipeline applied to patients.

## The disease & gene
- **Hereditary spastic paraplegia and cerebellar ataxia** — rare movement disorders; about **half** of patients remained genetically unexplained.
- **POLR3A** encodes the largest, catalytic subunit of **RNA polymerase III** — the enzyme that transcribes small RNAs (5S rRNA, tRNAs). It forms the polymerase active centre with the second-largest subunit and binds Zn²⁺; it interacts with subunits RPB2 and the RPC1 machinery. [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=14|Slide 14 — POLR3A in the RNA Pol III complex, mutated residues mapped]]

## The key finding
Screening a cohort of **n = 618** cases, the study found **compound heterozygous** POLR3A mutations and — crucially — a recurrent **deep-intronic** variant, **c.1909+22G>A**, carried by **>80%** of mutation carriers. This intronic change activates a **cryptic splice site**, corrupting the transcript — an effect invisible to amino-acid predictors like [[SIFT]]/[[PolyPhen]], which is why **genomic** [[conservation scores (CADD GERP PhastCons)|conservation scores]] (PhastCons/GERP/CADD) appear in the variant table. [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=15|Slide 15 — variant table with conservation scores]]

## How prediction was used
For the **coding missense** variants (e.g. C109S, L356P, D372N, L454F, A515V), the study:
1. Checked **cross-species [[evolutionary conservation|conservation]]** — the mutated residues are identical from zebrafish to human ([[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=16|slide 16, alignment]]).
2. Built **3-D structural models** of WT vs mutant, showing plausible disruption of key functions — e.g. **C109S** removes a cysteine that helps coordinate a **Zn²⁺** ion; others sit at interaction surfaces with RPB2. [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=16|Slide 16 — WT/mutant structural models]]

## Why it's in the module
It demonstrates the deck's thesis end-to-end: conserved + structurally critical residues → damaging; and it foreshadows the **future direction** that non-coding (splicing) variants matter too — substantial progress on Mendelian disease came from mining the **non-coding** genome.

# TLDR
Minnerop 2017: POLR3A (RNA Pol III catalytic subunit) mutations cause spastic ataxia. A recurrent deep-intronic variant (c.1909+22G>A, >80% of carriers) activates a cryptic splice site; missense variants were validated by cross-species conservation + WT/mutant structural modelling. Shows AAS prediction + genomic conservation working together on real patients.

> [!Cool] Cool fact
> The decisive POLR3A variant is **22 bases deep inside an intron** — it changes no amino acid, yet appears in over 80% of mutation carriers; it was missable by every protein-level tool and only surfaced by looking at the non-coding genome, where it activates a hidden ("cryptic") splice site. [source](https://pubmed.ncbi.nlm.nih.gov/28459997/)

# Read aloud
Here's a real detective story that ties the whole module together. Hereditary spastic paraplegia and cerebellar ataxia are rare movement disorders, and frustratingly, about half of patients had no genetic explanation — their tests came back blank. The gene at the centre of this story is POLR3A, which builds the largest, catalytic piece of RNA polymerase three, the enzyme that makes small RNAs like transfer RNAs. The researchers screened a cohort of over six hundred patients, and they found something clever hiding in plain sight: a single variant sitting twenty-two letters deep inside an intron, carried by more than eighty percent of the people with POLR3A mutations. Because it's buried in an intron and changes no amino acid, every protein-level prediction tool — SIFT, PolyPhen, all of them — would completely miss it. What it actually does is switch on a hidden, cryptic splice site, scrambling the gene's message. That's exactly why the study's variant table is full of genomic conservation scores like PhastCons, GERP, and CADD, rather than amino-acid scores. For the variants that do change amino acids, the team did two things straight out of this module: they checked conservation, finding that the mutated residues are identical all the way from zebrafish to human, and they built three-dimensional models of the normal and mutant proteins. Those models showed real damage — one mutation, C-109-S, knocks out a cysteine that helps hold a zinc ion in place. So conserved plus structurally critical equals damaging, confirmed on real patients. And here's the cool part, and the lesson: the single most important variant in this whole story was invisible to every protein tool, and only turned up when researchers went digging in the non-coding genome. Keywords: POLR3A, RNA polymerase three, spastic ataxia, deep-intronic c.1909+22G>A, cryptic splice site, cross-species conservation, zinc coordination, structural modelling.
