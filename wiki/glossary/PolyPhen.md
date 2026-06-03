---
tags:
  - TYPE__/Concept/Model
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 4
prereqs: 2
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

# PolyPhen

**PolyPhen** — *Polymorphism Phenotyping* — predicts whether a substitution is damaging by **combining all three** strategies from [[AAS prediction methods]]: sequence [[evolutionary conservation|conservation]], **structural** features, and **SWISS-PROT annotation**. This breadth is why it has higher coverage (~81%) and fewer false alarms than the sequence-only [[SIFT]].

## What it looks at
- **Sequence**: conservation from a [[multiple sequence alignment]] (the dominant signal).
- **Structure**: maps the substitution onto a 3-D structure to assess [[solvent accessibility]], whether it's in the core, near a ligand, etc.
- **Annotation**: SWISS-PROT feature table — active sites, binding sites, transmembrane regions, disulfide bonds.

PolyPhen-2 (the modern version) feeds these features into a trained classifier and reports the probability that the variant is damaging.

## Reading the score
Output is a **positive number**: **0 = neutral**, and **higher = more damaging** — the **opposite** direction to SIFT. PolyPhen-2 also gives verbal classes: *benign* / *possibly damaging* / *probably damaging*, with separate HumDiv and HumVar models.

## Strengths & limits
- **+** Multi-evidence → robust, high coverage (81%), low FP (~9%).
- **−** Heavier to run; structural component needs structural data.
- Used alongside SIFT in the [[exercise-calmodulin-mutation-assessment|Calmodulin lab]].

# Recitation Anchor
- **Poly**morphism **Phen**otyping; sequence + structure + SWISS-PROT annotation.
- Score: **0 = neutral, high = damaging** (opposite of SIFT).
- Classes: benign / possibly / probably damaging.
- Coverage ~81%, FP ~9%.

> [!Cool] Cool fact
> SIFT and PolyPhen disagree often enough that clinical variant-classification guidelines (ACMG/AMP) historically required *several* in-silico tools to **agree** before their prediction could count as even supporting evidence for pathogenicity. [source](https://www.nature.com/articles/gim201530)

# Read aloud
PolyPhen — short for Polymorphism Phenotyping — is the more elaborate cousin of SIFT. Where SIFT looks only at sequence, PolyPhen pulls together all three lines of evidence: how conserved the position is across species, what the substitution does to the protein's three-dimensional structure, and what expert annotation databases like SWISS-PROT say about that exact spot. That breadth is why it reaches more variants and raises fewer false alarms. In practice it checks conservation from an alignment, maps your mutation onto a structure to see if it's buried in the core or sitting next to something the protein binds, and then consults the annotation table for clues like active sites or membrane regions. The modern version feeds all of this into a trained classifier that outputs a probability of being damaging. Now, the scoring — and this is the crucial exam point — runs the opposite way to SIFT. With PolyPhen, zero means neutral and a high number means damaging. It also gives plain-language labels: benign, possibly damaging, probably damaging. Its strength is robustness from combining evidence; its cost is being heavier to run and needing structural data. In the calmodulin lab you'll run it right alongside SIFT. And here's the cool part: SIFT and PolyPhen disagree often enough that clinical guidelines used to insist several of these tools all agree before their verdict could count as even mild evidence that a variant is disease-causing. Keywords: Polymorphism Phenotyping, three strategies, SWISS-PROT annotation, high equals damaging, opposite of SIFT, benign-possibly-probably.
