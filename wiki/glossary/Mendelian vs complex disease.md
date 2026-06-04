---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/PrecisionMedicine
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

# Mendelian vs complex disease

Two ends of a spectrum in how genetics causes disease — and the line that marks where AAS prediction works well versus poorly.

- **Mendelian (monogenic) disease** — caused by variants in a *single* gene, often with large effect, following classic inheritance (dominant/recessive). Examples: cystic fibrosis, the [[POLR3A spastic ataxia]] case. The causal variant is usually **rare** and strongly deleterious.
- **Complex (multifactorial) disease** — arises from *many* variants across many genes, each of small effect, plus environment. Examples: type 2 diabetes, hypertension. Causal variants are often **common** and individually mild.

## Why the distinction matters for prediction
The deck's summary points are blunt about this:
- AAS predictors **succeed** at distinguishing Mendelian-disease substitutions from neutral ones — these are rare, conserved, high-impact, exactly the signal the tools detect.
- They **cannot yet** separate the *common* variants involved in complex disease from ordinary normal variation — common, mild variants look like the benign background.
- They **can** still help find *rare* variants contributing to common disease; grouping predicted-damaging rare variants by gene can pinpoint disease genes.

This ties directly to [[purifying selection]]: damaging variants are kept rare, so "rare + predicted damaging" is a powerful filter, while "common" almost always means tolerated.

# TLDR
Mendelian = one gene, large effect, rare variant — prediction works. 
Complex = many genes, small effects, common variants — prediction struggles. 
Tools shine on rare deleterious changes, not common mild ones.

> [!Cool] Cool fact
> OMIM catalogues over **7,000** rare Mendelian phenotypes, yet together they still affect a striking share of people — roughly **1 in 17** individuals is affected by a rare disease at some point in life, most of them genetic. [source](https://www.omim.org/statistics/entry)

# Read aloud
Genetic disease comes in two broad flavours, and the difference matters enormously for whether our prediction tools will work. At one end sits Mendelian, or single-gene, disease. Here one gene carries one powerful variant, and it follows the classic patterns of inheritance you learned in school — dominant or recessive. These causal variants are usually rare and hit hard.

At the other end sits complex disease — things like diabetes or high blood pressure — where hundreds of variants across many genes each nudge the risk a little, and the environment piles on too.

Now here's why we care: our amino-acid-substitution predictors are genuinely good at spotting the rare, hard-hitting Mendelian variants, because those are conserved, buried, high-impact changes — exactly the signal the tools are tuned for. But they largely fail on the common, mild variants behind complex disease, because those look just like ordinary harmless variation.

The tools can still help on one front: hunting rare damaging variants that contribute to common diseases, and grouping them by gene to reveal which gene is to blame. And here's the striking part — although each Mendelian disease is individually rare, with over seven thousand catalogued, collectively rare diseases touch roughly one person in seventeen. 

Keywords: monogenic, multifactorial, rare versus common, large versus small effect, prediction limits.
