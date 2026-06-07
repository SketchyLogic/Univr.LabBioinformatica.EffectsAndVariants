---
tags:
  - TYPE__/Concept/Definition
  - PATH__/Bioinformatics/VariantEffects
  - MODULE__/EffectAndVariants
  - EXAM_PREP
foundational: 3
prereqs: 3
density: 2
value: 4
CreatedAt: 2026-06-05
LastUpdateAt: 2026-06-06
LastReviewAt: null
ReviewerIds: [admin]
OwnerIds: [admin]
IssueNotes: null
GeneratedBy: claude-sonnet-4-6
---

# aas-tools-comparison

Quick-reference contrast of the six [[AAS prediction methods|AAS prediction tools]]. Three things to remember: **what each looks at**, **which way the score runs**, and **why you combine them**.

## 1. What they look at

| Group | Tools | Signal |
|-------|-------|--------|
| Sequence-only | [[SIFT]], [[PANTHER PSEC]] | MSA conservation |
| Structure-based | [[SNPs3D]] (struct), [[TopoSNP]] | 3-D geometry, topology |
| Multi-evidence | [[PolyPhen]], [[PMUT]] | conservation + structure + annotation |

## 2. Which way the score runs (exam trap)

| Damaging means… | Tools |
|-----------------|-------|
| **low** score | SIFT (≤ 0.05) |
| **high** score | PolyPhen, PMUT |
| **negative** score | PANTHER PSEC, SNPs3D |
| buried / pocket | TopoSNP |

> [!Caution] SIFT vs PolyPhen
> They run **opposite ways**: 0 = damaging in SIFT, 0 = neutral in PolyPhen.

## 3. No tool wins on every axis

| Tool | FN | FP | Coverage |
|------|----|----|----------|
| PolyPhen | ~31% | **~9%** | **~81%** |
| PMUT | ~21% | ~17% | — |
| SIFT | ~31% | ~20% | ~60% |
| SNPs3D (struct) | ~26% | ~15% | **~14%** |
| PANTHER PSEC | **~59%** | — | — |
| TopoSNP | **~12%** | — | — |

The pattern in one line: **structure raises accuracy but shrinks coverage; tightening one error type loosens the other.** PolyPhen is the best all-rounder, but nothing dominates — so the field **combines tools and takes the majority vote**.

> [!Cool] Cool fact
> Meta-analyses show no single AAS tool reliably beats a simple **majority vote** across tools — counting how many predictors agree is still the best practical strategy. [source](https://www.nature.com/articles/s41576-019-0118-8)

# Read aloud
Here's the fast way to keep the six predictors straight. By what they look at, they fall into three camps: SIFT and PANTHER read only sequence conservation; SNPs3D and TopoSNP read 3-D structure; PolyPhen and PMUT combine both plus database annotation. The biggest exam trap is the score direction — SIFT runs backwards, where zero means damaging, while PolyPhen and PMUT go high-equals-damaging, and PANTHER and SNPs3D go negative-equals-damaging. On performance, there's one rule that ties everything together: no tool wins on every axis. Using structure improves accuracy but collapses coverage to proteins with a known fold — SNPs3D covers only about fourteen percent. Being conservative cuts false alarms but misses real damage — PANTHER misses nearly six in ten genuine cases. PolyPhen comes closest to balanced by using all the evidence, but still isn't perfect. So the field's answer is simple: combine the tools and take the majority vote. And the cool part — studies show that majority vote still beats any single predictor, so combining isn't just cautious, it's optimal. 

Keywords: three camps, SIFT runs backwards, structure trades coverage, conservative misses damage, majority vote wins.
