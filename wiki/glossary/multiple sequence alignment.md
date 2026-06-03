---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/SequenceAnalysis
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

# multiple sequence alignment

A **multiple sequence alignment (MSA)** lines up three or more related protein (or DNA) sequences so that homologous positions sit in the same column, inserting gaps where needed. It is the **raw material** from which conservation is read in AAS prediction.

## Why it's the engine of sequence-based prediction
Once homologues are aligned, every **column** is a record of which amino acids evolution has tolerated at that position across species. From a column you can compute:
- [[evolutionary conservation|conservation]] — is it always the same residue?
- a [[Shannon entropy (conservation)|per-column entropy]] score,
- a [[position-specific scoring matrix]] (a profile of column frequencies).

A predictor then asks: *does my substitution introduce an amino acid that never appears in this column?* If yes → likely damaging. This is exactly how [[SIFT]] works.

## Garbage in, garbage out
The prediction is only as good as the alignment:
- **Too few sequences** → not enough signal; everything looks tolerated.
- **Wrong sequences** ([[orthologues vs paralogues|paralogues]] mixed in, or [[functional subfamilies|different functional subfamilies]] lumped together) → real conservation gets blurred.
Choosing the right homologues is therefore a prediction problem in itself.

# TLDR
Aligned homologues stacked so each column = one evolutionary position. Columns reveal conservation, which drives sequence-based prediction. Quality depends entirely on picking the right sequences.

> [!Cool] Cool fact
> Multiple sequence alignment is formally NP-hard — finding the provably optimal alignment of many sequences is computationally intractable — so every popular tool (Clustal, MUSCLE, MAFFT) uses clever heuristics rather than the exact answer. [source](https://en.wikipedia.org/wiki/Multiple_sequence_alignment)

# Read aloud
A multiple sequence alignment is what you get when you take the same protein from many different species and stack them up so that matching positions line up in neat columns, slipping in gaps wherever evolution has inserted or deleted a bit. It's the foundation of all sequence-based prediction. Here's why it's so powerful. Once everything is aligned, each column becomes a little history book of that one position: it shows you every amino acid that evolution has been willing to tolerate there across all those species. Read a column and you can tell instantly whether the position is frozen — always the same amino acid — or free to vary. From that you compute conservation scores, entropy values, frequency profiles. And then the prediction almost falls out: if your mutation drops in an amino acid that never once appears in that column across all of evolution, that's a red flag. But there's a catch, and it's a big one — the prediction is only as trustworthy as the alignment. Too few sequences and there's no signal. The wrong sequences — mixing in distant relatives that do a different job — and you blur the very conservation you're trying to read. And here's the cool part: finding the single best alignment of many sequences is, mathematically, an intractable problem — formally NP-hard — so every tool you've heard of, from Clustal to MUSCLE to MAFFT, cheats with clever shortcuts rather than ever finding the true optimum. Keywords: aligned homologues, columns, conservation source, orthologue selection, NP-hard.
