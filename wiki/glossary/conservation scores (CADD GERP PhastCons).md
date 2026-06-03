---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 3
prereqs: 3
density: 3
value: 3
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# conservation scores (CADD GERP PhastCons)

The **genomic** conservation/deleteriousness scores in the [[POLR3A spastic ataxia]] variant table ([[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=15|slide 15]]). Where [[SIFT]]/[[PolyPhen]] score *amino-acid* changes, these score the *nucleotide position* — crucial for the **non-coding** (deep-intron) POLR3A variants that have no amino-acid effect to score.

- **PhastCons** — probability (0–1) that a base lies in a conserved element, from a phylogenetic hidden Markov model across many genomes. High = conserved.
- **GERP** (Genomic Evolutionary Rate Profiling) — "rejected substitutions": how many mutations a position has *avoided* relative to a neutral expectation. High positive = strong [[purifying selection|constraint]].
- **CADD** (Combined Annotation-Dependent Depletion) — integrates dozens of annotations (including conservation) into one **deleteriousness** score; scaled so **20 = top 1%**, **30 = top 0.1%** most deleterious of all possible variants.

## Why they're in the deck
The POLR3A study scored both coding **and intronic** variants. A deep-intronic change like **c.1909+22G>A** changes no amino acid, so [[AAS prediction methods|AAS tools]] can't touch it — but high PhastCons/GERP/CADD flag it as sitting in a constrained position worth investigating. They extend variant-effect prediction from the protein to the **whole genome** (the deck's future-direction: regulatory/splicing variants).

# TLDR
Nucleotide-level conservation/deleteriousness scores (PhastCons = conserved-element probability; GERP = rejected substitutions; CADD = integrated deleteriousness, 20/30 = top 1%/0.1%). They score non-coding variants that amino-acid tools can't.

> [!Cool] Cool fact
> A CADD score of 20 doesn't mean "20% chance of being bad" — it's a rank: it means the variant is among the **top 1% most deleterious** of all ~8.6 billion possible single-nucleotide changes in the human genome. [source](https://cadd.gs.washington.edu/info)

# Read aloud
When the POLR3A study lists its variants, you'll see columns with names like PhastCons, GERP, and CADD. These are conservation and deleteriousness scores, but with a key difference from SIFT and PolyPhen: instead of scoring an amino acid change, they score the DNA position itself. That matters enormously here, because some of the most important POLR3A variants sit deep inside introns and change no amino acid at all — so the protein-level tools have nothing to grab onto. Let's take them one at a time. PhastCons gives the probability, from zero to one, that a base sits inside a conserved stretch of genome, judged across many species. GERP counts rejected substitutions — essentially, how many mutations a position has dodged compared to what you'd expect by chance; a high positive value means evolution is guarding it fiercely. And CADD rolls dozens of different annotations, conservation included, into a single deleteriousness score, scaled so that twenty marks the top one percent and thirty the top one in a thousand most damaging changes. Together they let you flag a suspicious non-coding variant — like the famous deep-intronic POLR3A change — even when there's no amino acid to score. They stretch variant prediction out from the protein to the entire genome. And here's the cool part, and a common trap: a CADD score of twenty does not mean a twenty percent chance of being harmful. It's a ranking — it means the variant lands among the top one percent most deleterious of all eight-and-a-half billion possible single-letter changes in the genome. Keywords: nucleotide-level, PhastCons probability, GERP rejected substitutions, CADD scaled rank, non-coding variants, deep intron.
