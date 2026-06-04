---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 3
prereqs: 2
density: 2
value: 5
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt:
ReviewerIds:
  - admin
OwnerIds:
  - admin
IssueNotes:
GeneratedBy: claude-opus-4-8
---

# purifying selection

**Purifying (negative) selection** is the evolutionary removal of harmful variants from a population: individuals carrying a damaging allele have lower fitness, so the allele is kept **rare** or eliminated over generations.

## The argument that validates prediction
The deck makes a clean logical loop:
1. A truly damaging [[nonsynonymous SNP]] lowers fitness.
2. Purifying selection keeps such alleles at **low minor allele frequency (MAF)**.
3. Therefore, if a predictor calls a set of variants "damaging" and those variants turn out to be **rare in the population**, the predictions are consistent with selection acting on them.

This is exactly what is observed: nsSNPs predicted to be damaging **tend to have low minor allele frequencies**. That independent agreement — prediction vs. population genetics — is offered as a **validation** of AAS prediction methods (summary point 4).

## Practical consequence
"Rare + predicted damaging" is a strong filter for candidate disease variants, while "common" almost always means tolerated — which is also *why* the tools fail on common [[Mendelian vs complex disease|complex-disease]] variants. Connects to the [[conservation scores (CADD GERP PhastCons)|conservation scores]] that measure selection at the DNA level.

> [!Cool] Cool fact
> Selection is detectable in real time: variants in essential genes are so strongly purified that gnomAD's "loss-of-function observed/expected" (LOEUF) metric can rank a gene's intolerance to disruption from population frequencies alone — no functional experiment needed. [source](https://gnomad.broadinstitute.org/help/constraint)

# TLDR
Harmful variants reduce fitness, so selection keeps them rare. Predicted-damaging nsSNPs are observed to be rare — population genetics independently validates the predictions.

# Read aloud
Purifying selection is evolution's clean-up crew. When a variant harms the organism, the individuals carrying it tend to leave fewer descendants, so that variant gets weeded out, or at least held at very low frequency, generation after generation. 

This gives us a beautiful piece of circular evidence — circular in the good way.
Here's the logic. A genuinely damaging amino acid change lowers fitness.
Selection therefore keeps it rare in the population. 
So if our prediction tool flags a batch of variants as damaging, and we then go and check the population and find those very variants are indeed rare, the two completely independent lines of evidence agree. And that's exactly what's seen: the variants the tools call damaging really do tend to be the rare ones. 

That agreement between a computer prediction and real population frequencies is one of the strongest validations we have that the methods work. It also explains a practical rule of thumb — rare plus predicted-damaging is a powerful filter for disease variants, while a common variant is almost always harmless. 

And here's the cool part: selection leaves such a clear fingerprint that, just from how often variants appear across hundreds of thousands of people, we can rank how intolerant each gene is to being broken — without ever doing a lab experiment. 

Keywords: negative selection, minor allele frequency, rare equals deleterious, validation, fitness.
