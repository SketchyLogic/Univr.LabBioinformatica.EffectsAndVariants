---
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-04
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# AAS prediction tools — comparison

**Summary**: Navigation + side-by-side comparison of the six amino-acid-substitution predictors surveyed in the deck. Each tool has its own atomic entry; this page is the map and the comparison table.
**Sources**: [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=6|Slide 6 — methods table]]

---

All these tools answer the same question — *is this substitution damaging or tolerated?* — but differ in what input they use and how they score. See [[AAS prediction methods]] for the shared sequence/structure/annotation framework, and [[prediction performance metrics]] for what the error columns mean.

[[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=10|Slide 10 — full prediction flowchart]]

## Comparison table

| Tool             | Main signal                                                                       | Output                                           | FN / FP error      | Note                                  |
| ---------------- | --------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------ | ------------------------------------- |
| [[SIFT]]         | Sequence homology ([[position-specific scoring matrix\|PSSM]] + Dirichlet priors) | 0 = damaging … 1 = neutral                       | 31% / 20%          | Coverage ~60%                         |
| [[PolyPhen]]     | Sequence conservation + structure + SWISS-PROT annotation                         | 0 = neutral … high = damaging                    | 31% / 9%           | Coverage ~81%                         |
| [[SNPs3D]]       | Two SVMs: structure-based (15 features) + sequence-conservation                   | Score < 0 = damaging                             | 26% / 15% (struct) | Low coverage (~14%) for structure SVM |
| [[PANTHER PSEC]] | HMM protein families                                                              | Negative = damaging, positive = gain-of-function | 59% / N/A          | High FN; family-based                 |
| [[PMUT]]         | Neural network (sequence + predicted structure)                                   | 0 = neutral … high = damaging                    | 21% / 17%          | Improves when structure included      |
| [[TopoSNP]]      | Topological location (buried / surface / pocket)                                  | Classifies position + conservation               | 12% / N/A          | Pfam-based conservation               |

## How to read it
- **Sequence-only tools** (SIFT, PANTHER) need just the protein and an alignment — fast, broad coverage, but blind to 3-D context.
- **Structure-aware tools** (PolyPhen, SNPs3D, TopoSNP) add [[solvent accessibility]], pockets, and packing — more accurate where a structure exists, but coverage is limited by structural data.
- **No tool is best on every metric.** Low FN ≠ low FP. The future-directions slide argues for *combining* predictors.

## After AlphaFold — what still holds (2024)
AlphaFold now predicts a structure for **almost every protein**, so the *"needs a structure → low coverage"* penalty (SNPs3D's ~14%) is largely **gone**. But the table isn't obsolete:

- It predicts the **wild-type** fold, not how a mutation destabilises it — AlphaFold is *not* a ΔΔG (stability) predictor. Mutate one residue and it re-predicts the same fold.
- The **FN ↔ FP** trade-off is statistical, not a data problem — no better structure removes it.

Modern predictors like [[AlphaMissense]] bake the structure *into* the model, blurring the old sequence-vs-structure split.

## Related pages
- [[predicting-effects-of-aas]] · [[EffectAndVariants]]
