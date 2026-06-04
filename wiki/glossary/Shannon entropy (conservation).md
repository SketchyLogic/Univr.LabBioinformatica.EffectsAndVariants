---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/SequenceAnalysis
  - MODULE__/EffectAndVariants
  - MATH_UNRAVELING
foundational: 4
prereqs: 3
density: 4
value: 4
CreatedAt: 2026-06-03
LastUpdateAt: 2026-06-03
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# Shannon entropy (conservation)

A way to put a **single number** on how conserved one column of a [[multiple sequence alignment]] is. It turns "this position is mostly the same amino acid" into a measurable score, which is what drives [[evolutionary conservation|conservation-based]] prediction and the [[functional subfamilies]] analysis on [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=9|slide 9]].

## The formula

$$H = -\sum_{i=1}^{M} p_i \log_2 p_i$$

where $p_i$ is the fraction of residues in the column that are of amino-acid type $i$, and $M$ is the number of amino-acid types (up to 20).

## Unravelling it, piece by piece

Take one **column** of the alignment — say position 130, read top to bottom across all the species. Count how often each amino acid appears.

- **$p_i$ — the frequency of amino acid $i$.** If 8 of 10 sequences have aspartate (D) and 2 have glutamate (E), then $p_D = 0.8$, $p_E = 0.2$, and every other $p_i = 0$. The $p_i$ form a little probability distribution over the 20 amino acids — they sum to 1.
- **$\log_2 p_i$ — "surprise" of seeing type $i$.
	- ** A rare amino acid (small $p_i$) has a large negative log → it's *surprising*. 
	- A common one (large $p_i$, near 1) has a log near 0 → *unsurprising*. 
	- Using base 2 means the answer comes out in **bits**.
- **$p_i \log_2 p_i$ — weight the surprise by how often it actually happens.** We don't care about surprises that never occur, so we multiply by $p_i$. (Terms with $p_i = 0$ contribute 0.)
- **$\sum$ — add up over all amino-acid types.** This averages the surprise across the whole column.
- **The minus sign — make it positive.** Logs of numbers below 1 are negative; the leading $-$ flips the sum to a positive score. So **$H \geq 0$** always.

## What the number means

$H$ is the **average uncertainty** about which amino acid you'd find if you picked a sequence at random from that column.

- **$H = 0$** → only one amino acid ever appears. Zero uncertainty. **Perfectly conserved.**
- **$H$ large** → many amino acids appear in similar proportions. High uncertainty. **Variable.**
- **Maximum** with 20 equally likely amino acids: $H = \log_2 20 \approx 4.32$ bits.

So conservation is the *opposite* of entropy: **low $H$ = conserved = functionally important = mutation likely damaging.** The deck colours residues from blue (entropy ≈ max, unconserved) to red (entropy ≈ 0, highly conserved) and paints them onto the structure to reveal the putative functional site.

# Argument
Why a *logarithm*? Because we want a measure that (a) is 0 when one outcome is certain, (b) grows as outcomes spread out, and (c) is **additive** for independent positions — two independent columns each with entropy $H$ should give $2H$ together. The log is the unique function (up to scaling) with that additivity property; Shannon derived it from exactly these requirements in 1948.

# Worked example
Column A: all 10 sequences are D. $p_D = 1$. $H = -(1 \cdot \log_2 1) = -(1 \cdot 0) = 0$ bits — perfectly conserved.

Column B: 5 D and 5 E. $p_D = p_E = 0.5$. $H = -(0.5\log_2 0.5 + 0.5\log_2 0.5) = -(0.5\cdot(-1) + 0.5\cdot(-1)) = 1$ bit — a coin-flip of uncertainty.

Column C: 8 D, 2 E. $H = -(0.8\log_2 0.8 + 0.2\log_2 0.2) = -((0.8)(-0.322) + (0.2)(-2.322)) = -(-0.258 - 0.464) = 0.722$ bits — mostly conserved, a little variable.

Note: the deck's Figure 1a uses **relative** entropy (Kullback–Leibler divergence against background amino-acid frequencies), a close cousin that corrects for how common each amino acid is overall — but the intuition is identical.

# Recitation Anchor
- $H = -\sum p_i \log_2 p_i$
- $p_i$ = column frequency of residue $i$; $M$ ≤ 20 types
- log₂ → bits; minus sign → keeps it positive
- $H=0$ → one residue → **conserved**; $H$ max $=\log_2 20≈4.32$ → **variable**
- conservation = LOW entropy

> [!Cool] Cool fact
> The bit, the unit this score is measured in, comes from Claude Shannon's 1948 paper *A Mathematical Theory of Communication* — the same equation that measures DNA conservation also sets the absolute limit on how much any phone line or fibre cable can carry. [source](https://en.wikipedia.org/wiki/Entropy_(information_theory))

# Read aloud
Shannon entropy is a way to boil down a whole column of a sequence alignment into one number that says: how conserved is this position? Picture stacking the same protein from ten different species and looking straight down one column — say position one-thirty. You count how often each amino acid shows up. If it's aspartate in every single species, that column is frozen, perfectly conserved. If it's a free-for-all of different amino acids, it's variable. The entropy formula captures exactly that. Let's walk through it in plain words. First, for each amino acid, you work out its frequency in the column — the fraction of sequences that have it. Then you take the logarithm of that frequency, which acts like a surprise meter: a rare amino acid is surprising and scores high, a common one is unsurprising and scores near zero. You weight each surprise by how often it actually occurs, add them all up across the amino acids, and flip the sign to make the total positive. The result is the average uncertainty about what you'd find in that column. Zero means total certainty — one amino acid, perfectly conserved. A big number means lots of different residues, highly variable. The maximum, when all twenty amino acids are equally likely, is about four-point-three. So here's the key inversion to remember: conservation is the opposite of entropy. Low entropy means conserved, means important, means a mutation there is probably dangerous. The deck even colours the protein from blue for high-entropy variable spots to red for the frozen, low-entropy, functionally crucial ones, painting a map of where the protein does its real work. Quick examples: a column that's all aspartate has entropy zero. A fifty-fifty mix of two amino acids has entropy of exactly one bit — a single coin flip of uncertainty. An eight-to-two mix lands around zero-point-seven. And here's the cool part: the unit here, the bit, comes straight from Claude Shannon's nineteen-forty-eight masterpiece on information theory — the very same equation that measures how conserved a piece of DNA is also sets the hard limit on how much data a fibre-optic cable can carry. Keywords: per-column entropy, p log p, bits, zero equals conserved, maximum 4.32, relative entropy, Shannon 1948.
