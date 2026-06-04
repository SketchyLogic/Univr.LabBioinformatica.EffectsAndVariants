---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
foundational: 2
prereqs: 2
density: 2
value: 3
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# SNPs3D

**SNPs3D** is a **structure-based** AAS predictor built on **support vector machines (SVMs)**. It reports two independent scores:

- a **structure-based SVM** using ~**15 structural features** (stability, [[solvent accessibility]], packing, etc.), and
- a **sequence-conservation SVM** using ~5 conservation features.

A **negative score (< 0)** means the substitution is predicted **damaging**. It can also visualize the mutation on the protein structure.

## Trade-off
The structure SVM is accurate (FN ~26%, FP ~15%) but has **low coverage (~14%)** — it only works where a structure exists. The sequence SVM trades a little accuracy for much broader coverage (~71%). A clean illustration of the coverage-vs-accuracy tension in [[prediction performance metrics]]. Belongs to the structure branch of [[AAS prediction methods]].

# TLDR
Two SVMs — one on ~15 structural features, one on sequence conservation; negative score = damaging. Structure SVM is accurate but low-coverage; sequence SVM broader.

> [!Cool] Cool fact
> The support vector machine, the algorithm at SNPs3D's heart, was invented for bioinformatics' favourite trick: drawing the *maximum-margin* boundary between two classes — here, the cleanest possible dividing line between damaging and tolerated mutations in feature space. [source](https://en.wikipedia.org/wiki/Support_vector_machine)

# Read aloud
SNPs3D is a structure-focused predictor that runs on a machine-learning method called a support vector machine. What makes it distinctive is that it gives you two separate verdicts. One comes from a structure-based model that looks at around fifteen features of the protein's three-dimensional shape — how stable the fold is, how buried the position is, how tightly packed. The other comes from a sequence-based model built on conservation. In both, a negative score means the mutation is predicted to be damaging, and it can even draw the mutation onto the structure for you to inspect. The interesting lesson here is the trade-off. The structure model is quite accurate, but it only works when a three-dimensional structure actually exists, so its coverage is tiny — around one in seven variants. The sequence model gives up a little accuracy but covers far more. That tension between being accurate and being applicable is one of the recurring themes of the whole field. And here's the cool part: the support vector machine at its core is all about drawing the widest possible no-man's-land between two groups — in this case, the cleanest dividing line it can find between the damaging mutations and the harmless ones. Keywords: two SVMs, fifteen structural features, negative equals damaging, low coverage, accuracy trade-off.
