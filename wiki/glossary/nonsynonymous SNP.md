---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 5
prereqs: 1
density: 2
value: 5
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# nonsynonymous SNP

A **nonsynonymous single nucleotide polymorphism (nsSNP)**, also called a **missense variant**, is a single base change in a protein-coding region that changes the codon so it now specifies a *different* amino acid. The result is an [[amino acid substitution]] in the protein — the unit that variant-effect predictors are built to score.

Contrast with a [[synonymous vs nonsynonymous variant|synonymous SNP]], which changes the DNA but lands on the same amino acid (silent), and with nonsense variants, which create a stop codon.

## Why it matters
- If a nonsynonymous change alters protein function, the consequences can be drastic — disease, even lethality.
- Nonsynonymous changes account for **roughly half** of the genetic changes known to cause disease ([[OMIM and HGMD]]).
- Most are harmless. The whole field exists to separate the damaging minority from the benign majority — see [[AAS prediction methods]].

## Notation
Written at the protein level as **p.D130G** (Asp→Gly at position 130) or **N54I**, and at the cDNA level as e.g. **c.1114G>A**. You will see both in the [[POLR3A spastic ataxia]] variant table.

# TLDR
A single DNA base change that swaps one amino acid for another. About half of known disease mutations are of this kind, but most individual nsSNPs are harmless — hence the need for prediction.

# Stats and Numbers
- The human population is estimated to carry **67,000–200,000** common nsSNPs.
- Each person is heterozygous for roughly **24,000–40,000** of them.
- Predictors flag only **~25–30%** of human nsSNPs as damaging, and those tend to be rare ([[purifying selection]]).

> [!Cool] Cool fact
> The gnomAD database (>800,000 exomes/genomes) shows the average person carries variants predicted to knock out **both copies** of around 20 genes outright — yet they are perfectly healthy, because most genes tolerate loss of one or even both alleles. [source](https://gnomad.broadinstitute.org/)

# Read aloud
A nonsynonymous SNP — also called a missense variant — is a single-letter change in the DNA of a gene that ends up changing one amino acid in the protein it codes for. Because the codon now reads out a different amino acid, the protein carries a substitution. This is the basic event we spend the whole module trying to interpret. Compare it with a synonymous change, where the DNA changes but the amino acid stays the same, so nothing in the protein is altered. Why do we care so much? Because about half of all the mutations we know to cause human disease are exactly this kind of single amino acid swap. And yet — and this is the catch — most of these changes are completely harmless. Each of us carries somewhere between twenty-four and forty thousand of them, and we're fine. The job, then, is to sift the rare damaging ones out of the harmless crowd. And here's the cool part: in the giant gnomAD database of hundreds of thousands of people, the average healthy person carries enough variation to completely knock out around twenty genes — and still walks around perfectly healthy, because most genes have backup. Keywords: missense, nonsynonymous, amino acid substitution, single base change, half of disease mutations.
