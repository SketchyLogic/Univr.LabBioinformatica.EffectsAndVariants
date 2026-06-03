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

# PANTHER PSEC

**PANTHER PSEC** (*Position-Specific Evolutionary Conservation*) scores a substitution using **Hidden Markov Model (HMM) families** of related proteins. PANTHER is a large library of protein families, each represented by an HMM built from a [[multiple sequence alignment]]; PSEC reads the conservation at the substituted position from the matching family HMM.

## Reading the score
- **Negative** = damaging.
- **Zero** = neutral.
- **Positive** = predicted *gain-of-function*.

PSEC is often expressed as an estimate of how long (in millions of years) the position has been evolutionarily preserved — longer preservation → more likely damaging if changed. A purely **sequence/conservation** method (no structure).

## Performance
The deck reports a high **false-negative error (~59%)** — PSEC is conservative and misses many damaging variants — so it is usually combined with other tools rather than used alone (see [[prediction performance metrics]]). One of the sequence-based options in the [[exercise-calmodulin-mutation-assessment|Calmodulin lab]].

# TLDR
Scores conservation at the position using HMM protein families; negative = damaging, positive = gain-of-function. Conservative (high false-negative rate).

> [!Cool] Cool fact
> PANTHER frames conservation as *time*: its scores estimate how many millions of years a position has stayed unchanged — turning "how conserved is this residue?" into "how long has evolution refused to touch it?" [source](http://www.pantherdb.org/)

# Read aloud
PANTHER PSEC takes a slightly different angle on the same conservation idea. PANTHER itself is a giant catalogue of protein families, and each family is summarised by a statistical model called a Hidden Markov Model, built from an alignment of its members. The PSEC part — which stands for Position-Specific Evolutionary Conservation — finds the family your protein belongs to and reads off how conserved your mutated position is within that family. Its scoring has three zones: a negative score means damaging, zero means neutral, and a positive score actually flags a possible gain of function. What's elegant is how it expresses conservation — not as an abstract number but as time, estimating how many millions of years that position has stayed frozen. The longer it's been preserved, the more alarming it is to change it. The catch, per the deck, is that PANTHER is cautious to a fault: it misses well over half the genuinely damaging variants, so people tend to use it alongside other tools rather than trusting it alone. You'll meet it as one of the sequence-based options in the calmodulin lab. And here's the cool part: by turning conservation into a stopwatch — how long has evolution refused to touch this spot — it reframes the whole question in a way that's surprisingly intuitive. Keywords: HMM families, Position-Specific Evolutionary Conservation, negative equals damaging, gain-of-function, conservation as time, high false negatives.
