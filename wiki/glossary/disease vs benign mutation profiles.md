---
tags:
  - TYPE__/Concept/Argument
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 4
prereqs: 2
density: 3
value: 5
CreatedAt: 2026-06-04
LastUpdateAt: 2026-06-04
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-opus-4-8
---

# disease vs benign mutation profiles

![[vitkup2003.png]]

The pair of graphs on [[raw/Effect_Variants_Lab_BionfoII_2022.pdf#page=4|slide 4, Figure 1]] is the **empirical proof that AAS prediction can work**. Each panel plots how likely a mutation is to be disease-causing versus harmless as a function of *where* in the protein it falls — by sequence conservation (panel **a**) and by structural burial (panel **b**). If the curves separated, prediction is possible; they do separate, sharply.

## How to read the axes

- **y-axis — "relative mutation probability".** Read it **per curve, not per column.** Take one class — say disease — and all of its mutations; the curve shows what **fraction of that class** falls in each site bin. So **each curve sums to ≈1 along its own x-axis** (the four disease points in panel *a* add up to about 1), and the three curves at a *single* x do **not** add to 1 (at the conserved end they sum to ≈0.46 + 0.22 + 0.14 ≈ 0.82). It answers *"where do disease mutations live?"* — i.e. $P(\text{site bin}\mid\text{class})$ — not *"at this site, what's the chance of disease?"*.
- **x-axis, panel a — site conservation**, measured as [[Shannon entropy (conservation)|relative entropy]]: left = **variable** sites (many residues seen across species), right = **conserved** sites (one residue, frozen).
- **x-axis, panel b — [[solvent accessibility]]**: left = **buried** core sites (0–10% exposed), right = **surface** sites (60–100% exposed).

## The three curves

| Curve | Colour | What it is | Behaviour |
|-------|--------|-----------|-----------|
| **Disease** | red ▲ | known pathogenic missense variants (OMIM/HGMD) | **rises** toward conserved (a) and buried (b) |
| **Non-synonymous benign** | green ● | tolerated missense SNPs | **falls** toward conserved/buried — mirror image |
| **Synonymous benign** | blue ■ | silent variants (no amino-acid change) | **flat** — the control line |

## Why the shape is the whole argument

1. **The crossover.** In panel **a** the red disease line and green benign line trend in opposite directions and **cross over** near the middle. The disease class is concentrated toward conserved sites while the benign class is concentrated toward variable sites — so past the crossover, conserved sites are **enriched for disease and depleted of benign** (and vice-versa at variable sites). That enrichment is what lets conservation tip the odds for a new variant. Panel **b** repeats the logic with burial. This crossover is the [[evolutionary conservation|conservation]] signal made visible.
2. **The flat blue line is the null.** [[synonymous vs nonsynonymous variant|Synonymous]] variants don't change the protein, so selection barely sees them — their probability is roughly **uniform across all sites**. That flatness is the experimental control: it shows the disease/benign separation is a real signal about *protein function*, not an artefact of where mutations happen to be sampled.
3. **Two independent axes.** Conservation (sequence) and burial (structure) are different measurements, yet both separate disease from benign. Combining them is exactly why [[PolyPhen]] and other structure-aware tools beat sequence-only methods.

> [!Hint] The logic of the two mirror curves
> Let $P$ = "disease-causing" and $Q$ = "at a conserved site". 
> The deck states two facts: *disease aggregates at conserved sites* and *benign aggregates at variable sites*.
> - **Original** $P \to Q$ — disease ⟹ conserved.
> - **Inverse** $\lnot P \to \lnot Q$ — benign ⟹ variable. *(the second fact)*
> - Converse $Q \to P$; Contrapositive $\lnot Q \to \lnot P$.
>
> Equivalences: $P\to Q \equiv \lnot Q\to\lnot P$ and $\lnot P\to\lnot Q \equiv Q\to P$. So the two facts are **original + inverse** — which are *not* logically equivalent. The inverse doesn't follow from the original by logic; it holds here **empirically**, because the curves are near-mirror-images in a roughly zero-sum mix. When *both* directions hold, conservation and pathogenicity are correlated **both ways** — the quasi-biconditional that produces the crossover and licenses prediction.

> [!Caution] Don't read it backwards
> The curves give **population enrichment**, not a verdict on one variant. A conserved site is *enriched* for disease, but plenty of benign variants still sit at conserved sites (the green line never hits zero). The plot motivates prediction; it isn't itself a predictor.

# TLDR
Disease mutations pile up at conserved and buried sites; benign ones do the opposite; silent (synonymous) ones stay flat. The two curves cross over — that separation is the proof that conservation + burial can predict whether a substitution is damaging.

> [!Cool] Cool fact
> This figure isn't from the SIFT papers — it's **Figure 5 of Vitkup, Sander & Church (2003)**, who counted the real amino-acid spectrum of human disease and found the probability of a mutation being pathogenic rises *monotonically* with conservation. They also showed disease mutations favour a handful of changes: substitutions at **arginine** alone account for a disproportionate share of human genetic disease, largely because its CpG codons mutate so easily. [source](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2003-4-11-r72)

# Read aloud
The two graphs on slide four are the single most important picture in this whole topic, because they're the proof that predicting the effect of a mutation is even possible. Here's the setup. Both panels ask the same question — if a mutation lands in a certain kind of spot, how likely is it to be disease-causing versus harmless? The left panel sorts spots by conservation: variable positions on the left, frozen-across-species positions on the right. The right panel sorts spots by burial: deep in the core on the left, out on the watery surface on the right.

Now look at the three lines. The red line is disease mutations. The green line is harmless missense changes — ones that swap an amino acid but cause no problem. And the blue line is the silent, synonymous changes that don't alter the protein at all.

Watch what happens. As you move toward conserved sites, the red disease line climbs and the green harmless line drops — and crucially, they cross over in the middle. That crossover is everything: it means that just knowing how conserved a position is, you can tip the odds toward "this mutation is dangerous" or "this one's fine." The right panel tells the same story with burial — disease loves the buried core, harmless changes prefer the surface.

And the blue line? It stays flat, like a ruler laid across the plot. That's the control. Silent mutations don't change the protein, so natural selection mostly ignores them, and they're spread evenly everywhere. The fact that disease and benign separate while silent stays flat proves the there is a signal — it's about protein function, not some sampling trick.

One warning: these curves describe populations, not single cases. A conserved site is enriched for disease, but harmless variants still show up there too — the green line never touches zero. 

The picture motivates prediction; it isn't the prediction itself.

And here's the cool part: this figure isn't actually from the famous SIFT papers — it comes from a 2003 study by Vitkup, Sander and Church that counted the real mutational spectrum of human disease. They found that mutations at the amino acid arginine, all by itself, cause a hugely outsized share of genetic disease, because its DNA codons sit on mutation-prone CpG sites.

Keywords: relative mutation probability, conservation versus burial, the crossover, flat synonymous control, enrichment not verdict, Vitkup 2003 Figure 5.
