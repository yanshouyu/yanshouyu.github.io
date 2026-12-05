---
layout: post
title: "How drugs get their names"
description: "What drug-name endings can tell you about cancer drugs, why newer antibodies may not end in -mab, and what to check in the label."
date: 2026-12-04 00:00:00 -0500
series: "Notes to my past self"
tags: [oncology, pharmacology, antibodies]
---

When I see *nivolumab plus ipilimumab* in a trial record, I can tell from `-mab` that both are antibodies. I can't tell from the names alone that one targets PD-1 and the other targets CTLA-4. That distinction is why I still keep a short decoder: a name can point to a drug family, but the label tells me which drug I'm actually looking at.

The World Health Organization (WHO) assigns [International Nonproprietary Names (INNs)](https://www.who.int/teams/health-product-and-policy-standards/inn). In the US, the [United States Adopted Names (USAN) Council](https://www.ama-assn.org/about/united-states-adopted-names-usan/united-states-adopted-names-faq) also assigns nonproprietary names. A *stem* is a recurring part of a name that can signal a family of related substances. A brand name is a separate thing: *Opdivo* is a brand name for nivolumab, not another spelling of the same stem.

## Read older antibody names right to left

Under the older WHO scheme, a name often had four parts: a distinguishing prefix, a broad target-class marker, an origin marker, and `-mab`. For example, `ce-tu-xi-mab` marked cetuximab as a chimeric antibody in the tumor-targeting category. None of those syllables spells out EGFR.

| Older name | Historical clues | Actual target |
| --- | --- | --- |
| Nivolumab | `-l-`: immune; `-u-`: human | PD-1 |
| Ipilimumab | `-lim-`: immune; `-u-`: human | CTLA-4 |
| Cetuximab | `-tu-`: tumor; `-xi-`: chimeric | EGFR |
| Bevacizumab | `-ci-`: cardiovascular; `-zu-`: humanized | VEGF-A |
| Trastuzumab | `-tu-`: tumor; `-zu-`: humanized | HER2 |

Nivolumab and ipilimumab are the pair I find most useful: the name puts them in the same broad bucket, but they act on different checkpoints. The origin marker isn't a safety rating either. If you're interested in what actually gets measured, see my [notes on antibody developability](/computational-developablity-guidelines-for-antibody/).

## The rules changed, but the old names stayed

WHO [dropped the origin marker in 2017](https://www.who.int/publications/m/item/inn-17-416), while keeping `-mab` at the time. The [next WHO scheme](https://extranet.who.int/soinn/mod/forum/discuss.php?d=9), adopted in 2021 and updated in 2022, replaced `-mab` for newly assigned names covered by the scheme. The four endings distinguish antibody formats:

| Ending | What it signals in the newer scheme |
| --- | --- |
| `-tug` | Full-length, monospecific antibodies with unmodified constant regions |
| `-bart` | Full-length, monospecific antibodies with engineered constant regions |
| `-mig` | Bispecific or multispecific antibodies |
| `-ment` | Monospecific antibody fragments |

Already assigned names weren't retroactively renamed. So `-mab` is still a useful clue in an older drug name, but its absence doesn't rule out an antibody.

## A few small-molecule stems worth recognizing

I look for the whole stem, not just the final `-ib`. The [WHO stem reference](https://www.who.int/teams/health-product-and-policy-standards/inn/inn-schemas) and [USAN approved stems](https://www.ama-assn.org/print/pdf/node/42121) are better guides than trying to split every name into syllables.

| Stem | Drug family | Example |
| --- | --- | --- |
| `-tinib` | Tyrosine kinase inhibitors | Imatinib |
| `-rafenib` | RAF kinase inhibitors | Vemurafenib |
| `-zomib` | Proteasome inhibitors | Bortezomib |
| `-parib` | Poly(ADP-ribose) polymerase (PARP) inhibitors | Olaparib |

Even a well-matched stem doesn't give you the full target profile, the indication, or the formulation. The [NCI Drug Dictionary](https://www.cancer.gov/publications/dictionaries/cancer-drug) is a good next stop for the mechanism; for the exact product and approved indications, I check the label.

Two details are especially easy to miss in a trial record. A hyphenated four-letter ending such as `-anns` in *trastuzumab-anns* is an [FDA product identifier](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/nonproprietary-naming-biological-products-guidance-industry), not an extra clue about the target. And when two drugs are listed together, their stems don't tell you whether the products are supplied separately or combined in one formulation. For product searches or data joins, I keep the full name as recorded rather than stripping it down to a stem.

*Originally written as “Nomenclature of cancer drugs” in May 2017; updated December 2026.*
