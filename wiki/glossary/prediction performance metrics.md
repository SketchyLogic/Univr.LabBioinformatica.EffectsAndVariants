---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/Validation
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

# prediction performance metrics

The numbers in the deck's [[aas-prediction-methods|methods table]] that let you compare tools: **false-negative error**, **false-positive error**, and **coverage**.

Set up the confusion: each variant is truly **damaging** or **neutral**, and the tool calls it **damaging** or **neutral**.

- **False negative (FN)** — a truly *damaging* variant the tool wrongly calls *neutral*. A **missed** disease variant. FN error = fraction of damaging variants missed.
- **False positive (FP)** — a truly *neutral* variant the tool wrongly calls *damaging*. A **false alarm**. FP error = fraction of neutral variants mis-flagged.
- **Coverage** — the fraction of input variants the tool can actually return a prediction for. Structure-based tools have **low coverage** because they need a 3-D structure that often doesn't exist.

## Reading the table
- [[SIFT]]: FN 31% / FP 20%, coverage ~60%.
- [[PolyPhen]]: FN 31% / FP **9%**, coverage **81%** — fewer false alarms, broad reach.
- [[PANTHER PSEC]]: FN **59%** — misses most damaging variants (conservative).
- [[SNPs3D]] / [[TopoSNP]]: lower error but **low coverage** (structure-limited).

## The trade-off
You usually can't minimise FN and FP at once: loosening the threshold to catch more damaging variants (↓FN) also flags more neutral ones (↑FP). Clinically the cost is asymmetric — a missed pathogenic variant (FN) and a false alarm (FP) have very different consequences — so the "right" balance depends on use. This is the quantitative side of [[purifying selection]]'s validation argument.

# TLDR
FN = missed damaging variants; FP = false alarms on neutral ones; coverage = how many variants the tool can score at all. Lower FN and lower FP trade off; structure tools sacrifice coverage.

> [!Cool] Cool fact
> Because pathogenic and benign variants are so imbalanced in the genome, a lazy predictor that simply calls *every* variant benign would already be ~95% "accurate" — which is exactly why the field reports FN, FP, and coverage separately instead of a single accuracy number. [source](https://en.wikipedia.org/wiki/Precision_and_recall)

# Read aloud
When you compare variant-prediction tools, three numbers do the heavy lifting, and it's worth getting them straight. Picture every variant as truly either damaging or harmless, and the tool guessing one or the other. A false negative is the dangerous mistake: a genuinely damaging variant that the tool waves through as harmless — a missed disease variant. A false positive is the opposite: a harmless variant that the tool panics over and flags as damaging — a false alarm. And coverage is a quieter but crucial number: it's the fraction of variants the tool can even give an answer for. Structure-based tools score badly here, because they need a three-dimensional structure that often simply doesn't exist. Reading the deck's table with these in mind: SIFT misses about a third and false-alarms on a fifth. PolyPhen matches its miss rate but false-alarms far less and reaches far more variants. PANTHER is very conservative — it misses well over half the damaging ones. And the structure tools have low error but can only reach a small slice of variants. The catch is that you can rarely win on both fronts at once: catch more damaging variants and you also raise more false alarms. And in the clinic those two mistakes cost very differently. Here's the cool part, and a warning: because harmful variants are so rare compared to harmless ones, a lazy tool that just calls everything benign would already look about ninety-five percent accurate — which is precisely why nobody trusts a single accuracy number, and why we always break it into misses, false alarms, and coverage. Keywords: false negative miss, false positive alarm, coverage, trade-off, class imbalance.
