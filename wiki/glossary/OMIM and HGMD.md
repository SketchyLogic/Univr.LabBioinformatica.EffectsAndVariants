---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 2
prereqs: 1
density: 1
value: 3
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# OMIM and HGMD

The two curated databases of **disease-causing variants** cited in the deck as evidence that [[nonsynonymous SNP|nonsynonymous]] changes account for roughly half of known disease mutations.

- **OMIM** — *Online Mendelian Inheritance in Man.* A catalogue of human genes and [[Mendelian vs complex disease|Mendelian]] genetic disorders and the phenotype-genotype relationships between them. Freely accessible; maintained at Johns Hopkins. The lab exercise asks you to look up [[calmodulin]]'s OMIM entry.
- **HGMD** — *Human Gene Mutation Database.* A comprehensive collection of published germline mutations associated with human inherited disease. The full version is commercial/subscription.

## Why they appear here
They are the reference truth-sets: when the deck says "nonsynonymous changes account for ~half of the genetic changes known to cause disease," that count comes from tallying entries in databases like these. They also supply the positive examples (known disease variants) used to **train and benchmark** [[AAS prediction methods]].

> [!Cool] Cool fact
> OMIM began as a set of paper index cards hand-curated by geneticist Victor McKusick in the 1960s — the "Mendelian Inheritance in Man" catalogue — long before it went online; it now tracks well over **17,000** genes and thousands of phenotypes. [source](https://www.omim.org/about)

# TLDR
OMIM (Mendelian genes & disorders) and HGMD (published disease mutations): the curated truth-sets showing ~half of disease mutations are missense, and the benchmarks for prediction tools.

# Read aloud
When the deck claims that about half of all known disease-causing mutations are single amino acid changes, where does that number come from? It comes from carefully curated databases of disease variants, and two of the most important are named here. 

The first is OMIM — the Online Mendelian Inheritance in Man — which is a giant catalogue linking human genes to the genetic disorders they cause, focused on the single-gene, classically inherited diseases. It's free, and in the lab you'll actually look up calmodulin in it. 

The second is HGMD, the Human Gene Mutation Database, which collects published mutations tied to inherited disease; its full version is a paid resource. 

These databases do double duty: they're where the "half of disease mutations are missense" figure comes from, and they're also the answer keys we use to train and test our prediction tools, by feeding in mutations we already know are harmful. 

And here's the charming part — OMIM started life in the 1960s as a box of paper index cards, hand-written and curated by the geneticist Victor McKusick, decades before computers got involved. Today it tracks more than seventeen thousand genes. 

Keywords: OMIM, HGMD, disease variant databases, benchmark, truth-set, McKusick.
